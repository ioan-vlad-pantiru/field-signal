# syntax=docker/dockerfile:1
# Field Signal API. Build from the repo root: docker build -f services/api/Dockerfile .
FROM python:3.12-slim
COPY --from=ghcr.io/astral-sh/uv:0.9.5 /uv /usr/local/bin/uv
# One BLAS thread: the container gets 1 vCPU, and OpenBLAS would start one thread per host core
# and thrash (the world model's LSTM ran over 10x slower).
ENV OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PROJECT_ENVIRONMENT=/opt/venv PATH="/opt/venv/bin:$PATH"
WORKDIR /app
# The uv workspace needs every member's pyproject to read the lockfile; only the API is installed.
COPY pyproject.toml uv.lock ./
COPY data/pyproject.toml data/pyproject.toml
COPY ml/pyproject.toml ml/pyproject.toml
COPY services/api/pyproject.toml services/api/pyproject.toml
RUN uv sync --frozen --no-dev --package api --no-install-workspace
COPY services/api/src services/api/src
COPY services/api/parcels services/api/parcels
# Two data files too large for git come from GitHub releases, checked against their digests, so any
# builder (CI or Coolify on the home server) gets the same files. After re-uploading either asset,
# update its digest: gh release view <tag> --json assets --jq '.assets[].digest'
# APIA parcel outlines (data/scripts/build_apia_parcels.py); without them parcel picking is off.
ADD --chmod=644 --checksum=sha256:df044937b2ae730e46dd348aa98ec336214512b1582e712398b8d3581594cbec \
    https://github.com/ioan-vlad-pantiru/field-signal/releases/download/apia-parcels-2025/apia_parcels_alba.sqlite \
    services/api/parcels/apia_parcels_alba.sqlite
# Soil and terrain grid of the world model; without it the farm planner falls back to the mock.
ADD --chmod=644 --checksum=sha256:f6797048fb1781674adf75923fc4db4d41bccf11d1ac99eac58372442bc52532 \
    https://github.com/ioan-vlad-pantiru/field-signal/releases/download/world-model-static/static_grid.npy \
    services/api/src/api/planner/data/static_grid.npy
RUN useradd --uid 10001 app
USER app
EXPOSE 8000
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000", "--app-dir", "services/api/src", "--proxy-headers"]
