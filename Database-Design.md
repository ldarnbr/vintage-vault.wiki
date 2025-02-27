## Database Schema
<img width="598" alt="image" src="https://github.com/user-attachments/assets/96881eda-36b4-4199-935f-1d8e71e96ccb" />

## Database Analysis
The database is designed to support an online auction platform with a few interconnected modules.
* **User Management**:
The users table serves as a hub for authentication and authorisation. Users have roles that govern their permissions. Timestamps are included to aid in tracking account creation and updates.
* **Auction Listings and Bidding**:
The items table represents auction listings. It includes detailed information about the auction. The foreign key to the users table (seller) and the reference to the winning bid in the bids table enable a clear link between listings and user actions. The bids table records individual bids, linking both to the item being bid on and the bidder.