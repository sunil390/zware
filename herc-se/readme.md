# HERC SE Configuration on AlmaLinux 12th Dec 2026

## Setup.

1. sudo mkdir -p /var/lib/podman-sunil390
2. sudo chown -R sunil390:sunil390 /var/lib/podman-sunil390
3.
```
cat <<'EOF' > ~/.config/containers/storage.conf
[storage]
driver = "overlay"
runroot = "/run/user/1000/containers"
graphroot = "/var/lib/podman-sunil390/storage"
EOF
```
5.
```
cat <<'EOF' > ~/.config/containers/containers.conf
[engine]
runtime = "crun"
[engine.runtimes]
crun = ["/usr/bin/crun"]
EOF
```
6. sudo dnf install -y podman-docker
7. sudo dnf install -y podman-compose
8. docker compose -f container/compose.yaml up -d --build
9. docker compose -f container/compose.yaml logs -f setup
