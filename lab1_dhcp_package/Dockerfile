FROM ubuntu:22.04

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y isc-dhcp-server && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

COPY dhcpd.conf /etc/dhcp/dhcpd.conf

CMD ["dhcpd", "-4", "-f", "--no-pid", "-cf", "/etc/dhcp/dhcpd.conf"]
