# CPU-only ik_llama.cpp

Builds `llama-server` and `llama-bench` from a pinned upstream revision,
with Debian 13 build and runtime stages. Internal llama/ggml
libraries are statically linked; the runtime retains the C++ and OpenMP
libraries. No model, compiler, SSH server, guest agent, or systemd is included.

## Build

From the repository root, **on the target x86-64 CPU**:

```sh
docker build -t ik-llama:cpu ./ik_llama
```

`GGML_NATIVE=ON` intentionally tunes the binaries to the build machine, with
AVX2, AVX-VNNI, and FMA enabled. The CPU must support these instructions.
When using a VM, ensure the hypervisor exposes the required CPU features.
Do not build with CPU emulation or on a different CPU and assume the image
will work on the deployment machine. This is not a portable multi-architecture
image.

The source revision is pinned in the Dockerfile. To deliberately override it:

```sh
docker build --build-arg IK_LLAMA_REVISION=<full-commit-sha> \
  -t ik-llama:cpu ./ik_llama
```

Compilation uses eight jobs; override with `--build-arg BUILD_JOBS=4` if needed.

## Dependency updates

[Renovate](../renovate.json) manages two dependencies in this Dockerfile:

- Debian `trixie-slim`: proposes digest pins for both stages, then updates those
  digests when the tag changes. This does not switch Debian release codenames.
- `IK_LLAMA_REVISION`: updates the pinned full commit SHA to track upstream
  `main`, not just tagged releases. PR creation and normal branch updates are
  limited to midnight to 6am America/Los_Angeles each day, when Renovate runs.
  This batches commits between windows, not a strict one-PR-per-day limit.

Dockerfile dependency updates are enabled only for this image; other Dockerfiles
may be scanned, but their updates are disabled. Caddy's custom manager is unchanged.
APT packages remain unpinned and resolve during each uncached package-install
step; Renovate does not propose individual package updates. Models are external
and are not managed by Renovate.

Updates inherit the repository's existing automerge policy. This image has no
build/publish workflow yet, so the existing CI does not validate or publish it.
Rebuild on the target CPU and test server/benchmark compatibility before
deploying an updated image.

## Run

Download the model separately to `~/model`, then:

```sh
docker run -d --name llama-server --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  --mount type=bind,src="$HOME/model",dst=/models,readonly \
  ik-llama:cpu

docker logs -f llama-server
curl --fail http://127.0.0.1:8080/health
```

The model must be readable by UID/GID `1000:1000`. The default filename is
`Qwen4-35B-A3B-Q4_K_M.gguf`; its name alone
does not verify its provenance or architecture. Models are never downloaded
at build time.

Defaults preserve eight threads, no mmap, runtime repacking, a 32768-token
context, Q8 KV caches, and Jinja templates. Fused MoE is already enabled by
default at the pinned revision; the older `-fmoe` switch is omitted.
Arguments after the image name replace all default server arguments.

The Web UI is at `http://127.0.0.1:8080` and the OpenAI-compatible API is at
`http://127.0.0.1:8080/v1`. The unauthenticated service is published only on
loopback. Use an SSH tunnel or an authenticated reverse proxy for remote
access. Ensure the published host port is not already in use.

Allow sufficient RAM for model weights, repacking, KV cache, and the OS.
Stopping the container frees its process memory. Host power management and
virtual machine resource allocation are configured separately from this image.

## Benchmark

Stop other inference workloads first:

```sh
docker run --rm \
  --mount type=bind,src="$HOME/model",dst=/models,readonly \
  --entrypoint /usr/local/bin/llama-bench \
  ik-llama:cpu \
  -m /models/Qwen4-35B-A3B-Q4_K_M.gguf \
  -t 8 -mmp 0 -rtr 1 -p 512 -n 128
```

The benchmark also uses fused MoE by default.
