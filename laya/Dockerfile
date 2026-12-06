# laya-serve: Laya's classifier (ModernBERT), protocol /v1/systemone. Clients never call it directly:
# aduana proxies it at /laya/v1/systemone (ADUANA_LAYA_URL), with the same API keys and encrypted log.
# Models (~2.3 GB) are downloaded on first start into the volume mounted at /data/hf (HF_HOME).
FROM python:3.12-slim-bookworm

# CPU-only torch by default (avoids ~3 GB of CUDA libraries). For an NVIDIA GPU, build with
# --build-arg TORCH_INDEX_URL=https://download.pytorch.org/whl/cu124 and run with LAYA_DEVICE=cuda.
ARG TORCH_INDEX_URL=https://download.pytorch.org/whl/cpu
ARG LAYA_VERSION=0.4.2

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    HF_HOME=/data/hf \
    LAYA_HOST=0.0.0.0 \
    LAYA_PORT=8080

RUN pip install --index-url "$TORCH_INDEX_URL" torch \
    && pip install "laya[serve]==${LAYA_VERSION}" \
    && groupadd --system --gid 1000 laya \
    && useradd --system --uid 1000 --gid laya --create-home --shell /usr/sbin/nologin laya \
    && mkdir -p /data/hf \
    && chown -R laya:laya /data

USER laya

EXPOSE 8080

# Long start period: the first start downloads the models before serving.
HEALTHCHECK --interval=30s --timeout=10s --start-period=600s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=5)" || exit 1

CMD ["laya-serve"]
