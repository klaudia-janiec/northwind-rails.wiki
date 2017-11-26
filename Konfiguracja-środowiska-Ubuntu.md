1a. Konfiguracja dla Ubuntu
===========================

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

### Instalacja NodeJS

`apt-get install nodejs`)
