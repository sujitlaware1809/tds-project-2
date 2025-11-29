---
title: LLM Analysis Agent
emoji: 🤖
colorFrom: blue
colorTo: purple
sdk: docker
pinned: false
app_port: 7860
---

# LLM Analysis Agent

An AI-powered agent that solves various tasks using LangGraph and Google's Gemini model.

## Features

- Automated task solving using LLM agents
- Web scraping with Playwright
- FastAPI backend for task submission

## API Endpoints

- `GET /` - Welcome message
- `GET /healthz` - Health check
- `POST /solve` - Submit task for solving

## Configuration

Set these secrets in HuggingFace Space Settings:

- `EMAIL` - Your email address
- `SECRET` - Authentication secret for the API
- `GOOGLE_API_KEY` - Your Google Gemini API key

## Usage

Send a POST request to `/solve`:

```json
{
    "url": "https://your-task-url.com",
    "secret": "your_secret"
}
```
