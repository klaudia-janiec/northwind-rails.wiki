## Czym jest Active Record?
We wzorcu MVC Active Record reprezentuje M, czyli model. Jest to warstwa odpowiadająca za reprezentację obiektów, które przechowywane są w bazie danych.

### Wzorzec Active Record jako ORM
Active record to wzorzec projektowy, który przechowuje w pamięci obiekty z relacyjnej bazy dancyh. Każdy obiekt można tworzyć, modyfikować i usuwać. Tabela lub widok w bazie danych jest przedstawiony w formie klasy, natomiast każda instancja danej klasy odpowiada odpowiedniemy rzędowi w tabeli. Kiedy tworzony jest obiekt, do tabeli dodawany jest nowy rząd, kiedy obiekt jest modyfikowany odpowiedni rząd jest zmieniany. Kiedy obiekt jest usuwany usuwana jest też krotka z bazy danych. Wzorzec ten jest wykorzystywany w mapowaniu obiektowo-relacyjnym (ORM - Object-Ralational Mapping). Active Record udostępnia następujące mechanizmy:
- reprezentacja modelu,
- reprezentacja asocjacji między modelami,
- reprezentacja dziedziczenia w modelach,
- weryfikacja modelu przed zapisem do bazy,
- obiektowo zorientowane operacje na bazie.

### Konwencja ponad konfiguracją (Convention over Configuration)
W Ruby on Rails istnieje dużo konwencji, która zaoszczędza czas spędzony na konfiguracji. Tak samo też jest w Active Recordzie.
#### Konwencje w nazewnictwie
Mapowanie między modelami, a tabelami w bazie danej wymaga pewnych konwencji. Dzięki mechanizmowi pluralizacji (zarówno regularnej jak i nieregularnej) Railsy znajdują tabelę w bazie danej zmapowaną do odpowiedniego modelu. Nazwa modelu powinna być pojedyncza, z pierwszą literą każdego wyrazu napisaną wielką literą. Nazwa odpowiadającej mu tabeli w bazie danych powinna być w liczbie mnogiej, w której poszczególne słowa oddzielone są podkreśleniem, bez wielkich liter. Przykładem z projektu może być model `OrderDetail` i odpowiadająca mu tabela `order_details`.
#### Konwencje w schema
- **klucze obce** - według konwencji pole to nazywa się `nazwa_tabeli_w_liczbie_pojedynczej_id`. Na przykład w tabeli `order_details` kluczem obcym `order_id`.
- **klucze główne** - domyślnie Active Record używa kolumny o typie `integer` i nazywa go `id`. Tworząc tabelę, kolumna ta tworzy się automatycznie.
- **created_at** - automatycznie tworzone pole, które ustawiane jest na aktualną datę i czas, kiedy obiekt jest zapisywany do bazy,
- **updated_at** - automatycznie tworzone pole, które ustawiane jest na aktualną datę i czas, kiedy obiekt jest modyfikowany w bazie.