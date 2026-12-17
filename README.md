# Megthiran Intern Companion App

A responsive front-end demo for Task 2: onboarding, authentication and role-based user flows.

## Run in VS Code
1. Extract the ZIP file.
2. Open the `Megthiran-Intern-App` folder in VS Code.
3. Install the **Live Server** extension (if needed).
4. Right-click `index.html` and choose **Open with Live Server**.

## Demo login accounts
| Role | Email | Password |
|---|---|---|
| Intern | intern@megthiran.demo | Intern@123 |
| Mentor | mentor@megthiran.demo | Mentor@123 |
| Admin | admin@megthiran.demo | Admin@123 |

You can also register a new demo account. Accounts and the current login session are stored in your browser's localStorage.

## Included
- Welcome and onboarding screens
- Login and registration forms with basic validation
- Simulated password reset
- Role-specific navigation for Intern, Mentor and Admin
- Dashboard, tasks, announcements, people and profile screens
- Task status updates, demo task creation and announcements
- Responsive layout and light/dark theme toggle

## Important security note
This is a client-side educational prototype. Passwords are stored in localStorage and role selection is not secure. Do not use real passwords or deploy this as a production authentication system. A production app needs a trusted backend, password hashing, server-side session/token handling, authorization checks and secure password reset.
