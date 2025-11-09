# Internship Task 3 — Customized Mazer-style Admin Dashboard

**Project Title:** Internship Task 3 (Purple Theme Dashboard)  
**Developer:** Kaga Dastagiri (GitHub: https://github.com/Das-tagiri)

## Overview
This project is a customized Bootstrap 5 dashboard built from the open-source Mazer template.  
It demonstrates UI adaptation, data binding from JSON, and responsive front-end development.

## Features
- Dashboard metrics (Users, Orders, Revenue)
- Users page (loaded dynamically from `data.json`)
- Reports page with a sample Chart.js line graph
- Modern purple theme with Bootstrap 5
- Fully responsive layout

## Technologies Used
- HTML5, CSS3, Bootstrap 5
- JavaScript (ES6)
- Chart.js for charts
- JSON for sample data

## How to Run Locally
1. Extract the project folder.
2. Open `index.html` directly in your browser.
3. (Optional) To run with a local server:
   ```bash
   python -m http.server 8000
   ```
   Then open http://localhost:8000

## File Structure
```
internship-task3/
├── index.html
├── pages/
│   ├── users.html
│   └── reports.html
├── assets/
│   ├── css/style.css
│   ├── js/main.js
│   ├── images/logo.png
│   └── vendor/chart.min.js
├── data/data.json
└── README.md
```

## Deployment
Can be deployed easily to **Netlify** or **GitHub Pages** (no build step required).

## License
MIT License © 2025 Kaga Dastagiri
