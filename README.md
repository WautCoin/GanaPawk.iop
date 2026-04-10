# GanaPawk.iop

## Update User Profile

Open **`profile.html`** in a browser to update a user's profile information.

The form lets users change their:

| Field | Notes |
|---|---|
| Display name | Required, up to 80 characters |
| Username | Required, 3–30 characters, letters/digits/underscores |
| Email | Required, valid e-mail format |
| Bio | Optional, up to 300 characters |
| Website | Optional URL |
| Profile picture | Optional URL with live preview |

Profile data is stored in `localStorage` and survives page reloads. Replace the `setTimeout` stub in `profile.html` with a real API call to persist data server-side.
