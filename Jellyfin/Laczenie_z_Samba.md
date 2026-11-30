# Łączenie z Samba w celu przesłania plików

Katalog samba zawiera instrukcje odnośnie tworzenia takiego folderu

## Instalacja wymaganych utilsów

```bash
apt install cifs-utils
```

## Stworzenie katalogu słórzącego jako punkt montowania

```bash
mkdir /mnt/media
```

## Stworzenie pliku z chasłami

```bash
vim /root/.fileserver_smbcredentials
```

zawartość według **wzoru**

```
username=samba_username
password=samba_password
```

Ograniczam uprawnienia do pliku z chasłami

```bash
chmod 600 /root/.fileserver_smbcredentials
```

## Uzyskanie UID i GID

```bash
id -u jellyfin
id -g jellyfin
```

## Montowanie 

```bash
mount -t cifs -o rw,vers=3.0,credentials=/root/.fileserver_smbcredentials,dir_mode=0770,file_mode=0660,uid=102,gid=105 //192.168.1.6/media /mnt/media
```

Monntowanie zakończyło się błędem z powodu nieuprzywilejowanego konteneru

### Naprawa

Musimy zamontować pierw na hoscie

```bash
mount -t cifs -o rw,vers=3.0,credentials=/root/.fileserver_smbcredentials,dir_mode=0770,file_mode=0660,uid=0,gid=0 //192.168.1.6/media /mnt/media
```

Plik **.fileserver_smbcredentials** jest taki sam jak na Jellyfin-CT

Dodajemy ustawienia do /etc/fstab na host

```bash
nano /etc/fstab
```

```bash
//192.168.1.6/media /mnt/media cifs rw,vers=3.0,credentials=/root/.fileserver_smbcredentials,dir_mode=0770,file_mode=0660,uid=0,gid=0
```

Zmiana pliku konfiguracyjnego LXC na hostcie

```bash
nano /etc/pve/lxc/102.conf
```

dodanie linijki

```
mp0: /mnt/media,mp=/mnt/media
```

I zmiana **unprivlage na 0**

Następnie restart kontenera

```
pct reboot 102
```

Niestety musiałem zmienić uprawnienia na pełne bo inaczej nie znajdował tego