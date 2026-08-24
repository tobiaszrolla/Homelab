# Konfiguracja serwera OpenVPN

Uruchamiamy na kontenerze instrukcja w folderze PROXMOX

Podczas tworzenia wybrano statyczny adres IP 

## Konfiguracja LXC 

Musimy przejść do w hoscie:

```bash
cd /etc/pve/nodes/pve/lxc
```

W środku znajdziemy plik conf z numerem naszego kontenera. Musimy dopisać te linijki

```
 lxc.cgroup2.devices.allow: c 10:200 rwm
 lxc.mount.entry: /dev/net dev/net none bind,create=dir
```

Robimy to aby ustawić połączenie do urządzeń wirtualnej sieci kernela **TUN/TAP**. więcej na wiki https://en.wikipedia.org/wiki/TUN/TAP.

1. Pierwsza komenda ustawia to reguła zarządzająca dostępem do urządzeń znakowych **cgroup**
2. Druga to montowanie tych użądzeń w kontenerze.

### Nieuprzywilejowany kontener

Jeśli nasz kontener jest unprivlage musimy ustawić jeszcze uprawnienia do tych zasobów

Najpierw sprawdźmy zakresy mapowanych UID

```bash
cat /etc/subuid
```

najniższy numer będzie odpowiadał UID 0 na Kontenerze. trzeba dla niego ustawić te uprawnienia.

```bash
chown 100000:100000 /dev/net/tun
```

Sprawdzamy czy przypisano uprawnienia

```bash
ls -l /dev/net/tun
```

Możemy uruchomić generalnie polecenie powyżej ma zwracać adres mapowania w hoscie i root:root w kontenerze.

## Instalacja Open-VPN

```bash
apt update
apt dist-upgrade
apt install openvpn git
```

Używamy tego repo do set-upu

```
git clone https://github.com/Nyr/openvpn-install
cd openvpn-install
bash openvpn-install.sh
```

Otworzy się wizzard trzeba port wybrać

Wygeneruje się plik konfiguracyjny dla klienta należy go przesłać do klienta

Aby dodać nowego klienta trzeba jeszcze raz odpalić wizzarda

## Ustawienia routera

Trzeba ustawić regułę dla port forwarding

![image-20260824123029506](../Images/image-20260824123029506.png)

