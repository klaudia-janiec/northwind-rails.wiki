## Asocjacje
Asocjacje to połączenia między dwoma modelami Active Record. Ułatwiają powszechne operacje na bazach danych i sprawiają, że kod jest łatwiejszy.

### Typy asocjacji
1. `belongs_to` - jeśli jakiś obiekt `należy do` innego obiektu, to zawiera klucz obcy. Mamy do czynienia z takim przypadkiem, kiedy książka należy do autora.
2. `has_one` - jest to relacja jeden do jeden. Jeśli dany obiekt `posiada` inny obiekt, to ten drugi musi do niego `należeć` (posiadać klucz obcy).
3. `has_many` - każdy obiekt może posiadać 0 lub więcej obiektów danego modelu.
4. `has_many :through` - asocjacja używana do relacji wiele-do-wielu. Musi istnieć model łącznikowy. Np.
```
class Physician < ApplicationRecord
  has_many :appointments
  has_many :patients, through: :appointments
end
 
class Appointment < ApplicationRecord
  belongs_to :physician
  belongs_to :patient
end
 
class Patient < ApplicationRecord
  has_many :appointments
  has_many :physicians, through: :appointments
end
```
5. `has_one :through` - obiekt posiada inny obiekt i jest z nim połączony przez obiekt pośredniczący.
6. `has_and_belongs_to_many` - służy do modelowania relacji wiele-do-wielu, ale nie trzeba tworzyć modelu pośredniczącego (istnieje tylko dodatkowa tabela w bazie danych)

### Self Joins
Czasem zdarza się, że model jest w relacji do siebie samego. Takie sytuacje rozwiązuje się następująco:
```
class Employee < ApplicationRecord
  has_many :subordinates, class_name: "Employee",
                          foreign_key: "manager_id"
 
  belongs_to :manager, class_name: "Employee"
end
```
I migracja:
```
class CreateEmployees < ActiveRecord::Migration[5.0]
  def change
    create_table :employees do |t|
      t.references :manager, index: true
      t.timestamps
    end
  end
end
```
Mamy wtedy dostęp do metod `employee.manager` i employee.subordinates`.
