

---

#  React + Vite + Tailwind Setup Cheat Sheet (Practical)

---

# 1 Install Node.js

Download:

```
https://nodejs.org
```

Install **LTS version**.

Check installation:

```bash
node -v
npm -v
```

Example output:

```
v24.x.x
10.x.x
```

### If `node` works but `npm` fails in VS Code

Error example:

```
npm : File ... npm.ps1 cannot be loaded because running scripts is disabled
```

Reason:
PowerShell blocks scripts.

Fix:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then press:

```
Y
```

Alternative fix:
Use **Command Prompt instead of PowerShell** in VS Code.

---

# 2 Create a React project

Run:

```bash
npm create vite@latest
```

Answer questions:

```
Project name → portfolio
Vite beta → No
Framework → React
Variant → JavaScript
```

This creates a new project folder.

---

# 3 Enter the project folder

```bash
cd portfolio
```

Example terminal:

```
E:\projects\portfolio>
```

---

# 4 Install project dependencies

```bash
npm install
```

What happens:

* reads `package.json`
* downloads dependencies
* creates:

```
node_modules
```

---

# 5 Start the project

```bash
npm run dev
```

Terminal shows something like:

```
Local: http://localhost:5173/
```

Open that URL in the browser.

Your project now runs locally.

---

#  What is Hot Reload

Hot Reload means:

When you edit code and save the file:

```
App.jsx
```

the browser updates **instantly** without restarting the server.

Example workflow:

```
Edit code
↓
Save
↓
Browser refreshes automatically
```

This makes development much faster.

---

# 6 Install Tailwind CSS

Run:

```bash
npm install -D tailwindcss@3 postcss autoprefixer
```

### Why version 3?

Tailwind v4 changed the setup.

Example problem you saw:

```
npx tailwindcss init -p
npm error could not determine executable to run
```

Reason:
Tailwind v4 removed that command.

Fix:

Install v3:

```bash
npm install -D tailwindcss@3 postcss autoprefixer
```

---

# 7 Create Tailwind config

```bash
npx tailwindcss init -p
```

Creates:

```
tailwind.config.js
postcss.config.js
```

---

# 8 Configure Tailwind

Open:

```
tailwind.config.js
```

Add:

```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

---

# 9 Enable Tailwind CSS

Open:

```
src/index.css
```

Replace everything with:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

# 10 Make sure Tailwind loads

Open:

```
src/main.jsx
```

Check this exists:

```javascript
import './index.css'
```

---

# 11 Test Tailwind

Edit:

```
src/App.jsx
```

Example:

```javascript
function App() {
  return (
    <div className="h-screen bg-black flex items-center justify-center">
      <h1 className="text-5xl text-cyan-400">
        Hi, I'm Ilyas Dahbi
      </h1>
    </div>
  )
}

export default App
```

Save file → browser updates instantly (Hot Reload).

---

# 📁 Important project structure

```
portfolio
│
├ node_modules
├ public
├ src
│   ├ assets
│   ├ App.jsx
│   ├ index.css
│   └ main.jsx
│
├ tailwind.config.js
├ postcss.config.js
├ package.json
└ index.html
```

---

# 🧠 Useful commands

Start project:

```bash
npm run dev
```

Install library:

```bash
npm install library-name
```

Example:

```bash
npm install framer-motion
```

Stop server:

```
CTRL + C
```

Reinstall dependencies:

```bash
npm install
```

---

# ⚠️ Common Problems

### 1 `node` not recognized

```
node : command not found
```

Fix:

Restart terminal or reinstall Node.

---

### 2 `npm` blocked in VS Code

Error:

```
npm.ps1 cannot be loaded
```

Fix:

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

### 3 Tailwind init error

Error:

```
npm error could not determine executable
```

Fix:

Install Tailwind v3:

```bash
npm install -D tailwindcss@3
```

---

#  Development workflow

Typical workflow:

```
npm run dev
↓
edit code
↓
save
↓
browser updates automatically
```

---

#  Tip

When starting new projects use this order:

```
Node
↓
Vite
↓
React
↓
Tailwind
```

---
