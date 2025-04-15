TODO

INCLUDE UML COMPONENT AND DEPLOYMENT DIAGRAMS

Decent tool for UML: https://app.diagrams.net/


# Technical Architecture

## 1. Project Overview

This project is an **auction website** enabling users to:
- Create and list auction items (including images),
- Place bids on open auctions,
- Watch items,
- Request item **authentication** by experts,
- Pay for won items via **Stripe**,
- Receive **real-time** notifications (Socket.IO),
- Support **multiple roles**: General User, Expert, Manager.

The system is built in **Python** using the **Flask** framework, structured into multiple **blueprints** for modularity, with **SQLAlchemy** as the ORM and **SQLite** as the local development database (though it can be swapped for other SQL databases).

---

## 2. High-Level Architecture

From a **broad** perspective, the platform follows a **three-tier** design:

1. **Presentation Layer**:  
   - HTML/CSS/JS (Jinja2 templates, custom JavaScript).  
   - Some pages (like the payment page) integrate **Stripe Elements** via JavaScript.

2. **Application Layer**:  
   - **Flask** server, divided into **Blueprints** (one per “page_” folder).
   - **SQLAlchemy** for database interactions.
   - **Flask-SocketIO** for real-time features (bid updates, notifications).
   - **Celery** (optional, if you use background tasks) could be integrated for asynchronous jobs.

3. **Data Layer**:  
   - **SQLite** used in local dev (`database.db`), easily replaceable with PostgreSQL/MySQL.  
   - Database schema managed via **SQLAlchemy** models in `models.py`.

A simplified diagram might look like this:

```
[ Browser / Client ]
      |   (HTTP, WebSocket w/ Socket.IO)
      v
[ Flask App - Multiple Blueprints ]
      |   (ORM calls via SQLAlchemy)
      v
[ SQLite Database (SQLAlchemy Models) ]
```

---

## 3. Repository & Folder Structure

our repository typically looks like this:

```
our_project/
├── app.py                 # Flask app entry point
├── requirements.txt       # Dependencies
├── .env                   # Environment variables (secrets, Stripe keys, DB config)
├── main/
│   ├── __init__.py        # Possibly registers blueprints, sets up config
│   ├── models.py          # SQLAlchemy models (User, Item, Bid, Payment, etc.)
│   ├── s3_utils.py        # (Optional) Amazon S3 upload/download helpers
│   ├── email_utils.py     # Email sending logic for notifications
│   ├── extensions.py      # Instantiate Flask extensions (db, login_manager, socketio)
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
│   └── database.db        # SQLite database for local dev
├── tests/
│   └── ...                # Pytest-based tests for routes, models, etc.
├── bandit.yaml            # Security lint config
├── pyvenv.cfg             # Virtual env config (if used)
├── forms.py               # WTForms for login/registration
└── ...
```

### Blueprints

Each `page_*` folder encapsulates a **Blueprint**:
- **`__init__.py`**: Declares the blueprint (e.g., `page_item_bp = Blueprint('page_item', __name__)`).
- **`routes.py`**: All route functions relevant to that section of the app (e.g., item listing, bidding).
- **`templates/`**: HTML (Jinja2) for that feature.

This modular approach keeps each portion of our website (auth, items, managers, experts) **decoupled** but still shares the same database/models.

---

## 4. Core Data Models

In `main/models.py`, **SQLAlchemy** defines the database structure. Key models include:

1. **User**  
   - Fields: `id`, `username`, `email`, `password_hash`, `role` (1=User, 2=Expert, 3=Manager).
   - Relationships: 
     - `items` (Items the user sells),
     - `bids` (Bids the user placed),
     - `watched_items` (Many-to-many for items they watch),
     - `notifications` (Outbid, win, role-updates),
     - `expert_availabilities` (if user is an expert).

2. **Item**  
   - Fields: `item_id`, `seller_id`, `title`, `auction_start`, `auction_end`, `minimum_price`, `status` (1=Open, 2=Won, 3=Paid).
   - Relationship: `bids`, `images`, `authentication_requests`.
   - `highest_bid()` helper method to get the top bid.

3. **Bid**  
   - Ties an item to a user’s specific bid (`bid_amount`, `bid_time`).

4. **Payment**  
   - References a `bid_id` and `user_id` with `payment_status`.
   - Storing `platform_fee_percent` and other fee-related fields.

5. **AuthenticationRequest** and **ExpertAssignment**  
   - Manages the flow where a user requests item authentication, and a manager assigns an expert.

6. **Notification**  
   - For system notifications (outbid, winner, manager messages). 
   - Emitted real-time via **Socket.IO**.

7. **ManagerConfig**  
   - Stores dynamic config like `base_platform_fee`, `max_auction_duration`.

---

## 5. Application Flows

### 5.1 Auction Creation

1. **Seller** creates an `Item` in the “Create” page blueprint, providing title, description, min price, end date.
2. **Images** (if any) may be uploaded to S3 (via `s3_utils.py`) or stored locally.
3. The item is stored in the DB with status=1 (Open).

### 5.2 Bidding

1. A **User** (not the seller) hits the item page (`page_item/routes.py`) and submits a new bid.  
2. The server checks if `bid_amount` > current highest bid.  
3. If valid, it’s inserted into the `bids` table, and a **Socket.IO** broadcast notifies watchers of the new bid.  
4. The **previous highest bidder** gets an “outbid” notification.

### 5.3 Auction Finalization

1. When `auction_end` passes, a function (`check_ended_auctions()`) or scheduled Celery job calls `item.finalise_auction()`.
2. The `winning_bid_id` is set to the highest bid.  
3. **Winner** gets a “You won!” notification, losers get “Auction ended, you lost.”

### 5.4 Payment (Stripe Integration)

1. Once an item’s auction end time is reached, the **winner** sees a “Pay” button.  
2. They visit `/<url>/payment`, which loads `payment.js`:
   - Calls `/create-payment-intent` → `stripe.PaymentIntent.create()` to get a `clientSecret`.
   - The user enters card details in Stripe’s Payment Element.  
   - On success, Stripe confirms payment and returns control to the front-end.  
3. The front-end calls `/<url>/mark-won` to set `item.status = 3` (Paid) in the DB.  
4. The user is redirected to `/<url>/redirect-after-payment`, flashing a success message.

### 5.5 Authentication Flow (Expert)

1. **User** requests item authentication (`AuthenticationRequest`) → Manager sees “Pending Requests.”  
2. **Manager** assigns an **Expert** → `ExpertAssignment`.  
3. Expert views item details, can approve or reject.  
4. If approved, item gets an “authenticated” tag (some UI indicator, might use `status=2` in `AuthenticationRequest`).

---

## 6. Real-Time Notifications

- **Socket.IO** is integrated into the Flask app:
  - When a bid is placed, `socketio.emit('bid_update', {...}, room=item.url)` updates all watchers.  
  - When an outbid occurs, a notification is created in DB and broadcast to the outbid user’s socket room.  
  - Each user joins a room like `f"user_{user.secret_key}"` or an item-specific room for real-time updates.

---

## 7. Security & Authentication

- **Flask-Login** for user sessions; `UserMixin` in the `User` model handles login states.  
- **Roles** control access:
  - (1) **General User** – can bid, buy, watch, authenticate requests for their items.  
  - (2) **Expert** – can review authentication requests.  
  - (3) **Manager** – can set fees, reassign experts, manage user roles.  
- **Password hashing** with **Werkzeug** (`generate_password_hash`).  
- **CSRF** tokens for form submissions (e.g. `X-CSRFToken` header in fetch requests).

---

## 8. Environment & Configuration

1. **.env** File  
   - Contains secrets: `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, database credentials (if external).  
   - Typically loaded by `python-dotenv` in `app.py` or `__init__.py`.

2. **Stripe Keys**  
   - `STRIPE_PUBLISHABLE_KEY` exposed to the front-end (payment.js).  
   - `STRIPE_SECRET_KEY` used server-side to create PaymentIntents.

3. **Database**  
   - Default: `SQLite` (`database.db`) for local dev.  
   - Production can use any SQL DB supported by SQLAlchemy—just update the config (`SQLALCHEMY_DATABASE_URI`).

4. **Logging & Security**  
   - `bandit.yaml` for **Bandit** scans.  
   - `auction_system.log` (if you log to a file) for error tracking.

---

## 9. Deployment & Testing

- **Local**:  
  1. `pip install -r requirements.txt`.  
  2. Ensure `.env` is set with Stripe keys, etc.  
  3. `flask run` or `python app.py`.
- **Tests**:  
  - `pytest` in the `tests/` folder (unit tests for routes, models, etc.).  
  - `pytest-cov` can measure coverage.  
  - **Bandit**: `bandit -r main/ -c bandit.yaml` for security checks.
- **Production**:  
  - Host via gunicorn or uWSGI behind Nginx.  
  - Containerize with Docker if desired.  
  - Use environment variables (e.g., on AWS, Heroku, or Docker secrets) for secure config storage.

---

## 10. Future Enhancements

- **Webhook Support**: Implement a Stripe webhook for asynchronous payment events (e.g., 3D Secure).  
- **Refunds/Disputes**: Extend Payment model or add logic for partial refunds.  
- **Performance**: Caching read-heavy endpoints, upgrading DB (Postgres, MySQL).  
- **Enhanced Expert Scheduling**: Automate item assignment if an expert is available.  
- **CI/CD**: Automatic tests on push or PR merges, plus deployment scripts.

---

## Conclusion

This documentation outlines how our **Flask** application is organized via **Blueprints**, uses **SQLAlchemy** for data modeling, and integrates **Stripe** for secure payment processing. By leveraging **Socket.IO** for real-time updates, you deliver a dynamic bidding experience, and our **role-based** structure (User/Expert/Manager) provides clear boundaries and features.

The system is **modular**, **scalable**, and **easily maintained** thanks to:

- Clear separation of concerns (each `page_*` blueprint for a discrete feature),
- Centralized data models (`models.py`),
- Secure environment variable management (`.env`),
- Real-time events (Socket.IO),
- Payment flow with Stripe PaymentIntents.

All of this makes our auction platform robust for current needs and adaptable for future enhancements.

