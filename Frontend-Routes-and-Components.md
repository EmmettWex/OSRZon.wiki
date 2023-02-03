# HTML
* `GET /` - `StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/user/:id` - renders the users account page
* `POST /api/user` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `items`
* `GET /api/items/` - render items, also can render by search
* `GET /api/items/:id` - item show page

## `reviews`
* `GET /api/reviews` - render reviews, will be by specific item

## `cart`
* `GET /api/cart` - show the user's cart