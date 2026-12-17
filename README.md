# Foodie House

Static Thai restaurant site with Firebase Authentication and Cloud Firestore.

## Features

- Featured menu and Firestore-backed online ordering cart
- Customer email/password registration and sign-in
- Table reservations with transaction-based slot locking
- Booking confirmation page
- Staff dashboard for bookings, menus, and dining tables
- Firestore security rules for customer ownership and staff access

## Setup

1. Create a Firebase project and register a Web App.
2. Copy its web config into `js/firebase-config.js`, replacing every `YOUR_...` value.
3. In Firebase Authentication, enable Email/Password sign-in.
4. Create a Cloud Firestore database.
5. Install and select a Firebase CLI project, then deploy rules:

   ```sh
   npm install -g firebase-tools
   firebase login
   firebase use --add
   firebase deploy --only firestore:rules
   ```

6. Deploy the site to Firebase Hosting with `firebase deploy --only hosting`, or serve it over HTTP with VS Code Live Server. Do not open it using `file://`.
7. Register a customer account at `auth.html`.
8. To grant staff access, create `users/{uid}` in Firestore using the account's Authentication UID and set `role` to `admin` or `staff`. New registrations can only create their own `customer` profile.
9. Create table documents in the `tables` collection. For example:

   ```json
   {
     "tableName": "โต๊ะ T01",
     "capacity": 2,
     "type": "standard"
   }
   ```

10. Add menu items through Admin or create documents in `menu` with `name`, `description`, `price`, `image`, `active`, and `createdAt` fields.

## Routes

- `index.html`: restaurant homepage and online order cart
- `auth.html`: customer registration and sign-in
- `booking.html`: reservations
- `confirmation.html`: booking confirmation details
- `admin/login.html`: staff sign-in
- `admin/dashboard.html`: booking overview
- `admin/bookings.html`: booking status management
- `admin/menu.html`: menu management
- `admin/tables.html`: dining table management

## Notes

- Firebase configuration is intentionally left as placeholders.
- Table reservations cost 300 baht per guest and are stored as pending until staff confirms them.
- Online orders are requests for staff follow-up; no payment provider is connected.
- Menu images use external HTTP(S) URLs. Firebase Storage uploads are not configured.