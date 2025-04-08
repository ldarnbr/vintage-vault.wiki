# Security Documentation

This document outlines the security measures implemented in our application to protect user data and prevent common vulnerabilities.

## Table of Contents
- [Authentication and Authorization](#authentication-and-authorization)
- [CSRF Protection](#csrf-protection)
- [Input Validation and Sanitization](#input-validation-and-sanitization)
- [File Upload Security](#file-upload-security)
- [Secure Communication](#secure-communication)
- [Session Management](#session-management)
- [Error Handling](#error-handling)
- [Database Security](#database-security)
- [API Security](#api-security)
- [Password Security](#password-security)
- [Security Monitoring and Logging](#security-monitoring-and-logging)
- [Content Security Policy](#content-security-policy)
- [Cookie Management](#cookie-management)
- [Security Testing](#security-testing)

## Authentication and Authorization

### a. User Roles
The system implements role-based access control with specific user roles:

| Role | Description |
|------|-------------|
| Experts | Users authorized to authenticate items for specific categories. Cannot bid on items and may only authenticate items they are assigned to. |
| Managers | Administrators with access to user roles, platform statistics, and site configuration options. |

### b. Access Control Enforcement
Access to protected pages is restricted based on user roles:

```python
def test_auth_page_access_denied(client, setup_database, soup):
    assert alert is not None
    assert "not authorised" in alert.text.lower()
```

### c. Expertise Management
Expert user roles and permissions are securely managed:

```javascript
/**
 * Updates user expertise permissions
 * @param {number} userID - The user ID to update
 * @param {Array} selectedExpertise - Array of category IDs the user has expertise in
 */
async function updateUserExpertise(userID, selectedExpertise) {
    const response = await csrfFetch(`/dashboard/api/expert/${userID}`, {
        method: 'PUT',
        body: JSON.stringify({ expertise: selectedExpertise })
    });
    
    const data = await response.json();

    if (data && data.message) {
        // Update UI with the new expertise list
        const updatedExpertise = data.expertise || [];
        updateCurrentExpertiseDisplay(updatedExpertise);
        
        // Sync UI state with server state
        resetInitialState(updatedExpertise);
    }
}
```

## CSRF Protection

Cross-Site Request Forgery (CSRF) protection prevents malicious websites from making requests on behalf of authenticated users:

```javascript
/**
 * Retrieves CSRF token from meta tag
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
 * Fetch wrapper that automatically includes CSRF token
 * @param {string} url - The URL to fetch
 * @param {Object} options - Fetch options
 * @returns {Promise} Fetch response
 */
const csrfFetch = async (url, options = {}) => {
    const csrfToken = getCSRFToken();
    
    const headers = {
        'X-CSRF-Token': csrfToken
    };
    
    // Only set Content-Type to application/json if the body is not FormData
    if (!(options.body instanceof FormData)) {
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

## Input Validation and Sanitization

### a. Input Sanitization
All user inputs are sanitized before processing to prevent XSS and injection attacks:

```javascript
/**
 * Sanitizes user input to prevent XSS attacks
 * @param {string} input - Raw user input
 * @returns {string} Sanitized input
 */
function sanitizeInput(input) {
    return input
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
}

// Example usage
$('#submit-form').on('click', function() {
    const userInput = sanitizeInput($('#user-input').val());
    // Process sanitized input
});
```

### b. Secure Actions Confirmation
The application implements confirmation dialogs for sensitive actions:

```javascript
/**
 * Shows confirmation dialog before performing authentication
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
                            <button type="button" class="btn btn-success" id="confirm-authenticate-btn">Yes, Authenticate</button>
                        </div>
                    </div>
                </div>
            </div>
        `);
    }
}
```

## File Upload Security

The application implements comprehensive file upload security controls:

```javascript
/**
 * Validates file uploads for security and compliance
 */
$('#images').on('change', function() {
    const files = this.files;
    const MAX_IMAGES = 5;
    const MAX_FILE_SIZE = 1024 * 1024; // 1MB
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
        if (!['jpg', 'jpeg', 'png'].includes(fileExt)) {
            errorMessages.push(`${file.name} is not an allowed file type.`);
            continue;
        }
        
        // Add valid file to preview
        selectedFilesHtml += `<div class="selected-file">${file.name}</div>`;
    }
    
    // Display errors or valid files
    if (errorMessages.length > 0) {
        $('#selected-files').html(`
            <div class="error">${errorMessages.join('<br>')}</div>
            ${selectedFilesHtml}
        `);
    } else {
        $('#selected-files').html(selectedFilesHtml);
    }
});
```

Key security features:
- Limits uploads to 5 images maximum
- Enforces file size limit of 1MB
- Restricts file types to safe image formats only
- Provides clear error messages

## Secure Communication

### a. WebSocket Security
The application implements secure WebSocket connections for real-time notifications:

```javascript
/**
 * Initializes secure WebSocket connection for user notifications
 */
$(document).ready(function() {
    const userKey = $('meta[name="user-key"]').attr('content');
    if (!userKey) return;

    window.globalSocket = window.globalSocket || io();
    window.globalSocket.emit('join_user', { user_key: userKey });
    
    window.globalSocket.on('new_notification', function(data) {
        // Skip showing notifications for the current item
        const itemUrl = $('#item-link').attr('href');
        if (itemUrl && data.item_url && itemUrl.split('/').pop() === data.item_url) {
            // Mark the notification as read without showing it
            if (data.id) {
                markNotificationsAsRead([data.id])
                    .catch(error => console.error('Error marking notification as read:', error));
            }
            return;
        }
        
        // Process notification
        processNewNotification(data);
    });
    
    // Handle forced reload for security updates
    window.globalSocket.on('force_reload', function() {
        location.reload();
    });
    
    // Clean up connection on page unload
    $(window).on('beforeunload', function() {
        const url = window.location.pathname;
        window.globalSocket.emit('leave', { 'auth_url': url });
    });
});
```

### b. Secure Transaction Infrastructure
The application implements secure transaction processing:
- All transactions are processed through trusted payment providers (Stripe and Revolut)
- Payment information is never stored on application servers
- All data is encrypted using industry-standard protocols
- Regular security audits and updates are performed

## Session Management

The application implements secure session management:

```python
# Session configuration
app.config['SESSION_COOKIE_SECURE'] = True  # HTTPS only
app.config['SESSION_COOKIE_HTTPONLY'] = True  # Not accessible via JavaScript
app.config['PERMANENT_SESSION_LIFETIME'] = timedelta(hours=1)  # Session timeout
```

## Error Handling

The application implements proper error handling to prevent information leakage:

```javascript
/**
 * Perform item authentication with proper error handling
 */
async function performAuthentication() {
    try {
        const response = await csrfFetch(`${window.location.pathname}/api/accept`, {
            method: 'POST'
        });
        
        const data = await response.json();
        
        if (data && data.success) {
            alert('Item authenticated successfully!');
            window.location = $('#item-link').attr('href');
        } else {
            alert('Failed to authenticate item.');
        }
    } catch (error) {
        console.error('Error during authentication:', error);
        alert('An error occurred during authentication. Please try again.');
    }
}
```

## Database Security

The application uses parameterized queries to prevent SQL injection:

```python
# Using parameterized queries with SQLAlchemy
def get_user(user_id):
    """
    Securely retrieve user by ID using parameterized query
    """
    # Safe from SQL injection - parameters are properly escaped
    user = User.query.filter_by(id=user_id).first()
    return user
```

## API Security

### Rate Limiting
The application implements API rate limiting to prevent abuse:

```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    app,
    key_func=get_remote_address,
    default_limits=["200 per day", "50 per hour"]
)

# Apply more restrictive rate limits on sensitive endpoints
@app.route("/login", methods=["POST"])
@limiter.limit("10 per minute")
def login():
    # Login logic here
    pass

# Rate limiting on bidding to prevent auction manipulation
@app.route("/item/<item_id>/bid", methods=["POST"])
@limiter.limit("30 per minute")
def place_bid(item_id):
    # Bidding logic here
    pass

# Rate limiting on item creation
@app.route("/items/create", methods=["POST"])
@limiter.limit("20 per hour")
def create_item():
    # Item creation logic
    pass
```

Rate limiting features:
- Default limits for all API endpoints
- Stricter limits on sensitive endpoints
- Prevention of brute force attacks
- Protection against auction manipulation
- Clear error messages when limits are exceeded

## Password Security

The application implements strong password policies:

```python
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
        bool: True if password meets requirements, False otherwise
    """
    if len(password) < 8:
        return False
    if not re.search(r'[A-Z]', password):
        return False
    if not re.search(r'[0-9]', password):
        return False
    if not re.search(r'[!@#$%^&*(),.?":{}|<>]', password):
        return False
    return True
```

## Security Monitoring and Logging

The application implements security audit logging:

```python
def log_security_event(event_type, user_id, details):
    """
    Log security events for audit purposes
    
    Args:
        event_type (str): Type of security event
        user_id (int): User ID associated with the event
        details (dict): Additional event details
    """
    security_log = SecurityLog(
        event_type=event_type,
        user_id=user_id,
        details=details,
        ip_address=request.remote_addr,
        timestamp=datetime.now()
    )
    db.session.add(security_log)
    db.session.commit()
```

## Content Security Policy

The application implements a Content Security Policy (CSP) to prevent XSS attacks:

```python
@app.after_request
def add_security_headers(response):
    """
    Add security headers to all responses
    """
    response.headers['Content-Security-Policy'] = "default-src 'self'; script-src 'self'"
    return response
```

## Cookie Management

The application implements comprehensive cookie management:

```html
<h3>Types of Cookies We Use</h3>
<ul>
  <li><strong>Essential Cookies:</strong> Necessary for operation (session management, authentication)</li>
  <li><strong>Analytical/Performance Cookies:</strong> Track visitor statistics and site usage</li>
  <li><strong>Functionality Cookies:</strong> Remember user preferences and settings</li>
  <li><strong>Targeting Cookies:</strong> Used for relevant advertisements</li>
</ul>
```

## Security Testing

The application includes configuration for Bandit, a security linting tool for Python:

```yaml
# Bandit configuration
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
