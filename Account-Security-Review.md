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

### User Roles
The system implements role-based access control with specific user roles:

| Role | Description |
|------|-------------|
| Experts | Users authorized to authenticate items for specific categories. Cannot bid on items and may only authenticate items they are assigned to. |
| Managers | Administrators with access to user roles, platform statistics, and site configuration options. |

### Access Control Enforcement
Access to protected pages is restricted based on user roles:

```python
def test_auth_page_access_denied(client, setup_database, soup):
    assert alert is not None
    assert "not authorised" in alert.text.lower()
```

### Expertise Management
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

### Input Sanitization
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

### Secure Actions Confirmation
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
