CSRA HOMEBUYER ACADEMY — STANDALONE SITE

Files
- index.html: responsive landing page and Netlify-compatible registration form
- thank-you.html: form submission confirmation page

Current setup notes
1. The form is configured for Netlify Forms. It will collect submissions after the site is deployed to Netlify with form detection enabled. It is not connected to Zoom yet.
2. Do not use the Zoom attendee join URL as a public registration URL. Verify Zoom registration is enabled and obtain its registrant URL before wiring automated class confirmations.
3. Replace the instructor photo placeholder with the user's approved headshot and replace generic instructor copy with approved name/bio.
4. Add the approved loanDepot logo and compliance-approved disclosures/consent language before public launch. The current page uses a text brand mark, not an official loanDepot logo.
5. Have loanDepot marketing/compliance approve all co-branding, claims, disclosures, consent language, and lead follow-up before publishing.

Suggested deployment
- Deploy this folder to Netlify as a static site.
- In Netlify, confirm form detection is enabled and test a submission.
- Add CSRAHomebuyerAcademy.com in Netlify's domain settings. Netlify will display the exact DNS records to enter in Porkbun. Do not guess DNS values; copy the values shown by the host.
- Enable HTTPS after DNS verification.

This is a front-end website package. It has not been deployed and the domain is not yet connected.
 
