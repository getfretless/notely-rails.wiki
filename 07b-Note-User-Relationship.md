## Solution

_app/models/note.rb_
```ruby
class Note < ActiveRecord::Base
  belongs_to :user
end
```

_app/models/user.rb_
```ruby
class User < ActiveRecord::Base
  has_secure_password
  has_many :notes
  validates :password, length: { :minimum => 8 }
end
```

For the migration, let's specify the reference column at the time of generation.

```shell
bin/rails g migration create_notes user:references
```

That will automatically add an index and a foreign key constraint to the `user_id` column.

```ruby
class CreateNotes < ActiveRecord::Migration
  def change
    create_table :notes do |t|
      t.string :title
      t.text :body_html
      t.text :body_text
      t.references :user, index: true, foreign_key: true
      t.timestamps
    end
  end
end
```

```shell
bin/rake db:migrate
```

Commit.

```shell
$ git add .
$ git commit -m "Create Note model"
```

### [[Next: Layout and Style|08 Layout and Style]]
