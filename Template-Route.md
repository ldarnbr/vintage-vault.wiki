Whenever you create a new blueprint, describe all the HTTP actions that can be done in that file. Name the Wiki entry as per the route, i.e. "register.py". An example table is below:
 
Method | Route | Description
-- | -- | --
POST | /register | Submit registration form
GET | /dashboard | Return the user-specific dashboard
PATCH | /update/item/:id | Overwrites specified fields for a given item id


