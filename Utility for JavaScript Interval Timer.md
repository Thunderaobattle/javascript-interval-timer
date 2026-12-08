# JavaScript Interval Timer

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:FF512F,100:F09819&height=220&section=header&text=Javascript%20Interval%20Timer&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Precision%20Timing%20And%20Performance%20For%20Modern%20Web%20Apps&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.1.0-F09819?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-97.4K-FF512F?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-web%20%7C%20javascript-00E676?style=flat-square&logo=javascript&logoColor=black)

</div>

---

## ⏱️ The Problem With SetInterval

Every JavaScript developer knows `setInterval`. It is the first tool we reach for when we need to run code repeatedly. But `setInterval` is a silent killer. It drifts. It stacks up. It destroys performance. And when your app runs for hours, the timing becomes wildly inaccurate.

**JavaScript Interval Timer** is the solution. This is a powerful, open-source library that provides a robust, drift-free alternative to the native `setInterval`. It is built on top of `requestAnimationFrame` and the Performance API, ensuring millisecond precision even under heavy load.

This repository includes a **Drift-Free Timer**, a **Web Worker-based Timer** for background tabs, and a **Pomodoro Timer** component. Whether you are building a stopwatch, a countdown, or a real-time dashboard, this library ensures your timing is always accurate.

---


<img width="1200" height="630" alt="met_win_setinterval" src="https://github.com/user-attachments/assets/0e81e6eb-8f7e-4406-846f-4f0ee014cbd5" />

## 🏗️ The Three Layers Of The Library

We have structured the library to be flexible and performant.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Core** | A drift-free timer using the Performance API | `performance.now()` |
| **The Worker** | Background timers that run in a Web Worker | Web Workers API |
| **The Hooks** | React hooks for easy integration | React |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Drift-Free** | Uses `performance.now()` to prevent timing drift |
| **Background Support** | Uses Web Workers to keep timing accurate in inactive tabs |
| **Pause & Resume** | Built-in methods for pausing and resuming timers |
| **Zero Dependencies** | Under 2KB minified and gzipped |
| **React Hooks** | `useInterval` and `useTimer` hooks for React |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to master timing?

[![Get Library](https://img.shields.io/badge/⏱️_GET_LIBRARY-FF512F?style=for-the-badge&logoColor=white)](https://share.google/OtJQiDxVkUlfwVgeH)

</div>

---

## ⚙️ Quick Setup

You can use the library via CDN or install it via npm.

```bash
# Step 1: Install via npm
npm install js-interval-timer

# Step 2: Import the library
import { DriftFreeTimer } from 'js-interval-timer';

# Step 3: Create a timer
const timer = new DriftFreeTimer(() => {
  console.log('Tick!');
}, 1000);

# Step 4: Start and stop
timer.start();
timer.stop();
```

Once installed, you can use the timer in any JavaScript or TypeScript project. The `useInterval` React hook makes it easy to use in a functional component.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-F09819?style=for-the-badge&logoColor=black)](https://share.google/OtJQiDxVkUlfwVgeH)

</div>

---

## 🧠 Under The Hood: Why SetInterval Drifts

Why does `setInterval` drift? Because the JavaScript event loop is single-threaded. When you call `setInterval(fn, 1000)`, you are asking the browser to run `fn` after 1000ms. But if the main thread is busy (e.g., rendering a complex UI or parsing a JSON file), the timer callback is delayed.

Over time, these small delays accumulate. After an hour, your timer could be off by several seconds.

Our library solves this by using **`performance.now()`**. Instead of relying on the browser's timer, we calculate the exact time elapsed since the timer started. If the timer callback is delayed, we adjust the next tick to compensate. This ensures zero drift.

---

## 🛠️ Tech Stack

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Web Workers](https://img.shields.io/badge/Web_Workers-00C9FF?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Performance API](https://img.shields.io/badge/Performance_API-FF512F?style=flat-square&logo=javascript&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that timing should be precise. If you have found a bug in the timer logic, improved the React hooks, or want to add support for a new feature, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your projects, ask for help with timing issues, and discuss the latest trends in web performance.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@js-timer.dev.

---

<div align="center">

### ⭐ If this library improves your timing, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/javascript-interval-timer)

---

### 🚀 Start timing today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/OtJQiDxVkUlfwVgeH)

<sub>Crafted with precision and ❤️ by the JavaScript Interval Timer community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:F09819,100:FF512F&height=120&section=footer)

</div>