# ai-newsletter-multi-agent-system
Built an end-to-end multi-agent AI pipeline that ingests real-time news, filters noise, generates insights, and delivers personalized newsletters via automated workflows (n8n + LLMs).
Overview
This project is an AI-driven newsletter automation system that collects real-time news from multiple sources, processes it using a multi-agent pipeline, and delivers personalized email summaries to users. The system is designed to reduce manual effort in content curation while improving the relevance and quality of information delivered.

Problem Statement:

Staying updated with relevant news requires significant time and effort. Most available content includes noise, repetitive information, and negative or low-value articles. Manual curation is inefficient and does not scale for multiple users.

Solution:

This system automates the end-to-end workflow of news aggregation, processing, and delivery. It uses a multi-agent architecture to:
Collect news from external sources
Summarize content using language models
Filter out irrelevant or low-quality information
Generate structured insights
Deliver personalized newsletters via email

System Architecture:

The system follows a pipeline-based architecture:
User Input → Webhook → Data Storage → News Fetching → AI Agents → Email Delivery

Components:

Frontend Interface: Collects user name and email via a web form
Webhook (n8n): Receives user data and triggers the workflow
Data Storage: Stores user details using Google Sheets
News Source: Fetches real-time data using RSS feeds
AI Processing Layer:
Summarization agent
Filtering agent
Insight generation agent
Formatting agent
Delivery Layer: Sends final newsletter via email (Gmail API)

Key Features:

Multi-agent AI pipeline for modular processing
Automated news summarization and filtering
Personalized email newsletter generation
End-to-end workflow automation using n8n
Integration with external APIs (RSS, Gmail, Google Sheets)
Scalable design for handling multiple users

Tech Stack:

Python
n8n (workflow automation)
LLM APIs (Gemini)
Google Sheets API
Gmail API
REST APIs
HTML, CSS, JavaScript (frontend)

Impact:

Reduced manual content curation effort by approximately 90%
Decreased time required for research and summarization by approximately 40%
Enabled scalable, automated newsletter generation for multiple users

How It Works:

User submits name and email through the frontend interface
Webhook triggers the n8n workflow
User data is stored in Google Sheets
RSS feeds are fetched and processed
AI agents:
Summarize content
Filter unwanted or negative news
Add contextual insights
Format the output into an email-ready structure
Final newsletter is sent to the user via email
