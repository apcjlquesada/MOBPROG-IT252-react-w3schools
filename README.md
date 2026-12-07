# MOBPROG-IT252-react-w3schools

# [Your Full Name] – Personal Profile & Portfolio Website

**Course:** WEBPROG (Web Programming) – 2nd Year  
**Institution:** Asia Pacific College (APC), Magallanes, Makati City  
**Live Website:** [Insert your Vercel / GitHub Pages URL here]  

---

## 📌 Project Overview & Target Audience (Criteria #1, #4, #9)
A mobile-responsive personal profile website built with React and Vite. This portfolio is designed for **IT recruiters, OJT (internship) coordinators in Metro Manila, and fellow SoCIT peers** to showcase my academic projects, gallery, and technical skills.

---

## 🛠️ Tech Stack & Styling Architecture (Criteria #3, #8, #10)
* **Frontend Framework:** React 18+ (via Vite)
* **Routing:** React Router (`react-router-dom`)
* **Styling Approaches:**
  * Global CSS & Media Queries (`src/styles/global.css`) for mobile-first responsiveness
  * Sass / SCSS (`src/styles/variables.scss`) for APC color schemes (`#003366` Blue & `#F2A900` Gold)
  * CSS Modules (`src/components/Header.module.css`) for scoped component styles
  * CSS-in-JS (Dynamic inline style objects for theme toggling and conditional cards)

---

## ✅ React & ES6 Curriculum Self-Assessment Checklist (Criteria #4, #13, #14)

### 1. ES6 & JSX Fundamentals
- [ ] **Variables (`let`, `const`):** Used appropriately across components and hooks
- [ ] **Arrow Functions:** Used for functional components, callbacks, and event handlers
- [ ] **Classes & Class Components:** Implemented in `LegacyBadge.jsx`
- [ ] **Array `.map()` & Lists:** Used to dynamically render the Project Cards and Picture Gallery
- [ ] **Destructuring:** Used for props (`{ title, course }`) and state/event objects
- [ ] **Modules:** Clean `import` / `export` structure across `components/`, `pages/`, and `context/`
- [ ] **Ternary Operator & JSX `if` Statements:** Used for conditional badges and theme styling
- [ ] **Spread Operator (`...`):** Used for passing props in HOCs and updating form state
- [ ] **JSX Expressions & Attributes:** Dynamic data binding and accessible attributes (`alt`, `title`)

### 2. Core & Advanced React Features
- [ ] **Props & `props.children`:** Implemented in `ThemeProvider` and reusable UI cards
- [ ] **Events & Conditional Rendering:** Interactive filters, modal toggles, and loading states
- [ ] **Picture Gallery Component (Criterion #13):** Responsive image grid built with reusable React components
- [ ] **Guestbook / Survey Form (Criterion #14):** Includes Text, Textarea, Select, Checkbox, and Radio inputs with `onSubmit` confirmation (no database persistence)
- [ ] **React Portals:** Used in `Modal.jsx` (`ReactDOM.createPortal`) for image/project previews
- [ ] **React Suspense & Lazy Loading:** Used to lazy-load heavy components (`React.lazy`)
- [ ] **React Router:** Seamless navigation across pages (`Home`, `Gallery`, `Guestbook/Contact`, `Credits`)
- [ ] **React Transitions (`useTransition`):** Smooth, non-blocking UI filtering
- [ ] **`forwardRef`:** Implemented on custom form input components
- [ ] **Higher-Order Component (HOC):** `withLogger.jsx` wrapping portfolio cards

### 3. React Hooks (All 7 Implemented)
- [ ] `useState` (Form fields, modal state, active filters)
- [ ] `useEffect` (Dynamic document title updates and lifecycle logging)
- [ ] `useContext` (Global Dark/Light theme state)
- [ ] `useRef` (Programmatic input focus in the Guestbook form)
- [ ] `useReducer` (Theme state management actions)
- [ ] `useCallback` (Memoized event handlers passed to child components)
- [ ] `useMemo` (Cached filtering calculations for gallery/projects)

---

## 🔍 Personal Research & Extra Features (Criterion #11)
*List 1–2 features you researched and added beyond basic class discussions:*
* **Example 1:** Integrated **Vite** instead of Create React App for faster bundling and native Sass support.
* **Example 2:** Added **Dark/Light Mode persistence** using `localStorage` paired with `useEffect` and `useReducer`.
* **[Add your own feature here]:** ...

---

## ✔️ W3C HTML & CSS Validation Proof (Criterion #7)
> *Tip: Since React renders HTML dynamically via JavaScript, deploy your site or run `npm run dev`, right-click your page -> **Inspect** -> copy the rendered `<html>` element (or paste your live Vercel URL) into the [W3C Markup Validator](https://w3.org) and [W3C CSS Validator](https://w3.org).*

### HTML Validator Result
![HTML Validator Screenshot](./screenshots/html-validator.png)
* *(Replace the image path above with your actual screenshot file or drag-and-drop the image directly into GitHub's README editor)*

### CSS Validator Result
![CSS Validator Screenshot](./screenshots/css-validator.png)

---

## 🤖 AI Assistance & Prompt Documentation (Criterion #12)
In accordance with course guidelines, AI tools were used to assist with boilerplate architecture, debugging, and code optimization. Below are the direct share links to the AI conversations used during development:

1. **Initial React Architecture & Hook Implementation:**  
   * **Tool Used:** Google Gemini / ChatGPT / etc.  
   * **Conversation Link:** [Paste your shared AI chat URL here]  
   * **How it was used:** Generated the initial Vite folder structure and examples for `useReducer`, `forwardRef`, and Portals.

2. **Debugging & Mobile Responsiveness:**  
   * **Tool Used:** [Insert AI Tool Name]  
   * **Conversation Link:** [Paste your shared AI chat URL here]  
   * **How it was used:** Refined CSS Grid media queries for mobile viewports.

---

## 📚 Resource Documentation & Credits (Criterion #6)
All external tutorials, libraries, icons, and media used in this project are credited below:

* **Tutorials & Documentation:**
  * [W3Schools React Tutorial](https://w3schools.com) – Reference for ES6, JSX, Forms, and React Hooks.
  * [React Official Documentation (react.dev)](https://react.dev) – Reference for `useTransition`, `createPortal`, and `forwardRef`.
* **Libraries & Tools:**
  * [React Router](https://reactrouter.com) – Client-side routing.
  * [Sass (Dart Sass)](https://sass-lang.com) – CSS preprocessing.
* **Images & Assets:**
  * Personal photos owned by [Your Name].
  * Placeholder/UI icons sourced from [e.g., Lucide React / Unsplash / Heroicons – insert exact links].

---

## 🚀 How to Run Locally
```bash
# 1. Clone the repository
git clone https://github.com

# 2. Navigate to the project folder
cd your-repo-name

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```
