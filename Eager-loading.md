## Eager loading
Eager loading służy do uniknięcia problemu N+1 query. Jeśli wiemy, że będziemy używać obiektu i obiektów będących z nim w relacji ładujemy wszystkie potrzebne obiekty od razu.

`includes` zapobiega problemowi N+1 query poprzez tworzenie jednego zapytania dla danego obiektu i po jednym dla każdej relacji.
`includes` tworzy `LEFT OUTER JOIN` zamiast oddzielnych query w dwóch przypadkach:
1. Któryś z atrybutów modelu zostanie użyte w `where` lub `order`. Np.
```
irb(main):002:0> Product.includes(:category).where(categories: { id: 3 })
  SQL (2.8ms)  SELECT  "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" WHERE "categories"."id" = $1 LIMIT $2  [["id", 3], ["LIMIT", 11]]
```
2. Można wymusić poprzez dodanie `references`. W Railsach `includes` + `references` można zastąpić jedną metodą, która daje ten sam efekt: `eager_load`.

### Jedno query na każdą asocjację vs jedno query z joinem

---

W przypadku produktów, jeśli chcemy korzystać także z obiektów z relacji `categories` i `suppliers`:
```
irb(main):008:0> Product.includes(:category, :supplier)
  Product Load (1.2ms)  SELECT  "products".* FROM "products" LIMIT $1  [["LIMIT", 11]]
  Category Load (1.0ms)  SELECT "categories".* FROM "categories" WHERE "categories"."id" IN (1, 2, 7, 6, 8, 4)
  Supplier Load (1.1ms)  SELECT "suppliers".* FROM "suppliers" WHERE "suppliers"."id" IN (8, 1, 2, 3, 4, 5)
```
Jak widać wykonują się trzy query, w 3.3ms łącznie.
```
irb(main):009:0> Product.includes(:category, :supplier).references(:category, :supplier)
  SQL (2.7ms)  SELECT  "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3, "suppliers"."id" AS t2_r0, "suppliers"."company_name" AS t2_r1, "suppliers"."contact_name" AS t2_r2, "suppliers"."contact_title" AS t2_r3, "suppliers"."address" AS t2_r4, "suppliers"."city" AS t2_r5, "suppliers"."region" AS t2_r6, "suppliers"."postal_code" AS t2_r7, "suppliers"."country" AS t2_r8, "suppliers"."phone" AS t2_r9, "suppliers"."fax" AS t2_r10, "suppliers"."home_page" AS t2_r11 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" LEFT OUTER JOIN "suppliers" ON "suppliers"."id" = "products"."supplier_id" LIMIT $1  [["LIMIT", 11]]
```
Tutaj query wykonuje się w 2.7ms. Jest to niewiele mniej (ok. 20%) niż samo `includes`.

---

Natomiast jeśli chcemy otrzymać produkty przefiltrowane, tak że żaden nie zostaje zwrócony otrzymujemy:
```
irb(main):010:0> Product.includes(:category, :supplier).where("product_name LIKE '%Fake%'")
  Product Load (1.7ms)  SELECT  "products".* FROM "products" WHERE (product_name LIKE '%Fake%') LIMIT $1  [["LIMIT", 11]]
```
Widać tutaj, że dwie niepotrzebne query się nie wykonują.
W przypadku joina:
```
irb(main):011:0> Product.includes(:category, :supplier).references(:category, :supplier).where("product_name LIKE '%Fake%'")
  SQL (2.6ms)  SELECT  "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3, "suppliers"."id" AS t2_r0, "suppliers"."company_name" AS t2_r1, "suppliers"."contact_name" AS t2_r2, "suppliers"."contact_title" AS t2_r3, "suppliers"."address" AS t2_r4, "suppliers"."city" AS t2_r5, "suppliers"."region" AS t2_r6, "suppliers"."postal_code" AS t2_r7, "suppliers"."country" AS t2_r8, "suppliers"."phone" AS t2_r9, "suppliers"."fax" AS t2_r10, "suppliers"."home_page" AS t2_r11 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" LEFT OUTER JOIN "suppliers" ON "suppliers"."id" = "products"."supplier_id" WHERE (product_name LIKE '%Fake%') LIMIT $1  [["LIMIT", 11]]
```
Jak widać wykonujemy tu left outer join'a mimo, że tak naprawdę go nie potrzebujemy. Samo `includes` jest szybsze o ponad połowę.

---

Kiedy chcemy otrzymać jeden produkt:
```
irb(main):012:0> Product.includes(:category, :supplier).find(1)
  Product Load (1.1ms)  SELECT  "products".* FROM "products" WHERE "products"."id" = $1 LIMIT $2  [["id", 1], ["LIMIT", 1]]
  Category Load (1.0ms)  SELECT "categories".* FROM "categories" WHERE "categories"."id" = 1
  Supplier Load (1.1ms)  SELECT "suppliers".* FROM "suppliers" WHERE "suppliers"."id" = 8
```
Co w sumie daje 3.2ms, czyli prawie tyle samo co przy zwracaniu wszystkich produktów.
Dla joina:
```
=> #<Product id: 1, product_name: "Chai", supplier_id: 8, category_id: 1, quantity_per_unit: "10 boxes x 30 bags", unit_price: 18, units_in_stock: 39, units_on_order: 0, reorder_level: 10, discountinued: 1>
irb(main):013:0> Product.includes(:category, :supplier).references(:category, :supplier).find(1)
  SQL (1.8ms)  SELECT  "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3, "suppliers"."id" AS t2_r0, "suppliers"."company_name" AS t2_r1, "suppliers"."contact_name" AS t2_r2, "suppliers"."contact_title" AS t2_r3, "suppliers"."address" AS t2_r4, "suppliers"."city" AS t2_r5, "suppliers"."region" AS t2_r6, "suppliers"."postal_code" AS t2_r7, "suppliers"."country" AS t2_r8, "suppliers"."phone" AS t2_r9, "suppliers"."fax" AS t2_r10, "suppliers"."home_page" AS t2_r11 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" LEFT OUTER JOIN "suppliers" ON "suppliers"."id" = "products"."supplier_id" WHERE "products"."id" = $1 LIMIT $2  [["id", 1], ["LIMIT", 1]]
```
W porównaniu z wersją bez `references`, ta jest prawie 2 razy szybsza.

---

Kiedy chcemy dołączyć więcej relacji:
```
irb(main):029:0> Order.includes(:customer, :employee, :shipper, order_details: :product)
  Order Load (1.2ms)  SELECT  "orders".* FROM "orders" LIMIT $1  [["LIMIT", 11]]
  Customer Load (1.5ms)  SELECT "customers".* FROM "customers" WHERE "customers"."id" IN (85, 79, 34, 84, 76, 14, 68, 88, 35, 20)
  Employee Load (1.6ms)  SELECT "employees".* FROM "employees" WHERE "employees"."id" IN (5, 6, 4, 3, 9, 1)
  Shipper Load (1.1ms)  SELECT "shippers".* FROM "shippers" WHERE "shippers"."id" IN (3, 1, 2)
  OrderDetail Load (1.4ms)  SELECT "order_details".* FROM "order_details" WHERE "order_details"."order_id" IN (10248, 10249, 10250, 10251, 10252, 10253, 10254, 10255, 10256, 10257, 10258)
  Product Load (2.4ms)  SELECT "products".* FROM "products" WHERE "products"."id" IN (72, 42, 11, 51, 14, 65, 41, 57, 22, 60, 33, 20, 49, 39, 31, 74, 55, 24, 59, 36, 16, 2, 77, 53, 27, 32, 5)

```
Co w sumie daje 9.2ms.
Dla joina:
```
irb(main):031:0> Order.includes(:customer, :employee, :shipper, order_details: :product).references(:customer, :employee, :shipper, order_details: :product)
  SQL (2.9ms)  SELECT  DISTINCT "orders"."id" FROM "orders" LEFT OUTER JOIN "customers" ON "customers"."id" = "orders"."customer_id" LEFT OUTER JOIN "employees" ON "employees"."id" = "orders"."employee_id" LEFT OUTER JOIN "shippers" ON "shippers"."id" = "orders"."ship_via" LEFT OUTER JOIN "order_details" ON "order_details"."order_id" = "orders"."id" LEFT OUTER JOIN "products" ON "products"."id" = "order_details"."product_id" LIMIT $1  [["LIMIT", 11]]
  SQL (8.8ms)  SELECT "orders"."id" AS t0_r0, "orders"."customer_id" AS t0_r1, "orders"."employee_id" AS t0_r2, "orders"."order_date" AS t0_r3, "orders"."required_date" AS t0_r4, "orders"."shipped_date" AS t0_r5, "orders"."ship_via" AS t0_r6, "orders"."freight" AS t0_r7, "orders"."ship_name" AS t0_r8, "orders"."ship_address" AS t0_r9, "orders"."ship_city" AS t0_r10, "orders"."ship_region" AS t0_r11, "orders"."ship_postal_code" AS t0_r12, "orders"."ship_country" AS t0_r13, "customers"."id" AS t1_r0, "customers"."company_name" AS t1_r1, "customers"."contact_name" AS t1_r2, "customers"."contact_title" AS t1_r3, "customers"."address" AS t1_r4, "customers"."city" AS t1_r5, "customers"."region" AS t1_r6, "customers"."postal_code" AS t1_r7, "customers"."country" AS t1_r8, "customers"."phone" AS t1_r9, "customers"."fax" AS t1_r10, "employees"."id" AS t2_r0, "employees"."last_name" AS t2_r1, "employees"."first_name" AS t2_r2, "employees"."title" AS t2_r3, "employees"."title_of_courtesy" AS t2_r4, "employees"."birth_date" AS t2_r5, "employees"."hire_date" AS t2_r6, "employees"."address" AS t2_r7, "employees"."city" AS t2_r8, "employees"."region" AS t2_r9, "employees"."postal_code" AS t2_r10, "employees"."country" AS t2_r11, "employees"."home_phone" AS t2_r12, "employees"."extension" AS t2_r13, "employees"."photo" AS t2_r14, "employees"."notes" AS t2_r15, "employees"."reports_to" AS t2_r16, "employees"."photo_path" AS t2_r17, "shippers"."id" AS t3_r0, "shippers"."company_name" AS t3_r1, "shippers"."phone" AS t3_r2, "order_details"."id" AS t4_r0, "order_details"."order_id" AS t4_r1, "order_details"."product_id" AS t4_r2, "order_details"."unit_price" AS t4_r3, "order_details"."quantity" AS t4_r4, "order_details"."discount" AS t4_r5, "products"."id" AS t5_r0, "products"."product_name" AS t5_r1, "products"."supplier_id" AS t5_r2, "products"."category_id" AS t5_r3, "products"."quantity_per_unit" AS t5_r4, "products"."unit_price" AS t5_r5, "products"."units_in_stock" AS t5_r6, "products"."units_on_order" AS t5_r7, "products"."reorder_level" AS t5_r8, "products"."discountinued" AS t5_r9 FROM "orders" LEFT OUTER JOIN "customers" ON "customers"."id" = "orders"."customer_id" LEFT OUTER JOIN "employees" ON "employees"."id" = "orders"."employee_id" LEFT OUTER JOIN "shippers" ON "shippers"."id" = "orders"."ship_via" LEFT OUTER JOIN "order_details" ON "order_details"."order_id" = "orders"."id" LEFT OUTER JOIN "products" ON "products"."id" = "order_details"."product_id" WHERE "orders"."id" IN (10248, 10249, 10250, 10251, 10252, 10253, 10254, 10255, 10256, 10257, 10258)
```
Co daje w sumie 11.8ms. `includes` jest szybsze o ok 20%.

---

Kiedy chcemy dołączyć więcej relacji i zawężamy rezultat do jednego:
```
irb(main):035:0> Order.includes(:customer, :employee, :shipper, order_details: :product).find(10248)  Order Load (1.0ms)  SELECT  "orders".* FROM "orders" WHERE "orders"."id" = $1 LIMIT $2  [["id", 10248], ["LIMIT", 1]]
  Customer Load (1.0ms)  SELECT "customers".* FROM "customers" WHERE "customers"."id" = 85
  Employee Load (0.9ms)  SELECT "employees".* FROM "employees" WHERE "employees"."id" = 5
  Shipper Load (0.8ms)  SELECT "shippers".* FROM "shippers" WHERE "shippers"."id" = 3
  OrderDetail Load (0.9ms)  SELECT "order_details".* FROM "order_details" WHERE "order_details"."order_id" = 10248
  Product Load (1.0ms)  SELECT "products".* FROM "products" WHERE "products"."id" IN (72, 42, 11)
```
Co w sumie daje 5.6ms.

Dla joina:
```
irb(main):036:0> Order.eager_load(:customer, :employee, :shipper, order_details: :product).find(10248)
SQL (2.8ms)  SELECT  DISTINCT "orders"."id" FROM "orders" LEFT OUTER JOIN "customers" ON "customers"."id" = "orders"."customer_id" LEFT OUTER JOIN "employees" ON "employees"."id" = "orders"."employee_id" LEFT OUTER JOIN "shippers" ON "shippers"."id" = "orders"."ship_via" LEFT OUTER JOIN "order_details" ON "order_details"."order_id" = "orders"."id" LEFT OUTER JOIN "products" ON "products"."id" = "order_details"."product_id" WHERE "orders"."id" = $1 LIMIT $2  [["id", 10248], ["LIMIT", 1]]
  SQL (6.1ms)  SELECT "orders"."id" AS t0_r0, "orders"."customer_id" AS t0_r1, "orders"."employee_id" AS t0_r2, "orders"."order_date" AS t0_r3, "orders"."required_date" AS t0_r4, "orders"."shipped_date" AS t0_r5, "orders"."ship_via" AS t0_r6, "orders"."freight" AS t0_r7, "orders"."ship_name" AS t0_r8, "orders"."ship_address" AS t0_r9, "orders"."ship_city" AS t0_r10, "orders"."ship_region" AS t0_r11, "orders"."ship_postal_code" AS t0_r12, "orders"."ship_country" AS t0_r13, "customers"."id" AS t1_r0, "customers"."company_name" AS t1_r1, "customers"."contact_name" AS t1_r2, "customers"."contact_title" AS t1_r3, "customers"."address" AS t1_r4, "customers"."city" AS t1_r5, "customers"."region" AS t1_r6, "customers"."postal_code" AS t1_r7, "customers"."country" AS t1_r8, "customers"."phone" AS t1_r9, "customers"."fax" AS t1_r10, "employees"."id" AS t2_r0, "employees"."last_name" AS t2_r1, "employees"."first_name" AS t2_r2, "employees"."title" AS t2_r3, "employees"."title_of_courtesy" AS t2_r4, "employees"."birth_date" AS t2_r5, "employees"."hire_date" AS t2_r6, "employees"."address" AS t2_r7, "employees"."city" AS t2_r8, "employees"."region" AS t2_r9, "employees"."postal_code" AS t2_r10, "employees"."country" AS t2_r11, "employees"."home_phone" AS t2_r12, "employees"."extension" AS t2_r13, "employees"."photo" AS t2_r14, "employees"."notes" AS t2_r15, "employees"."reports_to" AS t2_r16, "employees"."photo_path" AS t2_r17, "shippers"."id" AS t3_r0, "shippers"."company_name" AS t3_r1, "shippers"."phone" AS t3_r2, "order_details"."id" AS t4_r0, "order_details"."order_id" AS t4_r1, "order_details"."product_id" AS t4_r2, "order_details"."unit_price" AS t4_r3, "order_details"."quantity" AS t4_r4, "order_details"."discount" AS t4_r5, "products"."id" AS t5_r0, "products"."product_name" AS t5_r1, "products"."supplier_id" AS t5_r2, "products"."category_id" AS t5_r3, "products"."quantity_per_unit" AS t5_r4, "products"."unit_price" AS t5_r5, "products"."units_in_stock" AS t5_r6, "products"."units_on_order" AS t5_r7, "products"."reorder_level" AS t5_r8, "products"."discountinued" AS t5_r9 FROM "orders" LEFT OUTER JOIN "customers" ON "customers"."id" = "orders"."customer_id" LEFT OUTER JOIN "employees" ON "employees"."id" = "orders"."employee_id" LEFT OUTER JOIN "shippers" ON "shippers"."id" = "orders"."ship_via" LEFT OUTER JOIN "order_details" ON "order_details"."order_id" = "orders"."id" LEFT OUTER JOIN "products" ON "products"."id" = "order_details"."product_id" WHERE "orders"."id" = $1 AND "orders"."id" = 10248  [["id", 10248]]
```
Otrzymujemy wtedy wynik w 8.9s.

Podsumowując wydajność obu podejść, im więcej relacji chcemy dołączyć tym bardziej opłacalne jest podejście z jednym query na każdą asocjację niż z jednym query zawierającym olbrzymiego joina. Jeśli dołączamy mało relacji (jedna, dwie) to bardziej opłacalne jest podejście z `LEFT OUTER JOIN`. Jeśli przy okazji filtrujemy rezultat, tak że dostajemy pustą relację wtedy bardziej opłacalne będzie podejście z samym `includes`.
