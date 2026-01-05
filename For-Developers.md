# Developer Guide

This page explains how Mist.AI is built.

## Stack

- Python (Flask backend)
- HTML / CSS / JS frontend
- Gemini, Command-R, Mistral APIs
- Tavily Search API
- Showdown + CodeMirror for rendering

---

## Backend Overview

The `/chat` route coordinates:

- message handling
- model selection
- grounding logic
- thread memory
- logging
- file processing

As Mist.AI grows, code has been separated into modules to stay organized.

---

## Browser Extension

Built for:

- Chrome (Manifest V3)
- Firefox (Manifest V2)

Communicates with the web app to send context.
