FROM python:3.11-slim

WORKDIR /app

# System deps:
#   libgomp1       — onnxruntime OpenMP threading
#   libglib2.0-0   — opencv-python (provides libgthread-2.0)
#   libgl1         — opencv-python (provides libGL)
#   curl           — healthcheck
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 \
    libglib2.0-0 \
    libgl1 \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Pre-download HyperLPR3 models during build (~100MB)
# This bakes models into the image so the container can start offline.
# A dummy 100x100 image triggers the first-use model download and validates
# the ONNX runtime works — catching issues at build time, not first request.
RUN python -c "import numpy as np; from hyperlpr3 import LicensePlateCatcher; \
    c = LicensePlateCatcher(); c(np.zeros((100, 100, 3), dtype=np.uint8))"

COPY server.py .

EXPOSE 5001

CMD ["python", "server.py"]
