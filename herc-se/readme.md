# HERC SE Configuration on AlmaLinux 12th Dec 2026

## Setup.

1. sudo mkdir -p /var/lib/podman-sunil390
2. sudo chown -R sunil390:sunil390 /var/lib/podman-sunil390
3. git clone -b docker-dev https://github.com/vinatron/HERC-SE.git && cd HERC-SE
```
cat <<'EOF' > ~/.config/containers/storage.conf
[storage]
driver = "overlay"
runroot = "/run/user/1000/containers"
graphroot = "/var/lib/podman-sunil390/storage"
EOF
```
4.
```
cat <<'EOF' > ~/.config/containers/containers.conf
[engine]
runtime = "crun"
compose_warning_logs = false

[engine.runtimes]
crun = ["/usr/bin/crun"]
EOF
```
5. sudo dnf install -y podman-docker
6. sudo dnf install -y podman-compose
7. docker compose -f container/compose.yaml up -d --build
8. docker compose -f container/compose.yaml logs -f setup
```
autosetup: se1: Support Element set up for CPC 03E5DE (2818-M05, serial 03E5DE)
autosetup: se1: image profile LINUX01 created
autosetup: se1: OSA-ICC configuration of LINUX01 channel 07 activated
autosetup: se1: OSA-ICC 3215 configuration of LINUX01 channel 0D activated
autosetup: se2: Support Element set up for CPC 0714C7 (2828-H06, serial 0714C7)
autosetup: se2: image profile LINUX01 created
autosetup: se2: OSA-ICC configuration of LINUX01 channel 07 activated
autosetup: se2: OSA-ICC 3215 configuration of LINUX01 channel 0D activated
autosetup: hmc: Hardware Management Console set up
autosetup: hmc: object definition for 03E5DE added
autosetup: hmc: object definition for 0714C7 added
autosetup: hmc: shared volume SHR100 created
autosetup: hmc: Shared DASD Server with device 0C00 for LINUX01 of each CPC started
autosetup: storage: storage console set up (IBM.2107-75APTVG); admin's password is STORAGE_PASSWORD
autosetup: storage: DS8884: CKD pools P0 and P1, LCUs 80 and 81, volumes 8000-8003 (10017 cylinders) and 8100-8101 (3390-3)
autosetup: se1: storage system DS01 defined (6 volumes)
autosetup: se2: storage system DS01 defined (6 volumes)
autosetup: tape: tape library console set up (TS7760-B430A); admin's password is TAPE_PASSWORD
autosetup: tape: scratch volumes L00000-L00019 inserted
autosetup: tape: physical library TS4500-0F530 on, cartridges JE0001-JE0008 inserted
autosetup: se1: tape library TL01 defined
autosetup: se2: tape library TL01 defined
autosetup: done. Log on as SYSPROG or OPERATOR to operate, ACSADMIN for users and definitions; the storage console as admin (STORAGE_PASSWORD); the tape library console as admin (TAPE_PASSWORD).
```
9. docker compose -f container/compose.yaml stop
10. docker compose -f container/compose.yaml up -d
11. sudo touch /etc/containers/nodocker
```
cat <<'EOF' >> ~/.config/containers/containers.conf

[engine.compose]
compose_warning_logs = false
EOF
```
12. docker compose -f container/compose.yaml exec storage /app/dscli -hmc1 localhost -user admin -passwd passw0rd
