# Konfiguracja Tailscale na LXC

Chcemy skonfigurować Tailscale na nieuprzywilejowanym LXC. Powód korzystania z tailscale to rozwiązanie problemu z zmieniającym się adresem IP oraz lepsza wydajność od klasycznego VPNa.

Instalujemy go jako subnet router

## Utwórz kontener

## Zmiana plików konfiguracyjnych

Edytujemy plik konfiguracyjny

```bash
vi /etc/pve/lxc/XXXX.conf
```

Wpisujemy

```bash
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

## Odpalamy kontener i logujemy się

## Wchodzimy na

Upewniamy się że system jest aktualny.

```bash
https://tailscale.com/download/linux
```

Kopiujemy instrukcje

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

## Umożliwienie IP forwarding

```bash
echo 'net.ipv4.ip_forward = 1' |tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' |tee -a /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf

```



## Uruchamianie

```bash
tailscale up --advertise-routes=192.168.1.0/24 --ssh
```

Uruchamiamy z ssh oraz jako subnet router

## Następnie należy odznaczyć opcje w ustawieniach tailscael

![image-20260831133508904](../Images/image-20260831133508904.png)

Ze względu na bycie subnetrouterem wybrano również **disable key expiry**

