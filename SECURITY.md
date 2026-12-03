# Raport bezpieczeństwa obrazów (SECURITY)

- **Data skanowania:** 2026-12-02
- **Narzędzie:** Trivy `0.76.0` (zakres: `HIGH`, `CRITICAL`)

## Porównanie obrazów

| Obraz | Rozmiar | Podatności HIGH / CRITICAL (wszystkie) | Podatności z dostępną poprawką (`--ignore-unfixed`) |
| :--- | :---: | :---: | :---: |
| `breach-checker-backend:dev` | 227 MB | 54 (`HIGH: 54, CRITICAL: 0`) | 1 (`HIGH: 1, CRITICAL: 0`) |
| `breach-checker-backend:prod` | 211 MB | 54 (`HIGH: 54, CRITICAL: 0`) | 1 (`HIGH: 1, CRITICAL: 0`) |
| `breach-checker-frontend:przed` | 225 MB | 24 (`HIGH: 24, CRITICAL: 0`) | 24 (`HIGH: 24, CRITICAL: 0`) |
| `breach-checker-frontend:prod` | 102 MB | 13 (`HIGH: 13, CRITICAL: 0`) | 13 (`HIGH: 13, CRITICAL: 0`) |

## Decyzje i analiza ryzyka

1. **Podjęte działania:** Dla frontendu zastosowano budowanie wieloetapowe, odcinając środowisko Node.js i narzędzie `htmlhint` od końcowego obrazu `nginx:alpine`, co zmniejszyło rozmiar z 225 MB do 102 MB i zredukowało liczbę podatności z 24 do 13. Dla backendu usunięto narzędzia testowe (`pytest`), skonfigurowano serwer WSGI `gunicorn`, uruchomienie bez uprawnień `root` (`appuser`), odświeżono obrazy bazowe flagą `--pull` oraz utwardzono kontener w `docker-compose.yml` (`read_only: true`, `cap_drop: ALL`, `no-new-privileges:true`, `tmpfs: /tmp`).
2. **Podatności niemożliwe do usunięcia obecnie:** Żaden z obrazów nie zawiera podatności krytycznych (`CRITICAL: 0`), a wszystkie pakiety aplikacji w Pythonie (`flask`, `gunicorn`, `psycopg2-binary`) są wolne od znanych luk. W `backend:prod` 53 z 54 zgłoszeń `HIGH` dotyczy pakietów systemowych Debiana 13 ze statusem `affected` lub `fix_deferred` bez wydanej poprawki przez opiekunów dystrybucji, natomiast w `frontend:prod` pozostałe luki dotyczą bibliotek bazowych Alpine (m.in. `libxml2`, `openssl`, `busybox`) i wymagają publikacji zaktualizowanego obrazu nadrzędnego `nginx:alpine`.
3. **Harmonogram ponownego skanowania:** Skanowanie obrazów produkcyjnych zostanie powtórzone przy najbliższym wydaniu nowej wersji obrazów bazowych (`python:3.12-slim` oraz `nginx:alpine`), przed każdym wdrożeniem produkcyjnym w potoku CI/CD oraz cyklicznie raz w tygodniu.