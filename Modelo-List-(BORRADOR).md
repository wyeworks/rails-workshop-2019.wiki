## Controlador


```
$ rails generate controller List index
```

Genera:

```
app/controllers/list_controller.rb
test/controllers/list_controller_test.rb
```

Agrega:

```ruby
# config/routes.rb

get 'list/index'
```

## Modelo


```bash
$ rails generate model List name:string
```

Muestra esto en la terminal:

```bash
Running via Spring preloader in process 41954
      invoke  active_record
      create    db/migrate/20190503140644_create_lists.rb
      create    app/models/list.rb
      invoke    test_unit
      create      test/models/list_test.rb
      create      test/fixtures/lists.yml
```

Esto genera:
```
app/models/list.rb
db/migrate/**********_create_lists.rb
test/fixtures/lists.yml
test/models/list_test.rb
```

Corremos la migración
rails db:migrate

Agregamos la validación de name en el modelo

```ruby
class List < ApplicationRecord
  validates :name, presence: true
end
```

Validación en la db

```
$ rails generate migration SetListNameNotNull
```

En la migration

```ruby
class SetListNameNotNull < ActiveRecord::Migration[5.2]
  def change
    change_column_null :lists, :name, false
  end
end
```

Corremos la migración

```bash
$ rails db:migrate
```

