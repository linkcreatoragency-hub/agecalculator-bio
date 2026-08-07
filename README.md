# AgeCalculator.bio

Free online age calculator and date tools. Static site deployed on Vercel at https://agecalculator.bio

## Pages

- `/` — Age Calculator (main tool)
- `/date-calculator` — Days between two dates
- `/birthday-calculator` — Live birthday countdown
- `/age-difference-calculator` — Age gap between two people
- `/blog` + 4 articles
- About, Contact, Privacy Policy, Terms

## Development

Pure static HTML/CSS/JS — no build step required to deploy. Page shells are assembled from templates in `_build/` (run `python3 _build/assemble.py` after editing templates or bodies).
