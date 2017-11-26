## Migracje
Migracje pozwalają zorganizować zmiany w bazie danych w wygodny sposób. Wykonane migracje są śledzone, więc wystarczy wykonać tylko komendę  
`bin/rails db:migrate`  
Spowoduje to wykonanie się wszystkich niewykonanych jeszcze migracji oraz zaktualizowanie pliku `db/schema.rb`, który przedstawia strukturę bazy danych.

### Schemat migracji
