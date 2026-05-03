# FreeAPI Authentication App 🔐

A lightweight, secure authentication system built with **Vanilla JavaScript** and **Tailwind CSS**. This project demonstrates a complete user lifecycle—from registration and role assignment to secure session management and profile retrieval—using the [FreeAPI](https://freeapi.app/) ecosystem.

## 🚀 Features

*   **Multi-Page Experience**: Dedicated views for Registration, Login, and the User Dashboard.
*   **Role-Based Auth**: Support for `USER` and `ADMIN` roles during registration.
*   **State Persistence**: Automatically detects active sessions on page reload to keep users logged in.
*   **Real-time Feedback**: Loading spinners and interactive alerts for success/error states.
*   **Responsive UI**: Built with Tailwind CSS for a clean, mobile-friendly design.
*   **Secure Sessions**: Leverages HTTP-only cookies and credential-based fetching.

## 🛠️ Tech Stack

*   **Frontend**: Vanilla JavaScript (ES6+), HTML5
*   **Styling**: Tailwind CSS (CDN)
*   **API**: [FreeAPI.app](https://api.freeapi.app/) (Authentication Module)

## 📂 Project Structure

```text
├── index.html     # Single Point of Entry (SPA architecture)
├── script.js      # API logic, DOM manipulation, and State management
└── README.md      # Documentation
```

## ⚙️ Implementation Details

### 1. Registration
Users can create an account by providing a username, email, password, and selecting a role. The app sends a `POST` request to `/users/register`.

### 2. Login & Session
Upon successful login via `/users/login`, the browser stores the session cookie. The JavaScript logic then triggers a view-switch to the Dashboard.

### 3. Dashboard (Protected View)
The Dashboard fetches the current user's profile using the `/users/current-user` endpoint. It displays:
*   **Username**
*   **Email Address**
*   **Live Login Status**

### 4. Logout
The logout button calls the `/users/logout` endpoint, clears the local state, and redirects the user back to the Login screen.

## 5. Deployed Link
https://freeapi-auth-vercel.vercel.app/



