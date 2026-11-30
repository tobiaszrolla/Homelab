# Media dla Jellyfin

## Tworzenie katalogu

```bash
mkdir /share/media
```

## Tworzenie wpisu w pliku share.conf

```
[media]
path = /share/media
force user = smbuser
force group = mediagroup
create mask = 0660
force create mode = 0660
directory mask = 0770
force directory mode = 0770
public = no
writable = yes
valid users = @mediagroup
```

Generalnie przyjmujemy userów z mediagroup

## Zmiana właściciela

```bash
sudo chown smbuser:mediagroup /share/media
```

## Ustawienie uprawnień

```bash
chmod 2770 /share/media
```

**2 w pierwszym bajcie** to SGID pozwala na dziedziczenie uprawnień po grupie dla nowo tworzonych plików

## Stworzenie usera do logowania

```bash
useradd -r -s /sbin/nologin -g mediagroup media
```

Trzeba dać mu hasło do samby hasło zwykłe nie jest konieczne

```bash
smbpasswd -a media
```

I upewnić się że jest dodany

```bash
smbpasswd -e media
```



## Restart Samby

```bash
systemctl restart smbd
```

