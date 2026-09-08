# 🖥️ ROOT_ict OS Kernel Simulator - V2

An interactive, web-based educational tool designed to help students understand **Operating System Process State Management**. Built for [ROOTICT.LK](https://rootict.lk/), this simulator challenges students with 20 real-world OS scenarios, requiring them to manually dispatch, block, and terminate processes using a drag-and-drop interface.

## ✨ Key Features

* **Interactive Process Management:** Drag and drop processes across states (`New`, `Ready`, `Running`, `Blocked/Waiting`, `Terminated`).
* **Bilingual Scenarios:** 20 built-in questions (ranging from basic 2-process setups to advanced SJF and Round Robin context switching) provided in both **English and Sinhala**.
* **Strict Exam Environment:** 
  * Dual timer system (Total Exam Time & Per-Question Time).
  * Real-time UI feedback for timer thresholds (Green → Yellow → Red).
* **Smart Validation:** Prevents invalid OS states (e.g., restricting the CPU/Running state to a single process at a time).
* **Cross-Platform & Mobile Ready:** Fully responsive design with integrated touch-screen polyfills for seamless drag-and-drop on mobile devices and tablets.
* **Automated Evaluation:** Compiles the student's actions, time taken, and skipped questions into a structured **JSON report** that is automatically downloaded at the end of the session.
* **WhatsApp Submission Flow:** Built-in UI guiding students to submit their final JSON answer sheet directly via WhatsApp.

## 🚀 Tech Stack

* **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
* **Dependencies:** [Mobile Drag Drop Polyfill](https://github.com/timruffles/mobile-drag-drop) (For touch device support)
* **Architecture:** Zero-dependency, client-side only. No backend or database required.

## 🛠️ How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/root_ict-os-kernel-simulator.git](https://github.com/yourusername/root_ict-os-kernel-simulator.git)
