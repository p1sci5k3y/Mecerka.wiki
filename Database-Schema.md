# Database Schema Overview

Main entities:

- User
- Product
- City
- Category
- Order
- OrderItem

Relations:

User (Provider) → Products
User (Client) → Orders
Order → OrderItems
Product → City
Product → Category
