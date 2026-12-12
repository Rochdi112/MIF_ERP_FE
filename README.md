# ERP MIF Maroc — Frontend

React interface for the MIF Maroc intervention and maintenance ERP. It consumes the
REST API in [PFE_ERP_BackEnd_MIF_Maroc](https://github.com/Rochdi112/PFE_ERP_BackEnd_MIF_Maroc).

Built as my final-year engineering project (PFE) at IGA Casablanca, delivered to
MIF Maroc in September 2025.

**Status:** delivered as a project package. It runs locally and in Docker; it has not
been deployed to production.

---

## Screens

| Page | What it covers |
| --- | --- |
| Auth | Login, token refresh, role routing |
| Dashboard | Counts, recent activity, charts |
| Interventions | List, filters, detail, status workflow |
| Equipment | Inventory, criticality, maintenance records |
| Planning | Calendar of scheduled interventions |
| Documents | Controlled upload and download |
| Technicians | Skills, availability, assignment |
| Users | Accounts and role management |
| Profile | Own account settings |
| Help | In-app guidance |

What a user sees depends on their role: `admin`, `responsable`, `technicien` or
`client`, matching the roles enforced by the API.

## Stack

- **React 18** with **TypeScript**
- **Radix UI** primitives with **Tailwind CSS**
- **Vite** for build and dev server
- **Docker** and **Nginx** for serving the build

## Layout

```
src/
├── components/
│   ├── *Page.tsx      one file per screen
│   └── ui/            Radix-based design system components
└── App.tsx            routing and layout shell
```

## Running it

```bash
cp .env.example .env     # set VITE_API_BASE_URL to your backend
npm install
npm run dev              # http://localhost:5173
```

Production build:

```bash
npm run build
docker build -t mif-erp-frontend .
```

The container serves the static build through Nginx; see `nginx.conf`.

## Author

Sabir Rochdi — Casablanca, Morocco
[linkedin.com/in/sabir-rochdi](https://www.linkedin.com/in/sabir-rochdi/) · saberrochdi509@gmail.com
