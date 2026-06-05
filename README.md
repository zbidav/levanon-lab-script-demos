# Levanon Lab — Script Demos

Public, sanitized demo scripts and notebooks for the Levanon lab. Launchable in Binder.

> **Note**: This is the public companion to the private Levanon-lab handbook. Demos use toy/public data only — see the handbook for context on real workflows.

## Launch in Binder

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/zbidav/levanon-lab-script-demos/HEAD)

## Structure

- [`notebooks/`](notebooks/) — Jupyter notebooks (Python + R via IRkernel)
- [`scripts/`](scripts/) — standalone shell / R / Python scripts
- [`data/`](data/) — small toy data (committed)

## Environment

- `environment.yml` — Python deps (conda)
- `install.R` — R packages (for Binder)
- `apt.txt` — system packages (samtools, etc.)
- `runtime.txt` — Python version pin

## Constraints (Binder)

- ~1–2 GB RAM, no GPU, ~10 min idle timeout
- Demos must use small data committed to this repo (no NFS access from Binder)
- Anything committed here is **public on the internet** — no sample IDs, no internal paths
