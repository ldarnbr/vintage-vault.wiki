# TO DO LIST - Work in Progress

## Account Security Review

### Comprehensive Security Analysis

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

### Areas for Improvement
a. **Password Reset Function**: A password reset functionality is missing, which is vital for account recovery.  
b. **Account Lockout**: No mechanism exists to prevent brute force attacks through repeated login attempts.  
c. **Rate Limiting**: Authentication endpoints lack rate-limiting measures.  
d. **Multi-Factor Authentication (MFA)**: Particularly for Manager accounts, MFA would enhance security.  
e. **Data Encryption**: Ensure sensitive user data (beyond passwords) is encrypted at rest.  
f. **Bandit Issues**:  
   - The `bandit.yaml` configuration excludes tests and the virtual environment from security scanning.  
   - The application correctly skips B311 warnings about pseudo-random generators when used for non-security purposes.

### Recommended Steps
- Implement account lockout after multiple failed login attempts.  
- Add password reset functionality.  
- Introduce 2FA for Manager accounts.  
- Implement rate limiting for login attempts.  
- Review AWS S3 permissions in `s3_utils.py` to ensure least-privilege principles.  

---

Our system adheres to best practices for password storage and authentication, but these additional enhancements would further elevate user account security and overall system reliability.
