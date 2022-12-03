# Rails Routes

## Routes 

### `root`
- `home#index` `/`

### `users`
- `new_user_session` GET `/users/sign_in`
- `user_session` POST `/users/sign_in`
- `destroy_user_session` DELETE `/users/sign_out`
- `new_user_password` GET `/users/password/new`
- `edit_user_password` GET `/users/password/edit`
- `user_password` PATCH `/users/password`

### `listings`
- 
-



## Config File: `/config.rb`
```ruby
Rails.application.routes.draw do
  devise_for :users
  # Define your application routes per the DSL in https://guides.rubyonrails.org/routing.html

  # Defines the root path route ("/")
  root "home#index"
end

```

