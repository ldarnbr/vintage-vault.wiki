This document provides a comprehensive overview of the technical architecture of the Vintage Vault application, detailing the system's structure, components, data flows, and implementation details.

## Table of Contents
1. [High-Level Architecture](#1-high-level-architecture)
2. [Repository & Folder Structure](#2-repository--folder-structure)
3. [Application Flows](#3-application-flows)
4. [Real-Time Notifications](#4-real-time-notifications)
5. [Conclusion](#5-conclusion)

## 1. High-Level Architecture

### Purpose and Overview
The system is built in Python using the **Flask** framework, structured into multiple blueprints for modularity, with **SQLAlchemy** as the ORM and **SQLite** as the local development database. **PostgreSQL** is used as the production database and the application is [deployed](https://vintage-vault-aesv.onrender.com/) via **Render** with a traditional Stripe webhook endpoint.

![implementation diagram](https://imgur.com/nZX6cio.png)

*Implementation diagram showing the system architecture*

### Implementation Details
From a broad perspective, the platform follows a three-tier architecture:

1. **Presentation Layer**:  
   - **HTML/CSS/JS** (Jinja2 templates, custom JavaScript)

2. **Application Layer**:  
   - **Flask** server, divided into **Blueprints** (one per `page_*` folder)
   - **SQLAlchemy** for database interactions
   - **Flask-SocketIO** for real-time features (bid updates, notifications)

3. **Data Layer**:  
   - **SQLite** used in local development (`database.db`) 
   - Database schema managed via **SQLAlchemy** models in `models.py`

### Architecture Diagram
A simplified diagram of the system architecture follows:

```
[ Browser / Client ]
      |   (HTTP, WebSocket w/ Socket.IO)
      v
[ Flask App - Multiple Blueprints ]
      |   (ORM calls via SQLAlchemy)
      v
[ SQLite Database (SQLAlchemy Models) ]
```

## 2. Repository & Folder Structure

### Structure Overview
Our repository uses a modular structure to organise different components of the application:

```
vintage_vault/
├── app.py                 # Flask app entry point
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (API keys)
├── main/
│   ├── __init__.py        # Registers blueprints, sets up config
│   ├── models.py          # SQLAlchemy models (Users, Items, Bids, etc.)
│   ├── s3_utils.py        # Amazon S3 upload helpers
│   ├── email_utils.py     # Email sending logic for notifications
│   ├── extensions.py      # CSRF protection
│   ├── page_home/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── templates/
│   ├── page_item/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── templates/
│   ├── page_auth/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── templates/
│   ├── page_managers/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── templates/
│   ├── ...
│   └── database.db        # SQLite database for local development
├── tests/
│   └── ...                # Pytest-based tests for routes, models, etc.
├── bandit.yaml            # Security lint config
├── forms.py               # WTForms for login/registration
└── ...
```

### Blueprint Architecture
Each `page_*` folder encapsulates a Blueprint:
- **`__init__.py`**: Declares the blueprint (e.g., `item_page = Blueprint('item_page', __name__)`)
- **`routes.py`**: All route functions relevant to that section of the app (e.g., item listing, bidding)
- **`templates/`**: HTML (Jinja2) for that feature

### Why This Structure?
- **Modularity**: Each blueprint handles a specific part of the application
- **Maintainability**: Code organisation makes it easier to locate and modify specific features
- **Parallel Development**: Multiple developers can work on different blueprints simultaneously
- **Reusability**: Common functionality can be shared across blueprints

## 3. Application Flows

### Auction Creation
1. **Seller** creates an `Item` in the "Create" page blueprint, providing title, description, min price, end date.
2. **Images** will be uploaded to S3 (via `s3_utils.py`).
3. The item is stored in the DB with `status=1` (Open).

### Bidding Process
1. A **User** (not the seller) enters the item page (`page_item/routes.py`) and submits a new bid.  
2. The server checks if `bid_amount` > current highest bid.  
3. If valid, it's inserted into the `bids` table, and a **Socket.IO** broadcast notifies authenticated page viewers of the new bid.  
4. The **previous highest bidder** gets an "outbid" notification.

### Auction Finalisation
1. When `auction_end` passes, a scheduled job calls `item.finalise_auction()`.
2. The `winning_bid_id` is set to the highest bid.  
3. **Winner** gets a "You won!" notification, losers get "Auction ended, you lost."

### Payment Flow (Stripe Integration)
1. Once an item's auction end time is reached, the winner sees a "Pay" button.  
2. They visit `/<url>/payment`, which loads `payment.js`:
   - Calls `/create-payment-intent` → `stripe.PaymentIntent.create()` to get a `clientSecret`.
   - The user enters card details in Stripe's Payment Element.  
   - On success, Stripe confirms payment and returns control to the front-end.  
3. The front-end calls `/<url>/mark-won` to set `item.status = 3` (Paid) in the DB.  
4. The user is redirected to `/<url>/redirect-after-payment`, flashing a success message.

### Authentication Flow (Expert)
1. User requests item authentication (`AuthenticationRequest`) → Manager sees "Pending Requests".  
2. Manager assigns an Expert → `ExpertAssignment`.  
3. Expert views item details, can approve, reject, or reassign.  
4. If approved, item gets an "authenticated" tag (`status=2` in `AuthenticationRequest`).

![deployment diagram](https://imgur.com/rDXJqZu.png)

*Deployment diagram showing system infrastructure*

## 4. Real-Time Notifications

### Purpose and Usage
The system implements real-time notifications to create a dynamic and interactive auction experience, keeping users informed about bid updates and outbid events.

### Implementation Details
- **Socket.IO** is integrated into the Flask app:
  - When a bid is placed, `socketio.emit('bid_update', {...}, room=item.url)` updates all viewers.  
  - When an outbid occurs, a notification is created in the DB and broadcast to the outbid user's socket room.  
  - Each user joins a room `f"user_{user.secret_key}"` for notifications or an item-specific room for real-time bid updates.

### Why Socket.IO?
- **Real-time Updates**: Provides instant feedback without page refreshes
- **Room-based Communication**: Allows targeted notifications to specific users or groups
- **Integration**: Works well with Flask through the Flask-SocketIO extension

## 5. Conclusion

This documentation outlines how our **Flask** application is organized via **Blueprints**, uses **SQLAlchemy** for data modeling, and integrates **Stripe** for secure payment processing. By leveraging **Socket.IO** for real-time updates, we deliver a dynamic bidding experience, and our **role-based** structure (User/Expert/Manager) provides clear boundaries and features.

The system is **modular**, **scalable**, and **easily maintained** thanks to:

- **Clear separation of concerns**: Each `page_*` blueprint handles a discrete feature
- **Centralised data models**: All database tables defined in `models.py`
- **Secure environment variable management**: Sensitive keys stored in `.env`
- **Real-time event handling**: Socket.IO for instant updates
- **Secure payment processing**: Stripe Payments for compliant transactions

All of this makes our auction platform robust for current needs and adaptable for future enhancements.

For more information on [database design](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Final-Database-Design), [API usage](https://github.com/COMP2913-24-25/comp2913-team17/wiki/API-Documentation), or [security](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Account-Security-Review), please visit the dedicated pages.

