# NOVA TASKS — Project & Task Management Workspace

A polished, responsive project-management workspace built with **React** and **JavaScript**. NOVA TASKS helps users organize projects, plan tasks, visualize progress, and keep deadlines in view through a clean dashboard and an interactive Kanban board.

> The included workspace starts with sample/demo content so the interface is immediately explorable. All edits are stored locally in the browser on the device being used.

## Repository details

- **Suggested GitHub repository:** `nova-tasks`
- **Repository description:** `A responsive React project and task management workspace with Kanban drag-and-drop, calendar, analytics, bilingual UI, theme switcher, and local backup.`
- **Suggested topics:** `react`, `vite`, `javascript`, `task-management`, `project-management`, `kanban-board`, `dashboard`, `responsive-design`, `localstorage`, `rtl`

## Features

- Overview dashboard with task metrics, completion progress, project progress, and upcoming deadlines.
- Project creation with color identity and progress calculated from linked tasks.
- Task creation, editing, deletion, status and priority selection, descriptions, and due dates.
- Four-column Kanban board: To do, In progress, In review, and Done.
- Native drag-and-drop task movement between Kanban columns.
- Monthly calendar showing task deadlines.
- Analytics view for completion, status distribution, and priority distribution.
- English and Arabic interface with RTL layout support.
- Dark and light appearance modes.
- Search across task titles, descriptions, project names, and tags.
- Status and priority filters on the task board.
- Local persistence with `localStorage`.
- Export a full JSON backup, import a previous JSON backup, and export tasks as CSV.
- Responsive layouts for desktop, tablet, and mobile screens.

## Tech stack

- React
- JavaScript (ES modules)
- Vite
- HTML5
- CSS3
- Lucide React icons
- Browser `localStorage`, File API, Blob downloads, and native HTML drag-and-drop

## Run locally

### Requirements

- Node.js 18 or newer
- npm

### Install and start

```bash
npm install
npm run dev
```

Vite will print a local development URL (usually `http://localhost:5173`). Open it in your browser.

### Production build

```bash
npm run build
npm run preview
```

The production-ready website is generated in the `dist/` folder.

## Deploy to GitHub Pages

1. Create a public GitHub repository named **`nova-tasks`**.
2. Upload the project files from this folder (including `package.json`, `index.html`, `src/`, and `public/`). Do not upload `node_modules/`.
3. In the repository, open **Settings → Pages**.
4. Select **GitHub Actions** as the deployment source.
5. Add a workflow file at `.github/workflows/deploy.yml` with the configuration below.
6. Push the files to the `main` branch. GitHub Actions will build and publish the `dist/` folder.

```yaml
name: Deploy NOVA TASKS to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - name: Install dependencies
        run: npm install
      - name: Build
        run: npm run build
      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## Data and privacy notes

- NOVA TASKS is a **front-end demonstration application**. It does not include a server, user accounts, cloud synchronization, or a remote database.
- Projects and tasks are saved in the current browser's `localStorage`.
- Data stays in that browser profile unless the user exports a backup or clears browser storage.
- A JSON backup can be used to move the workspace to another browser/device.
- The built-in CSV export contains task title, description, project, status, priority, and due date.
- The initial projects and tasks are illustrative sample content. Replace them with real project content before presenting the app as a live client deliverable.

## Project structure

```text
nova-tasks/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── .github/
│   └── workflows/
│       └── deploy.yml
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Credits

Designed and developed as an individual portfolio project by **Merfat**. The project is intended to demonstrate front-end interface design, React component development, responsive layouts, client-side state management, and local data handling.

---

# NOVA TASKS — مساحة لتنظيم المشاريع والمهام

تطبيق ويب لإدارة المشاريع والمهام باستخدام React، يتيح تنظيم العمل من خلال لوحة تحكم، ومشاريع مستقلة، ولوحة Kanban تفاعلية، وتقويم للمواعيد، وتحليلات لمستوى الإنجاز.

## أهم المميزات

- لوحة تحكم تعرض إجمالي المهام والمهام قيد التنفيذ والمكتملة والمشاريع النشطة.
- إنشاء المشاريع وتحديد لون مميز لكل مشروع.
- إضافة المهام وتعديلها وحذفها وتحديد الحالة والأولوية وموعد التسليم.
- لوحة Kanban بأربع حالات مع إمكانية سحب المهام وإفلاتها بين الأعمدة.
- تقويم شهري لعرض مواعيد تسليم المهام.
- صفحة تحليلات لتوزيع المهام والأولويات ومتابعة الإنجاز.
- واجهة عربية وإنجليزية مع دعم اتجاه RTL.
- وضع فاتح ووضع داكن.
- بحث وفلاتر للمهام.
- حفظ البيانات محليًا باستخدام `localStorage`.
- تصدير نسخة احتياطية JSON واستيرادها، وتصدير المهام CSV.
- تصميم متجاوب للكمبيوتر والتابلت والموبايل.

## تشغيل المشروع

يتطلب المشروع Node.js 18 أو أحدث وnpm.

```bash
npm install
npm run dev
```

لإنشاء نسخة الإنتاج:

```bash
npm run build
npm run preview
```

## مستودع GitHub المقترح

- الاسم: `nova-tasks`
- الوصف: `A responsive React project and task management workspace with Kanban drag-and-drop, calendar, analytics, bilingual UI, theme switcher, and local backup.`

**تنبيه:** النسخة الحالية Front-End فقط. البيانات محفوظة داخل المتصفح ولا يوجد تسجيل دخول أو مزامنة سحابية أو Backend.
