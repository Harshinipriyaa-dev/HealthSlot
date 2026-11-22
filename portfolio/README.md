# HealthSlot portfolio (HTML + CSS + JS only)

Run: `python3 -m http.server 8000` in this folder, then open http://localhost:8000
(or use VS Code Live Server). No install or build step. PDF checks need a server (not file://).

## Edit here
- js/data.js : live demo URL (`demo`), team (`team`), experiments (`exps`), stakeholder text and features (`roles`), tech stack (`tech`).
- css/style.css : colours are the variables at the top (:root).
- Images: public/images/stakeholders/{patient,doctor,receptionist,management}.png
          public/images/team/member1..4.png
          public/images/dashboards/{patient,doctor,receptionist,management}.png
- PDFs: experiments/exp1.pdf ... exp10.pdf
Missing images show a CSS placeholder; missing PDFs show a friendly message.
Page content is rendered by js/main.js; each .html file only sets data-page.
