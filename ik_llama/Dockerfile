FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0 AS build

ARG IK_LLAMA_REVISION=29158b37a74d7cc2680818021b91224fb9968d26
ARG BUILD_JOBS=8

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential ca-certificates cmake git libcurl4-openssl-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN git init . \
    && git remote add origin https://github.com/ikawrakow/ik_llama.cpp.git \
    && git fetch --depth 1 origin "${IK_LLAMA_REVISION}" \
    && git checkout --detach FETCH_HEAD

RUN cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_SHARED_LIBS=OFF \
        -DGGML_NATIVE=OFF \
        -DGGML_AVX=ON \
        -DGGML_AVX2=ON \
        -DGGML_AVXVNNI=ON \
        -DGGML_FMA=ON \
        -DGGML_F16C=ON \
        -DLLAMA_BUILD_TESTS=OFF \
    && cmake --build build --parallel "${BUILD_JOBS}" \
        --target llama-server llama-bench

FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0 AS runtime

RUN apt-get update \
    && apt-get install -y --no-install-recommends libgomp1 libstdc++6 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /src/build/bin/llama-server /usr/local/bin/llama-server
COPY --from=build /src/build/bin/llama-bench /usr/local/bin/llama-bench

WORKDIR /models
USER 1000:1000
EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/llama-server"]
CMD ["-m", "/models/Qwen4-35B-A3B-Q4_K_M.gguf", "-t", "8", "--no-mmap", "-rtr", "-c", "32768", "-ctk", "q8_0", "-ctv", "q8_0", "--jinja", "--host", "0.0.0.0", "--port", "8080"]
