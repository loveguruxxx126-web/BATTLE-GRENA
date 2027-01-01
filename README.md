# BATTLE GRENA — Tournament Arena

Responsive dark-and-red starter UI for the BATTLE GRENA Free Fire tournament platform.

## Current scope
- Player tournament discovery screen
- Tournament cards with mode, entry fee, prize pool, schedule and slots
- Local demo registration interaction
- Player navigation for registrations, payments and profile placeholders
- Admin demo dashboard and navigation
- Local draft tournament creation

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
```

## Important
This is the first UI prototype. It does not yet include real accounts, database persistence, UPI processing, payment screenshot storage, room credentials, or secure admin authorization. Demo data resets when the page is refreshed.

## Next phases
1. Supabase database, Row Level Security and authentication
2. Player profile and Free Fire ID
3. Tournament registration and team members
4. Manual UPI payment submission and admin verification
5. Match rooms, results and announcements
6. Secure admin roles, testing and deployment
