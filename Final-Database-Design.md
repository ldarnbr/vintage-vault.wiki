## The below ERD represents our database schema at the end of Sprint 3.

<img width="735" alt="image" src="https://github.com/user-attachments/assets/b5698c6f-bb3e-4885-b4da-81c2d0c9fca3" />

## Updated Database Schema – Explanation of Changes

- **Message Images Table Added:**
  - **Change:**  
    - A new table named `message_images` has been added.
  - **Reason:**  
    - This table further normalises the data by isolating image attachment keys from the `messages` table.
    - It allows each message to be associated with multiple images without bloating the main messages table.

- **Notifications Table – Primary Key Renamed:**
  - **Change:**  
    - The primary key in the `notifications` table has been renamed from `id` to `notification_id`.
  - **Reason:**  
    - Renaming improves clarity and consistency when referencing notifications in code and during schema maintenance.

- **Categories Table Added:**
  - **Change:**  
    - A new table named `categories` has been introduced.
  - **Reason:**  
    - This table centralises category information, avoiding redundancy in the `items` table and simplifying category management.

- **Expert Categories Table Added:**
  - **Change:**  
    - A join table named `expert_categories` has been added,
  - **Reason:**  
    - It normalises the many-to-many relationship between experts and categories.
    - This avoids having to store multiple category entries directly in an expert record and ensures a single source of truth for each category.

- **Expert Assignments Table – Status Field Modified:**
  - **Change:**  
    - The `status` field in the `expert_assignments` table has been changed from an integer to a `varchar(20)`.
    - Example values include: `notified`, `in_review`, `awaiting_info`, and `completed`.
  - **Reason:**  
    - Using descriptive text for the status increases clarity in the database, making it easier to understand and maintain the current state of assignments without referring to a numeric mapping.

- **Expert Availability Table – Status Clarification:**
  - **Change:**  
    - The `status` field (a boolean) in the `expert_availability` table now explicitly represents:
      - `true` = available
      - `false` = unavailable
  - **Reason:**  
    - This clarification removes ambiguity about the meaning of the boolean value, making it easier for developers and maintainers to interpret the expert's availability status.

-----------------------------------------------------
Overall, these updates were introduced to improve normalisation, enhance schema clarity, and support additional features (e.g., handling multiple message attachments and flexible category management) in the auction platform.
