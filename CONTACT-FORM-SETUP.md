# Raymark Digital — contact form delivery

The website is a static HTML/CSS/JavaScript site. Enquiry delivery is handled by FormSubmit and sent to **contact.raymarkdigital@gmail.com**. A static website cannot send email directly without an email delivery provider.

## Required one-time activation

FormSubmit will not deliver messages to a new recipient until the recipient confirms the address.

1. Upload the complete website ZIP contents to your live domain. Do not test by opening the HTML file from your computer.
2. Submit one test enquiry on https://raymarkdigital.com/contact.html.
3. Open **contact.raymarkdigital@gmail.com** and check Inbox, Spam and Promotions for an activation email from FormSubmit.
4. Click **Activate Form** in that email.
5. Submit another test enquiry. Confirm that a message titled **New website enquiry: [name]** arrives.

Until this activation is completed, submissions will not be delivered to the inbox. The form only displays its success message when FormSubmit confirms acceptance; failures show an error and a mailto fallback.

## Enquiry details sent

Customer name, business email (as reply-to), phone number, company, selected service, project details, submission date/time (IST), and the page URL.

## Optional EmailJS setup

You can alternatively configure EmailJS in `email-config.js` with your own Service ID, Template ID and Public Key. The EmailJS template should accept `customer_name`, `customer_email`, `phone`, `company`, `service`, `subject`, `message`, `submitted_at`, and `page_url`. Never place a private key or password in website JavaScript.

## Important

After uploading, test the live form and verify receipt in the destination inbox. I cannot activate FormSubmit or verify mailbox delivery on your behalf.
