# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

AI Helper is a 3D AI avatar chatbot web app built with Next.js 14 (App Router), React 18, Three.js, and Tailwind CSS. The UI is in Traditional Chinese. There is no database — user state is stored in browser `localStorage`.

### Running the application

- **Install deps:** `npm install` (lockfile: `package-lock.json`)
- **Dev server:** `npm run dev` (starts on port 3000)
- **Build:** `npm run build`

### Key caveats

- There are no lint or test scripts defined in `package.json`. The only scripts are `dev`, `build`, and `start`.
- The OpenAI chat feature (`/api/chat`) requires a valid `OPENAI_API_KEY` in `.env.local`. Without it, chat returns a 500 error with a fallback message. The rest of the app (boot screen, email login, character creator, 3D avatar) works without the key.
- The app flow is: boot screen → email login → system extracting (loads VRM model) → character creator → chat HUD. If a character is already saved in `localStorage`, it skips directly to chat.
- VRM avatar models (~19MB and ~10MB) are served from `public/vrm/`. Initial page load can be slow due to these large assets.
- The `extracting` step has a 6-second safety timer that forces transition to `create` even if the VRM model hasn't finished loading.
- No TypeScript is used; the project is pure JavaScript with `.js`/`.jsx` files under `app/`.
