# Samba

Pastawiłem Samba serwer na LXC. 

## Konfiguracja smb.conf

Jest to plik konfiguracyjny samej samby niekture ustawienia. Plik znajduje się w /etc/samba

- **security** my mamy na user domyślne rozwiązanie logowanie przez login i hasło są też inne opcje np Activdirectory

- **map to guest** na Bad user generalnie można się łączyć niezajerestrowanym natomiast niekture foldery mogą wymagać rejestracji
- Ponadto tworzymy dodatkowe pliki z ścierzkami

```conf
[global]
server string = Domowy serwer plikow!!!
workgroup = HOME
security = user
map to guest = Bad User
name resolve order = bcast host
include = /etc/samba/share.conf
```

## Tworzenie dodatkowych plików

Katalog publiczny

- **force user/group** określa w czyim imieniu tworzymy folder plik
- **directory mask** uprawnienia do tworzenia folderów
- **creat mask** uprawnienia do tworzenia plików czyli taki plik możemy zrobić
- **force create/directory mask** określa uprawnienia do tworzonych plików czyli dodaje

```

[Public Files]
path = /share/public_files
force user = smbuser
force group = smbgroup
create mask = 0666
force create mode = 0666
directory mask = 0755
force directory mode = 0755
public = yes
writable = yes
```

Wyjaśniamy w publicznym każdy może zapisywać i odczytywać pliki ale tylko smbuser ma prawo do tworzenia folderów. nie ustawiam execuble w plikach bo w tedy pliki tekstowe są jako exe no tak windows działa XD z kolei musimy mieć x w katalogach aby móc w nie wejść.

## Tworzenie katalogu z ustawień

```bash
mkdir -p /share/public_files
```

## Dodanie grupy i usera

```bash
groupadd --system smbgroup
```

```bash
useradd --system --no-create-home --group smbgroup -s /bin/false smbuser
```

## Zmiana właściciela i uprawnień

```bash
sudo chown -R smbuser:smbgroup /share
```

```
sudo chmod -R g+w /share
```

