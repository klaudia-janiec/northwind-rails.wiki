### Maszyna Wirtulna dla VMWare - informacje

#### Dostęp do systemu
Login: `student`  
Hasło: `Student@1234`  
Użytkownik należy do grupy sudo  

#### Ustawienia PostgreSQL
Użytkownik systemowy dla PostgrSQL: `postgres`
Interakcja z konfiguracją PostgreSQL możliwa jest tylko z poziomu tego użytkownika, np:  
  ```
  $ sudo -u postgres psql  
  postgres=# \password pguser  
  postgres=# \q  
  ```

Użytkownik PostgreSQL dedykowany dla aplikacji northwind: 

    Użytkownik: pguser
    Hasło: IET_DB_Rails

#### Aktualizacja projektu ze źródeł

  ```
  $ cd ~/northwind_rails
  $ git pull --rebase
  ```

#### Narzędzia zainstalowane na maszynie wirtualnej:
  * RubyMine (IDE)  
  * DataGrip  
  * GitKraken  
 