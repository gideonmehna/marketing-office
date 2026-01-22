# Marketing Automation System

Unified marketing automation platform with shared infrastructure and independent agents for scraping, email, and blog content.

## Quick Start

1. Start infrastructure:
```
docker-compose -f docker-compose.infrastructure.yml up -d
```

2. Verify infrastructure:
```
python scripts/verify_infrastructure.py
```

3. Run scraper agent:
```
docker-compose -f agents/scraper/docker-compose.yml up
```

4. Open dashboard:
- http://localhost:3000

## Services

- API: http://localhost:8000 (docs at `/docs`)
- Dashboard: http://localhost:3000
- Database: localhost:5432 (user: marketing, pass: marketing)

## Environment Variables

Create a `.env` file in the project root:
```
# LLM
GEMINI_API_KEY=your_key_here
ANTHROPIC_API_KEY=your_key_here

# Email (for email agent)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password

# WordPress (for blog agent)
WORDPRESS_URL=https://yourblog.com
WORDPRESS_USER=your_username
WORDPRESS_PASSWORD=your_app_password
```

## Verification

- Infrastructure: `python scripts/verify_infrastructure.py`
- API: `python scripts/test_api.py`
- Shared lib: `python scripts/verify_phase2.py`
- Full system: `python scripts/full_system_test.py`

## Folder Structure

```
infrastructure/   # Database, API, Dashboard
shared/           # Shared library for all agents
agents/           # Scraper, Email, Blog agents
scripts/          # Verification scripts
docs/             # Troubleshooting and documentation
```

## Troubleshooting

See `docs/TROUBLESHOOTING.md`.
# marketing-office
