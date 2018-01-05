## Active Record validations
Walidacje są potrzebne, aby upewnić się, że tylko poprawne dane zostaną zapisane do bazy. Dostępne są wbudowane helpery, wystarczające w najczęściej spotykanych przypadkach. Można też tworzyć własne. Istnieją też inne sposoby walidacji w aplikacjach:
1. Walidacje na poziomie bazy danych. Są trudne do testowania i utrzymania, ale czasem to jedyny możliwy wybór. Np. kiedy chcemy zapewnić unikalność danych (w Railsach istnieje walidacja `uniqueness`). Aby mieć pewność unikalności należy stworzyć unikalny indeks na bazie danych.
2. Walidacje po stronie klienta. Implementowane w JavaScript. Mogą być ominięte, jeśli wyłączy się JavaScript w przeglądarce. Najczęściej stosuje się walidacje i po stronie klienta, i po stronie serwera, aby dać użytkownikowi jak najwięcej informacji.
3. Walidacje na poziomie kontrolera. Trudne do testowania i utrzymania.

### Kiedy następuje walidacja?
Walidacje następują kiedy wywoływane są na obiekcie takie metody jak `create`, `create!`, `save`, `save!`, `update`, `update!`. Metody z wykrzyknikiem na końcu rzucają wyjątek kiedy operacja się nie powiedzie, natomiast te bez wykrzyknika zwracają wtedy `false`.

### Omijanie walidacji
Aby ominąć walidaje można użyć następujących metod: `decrement!`, `decrement_counter`, itp. Również do metody `save` można przekazać `validate: save`, aby uniknąć walidacji.

### Przebieg walidacji
Przed zapisaniem obiektu do bazy Active Record wywołuje wszystkie walidacje na danym obiekcie. Jeśli zwracane są jakieś błędy to obiekt nie zostaje zapisany. Można sprawdzić, czy obiekt jest poprawny używając metody `valid?`. Metoda ta zwraca `true` jeśli obiekt jest poprawny i `false` jeśli nie. Można potem zobaczyć błędy jakie wywołując na obiekcie metodę `errors`.
```
class Person < ApplicationRecord
  validates :name, presence: true
end

>> p = Person.new
# => #<Person id: nil, name: nil>
>> p.errors.messages
# => {}
 
>> p.valid?
# => false
>> p.errors.messages
# => {name:["can't be blank"]}
```
### Helpery
Active Record posiada liczne helpery, których można użyć w klasie modelu, takie jak:
1. `exclusion` - zapewnienie, że wartość nie należy do podanych
2. `format` - sprawdzenie, czy wartość spełnia wyrażenie regularne
3. `inclusion` -  zapewnienie, że wartość jest wymieniona na liście
4. `length` - sprawdzenie długości wartości
5. `numericality` - sprawdzenie, czy atrybut ma wartość numeryczną
6. `presence` - sprawdzenie, czy atrybut został podany
7. `uniqueness` - sprawdzenie, czy wartość jest unikalna

### Opcje walidacji
1. `allow_nil` - nie waliduje, jeśli wartość jest nil'em
2. `allow_blank` - nie waliduje, jeśli wartość jest pusta (jest nil'em lub np pustym stringiem)
3. `on` - waliduje tylko w pewnym kontekście, np. tylko na `create` lub `update`. Można tworzyć swoje konteksty np.
```
class Person < ApplicationRecord
  validates :email, uniqueness: true, on: :account_setup
end
person = Person.new

>> person.valid?(:account_setup)
# false
>> person.save(context: :account_setup)
# false
```

### Walidacje warunkowe
Walidacje warunkowe wywoływane są tylko wtedy kiedy spełniony jest podany warunek, np.
```
class Order < ApplicationRecord
  validates :card_number, presence: true, if: :paid_with_card?
 
  def paid_with_card?
    payment_type == "card"
  end
end
```