# Technical Architecture Documentation

## Overview
C-P UNIFIED AUDIT is a full-stack application utilizing a modern TypeScript stack. It follows a client-server architecture where the Express backend serves both as an API provider and a host for the Vite-built React frontend.

## 1. Database Schema (SQLite)

### `users` Table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | INTEGER | Primary Key, Autoincrement |
| `email` | TEXT | Unique email address |
| `password` | TEXT | Bcrypt hashed password (null for OAuth users) |
| `name` | TEXT | User's display name |
| `google_id` | TEXT | Unique identifier for Google OAuth |
| `github_id` | TEXT | Unique identifier for GitHub OAuth |
| `created_at` | DATETIME | Account creation timestamp |

### `audits` Table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | INTEGER | Primary Key, Autoincrement |
| `user_id` | INTEGER | Foreign Key to `users.id` |
| `physical_access` | INTEGER | Score (0-100) |
| `network_security` | INTEGER | Score (0-100) |
| `personnel_training` | INTEGER | Score (0-100) |
| `data_privacy` | INTEGER | Score (0-100) |
| `compliance` | INTEGER | Score (0-100) |
| `timestamp` | DATETIME | Audit creation timestamp |

## 2. API Endpoints

### Authentication
*   `POST /api/auth/signup`: Register a new user.
*   `POST /api/auth/login`: Authenticate existing user.
*   `POST /api/auth/logout`: Clear session cookies.
*   `GET /api/auth/me`: Retrieve current authenticated user profile.
*   `GET /api/auth/google/url`: Get Google OAuth authorization URL.
*   `GET /api/auth/github/url`: Get GitHub OAuth authorization URL.

### Security Intelligence & Simulation
*   `POST /api/security/intelligence`: Query Gemini with Search Grounding for real-time security data.
*   `POST /api/security/simulate`: Run a red-team simulation based on provided parameters.

### Audit Management
*   `GET /api/audits/latest`: Fetch the most recent audit for the user.
*   `GET /api/audits/history`: Fetch all historical audits for trend analysis.
*   `POST /api/audits`: Save a new audit record.
*   `GET /api/recommendations`: Get AI-driven recommendations based on the latest audit.

## 3. Frontend Architecture

### State Management
The application uses React's `useState` and `useEffect` for local state and data fetching. It employs a "View" state (`dashboard`, `trends`, `simulator`, `auth`) to manage conditional rendering with `framer-motion` animations.

### Design System
*   **Theme**: Defined in `src/index.css` using Tailwind CSS v4 `@theme` variables.
*   **Components**: Modular React components styled with utility classes.
*   **Animations**: `framer-motion` for layout transitions and `AnimatePresence` for smooth entry/exit.

## 4. AI Integration Logic
The application uses the `@google/genai` SDK on the backend. 
*   **Intelligence**: Uses `googleSearch` tool to ensure answers are grounded in current web data.
*   **Simulation**: Uses a specialized system instruction to act as a "world-class cybersecurity simulation engine."

## 5. Testing Suite
The project includes a robust testing framework to ensure reliability and security.
*   **Framework**: Vitest (Vite-native testing).
*   **Frontend Testing**: `@testing-library/react` and `jsdom` for component and logic verification.
*   **Backend Testing**: `supertest` for integration testing of Express routes.
*   **Setup**: Configuration is handled in `vite.config.ts` and `src/test/setup.ts`.

## 6. Deployment Considerations
*   **Port**: The application is hardcoded to run on port 3000.
*   **Iframe Support**: Cookies are configured with `SameSite=None; Secure` to ensure authentication works when the app is embedded in an iframe (like AI Studio preview).
