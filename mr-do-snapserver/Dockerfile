# syntax=docker/dockerfile:1

# Same Alpine release as the image in production and as the patch test, not `latest`
ARG ALPINE_VERSION=3.24

# ============================================================
# Stage 1: build snapserver
# ============================================================
FROM alpine:${ALPINE_VERSION} AS snapserver
# Full commit hash, not a branch: `develop` moves, and the patch below is made for this commit
ARG SNAPCAST_COMMIT=4fed179e177b251c67326e7b62a25c8d8fb2d1a9

RUN apk add --no-cache \
        alsa-lib-dev \
        avahi-dev \
        bash \
        boost-dev \
        build-base \
        ccache \
        cmake \
        expat-dev \
        flac-dev \
        git \
        libvorbis-dev \
        opus-dev \
        soxr-dev \
        libstdc++ \
        openssl-dev

COPY patches/late-read.patch /late-read.patch

# `git apply` stops the build when the patch does not fit. The patch hash goes into the image tag,
# so a patched image never gets the tag of an unpatched one (0.35.0-4fed179).
RUN git init -q snapcast && \
    cd snapcast && \
    git fetch -q --depth 1 https://github.com/snapcast/snapcast.git "${SNAPCAST_COMMIT}" && \
    git checkout -q FETCH_HEAD && \
    git apply --verbose /late-read.patch && \
    echo "$(git rev-parse --short=7 HEAD)-p$(sha256sum /late-read.patch | cut -c1-8)" > /snapcast-commit && \
    cmake -S . -B build \
        -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
        -DBUILD_WITH_PULSE=OFF \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_CLIENT=OFF && \
    cmake --build build --parallel "$(nproc)"

# ============================================================
# Stage 2: fetch snapweb UI
# ============================================================
FROM alpine:${ALPINE_VERSION} AS snapweb
ARG SNAPWEB_VERSION=v0.9.3

RUN apk add --no-cache wget unzip && \
    wget -q https://github.com/snapcast/snapweb/releases/download/${SNAPWEB_VERSION}/snapweb.zip && \
    mkdir -p /usr/share/snapserver/snapweb/ && \
    unzip -d /usr/share/snapserver/snapweb/ snapweb.zip

# ============================================================
# Stage 3: final runtime image
# ============================================================
FROM alpine:${ALPINE_VERSION} AS mr-do-snapserver
LABEL maintainer="riemerk"

RUN apk add --no-cache \
        libflac \
        alsa-lib \
        avahi-libs \
        musl \
        libexpat \
        libgcc \
        libogg \
        opus \
        soxr \
        openssl \
        libstdc++ \
        libvorbis

COPY --from=snapserver snapcast/bin/snapserver /usr/local/bin/
COPY --from=snapweb    /usr/share/snapserver/snapweb /usr/share/snapserver/snapweb
COPY --from=snapserver /snapcast-commit /usr/share/snapserver/snapcast-commit

ENV DEVICE_NAME=mr-do-snapserver

EXPOSE 1704/tcp 1705/tcp 1780/tcp

ENTRYPOINT ["snapserver"]
