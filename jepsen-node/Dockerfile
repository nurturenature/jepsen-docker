# See https://salsa.debian.org/jgoerzen/docker-debian-base
# See https://hub.docker.com/r/jgoerzen/debian-base-standard
FROM jgoerzen/debian-base-minimal AS debian-addons
FROM debian:trixie-slim AS jepsen-node

COPY --from=debian-addons /usr/local/preinit/ /usr/local/preinit/
COPY --from=debian-addons /usr/local/bin/ /usr/local/bin/
COPY --from=debian-addons /usr/local/debian-base-setup/ /usr/local/debian-base-setup/

RUN run-parts --exit-on-error --verbose /usr/local/debian-base-setup

ENV container=docker
STOPSIGNAL SIGRTMIN+3

ENV DEBIAN_FRONTEND=noninteractive

# keep Debian up to date
RUN apt-get -qy update && \
    apt-get -qy upgrade

# Basic system stuff
RUN apt-get -qy update && \
    apt-get -qy install \
    apt-transport-https apt-utils

# Install packages
RUN apt-get -qy update && \
    apt-get -qy install \
    dos2unix openssh-server pwgen

# Install Jepsen deps
RUN apt-get -qy update && \
    apt-get -qy install \
    build-essential bzip2 ca-certificates curl dirmngr dnsutils faketime iproute2 iptables iputils-ping logrotate lsb-release man man-db netcat-openbsd net-tools ntpsec-ntpdate psmisc python3 rsyslog sudo tar tcpdump unzip vim wget

# prep for jepsen.lazyfs
ARG REPO_URL=https://github.com/dsrhaslab/lazyfs.git
ARG REPO_DIR=/opt/jepsen/lazyfs
ARG REPO_COMMIT=0.3.0
RUN apt-get -qy update && \
    apt-get -qy install \
    cmake libfuse3-dev libfuse3-4 fuse3 g++ git
RUN git clone ${REPO_URL} ${REPO_DIR}
WORKDIR ${REPO_DIR}
RUN git fetch
RUN git checkout ${REPO_COMMIT} 
RUN git clean -fx
RUN cd libs/libpcache && ./build.sh
RUN cd lazyfs         && ./build.sh

# Configure SSHD
RUN sed -i "s/#PermitRootLogin prohibit-password/PermitRootLogin yes/g" /etc/ssh/sshd_config

# Enable SSH server
ENV DEBBASE_SSH=enabled

# setup script to be run at boot
ADD ./jepsen-setup.sh /usr/local/bin/jepsen-setup.sh
RUN chmod +x /usr/local/bin/jepsen-setup.sh

# setup done by systemd
ADD ./jepsen-setup.service /etc/systemd/system/jepsen-setup.service
RUN systemctl enable jepsen-setup.service

ENV ROOT_PASS=root
ADD ./root.password /jepsen/root.password
RUN passwd root < /jepsen/root.password

EXPOSE 22

# mark the version of Jepsen installed in this image
ARG JEPSEN_VERSION=0.3.16
RUN mkdir -p /opt/jepsen
RUN echo "${JEPSEN_VERSION}" > /opt/jepsen/VERSION

ENTRYPOINT [ "/usr/local/bin/boot-debian-base" ]
