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
Active Record udostępnia dwie metody służące do przedstawiania klauzuli `JOIN`.
1. `joins` używany jest do `INNER JOIN`.
2. `left_outer_joins` używany jest do `LEFT OUTER JOIN`.
Korzystając z metody `joins` możemy:
1. użyć tekstu SQL np.
```
Author.joins("INNER JOIN posts ON posts.author_id = authors.id AND posts.published = 't'")
```
Co spowoduje następujące query:
```
SELECT authors.* FROM authors INNER JOIN posts ON posts.author_id = authors.id AND posts.published = 't'
```
2. użyć hashy, np.
```
Category.joins(:articles)
```
Co zostanie zamienione na:
```
SELECT categories.* FROM categories
  INNER JOIN articles ON articles.category_id = categories.id
```
Możliwe jest także łączenie wielu tabel, np:
```
Article.joins(:category, :comments)
```
```
SELECT articles.* FROM articles
  INNER JOIN categories ON articles.category_id = categories.id
  INNER JOIN comments ON comments.article_id = articles.id
```
Oraz zagnieżdżonych asocjacji:
```
Article.joins(comments: :guest)
```
```
SELECT articles.* FROM articles
  INNER JOIN comments ON comments.article_id = articles.id
  INNER JOIN guests ON guests.comment_id = comments.id
```
Lub bardziej złożony przykład:
```
Category.joins(articles: [{ comments: :guest }, :tags])
```
```
SELECT categories.* FROM categories
  INNER JOIN articles ON articles.category_id = categories.id
  INNER JOIN comments ON comments.article_id = articles.id
  INNER JOIN guests ON guests.comment_id = comments.id
  INNER JOIN tags ON tags.article_id = articles.id
```

Można też przekazać warunki:
```
time_range = (Time.now.midnight - 1.day)..Time.now.midnight
Client.joins(:orders).where(orders: { created_at: time_range })
```

### Eager Loading
Eager loading to mechanizm, który ładuje rekordy będące w relacji dla danego obiektu zwracanego przez `Model.find` używając najmniej query jak to możliwe.
#### N + 1 problem
```
clients = Client.limit(10)
 
clients.each do |client|
  puts client.address.postcode
end
```
Powyższy kod powoduje, że przy jego wykonywaniu do bazy kierowanych jest 11 zapytań: jedno po klienta i 10 po każdy adres (N = 10).
Active Record udostępnia metodę, która ładuje wzystkie wyszczególnione asocjacje przy użyciu minimalnej liczby zapytań. Powyższy kod można napisać więc lepiej:
```
clients = Client.includes(:address).limit(10)
 
clients.each do |client|
  puts client.address.postcode
end
```
Co sprawia, że wykonują się 2 zapytania, a nie 11.
```
SELECT * FROM clients LIMIT 10
SELECT addresses.* FROM addresses
  WHERE (addresses.client_id IN (1,2,3,4,5,6,7,8,9,10))
```
Możliwe jest także przekazywanie tablic oraz hashy.
```
Article.includes(:category, :comments)
```
Zostaną załadowane wszystkie artykuły oraz ich kategorie i komentarze.
```
Category.includes(articles: [{ comments: :guest }, :tags]).find(1)
```
Zostanie znaleziona kategoria o id = 1 oraz wszystkie jej artykuły, tagi tych artykułów i komentarze, a także wszyscy goście z komentarzy.

Do metody `includes` można dołączyć metodę `where`. 
```
Article.includes(:comments).where(comments: { visible: true })
```
Spowoduje to stworzenie `LEFT OUTER JOIN`:
```
SELECT "articles"."id" AS t0_r0, ... "comments"."updated_at" AS t1_r5 FROM "articles" LEFT OUTER JOIN "comments" ON "comments"."article_id" = "articles"."id" WHERE (comments.visible = 1)
```

### Scopes
Scope pozwala na odwoływanie się do często używanych zapytań jako metod wywoływanych na obiektach lub modelach. Można zawierać w nich wszystkie inne metody takie jak `where`, `joins` itp.
```
class Article < ApplicationRecord
  scope :published, -> { where(published: true) }
end
```
Scope'y można ze sobą łączyć np.
```
class Article < ApplicationRecord
  scope :published,               -> { where(published: true) }
  scope :published_and_commented, -> { published.where("comments_count > 0") }
end
```

### Arel
DSL używany w Railsach do tworzenia zapytań korzysta z biblioteki Arel, w której samemu można tworzyć zapytania. Arel to narzędzie służące do tworzenia złożonych zapytań SQL.
Railsy udostępniają metodę `arel_table`, która daje dostęp do interfejsu Arela.
```
def products
  @products ||= Product.arel_table
end
```
Zmienna `@products` będzie obiektem klasy `Arel::Table` zachowującym się jak hash, który zawiera każdą kolumnę tabeli `products`. Każda kolumna w Arelu jest `Node`em. Każdy `Node` ma dostępne metody, służace do tworzenia query. Np.
`products[:category_id].eq(categories[:id]).and(categories[:category_name].matches("#{category}"))`