# ⚛️ React + Vite Architecture, Explained in Plain English

This is an explanation of the React + Vite architecture: how such a project is built, what each part does and how the parts work together.

You ran one command, a dozen files appeared out of nowhere, and now you're staring at them wondering what any of it actually does. This README walks through every single file and folder: what it is, why it exists, and how they all talk to each other. No assumed knowledge. No skipping the obvious stuff.

It goes from the whole to the details. First the whole project in one picture, then its four parts and every file in them, then what happens when you install, start, click and publish, and at the end the words, the common mistakes and what to remember. The pictures further down are cut out of the big one, so you always know where you are.

All of it is also on one interactive page: download [index.html](index.html) and open it in a browser. It works offline.

---

## The whole project in one picture

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/0-whole-project-dark.png">
  <img src="pictures/0-whole-project-light.png" width="100%" align="top" alt="The whole React and Vite project in one picture: the map, every file and folder, how a blank page becomes a running app, how often you change what, the words you need, common mistakes and what to remember">
</picture>
</p>

Read the map at the top from left to right. You write files. Vite takes them, translates them and adds the libraries they use. What comes out depends on what you asked for: a page running on your own computer while you work, or a folder with the finished website when you want to publish it.

Next to these three parts there is a fourth one, a few files with rules that say how the tools should behave.

Under the map there is a card for every file and folder, then how the files hand over to each other and what happens when you install, start, click and publish. After that come the things you need while working: how often you change what, the words, what people often get wrong, and what to remember. The colours stay the same everywhere: **orange** is what you write, **blue** are the tools, **green** is the result and **grey** are the rules.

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/1-you-write-dark.png">
  <img src="pictures/1-you-write-light.png" width="398" align="top" alt="The files you write: index.html, main.tsx, App.tsx and components, styles, and the public folder">
</picture>
</p>

This is the part that is yours. Out of the five boxes you will spend almost all your time in the third one. The first two are set up once and then left alone.

### `index.html`

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-index-html-dark.png">
  <img src="pictures/file-index-html-light.png" width="465" align="top" alt="index.html you edit it: rarely The only HTML page of the project. The tab title, the language, the icon and the description for search engines are set here. &lt;div id=&quot;root&quot;&gt;&lt;/div&gt; &lt;script type=&quot;module&quot; src=&quot;/src/main.tsx&quot;&gt;&lt;/script&gt; Connected Loads src/main.tsx. Takes the icon from public/. If missing There is nothing to open, and the build stops.">
</picture>
</p>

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-src-main-tsx-dark.png">
  <img src="pictures/file-src-main-tsx-light.png" width="465" align="top" alt="src/main.tsx you edit it: rarely Imports React, index.css and App, and draws App into root. You return to it only to add something that the whole app needs. createRoot( document.getElementById(&#x27;root&#x27;)! ).render(&lt;StrictMode&gt;&lt;App /&gt;&lt;/StrictMode&gt;) Connected Loaded by index.html. Imports App.tsx and index.css. If missing The page stays empty, and the build stops.">
</picture>
</p>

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-src-app-tsx-dark.png">
  <img src="pictures/file-src-app-tsx-light.png" width="410" align="top" alt="src/App.tsx you edit it: daily The top component. Everything visible starts here. Its functions decide what happens after a click. function App() { const [count, setCount] = useState(0) return &lt;h1&gt;Hello World&lt;/h1&gt; } Connected Imported by main.tsx. Imports App.css, pictures and other components. If missing The build stops, because main.tsx imports a file that does not exist.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-src-components-dark.png">
  <img src="pictures/file-src-components-light.png" width="410" align="top" alt="src/components/ you edit it: daily A folder you create yourself when the page grows: one file for each component, for example Header.tsx and Button.tsx. import Header from &#x27;./components/Header&#x27; &lt;Header /&gt; Connected Imported by App.tsx or by one another. If missing Nothing happens. A small page does not need it.">
</picture>
</p>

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-src-css-dark.png">
  <img src="pictures/file-src-css-light.png" width="465" align="top" alt="src/*.css you edit it: daily index.css holds the styles for the whole page, App.css those for App. The split is only for order: the rules in both apply everywhere. import &#x27;./index.css&#x27; in main.tsx import &#x27;./App.css&#x27; in App.tsx Connected Imported by main.tsx and App.tsx. If missing The build stops until the import line is removed as well.">
</picture>
</p>

Colours, sizes and layout. `index.css` is meant for the whole page and `App.css` for `App`. That split is only for your own order. Once a CSS file is imported, its rules apply everywhere on the page.

### `public/`

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-public-dark.png">
  <img src="pictures/file-public-light.png" width="465" align="top" alt="public/ you edit it: sometimes Files copied without any change and under the same name: the icon, robots.txt, a logo that needs a fixed address. Pictures used inside components belong in src/assets/. &lt;img src=&quot;/logo.svg&quot; /&gt; &lt;link rel=&quot;icon&quot; href=&quot;/favicon.svg&quot; /&gt; Connected Reached by address, without an import: /favicon.svg. If missing The project builds and the page works, but these files are missing on it.">
</picture>
</p>

Files you put here go straight to the browser untouched. Vite doesn't translate or process them at all, they just get copied to the final build as they are.

You reference these files with a leading slash directly in your code, no import statement needed:

```jsx
<img src="/logo.png" />
<link rel="icon" href="/favicon.svg" />
```

Use this folder for things like your favicon, a logo that needs to be at a predictable URL, or a `robots.txt` file. Anything where you need the file to keep its exact original filename. Pictures that belong to a component go to `src/assets/` and are imported instead.

---

## Part 2: what the tools prepare

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/2-tools-prepare-dark.png">
  <img src="pictures/2-tools-prepare-light.png" width="398" align="top" alt="package.json lists the libraries, npm install downloads them into node_modules, and Vite uses them to translate your files">
</picture>
</p>

From top to bottom it is one chain. `package.json` says what is needed, `npm install` downloads it into `node_modules/`, and Vite takes it from there and joins it with your files.

### `package.json`

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-package-json-dark.png">
  <img src="pictures/file-package-json-light.png" width="465" align="top" alt="package.json you edit it: when a library is added dependencies are the libraries the page itself uses, such as React. devDependencies are tools for the work, such as Vite and TypeScript; visitors never download them. scripts are the npm run commands. The ^ in ^19.3.1 allows newer versions below 20. &quot;dependencies&quot;: { &quot;react&quot;: &quot;^19.3.1&quot; } &quot;devDependencies&quot;: { &quot;vite&quot;: &quot;^8.4.5&quot; } &quot;scripts&quot;: { &quot;dev&quot;: &quot;vite&quot; } Connected Read by npm. Decides what is in node_modules/. npm install &lt;name&gt; adds a line to it. If missing npm has nothing to install or run.">
</picture>
</p>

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-node_modules-dark.png">
  <img src="pictures/file-node_modules-light.png" width="465" align="top" alt="node_modules/ you edit it: never. Not in Git The downloaded packages. You ask for a few, and each brings the ones it needs: a new project has 93, about 108 MB. import { useState } from &#x27;react&#x27; found in node_modules/react/ Connected Filled from package.json. Vite takes the imported libraries from it. If missing Nothing starts until you run npm install, which brings it all back. Deleting it is a common first repair.">
</picture>
</p>

This is where the actual code of every library you installed physically lives. When you write `import { useState } from 'react'` in your code, Vite follows that import into `node_modules/react/` and finds the real files.

It's created entirely by `npm install`. You ask for a few libraries, but each of them brings the ones it needs, so a brand new project already has 93 packages and about 108 MB here. A bigger project has several times more.

The rules are simple: never edit anything inside it, never commit it to Git. And if something seems broken, deleting the whole folder and running `npm install` again fixes it surprisingly often.

### Vite

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-vite-dark.png">
  <img src="pictures/file-vite-light.png" width="465" align="top" alt="Vite A program, not a file Has two jobs. While you work, it translates each file when the browser asks for it. For publishing, it joins everything into a few small files. npm run dev localhost:5173 npm run build dist/ Connected Reads your files, node_modules/ and vite.config.ts. If missing The browser cannot run .tsx files on its own.">
</picture>
</p>

The only box here that is a program and not a file. It has two jobs. While you work, it translates each file at the moment the browser asks for it. When you publish, it joins everything into a few small files. You saw at the beginning why somebody has to do it: the browser can't run `.tsx` files on its own.

---

## Part 3: the result

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/3-result-dark.png">
  <img src="pictures/3-result-light.png" width="398" align="top" alt="The result: the running page with everything React created inside root, and the dist folder with the finished website">
</picture>
</p>

There are two results and it is good not to mix them up. The first one lives only while Vite is running. The second one stays.

### The running page

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-the-running-page-dark.png">
  <img src="pictures/file-the-running-page-light.png" width="701" align="top" alt="The running page In the browser HTML elements created by React inside root. They change when a value in a component changes; the page does not reload. &lt;div id=&quot;root&quot;&gt;&lt;h1&gt;Hello World&lt;/h1&gt;&lt;button&gt;Count: 0&lt;/button&gt;&lt;/div&gt; Connected Gets its files from Vite, or from a web server after publishing. If missing A blank page usually means an error in the code. It is written in the browser console (F12).">
</picture>
</p>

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-dist-dark.png">
  <img src="pictures/file-dist-light.png" width="701" align="top" alt="dist/ you edit it: never. Not in Git index.html, one script, one style file and the pictures. The script and style names contain a code that changes with the content, so visitors never get an old copy. dist/index.html dist/assets/index-….js dist/assets/index-….css Connected Made by npm run build. Uploaded to a web server. If missing Run npm run build and it is back.">
</picture>
</p>

The finished website, made by `npm run build`: `index.html`, one script, one style file and your pictures. This is the folder you upload to a server. Never edit it and never commit it, because every build makes it again.

---

## Part 4: the rules around it

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/4-rules-dark.png">
  <img src="pictures/4-rules-light.png" width="860" align="top" alt="Four files with rules: vite.config.ts, tsconfig.json, package-lock.json and .gitignore">
</picture>
</p>

None of these four files ends up on your page. They only tell the tools how to behave, and you barely touch them.

### `vite.config.ts`

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-vite-config-ts-dark.png">
  <img src="pictures/file-vite-config-ts-light.png" width="701" align="top" alt="vite.config.ts you edit it: sometimes Adds plugins and changes settings: server.port for another address while you work, build.outDir for another output folder. defineConfig only makes the editor suggest the right names. plugins: [react()] server: { port: 5173 } build: { outDir: &#x27;dist&#x27; } Connected Read by Vite when it starts. If missing The project still builds with the default settings. While you work, saving a component reloads the whole page.">
</picture>
</p>

This is the control panel for Vite. The single most important line in the whole file is this:

```ts
plugins: [react()]
```

That one line connects Vite with React. Thanks to it, when you save a component, the open page changes at once and keeps its values. In a test with the counter, it stayed at 2 after saving. Without the plugin the page reloaded and the counter fell back to 0.

You also configure things like which port the dev server runs on, and where the final built files go. But most of the time you don't need to touch this file at all, the defaults work for most projects.

### `tsconfig.json` / `tsconfig.app.json` / `tsconfig.node.json`

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-tsconfig-json-dark.png">
  <img src="pictures/file-tsconfig-json-light.png" width="701" align="top" alt="tsconfig.json you edit it: rarely Points to two files, because the code runs in two places: tsconfig.app.json is for the code in the browser, tsconfig.node.json for vite.config.ts. The strict checks are on. &quot;references&quot;: [ { &quot;path&quot;: &quot;./tsconfig.app.json&quot; }, { &quot;path&quot;: &quot;./tsconfig.node.json&quot; } ] Connected Used by the editor and by npm run build. Vite alone does not check types. If missing npm run build stops at the check.">
</picture>
</p>

These configure TypeScript, the language you're actually writing in. TypeScript is JavaScript with an extra layer on top that checks your code for mistakes before it runs. These files tell it how strict to be.

There are three of them because two different environments are involved. Your React components run in the browser. Your Vite config file runs in Node.js on your computer. Browser and Node have different capabilities, so TypeScript needs different rules for each. The root `tsconfig.json` just points to the other two.

The strict checks are on, and with them TypeScript catches a whole class of bugs that would otherwise only show up in the browser. The check runs in your editor and in `npm run build`. Vite alone doesn't do it.

Leave these files alone until you know what you're doing. The defaults work fine.

### `package-lock.json` (or `pnpm-lock.yaml`)

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-package-lock-json-dark.png">
  <img src="pictures/file-package-lock-json-light.png" width="701" align="top" alt="package-lock.json you edit it: never. Kept in Git package.json allows a range of versions; this file records the exact one that was installed, also for the packages your libraries need. Other tools name it differently: pnpm-lock.yaml, yarn.lock. &quot;node_modules/react&quot;: { &quot;version&quot;: &quot;19.3.1&quot; } Connected Written by npm install. Everybody who installs the project gets the same versions. If missing The next install may choose newer versions, and the project can behave differently on two computers.">
</picture>
</p>

`package.json` says *"I need React 19.3.1 or newer, but not 20."* That's vague, because many versions fit. The lock file records the **exact** version that was actually installed. Not just React, but also every library that your libraries depend on.

Why does this matter? Because without it, somebody else running `npm install` on their machine might get slightly different versions than you, which can cause subtle bugs that are a nightmare to debug. With the lock file everyone gets the same versions.

You never edit this file. You just always commit it to Git alongside your code.

### `.gitignore`

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/file-gitignore-dark.png">
  <img src="pictures/file-gitignore-light.png" width="701" align="top" alt=".gitignore you edit it: sometimes A list for Git: node_modules, dist and files ending in .local are left out, because they can be made again or are secret. A plain .env is not on the list, so keep passwords and keys in .env.local. node_modules dist *.local Connected Read by Git only. If missing Downloaded packages and your secrets can end up on GitHub, where anyone can read them.">
</picture>
</p>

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/5-install-dark.png">
  <img src="pictures/5-install-light.png" width="354" align="top" alt="npm install reads package.json, downloads the libraries into node_modules and writes their exact versions into package-lock.json">
</picture>
</p>

You do this once at the beginning, and then again whenever the list of libraries changes or you download the project to another computer. If the lock file is already there, npm follows it, so you get the same versions as last time.

---

## What happens when the page starts

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/6-start-dark.png">
  <img src="pictures/6-start-light.png" width="354" align="top" alt="index.html loads main.tsx, main.tsx draws App.tsx, and React fills the empty root element">
</picture>
</p>

This is the part most tutorials gloss over, and it's the part that actually matters most. When a browser opens your app, it doesn't just magically get a React application. It receives a plain HTML file, and React has to put itself into that HTML.

1. **You run `npm run dev`.** Vite starts, reads `vite.config.ts` and waits.
2. **The browser gets `index.html`.** Right now the page is a blank white screen. The div exists but has nothing in it. This is completely normal.
3. **The script tag loads `main.tsx`.** It finds the empty div and gives it to React.
4. **`main.tsx` draws `App`.** React runs your component, creates the heading and the button, and puts them inside the div.

A split second later the page is full. Three files, each one calls the next.

Here is the same thing slower, one connection after another, with the lines of code that do it.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-1-dark.png">
  <img src="pictures/link-1-light.png" width="410" align="top" alt="1. npm run dev starts Vite npm looks up the word dev in package.json and runs what it finds there. Vite reads vite.config.ts and waits for the browser. None of your files is translated yet. &quot;scripts&quot;: { &quot;dev&quot;: &quot;vite&quot; }">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-2-dark.png">
  <img src="pictures/link-2-light.png" width="410" align="top" alt="2. index.html loads main.tsx These two lines matter most in the file. The first is the empty element, the second starts the program. With JavaScript switched off, the page would stay blank. &lt;div id=&quot;root&quot;&gt;&lt;/div&gt; &lt;script type=&quot;module&quot; src=&quot;/src/main.tsx&quot;&gt;&lt;/script&gt;">
</picture>
</p>

The first line of `index.html` that matters is the empty element, the second one starts your program. Everything before that is only Vite getting ready.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-3-dark.png">
  <img src="pictures/link-3-light.png" width="410" align="top" alt="3. main.tsx puts App into root The name root must be the same in both files. From here on, React owns everything inside that element. createRoot(document.getElementById(&#x27;root&#x27;)!) .render(&lt;StrictMode&gt;&lt;App /&gt;&lt;/StrictMode&gt;)">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-4-dark.png">
  <img src="pictures/link-4-light.png" width="410" align="top" alt="4. Why there is a ! after getElementById The search could find nothing, and TypeScript does not accept that silently. The ! says: this element exists. Without it, the check in npm run build stops with an error.">
</picture>
</p>

This is the moment when plain HTML turns into a React app. The `!` looks strange, but it is only a message for TypeScript.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-5-dark.png">
  <img src="pictures/link-5-light.png" width="410" align="top" alt="5. App.tsx uses React The word react in the import leads to node_modules/react. useState gives the component a value it remembers between two drawings. import { useState } from &#x27;react&#x27; const [count, setCount] = useState(0)">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-9-dark.png">
  <img src="pictures/link-9-light.png" width="410" align="top" alt="9. How to see it yourself Open the page, press F12 and choose Elements. In index.html the root element is empty; here it is full. Everything inside it was created by React.">
</picture>
</p>

And if you don't believe it, look for yourself. Press F12, open Elements and compare what is inside `root` with what is in the file.

---

## What happens when somebody clicks

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/7-click-dark.png">
  <img src="pictures/7-click-light.png" width="354" align="top" alt="A click calls setCount, React runs App again, compares the result with the previous one and changes only the number">
</picture>
</p>

When the user clicks the button, `setCount` stores the new number and React runs `App` again. It compares what came out now with what came out before, and changes only the difference. Here that is one piece of text. No reload. No flicker. Just the minimum necessary update.

This is also why an ordinary variable is not enough for the counter. It would start from zero every time `App` runs, and React wouldn't know that it changed. `useState` remembers the value and tells React to draw again.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-6-dark.png">
  <img src="pictures/link-6-light.png" width="410" align="top" alt="6. A click changes the page setCount stores the new number and React runs App again. It compares the new result with the old one and changes only the difference. In our test, two clicks changed one piece of text and nothing else. &lt;button onClick={() =&gt; setCount(count + 1)}&gt; Count is {count} &lt;/button&gt;">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-7-dark.png">
  <img src="pictures/link-7-light.png" width="410" align="top" alt="7. Saving a file while you work Vite tells the open page which file changed, and the page fetches it. The react() plugin keeps the current values: our counter stayed at 2. Without the plugin the page reloaded and the counter fell to 0. plugins: [react()]">
</picture>
</p>

Saving a file is a similar story. Vite tells the open page which file changed, the page fetches just that one, and your counter keeps its number.

---

## What happens when you publish

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/8-publish-dark.png">
  <img src="pictures/8-publish-light.png" width="354" align="top" alt="npm run build checks the code with TypeScript, Vite joins it into the dist folder, and you upload dist to a web server">
</picture>
</p>

`npm run dev` is only for you. When you want other people to see the page, you run `npm run build`. TypeScript checks the code first and stops if it finds a mistake. Then Vite joins everything together. In a new project it is 20 modules, and one 221 kB script comes out of them (69 kB when compressed), plus one 4 kB style file.

After that you upload the `dist/` folder. The server needs neither Vite nor `node_modules/`, it only hands out finished files.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/link-8-dark.png">
  <img src="pictures/link-8-light.png" width="410" align="top" alt="8. npm run build makes the website TypeScript checks the code first, then Vite joins it. In a new project, 20 modules become one 221 kB script (69 kB compressed) and one 4 kB style file. After that, neither Vite nor node_modules is needed on the server. &quot;build&quot;: &quot;tsc -b &amp;&amp; vite build&quot;">
</picture>
</p>

---

## Working with it

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/work-1-dark.png">
  <img src="pictures/work-1-light.png" width="410" align="top" alt="What starts what 1. npm reads package.json and finds the command dev. 2. Vite starts and reads vite.config.ts. 3. The browser asks for the page and gets index.html, then main.tsx. 4. Vite translates each file at the moment it is asked for. 5. App.tsx is drawn into root and the page is visible.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/work-2-dark.png">
  <img src="pictures/work-2-light.png" width="410" align="top" alt="What you do Write components in src/ and import them into one another. Add a library with npm install &lt;name&gt; package.json and package-lock.json are updated for you. Put the icon and fixed files into public/ and refer to them as /name. Run npm run build to publish and upload the folder dist/.">
</picture>
</p>

When you type `npm run dev`, five things happen one after another, and you only started the first one. Your own work is mostly writing components. Once in a while you add a library or an icon, and at the end you run the build.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/work-3-dark.png">
  <img src="pictures/work-3-light.png" width="410" align="top" alt="What you leave alone node_modules/ made by npm install. Delete it freely. package-lock.json written by npm. Commit it, do not edit it. dist/ made again by every build. src/main.tsx set up at the start, then rarely touched.">
</picture>
</p>

The rest you can leave alone. These files are either made for you or set up once at the start.

---

## Words you need

You will meet these eight words in every tutorial, so it's good to know what they mean.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-1-dark.png">
  <img src="pictures/word-1-light.png" width="347" align="top" alt="React A library for building what people see. You describe how the page should look for the current data, and React makes the page match. It leaves the rest of the project to you; a framework would decide more of it.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-2-dark.png">
  <img src="pictures/word-2-light.png" width="347" align="top" alt="Vite The tool between your files and the browser, pronounced &quot;veet&quot;, French for fast. It works on your computer; visitors never download it.">
</picture>
</p>

React and Vite are the two tools this whole project stands on. One draws the page, the other prepares the files.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-3-dark.png">
  <img src="pictures/word-3-light.png" width="347" align="top" alt="Component A function that returns a piece of the page. You build small ones and put them together. A capital letter means your component, a small letter an ordinary HTML tag. function Header() { return &lt;h1&gt;Hello&lt;/h1&gt; } &lt;Header /&gt;">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-4-dark.png">
  <img src="pictures/word-4-light.png" width="347" align="top" alt="JSX Tags written inside JavaScript. It looks like HTML, but Vite turns it into function calls before the browser gets it. Files with JSX and TypeScript end in .tsx.">
</picture>
</p>

A component is a function, and what it returns is written in JSX. It looks like HTML, but it's JavaScript.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-5-dark.png">
  <img src="pictures/word-5-light.png" width="347" align="top" alt="State (useState) A value the component remembers. You read count and change it only through setCount. Each change draws the component again. const [count, setCount] = useState(0)">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-6-dark.png">
  <img src="pictures/word-6-light.png" width="347" align="top" alt="Props Values a component receives from the one that uses it. They go down only: a component cannot change the props it was given. &lt;Button color=&quot;blue&quot; /&gt; function Button({ color }) { … }">
</picture>
</p>

State belongs to the component and it can change it. Props come from outside and the component can only read them.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-7-dark.png">
  <img src="pictures/word-7-light.png" width="347" align="top" alt="Hot reload (HMR) After you save a file, the open page changes at once, without F5 and without losing what is typed or counted on it.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/word-8-dark.png">
  <img src="pictures/word-8-light.png" width="347" align="top" alt="StrictMode A wrapper in main.tsx that helps to find mistakes. While you work, it draws every component twice. If something runs twice, this is why. It has no effect on the finished website.">
</picture>
</p>

You only meet these two while you work. Visitors of the finished website never notice them.

---

## What people often assume, and how it is

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/assume-1-dark.png">
  <img src="pictures/assume-1-light.png" width="410" align="top" alt="Often assumed React creates the HTML page. How it is index.html exists first and is empty. index.html loads main.tsx, main.tsx draws App.tsx, and only then is the page full.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/assume-2-dark.png">
  <img src="pictures/assume-2-light.png" width="410" align="top" alt="Often assumed If a library misbehaves, I can fix it in node_modules. How it is The folder is not your code and the next install overwrites it. Delete it, run npm install, and change the version in package.json if needed.">
</picture>
</p>

The page exists before React does, it's just empty. And a repair made inside `node_modules/` is gone after the next install, so don't waste time on it.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/assume-3-dark.png">
  <img src="pictures/assume-3-light.png" width="410" align="top" alt="Often assumed JSX is HTML. How it is It is JavaScript. &lt;button onClick={fn}&gt;Click&lt;/button&gt; becomes a function call that creates a button, so names differ in places: className instead of class.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/assume-4-dark.png">
  <img src="pictures/assume-4-light.png" width="410" align="top" alt="Often assumed An ordinary variable can count clicks. How it is let count = 0 inside a component starts from zero at every drawing, and React does not notice its change. useState keeps the value and redraws the page.">
</picture>
</p>

That's why you write `className` and not `class`, and why a counter needs `useState`.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/assume-5-dark.png">
  <img src="pictures/assume-5-light.png" width="410" align="top" alt="Often assumed It does not matter where a picture is stored. How it is public/ keeps the name and needs no import: &lt;img src=&quot;/logo.svg&quot; /&gt;. src/assets/ is handled by Vite and is imported: import logo from &#x27;./assets/logo.svg&#x27;.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/assume-6-dark.png">
  <img src="pictures/assume-6-light.png" width="410" align="top" alt="Often assumed npm run dev puts the website on the internet. How it is It runs only on your computer: package.json, then Vite, then vite.config.ts, then your files at localhost:5173. For the internet, run npm run build and upload dist/.">
</picture>
</p>

If a file needs a fixed address, put it into `public/`. If a component uses it, put it into `src/assets/` and import it. And `npm run dev` shows the page only to you, nobody else can open it.

---

## Quick reference

How often you will really open each file:

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/often-1-dark.png">
  <img src="pictures/often-1-light.png" width="347" align="top" alt="Every day src/App.tsx the page itself src/components/ one file for each component src/*.css how it looks">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/often-2-dark.png">
  <img src="pictures/often-2-light.png" width="347" align="top" alt="Now and then package.json npm adds a line with every new library public/ a new icon or fixed file vite.config.ts a new plugin or another port .gitignore something new to keep out of Git">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/often-3-dark.png">
  <img src="pictures/often-3-light.png" width="347" align="top" alt="Rarely index.html the tab title or a description src/main.tsx something the whole app needs tsconfig.json stricter or looser checks">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/often-4-dark.png">
  <img src="pictures/often-4-light.png" width="347" align="top" alt="Never by hand node_modules/ npm install makes it package-lock.json npm writes it, you commit it dist/ every build makes it again">
</picture>
</p>

And the same in one table, together with what happens when the file is not there.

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

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/remember-1-dark.png">
  <img src="pictures/remember-1-light.png" width="276" align="top" alt="1 React builds the page, Vite prepares the files. They are two separate things.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/remember-2-dark.png">
  <img src="pictures/remember-2-light.png" width="277" align="top" alt="2 index.html is empty at first. A blank moment before the page appears is normal.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/remember-3-dark.png">
  <img src="pictures/remember-3-light.png" width="276" align="top" alt="3 main.tsx is the one place that connects HTML and React.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/remember-4-dark.png">
  <img src="pictures/remember-4-light.png" width="277" align="top" alt="4 src/ is your work. The rest is there so that it can run.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/remember-5-dark.png">
  <img src="pictures/remember-5-light.png" width="276" align="top" alt="5 node_modules/ is not your code: do not edit it and do not commit it.">
</picture>
</p>

**1. React is a library, Vite is a build tool.** React builds your UI. Vite translates and serves it. They're two separate things that work together.

**2. `index.html` starts empty.** A blank white page when first loading is completely normal, React hasn't started yet. It fills the page a split second later.

**3. `main.tsx` is the bridge.** It's the file that connects the blank HTML page to your React app. One file, one job.

**4. `src/` is your work.** Everything else is there so that it can run.

**5. `node_modules/` is not your code.** Delete it any time you want. `npm install` gets it all back. Never commit it to Git, never edit anything inside it.

And one line you don't want to lose: `vite.config.ts` needs `plugins: [react()]`. Without it the page still builds, but every time you save a file it reloads and loses its values.

---

## The full chain in short

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/paragraph-dark.png">
  <img src="pictures/paragraph-light.png" width="860" align="top" alt="The whole thing in one paragraph You write code in src/. Vite, set up by vite.config.ts, translates it into JavaScript the browser understands and serves it at localhost:5173. The browser first receives index.html, an almost empty page with one element called root. That page loads main.tsx, which puts your app into root. From then on React manages everything inside it and changes only what is different, without reloading the page. node_modules/ holds the libraries, public/ the files that are passed on unchanged, and npm run build turns it all into a website in dist/.">
</picture>
</p>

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
