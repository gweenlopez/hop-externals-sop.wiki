# 🏆 How to Use Autocrat to Send Certificates

## 🎯 Purpose
To automatically generate and send certificates via email after form submission.

## 📋 Tools Needed
- Google Forms (feedback or attendance)
- Google Sheets (linked to form)
- Google Doc (certificate template)
- Autocrat Add-on

## 🛠 Setup Steps

1. **Create a Google Form**
- Collect Email + Name + Event
- Link it to a Sheet

2. **Prepare Certificate Template (Google Doc)**  
Use merge tags:
Certificate of Participation
Awarded to: {{Name}}
For attending: {{Event}}

markdown
Copy
Edit

3. **Open Google Sheet → Extensions → Autocrat**
- Create new merge job
- Link to your certificate template
- Map `{{Name}}` to Sheet column
- Choose PDF output
- Set to email as attachment
- Trigger: **on form submit**

✅ Done! Every form responder gets a certificate instantly.