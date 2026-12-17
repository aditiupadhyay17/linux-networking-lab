# Linux Server and Networking Practice Lab

Environment: Ubuntu (WSL), Bash, Docker, Nginx

## What I practiced
- File permissions: chmod, chown
- Process monitoring: ps, top, kill
- Disk and memory: df, du, free
- Logs: grep, tail -f
- Docker: Nginx container, Docker Compose, curl verification
- Networking: ping, nslookup, traceroute, ss

## Troubleshooting flow I used
ping 127.0.0.1 -> ping 8.8.8.8 -> ping domain (DNS test) -> check service/container status -> read logs

## Issues I fixed
- WSL install failed with a DNS name-resolution error
- Docker permission denied on the socket (used sudo / docker group)
