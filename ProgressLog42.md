# Progress Log 42

## Overview
Continuing my internship at ProLab R, I carried on with the **Backend Development: Node.js, Express, MongoDB & REST APIs** course, covering the **basics of Node.js**, **setting up a Node.js project**, and **basic Node.js modules and packages**.

## Resource
- **Course:** Backend Development: Node.js, Express, MongoDB & REST APIs
- **Chapter:** Chapter 1, Introduction to Server-Side Development
- **Covered:** Basics of Node.js, setting up a Node.js project, and basic Node.js modules and packages

## Daily Progress Log

**Thursday - 31.12.2026**
- Learned the **basics of Node.js**:
  - A JavaScript runtime built on Chrome's **V8 engine** that runs JavaScript on the server
  - Uses an **asynchronous, event-driven, non-blocking** architecture with an **event loop**, on a single thread with **worker threads** for CPU-heavy tasks
  - Includes **npm**, the largest software registry, and suits real-time apps, web servers, RESTful APIs, and microservices
- Learned **how to set up a Node.js project**:
  - Installed Node.js and npm, created a project folder, and ran `npm init` to create `package.json`
  - Created `index.js`, installed Express with `npm install express`, and added `.gitignore` and `README.md` files
  - Ran the app with `node index.js`, added a `start` script for `npm start`, and used **nodemon** for automatic restarts

**Friday - 01.01.2027**
- Completed **basic Node.js modules and packages**:
  - Core modules loaded with `require()`: **`fs`** (files), **`http`** (servers and clients), **`path`** (file paths), **`os`** (system info), **`events`** (`EventEmitter`), and **`util`** (utility functions)
  - **Packages** are external modules installed through npm, tracked in `package.json`, and stored in `node_modules`
  - Installed with `npm install package-name`, using `--save` for dependencies and `--save --dev` for dev dependencies
  - Common packages: **Express**, **Lodash**, and **Async**

## Key Takeaways
- Node.js runs JavaScript on the server using an event-driven, non-blocking model
- A project is set up with `npm init`, `package.json`, `.gitignore`, and a `start` script, and nodemon speeds up development
- Core modules and npm packages cover common tasks and extend Node.js further

## Next Steps
- Continue with **What is Express.js** in Chapter 1
- Practise creating a simple HTTP server with the `http` module
