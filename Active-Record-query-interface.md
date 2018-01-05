## Query Interface
Query Interface służy do omijania czystego SQL'a podczas większości operacji w Railsach.

### Pobieranie obiektu z bazy
W Railsach istnieje wiele metod pobierających obiekt z bazy takich jak:
1. `find` - wyszukiwanie po kluczu głównym
2. `first` - pobieranie pierwszego obiektu pod względem klucza głównego (ustawienie domyślne)
3. `last` - pobieranie ostatniego obiektu pod względem klucza głównego
4. `find_by` - poszukiwanie pod jakimiś warunkami. Np. `Client.find_by(first_name: 'Lifo')`.

### Pobieranie wielu obiektów z bazy z użyciem `batches`
Bardzo często w apikacjach Railsowych mamy do czynienia z iterowaniem wzdłuż dużego zbioru rekordów. Jednak użycie np. `User.all.each` jest niepraktyczne i może powodować problemy z pamięcią. Wywołując takie metody Active Record bierze całą tabelę, buduje obiekty modelu krotka po krotce i trzyma całą tablicę obiektów w pamięci. Aby pracować z dużą ilością danych Active Record udostępnia metody takie jak `find_each` i `find_in_batches`, które seriami ładują do pamięci dane z tabeli i wykonują na nich operacje.

### Warunki
Metoda `where` pozwala przekazać warunek na ograniczenie zwracanych rekordów. Można to zrobić na następujące sposoby:
1. Podanie samego tekstu. Np. `Project.where("name = '#{params[:name]}'")`. Nie jest to jednak bezpieczne. Na przykład można tutaj przekazać `' OR 1 --` co skutkuje query takim jak:
`SELECT * FROM projects WHERE name = '' OR 1 --'`
Wszystko co po `--` jest ignorowane, więc zwrócone zostaną wszystkie projekty z tabeli `projects`.
2. Podawanie argumentów jako tabeli.
`Project.where("name = ?", params[:name])`
Powyższy kod jest równoważny z `Project.where("name = '#{params[:name]}'")`, jednak nie jest narażony na SQL injection. Railsy biorą każdy `?` i zastępują go kolejnym argumentem. Railsy mają wbudowany filtr na znaki z SQL takie jak `'`, `"`, `NULL` i znaki nowych linii. Dzięki temu unika się ryzyka SQL injection.
3. Symbol zastępczy
Podobne do powyższego ale zamiast `?` używa się swojej nazwy.
`Project.where("name = :name", { name: params[:name] })`
4. Użycie hashy. Np:
`Project.where(name:, params[:name])`
`Project.where(created_at: (Time.now.midnight - 1.day)..Time.now.midnight)`
Aby zbudować query z `NOT` używa się struktury:
`Project.where.not(name:, params[:name])`

### Kolejność
Aby zwrócić rekordy w konkretnej kolejności używa się metody `order`. Np. `Client.order(:created_at)`. Można też przekazać, czy chcemy kolejność rosnącą czy malejącą poprzez `Client.order(created_at: :desc)`. Możliwe jest też ustalenie kolejności bazując na paru polach np.
`Client.order(orders_count: :asc, created_at: :desc)`

### Wybór konkretnych pól
Domyślnie wybierane są z bazy wszystkie pola poprzez `SELECT *`. Korzystając z metody select można wybrać tylko niektóre pola jakie chcemy dostać np. `Client.select(:name).distinct`.

### Limit i offset
Active Record udostępnia również takie komendy z `SQLa` jak `LIMIT` i `OFFSET`. Np.
`Client.limit(5).offset(30)`
Spowoduje stworzenie następującego query:
`SELECT * FROM clients LIMIT 5 OFFSET 30`.
A więc zostaną wybrani z bazy tylko 5 klientów zaczynając od 31.

### Group
Aby użyć polecenia `GROUP BY` z `SQLa` należy użyć metody `group`. Np.
```
Order.select("date(created_at) as ordered_date, sum(price) as total_price").group("date(created_at)")
```
Spowoduje postawnie następującej query:
```
SELECT date(created_at) as ordered_date, sum(price) as total_price
FROM orders
GROUP BY date(created_at)
```

### Having
Aby użyć komendy `HAVING` należy skorzystać z metody `having`.
```
Order.select("date(created_at) as ordered_date, sum(price) as total_price").
  group("date(created_at)").having("sum(price) > ?", 100)
```
SQL wygląda następująco:
```
SELECT date(created_at) as ordered_date, sum(price) as total_price
FROM orders
GROUP BY date(created_at)
HAVING sum(price) > 100
```

### Joins

### N+1 query

### Scopes

### Arel