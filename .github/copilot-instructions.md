# Portfolio Development Instructions

This is Jaleigh Bemis's professional portfolio, built with Vue 3, Vue Router 4, Vite, JavaScript, and plain CSS. Keep it maintainable and appropriate for entry-level technology and cybersecurity opportunities.

1. Use Vue 3 Single File Components and the Composition API (`<script setup>`) for interactive features; use plain JavaScript rather than introducing TypeScript.
2. Preserve all existing routes (`/`, `/about`, `/portfolio`) and Vue Router history navigation. Keep direct navigation working with the existing `public/_redirects` Netlify file.
3. Preserve the live GitHub REST API integration for public repositories. Do not replace fetched projects with hard-coded data, and retain visible loading, error, and empty states.
4. Prefer existing Vue, Vue Router, Vite, and CSS capabilities. Avoid unnecessary dependencies, complex abstractions, and build-system changes.
5. Respect the original design direction: charcoal and slate surfaces, blue accents, cream text, generous spacing, and a professional, modern appearance with readable contrast.
6. Design mobile-first, with responsive grids, touch-friendly controls, working narrow-screen navigation, and no horizontal overflow at 320px or larger.
7. Use semantic HTML, a logical heading order, keyboard-accessible controls, visible focus indicators, descriptive link labels, and appropriate reduced-motion behavior.
8. Reuse shared styles and components rather than duplicating page layouts. Keep naming clear, code readable, and comments concise and meaningful.
9. Never publish secrets, credentials, or private contact information. Public links must point to real pages; avoid fake forms, invented employer claims, or placeholder project results.
10. Before modifying files, explain the proposed improvement and identify which existing features could be affected. Favor incremental, reversible changes.
11. After changing code, run `npm run build`. Check Home, About, Portfolio, and Contact routes, responsive navigation, GitHub API loading/error/empty states, project filters, and external links.
12. Keep the README current, documenting features, local development, build commands, deployment configuration, and AI-assisted changes.