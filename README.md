# Folio — React Notes Management Application

Folio is a clean, responsive, local-first notes management web application built with **React**, **Vite**, **React Router**, and **Local Storage**.

## Features

- **Create, View, Edit, Duplicate & Delete Notes** with undo toast notifications on delete and archive actions
- **Local Storage Persistence** via a custom `useLocalStorage` hook with cross-tab synchronization
- **Search, Filter & Sort** across title, content, categories, and tags (with URL query params for shareable filters)
- **Pin & Archive Workflows** to keep priority notes on top and older notes neatly tucked away
- **Rich Markdown-Lite Formatting** including headings, bold, italic, bullet lists, quotes, inline/fenced code, safe links, and **interactive checklists** you can toggle directly in reading view
- **Paper Tint Palette & Dark Mode** with accessible contrast in both light and dark themes
- **Grid & List View Modes** persisted across reloads
- **Categories & Tags Management** with live counts and dedicated overview route
- **JSON Backup & Restore** (export all notes, import merge/replace, or reset to starter notes) plus per-note Markdown (`.md`) download
- **Keyboard Shortcuts**:
  - `/` or `Ctrl/Cmd + K` — focus search
  - `Alt + N` — create a new note
  - `Ctrl/Cmd + S` — save note inside the editor
  - `Esc` — close open dialogs or mobile drawer
- **Responsive Design** with a collapsible slide-over navigation drawer on smaller screens

## Tech Stack

- **React 18** (Hooks: `useState`, `useEffect`, `useMemo`, `useCallback`, `useRef`, `useContext`)
- **Vite 6**
- **React Router 7** (`BrowserRouter`, `Routes`, `Route`, `NavLink`, `useParams`, `useSearchParams`, `useNavigate`)
- **Vanilla CSS** with custom properties, CSS Grid, Flexbox, and dark mode tokens
- **Lucide React** for crisp minimal icons

## Project Structure

```text
src/
├── components/
│   ├── BackupModal.jsx
│   ├── ConfirmModal.jsx
│   ├── EmptyState.jsx
│   ├── Layout.jsx
│   ├── NoteCard.jsx
│   ├── NoteContent.jsx
│   ├── NoteForm.jsx
│   ├── SearchFilterBar.jsx
│   ├── Sidebar.jsx
│   └── ToastContainer.jsx
├── context/
│   ├── NotesContext.jsx
│   └── ThemeContext.jsx
├── hooks/
│   ├── useDebounce.js
│   ├── useKeyboardShortcuts.js
│   ├── useLocalStorage.js
│   └── useNotes.js
├── pages/
│   ├── CategoriesPage.jsx
│   ├── CreateNotePage.jsx
│   ├── EditNotePage.jsx
│   ├── NoteDetailPage.jsx
│   ├── NotesPage.jsx
│   └── NotFoundPage.jsx
├── styles/
│   └── index.css
├── utils/
│   ├── dateUtils.js
│   ├── noteUtils.js
│   └── seedData.js
├── App.jsx
└── main.jsx
```

## Routes

| Route | View |
| --- | --- |
| `/` | All Notes (search, filter, sort, pinned section, grid/list toggle) |
| `/new` | Create a new note |
| `/notes/:id` | Note reading view with interactive checklist & actions |
| `/notes/:id/edit` | Edit an existing note |
| `/pinned` | Pinned notes |
| `/categories` | Manage categories & browse tags with counts |
| `/archive` | Archived notes (restore or permanently delete) |
| `*` | Not found fallback |

## Getting Started

```bash
# Install dependencies
npm install

# Start the Vite development server
npm run dev

# Build for production
npm run build

# Preview the production build locally
npm run preview
```

## Submission Checklist

1. Initialize Git, commit your code, and push to a public GitHub repository.
2. Add screenshots or a short demo clip to your repository or LinkedIn post.
3. Submit your GitHub repository link and LinkedIn post link on your dashboard.

