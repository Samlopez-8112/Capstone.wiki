From the settings screen the user can delete their account.

The process includs, confirming via a dialog, reauthenticating view email/password if required, deleting the firestore doc, deleteing firebase account, redirecting user to the login/welcome screen.

Added a button in the settings screen using the same logic for all other buttons.

_confirmDeleteAccount():
this function gives the dialog of the "are you sure you want to delete your account" confirmation. 

_deleteAccount():
this function attempts to delete user data, triggering reauthentication if needed, (since firebase has a requirement of needing reauthentication, it will need to do it, but the delete function uses the user.delete() firebase function attached to the instance.collection('users').

_reauthenticateUser():
this function reauthorizes the user making them re-enter their password, making a box where the user puts in their password. On doing that, it goes back to the deleteAccount function and deletes the account, then the user is taken to the login screen.