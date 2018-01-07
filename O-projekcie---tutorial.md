## Tutorial
### Schemat bazy danych
Tworząc bazę danych oparto się o jej schemat:
[[/images/baza-northwind.png|Schemat bazy danych]]

Aby podążyć za konwencją Railsów nazwy wszystkich tabel zmieniono na [snake case oraz nadano im nazwy w liczbie mnogiej](http://guides.rubyonrails.org/active_record_basics.html#naming-conventions):
1. `CustomerDemographics` -> `customer_demographics`
2. `CustomerCustomerDemo` -> `customer_customer_demos`
3. `Customers` -> `customers`
4. `Orders` -> `orders`
5. `Employees` -> `employees`
6. `Shippers` -> `shippers`
7. `EmployeeTerritories` -> `employee_territories`
8. `Territories` -> `territories`
9. `Region` -> `regions`
10. `Order Details` -> `order_details`
11. `Products` -> `products`
12. `Categories` -> `categories`
13. `Suppliers` -> `suppliers`

Railsy domyślnie nie wspierają złożonych kluczy głównych, więc do tabel `employee_territories`, `order_details`, `customer_customer_demos`, dodano domyślny klucz główny `id`, a na kolumny wchodzące w skład klucza głównego dodano index na uniqueness.

Wszystkie nazwy kolumn zostały zmienione z camel case na snake case, gdyż tak jest w konwencji Railsów.

[Nazwy kluczy głównych dla tabel `suppliers`, `products`, `categories`, `regions`, `territories`, `shippers`, `employees`, `orders`, `customers` zostały zmienione na `id`.](http://guides.rubyonrails.org/active_record_basics.html#schema-conventions)

Stworzono również plik seedujący bazę danych, który został pobrany z https://github.com/pthom/northwind_psql/blob/master/northwind.sql

Konfiguracja środowiska oraz konfiguracja projektu zostały opisane [w punkcie 1](https://github.com/klaudia-janiec/northwind-rails/wiki/Konfiguracja-%C5%9Brodowiska-Ubuntu) oraz [w punkcie 2](https://github.com/klaudia-janiec/northwind-rails/wiki/Konfiguracja-projektu)

Po uruchomieniu aplikacji pojawia się strona główna:
[[images/hello.png]]

### Produkty
Na stronie głównej produktów znajdują się wszystkie produkty wraz z ich id, nazwą, nazwą kategorii oraz nazwą dostawcy. Dla każdego produktu można wyświetlać ich szczegóły, uaktualniać oraz kasować. Można także filtrować produkty po nazwie i nazwie kategorii oraz stworzyć nowy produkt.
[[images/products_main.png]]
Railsy udostępniają różne metody służące do eager load. Ten mechanizm jest tutaj niezbędny ze względu na pojawiające się na stronie informacje z innych tabel niż `products`. Porównanie tych metod można znaleźć na stronie [[eager-loading]].

#### Filtrowanie
Filtrowanie oparto o scopy, które omówiono w [[Active-Record-query-interface#scopes]]. Można filtrować po kategorii oraz po nazwie produktu. Np.
[[images/products-filter.png]]
Generuje query:
[[images/products_filter_query.png]]
Wybierane są wszystkie kategorie, ponieważ informacje o nich potrzebne są na rozwijanej liście.

#### Tworzenie
Przechodząc na stronę `products/new` ukazuje się formularz do wypełnienia:
[[images/product-new.png]]
Po zatwierdzeniu formularza generuje się query:
[[images/products-create.png]]
Można tutaj zauważyć, że cała operacja wstawiania produktu do bazy danych otoczona jest transakcją.

#### Wyświetlanie szczegółów
Odwiedzając `products/:id` można zobaczyć szczegóły produktu. Do tej strony następuje także przekierowanie po stworzeniu oraz zmodyfikowaniu produktu.
[[images/product-show.png]]
Tworzy się query:
[[images/product-show-query.png]]

#### Modyfikacja
Do strony, w której możemy zmodyfikować produkt możemy przejść albo z `products`, albo z `products/:id`. Pojawia się tutaj predefiniowany formularz z atrybutami produktu, który można zmieniać.
[[images/product-edit.png]]
Po kliknięciu przycisku `Submit` obiekt zmieniany jest w bazie poprzez query:
[[images/product-update.png]]
Operacja `update` występuje w transakcji.

#### Kasowanie
Po kliknięciu przycisku `Delete`, następuje skasowanie produktu, z użyciem następującego query:
[[images/product-delete.png]]
Operacja kasowania obiektu występuje w transakcji.

### Zamówienia
Na stronie głównej zamówień znajdują się wszystkie zamówienia wraz z ich id, ceną, produktami zamówionymi, nazwami dostawcy, klienta oraz pracownika. Dla każdego zamówiania można wyświetlać ich szczegóły, uaktualniać oraz kasować. Można także filtrować zamówienia po produkcie, dostawcy, kliencie, pracowniku, minimalnej i maksymalnej cenie całkowitej oraz stworzyć nowe zamówienie.
[[images/orders-main.png]]
Railsy udostępniają różne metody służące do eager load. Ten mechanizm jest tutaj niezbędny ze względu na pojawiające się na stronie informacje z innych tabel niż `orders`. Wybrano tutaj metodę z jednym query na każdą relację, ze względu na ich ilość. Jest to optymalniejsze podejście w takim przypadku co pokazano w rozdziale [[eager-loading]].

#### Filtrowanie
Filtrowanie oparto o scopy, które omówiono w [[Active-Record-query-interface#scopes]]. Można filtrować po kategorii oraz po produkcie, dostawcy, kliencie, pracowniku, minimalnej i maksymalnej cenie całkowitej. Np.
[[images/orders-filter.png]]
Generuje query:
[[images/orders-filter-query.png]]
Wybierane są wszystkie produkty, dostawcy, klienci, pracownicy, ponieważ informacje o nich potrzebne są na rozwijanych listach.

#### Tworzenie
Przechodząc na stronę `orders/new` ukazuje się formularz do wypełnienia:
[[images/order-new.png]]
Po zatwierdzeniu formularza generuje się query:
[[images/order-create.png]]
Widzimy tutaj trzy operacje zapisu do bazy danych. W pierwszej zapisywany jest sam `order`, natomiast w drugiej i trzeciej `order_details`. Przed tymi operacjami pobierane są dwa produkty, ponieważ przed każdym zapisem `order_detail` do bazy kopiowana jest do niego cena jednostkowa z danego produktu. Wszystkie pięć operacji dzieją się w transakcji.

#### Wyświetlanie szczegółów
Odwiedzając `orders/:id` można zobaczyć szczegóły zamówienia. Do tej strony następuje także przekierowanie po stworzeniu oraz zmodyfikowaniu zamówienia.
[[images/order-show.png]]
Tworzy się query:
[[images/order-show-query.png]]

#### Modyfikacja
Do strony, w której możemy zmodyfikować zamówienie możemy przejść albo z `orders`, albo z `orders/:id`. Pojawia się tutaj predefiniowany formularz z atrybutami zamówienia, który można zmieniać. Można też zmieniać zamówione produkty, dodawać nowe oraz usuwać stare. Przy każdej zmianie cena całkowita na dole strony jest uaktualniania. Usunięto jeden produkt, zmieniono zamówienie istniejącego oraz dodano nowy. Zmieniono także datę dostawy, klienta, pracownika, dostawcę oraz opłatę za przesyłkę.
[[images/order-edit.png]]
Po kliknięciu przycisku `Submit` obiekt zmieniany jest w bazie poprzez query:
[[images/order-update.png]]
Wszystkie operacje `update`, `insert` oraz `delete` występują w transakcji.

#### Kasowanie
Po kliknięciu przycisku `Delete`, następuje skasowanie zamówienia, z użyciem następującego query:
[[images/order-delete.png]]
Usuwany jest zarówno order jak i powiązane z nim order details. Wszystko to dzieje się w transakcji.

### Raport
Po wejściu na `/reports` można stworzyć raport, który zwraca wszystkich klientów, którzy nie złożyli żadnego zamówienia w danym czasie na żaden produkt z danej kategorii.
[[images/reports_main.png]]
Zapytanie budowane jest za pomocą Arela o którym więcej można się dowiedzieć w [[Active-Record-query-interface#arel]].
Tworzone jest query:
[[images/reports-query.png]]
