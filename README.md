# WordPress Development Environment

## Opis projektu

Projekt przedstawia lokalne środowisko deweloperskie dla systemu WordPress uruchamiane z wykorzystaniem kontenerów Docker. Środowisko składa się z dwóch oddzielnych kontenerów: aplikacji WordPress oraz serwera bazy danych MySQL.

Konfiguracja wykorzystuje zmienne środowiskowe zapisane w pliku `.env`, dzięki czemu poufne dane, takie jak hasła i nazwy użytkowników bazy danych, nie są zapisane bezpośrednio w plikach konfiguracyjnych.

---

## Wykorzystane technologie

* Docker
* Docker Compose
* WordPress
* MySQL
* Apache
* PHP

---

## Architektura projektu

Projekt składa się z dwóch kontenerów uruchamianych przez Docker Compose.

```text
Użytkownik
      │
      ▼
Przeglądarka
      │
      ▼
WordPress (Apache + PHP)
      │
      ▼
MySQL
```

### Opis kontenerów

**wordpress-app**

* uruchamia aplikację WordPress,
* korzysta z serwera Apache i PHP,
* udostępnia stronę internetową na porcie 8080.

**wordpress-db**

* uruchamia serwer MySQL,
* przechowuje całą bazę danych WordPress,
* komunikuje się z kontenerem WordPress przez sieć Docker Compose.

---

## Trwałość danych

Projekt wykorzystuje wolumeny Dockera:

* `wordpress_data`
* `db_data`

Dzięki temu dane WordPressa oraz bazy MySQL nie są usuwane po zatrzymaniu lub ponownym uruchomieniu kontenerów.

---

## Struktura projektu

```text
wordpress-dev-environment
│
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

Plik `.env` nie jest umieszczany w repozytorium Git, ponieważ zawiera poufne dane.

---

## Konfiguracja środowiska

Przed uruchomieniem projektu należy utworzyć plik `.env` na podstawie pliku `.env.example`.

Przykładowa zawartość:

```env
WORDPRESS_PORT=8080

MYSQL_DATABASE=wordpress_db
MYSQL_USER=wordpress_user
MYSQL_PASSWORD=wordpress_password
MYSQL_ROOT_PASSWORD=root_password
```

---

## Uruchomienie projektu

Po sklonowaniu repozytorium wykonaj polecenie:

```bash
docker-compose up -d
```

Po uruchomieniu aplikacja będzie dostępna pod adresem:

```text
http://localhost:8080
```

Panel administracyjny WordPress:

```text
http://localhost:8080/wp-admin
```

---

## Zatrzymanie projektu

Aby zatrzymać kontenery:

```bash
docker-compose down
```

Aby zatrzymać kontenery oraz usunąć wszystkie dane zapisane w wolumenach:

```bash
docker-compose down -v
```

---

## Zmienne środowiskowe

Projekt wykorzystuje następujące zmienne środowiskowe:

| Zmienna               | Opis                       |
| --------------------- | -------------------------- |
| `WORDPRESS_PORT`      | Port aplikacji WordPress   |
| `MYSQL_DATABASE`      | Nazwa bazy danych          |
| `MYSQL_USER`          | Nazwa użytkownika MySQL    |
| `MYSQL_PASSWORD`      | Hasło użytkownika MySQL    |
| `MYSQL_ROOT_PASSWORD` | Hasło administratora MySQL |

Zmienne te są odczytywane z pliku `.env` podczas uruchamiania kontenerów.

---

## Bezpieczeństwo

Hasła do bazy danych nie są zapisane bezpośrednio w pliku `docker-compose.yml`.

Wszystkie poufne dane przechowywane są w pliku `.env`, który został dodany do pliku `.gitignore`, dzięki czemu nie zostanie opublikowany w repozytorium Git.

---

## Optymalizacja obrazów

Projekt wykorzystuje gotowe obrazy Dockera:

* `wordpress:php8.2-apache`
* `mysql:8.0-oracle`

Dzięki wykorzystaniu oficjalnych obrazów możliwe jest szybkie wdrożenie kompletnego środowiska deweloperskiego.

---

## Test działania

Po uruchomieniu projektu należy wejść na adres:

```text
http://localhost:8080
```

Jeżeli wyświetli się instalator WordPress lub wcześniej skonfigurowana witryna WordPress, oznacza to, że środowisko zostało poprawnie skonfigurowane.

---
