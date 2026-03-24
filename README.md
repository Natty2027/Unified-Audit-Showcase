# C-P UNIFIED AUDIT

A world-class, high-density security auditing and intelligence platform designed for SMEs. Built with a professional AWS-inspired aesthetic, this application combines traditional security auditing with cutting-edge AI-powered threat simulation and global intelligence.

## 🚀 Features

### 1. Security Auditing Dashboard
*   **Multi-Domain Scoring**: Evaluate security posture across five critical domains: Physical Access, Network Security, Personnel Training, Data Privacy, and Compliance.
*   **Threat Matrix Visualization**: Real-time Radar Chart (Spider Chart) visualization of security scores.
*   **Automated Recommendations**: Logic-driven strategy reports providing actionable advice based on current audit scores.

### 2. AI-Powered Threat Simulator
*   **Scenario Modeling**: Input threat types, target assets, and existing controls to run high-fidelity attack simulations.
*   **Gemini Engine**: Powered by Gemini 3.1 Pro to analyze attack vectors, potential impacts, and recommended technical/administrative mitigations.
*   **Markdown Reports**: Detailed, professional simulation reports generated in real-time.

### 3. Federated Security Intelligence
*   **Global Search**: Real-time search for latest CVEs, NIST standards, and industry threats using Google Search grounding.
*   **Actionable Summaries**: AI-distilled summaries of complex security information tailored for institutional resilience.

### 4. Longitudinal Trends
*   **Audit History**: Track security performance over time with interactive line charts.
*   **Trend Analysis**: Automated direction detection (Positive/Negative) based on historical data.

### 6. Automated Testing Suite
*   **Unit Testing**: Vitest-powered unit tests for core security logic and utility functions.
*   **API Testing**: Integration tests using Supertest to verify protected routes and authentication middleware.
*   **CI/CD Ready**: Standardized test scripts for automated verification in deployment pipelines.

---

## 📂 Project Documentation

*   **[🛡️ Project Showcase](./docs/PROJECT_SHOWCASE.md)**: A high-level overview for portfolios and resumes.
*   **[🎨 Visual Guide](./docs/VISUAL_GUIDE.md)**: UI mockups and visual walkthroughs.
*   **[🛠️ Technical Architecture](./docs/TECHNICAL_DOCS.md)**: Deep dive into the codebase, database, and AI integration.

---

## 🛠 Tech Stack

*   **Frontend**: React 18, Vite, Tailwind CSS, Framer Motion, Recharts, Lucide React.
*   **Backend**: Node.js, Express.
*   **Database**: SQLite (via `better-sqlite3`).
*   **AI/ML**: Google Gemini API (`@google/genai`) with Search Grounding.
*   **Authentication**: JWT, Bcrypt, OAuth 2.0.

## 📦 Installation & Setup

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd cp-unified-audit
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Environment Variables**:
    Create a `.env` file in the root directory and add the following:
    ```env
    GEMINI_API_KEY=your_gemini_api_key
    GOOGLE_CLIENT_ID=your_google_client_id
    GOOGLE_CLIENT_SECRET=your_google_client_secret
    GITHUB_CLIENT_ID=your_github_client_id
    GITHUB_CLIENT_SECRET=your_github_client_secret
    APP_URL=http://localhost:3000
    JWT_SECRET=your_secure_jwt_secret
    ```

4.  **Run the development server**:
    ```bash
    npm run dev
    ```
    The app will be available at `http://localhost:3000`.

5.  **Run tests**:
    ```bash
    npm test
    ```

## 🛡 Security Architecture

*   **Data Isolation**: Audits are strictly isolated per user using `user_id` foreign keys.
*   **Password Hashing**: Industry-standard Bcrypt hashing for local credentials.
*   **Secure Cookies**: Authentication tokens are stored in `HttpOnly` and `SameSite=None` cookies to prevent XSS and support iframe environments.
*   **Input Validation**: Server-side validation for all audit data and simulation parameters.

## 📄 License

Copyright © 2026 C-P UNIFIED AUDIT. All rights reserved.
