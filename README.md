# CampusMate AI — Your Study Companion

[![HTML5](https://img.shields.io/badge/HTML5-markup-orange?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-styles-blue?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

CampusMate AI is a browser-based study companion prototype for computer science and engineering (CSE) students. It brings a topic explainer, a time-blocked study planner, and categorized technical interview practice together in one responsive interface.

## Live Demo

Try CampusMate AI at [https://campusmate-ai-olive.vercel.app/](https://campus-mate-ai.vercel.app/).

> **Prototype notice:** The “AI” assistant is a simulated, local keyword-matching demo. It does not call Claude or another AI service. The application has no backend, and user activity is not saved across page reloads.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Folder Structure](#folder-structure)
- [Installation and Setup](#installation-and-setup)
- [How to Run the Project](#how-to-run-the-project)
- [Usage Instructions](#usage-instructions)
- [Author / Developer](#author--developer)

## Problem Statement

Students often need to switch between resources when reviewing concepts, organizing study time, and preparing for technical interviews. CampusMate AI is a small prototype exploring how those study activities can be presented in a single, approachable dashboard. Its explanations and interview answers are examples bundled with the page, not a substitute for a live AI tutor or authoritative course material.

## Objectives

- Provide quick, structured explanations for a selection of common CSE topics.
- Help students make a prioritized study schedule from available time and subjects.
- Offer categorized technical and HR interview questions with sample answers.
- Present these tools in a responsive interface that works on desktop and mobile browsers.

## Key Features

All features below are implemented in the current HTML prototype:

- **Dashboard:** Navigate between the study tools, edit the displayed student name, view a rotating study tip, and see summary values.
- **Study Assistant:** Ask a question or choose a sample prompt. Matching is done against a built-in keyword knowledge base; matched topics receive an explanation, example, key points, and a practice prompt. Unmatched questions receive a fallback message.
- **Study Planner:** Add or remove subjects, select High/Medium/Low priority, choose a start time and available hours, and generate a schedule. Study time is allocated by priority, divided into sessions of up to 45 minutes, and separated by short breaks.
- **Interview Preparation:** Browse questions by category, expand answers, mark questions as practiced, and view an in-session progress indicator. Categories include DSA, OOP, DBMS, OS, Networks, and HR.
- **Responsive navigation and layout:** Includes a desktop sidebar and a mobile tab bar, with layouts adjusted for smaller screens.
- **In-memory interaction state:** Question history, practiced-question selections, and other interactive state exist only for the current page session and reset on reload.

### Prototype limitations

- Assistant answers come only from the static sample knowledge base; no model or external API is called.
- Dashboard values are demonstration summaries, not durable or independently tracked study records.
- There is no account system, database, or cross-session persistence.

## Technology Stack

| Technology | Use |
| --- | --- |
| HTML5 | Page structure and application views |
| CSS3 | Inline styling, responsive layouts, and visual components |
| Vanilla JavaScript (ES6+) | Navigation, local knowledge matching, schedule generation, and interview interactions |
| Google Fonts (Inter and Source Serif 4) | Optional externally loaded typography |

The application has no framework, package manager, build step, or project dependency installation. If Google Fonts cannot be reached, the CSS includes system-font fallbacks.

## Project Architecture

CampusMate AI is a single-page, static web application implemented entirely in `CampusMate AI.html`:

1. **Markup** defines the dashboard, assistant, planner, interview views, and responsive navigation.
2. **Inline CSS** defines design tokens, shared components, and responsive breakpoints.
3. **Inline JavaScript** keeps interaction state in memory and updates the page:
   - Navigation switches the visible view.
   - The assistant searches a local array of topic keywords and renders either a matching sample answer or a fallback.
   - The planner allocates available study minutes according to subject priority and builds a timeline.
   - Interview questions and answers come from a static category-based question bank.

There is no server-side application code, data store, or API integration in the repository.

## Folder Structure

```text
CampusMate-AI/
├── CampusMate AI.html   # Complete standalone application (HTML, CSS, JavaScript)
└── README.md            # Project documentation
```

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/himatentu/CampusMate-AI.git
   ```

2. Enter the project directory:

   ```bash
   cd CampusMate-AI
   ```

No dependency installation or build configuration is required. A modern web browser is sufficient.

## How to Run the Project

The project is a standalone HTML file and requires no build or dependency installation. From the repository folder in Windows PowerShell, open it in your default browser with:

```powershell
Start-Process ".\CampusMate AI.html"
```

Alternatively, double-click `CampusMate AI.html` in File Explorer.

To serve it locally instead, if Python is installed, run:

```bash
py -m http.server 8000
```

Then open [http://localhost:8000/CampusMate%20AI.html](http://localhost:8000/CampusMate%20AI.html). Stop the server with `Ctrl+C`.

## Usage Instructions

1. Start on the dashboard and use the sidebar or mobile tab bar to open a tool.
2. In **Study Assistant**, enter a question or select a sample prompt. Questions matching supported keywords get a structured sample explanation; other questions show the prototype fallback.
3. In **Study Planner**, set the start time and available hours, adjust the subject names and priorities, then select **Generate schedule**. The planner displays study sessions, breaks, and a finish time.
4. In **Interview Preparation**, select a category, open a question to read its sample answer, and use its checkbox to mark it practiced.
5. Return to the dashboard to see the current prototype summary. Reloading the page resets session state.

## Author / Developer

- **[Hima Bindu Tentu](https://github.com/himatentu)**

