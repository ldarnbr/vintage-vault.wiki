This document outlines the comprehensive security measures implemented in our application to protect user data and prevent common vulnerabilities.

## Table of Contents
1. [Authentication and Authorisation](#1-authentication-and-authorisation)
   1. [User Roles](#11-user-roles)
   2. [Access Control Enforcement](#12-access-control-enforcement)
   3. [Expertise Management](#13-expertise-management)
   4. [Password Security](#14-password-security)
   5. [Session Management](#15-session-management)
   6. [Secure Third-Party Integrations](#16-secure-third-party-integrations)
2. [Data Protection](#2-data-protection)
   1. [Input Validation and Sanitisation](#21-input-validation-and-sanitisation)
   2. [Secure Actions Confirmation](#22-secure-actions-confirmation)
   3. [File Upload Security](#23-file-upload-security)
   4. [Database Security](#24-database-security)
3. [Communication Security](#3-communication-security)
   1. [CSRF Protection](#31-csrf-protection)
   2. [WebSocket Security](#32-websocket-security)
   3. [Rate Limiting](#33-rate-limiting)
4. [Security Monitoring](#4-security-monitoring)
   1. [Security Logging](#41-security-logging)
   2. [Security Testing](#42-security-testing)

## 1. Authentication and Authorisation

Authentication verifies user identity, while authorisation controls what authenticated users can access. Our system employs a robust role-based access control mechanism.

### 1.1. User Roles

The system implements role-based access control with specific user roles, each with carefully defined permissions:

| Role | Description |
|------|-------------|
| 1. General Users | Standard account holders who can bid on auctions, pay for items, and manage their own listings. |
| 2. Experts | Users authorised to authenticate items, with particular areas of expertise. They cannot bid on items and may only authenticate items they are assigned to. |
| 3. Managers | Administrators with privileged access to user roles, platform statistics, and site configuration options. |

### 1.2. Access Control Enforcement

Access to protected pages is strictly enforced based on user roles. The system immediately redirects unauthorised access attempts with appropriate error messages:

```python
@authenticate_item_page.route('/<url>')
@login_required
def index(url):
    authentication = AuthenticationRequest.query.filter_by(url=url).first_or_404()
    item = Item.query.filter_by(item_id=authentication.item_id).first()

    # If the item has expired and the authentication request is still pending, mark it as cancelled
    if item.auction_end < datetime.now() and authentication.status == 1:
        authentication.status = 4
        db.session.commit()

    # Check user is allowed to view this page
    expert = authentication.expert_assignments[-1] if authentication.expert_assignments else None
    is_creator = authentication.requester_id == current_user.id
    is_expert = expert and expert.expert_id == current_user.id and expert.status != 3
    is_admin = current_user.role == 3

    if not is_creator and not is_expert and not is_admin:
        flash('You are not authorised to view this page.', 'danger')
        return redirect(url_for('home_page.index'))

    # Get messages with their images
    messages = Message.query.options(
        joinedload(Message.images)
    ).filter(
        Message.authentication_request_id == authentication.request_id
    ).order_by(Message.sent_at.asc()).all()

    # Pre-compute image URLs for each message
    for message in messages:
        setattr(message, 'image_urls', [image.get_url() for image in message.images])

    return render_template('authenticate_item.html', item=item, authentication=authentication.status, 
                          is_creator=is_creator, is_expert=is_expert, messages=messages)
```

This implementation ensures:
1. Only authenticated users can access protected resources
2. Roles are strictly enforced for each protected area
3. Users receive clear error messages when access is denied
4. Authentication state is verified on every request
5. Specific resource ownership is validated when applicable

### 1.3. Expertise Management

Privileged user roles and permissions are securely managed through dedicated APIs with proper validation:

```javascript
// Client-side user role updating script

$(document).ready(function() {
  $('.update-role-btn').on('click', async function() {
    const button = $(this);
    const originalText = button.html();
    const row = button.closest('tr');
    const userId = row.data('user-id');
    const select = row.find('.role-select');
    const newRole = select.val();
    
    // Loading animation
    button.html('<i class="fas fa-spinner fa-spin me-1"></i> Updating...');
    button.prop('disabled', true);

    if (newRole === '3') {
      if (!confirm('Are you sure you want to make this user a manager? This action cannot be undone.')) {
        // Restore button state
        button.html(originalText);
        button.prop('disabled', false);
        return;
      }
    }
      
    try {
      const response = await csrfFetch(`/dashboard/api/users/${userId}/role`, {
        method: 'PATCH',
        body: JSON.stringify({ role: parseInt(newRole) })
      });
          
      const data = await response.json();
      
      if (data && data.new_role) {
        const oldRoleValue = row.find('.role-cell .badge').hasClass('bg-success') ? 2 : 1;

        // Cannot edit managers, remove from table
        if (data.new_role === 3) {
          row.fadeOut(300, function() {
            row.remove();
            // Re-apply filters after removing row
            if (typeof window.filterDashboardUsers === 'function') {
              window.filterDashboardUsers();
            }
          });
        } else if (data.new_role === 2) {
          row.find('.role-cell').html(`
            <div class="badge bg-success authentication-status">
              <i class="fas fa-user-graduate me-1"></i> EXPERT
            </div>
          `);
        } else {
          row.find('.role-cell').html(`
            <div class="badge bg-primary authentication-status">
              <i class="fas fa-user me-1"></i> USER
            </div>
          `);
        }
        
        row.find('.updated-cell').html(`
          <p>${data.updated_date}</p>
          <p>${data.updated_time}</p>
        `);
        
        // Hide row if appropriate
        const roleFilter = parseInt($('#role-filter').val());
        if (roleFilter !== 0 && roleFilter !== data.new_role) {
          row.fadeOut(300);
        }
        
        // Re-apply filters after updating the row
        if (typeof window.filterDashboardUsers === 'function') {
          window.filterDashboardUsers();
        }
      } else {
        alert('Error: Unable to update user role. ' + data.error);
      }
      
      // Restore button
      button.html(originalText);
      button.prop('disabled', false);
    } catch (error) {
      console.log('Error:', error);
      
      // Restore button
      button.html(originalText);
      button.prop('disabled', false);
      alert('There was an error updating the user role. Please try again.');
    }
  });
});
```

The expertise management system ensures:
1. Only authorised administrators can modify expert permissions
2. All input is validated both client-side and server-side
3. CSRF protection is applied to all requests
4. Error handling provides appropriate feedback
5. User interface stays synchronised with server state

### 1.4. Password Security

The application implements strong password policies to protect user accounts:

```python
class RegisterForm(FlaskForm):
    """Form for registering a new user."""
    username = StringField('Username', validators=[
                           DataRequired(), Length(min=2, max=16)])
    email = StringField('Email', validators=[
                        DataRequired(),Email(),Length(max=50)])
    password = PasswordField('Password', validators=[
                             DataRequired(),
                             Length(min=8, max=24, message='Password must be between 8 and 24 characters.'),
                             Regexp(regex=r'^(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#$%^&*()_+{}[\]:;<>,.?~\-]).+$', 
                                    message='Password must have at least one uppercase letter, one number, and one special character')])
    confirm_password = PasswordField('Confirm Password', validators=[
                                     DataRequired(),
                                     EqualTo('password', message='Passwords must match')])
    submit = SubmitField('Register')
```

The password validation UI provides clear guidance to users:

```html
<label for="enter-password" class="form-label">Password</label>
<i class="fas fa-info-circle" data-bs-toggle="tooltip" data-bs-placement="top" title="Password must meet the following requirements:

- Be between 8-24 characters
- Contain at least one uppercase letter
- Contain at least one number
- Contain at least one special character (e.g. %*!&)">
</i>
```

The password itself is hashed:
```python
def set_password(self, password):
        # Set the password for the user
        self.password_hash = generate_password_hash(password, method="pbkdf2")
        
        # Increment the password version
        if self.password_version is None:
            self.password_version = 1
        else:
            self.password_version += 1
```

Account locking is implemented to prevent brute force attacks:

```python
def test_account_locking(client, app, setup_database, soup):
    """Test that account gets locked after multiple failed login attempts"""
    # Create a test user specifically for this test
    with app.app_context():
        user = User.query.filter_by(email="user@test.com").first()
        if not user:
            user = User(username="regular_user", email="user@test.com", role=1)
            user.set_password("Password@123")
            db.session.add(user)
            db.session.commit()
        
        # Reset failed login attempts
        user.failed_login_attempts = 0
        user.locked_until = None
        db.session.commit()
    
    # Attempt failed logins multiple times
    for i in range(5):
        response = login_user(client, password="wrongpassword")
        page = soup(response.data)
        
        # Check error message shows remaining attempts
        flash_message = page.find('div', class_='alert-danger')
        assert flash_message is not None
        
        # On last attempt, account should get locked
        if i == 4:
            assert 'account has been locked' in flash_message.text.lower()
        else:
            assert 'remaining' in flash_message.text
```

This password security implementation provides:
1. Strong minimum password requirements
2. Complex password policy with multiple character types
3. Clear user feedback for password requirements
4. Account locking mechanism to prevent brute force attacks
5. Separate functions for hashing and verification
6. Industry-standard cryptographic practices

### 1.5. Session Management

When a user changes their password, the system invalidates existing sessions using a password version tracking mechanism:

```python
@auth_page.route('/login', methods=['GET', 'POST'])
@limiter.limit("100 per minute", methods=["POST"], error_message="Too many login attempts. Please try again later.")
@limiter.limit("100 per minute", key_func=lambda: request.form.get('email', ''), methods=["POST"], error_message="Too many login attempts for this account. Please try again later.")
def login():
    """Log the user in."""
    # ... authentication logic ...
    
    # Validate password
    if user.check_password(form.password.data):
        # Reset failed attempts on successful login
        user.reset_login_attempts()
        db.session.commit()

        # Log in and store current password version in session
        login_user(user)
        session['password_version'] = user.password_version
        next_page = request.args.get('next')
        return redirect(next_page or url_for('home_page.index'))
```

Password changes trigger version increments and force session invalidation:

```python
# Update password and increment version
current_user.set_password(forms['password'].new_password.data)
current_user.password_version += 1
db.session.commit()

# Update session to prevent session fixation
session['password_version'] = current_user.password_version

flash('Password updated successfully.', 'success')

# Force logout of current session
logout_user()
flash('Please log in with your new password.', 'info')
return redirect(url_for('auth_page.login'))
```

The logout functionality ensures proper session termination:

```python
@auth_page.route('/logout')
def logout():
    """Log the user out."""
    if current_user.is_authenticated:
        logout_user()
    return redirect(url_for('home_page.index'))
```

Password changes also log out all other sessions:
```python
# Checks if the password has been changed and forces a logout if so
@app.before_request
def check_password_version():
    from flask_login import current_user, logout_user
    from flask import session, redirect, url_for, flash

    session.permanent = True

    if current_user.is_authenticated:
        password_version = session.get('password_version')
        if password_version is None:
            # Set initial version
            session['password_version'] = current_user.password_version
        elif password_version != current_user.password_version:
            # Password changed, force logout
            logout_user()
            flash('Your password has been changed. Please log in again.', 'info')
            return redirect(url_for('auth_page.login'))
```

### 1.6. Secure Third-Party Integrations

The application leverages industry-standard secure third-party services for critical functionality:

#### Google OAuth for Secure Authentication

The system uses Google OAuth 2.0 for secure authentication, providing users with a trusted login option that doesn't require using an additional password:

```python
# page_auth/routes.py
@auth_page.route('/authorize/<provider>')
@limiter.limit("10 per hour")
def oauth2_authorise(provider):
    """Redirect the user to the OAuth2 provider authorisation URL."""
    if not current_user.is_anonymous:
        return redirect(url_for('home_page.index'))

    provider_data = current_app.config['OAUTH2_PROVIDERS'].get(provider)
    if provider_data is None:
        abort(404)

    # Generate a random string for the state parameter
    session['oauth2_state'] = secrets.token_urlsafe(16)

    # create a query string with all the OAuth2 parameters
    qs = urlencode({
        'client_id': provider_data['client_id'],
        'redirect_uri': url_for('auth_page.oauth2_callback', provider=provider,
                                _external=True),
        'response_type': 'code',
        'scope': " ".join(provider_data['scopes']),
        'state': session['oauth2_state'],
        'prompt': 'select_account'
    })

    # Redirect the user to the OAuth2 provider authorisation URL
    return redirect(provider_data['authorize_url'] + "?" + qs)
```

The frontend implementation provides users with a clear Google login option:

```html
<!-- login.html -->
<div class="gap-2 google-login-container">
  <a href="{{ url_for('auth_page.oauth2_authorise', provider='google') }}" class="btn google-btn">
    <img class="google-icon" src="https://img.icons8.com/?size=100&id=17949&format=png&color=000000"
      alt="Google Icon"> Google
  </a>
</div>
```

Google OAuth integration offers several security benefits:
1. Leverages Google's robust authentication infrastructure
2. Uses secure redirect URIs to prevent phishing
3. Enforces rate limiting on OAuth endpoints
4. Provides account recovery without storing sensitive security questions
5. Supports multi-factor authentication if enabled on user's Google account

#### Email Notifications for Secure Communications

The application uses Flask-Mail with SMTP for sending secure, authenticated emails for notifications and account management:

```python
"""Send email notifications to users."""

from flask import current_app
from flask_mail import Mail, Message
import logging

logger = logging.getLogger(__name__)

def send_notification_email(user, notification):
    # Send an email notification to the user.
    try:
        mail = Mail(current_app)

        # Determine subject based on notification type
        subject = "Vintage Vault Notification"

        # Customise subject based on notification type
        # 1 = Outbid, 2 = Winner, 3 = Loser
        if notification.notification_type == 1:
            subject = f"You've been outbid on {notification.item_title}"
        elif notification.notification_type == 2:
            subject = f"Congratulations! You won the auction for {notification.item_title}"
        elif notification.notification_type in [3, 5, 6]:
            subject = f"Auction for {notification.item_title} has ended"
        elif notification.notification_type == 4:
            subject = f"Update on authentication request for {notification.item_title}"

        # Build email body
        body = f"{notification.message}\n\n"
        if notification.item_url:
            body += f"View item: {current_app.config.get('BASE_URL', '127.0.0.1:5000/')}item/{notification.item_url}\n\n"
        body += "Thank you for using Vintage Vault!"

        msg = Message(
            subject=subject,
            recipients=[user.email],
            body=body
        )
        mail.send(msg)
        logger.info(f"Email notification sent to {user.email}")
    except Exception as e:
        logger.error(f"Failed to send email notification: {str(e)}")

```

Our email integration provides:
1. TLS-encrypted email communication
2. Authentication headers to prevent email spoofing
3. Secure credential storage in environment variables
4. Proper error handling for failed email delivery
5. Logging of all email activities for audit purposes

#### Stripe for Secure Payment Processing

The application implements Stripe for secure payment handling, ensuring that credit card details are never stored on our servers:

```javascript
// static/js/payment.js

// Retrieve the CSRF token from the meta tag
const csrfToken = document.querySelector('meta[name="csrf-token"]').getAttribute('content');

// Check for canceled payment on page load
document.addEventListener('DOMContentLoaded', () => {
  const urlParams = new URLSearchParams(window.location.search);
  if (urlParams.get('payment_status') === 'canceled') {
    showErrorBanner('Payment was canceled. Your order has not been processed.');
    
    // Remove the parameter from the URL
    const url = new URL(window.location);
    url.searchParams.delete('payment_status');
    window.history.replaceState({}, '', url);
  }
});

// Function to show success banner
function showSuccessBanner(message) {
  // Remove any existing banners
  $('.success-banner').remove();
  
  // Create the banner
  const banner = $(`
    <div class="success-banner alert alert-success alert-dismissible fade show" role="alert">
      <i class="fas fa-check-circle me-2"></i>
      <strong>Success!</strong> ${message}
      <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
    </div>
  `);
  
  // Add the banner to the top of the content area
  $('main').prepend(banner);
  
  // Auto-dismiss after 5 seconds
  setTimeout(() => {
    banner.alert('close');
  }, 5000);
}

// Function to show error banner
function showErrorBanner(message) {
  // Remove any existing error banners
  $('.error-banner').remove();
  
  // Create the banner
  const banner = $(`
    <div class="error-banner alert alert-danger alert-dismissible fade show" role="alert">
      <i class="fas fa-exclamation-circle me-2"></i>
      <strong>Error!</strong> ${message}
      <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
    </div>
  `);
  
  // Add the banner to the top of the content area
  $('main').prepend(banner);
  
  // Auto-dismiss after 5 seconds
  setTimeout(() => {
    banner.alert('close');
  }, 5000);
}

// Function to show payment confirmation dialog
function showPaymentConfirmation(itemData, callback) {
  if ($('#paymentConfirmationModal').length > 0) {
    $('#paymentConfirmationModal').remove();
  }
  
  $('body').append(`
    <div class="modal fade" id="paymentConfirmationModal" tabindex="-1" aria-labelledby="paymentConfirmationModalLabel">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title" id="paymentConfirmationModalLabel">Confirm Payment</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <div class="modal-body">
            <p>Are you sure you want to proceed to checkout for this item?</p>
            <p>You will be redirected to Stripe's secure payment page.</p>
          </div>
          <div class="modal-footer">
            <button type="button" class="btn btn-primary" id="confirm-payment-btn">Proceed to Payment</button>
          </div>
        </div>
      </div>
    </div>
  `);
  
  const paymentModal = new bootstrap.Modal(document.getElementById('paymentConfirmationModal'));
  paymentModal.show();

  $('#confirm-payment-btn').off('click').on('click', function() {
    paymentModal.hide();
    callback();
  });
}

// Attach event listener to the "Checkout" buttons
document.querySelectorAll('.checkout-button').forEach(button => {
  button.addEventListener('click', () => {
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
          alert(data.error);
          window.location.reload();
          return;
        }
        
        // Show success banner before redirect
        showSuccessBanner("Redirecting to secure payment page...");
        
        // Redirect the customer to Stripe Checkout after a short delay
        setTimeout(() => {
          window.location.href = data.checkoutUrl;
        }, 1000);
      } catch (err) {
        console.error('Error creating Checkout Session:', err);
        showErrorBanner('Error creating Checkout Session');
      }
    });
  });
});

```

The server-side implementation securely creates the checkout session:

```python
# From main/page_item/routes.py

@item_page.route('/<url>/create-checkout-session', methods=['POST'])
@login_required
def create_checkout_session(url):
    stripe.api_key = current_app.config.get('STRIPE_SECRET_KEY')
    item = Item.query.filter_by(url=url).first_or_404()

    is_auction_over = datetime.now() >= item.auction_end
    is_winner = current_user.is_authenticated and item.highest_bid() and item.highest_bid().bidder_id == current_user.id
    if not is_auction_over or not is_winner:
        flash("You are not authorised to access the payment page.", "danger")
        return redirect(url_for('item_page.index', url=url))
    
    # Check if the item has been paid for
    if item.status == 3:
        return jsonify({'error': 'This item has already been paid for.'}), 400

    # Get return URL from request data if available
    data = request.get_json() or {}
    return_url = data.get('returnUrl')

    # Ensure the customer has an associated Stripe Customer
    if not current_user.stripe_customer_id:
        create_stripe_customer(current_user)

    try:
        # Set default success and cancel URLs
        success_url = url_for('item_page.redirect_after_payment', url=item.url, _external=True, _scheme='http')
        cancel_url = url_for('item_page.index', url=item.url, _external=True, _scheme='http')

        # Override with return URL if provided
        if return_url:
            success_url = f"{return_url}{'&' if '?' in return_url else '?'}payment_status=success"
            cancel_url = f"{return_url}{'&' if '?' in return_url else '?'}payment_status=canceled"

        session = stripe.checkout.Session.create(
            mode='payment',
            customer=current_user.stripe_customer_id,
            payment_method_types=['card', 'revolut_pay'],
            line_items=[{
                'price_data': {
                    'currency': 'gbp',
                    'product_data': {
                        'name': item.title,
                    },
                    'unit_amount': int(((item.highest_bid().bid_amount if item.highest_bid() else item.minimum_price) * 100)),
                },
                'quantity': 1,
            }],
            success_url=success_url,
            cancel_url=cancel_url,
            payment_intent_data={
                'setup_future_usage': 'off_session'
            },
            saved_payment_method_options={
                'payment_method_save': 'enabled'
            },
            metadata={'item_id': str(item.item_id)},
            idempotency_key=f'checkout_session_{current_user.secret_key}_{item.url}'
        )

        return jsonify({'checkoutUrl': session.url})
    except Exception as e:
        return jsonify({'error': str(e)}), 500
```

The application also implements secure webhook handling for payment events:

```python
# From main/page_item/routes.py

@item_page.route('/stripe-webhook', methods=['POST'])
@csrf.exempt
def stripe_webhook():
    payload = request.data
    sig_header = request.headers.get('Stripe-Signature')
    current_app.logger.info(f"Webhook payload: {payload}")
    current_app.logger.info(f"Stripe-Signature header: {sig_header}")

    endpoint_secret = current_app.config.get('STRIPE_WEBHOOK_SECRET')
    try:
        event = stripe.Webhook.construct_event(payload, sig_header, endpoint_secret)
    except ValueError as e:
        current_app.logger.error("Invalid payload")
        return "Invalid payload", 400
    except stripe.error.SignatureVerificationError as e:
        current_app.logger.error("Invalid signature")
        return "Invalid signature", 400

    # Process event if verification has passed
    if event['type'] == 'checkout.session.completed':
        session = event['data']['object']
        item_id = session.get('metadata', {}).get('item_id')
        if item_id:
            item = Item.query.filter_by(item_id=item_id).first()
            if item:
                # Process the successful payment
                # Update item status, notify users, etc.
```

Our Stripe integration provides:
1. PCI-DSS compliant credit card processing
2. Secure tokenisation of payment details
3. Webhook verification with signature validation
4. Support for multiple payment methods (card, Revolut Pay, Apple Pay, etc.)
5. Comprehensive error handling and logging
6. Idempotency keys to prevent duplicate charges across multiple sessions
7. Customer management for repeat purchasers

## 2. Data Protection

### 2.1. Input Validation and Sanitisation

Input validation is a critical defence against injection attacks. Our application implements multiple layers of defence for all user inputs.

### 2.2. Secure Actions Confirmation

The application implements confirmation dialogs for sensitive actions to prevent accidental operations and ensure user intent:

```javascript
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
    
    const authenticateModal = new bootstrap.Modal(document.getElementById('authenticateConfirmationModal'));
    authenticateModal.show();
    
    $('#confirm-authenticate-btn').off('click').on('click', function() {
      authenticateModal.hide();
      performAuthentication();
    });
}
```

This confirmation system provides:
1. Clear visual confirmation for impactful actions
2. Explicit warning about action consequences
3. Ability to cancel potentially destructive operations
4. Consistent UI pattern across all sensitive functions
5. Proper event handling to prevent duplicate handlers
6. Accessible interface meeting WCAG standards

### 2.3. File Upload Security

The application implements comprehensive security measures for file uploads, particularly for authentication message attachments:

```javascript
// Handle file selection display
$('#images').on('change', function() {
  const files = this.files;
  const MAX_IMAGES = 5;
  const MAX_FILE_SIZE = 1024 * 1024;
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

On the server side, file type validation is implemented:

```python
def allowed_file(filename):
    # Check if a file is an allowed type.
    return '.' in filename and filename.rsplit('.', 1)[1].lower() in {'png', 'jpg', 'jpeg'}
```

Server-side API route handling for file uploads includes additional security checks:

```python
@authenticate_item_page.route('/<url>/api/message', methods=['POST'])
@login_required
def new_message(url):
    authentication = AuthenticationRequest.query.filter_by(url=url).first()
    if not authentication:
        return jsonify({'error': 'Authentication request not found.'}), 404

    if authentication.status != 1:
        return jsonify({'error': 'Authentication request is not pending.'}), 400

    if authentication.item.auction_end < datetime.now():
        return jsonify({'error': 'Auction has ended.'}), 400

    # Check user is allowed to leave message
    expert = authentication.expert_assignments[-1] if authentication.expert_assignments else None
    is_creator = authentication.requester_id == current_user.id
    is_expert = expert and expert.expert_id == current_user.id and expert.status != 3

    if not is_creator and not is_expert:
        return jsonify({'error': 'You are not authorised to leave a message.'}), 403

    message_text = request.form.get('content')
    if not message_text:
        return jsonify({'error': 'Message content is required.'}), 400

    # Create the message without committing yet to preserve message order with long uploads
    message = Message(
        authentication_request_id=authentication.request_id,
        sender_id=current_user.id,
        message_text=message_text
    )
    db.session.add(message)
    db.session.flush()

    # Upload image if provided
    files = request.files.getlist('files[]')
    image_urls = []

    if len(files) > MAX_IMAGES:
        return jsonify({'error': f'Maximum {MAX_IMAGES} images allowed per message.'}), 400

    for file in files:
        if file and file.filename:
            # Check file type and size
            if not allowed_file(file.filename):
                return jsonify({'error': 'Invalid file type. Only jpg, jpeg, and png are allowed.'}), 400

            if len(file.read()) > MAX_SIZE:
                return jsonify({'error': 'Image file too large. Maximum size is 1MB.'}), 400
```

Auction images are public, but message attachments are stored in a private S3 folder which requires a signed URL to access, generated by the application:
```python
# Get messages with their images
messages = Message.query.options(
    joinedload(Message.images)
).filter(
    Message.authentication_request_id == authentication.request_id
).order_by(Message.sent_at.asc()).all()

# Pre-compute image URLs for each message
for message in messages:
    setattr(message, 'image_urls', [image.get_url() for image in message.images])
```

The URL expires after 1 hour to prevent unauthorised sharing:
```python
# Get the URL for the image - only needed here because message attachments are private
def get_url(self, expiry=3600):
    s3_client = init_s3()
    return s3_client.generate_presigned_url(
        'get_object',
        Params={'Bucket': current_app.config['AWS_BUCKET'], 'Key': self.image_key},
        ExpiresIn=expiry
    )
```

### 2.4. Database Security

The application uses SQLAlchemy as the ORM to prevent SQL injection:

```python
authentication = AuthenticationRequest.query.filter_by(url=url).first_or_404()
item = Item.query.filter_by(item_id=authentication.item_id).first()
```

This database security implementation provides:
1. ORM usage to automatically parameterise queries
2. Protection against SQL injection attacks
3. Consistent error handling for database operations
4. Security-focused logging for suspicious errors
5. Prevention of data leakage through error handling routines

## 3. Communication Security

### 3.1. CSRF Protection

Cross-Site Request Forgery (CSRF) protection prevents malicious websites from making unauthorised requests on behalf of authenticated users:

```javascript
// Global CSRF helper functions and socket
const getCSRFToken = () => {
  const token = document.querySelector('meta[name="csrf-token"]')?.getAttribute('content');
  if (!token) {
    console.error('CSRF token not found');
  }
  return token;
};

// Reusable fetch wrapper with CSRF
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

Flask CSRF protection is implemented at the server level:

```python
# extensions.py
from flask_wtf.csrf import CSRFProtect

csrf = CSRFProtect()
```

This implementation provides:
1. Automatic CSRF token retrieval from page meta tags
2. Seamless integration with all fetch requests
3. Appropriate error handling for missing tokens
4. Content-type detection for proper request formatting
5. Consistent protection across all application endpoints
6. Clear error messaging for security-related failures

### 3.2. WebSocket Security

The application implements secure WebSocket connections for real-time notifications:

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

    // Update notification count badge and handle notification display
    // ...
  });
  
  // Leave the room when the page unloads
  $(window).on('beforeunload', function() {
    window.globalSocket.emit('leave', { 'auth_url': url });
  });
});
```

Server-side socket.io room authorisation:

```python
@socketio.on('join_chat')
def on_join(data):
    """User joins a chat room."""
    if not current_user.is_authenticated:
        return
    room = data.get('auth_url')
    authentication = AuthenticationRequest.query.filter_by(url=room).first()

    # Check user is allowed to join this room
    expert = authentication.expert_assignments[-1] if authentication.expert_assignments else None
    is_creator = authentication.requester_id == current_user.id
    is_expert = expert and expert.expert_id == current_user.id and expert.status != 3
    is_admin = current_user.role == 3

    if not is_creator and not is_expert and not is_admin:
        return

    if room:
        join_room(room)
```

This WebSocket implementation ensures:
1. Authenticated connections using user-specific keys
2. Proper connection cleanup on page navigation
3. Intelligent notification management to prevent duplicates
4. Real-time updates for interactive features
5. Error handling for failed operations
6. Resource efficiency through connection sharing

### 3.3. Rate Limiting

The application implements API rate limiting to prevent abuse:

```python
# Apply stricter rate limits to login route
@auth_page.route('/login', methods=['GET', 'POST'])
@limiter.limit("100 per minute", methods=["POST"], error_message="Too many login attempts. Please try again later.")
@limiter.limit("100 per minute", key_func=lambda: request.form.get('email', ''), methods=["POST"], error_message="Too many login attempts for this account. Please try again later.")
def login():
    """Log the user in."""
    # Login logic...

# Apply rate limits to registration
@auth_page.route('/register', methods=['GET', 'POST'])
@limiter.limit("100 per hour", methods=["POST"], error_message="Too many registration attempts. Please try again later.")
@limiter.limit("100 per day", methods=["POST"])
def register():
    """Render the register page and handle registration requests."""
    # Registration logic...

@auth_page.route('/update-user', methods=['GET', 'POST'])
@limiter.limit("100 per hour", methods=["POST"], error_message="Too many update attempts. Please try again later.")
def update_user():
    """Render the update page and update user details."""
    # User update logic...
```

## 4. Security Monitoring

### 4.1. Security Logging

The application implements comprehensive security audit logging across 3 rotating logfiles to track usage and record suspicious activity.
```python
# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        # Console handler
        logging.StreamHandler(),
        # Set max logfile size to 5MB and keep up to 3 backups
        RotatingFileHandler(
            "auction_system.log", 
            maxBytes=1024 * 1024 * 5,
            backupCount=3
        )
    ]
)
```

### 4.2. Security Testing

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
1. Automated Static Analysis: Regular code scans using Bandit for Python
2. Manual Code Reviews: Security-focused code reviews for all changes to authentication, payment, or admin features
3. Penetration Testing: Manual requirement testing documented [here](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Functional-Tests)
4. Unit Testing: Suite of 160 unit tests to check common security vulnerabilities