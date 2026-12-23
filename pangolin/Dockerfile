# Upstream fosrl/pangolin with current Debian packages.
# Renovate updates the FROM line. The daily build gets new OS package fixes.
# Third-party apt repos in the image (for example the app's own repo) are
# switched off during the upgrade, so only OS packages change.
FROM fosrl/pangolin:1.28.3
RUN set -eu; \
    mkdir -p /tmp/apt-off; \
    find /etc/apt/sources.list.d -type f \( -name '*.list' -o -name '*.sources' \) \
      ! -name 'debian.sources' ! -name 'ubuntu.sources' -exec mv {} /tmp/apt-off/ \; ; \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get -y \
      -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold upgrade; \
    find /tmp/apt-off -type f -exec mv {} /etc/apt/sources.list.d/ \; ; \
    rm -rf /tmp/apt-off /var/lib/apt/lists/*
