# Online Shop Simulator

![Java](https://img.shields.io/badge/Java-17%20recommended-orange?logo=openjdk)
![Gradle](https://img.shields.io/badge/Gradle-7.5.1-02303A?logo=gradle)
![Interface](https://img.shields.io/badge/Interface-Command%20Line-blue)
![Project](https://img.shields.io/badge/Project-Academic-lightgrey)

A command-line online shop simulator developed in Java for an **Advanced Programming** course (Spring 2023). The project models a simplified e-commerce workflow with customer, seller, and administrator accounts.

> **Academic project:** This application is an educational prototype. It is not affiliated with Digikala, Amazon, or any other online retailer, and it is not intended for production use.

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Product categories](#product-categories)
- [Object-oriented design](#object-oriented-design)
- [Technology stack](#technology-stack)
- [Getting started](#getting-started)
- [Demo accounts](#demo-accounts)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Limitations](#limitations)

## Overview

The application runs in a terminal and provides separate menus for customers, sellers, and administrators. Customers can browse and search the product catalog, manage a shopping cart, submit orders, and request wallet top-ups. Sellers can request authorization and add products after approval. Administrators can review orders and requests and view shop activity.

The project was created as an individual university assignment to practice object-oriented programming and model the main entities and interactions of a small online shop.

## Features

### Customer

- Register and log in.
- Browse the product catalog and search by exact product name.
- View product details, add products to a shopping cart, and remove items.
- Submit a cart as an order awaiting administrator confirmation.
- View pending and registered orders.
- View the wallet balance and request additional funds.
- Update profile information.
- Add product comments and ratings. The implementation prevents the same user from rating the same product more than once.
- Opt in to a basic subscription service.

### Seller

- Register and log in with a company name and password.
- Request authorization from an administrator before selling.
- Add products after authorization.
- View the products associated with the seller.

### Administrator

- Log in with the predefined administrator account.
- Review and confirm pending orders.
- Review customer wallet-funding requests.
- Approve seller authorization requests.
- Create additional administrator accounts.
- View customer profiles, completed orders, and the shop's recorded profit.

### Order workflow

1. A customer adds products to the shopping cart.
2. The customer submits the cart as an order.
3. The order is added to the administrator's pending-order list.
4. An administrator can confirm the order. In the current implementation, confirmation deducts the order total from the customer's wallet and records a 10% shop commission.

This is a simplified academic workflow; see [Limitations](#limitations) for implementation gaps.

## Product categories

The codebase includes product-specific classes for these catalog categories:

- Accessories
- Beverages
- Edible products
- Books
- Cars
- Motorcycles
- Formal clothing
- Sports wearables
- Sports tools
- House decoration
- Kitchen products
- Makeup
- Screen electronics
- Other electronics
- Musical instruments

## Object-oriented design

The project demonstrates several object-oriented programming concepts:

- **Encapsulation:** application entities store their data and expose it through methods.
- **Inheritance:** specialized product classes extend shared product-related classes.
- **Polymorphism:** different product types are handled through the common `Product` abstraction.
- **Domain modeling:** users, sellers, administrators, products, orders, ratings, and wallet-funding requests are represented by separate classes.

## Technology stack

| Technology | Purpose |
|---|---|
| Java | Application language |
| Gradle 7.5.1 | Build automation and dependency management |
| JUnit 5.8.1 | Test dependency declared in Gradle; test classes are not currently included |

**Recommended environment:** JDK 17 with the included Gradle Wrapper.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/houtahan/Shop.git
cd Shop
```

### 2. Build the project

On macOS or Linux:

```bash
./gradlew clean build
```

On Windows:

```bat
gradlew.bat clean build
```

### 3. Run the application

After the build completes, run the main class from the project root.

On macOS or Linux:

```bash
java -cp build/classes/java/main org.example.Main
```

On Windows:

```bat
java -cp build\classes\java\main org.example.Main
```

The program is interactive and receives input through the terminal.

## Demo accounts

The application creates sample accounts and products when it starts. These credentials are included for local demonstration only:

| Role | Username / Company | Password |
|---|---|---|
| Administrator | `Ali` | `1234` |
| Seller | `Reza` | `1234` |
| Customer | `Amir` | `1234` |

Do not use these credentials or the application to store real personal, account, or payment information.

## Project structure

```text
Shop/
├── src/
│   └── main/java/org/example/
│       ├── Main.java
│       ├── Shop.java
│       ├── User.java
│       ├── Seller.java
│       ├── Admin.java
│       ├── Product.java
│       └── ... product, order, rating, and wallet-related classes
├── gradle/wrapper/
├── UML.pdf
├── build.gradle
├── gradlew
├── gradlew.bat
└── settings.gradle
```

## Documentation

The repository includes `UML.pdf`, the original class-diagram document prepared for the course. It is provided as supporting project documentation and may not reflect every detail of the current source code.

## Limitations

This repository preserves the original academic implementation. Keep the following limitations in mind when reviewing or running it:

- **No data persistence:** application data is held in in-memory collections and is lost when the program exits.
- **No automated test classes:** JUnit 5 is declared as a dependency, but automated tests are not currently included.
- **Security is not production-ready:** passwords are stored as plain text, and some `toString()` methods include password fields. Do not use real credentials or personal information.
- **Seller settlement is incomplete:** order confirmation records the shop's commission, but crediting the seller's wallet is not fully implemented.
- **Inventory handling needs review:** product quantities are reduced when items are added to the cart rather than through a complete checkout and reservation flow.
- **Input validation and error handling are limited:** unexpected terminal input may cause problems.
- **Command-line interface only:** there is no graphical interface or database integration.

This project is intended as a learning exercise and not as a secure or production-ready e-commerce application.
