ARG TAG

FROM ghcr.io/cybozu/ubuntu:${TAG}

RUN apt-get update && apt-get install -y --no-install-recommends \
        apache2-utils \
        bash-completion \
        bind9-dnsutils \
        binutils \
        bsdmainutils \
        conntrack \
        expect \
        file \
        gdb \
        iperf3 \
        iproute2 \
        iputils-ping \
        jq \
        less \
        lsb-release \
        lv \
        moreutils \
        mysql-client \
        net-tools \
        openssh-client \
        perl-modules \
        python3-requests \
        rclone \
        rsync \
        s3cmd \
        smartmontools \
        socat \
        sqlite3 \
        strace \
        sysstat \
        tcpdump \
        telnet \
        traceroute \
        unzip \
        vim \
    && rm -rf /var/lib/apt/lists/*

ARG TARGETARCH
ARG AWSCLI_VERSION=2.43.2
RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64) aws_arch="x86_64"; aws_checksum="2202f3325020120d15bb607616addab35844abc415ed948a325aa8d6b634b705" ;; \
        arm64) aws_arch="aarch64"; aws_checksum="52e04e8ca1543c04096cbea59e5cad719b7f3fbefe78745ada59eab35cee1a04" ;; \
        *) echo "unsupported TARGETARCH: ${TARGETARCH}"; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/awscliv2.zip "https://awscli.amazonaws.com/awscli-exe-linux-${aws_arch}-${AWSCLI_VERSION}.zip"; \
    echo "${aws_checksum}  /tmp/awscliv2.zip" | sha256sum -c -; \
    unzip -q /tmp/awscliv2.zip -d /tmp; \
    /tmp/aws/install --bin-dir /usr/local/bin --install-dir /usr/local/aws-cli --update; \
    rm -rf /tmp/aws /tmp/awscliv2.zip

RUN setcap -r /usr/bin/ping

ARG TARGETARCH
ARG GRPCURL_VERSION=1.9.3
RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64) arch="x86_64"; checksum="a926b62a85787ccf73ef8736b3ae554f1242e39d92bb8767a79d6dd23b11d1d5" ;; \
        arm64) arch="arm64"; checksum="b20a00c1cb82ab81ec32696766d4076e99b4cb5ca0823a71767ba64dbea0f263" ;; \
        *) echo "unsupported TARGETARCH: ${TARGETARCH}"; exit 1 ;; \
    esac; \
    base_url="https://github.com/fullstorydev/grpcurl/releases/download/v${GRPCURL_VERSION}"; \
    archive="grpcurl_${GRPCURL_VERSION}_linux_${arch}.tar.gz"; \
    curl -fsSL -o /tmp/grpcurl.tgz "${base_url}/${archive}"; \
    echo "${checksum}  /tmp/grpcurl.tgz" | sha256sum -c -; \
    tar -C /tmp -xzf /tmp/grpcurl.tgz grpcurl LICENSE; \
    install -m 0755 /tmp/grpcurl /usr/local/bin/grpcurl; \
    mkdir -p /usr/local/grpcurl; \
    install -m 0644 /tmp/LICENSE /usr/local/grpcurl/LICENSE; \
    rm -f /tmp/grpcurl /tmp/LICENSE /tmp/grpcurl.tgz

ARG CRANE_VERSION=0.22.1
RUN set -eux; \
    case "${TARGETARCH}" in \
        amd64) crane_arch="x86_64"; checksum="0ab7a1d6932a213aed964ce97666c3077fe691c8606413674a8b3e0b9ec4cda0" ;; \
        arm64) crane_arch="arm64"; checksum="898c0cff975f898a33e8c4580bdafb0e7c02c7faa33374e946762f97c4ab7110" ;; \
        *) echo "unsupported TARGETARCH: ${TARGETARCH}"; exit 1 ;; \
    esac; \
    base_url="https://github.com/google/go-containerregistry/releases/download/v${CRANE_VERSION}"; \
    archive="go-containerregistry_Linux_${crane_arch}.tar.gz"; \
    curl -fsSL -o /tmp/crane.tgz "${base_url}/${archive}"; \
    echo "${checksum}  /tmp/crane.tgz" | sha256sum -c -; \
    tar -C /tmp -xzf /tmp/crane.tgz; \
    install -m 0755 /tmp/crane /usr/local/bin/crane; \
    mkdir -p /usr/local/go-containerregistry; \
    install -m 0644 /tmp/LICENSE /usr/local/go-containerregistry/LICENSE; \
    rm -f /tmp/crane /tmp/LICENSE /tmp/crane.tgz

RUN adduser --disabled-password --gecos "" --uid 10000 cybozu

CMD ["/bin/bash"]
