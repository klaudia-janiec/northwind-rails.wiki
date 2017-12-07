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
Dostępne typy kolumn:
- `:primary_key` - klucz główny
- `:string` - krótsze teksty
- `:text` - dłuższe teksty
- `:integer` - liczby całkowite (czterobitowe w PostgreSQL)
- `:bigint` - większe liczby całkowite (ośmiobitowe w PostgreSQL)
- `:float` - liczba zmiennoprzecinkowa
- `:decimal` - liczba zmiennoprzecinkowa
- `:numeric` - liczba zmiennoprzecinkowa o podanej precyzji (np. `t.decimal :multiplier, precision: 5, scale: 2` oznacza, że 2 cyfry będą po przecinku a cała liczba będzie składała się z pięciu cyfr)
- `:datetime` - data z godziną
- `:time` - godzina
- `:date` - data
- `:binary` - pole binarne
- `:boolean` - true/false
- `:references`/`:belongs_to` - dodaje kolumnę typu bigint, która jest jednocześnie kluczem obcym do wskazanej tabeli

Metody użyte w projekcie:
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
- `add_foreign_key(from_table, to_table, options:)` - dodaje klucz obcy, `from_table` to tabela z kluczem obcym, `to_table` to tabela w której jest klucz główny, w opcjach można podać np:
  - `:column` - można podać nazwę klucza obcego w `from_table`. Domyślnie `to_table.singularize + "_id"`
  - `:primary_key` - nazwa klucza głównego na tabeli `to_table`. Domyślnie to `id`
  - `:name` - nazwa constraint'u. Domyślnie to `fk_rails_<identifier>`
  - `:on_delete` - akcja, która jest wyzwalana podczas usuwania rekordu powiązanego. Można przekazać tutaj jedną wartość z trzech: `:nullify`(wstawianie NULL w miejsce klucza obcego), `:cascade`(usuwanie rekordu jeśli rekord na który wskazuje klucz główny jest usuwany), `:restrict`(rzucanie wyjątku).
  - `:on_update` - akcja która dzieje się podczas modyfikacji. Tutaj także można podać trzy wartości: `:nullify`, `:cascade`, `:restrict`
- `add_index(table_name, column_names, options:)` - dodanie indeksu do tabeli `table_name`. Index dodawany jest na  kolumny przekazane w parametrze `column_names`, który może być symbolem lub tablicą symboli. Nazwa indeksu tworzy się na podstwie nazw kolumn, jednak czasem migracja może się nie powieść jeśli kolumn jest dużo lub mają długie nazwy, ponieważ w PostgreSQL jest ograniczenie na długość nazwy indeksu. Wtedy przydatna jest opcja `:name`, gdzie można podać swoją nazwę indeksu. Na przykład w aplikacji można znaleźć:
  `add_index :customer_customer_demos, [:customer_id, :customer_type_id], unique: true, name: "index_cust_cust_demos_cust_id_cust_type_id"`
Tutaj dodano jeszcze opcję `unique: true`, który zakłada constraint na unikalność.