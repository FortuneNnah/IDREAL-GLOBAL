# IDREAL Global Consult

IDREAL Global Consult is a responsive job marketplace and recruitment administration interface built with React and Vite. It allows visitors to search job listings, explore job categories, view opportunity details, create an account, and submit contact requests. It also includes a browser-based administrator console for managing job listings.

## Features

- Featured and searchable job listings
- Category, location, workplace, employment type, and experience filters
- Job detail pages
- Save-job interactions
- Job seeker and employer account screens
- Sign-in and password recovery interfaces
- Contact form validation and confirmation state
- Administrator dashboard with job metrics
- Job creation, editing, preview, publish, pause, resume, and delete workflows
- Draft and published job status management
- Responsive desktop and mobile layouts

## Tech Stack

- React 19
- React DOM 19
- Vite 8
- JavaScript (ES modules and JSX)
- CSS
- ESLint 10
- Browser APIs

The project does not currently use a UI framework, routing library, backend, database, or external API. Navigation uses the browser History API and application state is managed with React hooks.

## Project Structure

```text
src/
  App.jsx              Application routes and public-facing pages
  App.css              Application and administrator component styles
  index.css            Global styles
  main.jsx             React entry point
  Components/          Shared layout and form components
  Pages/               Sign-in, contact, and administration pages
  data/
    categories.js      Job category names and URL slugs
    jobs.js            Seed jobs and localStorage data helpers
public/                Static public assets
```

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open the local URL displayed by Vite, usually `http://localhost:5173`.

### Production Build

```bash
npm run build
```

The compiled application is written to the `dist/` directory.

### Preview the Build

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

## Main Routes

| Route | Description |
| --- | --- |
| `/` | Home page |
| `/jobs` | Job search and listings |
| `/jobs/:id` | Job details |
| `/signin` | Sign-in page |
| `/signup` | Account creation |
| `/forgot-password` | Password recovery |
| `/dashboard` | Job seeker dashboard |
| `/employer/dashboard` | Employer dashboard |
| `/contact` | Contact form |
| `/admin` | Administrator dashboard |
| `/admin/jobs` | Job management |
| `/admin/jobs/new` | Create a job |
| `/admin/jobs/:id/edit` | Edit a job |

## Administrator Demo

The sign-in page uses an administrator role check for the following demo email:

```text
admin@idreal.com
```

The password is not sent to a backend and only needs to pass the form's required-field validation. Signing in with that email stores `administrator` in `localStorage` and opens the administration console.

## Data and Storage

Job and role data is currently stored in the browser:

- Jobs are stored under the `idreal_jobs` localStorage key.
- The active role is stored under the `idreal_role` localStorage key.
- Seed jobs are provided by `src/data/jobs.js` when no saved jobs are available.
- Role state can be cleared by signing out from the administrator console.

This is a frontend prototype. Authentication, contact submission, account onboarding, saved jobs, applications, and administration records are not connected to a server.
