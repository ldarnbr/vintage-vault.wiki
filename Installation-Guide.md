A version of the application is available [here](https://vintage-vault-aesv.onrender.com/). To run the project locally, follow the steps below.

## Running the application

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