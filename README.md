# Random Avatar Generator

A simple React app that creates random avatars using the DiceBear API.

Users can:
- choose an avatar style,
- generate a new random avatar,
- preview it instantly,
- download the avatar as an `.svg` file.

## How the app works

This project is built with React and has a small component structure:

- `src/index.js` mounts React to the page using `createRoot`.
- `src/App.js` renders the main `Avatar` component.
- `src/components/Avatar.jsx` contains the avatar logic and UI.
- `src/css/random.css` contains all custom styles for the component.

### Avatar generation flow

In `Avatar.jsx`:

1. `sprite` state stores the selected avatar style (for example: `bottts`, `pixel-art`).
2. `seed` state stores a random number used by DiceBear.
3. `getAvatarUrl()` builds the API URL:

	`https://api.dicebear.com/9.x/{style}/svg?seed={seed}`

4. The `<img>` tag uses this URL as `src` to display the avatar.
5. Clicking **Next** changes the seed and updates the avatar preview.
6. Clicking **Download** fetches the same URL and saves the result as an SVG file.

## API used

- Provider: DiceBear
- Endpoint format: `https://api.dicebear.com/9.x/<style>/svg?seed=<value>`

Styles currently used in this app:
- `avataaars`
- `pixel-art`
- `bottts`
- `identicon`
- `initials`
- `fun-emoji`
- `adventurer`

## Project structure

```
avatarapp/
├─ public/
├─ src/
│  ├─ components/
│  │  └─ Avatar.jsx
│  ├─ css/
│  │  └─ random.css
│  ├─ App.js
│  └─ index.js
├─ package.json
└─ README.md
```

## Getting started

### 1) Install dependencies

```bash
npm install
```

### 2) Run in development

```bash
npm start
```

Open `http://localhost:3000` in your browser.

### 3) Build for production

```bash
npm run build
```

## Available scripts

- `npm start` - start development server
- `npm run build` - create production build
- `npm test` - run tests
- `npm run eject` - eject CRA config (irreversible)

## Notes

- If changes do not appear, do a hard refresh (`Ctrl + F5`).
- If avatar requests fail, check internet connection and DiceBear API availability.
