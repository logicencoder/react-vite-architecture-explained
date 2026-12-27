# ⚛️ React + Vite Architecture, Explained in Plain English

This is an explanation of the React + Vite architecture: how such a project is built, what each part does and how the parts work together.

You ran one command, a dozen files appeared out of nowhere, and now you're staring at them wondering what any of it actually does. This README walks through every single file and folder: what it is, why it exists, and how they all talk to each other. No assumed knowledge. No skipping the obvious stuff.

It goes from the whole to the details. First the whole project in one picture, then its four parts one by one, and then what happens when you install, start, click and publish. The pictures further down are cut out of the big one, so you always know where you are.

All of it is also on one interactive page: download [index.html](index.html) and open it in a browser. It works offline.

---

## The whole project in one picture

<a href="pictures/0-whole-project-light.png"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/0-whole-project-dark.png">
  <img src="pictures/0-whole-project-light.png" width="100%" alt="You write files, the tools prepare them, and the result is a running page or a finished website">
</picture></a>

Read the upper half from left to right. You write files. Vite takes them, translates them and adds the libraries they use. What comes out depends on what you asked for: a page running on your own computer while you work, or a folder with the finished website when you want to publish it.

Next to these three parts there is a fourth one, a few files with rules that say how the tools should behave. The lower half shows the same parts at work, step by step. The colours stay the same everywhere: **orange** is what you write, **blue** are the tools, **green** is the result and **grey** are the rules.

---

## First things first: what even are React and Vite?

Before anything else, let's get this straight, because most tutorials just assume you know.

### React

React is a **JavaScript library** that started at Facebook (now Meta). A library, not a framework. The difference matters: a framework tells you how to structure your whole app and makes decisions for you. A library is more like a tool you pick up and use for one specific job. React's job is **building user interfaces**.

The way it works is simple in concept: instead of manually updating the webpage every time something changes, you describe what the page *should look like* based on your data, and React figures out what actually needs to update. Click a button, a number goes up, and React finds that one number on the page and changes just that. Nothing else reloads. Nothing else flickers. That's the whole idea.

It lets you build your UI out of small reusable pieces called **components**. A button is a component. A header is a component. A whole page can be a component. You build them separately and put them together.

### Vite

Vite (pronounced *"veet"*, it's French for "fast") is a **build tool**. It's not part of your app, and your users never download it. It's a developer tool that sits between you and the browser.

Here's the problem it solves: browsers don't understand TypeScript or JSX (the HTML-looking syntax React uses). They only understand plain JavaScript. So someone needs to take your `.tsx` files, turn them into regular JavaScript, bundle everything together, and serve it to the browser. That's Vite's job. It also runs a local development server at `localhost:5173` and updates the browser every time you save a file, no manual refresh needed.

> **So to summarise:** React builds the UI. Vite translates and serves it. You need both.

---

## Part 1: what you write

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/1-you-write-dark.png">
  <img src="pictures/1-you-write-light.png" width="398" alt="The files you write: index.html, main.tsx, App.tsx and components, styles, and the public folder">
</picture>

This is the part that is yours. Out of the five boxes you will spend almost all your time in the third one. The first two are set up once and then left alone.

### `index.html`

The browser's starting point. This file is almost completely empty, and that's intentional. What matters in it are two lines: an empty div with the id `root`, and a script tag that loads `main.tsx`.

```html
<body>
  <div id="root"></div>
  <!--  ↑ completely empty right now. React will fill it. -->

  <script type="module" src="/src/main.tsx"></script>
  <!--  ↑ this loads the next step -->
</body>
```

It is also the place for the title on the browser tab, the language of the page, the icon and the description for search engines.

### `src/`

This is where you actually work. Everything here goes through Vite before the browser sees it. TypeScript becomes JavaScript. JSX becomes regular function calls. Multiple files get bundled together.

```
src/
├── main.tsx        ← the bridge between index.html and React
├── App.tsx         ← your root component, the start of your UI
├── App.css         ← styles for App.tsx
├── index.css       ← global styles applied to the whole page
├── assets/         ← pictures you import in your components
└── components/     ← you create this folder yourself
    ├── Header.tsx
    └── Button.tsx
```

Every component you build, every hook you write, every stylesheet you create goes in here. This is your world.

### `src/main.tsx`

This file has exactly one job: find that empty div and mount your React application inside it.

```tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.tsx'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

`createRoot` takes the div and hands control of it to React. From this moment, React owns everything inside that div. The name `root` has to be the same here and in `index.html`, otherwise nothing appears.

The `!` after `getElementById` is TypeScript syntax. It tells TypeScript "this element definitely exists, don't warn me about it being null."

`StrictMode` is a wrapper that only does anything in development. It runs some extra checks to help you find bugs early, and one of them is drawing every component twice, so don't be surprised when something in your console shows up two times. It has no effect on the finished website.

### `src/App.tsx` and `src/components/`

This is what actually gets drawn into the div. `App` is your root component, the trunk of the tree. Every other component you build will either live directly inside `App.tsx`, or inside something that `App.tsx` uses.

```tsx
import { useState } from 'react'

function App() {
  const [count, setCount] = useState(0)
  // useState creates a piece of memory that React tracks.
  // When it changes, React runs this component again.

  return (
    <div>
      <h1>Hello World</h1>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>
    </div>
  )
}

export default App
```

When the page grows, you create the `components/` folder and put each piece into its own file: `Header.tsx`, `Button.tsx` and so on. Then you import them where you need them.

### `src/*.css`

Colours, sizes and layout. `index.css` is meant for the whole page and `App.css` for `App`. That split is only for your own order. Once a CSS file is imported, its rules apply everywhere on the page.

### `public/`

Files you put here go straight to the browser untouched. Vite doesn't translate or process them at all, they just get copied to the final build as they are.

You reference these files with a leading slash directly in your code, no import statement needed:

```jsx
<img src="/logo.png" />
<link rel="icon" href="/favicon.svg" />
```

Use this folder for things like your favicon, a logo that needs to be at a predictable URL, or a `robots.txt` file. Anything where you need the file to keep its exact original filename. Pictures that belong to a component go to `src/assets/` and are imported instead.

---

## Part 2: what the tools prepare

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/2-tools-prepare-dark.png">
  <img src="pictures/2-tools-prepare-light.png" width="398" alt="package.json lists the libraries, npm install downloads them into node_modules, and Vite uses them to translate your files">
</picture>

From top to bottom it is one chain. `package.json` says what is needed, `npm install` downloads it into `node_modules/`, and Vite takes it from there and joins it with your files.

### `package.json`

This is the list of everything your project needs. It tells npm (the package manager) two things: which libraries to install, and what commands you can run.

When you type `npm run dev`, npm opens this file, finds the `"dev"` script, sees it says `"vite"`, and runs Vite. That's the entire chain. Without this file nothing works, because npm doesn't know what your project is or what to do with it.

```jsonc
"scripts": {
  "dev":   "vite",                  // starts localhost:5173
  "build": "tsc -b && vite build"   // checks the code, makes dist/
},
"dependencies": {                   // the browser needs these
  "react":     "^19.3.1",
  "react-dom": "^19.3.1"
},
"devDependencies": {                // only for your work, not for users
  "vite":      "^8.4.5"
}
```

Every time you install a new library with `npm install something`, this file updates automatically.

### `node_modules/`

This is where the actual code of every library you installed physically lives. When you write `import { useState } from 'react'` in your code, Vite follows that import into `node_modules/react/` and finds the real files.

It's created entirely by `npm install`. You ask for a few libraries, but each of them brings the ones it needs, so a brand new project already has 93 packages and about 108 MB here. A bigger project has several times more.

The rules are simple: never edit anything inside it, never commit it to Git. And if something seems broken, deleting the whole folder and running `npm install` again fixes it surprisingly often.

### Vite

The only box here that is a program and not a file. It has two jobs. While you work, it translates each file at the moment the browser asks for it. When you publish, it joins everything into a few small files. You saw at the beginning why somebody has to do it: the browser can't run `.tsx` files on its own.

---

## Part 3: the result

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/3-result-dark.png">
  <img src="pictures/3-result-light.png" width="398" alt="The result: the running page with everything React created inside root, and the dist folder with the finished website">
</picture>

There are two results and it is good not to mix them up. The first one lives only while Vite is running. The second one stays.

### The running page

Open DevTools (F12) → Elements after your app loads and you'll see this:

```html
<div id="root">
  <div>                      ← React put all of this here
    <h1>Hello World</h1>
    <button>Count: 0</button>
  </div>
</div>
```

That div was empty before `main.tsx` ran. React filled it. The dashed line in the picture is exactly this div: inside it React is in charge, outside it is ordinary HTML.

While you work, the page is at `localhost:5173`. It runs only on your computer, nobody on the internet can see it. If it stays blank, there is usually an error in the code and the browser console (also F12) tells you which one.

### `dist/`

The finished website, made by `npm run build`: `index.html`, one script, one style file and your pictures. This is the folder you upload to a server. Never edit it and never commit it, because every build makes it again.

---

## Part 4: the rules around it

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/4-rules-dark.png">
  <img src="pictures/4-rules-light.png" width="860" alt="Four files with rules: vite.config.ts, tsconfig.json, package-lock.json and .gitignore">
</picture>

None of these four files ends up on your page. They only tell the tools how to behave, and you barely touch them.

### `vite.config.ts`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/4a-vite-config-dark.png">
  <img src="pictures/4a-vite-config-light.png" width="343" alt="vite.config.ts: settings for Vite">
</picture>

This is the control panel for Vite. The single most important line in the whole file is this:

```ts
plugins: [react()]
```

That one line connects Vite with React. Thanks to it, when you save a component, the open page changes at once and keeps its values. In a test with the counter, it stayed at 2 after saving. Without the plugin the page reloaded and the counter fell back to 0.

You also configure things like which port the dev server runs on, and where the final built files go. But most of the time you don't need to touch this file at all, the defaults work for most projects.

### `tsconfig.json` / `tsconfig.app.json` / `tsconfig.node.json`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/4b-tsconfig-dark.png">
  <img src="pictures/4b-tsconfig-light.png" width="343" alt="tsconfig.json: rules for the TypeScript check">
</picture>

These configure TypeScript, the language you're actually writing in. TypeScript is JavaScript with an extra layer on top that checks your code for mistakes before it runs. These files tell it how strict to be.

There are three of them because two different environments are involved. Your React components run in the browser. Your Vite config file runs in Node.js on your computer. Browser and Node have different capabilities, so TypeScript needs different rules for each. The root `tsconfig.json` just points to the other two.

The strict checks are on, and with them TypeScript catches a whole class of bugs that would otherwise only show up in the browser. The check runs in your editor and in `npm run build`. Vite alone doesn't do it.

Leave these files alone until you know what you're doing. The defaults work fine.

### `package-lock.json` (or `pnpm-lock.yaml`)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/4c-package-lock-dark.png">
  <img src="pictures/4c-package-lock-light.png" width="343" alt="package-lock.json: exact versions of the packages">
</picture>

`package.json` says *"I need React 19.3.1 or newer, but not 20."* That's vague, because many versions fit. The lock file records the **exact** version that was actually installed. Not just React, but also every library that your libraries depend on.

Why does this matter? Because without it, somebody else running `npm install` on their machine might get slightly different versions than you, which can cause subtle bugs that are a nightmare to debug. With the lock file everyone gets the same versions.

You never edit this file. You just always commit it to Git alongside your code.

### `.gitignore`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/4d-gitignore-dark.png">
  <img src="pictures/4d-gitignore-light.png" width="343" alt=".gitignore: what Git leaves out">
</picture>

A plain text file with a list of files and folders that Git should completely ignore, meaning they never get uploaded to GitHub.

The most critical entry is `node_modules/`. There's zero reason to upload it, because anyone who clones your repo can recreate it with `npm install`.

```
node_modules     ← downloaded packages, regenerated by npm install
dist             ← built output, regenerated by npm run build
*.local          ← your own local settings, for example .env.local
```

The last entry is a security thing. If you put API keys or passwords into `.env.local`, they won't accidentally end up on GitHub where anyone can read them. Watch out: a plain `.env` is **not** on the list in a new project. Either add it there yourself, or keep secrets only in `.env.local`. And never use a secret key in the code of the page itself, because everything in the page can be read by its visitors.

---

## What happens when you install

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/5-install-dark.png">
  <img src="pictures/5-install-light.png" width="354" alt="npm install reads package.json, downloads the libraries into node_modules and writes their exact versions into package-lock.json">
</picture>

You do this once at the beginning, and then again whenever the list of libraries changes or you download the project to another computer. If the lock file is already there, npm follows it, so you get the same versions as last time.

---

## What happens when the page starts

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/6-start-dark.png">
  <img src="pictures/6-start-light.png" width="354" alt="index.html loads main.tsx, main.tsx draws App.tsx, and React fills the empty root element">
</picture>

This is the part most tutorials gloss over, and it's the part that actually matters most. When a browser opens your app, it doesn't just magically get a React application. It receives a plain HTML file, and React has to put itself into that HTML.

1. **You run `npm run dev`.** Vite starts, reads `vite.config.ts` and waits.
2. **The browser gets `index.html`.** Right now the page is a blank white screen. The div exists but has nothing in it. This is completely normal.
3. **The script tag loads `main.tsx`.** It finds the empty div and gives it to React.
4. **`main.tsx` draws `App`.** React runs your component, creates the heading and the button, and puts them inside the div.

A split second later the page is full. Three files, each one calls the next.

---

## What happens when somebody clicks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/7-click-dark.png">
  <img src="pictures/7-click-light.png" width="354" alt="A click calls setCount, React runs App again, compares the result with the previous one and changes only the number">
</picture>

When the user clicks the button, `setCount` stores the new number and React runs `App` again. It compares what came out now with what came out before, and changes only the difference. Here that is one piece of text. No reload. No flicker. Just the minimum necessary update.

This is also why an ordinary variable is not enough for the counter. It would start from zero every time `App` runs, and React wouldn't know that it changed. `useState` remembers the value and tells React to draw again.

---

## What happens when you publish

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/8-publish-dark.png">
  <img src="pictures/8-publish-light.png" width="354" alt="npm run build checks the code with TypeScript, Vite joins it into the dist folder, and you upload dist to a web server">
</picture>

`npm run dev` is only for you. When you want other people to see the page, you run `npm run build`. TypeScript checks the code first and stops if it finds a mistake. Then Vite joins everything together. In a new project it is 20 modules, and one 221 kB script comes out of them (69 kB when compressed), plus one 4 kB style file.

After that you upload the `dist/` folder. The server needs neither Vite nor `node_modules/`, it only hands out finished files.

---

## Quick reference

| File / Folder | One-line explanation | Touch it? | If it is missing |
|---|---|---|---|
| `index.html` | Almost empty HTML page with one div | 🔸 Rarely | There is nothing to open |
| `src/` | Your app code | ✅ Always, this is your workspace | There is no app |
| `src/main.tsx` | Wires React into the HTML | 🔸 Rarely, set once and forget | The page stays empty |
| `src/App.tsx` | Your root component | ✅ Yes, starting point for your UI | The build stops |
| `public/` | Static files, no processing | ✅ Yes, favicons and fixed files | The page works, only these files are missing |
| `package.json` | Library list and commands | ✅ Yes, when adding libraries | npm has nothing to install or run |
| `node_modules/` | Code of the libraries | ❌ Never, made by `npm install` | Nothing starts until you run `npm install` |
| `dist/` | The finished website | ❌ Never, made by `npm run build` | Run the build and it is back |
| `vite.config.ts` | Settings for Vite | 🔸 Sometimes, when adding plugins | It builds with defaults, but every save reloads the page |
| `tsconfig.json` | Rules for the TypeScript check | 🔸 Rarely | The build stops at the check |
| `package-lock.json` | Exact installed versions | ❌ Never, but commit it | The next install may bring other versions |
| `.gitignore` | What Git ignores | 🔸 Sometimes, when adding secrets | Packages and secrets can end up on GitHub |

---

## The 5 things worth remembering

**1. React is a library, Vite is a build tool.** React builds your UI. Vite translates and serves it. They're two separate things that work together.

**2. `vite.config.ts` needs `plugins: [react()]`.** Without that line the page still builds, but every time you save a file it reloads and loses its values.

**3. `index.html` starts empty.** A blank white page when first loading is completely normal, React hasn't started yet. It fills the page a split second later.

**4. `main.tsx` is the bridge.** It's the file that connects the blank HTML page to your React app. One file, one job.

**5. `node_modules/` is not your code.** Delete it any time you want. `npm install` gets it all back. Never commit it to Git, never edit anything inside it.

---

## The full chain in short

```
package.json → npm install → node_modules → npm run dev → Vite
→ index.html → main.tsx → App.tsx → 🌐 Browser
```

---

## Files in this repo

| File | What it is |
|------|-----------|
| `README.md` | This file |
| `index.html` | Interactive map of the whole project, download it and open it in a browser |
| `pictures/` | The big picture and the parts cut out of it, light and dark |

Checked on 27 December 2026 on a new project made with `npm create vite@latest`: React 19.3, Vite 8.4 and TypeScript 7.1. The sizes and package counts come from that project.

---

*Made by [logicencoder](https://github.com/logicencoder) · React 19 + Vite 8 + TypeScript 7*
