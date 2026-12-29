# Clone Hackathon Round 1 proposal

Team Hana Codes · Clone Hackathon by haX baby

Team Hana Codes (Rudhra Karthikeyan, team leader, and Sabeena Parveen M, VSB Engineering College, Karur) will rebuild a production web app in 72 hours with React, Supabase and Vercel, using the same stack we have already shipped live projects on. Round 1 closes Dec 30, 2026 at 11:59 PM IST.

## Proposal: how we would rebuild a software product in 72 hours

We would spend the first 6 hours mapping the product before writing code, then build in thin, working slices so that something deployable exists from hour 12 onward. The real product is only revealed on 3 Jan, so we show our approach on Trello, a product with the kind of hard parts the judges care about: drag and drop, nested data, state that must survive a refresh, and many edge cases.

**Scope for the 72 hours (Trello example)**

- Sign up, log in and log out, with each user seeing only their own boards
- Boards page: create, rename, star and delete boards
- Board view: lists and cards, add, edit, archive, and reorder both by drag and drop, across lists too
- Card detail panel: description, labels, due date, checklist with progress, and comments
- Search and label filter on a board
- Deep links: opening a card changes the URL, so a refresh or a shared link reopens the same card
- Pixel-close layout on desktop and a usable layout on mobile

**What we leave out on purpose:** payments, team workspaces, email notifications and third-party integrations. We name these early so we spend the time on accuracy instead.

## Architecture and component structure

The app is a single-page React app talking directly to Supabase, with row-level security doing the access control, so there is no custom server to build or deploy.

- **Frontend:** React 18 with Vite, deployed on Vercel from GitHub
- **Backend:** Supabase Postgres, Supabase Auth, row-level security policies on every table, Supabase Realtime for live updates
- **Data model:** boards, lists, cards, labels, card\_labels, checklist\_items, comments. Each list and card has a fractional position number, so moving one card updates one row instead of renumbering the whole list.

Component tree:

- App, with routing and an auth gate
  - BoardsPage, with BoardTile and CreateBoardDialog
  - BoardPage, with BoardHeader, FilterBar and a ListColumn per list
    - ListColumn holds CardItem and AddCardComposer
  - CardDetailPanel, opened from the URL, with Description, Labels, DueDate, Checklist and Comments
  - Shared UI: Button, Modal, Popover, Avatar, Toast, all written from scratch with Tailwind

## State management approach

We keep three kinds of state apart, because mixing them is where clones usually break.

- **Server state** (boards, lists, cards) lives in a TanStack Query cache, one query per board. Every change is an optimistic update: the screen moves first, the save goes to Supabase, and on failure we roll back and show a toast.
- **UI state** (drag in progress, open menus, filters) lives in a small Zustand store and is never saved.
- **URL state:** the open board and card live in the route, for example /b/:boardId/c/:cardId, so refresh, back button and shared links all behave like the original.
- **Persistence:** everything is saved in Postgres. Unsaved drafts, such as a half-typed card title, are kept in localStorage so a refresh does not lose them.
- **Live updates:** Supabase Realtime pushes other sessions’ changes into the same cache. If two edits clash, the newer one wins, using an updated\_at time on each row.

**Edge cases we test before submitting:** empty board and empty list states, very long titles, dropping a card back where it started, dragging while offline, deleting a list that still has cards (asks first), a slow network (loading skeletons), and keyboard use for the main actions.

## Technology stack

| Layer | Choice | Why |
| --- | --- | --- |
| UI | React 18, Vite, JavaScript | The stack we ship fastest in |
| Styling | Tailwind CSS | Fast to match a reference design pixel by pixel |
| Drag and drop | dnd-kit | Accessible, works with touch and keyboard |
| Server state | TanStack Query | Caching and optimistic updates with rollback |
| UI state | Zustand | Small and simple |
| Backend | Supabase (Postgres, Auth, RLS, Realtime) | Used in our live projects already |
| Icons | Lucide | Open icons, so no copied assets |
| Hosting | Vercel | Deploy on every push |

## 72-hour plan and roles

1. Hours 0 to 6: study the product, list every screen, flow and state (empty, loading, error), design the schema, set up the repo, Supabase project and first Vercel deploy.
2. Hours 6 to 24: auth, boards, lists and cards working end to end, with no styling polish yet.
3. Hours 24 to 42: drag and drop with optimistic saves, card detail panel, deep links.
4. Hours 42 to 56: pixel pass against the original, screen by screen, plus the mobile layout.
5. Hours 56 to 66: edge cases from the list above, bug fixing, Realtime.
6. Hours 66 to 72: final deploy, README, short demo video, AI use note.

**Roles:**

- **Rudhra Karthikeyan (team leader, data and logic):** owns the database schema, Supabase auth and row-level security, state management with optimistic saves, the drag-and-drop logic, Realtime, and deployment.
- **Sabeena Parveen M (UI and quality):** owns the shared UI kit (buttons, modals, popovers, toasts), the boards page and card detail panel layouts, the screen-by-screen pixel pass against the original, the mobile layout, the edge-case test checklist, and the demo video and README screenshots.
- **Together:** the hour 0 to 6 product mapping, code review of each other’s work, and the final test run before submission.

## Rules we follow

- Everything is built from scratch: no scraped code, no ripped bundles, no copied logos, images or fonts from the original. We use our own placeholder name and open icons.
- We use AI coding assistants (Claude) and disclose it here and in the README. We review every line and can explain all of it.

## GitHub and shipped projects

**GitHub:** github.com/karthirud6-hue

1. **Hiroba (広場), hiroba.vercel.app:** full-stack personal platform for parking ideas, running Python in the browser and studying Japanese. React, Vite, Supabase Auth with row-level security, Gemini API, Pyodide, installable as a PWA.
2. **ResolveAI Smart Complaint Management, smart-complaint-management-omega.vercel.app:** built in a 24-hour hackathon. Role-based dashboards, live SLA warnings, priority scoring and escalation, on React, Tailwind and Supabase with storage and RLS.
3. **Midoria, karthirud6-hue.github.io/MIDORIA:** carbon footprint coach that turns everyday habits into a visual report with AI tips. HTML, CSS, JavaScript on GitHub Pages.
