Welcome to the fullstack-ecommerce wiki!

> TIPS PAGE >>> [TIPS](https://github.com/bhubr/fullstack-ecommerce/wiki/Tips)

- [ ] pagination
- [x] make sure we get a cart on signin
- [ ] TOUS LES PRIX en float/decimal
- [ ] envoyer paramètre ordre de tri au backend !!
- [ ] modale confirmation ajout panier
- [ ] finalize order
    - [x] update state auth context après signin
    - [ ] source de vérité unique pour le panier => le backend (on a une disparité entre le cart frontend - non réinitialisé - et le cart backend - qui l'est) ce qui fait qu'on a des items dans son panier mais que ça fait une commande vide !
    - [x] vérif nb items du cart > 0 dans POST /api/orders
    - [ ] régler le pb des paniers en double
    - [ ] check products availability before checking out
    - [x] decrease stock on order submit
    - [x] add subTotal, shippingCost to table
    - [x] **free shipping à partir de 50€**
    - [x] check card number and exp date on POST /orders endpoint
    - [x] confirm order page
    - [x] list of orders
    - [ ] decrease products stock
- [x] sign up
- [x] add full name to user
- [x] add sign out
- [ ] !! Si on était PAS authentifié !!! et qu'on a commencé à remplir un panier !!!
    - [ ] PROTEGER (ou pas) le endpoint PUT /api/cart

**Issues pour écriture des tests**

- difficulté à cibler les éléments (dropdown etc.)
- reproductibilité des tests (seed avec stock établi)
- répétition de code (procédure de signup, signin, signout)

```
>> query SELECT * FROM cart_product WHERE cartId = 
[Error: SQLITE_ERROR: incomplete input] {
  errno: 1,
  code: 'SQLITE_ERROR'
}
[nodemon] app crashed - waiting for file changes before starting...
```
