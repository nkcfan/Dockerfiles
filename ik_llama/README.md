# CPU-only ik_llama.cpp

Builds `llama-server` and `llama-bench` from a pinned upstream revision,
with Debian 13 build and runtime stages. Internal llama/ggml
libraries are statically linked; the runtime retains the C++ and OpenMP
libraries. No model, compiler, SSH server, guest agent, or systemd is included.

## Build

From the repository root, on an x86-64 Docker builder:

```sh
docker build -t ik-llama:cpu ./ik_llama
```

`GGML_NATIVE=OFF` prevents the builder's CPU from determining the instruction
set. AVX, AVX2, AVX-VNNI, FMA, and F16C are explicitly enabled; the deployment
CPU must support them. When using a VM, ensure the hypervisor exposes these
features. The published image is Linux amd64 only, not a generic x86-64 or
multi-architecture image.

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

Updates inherit the repository's existing automerge policy and run the image
build and runtime packaging checks before the shared `image-checks` gate can pass.

## GitHub Packages

[The workflow](../.github/workflows/ik-llama.yml) is called by the shared image
workflow on PRs and pushes to `main`, and also supports manual dispatch:

- PRs build Linux amd64 and verify image architecture, the non-root user, absence
  of build tools, and shared-library resolution for both binaries without
  registry credentials or publishing. The binaries are not executed because
  hosted runners do not guarantee AVX-VNNI support; inference needs validation
  on a compatible CPU.
- Main builds export the checked image, then a separate job publishes that exact
  image using `GITHUB_TOKEN` with `packages: write`. No extra secret is needed.
- Tags are `ghcr.io/<owner>/ik_llama:latest`, the full repository commit SHA,
  and `<sha>-run-<run-id>-<attempt>`. Retries may overwrite the commit tag.
  Rerunning an old main workflow can move `latest` backward.

The package appears only after the first successful publication following
merge. Make the GHCR package public in its package settings for anonymous pulls;
new packages may be private even when the repository is public.

```sh
docker pull ghcr.io/<owner>/ik_llama:latest
```

Replace `ik-llama:cpu` in the run and benchmark commands below with that image
to use the published build. Keep model files outside the image. Verify inference
with your model and CPU before relying on an unattended deployment.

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
