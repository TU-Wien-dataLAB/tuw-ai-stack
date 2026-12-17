# syntax=docker/dockerfile:1.6
#
# This Dockerfile is used to build the OGX container image for the TU Wien AI distribution.
# Example:
# docker build \
#   -f utils/ogx-distribution/Dockerfile \
#   --build-arg DISTRO_NAME=tuw-ai \
#   --tag tu-wien-datalab/ogx:tuw-ai .

# OGX >= 2.0.0 requires Python >=3.13,<3.15
ARG PYTHON_VERSION=3.13
ARG BASE_IMAGE=python:${PYTHON_VERSION}-slim
FROM ${BASE_IMAGE}

ARG PYTHON_VERSION

ARG INSTALL_MODE="pypi"
ARG OGX_DIR="/workspace"
ARG OGX_CLIENT_DIR=""
# OGX_PYPI_VERSION from https://github.com/TU-Wien-dataLAB/tuw-ai-stack/settings/variables/actions
ARG PYPI_VERSION=""
ARG TEST_PYPI_VERSION=""
ARG KEEP_WORKSPACE=""
ARG DISTRO_NAME="tuw-ai"
ARG RUN_CONFIG_PATH=""
ARG UV_HTTP_TIMEOUT=500
ARG UV_EXTRA_INDEX_URL=""
ARG UV_INDEX_STRATEGY=""
ARG PIP_CONSTRAINT_FILE=""
ENV UV_HTTP_TIMEOUT=${UV_HTTP_TIMEOUT}
ENV PYTHONDONTWRITEBYTECODE=1
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /app

RUN set -eux; \
    if command -v dnf >/dev/null 2>&1; then \
        dnf -y update && \
        dnf install -y iputils git net-tools wget \
            vim-minimal python${PYTHON_VERSION} python${PYTHON_VERSION}-pip python${PYTHON_VERSION}-wheel \
            python${PYTHON_VERSION}-setuptools python${PYTHON_VERSION}-devel gcc gcc-c++ make && \
        ln -sf /usr/bin/pip${PYTHON_VERSION} /usr/local/bin/pip && \
        ln -sf /usr/bin/python${PYTHON_VERSION} /usr/local/bin/python && \
        dnf clean all; \
    elif command -v apt-get >/dev/null 2>&1; then \
        apt-get update && \
        apt-get install -y --no-install-recommends \
            iputils-ping net-tools iproute2 dnsutils telnet \
            curl wget git procps psmisc lsof traceroute bubblewrap \
            gcc g++ && \
        rm -rf /var/lib/apt/lists/*; \
    else \
        echo "Unsupported base image: expected dnf or apt-get" >&2; \
        exit 1; \
    fi

RUN pip install --no-cache uv
ENV UV_SYSTEM_PYTHON=1

ENV INSTALL_MODE=${INSTALL_MODE}
ENV OGX_DIR=${OGX_DIR}
ENV OGX_CLIENT_DIR=${OGX_CLIENT_DIR}
ENV PYPI_VERSION=${PYPI_VERSION}
ENV TEST_PYPI_VERSION=${TEST_PYPI_VERSION}
ENV KEEP_WORKSPACE=${KEEP_WORKSPACE}
ENV DISTRO_NAME=${DISTRO_NAME}
ENV RUN_CONFIG_PATH=${RUN_CONFIG_PATH}

# Copy the repository so editable installs and run configurations are available.
COPY . /workspace

# Install the client package if it is provided
# NOTE: this is installed before ogx since ogx depends on ogx-client-python
# Unset UV index env vars to ensure we only use PyPI for the client
RUN set -eux; \
    unset UV_EXTRA_INDEX_URL UV_INDEX_STRATEGY; \
    if [ -n "$OGX_CLIENT_DIR" ]; then \
        if [ ! -d "$OGX_CLIENT_DIR" ]; then \
            echo "OGX_CLIENT_DIR is set but $OGX_CLIENT_DIR does not exist" >&2; \
            exit 1; \
        fi; \
        uv pip install --no-cache -e "$OGX_CLIENT_DIR"; \
    fi;

# Install ogx
# Use UV_EXTRA_INDEX_URL inline only for editable install with RC dependencies
RUN set -eux; \
    SAVED_UV_EXTRA_INDEX_URL="${UV_EXTRA_INDEX_URL:-}"; \
    SAVED_UV_INDEX_STRATEGY="${UV_INDEX_STRATEGY:-}"; \
    unset UV_EXTRA_INDEX_URL UV_INDEX_STRATEGY; \
    if [ "$INSTALL_MODE" = "editable" ]; then \
        if [ ! -d "$OGX_DIR" ]; then \
            echo "INSTALL_MODE=editable requires OGX_DIR to point to a directory inside the build context" >&2; \
            exit 1; \
        fi; \
        if [ -n "$SAVED_UV_EXTRA_INDEX_URL" ] && [ -n "$SAVED_UV_INDEX_STRATEGY" ]; then \
            UV_EXTRA_INDEX_URL="$SAVED_UV_EXTRA_INDEX_URL" UV_INDEX_STRATEGY="$SAVED_UV_INDEX_STRATEGY" \
                uv pip install --no-cache -e "$OGX_DIR"; \
        else \
            uv pip install --no-cache -e "$OGX_DIR"; \
        fi; \
    elif [ "$INSTALL_MODE" = "test-pypi" ]; then \
        uv pip install --no-cache fastapi libcst; \
        if [ -n "$TEST_PYPI_VERSION" ]; then \
            uv pip install --no-cache --extra-index-url https://test.pypi.org/simple/ --index-strategy unsafe-best-match "ogx==$TEST_PYPI_VERSION"; \
        else \
            uv pip install --no-cache --extra-index-url https://test.pypi.org/simple/ --index-strategy unsafe-best-match ogx; \
        fi; \
    else \
        if [ -n "$PYPI_VERSION" ]; then \
            uv pip install --no-cache "ogx==$PYPI_VERSION"; \
        else \
            uv pip install --no-cache ogx; \
        fi; \
    fi;

# Copy the custom distribution (e.g. tuw-ai) into the installed ogx package,
# resolving site-packages from the interpreter instead of hardcoding the Python version
RUN set -eux; \
    if [ -d "/workspace/$DISTRO_NAME" ]; then \
        distros_dir="$(python -c 'import ogx.distributions, os; print(os.path.dirname(ogx.distributions.__file__))')"; \
        rm -rf "$distros_dir/$DISTRO_NAME"; \
        cp -r "/workspace/$DISTRO_NAME" "$distros_dir/$DISTRO_NAME"; \
    fi

# Install the dependencies for the distribution
# Explicitly unset UV index env vars to ensure we only use PyPI for distribution deps
RUN set -eux; \
    unset UV_EXTRA_INDEX_URL UV_INDEX_STRATEGY; \
    if [ -n "$PIP_CONSTRAINT_FILE" ] && [ -f "$PIP_CONSTRAINT_FILE" ]; then \
        export UV_CONSTRAINT="$PIP_CONSTRAINT_FILE"; \
    fi; \
    if [ -z "$DISTRO_NAME" ]; then \
        echo "DISTRO_NAME must be provided" >&2; \
        exit 1; \
    fi; \
    deps="$(ogx stack list-deps "$DISTRO_NAME")"; \
    if [ -n "$deps" ]; then \
        printf '%s\n' "$deps" | xargs -L1 uv pip install --no-cache; \
    fi

# Install OpenTelemetry auto-instrumentation support
RUN set -eux; \
    pip install --no-cache opentelemetry-distro opentelemetry-exporter-otlp; \
    opentelemetry-bootstrap -a install

# Pre-cache tiktoken cl100k_base encoding at build time so the server never
# attempts a runtime download to openaipublic.blob.core.windows.net.
# This is required for air-gapped / disconnected-cluster deployments.
ENV TIKTOKEN_CACHE_DIR="/.cache/tiktoken"
RUN pip install --no-cache tiktoken && \
    mkdir -p /.cache/tiktoken && \
    python -c "import tiktoken; tiktoken.get_encoding('cl100k_base')"

# Cleanup
RUN set -eux; \
    pip uninstall -y uv; \
    should_remove=1; \
    if [ -n "$KEEP_WORKSPACE" ]; then should_remove=0; fi; \
    if [ "$INSTALL_MODE" = "editable" ]; then should_remove=0; fi; \
    case "$RUN_CONFIG_PATH" in \
        /workspace*) should_remove=0 ;; \
    esac; \
    if [ "$should_remove" -eq 1 ] && [ -d /workspace ]; then rm -rf /workspace; fi

RUN cat <<'EOF' >/usr/local/bin/ogx-entrypoint.sh
#!/bin/sh
set -e

# Enable OpenTelemetry auto-instrumentation if any OTEL_* variable is set
CMD_PREFIX=""
if env | grep -q '^OTEL_'; then
  CMD_PREFIX="opentelemetry-instrument"
  # Disable low-level DB driver instrumentation to prevent duplicate spans
  # when SQLAlchemy ORM instrumentation is also active (known OTel issue).
  export OTEL_PYTHON_DISABLED_INSTRUMENTATIONS="${OTEL_PYTHON_DISABLED_INSTRUMENTATIONS:+$OTEL_PYTHON_DISABLED_INSTRUMENTATIONS,}asyncpg,sqlite3"
fi

if [ -n "$RUN_CONFIG_PATH" ] && [ -f "$RUN_CONFIG_PATH" ]; then
  exec $CMD_PREFIX ogx run "$RUN_CONFIG_PATH" "$@"
fi

if [ -n "$DISTRO_NAME" ]; then
  exec $CMD_PREFIX ogx run "$DISTRO_NAME" "$@"
fi

exec $CMD_PREFIX ogx run "$@"
EOF
RUN chmod +x /usr/local/bin/ogx-entrypoint.sh

RUN mkdir -p /.ogx /.cache && chmod -R g+rw /app /.ogx /.cache

ENTRYPOINT ["/usr/local/bin/ogx-entrypoint.sh"]
