A version of the application is available [here](https://vintage-vault-aesv.onrender.com/). To run the project locally, follow the steps below.

## Table of Contents
1. [Setting up your environment variables](#1-Setting-up-your-environment-variables)
2. [Running the application](#2-running-the-application)
3. [Running tests](#3-running-tests)

## 1. Setting up your environment variables

1. Clone the repository:
```bash
git clone https://github.com/COMP2913-24-25/comp2913-team17.git
```

2. Insert an environment variable file named `.env` in the project root directory.
   This should be in the following format:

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

3. Fill in the key values...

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
4. Set Up Stripe

To accommodate payments, you will need to install Stripe CLI, instructions can be found [here](https://docs.stripe.com/stripe-cli). Once you have set up Stripe CLI and populated the `.env` file with your Stripe API keys, you will need to run the following command in a separate terminal window to forward Stripe events to your local server:

```bash
stripe listen --forward-to http://127.0.0.1:5000/item/stripe-webhook
```

5. Access the application:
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