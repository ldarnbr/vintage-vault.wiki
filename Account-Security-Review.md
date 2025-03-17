TO DO LIST - Work in Progress

# Account Security Review

## Comprehensive Security Analysis

1. **Password Storage & Management**
   - **Password Hashing**: Passwords are securely hashed using Werkzeug's `generate_password_hash` with PBKDF2:
     ```python
     def set_password(self, password):
         """Set the password for the user."""
         self.password_hash = generate_password_hash(password, method="pbkdf2")
     ```
   - **Password Requirements**: The `RegisterForm` enforces strong password policies:
     - 8-24 characters in length.
     - At least one uppercase letter.
     - Password confirmation matching.
   - **Update Password Flow**: In the `update_user` route, password updates are optional but must meet the same security requirements.

2. **Authentication Mechanisms**
   - **Email/Password Login**: Standard authentication through the login route.
   - **OAuth 2.0 Integration**: Google OAuth authentication support defined in the `init.py` file:
     ```python
     app.config['OAUTH2_PROVIDERS'] = {
         'google': {
             'client_id': os.environ.get('GOOGLE_CLIENT_ID'),
             'client_secret': os.environ.get('GOOGLE_CLIENT_SECRET'),
             # ...
         }
     }
     ```
   - **Session Management**: Secure session handling is implemented using Flask-Login with `login_required` decorators.

3. **Account Protection**
   - **Duplicate Account Prevention**: The system checks for existing emails/usernames during registration and account updates.
   - **CSRF Protection**: 
     - All forms include CSRF tokens.
     - API endpoints use a `csrfFetch` function in `csrf.js` to include CSRF tokens in requests.
   - **Role-Based Access Control (RBAC)**: Authorization checks are in place for different user roles (User, Expert, Manager):
     ```python
     if current_user.role != 3:
         return jsonify({'error': 'Unauthorised'}), 403
     ```
# Security Vulnerabilities

### 1. Brute Force Protection
- There is no limit on the number of failed login attempts, leaving the system vulnerable to password guessing attacks.

### 2. Session Management
- No session timeout configuration has been implemented.
- Sessions are not invalidated following a password change, creating potential security risks.

### 3. Role Elevation Verification
- Manager role assignments rely solely on client-side confirmation.
- Additional verification on the server-side is required to ensure secure role elevation.

### 4. JavaScript Error Handling
- Multiple instances of `console.log('Error:', error)` are used without proper error handling mechanisms.
- This approach could expose sensitive information in the browser console.

# Areas for Improvement

### 1. **Password Reset Functionality**  
   - The absence of a password reset option limits account recovery capabilities. Implementing this feature is essential for a seamless user experience.

### 2. **Brute Force Protection**  
   - The system currently lacks a mechanism to lock accounts after multiple failed login attempts, leaving it vulnerable to brute force attacks.

### 3. **Rate Limiting**  
   - Authentication endpoints do not implement rate limiting, increasing the risk of automated attacks.

### 4. **Multi-Factor Authentication (MFA)**  
   - Adding MFA, particularly for Manager accounts, would significantly bolster security measures.

5. **Data Encryption**  
   - Sensitive user data (beyond passwords) should be encrypted while at rest to enhance data protection.

6. **Bandit Configuration**  
   - The `bandit.yaml` file excludes tests and virtual environments from security scans.  
   - Properly skips B311 warnings regarding pseudo-random generators when used for non-security purposes.


### Recommended Steps
- Implement account lockout after multiple failed login attempts.  
- Add password reset functionality.  
- Introduce 2FA for Manager accounts.  
- Implement rate limiting for login attempts.  
- Review AWS S3 permissions in `s3_utils.py` to ensure least-privilege principles.  

---

Our system adheres to best practices for password storage and authentication, but these additional enhancements would further elevate user account security and overall system reliability.
