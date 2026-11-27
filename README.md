# SimplePOS

A lightweight point-of-sale desktop application for a sample fast-food menu, built with Java Swing. This project was created as a second-year Object-Oriented Programming project.

## Features

- Browse a sample menu of food and drink items with product images.
- Add products to a cart and increase quantities by selecting an item again.
- Review item subtotals and the cart subtotal, tax, and total.
- Open a checkout dialog with a purchase summary.

The sample calculates tax at a fixed 12% rate and displays prices in Philippine pesos (₱). It is a classroom project and does not process payments.

## Built with

- Java
- Swing for the desktop user interface
- Object-oriented concepts, including an abstract `Product` class with `FoodItem` and `DrinkItem` subclasses

## Run locally

You will need a JDK (Java 8 or later). From the repository root, compile and run the application:

```powershell
cd SimplePOS
javac -d out src\SimplePOS.java
java -cp "out;src" SimplePOS
```

The `src` directory is included on the classpath so the application can load its product images from `src/images`.
