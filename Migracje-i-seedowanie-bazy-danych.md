## Migracje
Migracje pozwalają zorganizować zmiany w bazie danych w wygodny sposób. Wykonane migracje są śledzone, więc wystarczy wykonać tylko komendę  
`bin/rails db:migrate`  
Spowoduje to wykonanie się wszystkich niewykonanych jeszcze migracji oraz zaktualizowanie pliku `db/schema.rb`, który przedstawia strukturę bazy danych.
Dzięki temu, że używają DSL nie trzeba pisać zapytań w SQLu.

### Generowanie migracji
Aby wygenerować migrację należy użyć komendy
`bin/rails g migration SetupDatabase`
Spowoduje ona wygenerowanie pliku
`db/migrate/{timestamp}_setup_database.rb`
```
class SetupDatabase < ActiveRecord::Migration[5.1]
  def change
  end
end
```

### DSL
Zostaną omówione metody użyte w projekcie.
#### Tworzenie tabeli
- `create_table(name, options:)` - tworzy tabelę o nazwie `name` i przekazuje do bloku, w którym można dodać kolumny. Przykład:
```
    create_table :customer_demographics, id: false do |t|
      t.primary_key :customer_type_id
      t.text :customer_description
    end
```
Domyślnie dodawna jest kolumna `id`, która jest sekwencją liczb całkowitych i kluczem głównym tabeli. Dodawane są również kolumny `created_at` oraz `updated_at`, które zawierają timestampy odpowiednio utworzenia rekordu oraz ostatniego updatu. Na powyższym przykładzie przekazano w opcjach, aby domyślna kolumna z `id` się nie tworzyła. Kluczem głównym w tym przypadku będzie `customer_type_id`.
- opcje kolumn:
  - `limit` - ustawia maksymalny rozmiar pola typu string/text/binary/integer
  - `null` - włącza lub wyłącza możliwość wstawiania `NULL` w danej kolumnie
  - `default` - pozwala na ustawienie domyślnej wartości dla kolumny
  - `index` - dodaje index do kolumny