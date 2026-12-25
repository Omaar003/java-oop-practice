# java-oop-practice

Two Java exercises from my coursework, kept together because they show the OOP basics in code: a small bank with savings accounts, and a shopping cart with an order processor.

## What is in here

### Bank

`Account.java`, `SavingsAccount.java`, `Bank.java`, `BankApplication.java`

- `Account` holds an account number, a name and a balance behind getters and setters, with deposit and withdraw operations.
- `SavingsAccount` extends `Account` and adds an interest rate with a `CalculateInterest` method: the class uses inheritance and method reuse rather than copying the base behaviour.
- `Bank` keeps an array of accounts, adds them up to a fixed capacity, and looks an account up by number to deposit or withdraw.
- `BankApplication` is the console entry point that wires the pieces together.

### Shopping cart

`Product.java`, `ShoppingCart.java`, `OrderProcessor.java`, `Shop.java`

- `Product` is a name and a price.
- `ShoppingCart` keeps a list of products with add and remove, and computes the total cost.
- `OrderProcessor` prints an order from a cart: each line item and the total.
- `Shop` is the console entry point that builds a cart and places an order.

## Running it

Each exercise is a set of classes in the default package. From a checkout of this repository:

```bash
javac *.java
java BankApplication
```

```bash
javac *.java
java Shop
```

## Author

Omar Mahmoud AbdElHamied - [portfolio](https://omaar003.github.io/) - [LinkedIn](https://www.linkedin.com/in/omar-mahmoud-89030a277)
