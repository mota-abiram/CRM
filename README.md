# Digital Mojo CRM

A sales CRM for an agency team, modelled on GoHighLevel. It manages contacts, a drag-and-drop opportunity pipeline, tasks and appointments on a Firebase backend.

## What it does

- **Dashboard:** pipeline and revenue figures with charts.
- **Contacts:** create, search, filter, bulk delete and CSV import.
- **Opportunities:** Kanban and list views, stages, values, follow-ups, notes and tasks.
- **Tasks:** one view of all tasks, with assignment and due-date indicators.
- **Calendar:** appointments, with Google Calendar access through Google sign-in.
- **Settings:** customise pipeline stages and clean up duplicate records.
- **Command palette and reminders** for quick navigation and follow-ups.
- **Demo mode:** runs on mock data. See [DEMO_MODE.md](DEMO_MODE.md).

## Tech stack

| Layer | Used |
|---|---|
| Frontend | React 19, TypeScript, Vite 6, React Router 7 |
| UI | Tailwind CSS 4, lucide-react, Recharts, react-hot-toast |
| State | Zustand |
| Drag and drop | dnd-kit |
| Data | date-fns, PapaParse (CSV) |
| Backend | Firebase Authentication and Cloud Firestore |
| Hosting | Firebase Hosting or Vercel |

## Project layout

```
src/
  pages/        Dashboard, Contacts, Opportunities, Tasks, Calendars, Settings, auth
  components/   layout, modal, command palette, reminders
  services/     Firebase API layer and mock API
  store/        Zustand store
  lib/          Firebase setup, demo data
  utils/        task permissions, country codes
```

## Running locally

```sh
npm install
npm run emulators   # local Firestore and Auth
npm run dev         # Vite dev server
npm run build       # production build to dist/
```

The Firebase project settings are in `src/lib/firebase.ts`. Replace them to use your own project. On `localhost` the app connects to the local emulators.

## More documentation

- [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)
- [EMULATOR_SETUP.md](EMULATOR_SETUP.md)
