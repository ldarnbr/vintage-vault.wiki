This document provides comprehensive information about the external APIs integrated into the Vintage Vault application, detailing how each API is utilised, why it was selected, implementation details, and configuration requirements.

## Table of Contents
1. [Google OAuth](#1-google-oauth)
2. [Gmail with Flask-Mail](#2-gmail-with-flask-mail)
3. [Amazon S3](#3-amazon-s3)
4. [Stripe Payment Gateway](#4-stripe-payment-gateway)
5. [API Integration Best Practices](#5-api-integration-best-practices)

## 1. Google OAuth

### Purpose and Usage
Google OAuth is implemented to provide users with a secure and convenient sign-in option, allowing users to authenticate using their existing Google accounts.

### Implementation Details
- The application uses the OAuth 2.0 protocol to authenticate users via Google.
- When a user selects "Google," they are redirected to Google's authentication page.
- After successful authentication, the user is redirected back to our application with an authorisation code.
- This code is exchanged for access tokens that allow the application to verify the user's identity.
- The callback URL is configured as `http://127.0.0.1:5000/callback/google` for local development.

### Why Google OAuth?
- **Security**: Offloads secure credential management to Google.
- **Convenience**: Simplifies the login process for users.
- **Reliability**: Google's authentication services have high uptime and are regularly updated with security improvements.
- **Trust**: Users are likely to feel confident about authenticating with a known service provider.

### Configuration Requirements
- Google Client ID and Client Secret obtained from the Google Cloud Console.
- Properly configured redirect URIs in both the Google Cloud Console and application.

## 2. Gmail with Flask-Mail

### Purpose and Usage
Email functionality is for auction notifications is one of the project's requirements. The application uses Gmail's SMTP services via Flask-Mail to handle these communications.

### Implementation Details
- Flask-Mail extension is used to send emails programmatically.
- Emails are sent using Gmail's SMTP server.
- App passwords are used for secure authentication rather than primary account passwords.
- Different subject lines are used for different types of emails.

### Why Gmail with Flask-Mail?
- **Reliability**: Gmail provides reliable email delivery.
- **Quotas**: Sufficient free limits for development and testing purposes.
- **Integration**: Flask-Mail offers straightforward integration with Flask applications.

### Configuration Requirements
- Gmail account with 2-Step Verification enabled.
- App password generated specifically for the application.
- Proper SMTP configuration in Flask-Mail.

## 3. Amazon S3

### Purpose and Usage
Amazon S3 is used for storing and serving public auction item images as well as private message attachments.

### Implementation Details
- Two primary folders are configured with different access permissions:
  - `auction_items`: Publicly readable to display product images to all users.
  - `message_attachments`: Restricted access, only accessible by authenticated users with a signed URL.
- Custom bucket policies control access permissions.
- CORS is configured to allow requests from the application domain.
- Boto3 is used to interact with the S3 bucket within the application.

### Why Amazon S3?
- **Scalability**: Handles growing storage needs without infrastructure changes.
- **Reliability**: 99.999999999% durability and high availability.
- **Cost-Efficiency**: Free for the purpose of this project.
- **Security**: Granular access controls and encryption capabilities.
- **Performance**: Global CDN capabilities for fast content delivery.
- **Deployable**: Easy to configure for production as well as local development.

### Configuration Requirements
- AWS Access Key and Secret Key from an IAM user with S3 permissions.
- Properly configured bucket with appropriate folder structure.
- Bucket policies to manage public/private access.
- CORS configuration to allow requests from application domains.

## 4. Stripe Payment Gateway

### Purpose and Usage
Stripe is integrated to manage secure payment processing for auction transactions. It handles payment collection, processing, and card saving.

### Implementation Details
- The application uses Stripe's API to create payment sessions for completed auctions.
- Webhook integration allows real-time tracking of payment status changes.
- Stripe CLI is used during development to forward webhook events to the local environment with the endpoint configured at `/item/stripe-webhook`.

### Why Stripe?
- **Developer Experience**: Well-documented API.
- **Security**: PCI-compliant solution that minimises exposure to sensitive payment data.
- **Testing Environment**: Robust sandbox environment for testing payment flows.
- **Deployable**: Easy to configure for production with a standard webhook endpoint as well as local development with the Stripe CLI.

### Configuration Requirements
- Stripe publishable and secret keys from the Stripe dashboard.
- Webhook signing secret for secure event validation.
- Stripe CLI for local development to forward webhook events.


## 5. API Integration Best Practices

When working with these external APIs in the Vintage Vault application:
- We use environment variables to store API keys.
- We use dedicated test accounts when developing with each service.
- We implement proper error handling for all API interactions.