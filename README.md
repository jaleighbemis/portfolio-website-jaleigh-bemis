# Jaleigh Bemis | Professional Portfolio

A responsive professional portfolio built with **Vue 3**, **Vue Router**, **Vite**, **JavaScript**, and plain **CSS**. The website presents my background, technical skills, and public GitHub projects.

## Pages
- **Home**: introduction, strengths, and links to explore my work
- **About**: education, professional background, technical skills, and career interests
- **Projects**: live repositories pulled from the GitHub REST API with search, language filters, sorting, and loading/error/empty states
- **Contact**: links to my public GitHub profile and project listings

## Run locally
Requires Node.js and npm.

```bash
npm install
npm run dev
```

## Verify and build
```bash
npm run build
npm run preview
```

## Deployment
Deploy to Netlify with build command `npm run build` and publish directory `dist`. The `public/_redirects` file provides a fallback for Vue Router history-mode routes.

## GitHub integration
The Projects page requests public repositories from `https://api.github.com/users/jaleighbemis/repos?sort=updated&per_page=100`. No API key is required. The API may be rate-limited; visitors can retry after a temporary error. The page displays only non-fork public repositories returned by GitHub.

## Phase III: AI-assisted improvements
This update was planned and implemented with AI assistance under project-specific guidance in [`.github/copilot-instructions.md`](.github/copilot-instructions.md). I reviewed the original components before changing them and retained the existing routes, GitHub API integration, and Netlify SPA redirects.

Meaningful updates:
1. A modernized responsive dark visual system, with improved homepage, typography, and card layouts.
2. An upgraded GitHub Projects page with searchable, sortable, language-filtered repository cards and retryable API errors.
3. A new Contact page, expanding the existing router without replacing earlier pages.
4. Better navigation and accessibility, including a small-screen menu, skip link, visible keyboard focus, and reduced-motion support.

## Final checks before submitting
- Run `npm run build` and test Home, About, Projects, and Contact routes on desktop and mobile.
- Check that projects load from GitHub, filters work, and the earlier AI-assisted Palia Mining Scorer repository appears publicly. Publish or rename it if needed.
- Verify the Netlify URL, take before-and-after screenshots, and add URLs and a short reflection in Canvas.

**Author:** Jaleigh Bemis
