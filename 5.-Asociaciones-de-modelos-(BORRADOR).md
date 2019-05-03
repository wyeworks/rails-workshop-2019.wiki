```
$ rails generate migration AddBoardToLists board:references
```

Genera una migración

```ruby
class AddBoardToLists < ActiveRecord::Migration[5.2]
  def change
    add_reference :lists, :board, foreign_key: true
  end
end
```

Corremos

```
$ rails db:migrate
```

Ahora nos queda agregar la asociación en los modelos correspondientes. Debemos usar has_many en el modelo Board y belongs_to en el modelo List.

```ruby
# app/models/board.rb

class Board < ApplicationRecord
  validates :name, presence: true
  
  # agregamos
  has_many :lists, dependent: :destroy
end
```

```ruby
# app/models/list.rb

class List < ApplicationRecord
  validates :name, presence: true

  # agregamos
  belongs_to :board
end
```

Por último, editamos el archivo de rutas de forma que el index de List esté anidado bajo resources :boards.

**VER SI DEJARLO ASI O COMO LO HACE POR DEFECTO RAILS (QUEDARIA LA RUTA COMO `boards/:board_id/list/index`)**

```ruby
# config/routes.rb

Rails.application.routes.draw do
  resources :boards do
    get 'lists', to: "lists#index"
  end
end
```
-----------------------------





