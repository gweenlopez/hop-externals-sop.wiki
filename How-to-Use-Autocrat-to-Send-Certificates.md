# 🧾 How to Use Autocrat to Send Certificates

This guide explains how to use **Autocrat**, a Google Sheets add-on, to automate the generation and email distribution of certificates.

## 🔧 Tools Needed
- Google Sheets
- Google Docs (Certificate template)
- Autocrat Add-on

## 📄 Step-by-Step Guide

1. **Prepare Your Data**
   - In a Google Sheet, list the recipients’ names, emails, and other certificate fields.

2. **Create a Certificate Template**
   - Use Google Docs and add merge tags like `{{Name}}`, `{{Event}}`, etc.

3. **Install Autocrat**
   - In Google Sheets, go to `Extensions > Add-ons > Get Add-ons`, search for "Autocrat", and install it.

4. **Set Up Autocrat Job**
   - Open Autocrat from `Extensions > Autocrat > Launch`.
   - Click `New Job`, name your job.
   - Link your template and map tags to sheet columns.
   - Set file type (PDF is standard).
   - Set merge condition (optional).
   - Enable email sending and customize the subject & body.

5. **Run the Job**
   - Click "Run" to generate and email certificates.

## 📹 Sample Tutorial
[Watch this video](https://www.youtube.com/watch?v=ZyDUdkUENzE)
