A deployed version of the application is available [here](https://vintage-vault-aesv.onrender.com/). To run the project locally, follow the steps below.

## Table of Contents
- [1. Setting up your environment variables](#1-setting-up-your-environment-variables)
- [2. Running the application](#2-running-the-application)
- [3. Running tests](#3-running-tests)

## 1. Setting up your environment variables

1. Clone the repository:
  ```bash
  git clone https://github.com/COMP2913-24-25/comp2913-team17.git
  ```

2. Create an environment variable file named `.env` in the project root directory with the following keys:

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

3a. **Obtaining a SECRET_KEY:**
  * Generate a random string (recommended 32+ characters)
  * Example: `SECRET_KEY=5eccdfdc89747f5a0d5f4ff57ea7abc4`
  * You can generate one with Python as follows:
    ```python
    import secrets

    # Generates a 32-character hexadecimal string
    print(secrets.token_hex(16))
    ```

3b. **Obtaining Google OAuth Credentials:**
  * Visit the [Google Cloud Console](https://console.cloud.google.com/)
  * Create a new project or select an existing one
  * Navigate to "APIs and services" > "Credentials"
  * Click "Create Credentials" > "OAuth client ID"
  * Select "Web application" as the application type
  * Add `http://http://127.0.0.1:5000/callback/google` as an authorised redirect URI
  * Click "Create" and copy the Client ID and Client Secret to the `GOGGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` sections of your `.env` respectively
  * Example:
    ```bash
    GOOGLE_CLIENT_ID=123456789012-abc123def456.apps.googleusercontent.com
    GOOGLE_CLIENT_SECRET=GOCSPX-abc123def456ghi789
    ```

3c. **Obtaining AWS Credentials:**
  * Create an [AWS account](https://aws.amazon.com/) if you don't already have one
  * Navigate to the [IAM service](https://us-east-1.console.aws.amazon.com/iam/home) 
  * Click on "Users" in the left sidebar and then "Create user"
  * Click on "Attach policies directly" and attach the "AmazonS3FullAccess" policy to the user
  * Click on the user and select "Create access key" > "Local code" and add a description
  * Copy the Access key and Secret access key to the `AWS_ACCESS_KEY` and `AWS_SECRET_KEY` sections of your `.env` respectively
  * Note down the ARN for this user for use later
  * Go to the [S3 service console](https://s3.console.aws.amazon.com/s3/home)
  * Click "Create bucket" and follow the setup wizard
  * Name your bucket and note the region and copy both to the `AWS_BUCKET` and `AWS_REGION` sections of your `.env` respectively
  * Create 2 folders in your bucket: `auction_items` which is publicly readable and `message_attachments` which is only accessible by the user you created earlier
  * Modify your bucket permissions by clicking "Permissions" and setting a bucket policy similar to below:
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "AllowPublicRead",
          "Effect": "Allow",
          "Principal": {
            "AWS": "*"
          },
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::your-bucket-name/auction_items/*"
        },
        {
          "Sid": "DenyPublicAccessToMessageAttachments",
          "Effect": "Deny",
          "Principal": "*",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::your-bucket-name/message_attachments/*",
          "Condition": {
            "StringNotEquals": {
              "aws:PrincipalArn": "arn:aws:iam::your-account-id:user/your-user-name"
            }
          }
        },
        {
          "Sid": "AllowSpecificUserAccess",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::your-account-id:user/your-user-name"
          },
          "Action": [
            "s3:GetObject",
            "s3:PutObject",
            "s3:PutObjectAcl"
          ],
          "Resource": [
            "arn:aws:s3:::your-bucket-name/auction_items/*",
            "arn:aws:s3:::your-bucket-name/message_attachments/*"
          ]
        }
      ]
    }
    ```
  * In the same tab, set CORS permissions similar to below:
    ```json
    [
      {
        "AllowedHeaders": [
          "*"
        ],
        "AllowedMethods": [
          "GET",
          "POST",
          "PUT"
        ],
        "AllowedOrigins": [
          "http://127.0.0.1:5000",
          "http://localhost:5000"
        ],
        "ExposeHeaders": [],
        "MaxAgeSeconds": 3000
      }
    ]
    ```
  * Example:
    ```bash
    AWS_ACCESS_KEY=AKIA4SYAMXGDEOXWHKGO
    AWS_SECRET_KEY=xRVnm0sTqAvKdApiPn221p0KaEIl23nLkUBMCQ/k
    AWS_BUCKET=your-bucket-name
    AWS_REGION=eu-west-2
    ```

3d. **Obtaining Email Credentials (Gmail):**
  * Create a [Gmail account](https://mail.google.com/) if you don't already have one
  * Go to your [Google Account](https://myaccount.google.com/)
  * Select "Security"
  * Under "How you sign in to Google" select "2-Step Verification" (must be enabled)
  * At the bottom of the page, select "App passwords"
  * Create a new app password and give it an appropriate name
  * Note down the app password and insert your email address and this app password as `EMAIL_USER` and `EMAIL_PASSWORD` in your `.env` respectively
  * Example:
    ```bash
    EMAIL_USER=your-email@gmail.com
    EMAIL_PASSWORD='zhdv kirf pxzi nvqo'
    ```

3e. **Obtaining Stripe Credentials:**
  * Create a [Stripe account](https://dashboard.stripe.com/register) if you don't already have one and skip the setup
  * From the [testing dashboard](https://dashboard.stripe.com/test/dashboard), copy the Publishable key and Secret key to the `STRIPE_PUBLISHABLE_KEY` and `STRIPE_SECRET_KEY` sections of your `.env` respectively
  * Install the [Stripe CLI](https://stripe.com/docs/stripe-cli)
  * Run `stripe login` to authenticate
  * Run `stripe listen --forward-to http://127.0.0.1:5000/item/stripe-webhook`
  * The CLI will display a webhook signing secret, copy that to the `STRIPE_WEBHOOK_SECRET` section of your `.env`
  * Example:
    ```bash
    STRIPE_PUBLISHABLE_KEY=pk_test_51RIS1O4Q3vLTQgLs2XXKLrlbd4FH0qK6HebtnZ4cb6P3VMH95KG2d4W6ezC4D6OrDWx9LhsF51CpWAlxg0ujVh8r00NygphbJi
    STRIPE_SECRET_KEY=sk_test_51RIS1O4Q3vLTQgLsJRQROd4LIocDfaWvUwQ64WdPkDkrBQebY2TQWVVYINc1ACSfT2oGnnLbOBxMxhjmrUAXmZIj00Qr7lXUmJ
    STRIPE_WEBHOOK_SECRET=whsec_8a4567a754ef746352f54632cb7bd07be2b665d6f1c46bf10ba521f876ve6354
    ```

## 2. Running the application

1. Create your virtual environment in the project's root (optional but recommended):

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

By default, the application will use an existing SQLite database file named `database.db` in the main directory. If this file is empty or not present, the application will create a new database file populated with dummy data. To run the application with no initial data, use the following command:

```bash
# For Linux/MacOS
EMPTY_DB=1 flask run --debug

# For Windows Command Prompt
set EMPTY_DB=1 && flask run --debug

# For Windows PowerShell
$env:EMPTY_DB=1; flask run --debug
```
5. Run Stripe

Once you have set up [Stripe CLI](https://docs.stripe.com/stripe-cli) and populated the `.env` file with your Stripe API keys, you will need to run the following command in a separate terminal window to forward Stripe events to your local server each time you run the application:

```bash
stripe listen --forward-to http://127.0.0.1:5000/item/stripe-webhook
```

6. Access the application:
- Open the browser at: http://localhost:5000

## 3. Running tests

1. To run all 160 of the project's unit tests, activate your virtual environment and enter the following command in the root directory:

```bash
pytest
```

2. To run a specific test file located in the tests directory, activate your virtual environment and enter the following command in the root directory:
```bash
# Run a specific test file
pytest tests/test_feature.py

# Example
pytest tests/test_auth.py
```