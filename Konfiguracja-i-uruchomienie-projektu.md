#### 1. Skolnuj repozytorium aplikacji:
  ```
  $ git clone https://github.com/klaudia-janiec/northwind-rails.git  
  $ cd northwind-rails  
  ```  

#### 2. Przygotuj konfiguracyjny plik `.env`:  
  
  `$ cp .env.example .env`  

#### 3. Dodaj do pliku `.env` zmienne środowiskowe:  

  ```
  RAILS_MAX_THREADS = 1
  DATABASE_HOST = localhost
  DATABASE_USER = pguser
  DATABASE_PASSWORD = YOUR_PASSWORD
  ```

#### 4. Zainstaluj gemy.  

  ```
  $ gem install bundler  
  $ bundle install  
  ```

#### 5. Stwórz bazę danych.  

  `$ bin/rails db:create`  

  Jeśli zdarzy się błąd `PG::Error: ERROR:  new encoding (UTF8) is incompatible with the encoding of the template database (SQL_ASCII)` wykonaj instrukcje z https://stackoverflow.com/a/16737776/2867427

#### 6. Uruchom migracje.
  
  `$ bin/rails db:migrate`  

#### 7. Jeśli chcesz wypełnić bazę przykładowymi danymi, uruchom:

  `$ bin/rails db:seed`  

#### 8. Uruchominie aplikacji

  `$ bin/rails server`  

  Aplikacja uruchomi się na domyślnym porcie `localhost:3000`.  
