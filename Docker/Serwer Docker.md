# Serwer Docker

Kontenery trzymamy na Maszynie Wirtualnej Debiana z serwerem SSH i bez środowiska graficznego.

## Post install

Po zainstalowaniu i połączeniu przez ssh należy wykonać update systemu. Ponadto zainstalowałem sudo

```bash
apt update && apt upgrade -y
apt install sudo
```

## Następnie instalujemy Dockera

```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

Następnie

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Po zainstalowaniu

Sprawdzamy czy demon działa i jest enable

```bash
systemctl status docker
```

Potem możemy hello world odpalić

```bash
 sudo docker run hello-world
```

