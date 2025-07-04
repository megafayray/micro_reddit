# README

Notes:

1) rails new app_name
2) app_name
3) bin/rails generate model User username:string password:string email:string
4) rails db:migrate
5) cd app/models
6) code user.rb
7) Add associations to the model file and save
ex. validates :username, :email, :password, presence: true
    validates :username, :email, uniqueness: true
    
    has_many :posts
    has_many :comments



To add or remove a column:
rails generate migration AddUserIdToUsers user_id:integer
OR
rails generate migration RemovePasswordFromUsers
- no need to specify add_column, Rails picks up what you want from "AddUserIdToUsers" (add means add column, Users refers to the Users table)