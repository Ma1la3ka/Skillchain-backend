# Skillchain
# SkillChain Backend

Skillchain helps artisans in Africa gain visibility for their skills and connects them 
with clients looking for trusted workers. This is the backend API powering that platform.(MVP)

## Features
- Artisan profiles, job posting, direct hire and multi-worker gigs
- Location-based artisan recommendations and price bargaining
- Escrow payments and bank withdrawals via Squad
- Auto-release of escrow when a client doesn't review verified work in time
- Fix requests and disputes
- Token authentication and rate limiting

## Tech Stack
- Python, Flask
- MySQL
- APScheduler for background jobs
- Squad (payments), Cloudinary (media)

## Project Structure
├── main.py              # App factory, CORS, blueprint registration
├── config.py            # App configuration (secrets, cookies, allowed origins)
├── database.py          # DB connection/setup
├── database_helper.py   # Query helpers
├── scheduler.py         # Background job: auto-release escrow after 24h
├── utils.py             # Shared utilities
└── routes/              # API endpoints (blueprints)

─ routes/              # API endpoints (blueprints)

## Setup
```bash
git clone https://github.com/Ma1la3ka/Skillchain-backend
cd Skillchain-backend
pip install -r requirements.txt
python main.py
```
