# Instalacja PROXMOX

## Pobranie obrazu ISO

Pobieramy obraz ISO do instalacji z strony producenta. Możemy sprawdzić sumę kontrolną **SHA256**.

```bash

 echo "<suma kontrolna z strony> <ścierzka do pliku>" | sha256sum -c

```



## Przygotowanie nośnika

komenda **lsblk** zwraca listę dostępnych urządzeń blokowych PenDrive dysk SSD itp. Używamy aby określić nazwę naszego PenDrive bo nie chcemy sormatować innego dysku instalując ISO. 

okazało się że to co miałem za PenDrive jest tylko partycją warto uruchomić **lsblk** z dodatkowym kontekstem:

```bash
lsblk -o NAME,SIZE,MODEL,VENDOR,TRAN,RM,TYPE,MOUNTPOINTS
```

 Kiedy ogarnołem że Dysk USB ma tą partycje musiałem ją odmontować.

```bash
umount /dev/sda1
```

Następnie używamy komendy **dd** do odpowiedniego przygotowania nośnika.

```bash
dd bs=1M conv=fdatasync if=./proxmox-ve_*.iso of=/dev/XYZ
```

Polecam dodać opcje wyświetlającą progres

```bash
status=progress
```

## Instalacja

Instalacje można przeprowadzić na kilka sposobów ja wybrałem graficzny instalator ze względu na prostote

zależy wybrać system plików ja wybrałem ZSF z RAID 0

następnie wprowadzić lokalizacje mail i hasło oraz ustawienia internetu wraz z domeną
w moim przypadku jest to homeserver więc domena wygląda następująco

```
pve.home.arpa
```

## Przejście do obsługi

łączymy się z GUI na porcie 8006