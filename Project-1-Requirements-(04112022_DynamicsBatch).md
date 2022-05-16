# P1 - Store Application

You will build a console-based Store Application. The products sold by your store are up to you; food, clothing, cars, toothbrushes, etc. The application will be built according to the requirements below.

## Presentation

- You will be presenting on May 16th, 2022.

## Technology Stack

- C# (console app)
- xUnit
- ADO.NET

## Minimum Viable Product (MVP)

- A customer should be able to resister and log in to the application with a username and password.
- A customer should be able to view a list of store locations.
- A customer should be able to select one store location from the list.
- A customer should be able to view available products to purchase at that store.
- A customer should be able to purchase >1 product at a time.
- A customer should be able to view their past purchases from a store. (Include date of purchase, Item ID, Item name, quantity, and total cost.)
- A solution (.sln) containing 4 projects: Client(FE), Domain(Business Layer), Storage(Repository Layer), and Testing.
- Azure data cloud storage (a cloud Db) accessed with ADO.NET should be implemented.
- Runtime monitoring with logging to a `.xml` file should be implemented on every method.

## Requirements

**The application is anchored around the objects: Customer, Product, Order, Store.**

### Customer

- Must be able to register.
- Must be able to log in.
- Must be able to view available store locations.
- Must be able to view their own past purchases at a particular store.
- Must be able to purchase 1 or more products at one time.
- Must be able to view current cart, then return to shopping.
- Must be able to checkout (No transaction logic needed. Just assume they paid and record the order.)
- Must be able to cancel a purchase even after placing items in his cart.


### Product

- Must have a name, price, and description.
- Each product must be saved in the Azure Db.

### Order

- Must be able to compute its own total cost.
- Must be able to contain >1 product.
- Must be able to limit its content to no more than 50 items.
- Must be able to limit its total cost to no more than $500.

### Store

- Must have details like Name, location, and inventory.
- Must have a unique inventory from other stores.
- Quantity of a product in inventory must decrease with each product ordered.
- Customer must be able to view their own purchases by store location.
- **stretch goal** - be able to manage product inventory (add, edit, delete any product).

## Architecture

- StoreApplication (solution - _sln_ template)
  + Client (executable - _console_ template)
  + Domain (library - _classlib_ template)
  + Storage (library - _classlib_ template)
  + Testing (unit testing - _xunit_ template)

## Testing

- Implement an Xunit unit testing suite.
- 30% minimum in code coverage. 

## Logging

- Logging is required on most actions, such as when a new user is created, an order is completed, etc.
- You must log all actions to a .xml file. 
- You must provide a method in the logging class that allows a customer to print the logs to the console.
- The `PrintLogs()` method in your logging class should return a `List<string>` that is then printed to the console.  

## Instructions for P1 presentation:

- Order of demo:
  + Register a customer
  + See a list of stores
  + Choose a store
  + See a list of products of that store
  + Add a few products to the cart.
  + Delete a product from the cart.
  + Log out.
  + Log back in as the same user.
  + See that users past orders at a store.
  + Run your test suite.
  + Display your 4 projects.
  + Print out your logging file.
- I will cut you off at 4 minutes.
- I will take up to a minute to ask you questions.
- Grading is -10 for each of the above that you don't have.
