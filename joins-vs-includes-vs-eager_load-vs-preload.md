## `joins` vs `includes` vs `eager_load` vs `preload`

### `joins`
Metoda `joins` jest użyteczna wtedy, kiedy chcemy przefiltrować wyniki, ale nie potrzebujemy dostępu do relacji. Jeśli akcja `index` w `ProductsController` wyglądałaby następująco:
```
  def index
    @products = Product
                .joins(:supplier, :category)
                .filter(filter_params)
                .order(:id)
                .all
    @categories = Category.all.order(:id)
  end
```
