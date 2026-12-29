# Zadanie 9

## 1. Metryki usługi `log`

Linie z `log_attempts_total` z wyniku `docker compose exec prometheus wget -qO- http://log:5001/metrics`:

```
# HELP log_attempts_total Liczba zapisanych prob sprawdzenia hasla
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 2.0
log_attempts_total{found="false"} 1.0
```

Wartości odczytane z panelu w Grafanie (Table view):
- `found="true"`: `2`
- `found="false"`: `1`

Etykietą licznika jest samo found, a nie hash_prefix, bo po pierwsze chodzi o prywatność, nawet pięć znaków prefiksu mogłoby pokazywać, jakie grupy haseł są najczęściej sprawdzane. Po drugie w Prometheusie każda unikalna wartość etykiety tworzy osobny szereg czasowy, więc przy prefiksach zrobiłoby się ich za dużo i baza by się niepotrzebnie obciążała. Po docker compose up -d --build log licznik się zeruje, bo trzyma wartość tylko w pamięci RAM procesu, a przebudowa podmienia kontener na nowy.

## 2. Usługa `log` w pipeline

Link do zielonego uruchomienia workflow z jobem `build-log`:
https://github.com/olqaaa/breach-checker/actions/runs/52634988637

Wynik kroku `Usługa log zapisała próbę` z joba `verify`:

```
log-1  | log: {'time': '2026-12-29T23:17:17+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

Test dymny sprawdza log usługi log, bo odpowiedź HTTP dla użytkownika idzie prosto z backendu i byłaby poprawna (`{"found":true}`) nawet wtedy, gdyby log był wyłączony albo źle skonfigurowany. Dopiero sprawdzenie jego logów potwierdza, że obie usługi faktycznie się ze sobą komunikują.

## 3. Cache - szybko, ale nieaktualnie

Wyniki poleceń `curl`, `TTL` i `DEL`:

```
# 1. Przed dodaniem do bazy
{
  "found": false
}

# 2. Dodanie skrótu do bazy PostgreSQL
INSERT 0 1

# 3. Po dodaniu do bazy (poprzedni wpis zdążył wygasnąć po TTL, więc wynik od razu zaktualizował się na true)
{
  "found": true
}

# 4. TTL i DEL w Redisie
TTL: (integer) 294
DEL: (integer) 1

# 5. Po usunięciu klucza z Redisa
{
  "found": true
}

# 6. Przy zatrzymanym Redisie
{
  "found": true
}
```

Linie `check: hash=...` z logów backendu (`cache=hit`, `cache=miss`, `cache=niedostępny`):

```
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | check: hash=bc454... cache=hit
```

Po dodaniu skrótu prosto do bazy PostgreSQL backend może dalej zwracać false, jeśli wynik wcześniejszego zapytania jest zapisany w Redisie i odpowiedzi idą z cache'u (cache=hit) bez odpytywania bazy. Można to naprawić na dwa sposoby: usuwać klucz z Redisa po każdej zmianie w bazie (DEL) albo skrócić czas życia wpisu (CACHE_TTL). Gdyby w find_cached nie było except redis.RedisError, to zatrzymanie Redisa spowodowałoby błąd 500 zamiast zwykłego odpytania bazy danych.