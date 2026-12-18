# NoteNest — Local Edition

A simple personal notes app built with React and Vite. It uses browser `localStorage`; it does not need a database, API server, account, or email service.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in VS Code.
3. In the terminal run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.

## Deploy to Vercel

1. Create a GitHub repository and upload the contents of this folder.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Click **Deploy**. No environment variables are required.

## Features

- Create, edit, delete, pin, and colour notes
- Tags, tag filters, and live search
- Markdown edit/preview (raw HTML is not enabled)
- Export an individual note or all notes as Markdown
- Print notes / Save as PDF using the browser print dialog
- Updates in another tab of the same browser via the storage event

## Important storage and privacy notes

- Notes are stored in this browser's local storage on this device. Clearing site data/browser storage can permanently remove them. Export backups regularly.
- This version has no login system. Do not use it for confidential, highly sensitive, or regulated information on a shared device.
- It does not provide cross-device sync, multi-user accounts, invitations, or shared diaries. Those require a trusted backend and proper server-side authentication and access control; local storage alone cannot provide that security.
- Markdown is rendered without raw HTML support. Do not paste secrets into notes on a shared computer.

## Assignment note

This edition covers the core notes CRUD, search, tags, pinning, colour cards, Markdown preview, exports, and same-browser multi-tab updates. The original assignment's live cross-device collaboration is not possible without a backend.
