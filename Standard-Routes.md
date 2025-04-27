These routes primarily serve HTML pages and represent the customer-facing components of the application where users navigate through web pages and submit data through forms.

## Home Routes
Method | Route | Description
-- | -- | --
GET | / | Renders homepage with latest auction items and category filtering

## Authentication Routes
Method | Route | Description
-- | -- | --
GET, POST | /login | Renders login page and processes user login credentials
GET, POST | /register | Displays registration form and handles new user account creation
GET, POST | /update-user | Provides interface for updating username, email address, and password
GET | /logout | Logs out the current user and redirects to homepage
GET | /authorize/:provider | Redirects user to OAuth2 provider for authentication
GET | /callback/:provider | Handles OAuth2 provider response after authentication

## Auction Page Routes
Method | Route | Description
-- | -- | --
GET | /item/:url | Displays detailed auction item page with bidding history
POST | /item/:url/create-payment-intent | Initialises Stripe payment intent for auction winner
GET | /item/:url/redirect-after-payment | Handles redirection after successful payment
POST | /item/:url/set-default-payment-method | Saves user's preferred payment method for future transactions
POST | /item/:url/create-checkout-session | Creates Stripe checkout session for payment processing
POST | /item/stripe-webhook | Processes Stripe webhook events for payment confirmations

## Auction Creation Routes
Method | Route | Description
-- | -- | --
GET, POST | /create | Displays auction creation form and processes new auction submissions

## Scheduling Routes
Method | Route | Description
-- | -- | --
GET, POST | /expert/availability | Displays and processes updates to expert's availability schedule
GET | /manager/expert-availability | Displays interface for managers to view all experts' schedules

## Dashboard Routes
Method | Route | Description
-- | -- | --
GET | /dashboard | Renders user dashboard with role-specific information and actions

## Auction Authentication Routes
Method | Route | Description
-- | -- | --
GET | /authenticate/:url | Displays authentication communication history for sellers, experts, and managers

## Informational Routes
Method | Route | Description
-- | -- | --
GET | /faqs | Renders frequently asked questions page
GET | /terms | Renders terms of service page
GET | /privacy | Renders privacy policy page
GET | /about-us | Renders about us page with company information