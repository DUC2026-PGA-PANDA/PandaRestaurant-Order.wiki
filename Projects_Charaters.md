Project Charter (Revised Week 5)
1. Problem Statement
Restaurants lose ~15% of orders due to manual errors (wrong items, lost tickets) from phone/paper orders. A Telegram bot eliminates errors, provides real-time tracking, and requires zero installation for customers.

2. Project Objectives (SMART)
Criterion	Objective
Specific	Telegram bot for menu browsing, cart, ordering, and staff notifications
Measurable	10 concurrent users, <5s response, >95% order accuracy
Achievable	Yes – 5 members, 7 weeks, Python + Telegram API
Relevant	Directly solves restaurant's manual order problem
Time-bound	Complete by Week 12 (April 24, 2026)
3. Scope Boundaries
✅ In-Scope	❌ Out-of-Scope
User registration (/start)	Credit card / Bakong payment
Menu browsing (4 categories)	Multi-language (Khmer)
Cart management	GPS delivery tracking
Order placement & tracking	Loyalty points / discounts
Staff notifications	Mobile app or web dashboard
Admin menu management	Table reservation
Basic sales report (CSV)	SMS/Email notifications
4. Technical Constraints
Constraint	Detail
Budget	$0 (free tiers: Railway, Imgur, PostgreSQL)
Platform	Telegram Bot API + python-telegram-bot v20
Database	SQLite (dev) / PostgreSQL (prod)
Language	Python 3.11+
Concurrency	10+ simultaneous users
Response Time	< 2 seconds per command
Staff Access	Hardcoded Telegram IDs in .env
5. Success Criteria
✅ All 10 in-scope features working

✅ UAT passes with real restaurant staff

✅ Order accuracy > 95%

✅ Bot live on Railway

Team: Mengly (PM), Roth & Net (Devs), Phros & Chanrey (QA)