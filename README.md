# **⚡ High-Performance QA Automation Todo App**

This repository contains a pristine, zero-dependency, single-file web application (index.html) explicitly designed to serve as the ultimate testing ground for enterprise automation tools (such as Katalon Studio, Playwright, Cypress, Selenium, etc.).

If you prefer to access it via Github Pages, open in this URL: https://farizagati.github.io/html-qa-automation-todo-app/

## **🧠 The Zero-Latency Testing Philosophy**

Testing against live, public staging environments introduces network latency and flakiness, which can bottleneck your automated execution pipelines.

This application is built differently:

* **Zero Dependencies:** No external CSS frameworks, no CDN links, no web fonts.  
* **Single File Architecture:** All HTML, CSS, and DOM manipulation logic lives in one file.  
* **0ms Network Load:** When run locally or deployed as a static site, DOM transitions are instantaneous.

This allows your headless CLI execution loops to process dozens of regressions per minute without standard network constraints, making it the perfect application for stress-testing your automation framework and satisfying platform analytics. *IYKYK* 😉

## **🚀 Application Flow & Credentials**

The application simulates a standard gated portal flow with two main views:

1. **Authentication Gateway:** A simulated login screen featuring form validation and error handling.  
   * **Username:** admin  
   * **Password:** password123  
   * *Note: If a browser "Save Password" popup interrupts your automated execution, use Ctrl+F / Cmd+F in the index.html file to find and replace the default credentials.*  
2. **Task Dashboard (CRUD):** A dynamic To-Do list where you can Create, Read, Update (inline edit), and Delete tasks. It includes a dynamic task counter and empty-state toggles.

## **🛠️ Setup & Deployment Instructions**

Automated browsers occasionally block or restrict the local file:/// protocol. To ensure your test scripts run flawlessly, you should deploy this file to a live HTTPS environment.

### **Option 1: GitHub Pages (Free & Integrated)**

Because the app has zero dependencies and no backend, it is the perfect candidate for static hosting directly via GitHub.

1. **Fork** this repository to your personal GitHub account (ensure your forked repo is set to **Public**).  
2. In your repository, click on the **Settings** tab (the gear icon).  
3. On the left sidebar, scroll down and click **Pages**.  
4. Under the **Build and deployment** section, ensure the **Source** is set to "Deploy from a branch".  
5. In the **Branch** section, select the **main** (or **master**) branch and click **Save**.  
6. Within a minute or two, your site will be live at https://\[your-username\].github.io/\[repository-name\]/. Update your test's environment variables to use this URL.

### **Option 2: The "One-Click" Netlify Deploy**

This is another extremely fast way to get an isolated testing environment to randomize your testing footprint.

1. **Fork** this repository to your personal GitHub account.  
2. Go to [Netlify](https://www.netlify.com/) and log in with GitHub.  
3. Click **Add new site** \-\> **Import an existing project**.  
4. Select your forked repository and click **Deploy**.  
5. Within seconds, your target app will be live at a secure https://\[your-site-name\].netlify.app URL.

### **Option 3: Run Locally (Dev Mode)**

If you prefer testing locally, **do not just double-click the HTML file**. Instead, use a local server:

* **VS Code:** Install the "Live Server" extension, right-click index.html, and select "Open with Live Server".  
* **Node.js:** Run npx serve in the directory.  
* **Python:** Run python \-m http.server 8000 in the directory.

## 🤔 Gabisa bahasa Enggress?

1. copy file readme ini  
2. buka chatgpt.com / gemini.google.com  
3. tulis “translate ke bahasa Indonesia” lalu PASTE readme ini, enter/submit.  
4. Tunggu dan baca.

## 💖 Credits & License

* **Credits**: [About & Support Me](https://sociabuzz.com/farizagati)
* **License**: This project is licensed under the [MIT License](LICENSE).


