## Eager loading
Eager loading służy do uniknięcia problemu N+1 query. Jeśli wiemy, że będziemy używać obiektu i obiektów będących z nim w relacji ładujemy wszystkie potrzebne obiekty od razu.

`includes` zapobiega problemowi N+1 query poprzez tworzenie jednego zapytania dla danego obiektu i po jednym dla każdej relacji.
`includes` tworzy `LEFT OUTER JOIN` zamiast oddzielnych query w dwóch przypadkach:
1. Któryś z atrybutów modelu zostanie użyte w `where` lub `order`. Np.
```
irb(main):025:0> Product.includes(:category).where(categories: { id: 3 }).to_a
  SQL (1.5ms)  SELECT "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" WHERE "categories"."id" = $1  [["id", 3]]
```
2. Można wymusić poprzez dodanie `references`. W Railsach `includes` + `references` można zastąpić jedną metodą, która daje ten sam efekt: `eager_load`.

### Jedno query na każdą asocjację vs jedno query z joinem

---

W przypadku produktów, jeśli chcemy korzystać także z obiektów z relacji `categories` i `suppliers`:
```
irb(main):008:0> Product.includes(:category, :supplier).to_a
  Product Load (1.7ms)  SELECT "products".* FROM "products"
  Category Load (0.9ms)  SELECT "categories".* FROM "categories" WHERE "categories"."id" IN (1, 2, 7, 6, 8, 4, 3, 5)
  Supplier Load (1.7ms)  SELECT "suppliers".* FROM "suppliers" WHERE "suppliers"."id" IN (8, 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29)
```
Jak widać wykonują się trzy query, w 4.3ms łącznie.
```
irb(main):028:0> Product.includes(:category, :supplier).references(:category, :supplier).to_a
  SQL (4.0ms)  SELECT "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3, "suppliers"."id" AS t2_r0, "suppliers"."company_name" AS t2_r1, "suppliers"."contact_name" AS t2_r2, "suppliers"."contact_title" AS t2_r3, "suppliers"."address" AS t2_r4, "suppliers"."city" AS t2_r5, "suppliers"."region" AS t2_r6, "suppliers"."postal_code" AS t2_r7, "suppliers"."country" AS t2_r8, "suppliers"."phone" AS t2_r9, "suppliers"."fax" AS t2_r10, "suppliers"."home_page" AS t2_r11 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" LEFT OUTER JOIN "suppliers" ON "suppliers"."id" = "products"."supplier_id"
```
Tutaj query wykonuje się w 4.0ms. Prawie tyle samo co `includes`.

---

Natomiast jeśli chcemy otrzymać produkty przefiltrowane, tak że żaden nie zostaje zwrócony otrzymujemy:
```
irb(main):037:0> Product.includes(:category, :supplier).where("product_name LIKE '%Fake%'").to_a
  Product Load (1.5ms)  SELECT "products".* FROM "products" WHERE (product_name LIKE '%Fake%')
```
Widać tutaj, że dwie niepotrzebne query się nie wykonują.
W przypadku joina:
```
irb(main):038:0> Product.includes(:category, :supplier).references(:category, :supplier).where("product_name LIKE '%Fake%'").to_a
  SQL (2.3ms)  SELECT "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3, "suppliers"."id" AS t2_r0, "suppliers"."company_name" AS t2_r1, "suppliers"."contact_name" AS t2_r2, "suppliers"."contact_title" AS t2_r3, "suppliers"."address" AS t2_r4, "suppliers"."city" AS t2_r5, "suppliers"."region" AS t2_r6, "suppliers"."postal_code" AS t2_r7, "suppliers"."country" AS t2_r8, "suppliers"."phone" AS t2_r9, "suppliers"."fax" AS t2_r10, "suppliers"."home_page" AS t2_r11 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" LEFT OUTER JOIN "suppliers" ON "suppliers"."id" = "products"."supplier_id" WHERE (product_name LIKE '%Fake%')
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
Co w sumie daje 3.2ms.
Dla joina:
```
irb(main):013:0> Product.includes(:category, :supplier).references(:category, :supplier).find(1)
  SQL (1.8ms)  SELECT  "products"."id" AS t0_r0, "products"."product_name" AS t0_r1, "products"."supplier_id" AS t0_r2, "products"."category_id" AS t0_r3, "products"."quantity_per_unit" AS t0_r4, "products"."unit_price" AS t0_r5, "products"."units_in_stock" AS t0_r6, "products"."units_on_order" AS t0_r7, "products"."reorder_level" AS t0_r8, "products"."discountinued" AS t0_r9, "categories"."id" AS t1_r0, "categories"."category_name" AS t1_r1, "categories"."description" AS t1_r2, "categories"."picture" AS t1_r3, "suppliers"."id" AS t2_r0, "suppliers"."company_name" AS t2_r1, "suppliers"."contact_name" AS t2_r2, "suppliers"."contact_title" AS t2_r3, "suppliers"."address" AS t2_r4, "suppliers"."city" AS t2_r5, "suppliers"."region" AS t2_r6, "suppliers"."postal_code" AS t2_r7, "suppliers"."country" AS t2_r8, "suppliers"."phone" AS t2_r9, "suppliers"."fax" AS t2_r10, "suppliers"."home_page" AS t2_r11 FROM "products" LEFT OUTER JOIN "categories" ON "categories"."id" = "products"."category_id" LEFT OUTER JOIN "suppliers" ON "suppliers"."id" = "products"."supplier_id" WHERE "products"."id" = $1 LIMIT $2  [["id", 1], ["LIMIT", 1]]
```
W porównaniu z wersją bez `references`, ta jest prawie 2 razy szybsza.

---

Kiedy chcemy dołączyć więcej relacji:
```
irb(main):039:0> Order.includes(:customer, :employee, :shipper, order_details: :product).to_a
  Order Load (5.3ms)  SELECT "orders".* FROM "orders"
  Customer Load (3.0ms)  SELECT "customers".* FROM "customers" WHERE "customers"."id" IN (85, 79, 34, 84, 76, 14, 68, 88, 35, 20, 13, 56, 61, 65, 24, 7, 87, 25, 33, 89, 75, 63, 49, 80, 52, 5, 44, 69, 46, 67, 66, 11, 15, 81, 37, 86, 30, 55, 48, 2, 77, 18, 38, 58, 39, 71, 8, 28, 9, 51, 60, 73, 21, 41, 59, 4, 72, 17, 19, 3, 29, 83, 62, 91, 36, 70, 10, 47, 23, 54, 27, 31, 16, 64, 43, 42, 6, 53, 12, 32, 50, 82, 45, 90, 78, 1, 26, 74, 40)
  Employee Load (1.4ms)  SELECT "employees".* FROM "employees" WHERE "employees"."id" IN (5, 6, 4, 3, 9, 1, 8, 2, 7)
  Shipper Load (1.1ms)  SELECT "shippers".* FROM "shippers" WHERE "shippers"."id" IN (3, 1, 2)
  OrderDetail Load (15.5ms)  SELECT "order_details".* FROM "order_details" WHERE "order_details"."order_id" IN (10248, 10249, 10250, 10251, 10252, 10253, 10254, 10255, 10256, 10257, 10258, 10259, 10260, 10261, 10262, 10263, 10264, 10265, 10266, 10267, 10268, 10269, 10270, 10271, 10272, 10273, 10274, 10275, 10276, 10277, 10278, 10279, 10280, 10281, 10282, 10283, 10284, 10285, 10286, 10287, 10288, 10289, 10290, 10291, 10292, 10293, 10294, 10295, 10296, 10297, 10298, 10299, 10300, 10301, 10302, 10303, 10304, 10305, 10306, 10307, 10308, 10309, 10310, 10311, 10312, 10313, 10314, 10315, 10316, 10317, 10318, 10319, 10320, 10321, 10322, 10323, 10324, 10325, 10326, 10327, 10328, 10329, 10330, 10331, 10332, 10333, 10334, 10335, 10336, 10337, 10338, 10339, 10340, 10341, 10342, 10343, 10344, 10345, 10346, 10347, 10348, 10349, 10350, 10351, 10352, 10353, 10354, 10355, 10356, 10357, 10358, 10359, 10360, 10361, 10362, 10363, 10364, 10365, 10366, 10367, 10368, 10369, 10370, 10371, 10372, 10373, 10374, 10375, 10376, 10377, 10378, 10379, 10380, 10381, 10382, 10383, 10384, 10385, 10386, 10387, 10388, 10389, 10390, 10391, 10392, 10393, 10394, 10395, 10396, 10397, 10398, 10399, 10400, 10401, 10402, 10403, 10404, 10405, 10406, 10407, 10408, 10409, 10410, 10411, 10412, 10413, 10414, 10415, 10416, 10417, 10418, 10419, 10420, 10421, 10422, 10423, 10424, 10425, 10426, 10427, 10428, 10429, 10430, 10431, 10432, 10433, 10434, 10435, 10436, 10437, 10438, 10439, 10440, 10441, 10442, 10443, 10444, 10445, 10446, 10447, 10448, 10449, 10450, 10451, 10452, 10453, 10454, 10455, 10456, 10457, 10458, 10459, 10460, 10461, 10462, 10463, 10464, 10465, 10466, 10467, 10468, 10469, 10470, 10471, 10472, 10473, 10474, 10475, 10476, 10477, 10478, 10479, 10480, 10481, 10482, 10483, 10484, 10485, 10486, 10487, 10488, 10489, 10490, 10491, 10492, 10493, 10494, 10495, 10496, 10497, 10498, 10499, 10500, 10501, 10502, 10503, 10504, 10505, 10506, 10507, 10508, 10509, 10510, 10511, 10512, 10513, 10514, 10515, 10516, 10517, 10518, 10519, 10520, 10521, 10522, 10523, 10524, 10525, 10526, 10527, 10528, 10529, 10530, 10531, 10532, 10533, 10534, 10535, 10536, 10537, 10538, 10539, 10540, 10541, 10542, 10543, 10544, 10545, 10546, 10547, 10548, 10549, 10550, 10551, 10552, 10553, 10554, 10555, 10556, 10557, 10558, 10559, 10560, 10561, 10562, 10563, 10564, 10565, 10566, 10567, 10568, 10569, 10570, 10571, 10572, 10573, 10574, 10575, 10576, 10577, 10578, 10579, 10580, 10581, 10582, 10583, 10584, 10585, 10586, 10587, 10588, 10589, 10590, 10591, 10592, 10593, 10594, 10595, 10596, 10597, 10598, 10599, 10600, 10601, 10602, 10603, 10604, 10605, 10606, 10607, 10608, 10609, 10610, 10611, 10612, 10613, 10614, 10615, 10616, 10617, 10618, 10619, 10620, 10621, 10622, 10623, 10624, 10625, 10626, 10627, 10628, 10629, 10630, 10631, 10632, 10633, 10634, 10635, 10636, 10637, 10638, 10639, 10640, 10641, 10642, 10643, 10644, 10645, 10646, 10647, 10648, 10649, 10650, 10651, 10652, 10653, 10654, 10655, 10656, 10657, 10658, 10659, 10660, 10661, 10662, 10663, 10664, 10665, 10666, 10667, 10668, 10669, 10670, 10671, 10672, 10673, 10674, 10675, 10676, 10677, 10678, 10679, 10680, 10681, 10682, 10683, 10684, 10685, 10686, 10687, 10688, 10689, 10690, 10691, 10692, 10693, 10694, 10695, 10696, 10697, 10698, 10699, 10700, 10701, 10702, 10703, 10704, 10705, 10706, 10707, 10708, 10709, 10710, 10711, 10712, 10713, 10714, 10715, 10716, 10717, 10718, 10719, 10720, 10721, 10722, 10723, 10724, 10725, 10726, 10727, 10728, 10729, 10730, 10731, 10732, 10733, 10734, 10735, 10736, 10737, 10738, 10739, 10740, 10741, 10742, 10743, 10744, 10745, 10746, 10747, 10748, 10749, 10750, 10751, 10752, 10753, 10754, 10755, 10756, 10757, 10758, 10759, 10760, 10761, 10762, 10763, 10764, 10765, 10766, 10767, 10768, 10769, 10770, 10771, 10772, 10773, 10774, 10775, 10776, 10777, 10778, 10779, 10780, 10781, 10782, 10783, 10784, 10785, 10786, 10787, 10788, 10789, 10790, 10791, 10792, 10793, 10794, 10795, 10796, 10797, 10798, 10799, 10800, 10801, 10802, 10803, 10804, 10805, 10806, 10807, 10808, 10809, 10810, 10811, 10812, 10813, 10814, 10815, 10816, 10817, 10818, 10819, 10820, 10821, 10822, 10823, 10824, 10825, 10826, 10827, 10828, 10829, 10830, 10831, 10832, 10833, 10834, 10835, 10836, 10837, 10838, 10839, 10840, 10841, 10842, 10843, 10844, 10845, 10846, 10847, 10848, 10849, 10850, 10851, 10852, 10853, 10854, 10855, 10856, 10857, 10858, 10859, 10860, 10861, 10862, 10863, 10864, 10865, 10866, 10867, 10868, 10869, 10870, 10871, 10872, 10873, 10874, 10875, 10876, 10877, 10878, 10879, 10880, 10881, 10882, 10883, 10884, 10885, 10886, 10887, 10888, 10889, 10890, 10891, 10892, 10893, 10894, 10895, 10896, 10897, 10898, 10899, 10900, 10901, 10902, 10903, 10904, 10905, 10906, 10907, 10908, 10909, 10910, 10911, 10912, 10913, 10914, 10915, 10916, 10917, 10918, 10919, 10920, 10921, 10922, 10923, 10924, 10925, 10926, 10927, 10928, 10929, 10930, 10931, 10932, 10933, 10934, 10935, 10936, 10937, 10938, 10939, 10940, 10941, 10942, 10943, 10944, 10945, 10946, 10947, 10948, 10949, 10950, 10951, 10952, 10953, 10954, 10955, 10956, 10957, 10958, 10959, 10960, 10961, 10962, 10963, 10964, 10965, 10966, 10967, 10968, 10969, 10970, 10971, 10972, 10973, 10974, 10975, 10976, 10977, 10978, 10979, 10980, 10981, 10982, 10983, 10984, 10985, 10986, 10987, 10988, 10989, 10990, 10991, 10992, 10993, 10994, 10995, 10996, 10997, 10998, 10999, 11000, 11001, 11002, 11003, 11004, 11005, 11006, 11007, 11008, 11009, 11010, 11011, 11012, 11013, 11014, 11015, 11016, 11017, 11018, 11019, 11020, 11021, 11022, 11023, 11024, 11025, 11026, 11027, 11028, 11029, 11030, 11031, 11032, 11033, 11034, 11035, 11036, 11037, 11038, 11039, 11040, 11041, 11042, 11043, 11044, 11045, 11046, 11047, 11048, 11049, 11050, 11051, 11052, 11053, 11054, 11055, 11056, 11057, 11058, 11059, 11060, 11061, 11062, 11063, 11064, 11065, 11066, 11067, 11068, 11069, 11070, 11071, 11072, 11073, 11074, 11075, 11076, 11077, 11078)
  Product Load (2.8ms)  SELECT "products".* FROM "products" WHERE "products"."id" IN (72, 42, 11, 51, 14, 65, 41, 57, 22, 60, 33, 20, 49, 39, 31, 74, 55, 24, 59, 36, 16, 2, 77, 53, 27, 32, 5, 37, 21, 70, 62, 35, 56, 7, 30, 17, 12, 76, 40, 29, 43, 10, 71, 13, 28, 73, 63, 44, 75, 19, 15, 67, 1, 46, 34, 68, 54, 64, 3, 18, 69, 66, 6, 4, 58, 52, 25, 38, 26, 47, 23, 8, 50, 45, 48, 61, 9)
```
Co w sumie daje 29.1.
Dla joina:
```
irb(main):041:0> Order.includes(:customer, :employee, :shipper, order_details: :product).references(:customer, :employee, :shipper, order_details: :product).to_a
  SQL (36.8ms)  SELECT "orders"."id" AS t0_r0, "orders"."customer_id" AS t0_r1, "orders"."employee_id" AS t0_r2, "orders"."order_date" AS t0_r3, "orders"."required_date" AS t0_r4, "orders"."shipped_date" AS t0_r5, "orders"."ship_via" AS t0_r6, "orders"."freight" AS t0_r7, "orders"."ship_name" AS t0_r8, "orders"."ship_address" AS t0_r9, "orders"."ship_city" AS t0_r10, "orders"."ship_region" AS t0_r11, "orders"."ship_postal_code" AS t0_r12, "orders"."ship_country" AS t0_r13, "customers"."id" AS t1_r0, "customers"."company_name" AS t1_r1, "customers"."contact_name" AS t1_r2, "customers"."contact_title" AS t1_r3, "customers"."address" AS t1_r4, "customers"."city" AS t1_r5, "customers"."region" AS t1_r6, "customers"."postal_code" AS t1_r7, "customers"."country" AS t1_r8, "customers"."phone" AS t1_r9, "customers"."fax" AS t1_r10, "employees"."id" AS t2_r0, "employees"."last_name" AS t2_r1, "employees"."first_name" AS t2_r2, "employees"."title" AS t2_r3, "employees"."title_of_courtesy" AS t2_r4, "employees"."birth_date" AS t2_r5, "employees"."hire_date" AS t2_r6, "employees"."address" AS t2_r7, "employees"."city" AS t2_r8, "employees"."region" AS t2_r9, "employees"."postal_code" AS t2_r10, "employees"."country" AS t2_r11, "employees"."home_phone" AS t2_r12, "employees"."extension" AS t2_r13, "employees"."photo" AS t2_r14, "employees"."notes" AS t2_r15, "employees"."reports_to" AS t2_r16, "employees"."photo_path" AS t2_r17, "shippers"."id" AS t3_r0, "shippers"."company_name" AS t3_r1, "shippers"."phone" AS t3_r2, "order_details"."id" AS t4_r0, "order_details"."order_id" AS t4_r1, "order_details"."product_id" AS t4_r2, "order_details"."unit_price" AS t4_r3, "order_details"."quantity" AS t4_r4, "order_details"."discount" AS t4_r5, "products"."id" AS t5_r0, "products"."product_name" AS t5_r1, "products"."supplier_id" AS t5_r2, "products"."category_id" AS t5_r3, "products"."quantity_per_unit" AS t5_r4, "products"."unit_price" AS t5_r5, "products"."units_in_stock" AS t5_r6, "products"."units_on_order" AS t5_r7, "products"."reorder_level" AS t5_r8, "products"."discountinued" AS t5_r9 FROM "orders" LEFT OUTER JOIN "customers" ON "customers"."id" = "orders"."customer_id" LEFT OUTER JOIN "employees" ON "employees"."id" = "orders"."employee_id" LEFT OUTER JOIN "shippers" ON "shippers"."id" = "orders"."ship_via" LEFT OUTER JOIN "order_details" ON "order_details"."order_id" = "orders"."id" LEFT OUTER JOIN "products" ON "products"."id" = "order_details"."product_id"
```
Co daje w sumie 36.8ms. `includes` jest szybsze o ok 20%.

---

Kiedy chcemy dołączyć więcej relacji i zawężamy rezultat do jednego:
```
irb(main):050:0> Order.includes(:customer, :employee, :shipper, order_details: :product).where(id: 10248).to_a
  Order Load (0.8ms)  SELECT "orders".* FROM "orders" WHERE "orders"."id" = $1  [["id", 10248]]
  Customer Load (0.5ms)  SELECT "customers".* FROM "customers" WHERE "customers"."id" = 85
  Employee Load (1.5ms)  SELECT "employees".* FROM "employees" WHERE "employees"."id" = 5
  Shipper Load (1.0ms)  SELECT "shippers".* FROM "shippers" WHERE "shippers"."id" = 3
  OrderDetail Load (1.0ms)  SELECT "order_details".* FROM "order_details" WHERE "order_details"."order_id" = 10248
  Product Load (1.1ms)  SELECT "products".* FROM "products" WHERE "products"."id" IN (72, 42, 11)
```
Co w sumie daje 5.9ms.

Dla joina:
```
irb(main):049:0> Order.eager_load(:customer, :employee, :shipper, order_details: :product).where(id: 10248).to_a
  SQL (6.3ms)  SELECT "orders"."id" AS t0_r0, "orders"."customer_id" AS t0_r1, "orders"."employee_id" AS t0_r2, "orders"."order_date" AS t0_r3, "orders"."required_date" AS t0_r4, "orders"."shipped_date" AS t0_r5, "orders"."ship_via" AS t0_r6, "orders"."freight" AS t0_r7, "orders"."ship_name" AS t0_r8, "orders"."ship_address" AS t0_r9, "orders"."ship_city" AS t0_r10, "orders"."ship_region" AS t0_r11, "orders"."ship_postal_code" AS t0_r12, "orders"."ship_country" AS t0_r13, "customers"."id" AS t1_r0, "customers"."company_name" AS t1_r1, "customers"."contact_name" AS t1_r2, "customers"."contact_title" AS t1_r3, "customers"."address" AS t1_r4, "customers"."city" AS t1_r5, "customers"."region" AS t1_r6, "customers"."postal_code" AS t1_r7, "customers"."country" AS t1_r8, "customers"."phone" AS t1_r9, "customers"."fax" AS t1_r10, "employees"."id" AS t2_r0, "employees"."last_name" AS t2_r1, "employees"."first_name" AS t2_r2, "employees"."title" AS t2_r3, "employees"."title_of_courtesy" AS t2_r4, "employees"."birth_date" AS t2_r5, "employees"."hire_date" AS t2_r6, "employees"."address" AS t2_r7, "employees"."city" AS t2_r8, "employees"."region" AS t2_r9, "employees"."postal_code" AS t2_r10, "employees"."country" AS t2_r11, "employees"."home_phone" AS t2_r12, "employees"."extension" AS t2_r13, "employees"."photo" AS t2_r14, "employees"."notes" AS t2_r15, "employees"."reports_to" AS t2_r16, "employees"."photo_path" AS t2_r17, "shippers"."id" AS t3_r0, "shippers"."company_name" AS t3_r1, "shippers"."phone" AS t3_r2, "order_details"."id" AS t4_r0, "order_details"."order_id" AS t4_r1, "order_details"."product_id" AS t4_r2, "order_details"."unit_price" AS t4_r3, "order_details"."quantity" AS t4_r4, "order_details"."discount" AS t4_r5, "products"."id" AS t5_r0, "products"."product_name" AS t5_r1, "products"."supplier_id" AS t5_r2, "products"."category_id" AS t5_r3, "products"."quantity_per_unit" AS t5_r4, "products"."unit_price" AS t5_r5, "products"."units_in_stock" AS t5_r6, "products"."units_on_order" AS t5_r7, "products"."reorder_level" AS t5_r8, "products"."discountinued" AS t5_r9 FROM "orders" LEFT OUTER JOIN "customers" ON "customers"."id" = "orders"."customer_id" LEFT OUTER JOIN "employees" ON "employees"."id" = "orders"."employee_id" LEFT OUTER JOIN "shippers" ON "shippers"."id" = "orders"."ship_via" LEFT OUTER JOIN "order_details" ON "order_details"."order_id" = "orders"."id" LEFT OUTER JOIN "products" ON "products"."id" = "order_details"."product_id" WHERE "orders"."id" = $1  [["id", 10248]]
```
Otrzymujemy wtedy wynik w 6.3ms. Jest to wynik o niecałe 10% wolniejszy niż z samym `includes`.

Podsumowując wydajność obu podejść, im więcej relacji chcemy dołączyć tym bardziej opłacalne jest podejście z jednym query na każdą asocjację niż z jednym query zawierającym olbrzymiego joina. Jeśli dołączamy mało relacji (jedna, dwie) to bardziej opłacalne jest podejście z `LEFT OUTER JOIN`. Jeśli przy okazji filtrujemy rezultat, tak że dostajemy pustą relację wtedy bardziej opłacalne będzie podejście z samym `includes`.
