#
# Copyright 2021-2025 Software Radio Systems Limited
#
# This file is part of srsRAN
#
# srsRAN is free software: you can redistribute it and/or modify
# it under the terms of the GNU Affero General Public License as
# published by the Free Software Foundation, either version 3 of
# the License, or (at your option) any later version.
#
# srsRAN is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU Affero General Public License for more details.
#
# A copy of the GNU Affero General Public License can be found in
# the LICENSE file in the top-level directory of this distribution
# and at http://www.gnu.org/licenses/.
#

# Build args
################
# OS_VERSION            Ubuntu OS version
# UHD_VERSION           UHD version number
# DPDK_VERSION          DPDK version number
# MARCH                 gcc/clang compatible arch
# NUM_JOBS              Number or empty for all
# EXTRA_CMAKE_ARGS      Extra flags for srsRAN Project

ARG OS_VERSION=24.04
ARG MARCH=native
ARG NUM_JOBS=""

##################
# Stage 1: Build #
##################

FROM ubuntu:$OS_VERSION AS builder

# Adding the complete repo to the context, in /src folder
ADD . /src
# An alternative could be to download the repo
# RUN apt update && apt-get install -y --no-install-recommends git git-lfs ca-certificates
# RUN git clone https://github.com/srsran/srsRAN_Project.git /src

#RUN g++ --version

# Install srsRAN build dependencies
RUN /src/docker/scripts/install_dependencies.sh build && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends git clang



RUN apt-get update && apt-get install -y --no-install-recommends \
    ccache \
    gcc \
    g++

RUN g++ --version

#ARG MARCH
ARG NUM_JOBS

# Compile srsRAN Project and install it in the OS
ARG COMPILER=gcc
ARG EXTRA_CMAKE_ARGS=""
RUN if [ -z "$NUM_JOBS" ]; then NUM_JOBS=$(nproc); fi \
    && \
    /src/docker/scripts/builder.sh -c ${COMPILER} -m "-j${NUM_JOBS} gnb" \
    -DBUILD_TESTING=OFF -DENABLE_UHD=On -DENABLE_ZEROMQ=On -DMARCH=${MARCH} \
    -DCMAKE_CXX_STANDARD=20 \
    -DCMAKE_CXX_STANDARD_REQUIRED=ON \
    -DCMAKE_INSTALL_PREFIX=/opt/srs \
    ${EXTRA_CMAKE_ARGS} /src
RUN cp /src/build/apps/gnb/gnb              /tmp/gnb                       && \
    mkdir -p /opt/srs/bin                                                    && \
    mv /tmp/gnb                             /opt/srs/bin/gnb

################
# Stage 2: Run #
################

FROM ubuntu:$OS_VERSION AS runtime


# Copy srsRAN binaries and libraries installed in previous stage
COPY --from=builder /opt/srs                  /usr/local

# Copy the install dependencies scripts
ADD docker/scripts/install_dependencies.sh      /usr/local/etc/install_srsran_dependencies.sh
# Install srsran and lib runtime dependencies
RUN /usr/local/etc/install_srsran_dependencies.sh run && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends curl ntpdate && \
    apt-get autoremove && apt-get clean && rm -rf /var/lib/apt/lists/*

#RUN ls -lh /opt/srs/share/


#########################################################
# Stage 3: Generate container SPDX and merge build SPDX #
#########################################################

FROM anchore/syft:v1.26.1 AS syft-bin
FROM python:3.11.3-alpine AS spdx-merger
COPY --from=syft-bin  /syft                      /syft
COPY --from=runtime   /                          /rootfs
#COPY --from=builder   /opt/srs/share/srsran.spdx /sbom/srsran.spdx

# Generate SPDX file for the container image
RUN mkdir -p /sbom /usr/local/etc/ && /syft dir:/rootfs -o spdx > /sbom/container.spdx
# Merge the container SPDX with the build SPDX
RUN pip install spdxmerge==0.2.0 && \
    sed -i -e '/def validate(self/,/return messages/ { /messages.append("ExtractedLicense text can not be None"/ { s#messages.append.*#return messages# } }' /usr/local/lib/python3.11/site-packages/spdx/license.py && \
    sed -i -e 's|def write_text_value(tag, value, out):|def write_text_value(tag, value, out):\n    if value is None:\n        return|'  /usr/local/lib/python3.11/site-packages/spdx/writers/tagvalue.py && \
    spdxmerge \
      --docpath /sbom \
      --outpath /usr/local/etc/ \
      --name "srsran-image" \
      --mergetype 1 \
      --author "Software Radio Systems Ltd" \
      --email "srs@srs.io" \
      --docnamespace "https://srs.io/spdxdocs/srsran" \
      --filetype T >/dev/null && \
    sed -i 's/^\(FilesAnalyzed:[[:space:]]*\)True/\1true/; s/^\(FilesAnalyzed:[[:space:]]*\)False/\1false/' /usr/local/etc/merged-SBoM-deep.spdx && \
    sed -i -E 's|^(LicenseID:.*)|\1\nExtractedText: NOASSERTION|' /usr/local/etc/merged-SBoM-deep.spdx && \
    sed -i '/^Relationship:.*#/d' /usr/local/etc/merged-SBoM-deep.spdx

######################################################
# Final Stage: Resume run stage with final SPDX file #
######################################################

FROM runtime
COPY --from=spdx-merger /usr/local/etc/merged-SBoM-deep.spdx /usr/local/etc/srsran_image.spdx
