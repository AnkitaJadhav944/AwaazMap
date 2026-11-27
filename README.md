# AwaazMap

A lightweight voice-first civic issue reporting prototype for public infrastructure and civic services.

## Features
- Report garbage, road, water, streetlight, drainage and other issues
- Kannada, Hindi and English speech input where supported by the browser
- Location/landmark field and generated complaint tracking IDs
- Complaint tracking and a simple community dashboard
- Browser localStorage for demo data

## Run locally
Open `index.html` in a modern browser. No package installation is required.

## Docker
Build: `docker build -t awaazmap .`
Run: `docker run --rm -p 8080:80 awaazmap`
Open `http://localhost:8080`.

## Demo limitations
This is a front-end prototype. Reports are stored only in the browser used to submit them; they are not sent to a government department or shared between devices. A production system needs a secure backend, database, authentication, moderation and verified civic-authority integration.
