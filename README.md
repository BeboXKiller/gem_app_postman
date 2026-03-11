# gemApp Postman Collection

This repository contains the Postman collection for testing the gemApp API.

## Setup

1. Import `gemApp.postman_collection.json` into Postman.
2. Configure the following collection variables:
   - `baseUrl`: The base URL of your API (default: `http://localhost/api/v1`).
   - `admin_email`: Email for auth testing.
   - `admin_password`: Password for auth testing.
3. The `token` variable will be used automatically in requests that require Bearer authentication. You can set it manually or update it after a successful login.

## Structure

The collection is organized by features and roles:
- **Auth**: Login, Signup, Social Auth, Logout.
- **Onboarding & Profile**: Profile retrieval and token refresh.
- **Gym Discovery**: Searching and viewing gyms and branches.
- **Membership Plans**: Browsing and managing plans.
- **Memberships**: Enrollment and member-specific actions.
- **Sessions**: Session management and QR generation.
- **Super Admin**: Platform-level administrative actions (Planned/Docs).

## Authentication

Most endpoints require a Bearer Token. Ensure the `token` variable is populated.
