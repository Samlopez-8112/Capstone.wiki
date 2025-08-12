This is a basic settings screen that allows users to update their Display name, Email address, and Password.

Form & Validation
Display Name: required (non-empty).
Email: must contain @ (recommend enhancing to a full email regex).
New Password (optional): if provided, must be ≥ 6 characters (recommend 12+ for security).
Submit behavior: Form must validate before submitting; if invalid, stop submission and surface inline errors.
Note: The implementation should guard the submit action with formKey.currentState!.validate() and disable the button while saving to prevent duplicate requests.

UX Guidelines
Prefill current displayName and email.
Save button: disabled during submission; shows a progress indicator.
Password field: optional; include a visibility toggle and a password strength meter.
Error surfacing: Inline validation + snackbars for operation result.
Accessibility:
Label all fields (semanticsLabel where needed).
Respect text scaling.
Maintain sufficient contrast and large tap targets.
Confirmation: On success, show a brief, clear snackbar (“Profile updated successfully”).

saveChanges() is the function that saves the new name, email, and password.
dispose() disposes the old ones. 