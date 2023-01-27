Rough draft of schema, I will be coming back to this during lunch to make it look professional.

Tables I will need: Users table, Items table, reviews table, maybe a cart table if I want cart data to persist from session to session.

Users table: ID, user auth info, potentially payment info? has one: cart has many: reviews

Items table: ID, name, description, price, ratings has many: reviews

reviews: ID, description, foreign keys for users and items belongs to: item belongs to: user

Cart: ID, foreign keys for items and users has many: items belongs to: user
