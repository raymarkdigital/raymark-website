# Raymark Digital contact form — native POST delivery

The contact form now submits directly from the browser to FormSubmit using a standard HTML `POST`. It no longer uses JavaScript `fetch`, so it avoids the browser-side `Failed to fetch` failure path.

## Upload and test

1. Upload the complete ZIP contents to the website root on Hostinger, preserving the folder structure.
2. Open `https://raymarkdigital.com/contact.html` and submit a real test enquiry.
3. The browser will navigate to FormSubmit. On the first submission, FormSubmit may ask you to activate `contact.raymarkdigital@gmail.com`.
4. Check that Gmail inbox, Spam and Promotions for the activation message from FormSubmit, then click **Activate Form**.
5. Submit the form again. A successful submission redirects to `https://raymarkdigital.com/thank-you.html`.
6. Verify that the enquiry arrives at `contact.raymarkdigital@gmail.com`.

## What is sent

Full name, email, phone number, company name, selected service, project details, form page URL and a fixed subject. The email field is named `email` and is used as the reply-to address. The email field is named `email`, allowing FormSubmit to use it as the reply-to address.

## Important

The thank-you page only means FormSubmit redirected after accepting the submission; verify actual email receipt. FormSubmit must be activated for this recipient. If the first POST shows an error page, copy its exact text.

Official documentation: https://formsubmit.co/documentation


## Careers page update

The former Blog page has been replaced with `career.html`. Main navigation and the Company footer column now link to Careers. The Careers page invites applicants to email their resume or portfolio to contact.raymarkdigital@gmail.com.
