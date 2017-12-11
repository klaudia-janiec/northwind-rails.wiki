## Active Record callbacks
Callbacki pozwalają na wykonywanie zdefiniowanych wcześniej akcji przed lub po zmianach na obiektach takich jak: tworzenie, zapis, modyfikacja, usuwanie, weryfikacja, wczytanie danych z bazy dla obiektów Active Record. Callbacki definiuje się w modelach.
### Dostępne callbacki
Dostępne callbacki przy tworzeniu obiektu w kolejności wywoływania:
- before_validation
- after_validation
- before_save
- around_save
- before_create
- around_create
- after_create
- after_save
- after_commit/after_rollback

Dostępne callbacki przy modyfikacji obiektu w kolejności wywoływania:
- before_validation
- after_validation
- before_save
- around_save
- before_update
- around_update
- after_update
- after_save
- after_commit/after_rollback

W aplikacji został użyty callback `before_validation`, w modelu `OrderDetail`, który ustawia `unit_price` na taki sam `unit_price` jaki jest w odpowiednim produkcie.
Dostępne callbacki przy usuwaniu obiektu:
- before_destroy
- around_destroy
- after_destroy
- after_commit/after_rollback

### Metody wywołujące callbacki
- create
- create!
- destroy
- destroy!
- destroy_all
- save
- save!
- save(validate: false)
- toggle!
- update_attribute
- update
- update!
- valid?

### Callbacki warunkowe
Wywołując callbacki można także przekazać takie opcje jak `:if` lub `:unless`, które przyjmują symbol, tekst, `Proc` lub `Array`. Przekazując `:if` definiujemy kiedy dany callback ma zostać wywołany, natomiast przekazując `:unless` definiujemy kiedy callback nie powinien być wywoływany.