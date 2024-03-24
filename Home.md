Welcome to the fullstack-ecommerce wiki!

- [ ] pagination
- [ ] make sure we get a cart on signin
- [ ] TOUS LES PRIX en float/decimal
- [ ] finalize order
    - [ ] régler le pb des paniers en double
    - [ ] check products availability before checking out
    - [x] add subTotal, shippingCost to table
    - [x] **free shipping à partir de 50€**
    - [x] check card number and exp date on POST /orders endpoint
    - [x] confirm order page
    - [x] list of orders
    - [ ] decrease products stock
- [ ] sign up
- [x] add full name to user
- [x] add sign out
- [ ] !! Si on était PAS authentifié !!! et qu'on a commencé à remplir un panier !!!
    - [ ] PROTEGER (ou pas) le endpoint PUT /api/cart


```
>> query SELECT * FROM cart_product WHERE cartId = 
[Error: SQLITE_ERROR: incomplete input] {
  errno: 1,
  code: 'SQLITE_ERROR'
}
[nodemon] app crashed - waiting for file changes before starting...
```
