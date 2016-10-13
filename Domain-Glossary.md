# Domain Glossary
This document contains the glossary of terms which will create the *Ubiquitous Language* which will be used while developing the product.

## Document Advice
This section offers advice on how to arrange and format this document

+ Keep the terms in this glossary in alphabetical order
+ Use internal document links to link terms where appropriate for easier navigation

---

## Hub
A Hub is the term used for a *[Location](#location)* where *[Product](#product)* is transferred from one transport method to another.

## Location
A location is a space (both physical and virtual) that can be used to locate a business entity

## POS
POS is the term used for Point of Sale. 

## Product
A product is the term used to describe sellable stock

## Product Batch Code
A Product Batch Code is often used by food product distributers as a way to identify product made in a particular batch. This is often used for quality control issues or product recall.

## SKU
A SKU or Stock Keeping Unit is smallest varience available of a Product. For clothing this will be unique for every style / colour / size variation.

## Store
A Store is the term used for a *[Location](#location)* where *[Product](#product)* is sold.

## Product
See clarification in Item definition below

## Item
When people talk about a Product they're referring to something a little higher level than an individual sellable item. For example, a pair of "Sports in-ear headphones with in-line remote" is the product, this product comes in a number of colour choices, "black", "white" and "gold".

In essence a product consists of one or more Items. A Product is a type of Item. A Stock Keeping Unit consists of one or more Items. Depending on how items are packed a product can be spread across one or more SKUs. An Item can contain none, one, or more items.

In a real world example, this might play out something like this:

Sports Headphones are a Product Item and comprise of

Item 1: Black Headphones, contains two items
- Item 1.1: Headphones with black finish
- Item 3: Standard Spare Ear Buds x 3 pack
Item 2: Gold Headphones
- Item 2.1 Headphones with gold finish
- Item 3: Standard Spare Ear Buds x 3 pack
Standard Space Ear Buds x 3 pack, comprise of

Item 3: Standard Spare Ear Bugs x 3 pack, comprising of
- Item 3.1: Small
- Item 3.2: Medium
- Item 3.3: Large
This can be pretty simply modelled by changing our current Product definition to Item and adding a readonly collection of Items.

## Universal Product Code
A UPC is the Universal Product Code which identifies a product uniquely and is often the number used on the bar-code for point of sale. The UPC is 12 digits long and numeric only. 

## Universal Manufacture Product Code
A Universal Manufacture Product Code is the code which identifies the difference between a *[SKU](#sku)* manufactured by "Company A" and the same SKU manufactured by "Company B". 

## Vender
A Vender is a term used to describe the supplier of a *[Product](#product)* 

## Vender Product Code
A Vender Product Code is the code a  *[Vender](#vender)* gives their own product and can be used for quick reference when communicating with the *[Vender](#vender)* .

## Vender SKU
A VSKU is the SKU a *[Vender](#vender)* gives their own product and can be used for quick reference when communicating with the *[Vender](#vender)* .