ARG TAG

FROM ghcr.io/cybozu/ubuntu:${TAG}

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        git \
        jq \
        libreadline-dev \
        libssl-dev \
        openssh-client \
    && rm -rf /var/lib/apt/lists/*

ARG TARGETARCH
ARG GH_VERSION=2.106.0

RUN set -eux; \
    archive="gh_${GH_VERSION}_linux_${TARGETARCH}.tar.gz"; \
    base_url="https://github.com/cli/cli/releases/download/v${GH_VERSION}"; \
    case "${TARGETARCH}" in \
        amd64) checksum="a476449fa9625413c54a3734eded62e9e480e49f421ff08e7f3b3879c059a033" ;; \
        arm64) checksum="5e8a0c51e1a8345f36bd0b8bb88604b6a5388df16f3ab3e3b9b6d794fa223a67" ;; \
        *) echo "unsupported TARGETARCH: ${TARGETARCH}"; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/gh.tgz "${base_url}/${archive}"; \
    echo "${checksum}  /tmp/gh.tgz" | sha256sum -c -; \
    tar -C /tmp -xzf /tmp/gh.tgz; \
    cp /tmp/gh_${GH_VERSION}_linux_${TARGETARCH}/bin/gh /usr/local/bin; \
    mkdir -p /usr/share/doc/gh; \
    cp /tmp/gh_${GH_VERSION}_linux_${TARGETARCH}/LICENSE /usr/share/doc/gh/LICENSE; \
    rm -rf /tmp/gh_${GH_VERSION}_linux_${TARGETARCH} /tmp/gh.tgz
# Disable gh telemetry: https://cli.github.com/telemetry
ENV GH_TELEMETRY=false
ENV DO_NOT_TRACK=true

CMD ["/bin/bash"]
