# P1 - Store Application

You will build a console-based Store Application. The products sold by your store are up to you; food, clothing, cars, toothbrushes, etc. The application will be built according to the requirements below.

## Presentation

- you will be presenting on May 16th, 2022

## Technology Stack

- C# (console app)
- xUnit
- ADO.NET

## Minimum Viable Product (MVP)

- a customer should be able to resister and log in to the application with a username and password.
- a customer should be able to view a list of store locations.
- a customer should be able to select one store location from the list.
- a customer should be able to view available products to purchase at that store
- a customer should be able to purchase >1 product at a time.
- a customer should be able to view their past purchases. (Include date of purchase, Item ID, Item name, quantity, and total cost.)
- a solution (.sln) containing 4 projects: Client(FE), Domain(Business Layer), Storage(Repository Layer), Testing.
- Azure data cloud storage using a DB with ADO.NET should be implemented
- runtime monitoring with logging to a .xml file should be implemented on every function.

## Requirements

The application is anchored around the objects: Customer, Product, Order, Store.

### customer

- must be able to register
- must be able to log in
- must be able to view available store locations
- must be able to view their own past purchases at a particular store.
- must be able to purchase 1 or more products at one time
- must be able to view current cart, then return to shopping
- must be able to checkout (No transaction logic needed. Just assume they paid and record the order.)
- must be able to cancel a purchase even after placing items in his cart.


### product

- must have a name, price, and description
- each product must be saved in the Azure Db.

### order

- must be able to compute its own total cost
- must be able to contain >1 product
- must be able to limit its content to no more than 50 items
- must be able to limit its total cost to no more than $500

### store

- must have details like Name, location, and inventory
- must have a unique inventory from other stores
- quantity of a product in inventory must decrease with each product ordered.
- customer must be able to view their own purchases by store location
- **stretch goal** - be able to manage product inventory (add, edit, delete any product)

## Architecture

- StoreApplication (solution - _sln_ template)
  + Client (executable - _console_ template)
  + Domain (library - _classlib_ template)
  + Storage (library - _classlib_ template)
  + Testing (unit testing - _xunit_ template)

## testing

- implement an Xunit unit testing suite
- 30% minimum in code coverage. 

## Logging

- Logging is required on most actions, such as when a new user is created, an order is completed, etc.
- You must log all actions to a .xml file. 
- You must provide a method in the logging class that allows a customer to print the logs to the console.
- The PrintLogs() method in your logging class should return a `List<string>` that is then printed to the console.  

