# docker-app-gluetun

This project is a Docker-based VPN client configuration using the [qmcgaw/gluetun](https://hub.docker.com/r/qmcgaw/gluetun) Docker image. It's designed to provide secure VPN connectivity for other services running in the same Docker network, particularly for applications like qBittorrent and others that require VPN protection.

## Overview

This Docker Compose configuration sets up a Gluetun VPN container that:
- Uses WireGuard VPN protocol with ProtonVPN service provider
- Provides secure network connectivity for other services
- Includes DNS proxy configuration
- Integrates with Traefik for reverse proxying
- Configures firewall rules for secure access

## Configuration

The service is configured using environment variables defined in the `.env` file:

### VPN Settings
- **VPN Service Provider**: ProtonVPN (WireGuard)
- **VPN Type**: WireGuard
- **Private Key**: Configured via environment variable
- **WireGuard Addresses**: 10.2.0.2/32
- **Server Countries**: Netherlands

### Authentication
- **Control Server Username**: Configured via environment variable
- **Control Server Password**: Configured via environment variable

### Network Configuration
- **Ports**: 
  - 8000: Gluetun Control Server (for managing VPN connections)
- **Network**: Uses Docker network `proxy` (external network)
- **Firewall Holes**: 
  - 192.168.0.10/32 (for LAN access)
  - 172.18.0.0/16 (for Traefik proxy network)

## Services Using This VPN

This Gluetun VPN is designed to be used by other services in the same Docker network, particularly:
- qBittorrent (accessed via `qbittorrent.tosinfletcher.com`)

## Security Features

- Uses WireGuard protocol for secure VPN connectivity
- DNS proxy configuration with specific upstream resolvers
- Firewall rules to control outbound connections
- Authentication for the Gluetun control server
- IPv6 blocking for enhanced privacy
- Health checks to ensure VPN connectivity

## Environment Variables

The following environment variables are used in the configuration:

- `VPN_SERVICE_PROVIDER`: VPN service provider (e.g., protonvpn)
- `VPN_TYPE`: VPN type (e.g., wireguard)
- `WIREGUARD_PRIVATE_KEY`: WireGuard private key for authentication
- `WIREGUARD_ADDRESSES`: WireGuard addresses
- `SERVER_COUNTRIES`: Countries for VPN server selection
- `VPN_PORT_FORWARDING`: Enable port forwarding
- `VPN_PORT_FORWARDING_PROVIDER`: Port forwarding provider
- `GTN_USERNAME`: Username for Gluetun control server
- `GTN_PASSWORD`: Password for Gluetun control server

## Usage

1. Set up the external Docker network `proxy`
2. Configure the `.env` file with your VPN credentials
3. Run `docker-compose up -d` to start the Gluetun service
4. Access the Gluetun control server at `http://localhost:8000`
5. Configure other services to use this network for VPN connectivity

## Health Checks

The container includes a health check that verifies connectivity to `1.1.1.1` (Cloudflare DNS) every minute to ensure the VPN connection is active.

## Integration with Traefik

This Gluetun service is integrated with Traefik for reverse proxying:
- qBittorrent is accessible via `qbittorrent.tosinfletcher.com`
- It uses HTTPS with Cloudflare certificate resolver

## CI/CD Pipeline

This project is deployed automatically via a Jenkins pipeline that ensures high availability and network integrity before updating dependent services.

### Workflow
1. **Deployment**: Pulls the latest images and recreates the Gluetun container using Docker Compose.
2. **VPN Verification**: The pipeline waits for the VPN tunnel to establish by verifying that the public IP is reachable via `ifconfig.me`.
3. **Health Check**: Performs a final status check on the `gluetun` container using `docker inspect`.
4. **Downstream Trigger**: Once verified healthy, it automatically triggers the deployment of the Media Stack (`build-docker-app-media-stack`).

### Notifications
Deployment status (Success/Failure) is reported in real-time via configured webhooks to provide immediate visibility into the network layer's health.

## Resources

- [qmcgaw/gluetun Docker Image](https://hub.docker.com/r/qmcgaw/gluetun)
- [WireGuard VPN](https://www.wireguard.com/)
- [ProtonVPN](https://protonvpn.com/)
- [Traefik](https://traefik.io/)