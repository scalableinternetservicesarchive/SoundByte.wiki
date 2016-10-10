Making changes to the model is very important whenever we want to change our database schema. To do this, everything is done under /db/migrate. Run the following command to generate a new migration

"rails generate migration create_{table}" where {table} is your table name in snake casing.

This creates a new migration file where you can start making changes. The file will look something like this.

    class CreateSoundBytes < ActiveRecord::Migration
      def change
        create_table :sound_bytes do |t|
          t.integer :sb_id
          t.string :mp3_file
          t.string :user_id

          t.timestamps null: false
        end
      end
    end

Inside the "create_table" function, we define the initial field data types we want and then their names.

To see the changes added to your schema.rb (where all your actual tables are), run "rake db:migrate". You should see a message like follows if you are successful.

darthpwner:~/workspace (database) $ rake db:migrate
== 20161010061541 AddIntegerToUsers: migrating ================================
-- add_column(:users, :age, :integer)
   -> 0.0007s
== 20161010061541 AddIntegerToUsers: migrated (0.0008s) =======================

Once you have created your table, it is possible to make changes and add more fields to it. Run the following command:

"rails generate migration add_{type}_to{table}" where {type} is the data type we want to add and {table} is the table name. We can add as many columns of this type to the corresponding table. To do this, let's look at an example of adding fields to the Users table.

    class AddStringToUsers < ActiveRecord::Migration
      def change
        add_column :users, :user_id, :string
      end
    end

As we can see, the add_column line allows us to add fields following the {table}, {field}, {type} format where {table} is the table name, {field} is the field name, and {type} is the data type. In this case, the {table} is users, {field} is user_id, and {type} is string.

To add these changes, do "rake db:migrate" and it should give the success message like above.

Lastly, if you ever make a mistake, you can do "rake db:rollback" to delete the previous migration you have made.
