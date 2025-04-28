## Antiques & Collectibles Auction System

### Overview

This project implements an online auction platform specialised for antiques and collectibles. The system allows users to buy and sell items through a competitive bidding process, with built-in authentication services for verifying item legitimacy.

### Core Features

| Feature                            | Description                                                                                                         |
|------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| **🧑‍💻 Account Creation**           | Users can create accounts using their email and sign in with Google, allowing them to create and bid on auctions.  |
| **📦 Listing Items**               | Sellers can list items for auction, with durations up to 5 days by default.                                                   |
| **💰 Bidding and Payment**         | Buyers can submit bids for a minimum of 1p above the current bid price. When a buyer wins an auction, they are instructed to complete payment by entering their card details, or choosing a saved card if this has been opted for before. |
| **🔔 Notification System**         | Notifications are rendered in the browser for significant events such as account creation, winning bids, and payment prompts. Some important notifications are also sent via email to keep users who are not currently browsing the site up to date. |
| **🧑‍🔬 Experts**                   | "Expert" is a role for users who are able to authenticate items for given categories. These users are not able to bid on items and may only authenticate items they are assigned to. |
| **⏰ Expert Availability**         | Experts can mark themselves as available/unavailable for work at various dates and times. This prevents an expert from being assigned to authenticate an item when they are not available. |
| **📑 Authentication Requests**    | Sellers can request their items be authenticated by a designated Expert. This is supplemented by a Seller/Expert messaging system, where the seller can provide more details/photos at the expert's request. When an item is authenticated, the auction for it will feature an authenticated badge for buyer confidence. |
| **👨‍💼 Managers**                  | "Manager" is a dedicated role for  Vintage Vault administrators, giving them access to user roles, platform statistics, and site configuration options.        |
| **⚙️ Manager Options**             | In the management dashboard, a manager can update the roles of users in real time. Managers are also tasked with assigning experts to auctions with pending authentication requests. This can be set manually, or auto-assigned based on a recommendation algorithm which considers the niche of the expert and their availability. |
| **📊 Platform Statistics/Configuration** | Managers can view sales information for the platform over a period of up to 6 months. Visible statistics include the number of paid auctions, projected revenue, commission income, and other relevant data to help with the platform's performance monitoring. Additionally, managers may update the platform fee percentages as well as the maximum auction duration possible for future listings. |

### System Architecture

The application follows a three-tier architecture with a web-based interface, backend server, and database system. It's designed to handle multiple simultaneous users and real-time updates through WebSockets.

### Project Management
This project utilises GitHub's built-in tools for development tracking:

- [Issues](https://github.com/COMP2913-24-25/comp2913-team17/issues) with [labels](https://github.com/COMP2913-24-25/comp2913-team17/labels) for task management
- [Releases](https://github.com/COMP2913-24-25/comp2913-team17/releases) for milestones
- [Wiki](https://github.com/COMP2913-24-25/comp2913-team17/wiki) for documentation
- [Projects](https://github.com/orgs/COMP2913-24-25/projects/62) for sprint tracking
- [Actions](https://github.com/COMP2913-24-25/comp2913-team17/actions) for continuous deployment