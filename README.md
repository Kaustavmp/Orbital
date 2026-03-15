WorkBranch Orbital
Complete Build Prompt & Specification
Corporate Office Communication Platform · Full-Stack · Adaptive Theme
8
Modules	5
Iterations	38
Members	2
Themes

 
1. Project Purpose & Vision
WorkBranch Orbital is a single shared workspace that replaces internal emails for every person in a corporate office. Every member is connected through one database that monitors projects, tasks, working levels, and individual growth — daily.

The core idea is that no one should need to send an internal email to communicate, assign a task, share a file, or post a notice. Everything flows through WorkBranch.

Problem it solves
•	Internal emails are slow, siloed, and hard to track
•	No single view of what every team member is working on
•	Individual growth and performance are invisible day-to-day
•	Files, tasks, chats, and notices are scattered across separate tools

Core philosophy
•	Single database — one source of truth for all members, tasks, files, and groups
•	Individual growth first — every member has a growth score, visible to all
•	Daily branch monitoring — managers and peers see activity in real time
•	Zero internal email — everything replaced by chat, notices, and tasks

2. Master Build Prompt
Copy and paste the following prompt exactly into any AI coding assistant, Claude, or a developer to build WorkBranch Orbital from scratch.

Prompt begins below

Build a corporate office communication platform called WorkBranch Orbital.
It is a single-page web application (HTML + CSS + JavaScript, no frameworks required) that replaces internal emails for an entire office.

DESIGN SYSTEM:
- Font: Outfit (Google Fonts) for all UI text. Playfair Display italic for all page titles and section headings.
- Theme: Fully adaptive. Use CSS prefers-color-scheme. Light mode uses warm off-white (#F2F1ED) background with white (#FFFFFF) surfaces. Dark mode uses deep slate (#0E0E10) background with #17171A surfaces.
- Accent color: Electric teal (#0B7A75 light / #12A89E dark). Use ONLY for active states, CTAs, selected items, and live indicators.
- Secondary accent: Amber (#C47B1A) for growth scores and warnings.
- All colors must work in both light and dark mode using CSS variables.
- Border radius: 10px for cards, 7px for smaller elements.
- Typography: 14px body, 12px secondary, 11px labels. Font weights: 400 regular, 500 medium, 600 semi-bold, 700 bold.

LAYOUT:
- Full-screen shell: sidebar on left, main content area on right.
- Sidebar: 58px wide collapsed, showing only icons. Expands to 200px on hover with smooth CSS transition (0.22s cubic-bezier). Shows full labels and badges when expanded.
- Sidebar has a brand icon at top (the letter symbol), a wordmark that fades in on hover, navigation items with icons + labels, a separator, project shortcuts, and a current user card at the bottom.
- Main area: 54px topbar with page title (Playfair Display italic), action buttons on right. Below is scrollable content area.

NAVIGATION — 8 modules, all in the sidebar:
1. Home (dashboard)
2. Branch Monitor
3. Tasks (Kanban board)
4. Notices (announcements)
5. Chat
6. Groups
7. Files
8. Members (people directory)

MODULE 1 — HOME DASHBOARD:
- 4 stat cards in a grid: Online Now, Active Tasks, Groups, Team Growth %.
- Clicking each card navigates to the relevant module.
- Top growth performers panel: show top 4 members by growth score with an SVG growth ring per person, their name, role, and skill tags.
- My tasks today panel: list of 4 tasks with checkboxes. Click to toggle done/undone with strikethrough.
- Latest notices panel: show 3 most recent announcements with colored dot, title, author, and time.
- My groups panel: show 3 groups with icon, name, member count, and category tag.

MODULE 2 — BRANCH MONITOR:
- Live badge at top with a pulsing green dot animation.
- 3 stat cards: Members Online, Average Growth Score %, Tasks Completed.
- Full member table with columns: Member (avatar + name + dept), Role, Tasks (done/total), Activity (progress bar), Growth (SVG ring + progress bar + %).
- Each row is clickable and shows a toast with member details.
- Growth ring: SVG circle with a colored arc from 0-100%, score number in center. Color matches member avatar color.
- Activity bar color: green if >= 80%, amber if >= 50%, red otherwise.

MODULE 3 — TASK BOARD (KANBAN):
- Toolbar: filter pills for All / High Priority / Mine. New Task button on right.
- 4 columns: To Do, In Progress, In Review, Done.
- Each column has a colored left stripe, title, and task count badge.
- Task cards: show optional progress bar (teal fill), title, assignee avatar, priority chip, due date.
- Priority chips: High = red tint, Medium = amber tint, Low = green tint.
- Clicking a card shows a toast with task details.
- Each column has an '+ Add task' dashed button at the bottom that opens the task creation modal.
- Filter pills update the column counts and visible cards in real time.

MODULE 4 — NOTICES:
- Stacked announcement cards.
- Each card has a 3.5px colored top accent bar, title (Playfair Display), category badge (colored pill), body text, footer with author avatar + name + dept + time, and emoji reaction buttons.
- Clicking a reaction button toggles it highlighted (teal border + background).
- Categories: Company (blue), Policy (green), IT Notice (amber), Event (purple).

MODULE 5 — CHAT:
- Two-panel layout within main content: channel list on left (195px), conversation on right.
- Channel list: search input at top, sections for Channels (#general, #product, #engineering, #hr-updates, #random), Group Chats (linked to created groups), and Direct Messages (with online status dots).
- Active channel highlighted in teal. Unread count badge in red.
- Conversation: topbar with channel name, description, online count. Scrollable message area. Input area at bottom.
- Messages: avatar + sender name + timestamp + message text. Mine = teal-tinted bubble with teal border. Others = plain text.
- Message input: emoji picker button (inserts random emoji), file attach button (toast), @mention button (toast), textarea (Enter to send, Shift+Enter for newline), Send button.
- Sending a message appends it to the thread instantly with current timestamp.
- Reaction buttons on messages: click to toggle lit state.

MODULE 6 — GROUPS:
- Header with page title and '+ New Group' button.
- Grid of group cards (3 columns).
- Each group card: colored banner background with emoji icon, group name, category tag, description, stacked member avatars (showing up to 4 with -7px overlap, white border), member count + creation date, two action buttons: Group Chat (navigates to chat) and View (shows toast).
- '+ New Group' opens a modal with fields: Group name (required), Description, Category (select: Product/Engineering/HR/Marketing/Leadership/Cross-team), Group Icon (emoji select), and a member selection grid.
- Member selection grid shows all members as clickable chips (avatar + first name). Clicking toggles a selected state (teal border + background). Selected members are stored.
- On submit: new group card appears instantly in the grid. Toast confirms creation with member count.
- New groups also appear in sidebar group chat section in Chat module.

MODULE 7 — FILE SHARING:
- Filter pills: All Files / Docs / Sheets / Images / PDFs.
- Upload zone: dashed border box with upload icon, label, and subtitle. Clicking shows a toast confirming upload.
- File cards grid (3 columns): colored top section with file emoji icon, file name (truncated), uploader avatar + upload date + file size.
- Card background color by type: Docs=blue tint, Sheets=green tint, PDFs=red tint, Images=purple tint.
- Clicking a card shows toast 'Opening filename'.
- Filter pills hide/show cards by file type in real time.

MODULE 8 — MEMBERS:
- Search input (filter by name or role) and department dropdown filter.
- People grid (3 columns).
- Each person card: avatar (with status ring — green=online, amber=away, gray=offline), name, role, department, growth score bar (label + percentage + colored fill bar using member color), two buttons: Message (teal, goes to DM in chat) and Profile (shows toast with stats).
- Hovering a card lifts it with a border color change to teal.

MODALS:
- Semi-transparent backdrop with blur.
- Centered modal card with rounded corners (14px), border, shadow.
- Playfair Display italic title.
- Form fields: styled inputs and selects with teal focus border.
- Cancel and Submit buttons. Submit validates required fields (shows toast if empty).
- Three modal types: New Task, Post Announcement, Create Group (described above).

TOAST NOTIFICATIONS:
- Fixed bottom-right position.
- Dark background (var(--tx)), light text.
- Slides in from bottom, fades out after 2.8 seconds.
- Shows an icon and message string.
- Used for: message sent, task created, file uploaded, group created, nav actions, member info, task detail.

SVG GROWTH RING:
- Pure SVG, no canvas or chart library.
- Circle outline (stroke=var(--s3), 3px), colored arc (stroke=member color, 3px, stroke-linecap=round).
- Arc uses stroke-dasharray with offset so 0% = empty, 100% = full circle.
- Score number rendered as SVG text in center, matching member color.
- Rendered sizes: 44px (dashboard), 40px (branch monitor), 48px (people page optional).

SAMPLE DATA — 9 MEMBERS:
Yash Agarwal (YA, teal #0B7A75, Product Manager, Product, online, 8 tasks/6 done, growth 88%, skills: Strategy/Roadmap/OKRs)
Sara Lee (SL, green #1F7A4A, UX Designer, Product, online, 5/4, 82%, Figma/Research/UI)
Mike Kumar (MK, amber #C47B1A, Frontend Dev, Engineering, away, 10/7, 74%, Angular/RxJS/Tests)
Priya Rao (PR, blue #3B4FC4, Backend Dev, Engineering, online, 9/8, 91%, Node.js/PostgreSQL/APIs)
James Doe (JD, rose #B5394A, HR Manager, HR, online, 4/3, 77%, Hiring/Policy/Culture)
Amy Torres (AT, purple #7C3AED, Marketing Lead, Marketing, offline, 6/3, 65%, Campaigns/Analytics/Copy)
Raj Bose (RB, emerald #047857, Finance Analyst, Finance, online, 3/3, 95%, Forecasting/Excel/Audits)
Kim Lin (KL, pink #BE185D, Data Analyst, Engineering, online, 7/5, 80%, SQL/Python/Dashboards)
Neil Shah (NS, orange #C2410C, DevOps Engineer, Engineering, away, 6/4, 72%, Docker/CI/CD/K8s)

SAMPLE GROUPS (6):
Design Squad (palette emoji, purple, Product) — Sara, Yash, Amy
Backend Guild (gear emoji, blue, Engineering) — Priya, Mike, Neil, Kim
Growth Taskforce (chart emoji, green, Cross-team) — Raj, Amy, Kim
OKR Champions (target emoji, amber, Leadership) — Yash, Priya, James
People & Culture (shield emoji, rose, HR) — James, Amy, Sara
Launch Crew (rocket emoji, teal, Product) — Yash, Sara, Priya, Mike

SAMPLE TASKS (11):
Todo: Finalise Q2 OKR document (YA, high, 30% progress, Apr 20)
Todo: Update employee handbook v3 (JD, medium, 10%, Apr 22)
Todo: Set up onboarding flow (JD, low, 0%, Apr 25)
In Progress: Website redesign landing page (SL, high, 65%, Apr 18)
In Progress: Q2 presentation deck (YA, high, 80%, Apr 19)
In Progress: API performance optimisation (PR, medium, 55%, Apr 21)
In Review: New leave policy document (JD, medium, 90%, Apr 17)
In Review: Sprint 14 test coverage report (MK, low, 95%, Apr 17)
Done: Fix auth bug on production (PR, high, 100%, Apr 15)
Done: Offboard 3 contractors (JD, medium, 100%, Apr 14)
Done: Design system library update (SL, low, 100%, Apr 13)

SAMPLE NOTICES (4):
Company (blue): Q2 Town Hall — Friday 3pm, Conference Hall B — James Doe, 2 hours ago
Policy (green): Updated leave policy effective April 1 — People Ops, Yesterday
IT Notice (amber): Scheduled maintenance Sunday 12am-4am — IT Department, 2 days ago
Event (purple): Team Building Day April 26 — Culture Team, 3 days ago

SAMPLE MESSAGES — #general channel:
Priya Rao 9:14 AM: Good morning! Q2 review deck due Friday EOD.
Mike Kumar 9:21 AM: On it — engineering metrics done by Thursday.
You (Yash) 10:10 AM: Sara, I'll loop in Mike to review mockups tomorrow. [MINE = teal bubble]

SAMPLE FILES (9):
Q2 Review Deck.docx (docs, 2.4 MB, YA, Today)
Financial Model Q2.xlsx (sheets, 1.1 MB, RB, Yesterday)
Leave Policy 2026.pdf (pdfs, 540 KB, JD, 2 days ago)
Brand Guidelines.png (images, 8.2 MB, SL, Mar 12)
Sprint 14 Spec.docx (docs, 720 KB, MK, Mar 11)
Headcount Plan.xlsx (sheets, 330 KB, JD, Mar 10)
Security Audit.pdf (pdfs, 1.8 MB, NS, Mar 9)
Office Photo March.jpg (images, 3.6 MB, AT, Mar 8)
Roadmap 2026.docx (docs, 1.2 MB, YA, Mar 7)

TECHNICAL REQUIREMENTS:
- Pure HTML/CSS/JavaScript. No frameworks, no build tools, no npm.
- Single HTML file, fully self-contained.
- Google Fonts loaded via @import in CSS: Outfit 300-700, Playfair Display 400-600 italic.
- All state managed in plain JS variables and arrays.
- No localStorage, no cookies, no external APIs.
- All theme switching via CSS variables and prefers-color-scheme media query.
- Sidebar expand/collapse via CSS :hover + transition only (no JS toggle needed).
- Modals use opacity + pointer-events + backdrop-filter blur for open/close.
- Page switching via JS: add/remove a CSS class (display:block vs display:none).
- Growth rings rendered as inline SVG strings injected into innerHTML.
- Message sending appends to a JS data object and re-renders the messages div.
- Filter state stored in a JS variable, triggers re-render of relevant grid.
- Toast notifications: one div, position:fixed, opacity transition, auto-hide after 2800ms.

3. Feature Reference Table
Module	Description	Key Detail
Home Dashboard	Personal overview on login. Stats, top performers, today's tasks, latest notices, my groups.	Tasks are checkable. Stat cards navigate to modules.
Branch Monitor	Live table of all 38 members. Tasks done, activity bars, growth score rings.	Pulsing Live Sync badge. Color-coded activity bars.
Task Board	4-column Kanban: To Do, In Progress, In Review, Done.	Filter by All / High Priority / Mine. Progress bars per card.
Notices	Company-wide announcements by category.	Emoji reactions toggle. Colored accent bar per category.
Chat	Channels, group chats, and direct messages.	Type + Enter to send. Reactions on messages. DMs from Members page.
Groups	Create and manage teams with icon, category, and members.	Member chip selector in modal. Each group gets a chat channel.
File Sharing	Upload zone + file grid with type filters.	Filter by Docs / Sheets / Images / PDFs. Shows uploader + size.
Members	Full directory with search and department filter.	Growth score bar per member. Message button opens DM in Chat.


4. Design System Specification
4.1 Typography
UI font	Outfit (Google Fonts) — weights 300, 400, 500, 600, 700. Used for all labels, buttons, body text, nav items, and table content.
Display font	Playfair Display (Google Fonts) — italic style. Used only for page titles, modal titles, and section headings.
Base size	14px body text. 12px secondary. 11px tertiary labels. 22px+ for headings.
Font weights	400 regular, 500 medium, 600 semi-bold, 700 bold. Never use 300 in the UI — too thin for accessibility.

4.2 Color Tokens
--bg	Light: #F2F1ED warm off-white. Dark: #0E0E10 deep slate.
--s1 (surface)	Light: #FFFFFF. Dark: #17171A.
--s2 (surface 2)	Light: #ECEAE4. Dark: #1E1E22.
--s3 (surface 3)	Light: #E2DFD8. Dark: #272730.
--bd (border)	Light: #D8D5CE. Dark: #2A2A32.
--tx (text primary)	Light: #17161A. Dark: #EDECF0.
--t2 (text secondary)	Light: #6B6860. Dark: #8A8894.
--t3 (text tertiary)	Light: #A8A49E. Dark: #4A4856.
--teal (accent)	Light: #0B7A75. Dark: #12A89E. Electric teal. Active states and CTAs only.
--teal-s (teal soft)	rgba(teal, 0.1). Hover backgrounds and selection backgrounds.
--teal-m (teal mid)	rgba(teal, 0.18). Stronger selection states.
--amber	Light: #C47B1A. Dark: #D4901E. Growth scores and warnings.
--rose	Light: #B5394A. Dark: #E0485A. High priority and error states.
--green	Light: #1F7A4A. Dark: #28A462. Low priority and success states.
--indigo	Light: #3B4FC4. Dark: #5B70E8. Used for Priya Rao and engineering color.

4.3 Sidebar Behaviour
The sidebar is the signature interaction of WorkBranch Orbital. It starts collapsed at 58px showing only icons. On CSS :hover it transitions to 200px wide, revealing labels and badges. This requires no JavaScript.

.aside {
  width: 58px;
  transition: width 0.22s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
}
.aside:hover { width: 200px; }
.nav-lbl { opacity: 0; transition: opacity 0.18s; }
.aside:hover .nav-lbl { opacity: 1; }

4.4 Adaptive Theming
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0E0E10;
    --s1: #17171A;
    --teal: #12A89E;
    /* ... all tokens redefined ... */
  }
}

All CSS throughout the app must reference only var(--token) values. No hardcoded colors except for member avatar colors and file type tints, which are intentionally static.

5. Data Schema
5.1 Member Object
{
  av: 'YA',               // initials string
  c: '#0B7A75',           // avatar hex color
  name: 'Yash Agarwal',
  role: 'Product Manager',
  dept: 'Product',
  st: 'online',           // 'online' | 'away' | 'offline'
  tasks: 8,               // total tasks assigned
  done: 6,                // completed tasks
  growth: 88,             // growth score 0-100
  sk: ['Strategy', 'Roadmap', 'OKRs']  // skill tags
}

5.2 Task Object
{
  col: 'inprog',          // 'todo' | 'inprog' | 'review' | 'done'
  title: 'Task title',
  av: 'YA',               // assignee initials
  c: '#0B7A75',           // assignee color
  p: 'high',              // 'high' | 'medium' | 'low'
  prog: 65,               // progress 0-100 (0 = no bar shown)
  due: 'Apr 18'
}

5.3 Group Object
{
  ico: '🚀',
  name: 'Launch Crew',
  desc: 'Product release coordination',
  members: ['YA', 'SL', 'PR', 'MK'],  // initials array
  color: '#0B7A75',
  tag: 'Product',
  created: 'Feb 15'
}

5.4 Message Object
{
  av: 'PR',
  c: '#3B4FC4',
  name: 'Priya Rao',
  time: '9:14 AM',
  text: 'Good morning! Q2 deck due Friday.',
  rxns: ['👍 4', '🙌 2'],  // reaction strings with counts
  mine: false              // true = render as teal bubble
}

6. Key Component Recipes
6.1 Growth Ring SVG
Render as an inline SVG string using this formula:
function ring(pct, color, sz = 44) {
  const r = 16, cx = sz/2, cy = sz/2;
  const circ = 2 * Math.PI * r;
  const fill = circ * (pct / 100);
  return `<svg width='${sz}' height='${sz}' viewBox='0 0 ${sz} ${sz}'>
    <circle cx='${cx}' cy='${cy}' r='${r}' fill='none'
      stroke='var(--s3)' stroke-width='3'/>
    <circle cx='${cx}' cy='${cy}' r='${r}' fill='none'
      stroke='${color}' stroke-width='3'
      stroke-dasharray='${fill} ${circ}'
      stroke-dashoffset='${circ/4}'
      stroke-linecap='round'/>
    <text x='${cx}' y='${cy+4}' text-anchor='middle'
      font-size='9' font-weight='700' fill='${color}'
      font-family='Outfit,sans-serif'>${pct}</text>
  </svg>`;
}

6.2 Page Navigation
function go(id, el) {
  document.querySelectorAll('.page')
    .forEach(p => p.classList.remove('on'));
  document.querySelectorAll('.nav-btn')
    .forEach(n => n.classList.remove('on'));
  document.getElementById('page-' + id).classList.add('on');
  if (el) el.classList.add('on');
  document.getElementById('pttl').textContent = TITLES[id];
  // Remove badge on navigation
  const b = el && el.querySelector('.nav-badge');
  if (b) b.style.display = 'none';
  // Render page content
  if (id === 'branch') renderBranch();
  if (id === 'tasks')  renderKanban();
  // ... etc
}

6.3 Toast Notification
let toastTimer;
function toast(msg, ico = '✓') {
  const el = document.getElementById('tst');
  document.getElementById('tmsg').textContent = msg;
  document.getElementById('tico').textContent = ico + ' ';
  el.classList.add('on');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('on'), 2800);
}

/* CSS */
.toast { opacity: 0; transform: translateY(7px); transition: .22s; }
.toast.on { opacity: 1; transform: translateY(0); }

6.4 Modal Open / Close
function openModal(type) {
  // populate modal title and body based on type
  document.getElementById('ov').classList.add('on');
  setTimeout(() => document.getElementById('fi-title').focus(), 130);
}
function closeModal() {
  document.getElementById('ov').classList.remove('on');
}
// Close on backdrop click:
function ovClick(e) {
  if (e.target === document.getElementById('ov')) closeModal();
}

/* CSS for modal */
.overlay { opacity: 0; pointer-events: none; backdrop-filter: blur(5px); transition: .2s; }
.overlay.on { opacity: 1; pointer-events: all; }
.modal { transform: scale(.95) translateY(6px); transition: .22s; }
.overlay.on .modal { transform: scale(1) translateY(0); }

7. Suggested Next Features
Daily check-in	A morning prompt for each member to log mood (emoji scale), focus area (one sentence), and blockers. Appears as a banner on the Dashboard.
Personal growth journal	A private per-member journal with weekly reflection entries, skill progress self-rating, and visible growth history chart.
Meeting scheduler	Calendar view with room booking. Members can propose a meeting, invite attendees from the Members list, and set an agenda.
File preview	Click a file card to open a full-screen preview overlay with basic document viewer for PDFs and image viewer for photos.
Notification bell	A bell icon in the topbar that opens a dropdown of recent activity across all modules — new tasks assigned, new messages, new notices.
Search overlay	Global search with Cmd+K shortcut. Searches across members, tasks, files, groups, and notices simultaneously with instant results.
Reactions analytics	A panel in Notices showing which announcements got the most reactions and which staff engaged, giving HR insight into communication reach.
Export to PDF	One-click export of the Branch Monitor table as a PDF report for weekly management review.

8. Quick Start Checklist
Follow this order when building WorkBranch Orbital from scratch:

•	Set up the HTML shell: sidebar + main layout using CSS flexbox
•	Define all CSS variables for both light and dark mode
•	Import Outfit and Playfair Display from Google Fonts
•	Build the sidebar with icon buttons and hover expand behaviour
•	Build the topbar with page title and action buttons
•	Create the page switching system with JS go() function
•	Paste in all sample data arrays (MEMBERS, KTASKS, GROUPS, ANNS, MSGS, FILES_DATA)
•	Build and test each module in order: Dashboard → Branch Monitor → Tasks → Notices → Chat → Groups → Files → Members
•	Add the modal system (task / announce / group)
•	Add the toast notification system
•	Test all filter interactions (kanban filter, file filter, people search/filter)
•	Test dark mode by enabling it in system settings
•	Final pass: verify all teal active states, growth rings, progress bars, and reaction toggles
