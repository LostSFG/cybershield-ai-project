# CyberShield AI

ScamShield fraud-message detector - analyzes messages to detect scam attempts and provides fraud analysis.

## Overview

CyberShield AI is a web-based application that uses OpenRouter AI models to analyze messages for scam indicators. It provides:
- Message analysis to detect scam patterns
- Persona-based sabotage replies to waste scammers' time
- API endpoints for integration with other tools

## Project Structure

```
cybershield-ai/
├── server.js          # Main Express application
├── package.json       # Dependencies and scripts
├── .env               # Environment variables (API key, port)
├── .env.example       # Example environment variables
├── RUN.md             # Run instructions
├── public/            # Frontend files
│   └── index.html     # Web interface
└── node_modules/      # Dependencies
```

## Setup & Installation

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy the example environment file and add your OpenRouter API key:

```bash
cp .env.example .env
```

Edit `.env` and set your `OPENROUTER_API_KEY`:

```
OPENROUTER_API_KEY=your_api_key_here
OPENROUTER_MODEL=meta-llama/llama-3.3-70b-instruct:free
PORT=3000
```

### 3. Start the server

```bash
npm start
```

Or for development:

```bash
npm run dev
```

The server will run on `http://localhost:3000`

### 4. Access the interface

Open your browser and navigate to `http://localhost:3000`

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/api/analyze` | POST | Analyze a message for scam indicators. Requires API key. |
| `/api/sabotage` | POST | Generate humorous replies to waste scammers' time. Requires API key. |
| `/api/status` | GET | Check if API key is configured and model info. |

## Without API Key

The application runs in demo mode without an API key. Features that require the OpenRouter API will return simplified demo responses.

## Notes

- **Never commit your `.env` file** containing real API keys to version control
- The `.env` file is gitignored to prevent accidental key exposure
- To use full API features, obtain an OpenRouter API key from [openrouter.ai](https://openrouter.ai)