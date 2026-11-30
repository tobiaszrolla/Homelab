# Jellyfin

Instaluje na kontenerze z obrazem debiana https://jellyfin.org/docs/general/installation/linux

```bash
curl -s https://repo.jellyfin.org/install-debuntu.sh -O && \
curl -s https://repo.jellyfin.org/install-debuntu.sh.sha256sum -O && \
sha256sum -c install-debuntu.sh.sha256sum
```

Musiałem zainstalować curla. Po czym:

```bash
bash install-debuntu.sh
```

