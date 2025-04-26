A version of the application is available [here](https://vintage-vault-aesv.onrender.com/). To run the project locally, follow the steps below.

## Table of Contents
1. [Setting up your environment variables](#1-Setting-up-your-environment-variables)
2. [Running the application](#2-running-the-application)

### 1. Setting up your environment variables

PLACEHOLDER

### 2. Running the application

1. Insert an environment variable file named `.env` in the project root directory.
   This should be in the following format with the key values filled in:

```bash
SECRET_KEY=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
AWS_ACCESS_KEY=
AWS_SECRET_KEY=
AWS_BUCKET=
AWS_REGION=
EMAIL_USER=
EMAIL_PASSWORD=
STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```

2. Create your virtual environment (optional but recommended):

```bash
python3 -m venv myenv
```

3. Activate your virtual environment (optional but recommended):
```bash
# For Linux/MacOS
source myenv/bin/activate

# For Windows Command Prompt
myenv\Scripts\activate

# For Windows PowerShell
.\myenv\Scripts\Activate.ps1
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. Run the Flask application in development mode:
```bash
flask run --debug
```

By default, the application will use an existing SQLite database file named `database.db` in the main directory. If this file is not present, the application will create a new database file populated with dummy data. To run the application with no initial data, use the following command:

```bash
# For Linux/MacOS
EMPTY_DB=1 flask run --debug

# For Windows Command Prompt
set EMPTY_DB=1 && flask run --debug

# For Windows PowerShell
$env:EMPTY_DB=1; flask run --debug
```
6. Set Up Stripe

To accomodate payments, you will need to install Stripe CLI, instructions can be found [here](https://docs.stripe.com/stripe-cli). Once you have set up Stripe CLI and populated the `.env` file with your Stripe API keys, you will need to run the following command in a separate terminal window to forward Stripe events to your local server:

```bash
stripe listen --forward-to http://127.0.0.1:5000/item/stripe-webhook
```

7. Access the application:
- Open the browser at: http://localhost:5000

## Running tests

Running the following commands in the project's root under the virtual environment will allow you to run the project's unit tests:

1. Run all tests
```bash
pytest
```

2. Run a specific test file
```bash
pytest tests/test_feature.py
```

## Installation

### Environment Variables Setup

1. Clone the repository:
```bash
git clone https://github.com/COMP2913-24-25/comp2913-team17.git
```

2. Insert an environment variable file named `.env` in the project root directory.
   This should be in the following format with the key values filled in:

```bash
SECRET_KEY=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
AWS_ACCESS_KEY=
AWS_SECRET_KEY=
AWS_BUCKET=
AWS_REGION=
EMAIL_USER=
EMAIL_PASSWORD=
STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```
#### Obtaining these keys:

##### Secret Key
- Generate a random string (recommended 32+ characters)
- Example: `SECRET_KEY=9405b2827a3add7a87d39911b1b3660a`
- You can generate one with Python as follows:
```python
import secrets
print(secrets.token_hex(16))
```

##### Google OAuth Credentials
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Navigate to "APIs & Services" > "Credentials"
4. Click "Create Credentials" > "OAuth client ID"
5. Select "Web application" as the application type
6. Add http://127.0.0.1:5000/callback/google as an authorised redirect URI
7. Click "Create" and note down the Client ID and Client Secret
  - Example: `GOOGLE_CLIENT_ID=123456789012-abc123def456.apps.googleusercontent.com`
  - Example: `GOOGLE_CLIENT_SECRET=GOCSPX-abc123def456ghi789`

##### AWS Credentials
Sign in to the AWS Management Console
Go to "IAM" > "Users" > "Add user"
Create a user with programmatic access
Attach policies for S3 access
Note down the Access Key ID and Secret Access Key

Example: AWS_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
Example: AWS_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY


For AWS_BUCKET, create an S3 bucket and enter its name

Example: AWS_BUCKET=my-application-files


For AWS_REGION, enter your preferred region

Example: AWS_REGION=us-east-1



Email Credentials (Gmail)

Use your Gmail address for EMAIL_USER

Example: EMAIL_USER=your.email@gmail.com


For EMAIL_PASSWORD, create an App Password:

Go to Google Account Security
Enable 2-Step Verification if not already enabled
Go to "App passwords" (under "Signing in to Google")
Select "Mail" and your device, then click "Generate"
Use the 16-character generated password
Example: EMAIL_PASSWORD=abcdefghijklmnop



Stripe API Keys

Sign up or log in to Stripe Dashboard
Go to "Developers" > "API keys"
Get your Publishable Key and Secret Key

Example: STRIPE_PUBLISHABLE_KEY=pk_test_51ABC123DEF456GHI789JKL
Example: STRIPE_SECRET_KEY=sk_test_51ABC123DEF456GHI789JKL


For the Webhook Secret:

Go to "Developers" > "Webhooks"
Click "Add endpoint"
Enter your endpoint URL (e.g., http://localhost:5000/item/stripe-webhook)
Select events to listen to (typically payment_intent.succeeded, checkout.session.completed)
After creating, reveal and copy the Signing Secret
Example: STRIPE_WEBHOOK_SECRET=whsec_1ABC123DEF456GHI789JKL

### Application Setup

1. Create your virtual environment (optional but recommended):

```bash
python3 -m venv myenv
```

2. Activate your virtual environment (optional but recommended):
```bash
# For Linux/MacOS
source myenv/bin/activate

# For Windows Command Prompt
myenv\Scripts\activate

# For Windows PowerShell
.\myenv\Scripts\Activate.ps1
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the Flask application in development mode:
```bash
flask run --debug
```

By default, the application will use an existing SQLite database file named `database.db` in the main directory. If this file is not present, the application will create a new database file populated with dummy data. To run the application with no initial data, use the following command:

```bash
# For Linux/MacOS
EMPTY_DB=1 flask run --debug

# For Windows Command Prompt
set EMPTY_DB=1 && flask run --debug

# For Windows PowerShell
$env:EMPTY_DB=1; flask run --debug
```
5. Set Up Stripe

To accomodate payments, you will need to install Stripe CLI, instructions can be found [here](https://docs.stripe.com/stripe-cli). Once you have set up Stripe CLI and populated the `.env` file with your Stripe API keys, you will need to run the following command in a separate terminal window to forward Stripe events to your local server:

```bash
stripe listen --forward-to http://127.0.0.1:5000/item/stripe-webhook
```

7. Access the application:
- Open the browser at: http://localhost:5000