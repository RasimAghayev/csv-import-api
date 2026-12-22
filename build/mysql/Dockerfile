# The database image of the compose stack of csv-import-api.
#
# The service builds from this file instead of pointing at a registry image
# (R91). The base image is pinned by digest.

FROM mysql:26.10@sha256:fc2e8fbc84d4faa389a761fa6033df1b4a40b21b4dc50b69eb5c2a8b0ac8adc3

# The data directory is a bind mount from var/mysql, so the permissions of the
# mount point are set on the host side.
WORKDIR /var/lib/mysql
