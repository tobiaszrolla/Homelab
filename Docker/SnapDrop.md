# SnapDrop

Hostujemy w dockerze instrukcja do instalacji https://github.com/SnapDrop/snapdrop/blob/master/docs/local-dev.md

## Problem z widocznością

Użądzenia są w stanie połączyć się z serwerem niesterty nie widzą siebie nawzajem wynika to z tego że serwis napisany jest w taki sposób aby dodawać do pokoju tylko te użądzenia które są za routerem który przeprowadza tranzlacje IP musimy zmienić kod:

```bash
vim server/index.js
```

używamy substytucji

```vim
:s%/peer.ip/0/g
```

oraz jeszcze jedna substytucja

```
:s%/sender.ip/0/g
```

następnie zatrzymujemy kontenery

pierw dowiadujemy się jak się nazywają

```
docker cointainer ls
```

potem zatrzymuję o ID

```
docker stop ID
```

następnie znów wykonuje **docker compouse** jak w instrukcji

![image-20260825164055054](../Images/image-20260825164055054.png)

Dodałem tą liniijkę aby umożliwić automatyczny restart kontenera.