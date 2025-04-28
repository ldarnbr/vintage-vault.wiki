The below ERD represents our database schema at the end of sprint 1.

## Database Schema
<img width="598" alt="image" src="https://github.com/user-attachments/assets/96881eda-36b4-4199-935f-1d8e71e96ccb" />

## Database Analysis
The database is designed to support our auction platform with a several interconnected tables.

* **User Management**:
The `users` table serves as a hub for authentication and authorisation. Users have roles that govern their permissions. Timestamps are included to aid in tracking account creation and updates.
* **Auction Listings and Bidding**:
The `items` table represents auction listings. It includes detailed information about the auction. The foreign key to the `users` table (seller) and the reference to the winning bid in the `bids` table enable a clear link between listings and user actions. The `bids` table records individual bids, linking both to the item being bid on and the bidder.
* **Payment Processing**:
The `payments` table is structured to record transaction details for winning bids. It captures card details, payment status, and associated fees, ensuring that the platform can track and manage financial transactions effectively. This may need to be altered since we ideally do not want to store plaintext card details.
* **Item Authentication Workflow**:
For listings requiring verification, the `authentication_requests` table manages requests for item authentication. This is supported by the `expert_assignements` table, which assigns experts to review and validate items, and the `expert_availability` table, which manages when experts are available. 
* **Communication and Notifications**:
The `messages` table facilitates communication between users and experts, while the `notifications` table ensures that users are kept up-to-date on important events (like being outbid or winning an auction). 
* **Administrative Configuration**:
The `manager_config` table allows managers to define key settings for the platform (e.g. fees), making the system adaptable to changing business requirements.

Overall, there has been separation of concerns and referential integrity has been thoroughly enforced with defined foreign key relationships. All core functionalities are defined while allowing flexibility for future adaptations.