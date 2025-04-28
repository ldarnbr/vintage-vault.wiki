The below ERD represents our database schema at the end of sprint 3.

## Database Schema

<img width="1033" alt="image" src="https://github.com/user-attachments/assets/fba1a754-849a-4860-a3e0-3574d370f24e" />

## Updated Database Schema – Explanation of Changes

### New Tables and Relationships

#### Image Handling
- **Change:** Separate `images` and `message_images` tables were added.
- **Reason:** The initial design had a single `image` field in the `items` table, but the final implementation uses a one-to-many relationship allowing multiple images per item. Message images are also stored separately with S3 signed URLs to enforce message attachment privacy.

#### Category System
- **Change:** Added `categories` and `expert_categories` tables.
- **Reason:** The application evolved to include a category system that organises items and connects them with experts specialised in those categories, improving item discovery and expert assignment.

#### User Engagement
- **Change:** Added `user_watched_items` join table.
- **Reason:** This implements a "watch list" feature allowing users to follow auctions they're interested in without bidding, enhancing user engagement.

### Field and Structure Changes

#### Authentication System
- **Change:** In the original ERD, `authentication_requests` had a `fee_percent` field, but in the final version, this was replaced with fixed fees in the `items` table (`base_fee` and `auth_fee`).
- **Reason:** This way we can track historical fees for items even if the fee percent is modified, ensuring management graph integrity.

#### Payment Processing
- **Change:** The original ERD had a dedicated `payments` table, but the final implementation handles payment status through the `items.status` field.
- **Reason:** Payment processing was moved to an external system (Stripe) for more secure transaction management, with only the payment status tracked in the main database.

#### Status Tracking
- **Change:** Status fields evolved from varchar values to integer codes with documented meanings.
- **Reason:** Using integer codes for status values is more efficient and allows for consistent status handling across the application.

#### Security Enhancements
- **Change:** Added user security features like `failed_login_attempts`, `locked_until`, and `password_version`.
- **Reason:** These additions reflect improved security practices to prevent brute force attacks and log out of all sessions on password changes.

#### Notification System
- **Change:** Enhanced notification system with different notification types and related item information.
- **Reason:** A comprehensive notification system was implemented to keep users informed about auction events (outbid, auction won/lost, payment received).

## Overall Evolution

The database schema evolution shows progression from a basic auction system to a feature-rich marketplace with:

1. Enhanced user experience (watching items, notifications)
2. Better security (account protection, secure image handling)
3. More detailed business logic (auction statuses, category systems)
4. Expert authentication workflow (requests, assignments, availability)
5. Comprehensive messaging system with attachment support

These changes reflect normal application growth as user needs became better understood and new features were prioritised based on business requirements.
