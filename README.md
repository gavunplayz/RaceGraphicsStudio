# Race Graphics Studio

A free motorsports broadcast graphics platform. Build reusable league projects, manage event-specific driver participation, design scenes and overlays, and publish OBS Browser Sources.

## Current foundation

- GitHub Pages frontend
- Firebase Authentication (email/password)
- Cloud Firestore project records
- Globally unique project slugs via `projectSlugs`
- Project and event names stored separately
- Four project access modes in the project model
- Project membership list with owner role
- Initial Firestore security rules
- Project dashboard and event-name editing

## Deploying the website

1. Open **Settings → Pages** in this repository.
2. Set the source to **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`.
4. Save. The site will be published at `https://gavunplayz.github.io/RaceGraphicsStudio/`.

## Firebase setup

1. Create a Firebase project.
2. Enable **Authentication → Email/Password**.
3. Create a **Cloud Firestore** database.
4. Enable **Storage** when asset uploads are introduced.
5. Register a Firebase Web App.
6. Copy its web configuration into `firebase-config.js`.
7. Publish `firestore.rules` in Firebase Console → Firestore Database → Rules.
8. In Authentication → Settings → Authorized domains, add `gavunplayz.github.io`.

The Firebase web configuration is designed to be public. Never commit service-account credentials or private server keys.

## Data model

- `projects/{projectId}`: permanent project identity, owner, memberIds, members, access mode, unique slug, current event ID.
- `projectSlugs/{slug}`: global slug reservation.
- `projects/{projectId}/events/{eventId}`: event name, session mode, and event-specific driver state (maximum 100).
- `projects/{projectId}/scenes/{sceneId}`: scene definitions.
- `projects/{projectId}/scenes/{sceneId}/overlays/{overlayId}`: overlay layout and element visibility.
- `projects/{projectId}/accessRequests/{requestId}`: requests to join invite-link-request projects.
- `projects/{projectId}/invites/{inviteId}`: owner-managed invitations.

## Product rules

- A project name/slug is globally unique. Event names are not unique.
- Project name and event name are independent.
- A project supports multiple members and has a member list.
- Access modes: private, invite by user, invite by link, invite link with request.
- A project stores up to 100 drivers. Each event tracks which roster drivers are active.
- Sessions support timed practice, timed or untimed qualifying, and race mode.
- Race positions are ordered numeric values; driver classification (DNQ, DNS, DNF, DSQ, Finished, etc.) is stored separately.
- Scenes contain multiple overlays. Each overlay and each graphic element has an independent visibility flag.
- Firebase Storage is the asset store for uploaded logos and images.

## GitHub Pages routing note

GitHub Pages is static hosting and does not provide dynamic route handling. The requested `/Project-Name` browser-source route will use a custom `404.html` fallback. The OBS output renderer will be added after scene publishing and read-only output access are implemented.

## Development status

This repository currently contains the first application foundation. The visual canvas, full project collaboration/invitation workflows, driver roster editor, race control, scene/overlay editor, and OBS renderer are subsequent development milestones. Firebase must be configured before cloud authentication and project saving can be used.
