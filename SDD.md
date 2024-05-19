# 1.Introduction:
# 1.1 purpose:
CharBid aims to create a seamless and impactful way for individuals to support charitable causes by combining the principles of online bidding with the ethos of recycling. By providing a user-friendly platform where people can list and sell their unused or unwanted items, CharBid not only promotes sustainable practices but also channels the proceeds towards various charities. This innovative approach empowers users to contribute to their communities and make a positive difference with minimal effort, simply by leveraging items they no longer need. Ultimately, CharBid strives to foster a culture of giving and environmental responsibility, all through the convenience of a mobile app.

# 1.2 Scope
* User Registration and Profiles: Secure user registration and login.
* tem Listing and Management: Easy-to-use interface for listing items for auction, including uploading photos, descriptions, and setting starting bids.
* Bidding System:Auction timers and automatic bid increments.
* Charity Selection and Allocation:Directory of partnered charities for users to choose from.
* Payment and Fund Transfer: Secure payment processing for winning bids

# 2.System Architecture:
## Component:
* User Interface: The front-end part of the application, responsible for interacting with users.
* Local Storage: Caches data locally for offline access.
* Network Layer: Manages communication between the mobile client and the API Gateway.
* Auction Service: Manages item listings, bidding processes, and auction logic.
* User Service: Handles user authentication, profile management, and activity tracking.
* Payment Service: Integrates with payment gateways to handle transactions.
* Charity Service: Manages charity listings and allocation of funds.
* SQL Database: Stores structured data, such as user profiles, item details, and transaction records.
* NoSQL Database: Stores unstructured data, such as logs and large datasets.
* File Storage: Handles file uploads, such as images of items.
* Payment Gateway: Third-party service for processing payments.
* Charity APIs: Interfaces with various charity organizations for fund transfers and updates.



# Sequence Diagram
![seq](https://github.com/hayatlife/Software-Development/blob/main/sdd3.png)
# ER digram:
![](https://github.com/hayatlife/Software-Development/blob/main/83750b4d-e41f-49ca-b749-e2cbca528009.jpg)
# Class Diagram 
![class](https://github.com/hayatlife/Software-Development/blob/main/class%20dia.png)

# Prototype
![](https://github.com/hayatlife/Software-Development/blob/main/s11.jpg)

![](https://github.com/hayatlife/Software-Development/blob/main/ss12.jpg)

![](https://github.com/hayatlife/Software-Development/blob/main/ss14.jpg)

 ![](https://github.com/hayatlife/Software-Development/blob/main/ss15.jpg)
# Conceptual Data Model:

![](https://github.com/hayatlife/Software-Development/blob/main/Screenshot%202024-05-18%20214751.png)
