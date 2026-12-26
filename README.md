# OnDrive

OnDrive — cloud storage by Indo Workspace. This repo holds the OnDrive landing page
(ondrive.indoworkspace.in) and, in time, the web and native code.

## Folder structure

```
OnDrive/
│
├── web/                          <- everything that runs on the web
│   ├── index.html                <- the landing page, served at ondrive.indoworkspace.in
│   ├── 404.html                  <- shown for any missing URL
│   ├── robots.txt                <- tells search engines what to crawl
│   ├── sitemap.xml               <- list of pages, for search engines
│   └── auth/                     <- sign in and account creation
│       ├── login/index.html      <- Sign in page      -> /auth/login/
│       └── signup/index.html     <- Create account page -> /auth/signup/
│
├── native/                       <- the native (Android) app code
│
├── .github/workflows/pages.yml   <- publishes web to GitHub Pages on every push
└── CNAME                         <- custom domain: ondrive.indoworkspace.in
```

## How it is published

The GitHub Actions workflow at `.github/workflows/pages.yml` uploads `web` as the
Pages artifact on every push to `main` that touches it. So:

- `web/index.html` is served at `https://ondrive.indoworkspace.in/`
- any file in `web/` is served at `https://ondrive.indoworkspace.in/<file>`

GitHub Pages source must stay on **GitHub Actions** (Settings → Pages → Build and deployment →
Source). With a custom Actions workflow the `CNAME` file is ignored — the domain is kept in
the Pages settings.

## Style

The landing page uses the same palette and type as indoworkspace.in: Bricolage Grotesque,
Plus Jakarta Sans and Azeret Mono; navy `#0a3d8a`, kesari `#ef7f18`, green `#3f9e2e`;
background `#f7f5f0` with two radial-gradient washes; dark mode included.
