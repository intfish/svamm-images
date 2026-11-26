# building (docker):
# docker build -t 127.0.0.1:<registry_port>/intfish/dev:<tag> dev
# docker push 127.0.0.1:<registry_port>/intfish/dev:<tag>
#
# building (svamm):
# svm image build ./dev --name intfish/dev:latest
#
# ~/.config/svamm/config.toml:
# images.vm = "127.0.0.1:<registry_port>/intfish/dev:<tag>"

ARG SVAMM_BASE_IMAGE=ghcr.io/intfish/svamm-images/svamm:latest
FROM ${SVAMM_BASE_IMAGE}

USER root

# build toolchain
RUN apt-get update && \
	apt-get install -y \
		build-essential \
		btop \
		clang \
		cmake \
		gnupg \
		htop \
		libcap-ng-dev \
		libpq5 \
		libpq-dev \
		libssl-dev \
		postgresql-client \
		python3-dev \
		python3-pip \
		unzip \
	&& rm -rf /var/lib/apt/lists/*

USER agent

# rust
RUN curl https://sh.rustup.rs -sSf | sh -s -- -y
ENV PATH="/home/agent/.cargo/bin:${PATH}"
RUN rustup component add rustfmt clippy

RUN cat <<EOT > "$HOME/.config/gitignore"
# global ignores
svamm.json
opencode.json
EOT
RUN git config --global core.excludesFile '~/.config/gitignore'

# tools from nix
RUN nix --extra-experimental-features 'nix-command flakes' profile add \
	nixpkgs#zig \
	nixpkgs#lua nixpkgs#lua-language-server

WORKDIR /home/agent
