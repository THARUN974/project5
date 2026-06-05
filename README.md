💻 Online Code Editor

A browser-based IDE that allows users to write, execute, and test code in multiple programming languages directly from their web browser. The application features a ReactJS frontend, Node.js backend, and integrates with the Judge0 API for secure code execution.

🚀 Features

- Multi-language code execution
- Supports Python, JavaScript, Java, and C++
- Custom input support
- Real-time output display
- Simple and responsive user interface
- Backend API integration for code execution

🛠️ Tech Stack

Frontend

- ReactJS
- HTML
- CSS
- Axios

Backend

- Node.js
- Express.js

API

- Judge0 Code Execution API

📦 Installation

Clone Repository

git clone https://github.com/THARUN974/online-code-editor.git
cd online-code-editor

Backend Setup

cd backend
npm install
npm start

Frontend Setup

cd frontend
npm install
npm start

📂 Project Structure

online-code-editor/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   └── package.json
│
└── README.md

🎯 How It Works

1. Select a programming language.
2. Write code in the editor.
3. Provide custom input if required.
4. Click Run Code.
5. The backend sends the code to Judge0 API.
6. Output is displayed instantly in the browser.

📸 Screenshots

Add screenshots inside a "screenshots" folder and update the image paths below.

![Editor](./screenshots/editor.png)
![Output](./screenshots/output.png)

🔮 Future Enhancements

- Syntax highlighting
- Dark mode
- User authentication
- Code saving and sharing
- Execution history
- Additional language support

📄 License

This project is created for educational and learning purposes.
