# ER: Requirements Specification Component

Digital Prime has its focus on our client experience aiming to provide to our costumers the best prices in a fast, reliable and elegant platform.  

## A1: DigitalPrime
This project is a shop intends to provide  to our costumers a fast ,reliable and secure way of buying new electronic products , in a world where the technology demand is constantly growing in our lives.    

Our intent is to generate a platform where users  can search for their intended items, ask questions about them, buy them and have them rapidly delivered to their homes. Once the item is purchased, the user is able to review it so that other users know the buyers' opinions and if the product is worth it or not.  
   
In order to have a reliable service we will implement a secure authentication system. All products will have a brief characteristics description , images of the item and  price . All product can be filtered and search by name , price , category . To achieve a complete transparency about the product quality users will have the opportunity to review and rate all the products they previously acquired.  
   
Users will be separated in 3 main groups . The system administrators will have the role of managing all store products. Guests can only search and add product to their shopping cart . Authenticated users can do the whole process including the checkout, reviews and wish list.  

- - - -

## A2: Actors and User stories

This artefact contains the specification of the actors and their users stories, serving as agile documentation of project requirements. It also contains the business rules, technical requirements and restrictions related to this project.    

![online_shop_diagram](uploads/955304878423b9e3a1cb0c30cc6d373e/online_shop_diagram.png)

### 1. Actors
| Identifier | Description                                                                                  | Examples |
|------------|----------------------------------------------------------------------------------------------|----------|
| User       | Generic user that has access to the website and is able to search for the intended items.    | n/a      |
| Guest      | Unauthenticated user that is able to sign up.                                                | n/a      |
| Buyer      | Authenticated user that can buy the desired items and ask questions about them.              | jose007  |
| Reviewer   | Authenticated user and buyer that is able to review the purchased items.                     | jose007  |
| Admin      | Authenticated user that is responsible for the management of product of shop.                | fcassola |
| SuperAdmin | Authenticated user that is responsible for the management of users and products of the shop. | admin    |
| Auth API   | External OAuth API that can be used to register or authenticate into the system.             | Google   |

### 2. User Stories

#### 2.1. User
| Identifier | Name                               | Priority | Description                                                                                                                                                                                     |
|------------|------------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| US01       | Search Items                       | high     | As a user, I want to search the items I am interested in, so that I can find them.                                                                                                              |
| US02       | See the Desired Item               | high     | As a user, I want to see the items I am interested in, so that I can check the information provided about them.                                                                                 |
| US03       | Add Items to the Shopping cart     | high     | As a user, I want to be able to add the items I am interested in to my shopping cart, so that I can reunite there the products I would like to purchase.                                        |
| US04       | See the Items in the Shopping cart | high     | As a user, I want to see the items I added to my shopping cart, so that I can see the items I would like to buy.                                                                                |
| US05       | See the Review Section             | medium   | As a user, I want to see the reviews other users that bought the item I am interested in wrote about it, so that I can see their opinion about it.                                              |
| US06       | See the Q&A Section                | medium   | As a user, I want to see the questions asked by other users about the item I am interested in, and the answers provided if there are any, so that I can check even more information about them. |

#### 2.2. Guest
| Identifier | Name                       | Priority | Description                                                                                                          |
|------------|----------------------------|----------|----------------------------------------------------------------------------------------------------------------------|
| US11       | Sign-in                    | high     | As a guest, I want to authenticate into the system, so that I can search, buy items and see informations about them. |
| US12       | Sign-up                    | high     | As a guest, I want to register myself into the system, so that I can authenticate myself into the system             |
| US13       | Sign-up using external API | high     | As a guest, I want to register a new account linked to my Google account, so that I can buy items                    |
| US14       | Sign-in using external API | medium   | As a Visitor, I want to sign-in through my Google account, so that I can authenticate myself into the system         |

#### 2.3. Buyer
| Identifier | Name                        | Priority | Description                                                                                                                                                |
|------------|-----------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| US21       | Checkout cart               | high     | As a Buyer, I want to checkout a group of products previously added to my shopping cart, so that I can finish the purchase of the products I want to buy.  |
| US22       | Add credit card information | high     | As a Buyer, I want to add my credit card information, so I don't have to insert it every time I buy an item.                                               |
| US23       | Add address information     | high     | As a Buyer, I want to add my address information, so that I don't have to insert it every time I buy an item and the product is delivered to my house.     |
| US24       | Ask a question              | high     | As a Buyer, I want to ask questions to the store about a specific product I'm interested in, so I can have more information about it before I purchase it. |
| US24       | Ask Questions about Items   | high     | As a Buyer, I want to ask questions about an item, so that they can be answered and I can be clarified about a product.                                    |
| US25       | Add items to favorite list  | medium   | As a buyer , I want to be able to add desired items to my personal favorite list, so that I can see them in a more organized way if I want to.             |
| US26       | Log Out  | medium   | As a buyer , I want to to logout in order to keep my account safe            |
| US27       | Edit profile  | medium   | As a buyer , I want to be able to edit my profile in order to update my personal information             |
| US28       | Edit created content  | medium   | As a buyer , I want to be able to edit my created content (question) in order to update them.           |

#### 2.4. Reviewer
| Identifier | Name           | Priority | Description                                                                                                                                     |
|------------|----------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| US31       | Review an item | high     | As a Reviewer, I want to give my opinion on an item i have already bought, so other people can know if it's really like the advertised product. |

#### 2.5. Admin
| Identifier | Name             | Priority | Description                                                                                                                                         |
|------------|------------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| US41       | Create products  | high     | As an Administrator, I want to create a "post" for the product to be sold, so that the Buyers can see it and its information and eventually buy it. |
| US42       | Answer questions | medium   | As an Administrator, I want to answer the Buyer's questions, so that I can clarify them about the item they are interested in.                      |
| US43       | Edit products    | medium   | As an Administrator, I want to edit the "posts" related to the products, so that I can update or correct information about them.                    |
| US44       | Delete product   | medium   | As an Administrator, I want to delete the "post" of product, so that it can't be found or bought since it's no longer available.                    |

#### 2.6. Super Admin
| Identifier | Name                  | Priority | Description                                                                                                                                                       |
|------------|-----------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| US51       | Create admin accounts | high     | As a Super Administrator, I want to create Administrator accounts, so that other people can administrate the website.                                             |
| US52       | Delete admin accounts | medium   | As a Super Administrator, I want to be able to delete Administrator accounts, so that I can remove a person from that status and take away their functionalities. |
| US53       | Edit admin accounts   | medium   | As a Super Administrator, I want to edit Administrator accounts, so that I can update or correct information about them.  |
| US54       | Delete reviews/question   | medium   | As a Super Administrator, I want to be able to delete all content that violates our terms of service in order to keep the shop safe |
| US55       | Block user account   | medium   | As a Super Administrator, I want to delete user accounts that violates our terms of service in order to keep the shop safe. |


### 3. Supplementary Requirements
This annex contains business rules, technical requirements and other non-functional requirements on the project.  

#### 3.1. Business rules
A business rule defines or constrains one aspect of the business, with the intention of asserting business structure or influencing business behaviour.  

| Identifier | Name                  | Description                                                                                                   |
|------------|-----------------------|---------------------------------------------------------------------------------------------------------------|
| BR01       | Ownership             | Only users with admin permission can register and edit products.                                              |
| BR02       | Return Date           | The buyer has a period of 30 days, after buying a product, to return the product.                             |
| BR03       | Answer question       | A user can only answer a question if they already bought said product.                                        |
| BR04       | Review product        | A user can only review a product if they already bought said product.                                         |
| BR05       | Authenticate to buy   | A user can only buy a product if they are authenticated.                                                      |
| BR06       | Unauthenticated users | A user that isn't authenticated can browse and add products to his cart, but can't proceed with the purchase. |
| BR07       | Deleting Users | When a user is deleted all of his content is deleted as well |

#### 3.2. Technical requirements
A business rule defines or constrains one aspect of the business, with the intention of asserting business structure or influencing business behaviour.  

| Identifier | Name            | Description                                                                                                                                                         |
|------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TR01       | Availability    | The system must be available 99 percent of the time in each 24-hour period.                                                                                         |
| TR02       | Accessibility   | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use.                        |
| TR03       | Usability       | The system should be simple and easy to use.                                                                                                                        |
| TR04       | Ethics          | The system must respect the ethical principles in software development.                                                                                             |
| TR05       | Performance     | The system should have response times shorter than 2s to ensure the user's attention.                                                                               |
| TR06       | Web application | The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP).                                                         |
| TR07       | Portability     | The server-side system should work across multiple platforms (Linux, Mac OS, etc.).                                                                                 |
| TR08       | Database        | The PostgreSQL 9.4 database management system must be used.                                                                                                         |
| TR09       | Security        | The system shall protect information from unauthorised access through the use of an authentication and verification system.                                         |
| TR10       | Robustness      | The system must be prepared to handle and continue operating when runtime errors occur.                                                                             |
| TR11       | Scalability     | The system must be prepared to deal with the growth in the number of users and their actions.                                                                       |
| TR12       | Ethics          | The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it). |




#### 3.3. Restrictions
A business rule defines or constrains one aspect of the business, with the intention of asserting business structure or influencing business behaviour.  

| Identifier | Name     | Description                                                                                                          |
|------------|----------|----------------------------------------------------------------------------------------------------------------------|
| C01        | Deadline | The system should be ready to be used at the beginning of the Summer holidays to take advantage of the summer sales. |

- - - -

## A3: User Interface Prototype
This user interfaces prototype(or horizontal prototype) has the following goals:
	1. Help to identify and describe the user requirements, and raise new ones;
	2. Preview and empirically test the user interface of the product to be developed;
	3. Enable quick and multiple iterations on the design of the user interface.

This artefact includes three elements:
	1. Overview of the interface elements and features common to all pages;
	2. Overview of the information system from the viewpoint of the users(sitemap);
	3. Identification and description of the main interactions with the system, organized as sequences of screens (storyboards).
	
The interface’s descriptions are presented on the end of the document.

### 1. Interface and common features

Digital Prime is a web application based on HTML5, JavaScript, and CSS. The user interface was implemented using the  Bootstrap framework.

![interfaceGuidelines](uploads/a2f0e27dab8ddecb4c12e9c7c2512013/interfaceGuidelines.png)

1. Logo
2. Navbar
3. Content
4. Footer

Figure 1: Interface's guidelines.

### 2. Sitemap

A sitemap is a visual representation of the relationship between the different pages of a website that shows how all the information fits together.

![sitemap](uploads/92bcc969d6b69b02c6278eec8d7b6fb9/sitemap.png)

### 3. Wireflows

Wireflows are presented to represent some of the main interactions with the system using a sequence of interfaces and explaining how navigation is done between them. The link to the project's wireflow [link](https://projects.invisionapp.com/freehand/document/tlBa1NXMJ)

![wireflow](uploads/240c95e1090e5cbaf96909b6f2dea46d/wireflow.png)
Link to InVision : https://projects.invisionapp.com/freehand/document/tlBa1NXMJ

### 4. Interfaces

Pages: 
- Home
- About
- Product View
- Cart 
- Checkout
- Backoffice
- Error page
- Search Product
- Manage Users
- Manage Products

The following interfaces describe the main content of the web pages and their relative priority and help the project team previewing the features and behaviour of the final product’s different screens, both their desktop (left) and mobile (right) versions.

#### UI01: Home
http://lbaw2173-piu.lbaw-prod.fe.up.pt/
![home-desktop](uploads/024527001f32e6885b691b42a31c16cf/home-desktop.png)
![home-mobile](uploads/b4411f980f68e31e76b39385039ccdc1/home-mobile.png)

#### UI02: About
http://lbaw2173-piu.lbaw-prod.fe.up.pt/contactsfaqs.html
![map-edit-desktop](uploads/63971e1ecbc1aa2e90495d5f24ec03b3/map-edit-desktop.png)
![map-edit-mobile](uploads/d68a26f6b9e2d7ba5f6323e860ea3db5/map-edit-mobile.png)

#### UI03: Product View
http://lbaw2173-piu.lbaw-prod.fe.up.pt/viewproduct.html
![product-desktop](uploads/79e998ca5523171799a2cff8cbe3f90b/product-desktop.png)
![product-mobile](uploads/761e6c161f54fd2c0d04b61d9ab1891a/product-mobile.png)

#### UI04: Cart 
http://lbaw2173-piu.lbaw-prod.fe.up.pt/viewcart.html
![cart-desktop](uploads/d7259efe3c63cbb78e6ccd94c8f3bbb7/cart-desktop.png)
![cart-mobile](uploads/27f9d401b6be772affb81ce82027cd46/cart-mobile.png)

#### UI05: Checkout
http://lbaw2173-piu.lbaw-prod.fe.up.pt/checkout.html
![checkout-desktop](uploads/524b1069f893b20fe3e9adeef4f848cf/checkout-desktop.png)
![checkout-mobile](uploads/791c9608bc18384b3324bd9076c996ad/checkout-mobile.png)

#### UI06: Backoffice
http://lbaw2173-piu.lbaw-prod.fe.up.pt/backoffice
![backoffice-desktop](uploads/0beae14c78bfb0d8854004090e0ff7c7/backoffice-desktop.png)
![backoffice-mobile](uploads/324a143a3387f2396dc0c7599c05ee54/backoffice-mobile.png)

#### UI07: Error page
http://lbaw2173-piu.lbaw-prod.fe.up.pt/error.html
![error-desktop](uploads/198282f9b7df38e101eb63b07c3b325a/error-desktop.png)
![error-mobile](uploads/75870591ede96ef0393848134b4926be/error-mobile.png)

#### UI08: Search Product
http://lbaw2173-piu.lbaw-prod.fe.up.pt/productsearch.html
![search-desktop](uploads/eacd1faf55ccc8719a1cc0a2c0f9e7bc/search-desktop.png)
![search-mobile](uploads/9d05b04f3cb0102f7c37f9756d9d7487/search-mobile.png)

#### UI09: Login & Register
http://lbaw2173-piu.lbaw-prod.fe.up.pt/loginreg.html
![login-desktop](uploads/17c0a27fc59209ddf734a8e70d1fff5c/login-desktop.png)
![login-mobile](uploads/5d65ab70e2bbbb8297aa0facd8ff51c4/login-mobile.png)

#### UI10: Manage Products
http://lbaw2173-piu.lbaw-prod.fe.up.pt/listproducts.html
![manageproducts-desktop](uploads/8e81c0d42af0632ce8834ebb8898de9c/manageproducts-desktop.png)

#### UI11: Manage Users
http://lbaw2173-piu.lbaw-prod.fe.up.pt/backoffice/manageusers.html
![manageusers-desktop](uploads/531db502ca5c944b09cb81a75d97b542/manageusers-desktop.png)


- - - -

## Revision history

- - - -

GROUP2173, 18/03/2021

* Diogo Filipe Martins, [up201806280@fe.up.pt](mailto:up201806280@fe.up.pt)
* Emanuel Trigo, [up201605389@fe.up.pt](mailto:up201605389@fe.up.pt)
* Iohan Sardinha, [up201801011@fe.up.pt](mailto:up201801011@fe.up.pt)
* Muriel Pinho, [up201700132@g.uporto.pt](mailto:up201700132@g.uporto.pt)