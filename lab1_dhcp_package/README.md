# Lab 1 – Containers and Softwarisation: DHCP VNF

## Folder contents

This lab package contains the basic files needed to build and run a simple DHCP server as a containerised virtual network function (VNF):

- `Dockerfile`: builds the DHCP server container image
- `dhcpd.conf`: configuration file for the DHCP server

## Learning goal

The purpose of this exercise is to understand how a traditional network service can be packaged as a software-based network function using Docker. This prepares the ground for later labs involving softwarised 5G components such as OAI, O-RAN, and Open5GS.

## Build the Docker image

Open a terminal in this folder and run:

```bash
docker build -t dhcp-vnf .
```

## Run the container

Start the container with:

```bash
docker run --name dhcp-server dhcp-vnf
```

## Inspect the container

Useful commands:

```bash
docker ps
docker logs dhcp-server
docker inspect dhcp-server
```

## Exercise 1

1. Build the image using the provided `Dockerfile`
2. Run the DHCP server container
3. Verify that the container is running
4. Inspect the logs
5. Explain why this setup can be considered a simple VNF

## Exercise 2

Modify `dhcpd.conf` so that the DHCP server uses a different subnet and address range.

Suggested changes:

- change the subnet from `192.168.100.0/24` to `10.10.0.0/24`
- change the DHCP pool range
- change the router IP
- change the DNS servers
- reduce the lease time

Then rebuild and rerun the image.

Example commands:

```bash
docker build -t dhcp-vnf-custom .
docker run --name dhcp-server-custom dhcp-vnf-custom
```

## Reflection questions

1. What is the role of the `Dockerfile`?
2. Why is `dhcpd.conf` needed?
3. What is the benefit of packaging the DHCP server in a container?
4. How does this relate to softwarisation in modern telecom networks?
5. How could a similar approach be used for 5G core or RAN components?
