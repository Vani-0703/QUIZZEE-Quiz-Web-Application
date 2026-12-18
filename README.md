# QUIZZEE – Online Quiz & Examination Web Application

A responsive, standalone browser-based quiz and examination preview.

## Run locally

Open `index.html` in a modern web browser, or serve this repository with any static web server.

## Current capabilities

- Eight subject tracks with a bundled question catalog
- Multiple-choice examinations and coding-question interfaces
- Browser-local preview scoring and result display
- Light and dark themes

## Important deployment note

This repository currently contains the standalone frontend preview only. Authentication, persistent server-side attempts, and actual code execution require a separately deployed backend API and a configured Judge0-compatible runner. Until that backend is connected, the app operates in offline preview mode; code execution is not active.

## Deployment

The static frontend is compatible with Vercel. The project root contains `index.html`.
