# Wyoming Voice Match 1.9.1 for Jetson Xavier NX

Verified on 2026-11-28. Source: `https://github.com/jxlarrea/wyoming-voice-match`, tag v1.9.1 (`39bb5e4`). Build host: dev-sun (`10.1.1.95`, x86_64). Target: Xavier NX (`10.1.1.80`, JetPack 5 / L4T R35.6.5, CUDA 11.4, ARM64). The upstream default Dockerfile uses CUDA 12.8; its Jetson Dockerfile targets JetPack 6. Neither matches this JetPack 5 target.

## Files added on this branch

- `Dockerfile.xavier-nx`: JetPack 5 PyTorch base, ARM64 system dependencies, Python packages, and Voice Match source.
- `requirements.xavier-nx.txt`: Python 3.8 compatible package pins, including SpeechBrain 1.0.3, SciPy 1.10.1, and Hugging Face Hub 0.26.5.
- `patch_speechbrain_xavier.py`: narrow compatibility patch for NVIDIA PyTorch's missing `torch.distributed.ReduceOp` symbol. SpeechBrain imports that symbol even for single-process inference. The fallback is only for non-distributed inference; it is not a distributed-training implementation.

The base image is `dustynv/l4t-pytorch:r35.4.1`. On the NX it reported Python 3.8.10, NVIDIA PyTorch `2.0.0+nv23.05`, CUDA 11.4, torchaudio 2.0.1, `torch.cuda.is_available() == True`, and GPU `Xavier`. The image also needs `ffmpeg`, `libsndfile1`, and `libgomp1`. The Dockerfile verifies the CUDA PyTorch build during assembly.

## Build on dev-sun

Clone the v1.9.1 source and use the three files above. dev-sun needs Docker Buildx and ARM64 QEMU binfmt registration:

```sh
git clone --branch v1.9.1 https://github.com/jxlarrea/wyoming-voice-match.git
cd wyoming-voice-match
docker run --privileged --rm tonistiigi/binfmt --install arm64
docker buildx ls   # should list linux/arm64
docker buildx build --platform linux/arm64 --load \
  -f Dockerfile.xavier-nx \
  -t local/wyoming-voice-match-nx:1.9.1-cuda11.4 \
  --progress=plain .
```

This is an ARM64 Docker build on the x86_64 host under QEMU; Python packages and ARM64 wheels are installed there, not compiled on the NX. The base image is about 11.6 GB uncompressed, so its first pull and transfer take several minutes. The build completed with image ID `sha256:96d84a937c4d99c777cc94ddacf198669bca99df4c22ecc73892626ed3443981`.

The initial image passed import and CUDA checks but failed at model load: `ImportError: cannot import name 'ReduceOp' from 'torch.distributed'`. Adding `patch_speechbrain_xavier.py` to the image fixed it. This is why a Python import check alone is insufficient: start the server and wait until it reports the speaker verifier ready.

## Transfer and deploy

Transfer the completed image from dev-sun to the NX. The working transfer used SSH agent forwarding from M70 and compression:

```sh
ssh -A 10.1.1.95 'set -o pipefail; docker save local/wyoming-voice-match-nx:1.9.1-cuda11.4 | pigz -1 | ssh 10.1.1.80 "pigz -d | docker load"'
```

The NX deployment is the `voice-match` service in `/docker/docker-compose.yaml`. It uses the NVIDIA runtime and all GPUs, host networking, port `10350`, upstream Whisper `tcp://127.0.0.1:10300`, `--device cuda`, and a persistent `/docker/voice-match-data:/data` mount. The existing Whisper service listens on `10300`. Start or replace only Voice Match with:

```sh
cd /docker
docker compose up -d --no-deps --force-recreate voice-match
```

The data volume must contain enrolled `.npy` voiceprints under `/docker/voice-match-data/voiceprints` before startup. The default `require_match=True` was retained. Voiceprints are biometric-derived data: transfer them only with the owner's explicit authorization, and never commit them to Git. In this deployment, the owner authorized copying two existing enrolled voiceprints from M70 to the NX. An empty voiceprints directory caused startup failure; bypass mode was neither used nor enabled.

## Verification

On the NX, the corrected image reported NVIDIA PyTorch CUDA 11.4 and `torch.cuda.is_available() == True`. The running service logs reported two voiceprints loaded, `device=cuda`, `require_match=True`, upstream Whisper language discovery, and `Starting server on tcp://0.0.0.0:10350 → upstream tcp://127.0.0.1:10300`. `ss -ltn` showed both ports 10350 and 10300 listening; the Voice Match container had zero restarts after the corrected image was installed. A live spoken verification request was not tested in this build record.
