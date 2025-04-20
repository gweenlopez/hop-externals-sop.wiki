# 💌 How to Use Mail Merge

## 🎯 Purpose
To send personalized bulk emails using Gmail + Google Sheets + Mail Merge.

## 📋 What You Need
- Google Sheet with recipient info (Name, Email, Org, etc.)
- Google Docs email template
- "Mail Merge with Gmail" add-on

## 🛠 Setup Steps

1. Prepare your **Google Sheet**:

Name	Email	Org
Juan	juan@example.com	Partner A
markdown
Copy
Edit

2. Write a **Google Doc** template with placeholders:
Subject: Thank you, <<Name>>

Hi <<Name>>,
We appreciate your participation in <<Event>>.

markdown
Copy
Edit

3. Go to **Extensions → Mail Merge with Gmail**
- Link the Sheet
- Select sender
- Choose template
- Click **Send Merge Emails**

✅ Send a test email first before mass sending.
