# syntax=docker/dockerfile:1
#
# Copyright 2026 the original author or authors.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#

# GlassFish 4.1 (Java EE 7) for the glassfish4 scenario test, published to
# ghcr.io/tomdcc/miniprofiler-glassfish4 by .github/workflows/glassfish4-image.yml.
#
# It replaces the official glassfish:4.1 image, abandoned since 2016, which Docker's
# containerd image store (the default from Docker 29) cannot pull: its manifest gives
# the image config the media type application/octet-stream. The layout matches that
# image (GlassFish in /usr/local/glassfish4, the default domain with an admin user and
# no password, started in the foreground), so the test fixture works unchanged.

# Both stages use the same base, so Renovate's digest updates keep them in step.
FROM eclipse-temurin:8-jdk@sha256:79858ffa9e993df822562517e2503ad03efd1743288ebdeeb2ac198e17a522bc AS unpack
# The GlassFish distribution from Maven Central; Central's SHA-1 for it is
# 598f241b064add8624dc43ed266493b66ec40ff7.
ADD --checksum=sha256:18153df1765e91d43ab55d7eb5965aeb77e3a95beb201516332fe9a3a6d8f914 \
    https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/4.1/glassfish-4.1.zip \
    /tmp/glassfish.zip
RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip \
    && unzip -q /tmp/glassfish.zip -d /usr/local

FROM eclipse-temurin:8-jdk@sha256:79858ffa9e993df822562517e2503ad03efd1743288ebdeeb2ac198e17a522bc
LABEL org.opencontainers.image.source="https://github.com/tomdcc/miniprofiler-jvm" \
      org.opencontainers.image.description="GlassFish 4.1 (Java EE 7) for MiniProfiler-JVM scenario tests"
COPY --from=unpack /usr/local/glassfish4 /usr/local/glassfish4
ENV GLASSFISH_HOME=/usr/local/glassfish4
ENV PATH=${GLASSFISH_HOME}/bin:${PATH}
WORKDIR ${GLASSFISH_HOME}
EXPOSE 4848 8080 8181
CMD ["asadmin", "start-domain", "--verbose"]
