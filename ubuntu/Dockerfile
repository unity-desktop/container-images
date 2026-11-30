# syntax=docker/dockerfile:1.28

FROM mkosi-image AS rootfs

SHELL ["/bin/bash", "-euxo", "pipefail", "-c"]

RUN --security=insecure \
    --mount=type=bind,from=distro,target=/src/ubuntu \
    --mount=type=bind,from=release,target=/src/release \
    ["mkosi", "-C", "/src/ubuntu", "--include=/src/release", "build"]

FROM scratch AS base

SHELL ["/bin/bash", "-euxo", "pipefail", "-c"]

COPY --link --from=rootfs /out/rootfs/ /
COPY --link unity.asc /etc/apt/keyrings/unity.asc

ARG SUITE

COPY <<-EOT /etc/apt/sources.list.d/unity.sources
	Types: deb
	URIs: oci://ghcr.io/unity-desktop/ubuntu:${SUITE}
	Suites: ${SUITE}
	Components: main
	Signed-By: /etc/apt/keyrings/unity.asc
EOT

ENTRYPOINT ["tini", "--"]
CMD ["bash"]

FROM base AS builder

# hadolint ignore=DL3008
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt/lists,sharing=locked \
    --mount=type=tmpfs,target=/var/log <<-EOT
    apt-get update
    apt-get install -y --no-install-recommends \
        build-essential debhelper devscripts equivs pkgconf \
        lintian eatmydata ca-certificates git \
        apt-transport-oci apt-utils oras aptly
EOT

# Local apt repository: indexed on every apt-get update, pinned above the archive.
RUN mkdir -p /var/cache/local-repository

COPY <<-EOT /etc/apt/sources.list.d/local.sources
	Types: deb
	URIs: file:/var/cache/local-repository
	Suites: ./
	Trusted: yes
EOT

COPY <<-EOT /etc/apt/apt.conf.d/50local-repository
	APT::Update::Pre-Invoke {
	  "cd /var/cache/local-repository && apt-ftparchive packages . > Packages && apt-ftparchive -o APT::FTPArchive::Release::Origin=local -o APT::FTPArchive::Release::Label=local release . > Release";
	};
EOT

COPY <<-EOT /etc/apt/preferences.d/local.pref
	Package: *
	Pin: release o=local
	Pin-Priority: 900
EOT
