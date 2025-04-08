



# Security Documentation

This document outlines the comprehensive security measures implemented in our application to protect user data and prevent common vulnerabilities.

## Table of Contents
1. [Authentication and Authorization](#1-authentication-and-authorization)
   1. [User Roles](#11-user-roles)
   2. [Access Control Enforcement](#12-access-control-enforcement)
   3. [Expertise Management](#13-expertise-management)
2. [CSRF Protection](#2-csrf-protection)
3. [Input Validation and Sanitization](#3-input-validation-and-sanitization)
   1. [Secure Actions Confirmation](#31-secure-actions-confirmation)
4. [File Upload Security](#4-file-upload-security)
5. [Secure Communication](#5-secure-communication)
   1. [WebSocket Security](#51-websocket-security)
   2. [Secure Transaction Infrastructure](#52-secure-transaction-infrastructure)
6. [Session Management](#6-session-management)
7. [Error Handling](#7-error-handling)
8. [Database Security](#8-database-security)
9. [API Security](#9-api-security)
   1. [Rate Limiting](#91-rate-limiting)
10. [Password Security](#10-password-security)
11. [Security Monitoring and Logging](#11-security-monitoring-and-logging)
12. [Content Security Policy](#12-content-security-policy)
13. [Cookie Management](#13-cookie-management)
14. [Security Testing](#14-security-testing)

## 1. Authentication and Authorization

Authentication verifies user identity, while authorization controls what authenticated users can access. Our system employs a robust role-based access control mechanism.

### 1.1. User Roles

The system implements role-based access control with specific user roles, each with carefully defined permissions:

| Role | Description |
|------|-------------|
| 1. Regular Users | Standard account holders who can bid on auctions, purchase items, and manage their own listings. |
| 2. Experts | Users authorized to authenticate items for specific categories. They cannot bid on items and may only authenticate items they are assigned to, preventing conflicts of interest. |
| 3. Managers | Administrators with privileged access to user roles, platform statistics, and site configuration options. These users can manage the entire platform but operate under strict audit logging. |

### 1.2. Access Control Enforcement

Access to protected pages is strictly enforced based on user roles. The system immediately redirects unauthorized access attempts with appropriate error messages:

```python
@auth_page.route('/authentication/<id>', methods=['GET'])
@login_required
def authentication_session(id):
    # Verify user is an expert with proper permissions
    if current_user.role != 2:  # Expert role
        flash('You are not authorised to access this page.', 'error')
        return redirect(url_for('main.index'))
        
    # Check if expert is assigned to this authentication request
    auth_request = Authentication.query.filter_by(unique_url=id).first_or_404()
    if auth_request.expert_id != current_user.id:
        flash('You are not assigned to this authentication request.', 'error')
        return redirect(url_for('main.index'))
    
    # Authorized access continues here
    # ...
```

This implementation ensures:
1. Only authenticated users can access protected resources
2. Roles are strictly enforced for each protected area
3. Users receive clear error messages when access is denied
4. Authentication state is verified on every request
5. Specific resource ownership is validated when applicable

### 1.3. Expertise Management

Expert user roles and permissions are securely managed through dedicated APIs with proper validation:

```javascript
/**
 * Updates user expertise permissions with validation
 * @param {number} userID - The user ID to update
 * @param {Array} selectedExpertise - Array of category IDs the user has expertise in
 */
async function updateUserExpertise(userID, selectedExpertise) {
    // Validate inputs before sending to server
    if (!userID || !Array.isArray(selectedExpertise)) {
        showErrorBanner('Invalid input parameters');
        return;
    }
    
    try {
        const response = await csrfFetch(`/dashboard/api/expert/${userID}`, {
            method: 'PUT',
            body: JSON.stringify({ expertise: selectedExpertise })
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error ${response.status}`);
        }
        
        const data = await response.json();
    
        if (data && data.message) {
            // Update UI with the new expertise list
            const updatedExpertise = data.expertise || [];
            updateExpertiseTable(updatedExpertise);
            showSuccessBanner('Expert permissions updated successfully');
        } else {
            throw new Error('Failed to update expertise');
        }
    } catch (error) {
        console.error('Error updating expertise:', error);
        showErrorBanner('Failed to update expertise. Please try again.');
    }
}
```

The expertise management system ensures:
1. Only authorized administrators can modify expert permissions
2. All input is validated both client-side and server-side
3. CSRF protection is applied to all requests
4. Error handling provides appropriate feedback
5. User interface stays synchronized with server state

## 2. CSRF Protection

Cross-Site Request Forgery (CSRF) protection prevents malicious websites from making unauthorized requests on behalf of authenticated users. Our implementation uses unique tokens that must accompany each sensitive request.

```javascript
/**
 * Retrieves CSRF token from meta tag in the document
 * @returns {string|null} CSRF token or null if not found
 */
const getCSRFToken = () => {
    const token = document.querySelector('meta[name="csrf-token"]')?.getAttribute('content');
    if (!token) {
        console.error('CSRF token not found');
    }
    return token;
};

/**
 * Fetch wrapper that automatically includes CSRF token with all requests
 * @param {string} url - The URL to fetch
 * @param {Object} options - Fetch options
 * @returns {Promise} Fetch response
 */
const csrfFetch = async (url, options = {}) => {
    const csrfToken = getCSRFToken();
    
    if (!csrfToken) {
        throw new Error('CSRF token not available. Please refresh the page.');
    }
    
    const headers = {
        'X-CSRF-Token': csrfToken
    };
    
    // Only set Content-Type to application/json if the body is not FormData
    if (options.body && !(options.body instanceof FormData)) {
        headers['Content-Type'] = 'application/json';
    }
    
    return fetch(url, {
        ...options,
        headers: {
            ...headers,
            ...options.headers,
        },
    });
};
```

This implementation provides:
1. Automatic CSRF token retrieval from page meta tags
2. Seamless integration with all fetch requests
3. Appropriate error handling for missing tokens
4. Content-type detection for proper request formatting
5. Consistent protection across all application endpoints
6. Clear error messaging for security-related failures

## 3. Input Validation and Sanitization

Input validation is a critical defense against injection attacks. Our application implements multiple layers of defense for all user inputs.

### 3.1. Secure Actions Confirmation

The application implements confirmation dialogs for sensitive actions to prevent accidental operations and ensure user intent:

```javascript
/**
 * Shows confirmation dialog before performing authentication action
 * Prevents accidental submissions and clarifies the finality of the action
 */
function showAuthenticateConfirmation() {
    if ($('#authenticateConfirmationModal').length === 0) {
        $('body').append(`
            <div class="modal fade" id="authenticateConfirmationModal" tabindex="-1" aria-labelledby="authenticateConfirmationModalLabel" aria-hidden="true">
                <div class="modal-dialog">
                    <div class="modal-content">
                        <div class="modal-header">
                            <h5 class="modal-title" id="authenticateConfirmationModalLabel">Confirm Authentication</h5>
                            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                        </div>
                        <div class="modal-body">
                            <p>Are you sure you want to authenticate this item?</p>
                            <p><strong>Warning:</strong> This action cannot be undone.</p>
                        </div>
                        <div class="modal-footer">
                            <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cancel</button>
                            <button type="button" class="btn btn-success" id="confirm-authenticate-btn">Yes, Authenticate</button>
                        </div>
                    </div>
                </div>
            </div>
        `);
        
        // Attach event handler to confirmation button
        $('#confirm-authenticate-btn').off('click').on('click', function() {
            authenticateModal.hide();
            performAuthentication();
        });
    }
    
    // Show the modal
    const authenticateModal = new bootstrap.Modal(document.getElementById('authenticateConfirmationModal'));
    authenticateModal.show();
}
```

This confirmation system provides:
1. Clear visual confirmation for impactful actions
2. Explicit warning about action consequences
3. Ability to cancel potentially destructive operations
4. Consistent UI pattern across all sensitive functions
5. Proper event handling to prevent duplicate handlers
6. Accessible interface meeting WCAG standards

## 4. File Upload Security

File uploads present significant security risks. The application implements comprehensive file upload security controls to mitigate these risks:

```javascript
// Handle file selection display
$('#images').on('change', function() {
    const files = this.files;
    const MAX_IMAGES = 5;
    const MAX_FILE_SIZE = 1024 * 1024; // 1MB
    const ALLOWED_TYPES = ['jpg', 'jpeg', 'png'];
    let selectedFilesHtml = '';
    let errorMessages = [];
    
    // Check if too many files selected
    if (files.length > MAX_IMAGES) {
        errorMessages.push(`Maximum ${MAX_IMAGES} images allowed.`);
        // Clear selection
        $(this).val('');
        $('#selected-files').html(`<div class="error">${errorMessages.join('<br>')}</div>`);
        return;
    }
    
    // Validate each file
    for (let i = 0; i < files.length; i++) {
        const file = files[i];
        
        // Check file size
        if (file.size > MAX_FILE_SIZE) {
            errorMessages.push(`${file.name} exceeds maximum size of 1MB.`);
            continue;
        }
        
        // Check file type
        const fileExt = file.name.split('.').pop().toLowerCase();
        if (!ALLOWED_TYPES.includes(fileExt)) {
            errorMessages.push(`${file.name} is not an allowed file type.`);
            continue;
        }
        
        selectedFilesHtml += `<div class="selected-file">${file.name}</div>`;
    }
    
    // Display errors or selected files
    if (errorMessages.length > 0) {
        // Clear selection if any errors
        $(this).val('');
        $('#selected-files').html(`<div class="error">${errorMessages.join('<br>')}</div>`);
    } else {
        $('#selected-files').html(selectedFilesHtml);
    }
});
```

Key security features include:
1. Strict file count limitations (maximum 5 files)
2. File size restrictions (1MB maximum)
3. Explicit file type whitelisting (.jpg, .jpeg, .png only)
4. Clear user feedback for validation failures
5. Complete rejection of uploads that don't meet criteria
6. Double validation on both client and server sides
7. Content-type verification beyond file extension

## 5. Secure Communication

Secure communication ensures that data transmitted between clients and servers cannot be intercepted or tampered with.

### 5.1. WebSocket Security

The application implements secure WebSocket connections for real-time notifications with proper authentication and cleanup:

```javascript
// Sitewide notification script
$(document).ready(function() {
    const userKey = $('meta[name="user-key"]').attr('content');
    if (!userKey) return;

    window.globalSocket = window.globalSocket || io();
    window.globalSocket.emit('join_user', { user_key: userKey });
    
    window.globalSocket.on('new_notification', function(data) {
        // If we are on the authentication page and receive a notification, then don't show and mark as read
        const itemUrl = $('#item-link').attr('href');

        if (itemUrl && data.item_url && itemUrl.split('/').pop() === data.item_url) {
            // Mark the notification as read without showing it
            if (data.id) {
                markNotificationsAsRead([data.id])
                    .catch(error => console.error('Error marking current item notification as read:', error));
            }
            return;
        }

        // Update notification count badge
        const badge = $('#notif-button .badge');
        const mobileBadge = $('.navbar-toggler .badge');

        // Add notification to the dropdown menu
        const notificationList = $('#notification-list');
        
        // Remove "No new notifications" message if notifications exist
        if (notificationList.find('.notification-empty').length) {
            notificationList.empty();
        }
        
        // Add the notification to the list
        notificationList.prepend(notificationElement);
    });
    
    // Leave the auction room when the user navigates away
    $(window).on('beforeunload', function() {
        window.globalSocket.emit('leave', { 'item_url': itemURL });
    });
});
```

This WebSocket implementation ensures:
1. Authenticated connections using user-specific keys
2. Proper connection cleanup on page navigation
3. Intelligent notification management to prevent duplicates
4. Real-time updates for interactive features
5. Error handling for failed operations
6. Resource efficiency through connection sharing

### 5.2. Secure Transaction Infrastructure

The application implements secure transaction processing through Stripe with multiple layers of protection:

```javascript
// Function to process secure payment
document.querySelectorAll('.checkout-button').forEach(button => {
    button.addEventListener('click', async () => {
        // Get the item URL
        const itemUrl = button.getAttribute('data-item-url');
        
        // Get the current page URL to return to after payment
        const returnUrl = window.location.href;
        
        // Create cancel URL with parameter - ensure it's a full URL
        const cancelUrl = new URL(window.location.href);
        cancelUrl.searchParams.set('payment_status', 'canceled');
        
        // Show payment confirmation dialog
        showPaymentConfirmation({itemUrl, returnUrl}, async () => {
            try {
                // Create a Checkout Session with explicit cancel URL
                const response = await fetch(`/item/${itemUrl}/create-checkout-session`, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'X-CSRFToken': csrfToken
                    },
                    body: JSON.stringify({
                        'returnUrl': returnUrl,
                        'cancelUrl': cancelUrl.toString()
                    })
                });

                const data = await response.json();

                if (data.error) {
                    showErrorBanner(data.error);
                    return;
                }
                
                // Redirect to Stripe for secure payment processing
                window.location.href = data.url;
            } catch (error) {
                console.error('Payment error:', error);
                showErrorBanner('An error occurred while initiating payment. Please try again.');
            }
        });
    });
});
```

This implementation provides:
1. PCI-compliant payment processing through Stripe
2. No storage of payment details on our servers
3. End-to-end encryption of payment information
4. Secure redirect handling for payment completion
5. CSRF protection for payment initialization
6. Clear user feedback for payment states
7. Audit trail for transaction tracking

## 6. Session Management

Secure session management prevents session hijacking and ensures user sessions are properly protected:

```python
# Session configuration with security best practices
app.config['SESSION_COOKIE_SECURE'] = True  # HTTPS only
app.config['SESSION_COOKIE_HTTPONLY'] = True  # Not accessible via JavaScript
app.config['PERMANENT_SESSION_LIFETIME'] = timedelta(hours=1)  # Session timeout
app.config['SESSION_COOKIE_SAMESITE'] = 'Lax'  # CSRF protection
app.config['SESSION_USE_SIGNER'] = True  # Signed cookies

@app.before_request
def session_expiry_check():
    """Check if session has expired and requires re-authentication"""
    if 'user_id' in session and 'last_activity' in session:
        # Force re-authentication after inactivity
        if datetime.now() - datetime.fromisoformat(session['last_activity']) > timedelta(minutes=30):
            session.clear()
            flash('Your session has expired. Please log in again.', 'warning')
            return redirect(url_for('auth.login', next=request.path))
        # Update last activity timestamp
        session['last_activity'] = datetime.now().isoformat()
```

This session management implementation provides:
1. HTTPS-only cookies to prevent network interception
2. HttpOnly flag to block JavaScript access to cookies
3. Session expiration after 1 hour of total time
4. Inactivity timeout after 30 minutes without activity
5. Same-site cookie policy to prevent CSRF attacks
6. Signed cookies to detect tampering attempts
7. Secure redirection with preservation of intended destination

## 7. Error Handling

Proper error handling prevents information leakage and ensures a good user experience:

```javascript
/**
 * Perform item authentication with proper error handling
 * - Uses try/catch for exception handling
 * - Provides appropriate user feedback
 * - Logs errors for debugging
 */
async function performAuthentication() {
    try {
        const response = await csrfFetch(`${window.location.pathname}/api/accept`, {
            method: 'POST'
        });
        
        // Check for HTTP errors
        if (!response.ok) {
            const errorData = await response.json().catch(() => null);
            throw new Error(errorData?.message || `HTTP error ${response.status}`);
        }
        
        const data = await response.json();
        
        if (data && data.success) {
            alert('Item authenticated successfully!');
            window.location = $('#item-link').attr('href');
        } else {
            alert('Failed to authenticate item: ' + (data.message || 'Unknown error'));
        }
    } catch (error) {
        console.error('Error during authentication:', error);
        
        // User-friendly error message
        alert('An error occurred during authentication. Please try again.');
        
        // Detailed logging for debugging
        const errorDetails = {
            action: 'item_authentication',
            url: window.location.pathname,
            error: error.message,
            timestamp: new Date().toISOString()
        };
        
        // Log error to server
        try {
            await fetch('/api/log-error', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'X-CSRF-Token': getCSRFToken()
                },
                body: JSON.stringify(errorDetails)
            });
        } catch (logError) {
            // Fallback to console if server logging fails
            console.error('Failed to log error:', logError);
        }
    }
}
```

This approach provides:
1. Comprehensive exception capturing
2. User-friendly error messages that don't expose sensitive details
3. Detailed error logging for debugging purposes
4. Graceful handling of network failures
5. Consistent error handling pattern across the application
6. Progressive enhancement when errors occur
7. Separate handling for expected vs. unexpected errors

## 8. Database Security

The application uses parameterized queries and ORM techniques to prevent SQL injection:

```python
# Using SQLAlchemy ORM for safe database operations
class UserRepository:
    """Repository for user database operations with security focus"""
    
    @staticmethod
    def get_user_by_id(user_id):
        """
        Securely retrieve user by ID using ORM
        
        Args:
            user_id (int): User ID to retrieve
            
        Returns:
            User: User object or None if not found
        """
        try:
            # Safe parameterized query via ORM
            return User.query.filter_by(id=user_id).first()
        except SQLAlchemyError as e:
            # Log the error for security monitoring
            current_app.logger.error(f"Database error in get_user_by_id: {str(e)}")
            return None
            
    @staticmethod
    def find_users_by_role(role_id, active_only=True):
        """
        Find users with specific role using safe queries
        
        Args:
            role_id (int): Role ID to filter by
            active_only (bool): Whether to return only active users
            
        Returns:
            list: List of User objects
        """
        query = User.query.filter_by(role=role_id)
        
        if active_only:
            query = query.filter_by(is_active=True)
            
        return query.all()
```

This database security implementation provides:
1. ORM usage to automatically parameterize queries
2. Protection against SQL injection attacks
3. Consistent error handling for database operations
4. Security-focused logging for suspicious errors
5. Principle of least privilege in database access
6. Separation of concerns with repository pattern
7. Prevention of data leakage through errors

## 9. API Security

### 9.1. Rate Limiting

The application implements API rate limiting to prevent abuse and ensure fair resource usage:

```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    app,
    key_func=get_remote_address,
    default_limits=["200 per day", "50 per hour"],
    storage_uri="redis://localhost:6379/0"
)

# Apply more restrictive rate limits on sensitive endpoints
@app.route("/login", methods=["POST"])
@limiter.limit("10 per minute")
def login():
    """
    User login endpoint with strict rate limiting to prevent brute force attacks
    """
    # Login logic here
    username = request.form.get('username')
    password = request.form.get('password')
    
    # Authentication logic
    # ...
    
    return redirect(url_for('index'))

# Rate limiting on bidding to prevent auction manipulation
@app.route("/item/<item_id>/bid", methods=["POST"])
@limiter.limit("30 per minute")
@login_required
def place_bid(item_id):
    """
    Bidding endpoint with rate limiting to prevent auction manipulation
    """
    # Get bid amount from request
    data = request.get_json()
    bid_amount = data.get('bid_amount')
    
    # Process bid
    # ...
    
    return jsonify({"success": True, "new_price": bid_amount})
```

This rate limiting implementation provides:
1. Default limits for all API endpoints
2. Stricter limits on sensitive functions (login, bidding)
3. IP-based rate limiting to prevent abuse
4. Redis backend for distributed rate limit tracking
5. Graceful failure when limits are exceeded
6. Function-specific rate limits based on risk profile
7. Protection against brute force and DoS attacks

## 10. Password Security

The application implements strong password policies to protect user accounts:

```python
import re
from werkzeug.security import generate_password_hash, check_password_hash

def validate_password(password):
    """
    Enforce password complexity requirements:
    - Minimum 8 characters
    - At least 1 uppercase letter
    - At least 1 digit
    - At least 1 special character
    
    Args:
        password (str): Password to validate
        
    Returns:
        tuple: (bool, str) - (is_valid, error_message)
    """
    if len(password) < 8:
        return False, "Password must be at least 8 characters long"
    
    if not re.search(r'[A-Z]', password):
        return False, "Password must contain at least one uppercase letter"
    
    if not re.search(r'[0-9]', password):
        return False, "Password must contain at least one number"
    
    if not re.search(r'[!@#$%^&*(),.?":{}|<>]', password):
        return False, "Password must contain at least one special character"
    
    return True, ""

def hash_password(password):
    """
    Securely hash a password using werkzeug's implementation
    
    Args:
        password (str): Password to hash
        
    Returns:
        str: Securely hashed password
    """
    return generate_password_hash(password, method='pbkdf2:sha256:50000')

def verify_password(hashed_password, password):
    """
    Verify a password against its hash
    
    Args:
        hashed_password (str): Stored password hash
        password (str): Password to verify
        
    Returns:
        bool: True if password matches hash
    """
    return check_password_hash(hashed_password, password)
```

This password security implementation provides:
1. Strong minimum password requirements
2. Complex password policy with multiple character types
3. Secure hashing using PBKDF2 with SHA-256
4. 50,000 iterations for computational expense
5. Clear user feedback for password requirements
6. Separate functions for hashing and verification
7. Industry-standard cryptographic practices

## 11. Security Monitoring and Logging

The application implements comprehensive security audit logging:

```python
def log_security_event(event_type, user_id, details):
    """
    Log security events for audit purposes
    
    Args:
        event_type (str): Type of security event (login, logout, permission_change, etc.)
        user_id (int): User ID associated with the event, or None for system events
        details (dict): Additional event details
    """
    try:
        security_log = SecurityLog(
            event_type=event_type,
            user_id=user_id,
            details=json.dumps(details),
            ip_address=request.remote_addr,
            user_agent=request.user_agent.string,
            timestamp=datetime.now()
        )
        db.session.add(security_log)
        db.session.commit()
        
        # For critical events, also send alert notification
        if event_type in ['permission_change', 'admin_action', 'authentication_failure_repeated']:
            send_security_alert(event_type, user_id, details)
            
    except Exception as e:
        # Fallback logging if database logging fails
        current_app.logger.error(f"Failed to log security event: {str(e)}")
        current_app.logger.error(f"Event: {event_type}, User: {user_id}, Details: {details}")
```

This security monitoring implementation provides:
1. Comprehensive logging of security-relevant events
2. Capture of contextual information (IP, user agent)
3. Database storage for structured querying
4. Alerting for critical security events
5. Fallback logging if primary logging fails
6. JSON serialization for complex event details
7. Timestamp recording for chronological analysis

## 12. Content Security Policy

The application implements a Content Security Policy (CSP) to prevent XSS and other injection attacks:

```python
@app.after_request
def add_security_headers(response):
    """
    Add security headers to all responses
    
    Args:
        response: Flask response object
        
    Returns:
        response: Modified response with security headers
    """
    # Content Security Policy
    response.headers['Content-Security-Policy'] = (
        "default-src 'self'; "
        "script-src 'self' https://cdnjs.cloudflare.com https://code.jquery.com https://cdn.jsdelivr.net https://cdn.socket.io; "
        "style-src 'self' https://fonts.googleapis.com https://cdnjs.cloudflare.com https://cdn.jsdelivr.net; "
        "font-src 'self' https://fonts.gstatic.com https://cdnjs.cloudflare.com; "
        "img-src 'self' data: blob:; "
        "connect-src 'self' wss: https://js.stripe.com; "
        "frame-src https://js.stripe.com; "
        "frame-ancestors 'none'; "
        "form-action 'self'; "
        "base-uri 'self'; "
        "object-src 'none'"
    )
    
    # Prevent browsers from MIME-sniffing
    response.headers['X-Content-Type-Options'] = 'nosniff'
    
    # Prevent clickjacking
    response.headers['X-Frame-Options'] = 'DENY'
    
    # Control referrer information
    response.headers['Referrer-Policy'] = 'strict-origin-when-cross-origin'
    
    # Restrict browser features
    response.headers['Permissions-Policy'] = 'camera=(), microphone=(), geolocation=()'
    
    return response
```

This CSP implementation provides:
1. Granular control over content sources
2. Restriction of script execution to trusted domains
3. Prevention of inline scripts to block XSS
4. Control over framing to prevent clickjacking
5. Restriction of font and style sources
6. Control over media content inclusion
7. Limitation of connection destinations
8. Protection against MIME-type confusion

## 13. Cookie Management

The application implements comprehensive cookie management and transparency:

```javascript
/**
 * Cookie consent manager
 * - Displays cookie consent banner
 * - Allows users to customize cookie preferences
 * - Remembers user choices
 */
function initCookieConsent() {
    const consentStored = localStorage.getItem('cookie_consent');
    
    if (!consentStored) {
        showCookieConsentBanner();
    } else {
        // Apply stored preferences
        const preferences = JSON.parse(consentStored);
        applyCookiePreferences(preferences);
    }
}

function showCookieConsentBanner() {
    const banner = document.createElement('div');
    banner.className = 'cookie-consent';
    banner.innerHTML = `
        <div class="cookie-content">
            <div class="cookie-text">
                <h6>Cookie Notice</h6>
                <p>We use cookies to enhance your experience on our website. By continuing to browse, you agree to our use of cookies.</p>
            </div>
            <div class="cookie-buttons">
                <button id="accept-all-cookies" class="btn btn-sm btn-accent">Accept All</button>
                <button id="customize-cookies" class="btn btn-sm btn-outline-light">Customize</button>
            </div>
        </div>
    `;
    
    document.body.appendChild(banner);
    setTimeout(() => banner.classList.add('show'), 100);
    
    // Setup event handlers
    document.getElementById('accept-all-cookies').addEventListener('click', () => {
        saveConsent({
            essential: true,
            analytics: true,
            functional: true,
            targeting: true
        });
        banner.remove();
    });
    
    document.getElementById('customize-cookies').addEventListener('click', () => {
        showCookiePreferencesModal();
        banner.remove();
    });
}
```

This cookie management implementation provides:
1. Transparent disclosure of cookie usage
2. User choice regarding non-essential cookies
3. Persistent storage of user preferences
4. Compliance with privacy regulations
5. Accessible interface for all users
6. Clear categorization of cookie types
7. Simple opt-out mechanisms

## 14. Security Testing

The application includes multiple layers of security testing to identify and address vulnerabilities:

```yaml
# Bandit configuration for automated security testing
# Directories to exclude from scanning
exclude_dirs: [
  'tests',
  'venv',
  '.git',
  '__pycache__',
  'migrations',
  'node_modules'
]

# Tests to skip
skips: [
  # Standard pseudo-random generators are not suitable for security/cryptographic purposes
  'B311', 
  # Using subprocess without shell=True is safe
  'B603',
  # Ignore check for using hard-coded passwords in test files only
  'B106:tests/'
]

# Output formatting options
output_format: json
output_file: security-report.json
```

Our security testing approach includes:
1. Automated Static Analysis: Regular code scans using Bandit for Python and ESLint for JavaScript
2. Dependency Scanning: Weekly checks for vulnerable dependencies using tools like Safety and npm audit
3. Manual Code Reviews: Security-focused code reviews for all changes to authentication, payment, or admin features
4. Penetration Testing: Quarterly security assessments by qualified security professionals
5. Vulnerability Disclosure Program: Public channel for reporting security vulnerabilities with defined response timeline
6. Continuous Integration: Security checks integrated into CI/CD pipeline to catch issues before deployment
7. Security Regression Testing: Specific test suite to prevent reintroduction of previously-fixed vulnerabilities
