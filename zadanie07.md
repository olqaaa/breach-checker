# Zadanie 7

## 1. Raport podatności

### Wyniki skanowania `breach-checker-frontend:prod` po `--pull`
```
# Wszystkie podatności HIGH i CRITICAL:
Total: 13 (HIGH: 13, CRITICAL: 0)

# Tylko podatności z dostępną poprawką (--ignore-unfixed):
Total: 13 (HIGH: 13, CRITICAL: 0)
```

### Wyniki skanowania `breach-checker-backend:prod` po `--pull`
```
# Wszystkie podatności HIGH i CRITICAL:
Total: 54 (HIGH: 54, CRITICAL: 0)

# Tylko podatności z dostępną poprawką (--ignore-unfixed):
Total: 1 (HIGH: 1, CRITICAL: 0)
```

Przebudowanie z flagą `--pull` pobrało najnowsze obrazy bazowe (`alpine 3.24.4` oraz `debian 13.8`), ale dla `backend:prod` liczba wszystkich podatności pozostała wysoka (`54`, z czego tylko `1` ma poprawkę), ponieważ Debian utrzymuje stabilne wersje pakietów systemowych i większość luk ma status `affected` lub `fix_deferred` bez wydanej łatki. W `frontend:prod` obraz jest znacznie mniejszy (`102 MB`), a wszystkie `13` podatności w pakietach Alpine ma już opublikowane poprawki (`Status: fixed`), które wejdą po kolejnym przebudowaniu oficjalnego obrazu `nginx:alpine`.

---

## 2. Utwardzenie kontenera w działaniu

### Ostatnia linia błędu z logów backendu przed dodaniem `tmpfs`
```
backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

### Weryfikacja ograniczeń po dodaniu `tmpfs` (konfiguracja produkcyjna)
```
dPS C:\Users\olami\Desktop\studia\III SEMESTR\metody_wirtualizacji\mw-kurs\breach-checker> docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"

PS C:\Users\olami\Desktop\studia\III SEMESTR\metody_wirtualizacji\mw-kurs\breach-checker> docker compose exec backend touch /tmp/test

PS C:\Users\olami\Desktop\studia\III SEMESTR\metody_wirtualizacji\mw-kurs\breach-checker> docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000
```

### Wynik `docker compose exec backend pytest` w konfiguracji deweloperskiej
```
 docker compose exec backend pytest
=========================== test session starts ===========================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items

tests/test_check.py ........                                        [100%]

============================ 8 passed in 0.25s ============================
```

Utwardzenie kontenera:read_only: true blokuje zapis w całym kontenerze (dlatego dodajemy tmpfs na /tmp), cap_drop: ALL odbiera uprawnienia jądra Linuxa, a no-new-privileges blokuje eskalację przez setuid. USER appuser chroni tylko pliki roota, a read_only blokuje zapis w całym systemie plików.

---

## 3. Sekret w usuniętym pliku

### Wynik `docker history sekret-demo:plik`
```
IMAGE          CREATED          CREATED BY                                      SIZE      COMMENT
120f8709c44c   15 seconds ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      16 seconds ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      16 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      3 weeks ago      CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago      ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0
```

### Odzyskana zawartość pliku z archiwum `docker save`
```
tajny-klucz-aleksandra
```

Każda instrukcja `Dockerfile` tworzy osobną, niezmienną warstwę, dlatego `RUN rm` nie usuwa danych fizycznie z obrazu, a jedynie zapisuje w kolejnej warstwie znacznik ukrycia pliku, przez co oryginalny plik nadal można wydobyć z wcześniejszej warstwy po użyciu `docker save`. Klucz potrzebny wyłącznie podczas budowania należało przekazać za pomocą flagi `--secret` oraz instrukcji `RUN --mount=type=secret`, dzięki czemu plik z sekretem jest montowany tymczasowo tylko na czas jednej instrukcji `RUN` i nie odkłada się w żadnej warstwie ani historii obrazu.