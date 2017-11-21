## Konfiguracja dla Ubuntu

### Konfiguracja PostgreSQLa

1. Instalacja PostgreSQLa
  `$ sudo apt-get update`  
  `$ sudo apt-get install postgresql postgresql-contrib libpq-dev`  

2. Tworzenie użytkownika w bazie danych
  `$ sudo -u postgres createuser -s pguser`  

3. Ustawienie hasła dla użytkownika
  `$ sudo -u postgres psql`  
  `postgres=# \password pguser`  
  `postgres=# \q`  

### Konfiguracja Rubiego

1. Instalacja `rbenv` używając [instrukcji](https://github.com/rbenv/rbenv/blob/master/README.md)  

2. Instalacja `ruby-build` używając [instrukcji](https://github.com/rbenv/ruby-build/blob/master/README.md)  

3. Instalacja Rubiego 
  `$ rbenv install 2.4.2`  

### Konfiguracja projektu

**_Uwaga_**:
  *Aby uruchomić aplikację potrzebny jest NodeJS (`apt-get install nodejs`)  
  
Przejdź do folderu, skolonowanej aplikacji.

1. Przygotuj konfiguracyjny plik `.env`
  `$ cp .env.example .env`

2. Dodaj do pliku `.env` zmienne środowiskowe:  

   ```
   RAILS_MAX_THREADS = 1
   DATABASE_HOST = localhost
   DATABASE_USER = pguser
   DATABASE_PASSWORD = YOUR_PASSWORD
   ```

3. Zainstaluj gemy.
  `$ gem install bundler`  
  `$ bundle install`  

4. Stwórz bazę danych.

  `$ bin/rails db:create`  

   Jeśli zdarzy się błąd `PG::Error: ERROR:  new encoding (UTF8) is incompatible with the encoding of the template database (SQL_ASCII)` wykonaj instrukcje z https://stackoverflow.com/a/16737776/2867427
   In case `PG::Error: ERROR:  new encoding (UTF8) is incompatible with the encoding of the template database
