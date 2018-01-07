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
Railsy udostępniają różne metody służące do eager load. Ten mechanizm jest tutaj niezbędny ze względu na pojawiające się na stronie informacje z innych tabel niż `products`. Porównanie tych metod na przykładzie tabeli `products` oraz `orders` można znaleźć na stronie [[join vs includes vs eager_load vs preload]].

#### Filtrowanie
#### Wyświetlanie szczegółów
#### Modyfikacja
#### Kasowanie

### Zamówienia
#### Filtrowanie
#### Wyświetlanie szczegółów
#### Modyfikacja
#### Kasowanie

### Raport
