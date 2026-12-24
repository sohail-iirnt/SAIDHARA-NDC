# SAIDHARA NDC WebApps Hub

Central employee launchpad and modular home for NDC SAIDHARA web applications. The first module is MHE Downtime Tracker.

## Stack
- React + Vite
- Firebase Authentication
- Cloud Firestore with role-scoped security rules
- Vercel hosting

## Setup
1. Create a Firebase Web App in the existing NDC Firebase project.
2. Copy `.env.example` to `.env.local` and fill in the Firebase Web App configuration.
3. Enable Email/Password in Firebase Authentication and create the first administrator account in Firebase Console.
4. Add that administrator's UID to Firestore collection `users`, document ID equal to the UID, with:
   `{ "name": "NDC Administrator", "email": "admin@example.com", "role": "admin", "active": true }`.
5. Publish `firestore.rules` in Firebase Console > Firestore Database > Rules.
6. Install dependencies and run `npm run dev`.

## Firestore data model
- `users/{uid}`: user profile and role (`admin` or `warehouse`), warehouse assignment and active flag.
- `warehouses/{id}`: configurable warehouse directory.
- `equipment/{id}`: equipment master records and warehouse assignment.
- `downtimeCases/{id}`: downtime case state and timestamps.
- `downtimeCases/{caseId}/updates/{updateId}`: immutable case activity timeline.
- `portals/{id}`: launchpad cards maintained by administrators.
- `settings/app`: shared application settings.

## First administrator
For initial bootstrap, create the first user in Firebase Authentication, then create the matching `users/{uid}` document in Firestore as described above. After that, administrators can create warehouse users from the application.

Never commit `.env.local`, service-account keys, or other secrets.
