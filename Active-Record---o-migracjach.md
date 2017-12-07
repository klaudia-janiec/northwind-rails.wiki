## Active Record Migrations
Migracje pozwalają zorganizować zmiany w bazie danych w wygodny sposób. Wykonane migracje są śledzone, więc wystarczy wykonać tylko komendę  
`bin/rails db:migrate`  
Spowoduje to wykonanie się wszystkich niewykonanych jeszcze migracji oraz zaktualizowanie pliku `db/schema.rb`, który przedstawia strukturę bazy danych.
Dzięki temu, że używają DSL nie trzeba pisać zapytań w SQLu.

### Tworzenie bazy danych
Aby stworzyć bazę danych w nowym projekcie należy:
- skopiować `database.yml.example` do `database.yml` i uaktualnić go swoimi danymi (zazwyczaj należy stworzyć wcześniej w PostgreSQL usera, którego nazwę i hasło należy podać w tym pliku)
- uruchomić taska `bin/rails db:create`.
W większości aplikacji Ruby on Rails tworzy się dwie bazy: jedną do developmentu i drugą testową.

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

### Uruchamianie migracji
#### `bin/rails db:migrate`
Ruby on Rails udostępnia taski do uruchamiania migracji. Pierwszym z nim jest `bin/rails db:migrate`. Task ten wywołuje metody `change` lub `up` (metoda change powinna być autoodwracalna podczas rollbacków, jeśli nie da się jej tak napisać należy stworzyć wtedy dwie osobne metody: `up` która wywołuje się podczas uruchamiania migracji i `down` używana w czasie rollbacków) dla wszystkich migracji które nie były jeszcze wywołane (tworzona jest tabela `schema_migrations` podczas tworzenia bazy danych, w której śledzi się które migracje zostały wywołane, a dokładnie wstawiane są timestampy będące początkiem nazwy migracji). Migracje, które należy uruchomić wywoływane są w kolejności tych timestampów.
Można także podać wersję migracji np.
```
 $ bin/rails db:migrate VERSION=20080906120000
```
Active Record będzie wtedy uruchamiał wszystkie migracje (up, down, change) dopóki jej nie napotka.
#### `bin/rails db:rollback`
Rollback polega na wywołaniu metody down lub zrevertowaniu metody change poprzez
```
$ bin/rails db:rollback
```
Można też podać ile migracji należy zrollbackować kilka kolejnych migracji poprzez podanie parametru `STEP` np.
```
$ bin/rails db:rollback STEP=3
```
zrobi rollback trzech ostatnich migracji.
#### `bin/rails db:setup`
Task ten tworzy nową bazę danych, ładuje schemat i inicjalizuje bazę danych danymi z pliku `seed.rb`.
#### `bin/rails db:reset`
Task ten jest równoznaczny z 
```
$ bin/rails db:drop db:setup
```
#### Środowisko migracji
Można podać środowisko w którym chce się wykonać migrację poprzez zmienną środowiskową `RAILS_ENV`. Np aby uruchomić migracje w środowisku testowym należy wywołać:
```
$ bin/rails db:migrate RAILS_ENV=test
```
### Zmiany w dotychczasowych migracjach
Aby zmienić istniejącą migrację należy najpierw zrobić rollback, wprowadzić zmiany i wywołać `bin/rails db:migrate`. Nie należy robić tego kiedy migracja jest już dostępna dla wszystkich użytkowaników, a tym bardziej kiedy została uruchomiona na produkcyjnej bazie danych. Jeśli praca opiera się na git flow należy zmieniać istniejące migracje tylko na swoich feature branchach.
### `db/schema.rb`
Plik `db/schema.rb` to plik, w którym trzymany jest schemat bazy danych. Plik ten jest tworzony i zmieniany automatycznie. Również tworząc nową instancję aplikacji powinno załadować się aktualny schemat bazy danych. Jest to szybsze i prostsze niż uruchamianie wszystkich migracji po kolei.
Plik `db/schema.rb` wygląda jak migracja i nią też jest. Po wykonaniu migracji Active Record przygląda się strukturze bazy danych i wyraża ją za pomocą takich metod jak `create_table`, `add_index` itd. `db/schema.rb` jest niezależna od rodzaju bazy danych dlatego można załadować dany schemat do innej bazy danych wspieranje przez Active Record.
### `bin/rails db:seed`
Nowo stworzoną bazę danych można zapełnić danymi, które umieszcza się w pliku `db/seeds.rb`.
### `bin/rails db:drop`
Jeśli chcemy usunąć istniejącą bazę danych i stworzyć ją na nowo używamy polecania `bin/rails db:drop`. Jeśli jakiś inny proces korzysta wtedy z bazy danych (np serwer) operacja nie powiedzie się.