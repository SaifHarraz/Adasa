# 📷 عدسة (Adasa) — عالم التصوير الفوتوغرافي

A dark-mode Arabic photography blog built with React 19 and Vite. *عدسة* (meaning "lens") is a full-featured, RTL content platform covering photography techniques, equipment, lighting, portraiture, and landscape photography — with slug-based article routing, category filtering, and live search.

## ✨ Features

- 🌑 **Dark-Mode First Design** — Deep charcoal backgrounds with orange gradient accents and glassmorphism cards
- 🌐 **Full RTL Arabic UI** — Native right-to-left layout with the Tajawal font family
- 🦸 **Animated Hero Section** — Gradient blob animations, grid background, and stat counters (50+ articles, 10K+ readers, 4 categories, 6 authors)
- 📰 **Blog Page** — Full article grid with category filter tabs and live search (filters by title, excerpt, and category simultaneously)
- 🔗 **Slug-based Routing** — Each article has a clean URL (`/blog/:slug`) with its own detail page
- 📄 **Article Detail Page** — Full-screen hero image, breadcrumb navigation, categorized content sections, and related articles
- 🗂️ **5 Content Categories** — إضاءة (Lighting) · بورتريه (Portrait) · مناظر طبيعية (Landscape) · تقنيات (Techniques) · معدات (Equipment)
- 📧 **Newsletter Subscription** — Email opt-in form with social proof (10,000+ photographers)
- ℹ️ **About Page** — Team profiles, platform values, and a contact/questions section
- 📱 **Responsive Navbar** — Scroll-aware background transition, animated mobile menu with smooth collapse
- 🔝 **Scroll To Top** — Auto-scrolls to top on every route change
- ⚠️ **Custom Error Pages** — 404 (NoPageError) and general error boundary (ErrorPage)
- 📋 **Legal Pages** — Privacy policy and terms of service routes

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React 19** | UI framework |
| **Vite 8** | Build tool and dev server with HMR |
| **React Router DOM v7** | Client-side routing via `createBrowserRouter` |
| **Tailwind CSS v4** | Utility-first styling via `@tailwindcss/vite` plugin |
| **Font Awesome 7** | Icon library (`@fortawesome/fontawesome-free`) |
| **Google Fonts** | Tajawal typeface (Arabic) |
| **ESLint** | Code quality and linting |

## 🚀 Getting Started

### Prerequisites

- Node.js v18 or higher
- npm or yarn

### Installation

```bash
git clone https://github.com/SaifHarraz/Adasa.git
cd Adasa
npm install
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

### Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the Vite development server with HMR |
| `npm run build` | Build for production (output: `dist/`) |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint for code quality checks |

## 📂 Project Structure

```
Adasa/
├── public/                         # Static assets served directly
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx                    # App entry point & React DOM rendering
    ├── App.jsx                     # Router configuration (createBrowserRouter)
    ├── index.css                   # Global styles
    ├── assets/
    │   ├── icon.png                # Brand logo
    │   └── postsData/
    │       └── posts.json          # 28 article records (slug, title, content, category, author, tags...)
    ├── Pages/
    │   ├── Home.jsx
    │   ├── Blog.jsx
    │   ├── BlogDetails.jsx
    │   ├── About.jsx
    │   ├── Privacy.jsx
    │   ├── Terms.jsx
    │   ├── NoPageError.jsx
    │   └── Error.jsx
    └── Components/
        ├── Layout/
        │   ├── Layout.jsx          # Navbar + Outlet + Footer persistent wrapper
        │   ├── Navbar.jsx          # Scroll-aware nav with mobile menu
        │   └── Footer.jsx
        └── Ui/
            ├── Home/
            │   ├── HomeHero.jsx        # Animated hero with stat cards
            │   ├── FeaturedArticles.jsx
            │   ├── HomeDiscover.jsx
            │   ├── RecentArticles.jsx
            │   └── Subscribe.jsx       # Newsletter form
            ├── Blog/
            │   ├── BlogHero.jsx
            │   ├── BlogFilterBar.jsx   # Category tabs + live search input
            │   ├── BlogGrid.jsx        # Filtered article grid
            │   └── RelatedArticles.jsx
            └── About/
                ├── AboutHero.jsx
                ├── OurValues.jsx
                ├── AboutTeam.jsx
                └── AboutHaveQuestions.jsx
```

## 🗺️ Routing Strategy

Routing is configured centrally in `App.jsx` using `createBrowserRouter` from React Router v7, following a **nested routing** pattern:

- A root `Layout` component wraps all child routes, keeping the Navbar and Footer persistent across every page
- Page components (`Home`, `Blog`, `BlogDetails`, etc.) are rendered dynamically inside the layout via `<Outlet />`
- Error handling is managed gracefully with custom error elements — `ErrorPage` for general errors and `NoPageError` for 404s

### Pages & Routes

| Route | Page | Description |
|---|---|---|
| `/` | Home | Hero, featured articles, discover section, recent posts, newsletter |
| `/blog` | Blog | Searchable, filterable article grid |
| `/blog/:slug` | BlogDetails | Full article view with related posts |
| `/about` | About | Team, values, and contact |
| `/privacy` | Privacy | Privacy policy |
| `/terms` | Terms | Terms of service |
| `*` | 404 | Custom not-found page |

## 🗂️ Content

The blog ships with **28 articles** across 5 photography categories, each with full metadata:

`slug` · `title` · `excerpt` · `content` · `category` · `author` · `image` · `date` · `readTime` · `featured` · `tags`