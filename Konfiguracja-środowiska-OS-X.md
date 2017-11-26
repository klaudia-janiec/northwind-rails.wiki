Instalacja na OS X jest bardzo podobna do instalacji na Ubuntu, jednakże różni się w szczegółach.

Konfiguracja Rubiego
--------------------
1. Instlacja `rbenv` używając [instrukcji](https://github.com/rbenv/rbenv#homebrew-on-macos)  
2. Instalacja Rubiego `$ rbenv install 2.4.2`


Instalacja i konfiguracja PostgreSQL  
------------------------------------
1. Instalacja PostgreSQLa za pomocą Homebrew   
  `$ brew info postgresql`  
  `$ brew install postgresql`  
2. Start silnika bazy danych  
  uruchomienie do czasu zatrzymania serwera postgresql lub zamknięcia systemu:  
    `$ pg_ctl -D /usr/local/var/postgres start`  
  postgresql serwer będzie startował z każdym zalogowaniem:  
    `$ brew services start postgresql`
3. Utworzenie bazy danych dla danego usera oraz dodanie nowego usera `pguser` do serwera bazy danych:  
  `$ createdb $LOGNAME`  
  `$ createuser -s pguser`   
4. Weryfikacja, czy użytkownik ma dostęp do bazy:  
  ```
  $ psql  
  psql (10.1)  
  Type "help" for help.  
  myuser=# \q  
  ```   
5. Ustawienie hasła dla użytkownika `pguser`. 
  `$ psql`   
  `myuser=# \password pguser`  
  `myuser=# \q` 
