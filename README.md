# Shipboard — team issue tracker

Shipboard is a lightweight issue tracker for small software teams. It combines a
React Kanban workspace with a Django REST API and PostgreSQL database. The

## What it includes

- JWT sign-up/sign-in, token refresh, and project-scoped admin/developer roles.
- Multiple private workspaces with project membership and team invitations.
- Four-stage, drag-and-drop issue board with optimistic updates and persisted
  ordering.
- Bug, feature, and chore issues with Markdown descriptions, priority, assignee,
  and due date.
- Issue comments, status/priority/assignee audit history, search, and filters.
- PostgreSQL analytics for open/resolved bugs, priority totals, and overdue work.
- Seeded demo workspace and one-click demo sign-in.

## Run locally with Docker

Requirements: Docker and the Docker Compose plugin.

```bash
cp .env.example .env
docker compose up --build
```

Open [http://localhost:5173](http://localhost:5173). The API is available at
[http://localhost:8000/api/](http://localhost:8000/api/). Docker Compose starts
PostgreSQL, applies migrations, seeds the demo workspace, and starts both
development servers.

Use **Explore the demo workspace** on the sign-in screen, or sign in with:

- Admin: `demo` / `DemoPass123!`
- Developer: `sam` / `DemoPass123!`

The demo password can be changed through `DEMO_PASSWORD` in `.env`. The seed
command updates the demo users' passwords each time it runs, and the Compose
frontend uses the same value for its one-click demo sign-in.

## Run the services without Docker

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
`CORS_ALLOWED_ORIGINS`. When running without Compose and changing the demo
password, set `VITE_DEMO_PASSWORD` in `client/.env.local` to match the backend's
`DEMO_PASSWORD`.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register/` | Create an account |
| POST | `/api/auth/login/` | Obtain access and refresh JWTs |
| POST | `/api/auth/refresh/` | Refresh an access JWT |
| GET | `/api/auth/me/` | Current account profile |
| GET, POST | `/api/projects/` | List or create project workspaces |
| GET, POST | `/api/projects/{id}/members/` | List or add project members |
| GET | `/api/projects/{id}/analytics/` | Project summary metrics |
| GET, POST | `/api/tickets/` | List/filter or create issues |
| GET, PATCH, DELETE | `/api/tickets/{id}/` | Read, update/move, or admin-delete an issue |
| GET, POST | `/api/comments/?ticket={id}` | List or add issue comments |
| GET | `/api/activity/?project={id}` or `?ticket={id}` | List project or issue audit events |

Ticket filters include `project`, `status`, `priority`, `issue_type`,
`assignee=me`, `assignee=unassigned`, and `search`. A ticket move is persisted
with a `PATCH` containing its `status` and zero-based `order`.

## Roles

- **Project Admin:** create projects, add members, and delete tickets.
- **Developer:** create/update tickets and add comments.
- Every project, ticket, comment, activity, and member endpoint is restricted
  to the authenticated project's members.

## Tests

```bash
cd backend
python manage.py test
```

Frontend production build:

```bash
cd client
npm run build
```

For production, set a unique `DJANGO_SECRET_KEY`, set `DJANGO_DEBUG=false`, use a
managed PostgreSQL database, and serve the frontend/API behind HTTPS. The
included Compose setup is for local development.

## Deploy frontend, API, and database with Vercel

The React frontend and Django API run as separate Vercel projects. PostgreSQL
is provisioned through Vercel's Neon Marketplace integration; the app uses the
standard `DATABASE_URL`, so no Neon-specific code is required.
Vercel requires you to review and accept Neon's Marketplace terms before it can
provision the database. The steps below cover initial database setup and
migration.

- Frontend: [shipboard-eta.vercel.app](https://shipboard-eta.vercel.app/)
- API: [shipboard-api.vercel.app](https://shipboard-api.vercel.app/api/)

### Django API project

1. In Vercel, create a project from this GitHub repository and set its **Root
   Directory** to `backend`. Use the Django/Python framework preset.
2. From the API project, install the **Neon** Marketplace integration and
   create a database on the free plan. Connect it to the API project's
   Production environment so it supplies `DATABASE_URL`.
3. Set these API project environment variables:
   - `DJANGO_SECRET_KEY`: a long, unique random value.
   - `DJANGO_DEBUG`: `false`.
   - `DJANGO_ALLOWED_HOSTS`: `shipboard-api.vercel.app,.vercel.app`.
   - `CORS_ALLOWED_ORIGINS`: `https://shipboard-eta.vercel.app`.
   - `CSRF_TRUSTED_ORIGINS`: `https://shipboard-eta.vercel.app`.
   - `DEMO_PASSWORD`: optional; defaults to `DemoPass123!`.
4. Assign the API project's production domain `shipboard-api.vercel.app`.
   If Vercel assigns a different domain, use that domain in both the API host
   and frontend API URL settings below.
5. Link `backend/` to the API Vercel project and pull its Production variables:

   ```bash
   cd backend
   npx vercel link
   npx vercel env pull .env.production.local --environment production
   ```

   Then apply migrations and seed the demo workspace against the managed
   database:

   ```bash
   set -a
   . ./.env.production.local
   set +a
   python manage.py migrate
   python manage.py seed_demo
   ```

   Keep `.env.production.local` private; never commit it.

### Connect the frontend

In the existing `ship_board` Vercel project (Root Directory `client`), set:

- `VITE_API_URL=https://shipboard-api.vercel.app/api`
- `VITE_DEMO_PASSWORD` to the same value as the API's `DEMO_PASSWORD`, if set.

Redeploy the frontend after setting these variables. Subsequent Django code
changes deploy from the `backend/` root; frontend changes deploy from `client/`.

Vercel Functions are serverless, so SQLite and local files are not durable
production storage. Use the connected PostgreSQL database for app data.

<img width="1325" height="716" alt="Screenshot 2026-12-15 at 22-17-07 Shipboard · Team issue tracker" src="https://github.com/user-attachments/assets/7b93b4a1-3410-47e1-a2a5-683a63bad878" />
<img width="1325" height="716" alt="Screenshot 2026-12-15 at 22-19-07 Shipboard · Team issue tracker" src="https://github.com/user-attachments/assets/f7cd9688-2cd3-4fef-8ba0-0df58c47dcb3" />
<img width="1325" height="635" alt="Screenshot 2026-12-15 at 22-17-38 Shipboard · Team issue tracker" src="https://github.com/user-attachments/assets/d5199ad1-25fb-4aab-ad53-a5558e130423" />

<img width="1325" height="716" alt="Screenshot 2026-12-15 at 22-17-18 Shipboard · Team issue tracker" src="https://github.com/user-attachments/assets/57f59ffb-7f56-4a68-9acb-7f57c00dbf65" />



