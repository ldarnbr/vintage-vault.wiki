These routes follow REST principles and provide API endpoints that return JSON data rather than HTML. They're designed for programmatic access to the application's resources and are utilised via JavaScript code.

## Listings API
Method | Route | Description
-- | -- | --
GET | /api/search | Returns a list of all auction items

## Auction API
Method | Route | Description
-- | -- | --
POST | /item/:url/watch | Adds item to user's watched items list for tracking
POST | /item/:url/unwatch | Removes item from user's watched items list
POST | /item/:url/bid | Processes user bid submission on an auction item

## Authentication API
Method | Route | Description
-- | -- | --
POST | /authenticate/:url/api/accept | Processes expert's approval of an authentication request
POST | /authenticate/:url/api/decline | Processes expert's rejection of an authentication request
POST | /authenticate/:url/api/reassign | Requests reassignment of authentication to another expert
POST | /authenticate/:url/api/message | Handles message submission in authentication request chat for experts and sellers

## Notification API
Method | Route | Description
-- | -- | --
POST | /api/notifications/mark-read | Marks all notifications as read for the current user
POST | /api/notifications/clear-all | Deletes all notifications for the current user

## User Management API
Method | Route | Description
-- | -- | --
PATCH | /dashboard/api/users/:user_id/role | Allows managers to update specified user's role in the system

## Dashboard API
Method | Route | Description
-- | -- | --
POST | /dashboard/api/assign-expert/:request_id | Allows managers to manually assign a specific expert to an authentication request
POST | /dashboard/api/auto-assign-expert/:request_id | Allows managers to automatically select and assign the best-matched expert to a request
POST | /dashboard/api/bulk-auto-assign-experts | Allows managers to processes multiple authentication requests with automatic expert assignment

## Configuration API
Method | Route | Description
-- | -- | --
PUT | /dashboard/api/update-base | Allows managers to update the base platform fee percentage for all auctions
PUT | /dashboard/api/update-auth | Allows managers to update the authenticated item platform fee
PUT | /dashboard/api/update-dur | Allows managers to update the maximum auction duration
PUT | /dashboard/api/expert/:user_id | Allows an expert to update their categories of expertise
