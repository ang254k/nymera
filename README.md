# Nymera — Bilingual Dream-Sharing Social Network

**Nymera** is a full-stack, bilingual (**Spanish / English**) social web application where users (*"onironautas"*) can log, explore, translate, and discuss their dreams in a minimalist nocturnal interface.

**Live Demo:** [nymera-mu.vercel.app](https://nymera-mu.vercel.app)

---

## Key Features

- **Dream Feed & Social Engagement:** Create, explore, and filter dreams across **10 curated categories**, interact via likes and comments, extract and browse `#hashtags`, and search content dynamically.
- **Bilingual Experience & Automated Translation:** Full UI localization (`react-i18next`) in Spanish and English, paired with on-demand dream translation powered by a self-hosted **LibreTranslate** instance.
- **Event-Driven Notifications:** Real-time user alerts triggered when others interact with your dreams or comments.
- **Authentication & Account Lifecycle:** Secure registration and login using **JWT stored in `httpOnly` cookies** (`SameSite=None; Secure` in production), password hashing with `bcrypt`, email verification with resend cooldowns, and time-limited password recovery tokens.
- **Production-Grade Security:**
  - Endpoint-level rate limiting (`slowapi`) to prevent brute-force and spam attacks.
  - Bot protection on registration via **Cloudflare Turnstile**.
  - Custom `SecurityHeadersMiddleware` (`HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `XSS-Protection`) and security audit logging (`SecurityLogRepository`).
- **Cloud Media Pipeline:** Avatar uploads validated by file type, size (max 5 MB), and image integrity (**Pillow**) before optimization and hosting on **Cloudinary**.
- **Dynamic SEO:** Open Graph / Twitter metadata and dynamically generated XML sitemaps (`sitemap-pages.xml`, `sitemap-suenos.xml`, `sitemap-hashtags.xml`).

---

## Screenshots

A few screenshots showcasing Nymera's interface and some of its main features.

### Home Feed (English)

The home feed in English, where logged-in users can browse and share their dreams.

<img width="1857" height="850" alt="image" src="https://github.com/user-attachments/assets/11378aaf-9f45-4a3d-b77b-7796d3847ed3" />

### User Profile (Spanish)

A user's profile page displaying the interface in Spanish.

<img width="1742" height="846" alt="image" src="https://github.com/user-attachments/assets/daa83254-7939-40b5-b785-6bcccd29e4ed" />

### Dream Translation

An example of a dream written in English while browsing the platform in Spanish, showing the available translation option.

<img width="966" height="420" alt="image" src="https://github.com/user-attachments/assets/704a4058-f09e-487c-9a62-8f19d7311d21" />

---

## Tech Stack & Architecture

Nymera is structured as a decoupled monorepo with a **React SPA** frontend and a **layered FastAPI REST API** backend following the **Router → Service → Repository** pattern.

### Frontend (`nymera_frontend`)
- **Core:** React, Vite, JavaScript (ES6+)
- **Routing & State:** React Router, Context API (`AuthContext`, `ToastContext`)
- **Internationalization:** `react-i18next` (ES / EN)
- **Deployment:** Vercel (with custom SPA rewrites and security headers)

### Backend (`nymera_api`)
- **Framework:** Python 3.12, FastAPI, Uvicorn, Pydantic
- **Database:** PostgreSQL with custom SQL-backed repositories
- **Auth & Security:** PyJWT (`httpOnly` cookies), Passlib (`bcrypt`), `slowapi`, Cloudflare Turnstile
- **Integrations:** Cloudinary + Pillow (media), Brevo (transactional emails), LibreTranslate (translations)
- **Testing:** `pytest` with mocked service and repository layers
- **Deployment:** Dockerized container hosted on Render

---

## Project Structure

```text
nymera/
├── nymera_api/                  # FastAPI REST API (Dockerized on Render)
│   ├── app/
│   │   ├── dependencies/        # Auth & session dependencies
│   │   ├── models/              # Domain models
│   │   ├── repositories/        # SQL data-access layer (dreams, users, likes, logs...)
│   │   ├── routers/             # REST endpoints (auth, dreams, comments, search, sitemap...)
│   │   ├── schemas/             # Pydantic request/response validation schemas
│   │   ├── services/            # Business logic (auth, email, translation, notifications...)
│   │   ├── utils/               # JWT handling & helpers
│   │   ├── config.py            # Environment settings
│   │   ├── db.py                # PostgreSQL connection pool
│   │   └── limiter.py           # Rate-limiting rules
│   ├── Dockerfile
│   ├── main.py                  # App entrypoint, CORS & security middleware
│   └── requirements.txt
│
└── nymera_frontend/             # React + Vite SPA (Deployed on Vercel)
    ├── src/
    │   ├── api/                 # API client & endpoint wrappers
    │   ├── assets/              # SVGs, flags & static media
    │   ├── components/          # Reusable UI, layouts, ProtectedRoute, SEO, CookieBanner
    │   ├── config/              # App constants & branding
    │   ├── context/             # Global auth & toast state
    │   ├── i18n/                # ES/EN locale dictionaries
    │   ├── pages/               # Feed, Dream Detail, Profile, Auth, Legal & Error views
    │   └── utils/               # Error parsing & helpers
    ├── index.html
    └── vercel.json
```

---

## Getting Started (Local Development)

### Prerequisites

Make sure you have the following tools installed:

- **Python 3.12+**
- **Node.js 18+ & npm**
- **PostgreSQL** database instance
- **Docker** (optional, for containerized backend execution)

### 1. Clone the Repository

```bash
git clone https://github.com/ang254k/nymera.git
cd nymera
```

### 2. Backend Setup (`nymera_api`)

Create a `.env` file inside the `nymera_api/` directory with the required environment variables:

```env
ENVIRONMENT=development

# Database
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
DB_PORT=5432

FRONTEND_URL=http://localhost:5173

# JWT Authentication
JWT_SECRET=your_super_secret_key
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=60

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
EMAIL_LOGO_URL=https://your-domain.com/logo.png
RESEND_API_KEY=your_resend_api_key
BREVO_API_KEY=your_brevo_api_key
EMAIL_FROM=noreply@yourdomain.com
EMAIL_FROM_NAME=Nymera

# Translation
LIBRETRANSLATE_URL=http://localhost:5000

# Cloudflare Turnstile
TURNSTILE_SECRET_KEY=your_turnstile_secret_key
```

#### Option A — Run Manually with Python

```bash
cd nymera_api

# Create and activate a virtual environment
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the development server
uvicorn main:app --reload --port 8000
```

#### Option B — Run with Docker

```bash
cd nymera_api

# Build the Docker image
docker build -t nymera-api .

# Run the container
docker run --env-file .env -p 8000:8000 nymera-api
```

### 3. Frontend Setup (`nymera_frontend`)

Create a `.env` file inside the `nymera_frontend/` directory pointing to your local API:

```env
VITE_API_URL=http://localhost:8000
VITE_TURNSTILE_SITE_KEY=your_turnstile_site_key
```

Install dependencies and start the Vite development server:

```bash
cd nymera_frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

The application will be available at:

- **Frontend:** http://localhost:5173
- **API (Swagger UI):** http://localhost:8000/docs

---

## Running Tests

Backend unit and integration tests are built with **pytest**.

To run the test suite:

```bash
cd nymera_api
pytest
```

---

## Roadmap

Planned features and upcoming improvements for Nymera:

- **Dream Sharing:** Native share button on dream posts for easy external link sharing and social previews.
- **User Handles (`@username`):** Migrate user profile identifiers and display formats to `@username` handles.
- **Flexible Authentication:** Support logging in with either `@username` or email address.
- **Comment Mentions:** Tag other users via `@username` inside comments with integrated notification triggers.
- **Dream Activity Heatmap:** Interactive visual calendar on user profiles tracking dream logging streaks and frequency over time.

## License

This project was designed and built by **Ángel Merma**.

- [GitHub](https://github.com/ang254k)
- [LinkedIn](https://www.linkedin.com/in/angel-merma/)
