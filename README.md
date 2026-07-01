# Facebook Auto Post — n8n Workflow

Automated multi-image Facebook posting system built with n8n.

## Features
- Reads content from Google Sheets
- Generates captions using Groq AI
- Generates hashtags using OpenAI
- Uploads multiple images to Facebook
- Publishes as multi-image album post

## Tech Stack
- n8n (Automation)
- Groq (Caption Generation)
- OpenAI (Hashtag/SEO)
- Facebook Graph API v19.0
- Google Sheets (Content Source)
- Cloudinary (Image Hosting)

## Workflow Nodes
1. Schedule Trigger
2. Get row(s) in sheet
3. AI Agent (Groq)
4. Hashtag Generator (OpenAI)
5. Split FB Image URLs
6. Check FB Image
7. Upload FB Photo
8. Aggregate FB Photo IDs
9. Publish FB Album

## Author
Swathishri — Billiontags Creations Pvt Ltd
