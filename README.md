# 📄 AI Document Processing Pipeline

An intelligent, fully software-based data pipeline that transforms raw document images into structured, actionable text data using AI. 

This project bridges a modern Next.js frontend with a secure Node.js backend, acting as a "Digital Eye" for automated data entry. It is built entirely with software components—no hardware or IoT dependencies required.

## ✨ Features

* **Custom Drag-and-Drop UI:** Native HTML5 and React state implementation for file uploads (zero external drag-and-drop libraries), keeping the bundle size lean.
* **Secure JWT Authentication:** An integrated security layer ensuring only authorized users can access the AI processing endpoints.
* **Seamless API Gateway Routing:** A Node.js backend that intercepts frontend requests, validates credentials, and routes images to the AI processing model.
* **Real-Time UI Feedback:** Asynchronous state management featuring loading spinners and dynamic data rendering.
* **Modern Interface:** Polished, responsive results cards styled with Tailwind CSS.

## 🛠️ Tech Stack

* **Frontend:** Next.js, React, Tailwind CSS
* **Backend:** Node.js, Express (API Gateway)
* **Authentication:** JSON Web Tokens (JWT)
* **Architecture:** 100% Software-based Client-Server Model

## 🚀 How It Works

1. **Input:** The user drags and drops an image of a document (e.g., an invoice or receipt) into the Next.js drop zone.
2. **Authentication:** The client securely attaches a JWT to the Authorization header.
3. **Processing:** The Node.js API Gateway receives the payload, verifies the token, and hands the image off to the AI model.
4. **Output:** The AI extracts the text, returns it to the client, and the UI populates a beautifully formatted Tailwind card with the data.

## 💻 Getting Started

### Prerequisites
* Node.js installed on your local machine
* A valid JWT for testing the authentication flow

### Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/ai-document-pipeline.git](https://github.com/yourusername/ai-document-pipeline.git)
