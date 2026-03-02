# EmailSenderBot

This repository contains a simple Python script for sending automated emails with attachments. It reads a recipient list from a CSV file and sends personalized messages using Gmail's SMTP server (or any compatible SMTP service).


## Features

- Loads recipients from a CSV file (supports custom columns for personalization)
- Custom subject and body templates using Python `str.format`
- Attach one or more files to each message
- Retry logic with configurable attempts and delay
- Detailed logging to `send_email.log`
- Credentials are stored securely using environment variables (see below)


## Getting started

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/SyntecXHub_EmailSenderBot.git
   cd SyntecXHub_EmailSenderBot/EmailSenderBot
   ```

2. **Set up a Python environment**

   ```bash
   python -m venv venv
   venv\\Scripts\\activate   # Windows
   pip install --upgrade pip
   ```

3. **Prepare the recipients CSV**

   Create a file named `recipients.csv` with headers such as:

   ```csv
   name,email
   Alice,alice@example.com
   Bob,bob@example.com
   ```

   You can add more columns and reference them in the templates (e.g. `{department}`).

4. **Configure environment variables**

   At minimum you need to supply your sender address and password. The password should be a Gmail App Password if you use a Gmail account (regular passwords are *not* allowed with "less secure apps").

   ```powershell
   setx SENDER_EMAIL "your@gmail.com"
   setx SMTP_PASSWORD "your_app_password"
   # optionally:
   setx RECIPIENTS_CSV "recipients.csv"
   setx SUBJECT_TEMPLATE "Monthly report for {name}"
   setx BODY_TEMPLATE "Hello {name},\\n\\nPlease find the attached report.\\n\\nRegards,\\nTeam"
   setx ATTACHMENTS "report.pdf,summary.xlsx"
   ```

   > **Security tip:** do not commit your credentials to version control. Use environment variables or a secrets manager.

5. **Run the script**

   ```bash
   python email_sender.py
   ```

   Logs will be written to `send_email.log` and you will see entries for each recipient with either `OK` or `FAIL`.


## Gmail SMTP (App Password)

To securely send email from a Gmail address, do the following:

1. Enable **2-Step Verification** on your Google account.
2. Go to [Google Account > Security > App passwords](https://myaccount.google.com/apppasswords).
3. Select "Mail" as the app and "Other" (give it a name like "EmailSenderBot").
4. Copy the 16‑character password and set it in the `SMTP_PASSWORD` environment variable.

This avoids embedding your real account password in scripts and ensures compatibility with Gmail's SMTP server.

## Customization

- `SMTP_SERVER` and `SMTP_PORT` can be changed via environment variables.
- Use your own templates and attachments by setting the appropriate environment variables.
- Extend `email_sender.py` with HTML bodies, MIME types, or more advanced personalization as needed.


## License

MIT