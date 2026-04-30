# 💬 Facebook Auto Comment Reply — n8n Workflow

An n8n workflow that automatically reads new comments on your Facebook Page 
posts and replies to them using Google Gemini AI — without ever replying to 
the same comment twice. Runs on a schedule every 30 minutes and sends you a 
Gmail notification after each reply.

## ✨ What it does

- Fetches your latest Facebook Page posts every 30 minutes
- Retrieves all comments on those posts including existing replies
- Skips comments your page has already replied to
- Classifies each new comment (question / praise / complaint / spam) using Gemini
- Generates a warm, on-brand reply tailored to the comment type
- Posts the reply directly via the Facebook Graph API
- Sends you a Gmail summary of every reply sent

## 🔧 Tech stack

| Layer | Tool |
|-------|------|
| Automation | n8n (self-hosted) |
| AI model | Google Gemini 2.5 Flash |
| Social API | Facebook Graph API v19 |
| Notifications | Gmail (OAuth2) |

## 🚀 Setup

1. Import `workflow.json` into your n8n instance
2. Add your **Facebook Page access token** to all HTTP Request nodes
3. Replace `YOUR_PAGE_ID` in the filter code node with your actual Page ID
4. Connect your **Google Gemini API** credentials
5. Connect your **Gmail OAuth2** credentials and set your notification email
6. Activate the workflow — it runs automatically every 30 minutes

## 📋 Requirements

- n8n v2.16+ (self-hosted)
- Facebook Page with admin access + a long-lived Page access token
- Google Gemini API key
- Gmail account connected via OAuth2

## 📝 Notes

- The workflow checks existing replies using the Facebook Graph API 
  `comments{id,from,message}` field — no external database needed
- Easily adaptable to any Facebook Page by swapping the Page ID, 
  access token, and brand voice in the Gemini prompt
- Built for **Antiquette**, a fashion brand that wanted to stay 
  responsive to every customer comment without manual effort
