# Shipboard — a team issue tracker

## Try it live

- **[Open the Shipboard app](https://shipboard-eta.vercel.app/)** — explore the live project and try the demo workspace.
- **[API endpoint](https://shipboard-api.vercel.app/api/)** — the Django REST API used by the app. API routes require authentication.

I built Shipboard as a personal project to make everyday issue tracking feel simple and organized for small software teams. The live app is deployed so you can try the workflow without setting anything up locally.

### Demo accounts

Use the **Explore the demo workspace** option on the sign-in screen, or sign in with one of these accounts:

| Role | Username | Password |
| --- | --- | --- |
| Admin | `demo` | `DemoPass123!` |
| Developer | `sam` | `DemoPass123!` |

The demo is shared. Please avoid adding private or sensitive information.

## Screenshots

<img width="1325" height="716" alt="Shipboard issue tracker screenshot showing the team workspace" src="https://github.com/user-attachments/assets/7b93b4a1-3410-47e1-a2a5-683a63bad878" />
<img width="1325" height="716" alt="Shipboard issue tracker screenshot showing project issues" src="https://github.com/user-attachments/assets/f7cd9688-2cd3-4fef-8ba0-0df58c47dcb3" />
<img width="1325" height="635" alt="Shipboard issue tracker screenshot showing the issue board" src="https://github.com/user-attachments/assets/d5199ad1-25fb-4aab-ad53-a5558e130423" />
<img width="1325" height="716" alt="Shipboard issue tracker screenshot showing issue details" src="https://github.com/user-attachments/assets/57f59ffb-7f56-4a68-9acb-7f57c00dbf65" />

## What you can do

- Create an account and sign in with JWT authentication.
- Organize work in multiple private project workspaces and invite team members.
- Track bugs, features, and chores on a four-stage Kanban board with drag-and-drop ordering.
- Add Markdown descriptions, priorities, assignees, and due dates to issues.
- Discuss issues with comments and review status, priority, and assignee activity.
- Search and filter issues by project, status, priority, type, or assignee.
- See project analytics for bugs, priorities, and overdue work.
- Use project-scoped Admin and Developer roles to manage team access.

## Built with

- **Frontend:** React
- **Backend:** Django REST Framework
- **Database:** PostgreSQL in production
- **Deployment:** Vercel for the frontend and API, with PostgreSQL provisioned through Neon

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register/` | Create an account |
| POST | `/api/auth/login/` | Obtain access and refresh JWTs |
| POST | `/api/auth/refresh/` | Refresh an access JWT |
| GET | `/api/auth/me/` | Get the current account profile |
| GET, POST | `/api/projects/` | List or create project workspaces |
| GET, POST | `/api/projects/{id}/members/` | List or add project members |
| GET | `/api/projects/{id}/analytics/` | Get project summary metrics |
| GET, POST | `/api/tickets/` | List, filter, or create issues |
| GET, PATCH, DELETE | `/api/tickets/{id}/` | Read, update/move, or admin-delete an issue |
| GET, POST | `/api/comments/?ticket={id}` | List or add issue comments |
| GET | `/api/activity/?project={id}` or `?ticket={id}` | List project or issue activity |

Ticket filters include `project`, `status`, `priority`, `issue_type`,
`assignee=me`, `assignee=unassigned`, and `search`. A ticket move is persisted
with a `PATCH` containing its `status` and zero-based `order`.

## Roles

- **Project Admin:** create projects, add members, and delete tickets.
- **Developer:** create/update tickets and add comments.
- Project data and related endpoints are restricted to authenticated project members.

## For developers

The live app above is the easiest way to try Shipboard. The instructions below
are optional and are for running or deploying your own copy.

### Run locally with Docker

Requirements: Docker and the Docker Compose plugin.

```bash
cp .env.example .env
docker compose up --build
```

Open [http://localhost:5173](http://localhost:5173). The API is available at
[http://localhost:8000/api/](http://localhost:8000/api/). Docker Compose starts
PostgreSQL, applies migrations, seeds the demo workspace, and starts both
development servers.

Use **Explore the demo workspace** on the sign-in screen, or sign in with the
demo accounts listed above. The demo password can be changed through
`DEMO_PASSWORD` in `.env`.

### Run without Docker

Use Python 3.11+ and Node.js 20+. For PostgreSQL, set `DATABASE_URL` to a
PostgreSQL connection string; SQLite is used when it is omitted.

Backend, from the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
cd backend
python manage.py migrate
python manage.py seed_demo
python manage.py runserver
```

Frontend, in another terminal:

```bash
cd client
npm install
npm run dev
```

The frontend defaults to `http://localhost:8000/api`. Set `VITE_API_URL` if the
API is hosted elsewhere. To use a non-default frontend origin, add it to
`CORS_ALLOWED_ORIGINS`. When changing the demo password without Compose, set
`VITE_DEMO_PASSWORD` in `client/.env.local` to match the backend's
`DEMO_PASSWORD`.

### Run tests and build

Backend tests:

```bash
cd backend
python manage.py test
```

Frontend production build:

```bash
cd client
npm run build
```

### Deployment notes

The React frontend and Django API run as separate Vercel projects. PostgreSQL
is provisioned through Vercel's Neon Marketplace integration; the app uses the
standard `DATABASE_URL`. Vercel requires you to review and accept Neon's
Marketplace terms before it can provision the database.

#### Django API project

1. In Vercel, create a project from this GitHub repository and set its **Root
   Directory** to `backend`. Use the Django/Python framework preset.
2. Install the **Neon** Marketplace integration and create a database. Connect
   it to the API project's Production environment so it supplies `DATABASE_URL`.
3. Set these API project environment variables:
   - `DJANGO_SECRET_KEY`: a long, unique random value.
   - `DJANGO_DEBUG`: `false`.
   - `DJANGO_ALLOWED_HOSTS`: `shipboard-api.vercel.app,.vercel.app`.
   - `CORS_ALLOWED_ORIGINS`: `https://shipboard-eta.vercel.app`.
   - `CSRF_TRUSTED_ORIGINS`: `https://shipboard-eta.vercel.app`.
   - `DEMO_PASSWORD`: optional; defaults to `DemoPass123!`.
4. Assign the production domain `shipboard-api.vercel.app`. If Vercel assigns
   another domain, use it for the API host and frontend API URL.
5. Link `backend/` to the API Vercel project and pull its Production variables:

   ```bash
   cd backend
   npx vercel link
   npx vercel env pull .env.production.local --environment production
   ```

   Apply migrations and seed the demo workspace against the managed database:

   ```bash
   set -a
   . ./.env.production.local
   set +a
   python manage.py migrate
   python manage.py seed_demo
   ```

   Keep `.env.production.local` private; never commit it.

#### Frontend project

In the `shipboard-eta` Vercel frontend project, keep **Root Directory** set to
`client`; Git-triggered builds need this so Vercel installs the dependencies
from `client/package.json`. Set these variables there:

- `VITE_API_URL=https://shipboard-api.vercel.app/api`
- `VITE_DEMO_PASSWORD` to the same value as the API's `DEMO_PASSWORD`, if set.

Redeploy the frontend after setting these variables. Subsequent Django code
changes deploy from the `backend/` root; frontend changes deploy from `client/`.

Vercel Functions are serverless, so SQLite and local files are not durable
production storage. Use the connected PostgreSQL database for app data. For
production, use a unique `DJANGO_SECRET_KEY`, set `DJANGO_DEBUG=false`, and
serve the frontend/API over HTTPS.
