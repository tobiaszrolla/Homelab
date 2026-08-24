# Tworzenie kontenerów.

Możemy tworzyć **LXC** czyli Linux Cointainer.  Ten rodzaj kontenerów jest ciekawy ponieważ pozwala na zapis stanu podobnie jak VM.

## Pobranie Wzoru

Musimy pobrać **Template** nim stworzymy kontener.

![image-20260823225942768](/home/trolla/Dokumenty/Homelab/Images/image-20260823225942768.png)

## Tworzenie Kontenera

Wybieramy

1. Node - czyli na jakim hostcie odpalamy kontener
2. Id kontenera ProxMox ma jeden set ID dla CT i VM
3. Hostname to nazwa kontenera
4. Następnie Hasło
5. Jeśli mamy Publiczny Klucz SSH możemy go załadować 

### Dalej wybieramy 

1. Rozmiar dysku 
2. CPU 
3. Memory

### Konfiguracja

Możemy wybrać czy kontener ma być uruchamiany przy uruchomieniu hosta.

![image-20260823231453693](/home/trolla/Dokumenty/Homelab/Images/Zrzut ekranu_20260823_231409.png)

**Start Shutdown order** określa priorytet zakańczania uruchamiania przydatne gdy jedna usługa zależy od innej.

**Unprivlage Cointeiner** Generalnie bezpiezniejsze na Yes. Nie ma bezpośredniego mapowanie na użytkownika root hosta.

**Nesting** pozwala na wirtualizację przez kontener