## AI Website Agent

## Description
AI Website Generator Agent is an AI-powered application that creates complete websites from natural language prompts. Users simply describe the website they want, and the AI generates the project structure, HTML, CSS, JavaScript, and other required files automatically.

## Features
- 🧠 Generate websites from text prompts
- 📁 Automatically create project folders and files
- 💻 Generate HTML, CSS, and JavaScript
- 🔄 Modify existing websites using AI
- ⚡ Fast website generation
- 🤖 Powered by Google's Gemini API

## Tech Stack
- Node.js
- JavaScript
- Large Language Model
- Gemini API

## 📂 Project Structure


ai-website-agent/
├── .env                  # Environment variables (API Keys)
├── index.js              # Core agent logic and CLI prompt handler
├── package.json          # Project dependencies and metadata
└── generated-sites/      # Output directory for AI-created websites
    └── [project-name]/   # Dynamic folder created per prompt
        ├── index.html
        ├── style.css
        └── script.js

## Installation

1. Clone the repository

2. initialize the project
   
   npm init

3. install the required dependencies

npm install @google/genai readline-sync child_process util os dotenv/config

## Configuration

Create a `.env` file and add your API key :

GEMINI_API_KEY=your_api_key




