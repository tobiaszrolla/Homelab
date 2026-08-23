## Dodanie statycznego adresu IP

W sieci domowej Router odpowiada za przydzielanie dynamicznie adresów(serwis DHCP) dlatego trzeba przypisać stały adres naszego serwera PROXMOX

Potrzebujemy adresu MAC karty sieciowej serwera

```bash
ip link
```

## Dodanie Repozytorium

Ponieważ używamy darmowej wersji musimy dodać odpowiednie repozytorium:

![image-20260823200625047](/home/trolla/.var/app/io.typora.Typora/config/Typora/typora-user-images/image-20260823200625047.png) 

Musimy jeszcze wyłączyć Potrzebujemy tego aby wykonać update systemu 

```bash
apt-get update
```

```bash
apt-get upgrade
```

Można też użyć GUI:

![image-20260823201743879](/home/trolla/.var/app/io.typora.Typora/config/Typora/typora-user-images/image-20260823201743879.png)

Po instalacji warto zrestartować system

```bash
shutdown -r now
```

albo:

```bash
reboot now
```

Albo GUI przyciskiem:

