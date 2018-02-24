**HappyMall**

**Problem Statement** 

HappyMall Marketplace facilitates consumer-to-consumer retail by providing a platform for small businesses and individual entrepreneurs to open online stores. Sellers are able to post goods for sale either through a fixed price or auction. The majority of the products are new merchandise sold at fixed prices or auction. Auctions make up a small percentage of transactions. Buyers can assess seller backgrounds by information available on the site. Buyers can also choose different delivery according to their account type (VIP or normal).

**API: Amazon Product Advertising API**

The API exposes Amazon's product data and e-commerce functionality. This allows developers, web site publishers and others to leverage the Amazon Product Discovery features that Amazon uses to power its own business, and potentially make money as an Amazon affiliate. Additionally, the API has features allowing developers to advertise products, let users search for Amazon products and help users discover Amazon products. 

In our case, we are going to retrieve top advertising products and present them in our home page. We are going to retrieve the product information and embed into our App when sellers add new products. We are going to retrieve promotion information and provide VIP buys with those auctions.

**Domain Objects**

Category, Store, Product, Shopping Cart, Order, Order Details, Shipping Information, Message.

**Human Users**

normal buyer, VIP buyer, seller, delivery company.

**Goals users can accomplish**
* Normal buyer: view pages, add products to cart, buy products.
* Vip buyer: view pages, add products to cart, get promotions, buy products.
* Seller: view pages, add new products, add new stores, provide promotions.
* Delivery Company: view shipping information, confirm shipment, confirm delivery.

**User to user relationship**
* VIP buyer: 
ask for production information from seller, ask for fast delivery process from delivery company.
* Normal buyer:
ask for production information from seller, ask for delivery process from delivery company.
* Seller:
ask for delivering goods from delivery company, respond about production information to buyer.
* Delivery company:
confirm delivery process with seller, respond with delivery process with buyer.

**User to domain object relationship**
* Normal buyer: a normal buyer can view category page, store page, product page, add a new product to cart, delete an item from cart, checkout out, check order details and delivery process.
* Vip buyer: all privileges of normal buyer, get product promotion and use fast delivery.
* Seller: view category page, store page and product page, edit stores and products in stores.
* Delivery Company: confirm a shipping information, edit shipment status, edit delivery status.

**Domain to domain relationship**
* Category: one category has none or many stores, one category has none or many products.
* Store: one store has none or many products, one store has one or many categories.
* Product: one product has one or many categories, one product can be sold from one or many stores.
* Shopping Cart: one cart has none or many products.
* Order: one order has one order details, one order has one shipping information.
* Order Details: one order details is from one order.
* Shipping Information: one shipping information is from one order.



