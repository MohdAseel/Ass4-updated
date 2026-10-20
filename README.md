# DA3408 A4: Image-Captioning Observability with Prometheus and Grafana

A Streamlit app that captions images on the CPU with **BLIP** (`Salesforce/blip-image-captioning-base`). You can caption one image (**Single**) or a ZIP of images (**Bulk**). The app exposes Prometheus metrics, and **node_exporter** provides host metrics. Prometheus evaluates alert rules and sends firing alerts through **Alertmanager** to a webhook. A provisioned **Grafana** dashboard shows the app metrics next to the hardware metrics.

```
 browser ──► Streamlit app :8501 ──► /metrics :8000 ─┐
                                                     ├─► Prometheus :9090 ──► Grafana :3000
 host ─────► node_exporter :9100 ────────────────────┘         │
                                                               └─► Alertmanager :9093 ──► alert-logger (webhook)
```

## Run it

```bash
docker compose up -d --build     # first build downloads torch (CPU) + the BLIP weights (~1 GB)
python3 scripts/make_test_zip.py -n 40              # or: --from-dir ~/Pictures -n 40
# no Pillow on the host? run it in the app image instead:
docker compose run --rm --no-deps --user "$(id -u):$(id -g)" -v "$PWD:/w" -w /w \
    caption-app python scripts/make_test_zip.py -n 40
```

| What                                                   | URL                                                         |
| ------------------------------------------------------ | ----------------------------------------------------------- |
| Streamlit app                                          | http://localhost:8501                                       |
| App metrics                                            | http://localhost:8000/metrics                               |
| Prometheus (targets, alerts)                           | http://localhost:9090/targets, http://localhost:9090/alerts |
| Grafana dashboard (admin / admin, or anonymous viewer) | http://localhost:3000/d/caption-observability               |
| Alertmanager                                           | http://localhost:9093                                       |
| Alert notifications                                    | `docker compose logs -f alert-logger`                       |

**From a phone or another device:** the published ports listen on every interface, so on the same Wi‑Fi open `http://<host-ip>:8501` (find the IP with `hostname -I` or `ip -4 addr`). Docker's port rules bypass `ufw`, so no firewall change is needed. If the page does not load, the network probably isolates clients (common on campus Wi‑Fi). In that case, connect the laptop to the phone's hotspot, or tunnel the port with `cloudflared tunnel --url http://localhost:8501`.

`scripts/make_test_zip.py` writes `samples/bulk_<n>.zip`. Besides the images, the ZIP contains a text file, a corrupt JPEG and a `__MACOSX` entry, which the app must skip. The script also writes `samples/not_a_zip.zip` and `samples/corrupt.jpg`, which trigger the error paths so they appear on the dashboard.

## Repository layout

| Path                                            | Contents                                                                     |
| ----------------------------------------------- | ---------------------------------------------------------------------------- |
| `app/app.py`                                    | Streamlit UI: Single and Bulk modes, client metadata, request tracking       |
| `app/captioner.py`                              | BLIP model loading and batched CPU inference, timed with metrics             |
| `app/metrics.py`                                | Every Prometheus metric definition and the `/metrics` server                 |
| `prometheus/prometheus.yml`                     | Scrape config for the app, node_exporter, Prometheus and Alertmanager        |
| `prometheus/alert_rules.yml`                    | 9 alert rules (app down, latency, error ratio, CPU, RAM, disk, …)            |
| `alertmanager/`                                 | Routing config and a small webhook receiver that logs alerts                 |
| `grafana/dashboards/caption-observability.json` | **Grafana dashboard JSON export** (auto-provisioned)                         |
| `grafana/build_dashboard.py`                    | Generator for the JSON above: one place where the plotting rules are applied |
| `REPORT.md`                                     | Report with screenshots, and the PromQL logic worked out by hand             |

## Application (Single + Bulk)

- **Single:** upload a PNG, JPEG, WebP, BMP, GIF or TIFF image and get a caption. Corrupt files and decompression bombs are caught and reported, and the app keeps running.
- **Bulk:** upload a ZIP. Images are captioned in batches of 4, with a progress bar, a results table, a CSV download and a thumbnail preview. Directories, hidden files, `__MACOSX` entries, non-images, entries over 25 MB, more than 200 images, and more than 1 GB of uncompressed data (ZIP-bomb guard) are skipped and counted. A corrupt image inside a ZIP skips only that image.
- **CPU safety:** one inference runs at a time behind a lock, so concurrent users queue (the wait is measured) instead of oversubscribing the cores. Images are shrunk to ≤1024 px before preprocessing. The container has a 6 GB memory limit.

## Instrumentation (`app/metrics.py`)

| Type                        | Metric                                                                                                                                  | Labels                                                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Counter                     | `caption_requests_total`                                                                                                                | `mode`, **`client_ip`**, **`session_id`**, **`browser`**           |
| Counter                     | `caption_images_processed_total`                                                                                                        | `mode`, `status`                                                   |
| Counter                     | `caption_errors_total`                                                                                                                  | `mode`, `error_type`                                               |
| Counter                     | `caption_upload_bytes_total`, `caption_tokens_generated_total`                                                                          | `mode`                                                             |
| Counter                     | `caption_images_by_format_total`                                                                                                        | `mode`, `image_format`                                             |
| Counter                     | `caption_zip_entries_skipped_total`                                                                                                     | `reason`                                                           |
| Counter                     | `caption_bulk_jobs_total`                                                                                                               | `status`                                                           |
| Counter                     | `caption_sessions_started_total`                                                                                                        | `browser`                                                          |
| Gauge                       | `caption_active_requests`                                                                                                               | `mode`                                                             |
| Gauge                       | `caption_active_bulk_jobs`, `caption_bulk_images_remaining`, `caption_last_bulk_images`, `caption_active_sessions`                      | –                                                                  |
| Gauge                       | `caption_model_loaded`, `caption_model_parameters`, `caption_model_memory_bytes`, `caption_model_load_seconds`, `caption_torch_threads` | –                                                                  |
| Gauge                       | `caption_last_success_timestamp_seconds`                                                                                                | `mode`                                                             |
| Histogram                   | `caption_inference_seconds`, `caption_preprocess_seconds`, `caption_queue_wait_seconds`, `caption_image_megapixels`                     | `mode`                                                             |
| Histogram                   | `caption_bulk_job_images`, `caption_bulk_job_seconds`                                                                                   | –                                                                  |
| Summary (`_sum` + `_count`) | `caption_request_seconds`, `caption_length_chars`, `caption_upload_size_bytes`                                                          | `mode`                                                             |
| Info                        | `caption_model_info`                                                                                                                    | `model_name`, `device`, `dtype`, `torch_version`, `max_new_tokens` |
| Enum                        | `caption_app_state`                                                                                                                     | `idle` / `single` / `bulk` / `loading`                             |
| Built-in                    | `process_cpu_seconds_total`, `process_resident_memory_bytes`, `python_gc_*`, …                                                          | –                                                                  |

Counters end in `_total`, and Summaries and Histograms export `_sum` and `_count`. Every known label combination starts at 0 when the app starts, so `rate()` and `increase()` also count the first event. Client labels come from `st.context` (source IP and User-Agent) and the Streamlit session id. When you open the app through Docker's port mapping on `localhost`, the IP is the Docker gateway (for example `172.18.0.1`). A machine on the LAN shows its own IP.

## Infrastructure metrics

`node_exporter` runs with `network_mode: host`, `pid: host` and the host root mounted read-only (`--path.rootfs=/host`). Its CPU, memory, disk, filesystem and network values therefore describe the machine itself, not a container. Prometheus scrapes it at `host.docker.internal:9100` (`job="node"`) next to the app (`job="caption-app"`), every 5 s.

## Dashboard and the 7 commandments

The dashboard is organised top-down, from high-level health to low-level resources: **① Service health → ② Throughput → ③ Latency → ④ Workload and errors → ⑤ Clients → ⑥ Host resources**. Orange **annotation bands** mark the time a Bulk job was running on every panel, which ties app spikes to CPU, memory, disk and network. It refreshes every 5 s and shows the last 15 min.

| Commandment                       | How it is met                                                                                                                                                     |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Colour-blind-inclusive palette    | Okabe-Ito colours only (Viridis for the heatmap, shades of one hue for open-ended series such as client IPs). Status stats show text (UP/DOWN) as well as colour. |
| Markers that work across media    | Series differ by line style (solid, dashed, dotted, long-dash) as well as colour, so they stay distinct in greyscale print or PDF.                                |
| Named axes                        | Every y axis has a label, and a second axis has its own label.                                                                                                    |
| Scale and units stated            | Axis labels end in `· linear` or `· log10`, and every panel sets a unit (s, bytes, %, …).                                                                         |
| Legend for more than one variable | Table legends with last, mean and max on every time series.                                                                                                       |
| Title and sub-title               | `Title · subtitle` on every panel.                                                                                                                                |
| Story / description               | Every panel has a description, and each row starts with a one-line text strip.                                                                                    |

## AI use

See [scripts/AI_DISCLOSURE.md](scripts/AI_DISCLOSURE.md). AI-generated PromQL and regex are marked with the prompt used in `prometheus/*.yml`, `docker-compose.yml` and `grafana/build_dashboard.py`, and explained by hand in [REPORT.md](REPORT.md#6-promql-logic-worked-by-hand).
