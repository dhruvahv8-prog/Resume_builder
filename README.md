# CNP EXPORT — Professional Resume Studio

A responsive React + TypeScript + Vite resume builder developed against the CNP EXPORT project brief.

## Requirements
- Node.js 20 or newer
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (normally http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Included
- Landing page, workspace, template gallery, editor and about page
- Ten distinct resume layout treatments
- Guided resume editor with repeatable education, experience, projects and certifications
- Live resume preview, template switching, accent colour and font customization
- Browser autosave and saved resume library
- PDF through browser print (choose “Save as PDF”), DOCX, TXT and HTML downloads
- Local writing helper and job-description keyword comparison
- Responsive desktop and mobile layout

## Important implementation notes
- Resume data and saved resumes are stored in the current browser's localStorage. They are not synced across devices and there is no account/authentication backend in this release.
- The writing helper and job keyword analyzer run locally. They are not connected to a hosted AI model. Connect a secure server-side AI endpoint before describing these as cloud AI features.
- PDF uses the browser print engine; choose A4 paper and enable background graphics if you want template accent treatments. The browser's print dialog controls the final PDF.
- DOCX is generated as a standards-based editable Word document. It prioritizes readable content and typography; exact visual parity with every PDF template is not guaranteed.
- For production deployment, add authentication, encrypted server-side storage, privacy/retention controls, server-side AI integration, automated export tests and accessibility review.


## Visual design palette
The interface uses the Forest / Ivory palette inspired by the supplied reference: 60% warm ivory (`#E9E9DF`), 30% charcoal (`#191B19`), and 10% deep forest green (`#0D3825`), with forest green (`#2F5942`) as the landing-page hero surface.
