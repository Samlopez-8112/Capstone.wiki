Steps for installing the extension were used from here:https://firebase.google.com/docs/extensions/official/firestore-send-email

Pre-Installation:
you need an SMTP service(gmail, sendgrind, mailgun).
For gmail, a dedicated account needs to be created and generate an app password
 the steps are found here: https://support.google.com/accounts/answer/185833

Go to the firebase console-> extensions-> search for "Trigger Email"
click install, and provide configurateion:
SMTP Connection URI(perl): smtps://USERNAME:PASSWORD@smtp.gmail.com:465
replace USERNAME with the gmail address and the PASSWORD with the generated app password
(Should be 16 digits)

Email documents collection 
mail

Default sender email address
YourAppName <youremail@gmail.com>

Deploy extension
Ensure Firestore security rules for /mail
match /mail/{document=**} {
  allow create: if request.auth != null;  // or restrict further if needed
  allow read: if false;
}

How app triggers emails
When a user signs in, the app checks if the device has been seen before.
If it is new, it:
Saves the device under /users/{uid}/devices/
creates a document in /mail/ that triggers firebase extension

Testing:
Sign into app on a new device.
Check Firestore /users/{uid}/devices/ should include device
New doc should appear in /mail/
Firebase extension will process the doc and send the email

Troubleshooting:
No email recieved?
 Check Firestore /mail/ does a doc appear
 Check Firestore Console->extensions->trigger email->logs
SMTP errors?
 Verify SMTP URI format
Security rules blocking?
Ensure the extension has permission to write/read from /mail


