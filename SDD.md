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

## Architecture Digram:



# Sequence Diagram
![seq](https://github.com/hayatlife/Software-Development/blob/main/sdd3.png)
## Design patterns and prinsciples:

### Design patterns
1. MVC (Model-View-Controller) Pattern

* Used in the Mobile Client to separate concerns between the UI (View), business logic (Controller), and data (Model).
2. Service-Oriented Architecture (SOA)

* Each core functionality is encapsulated within its service (e.g., Auction Service, User Service), promoting reusability and scalability.
3. Repository Pattern

* Abstracts the data access layer, providing a clean separation between business logic and data access code.
4. Observer Pattern

* Used for real-time bidding updates where the application can notify users of changes in the auction status.
5. Adapter Pattern

* Ensures compatibility between the application and various external services/APIs (e.g., Payment Gateway, Charity APIs).
6. Factory Pattern

* Used to create instances of services, ensuring that the creation logic is centralized and easy to manage.
### Design Principles:
1. Single Responsibility Principle (SRP)

* Each class or module in the application has one responsibility, making the codebase easier to maintain and understand.
2. Open/Closed Principle (OCP)

* Components are open for extension but closed for modification, allowing new functionalities to be added with minimal changes to existing code.

3. Liskov Substitution Principle (LSP)

* Objects of a superclass should be replaceable with objects of a subclass without affecting the correctness of the program
4. Interface Segregation Principle (ISP)

* Clients should not be forced to depend on interfaces they do not use, promoting smaller and more specific interfaces.
5. Dependency Inversion Principle (DIP)

* High-level modules should not depend on low-level modules; both should depend on abstractions. This helps in reducing coupling between different parts of the application.

# Class Diagram 
![class](https://github.com/hayatlife/Software-Development/blob/main/class%20dia.png)

# WirFrame:
![](https://github.com/hayatlife/Software-Development/blob/main/Screenshot%202024-05-19%20195647.png)
[WireFrameLink](https://www.figma.com/proto/t3Os9ZRGpp7SY5IZh453ch/Untitled?node-id=23-90&t=Urb0kh4dZ2elgZAR-1&scaling=scale-down&page-id=0%3A1)
# Prototype
![](https://github.com/hayatlife/Software-Development/blob/main/s11.jpg)

![](https://github.com/hayatlife/Software-Development/blob/main/ss12.jpg)

![](https://github.com/hayatlife/Software-Development/blob/main/ss14.jpg)

 ![](https://github.com/hayatlife/Software-Development/blob/main/ss15.jpg)
# Conceptual Data Model:

![](https://github.com/hayatlife/Software-Development/blob/main/Screenshot%202024-05-18%20214751.png)

# ER digram:
![](https://github.com/hayatlife/Software-Development/blob/main/83750b4d-e41f-49ca-b749-e2cbca528009.jpg)
