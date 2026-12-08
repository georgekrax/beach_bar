> **Project Status:** :rocket: Actively being refactored and updated as of December 2026.

#beach_bar helps tourists and locals in Greece find and secure a spot at a beach bar before they leave home. Most of us don't live steps from the sea, so a beach day means travelling from the city or a mountain village, often 30 to 60 minutes each way. Too often we arrive to find nothing left. #beach_bar makes sure the trip is worth it.

## The problem

- Beach bars fill up fast during peak summer, especially on weekends and holidays.
- There is no easy way to check availability or reserve a spot in advance.
- People travel long distances only to find overpriced sunbeds or tables.

## The solution

#beach_bar connects beachgoers with beach bars in real time:

- **For users:** search beach bars by location, date and party size, check availability, and reserve a spot.
- **For beach bars:** manage capacity, accept reservations, and reduce no-shows and guesswork.

## Features

- :mag_right: Search and filter beach bars by area, date, reviews, and number of people
- :date: Online booking and confirmation
- :white_check_mark: Beach bar profiles (photos, amenities, location, transparent pricing in advance)
- :office_worker: Dashboard for beach bar owners to manage spots, reservations and payments all in one place
- TODO: Multilingual support (EL/EN)

## Tech stack

- **Frontend:** Next.js, Chakra UI, custom NPM package "@hashtag-design-system/components"
- **Backend:** TypeScript, GraphQL (Apollo)
- **Database:** PostgreSQL, Redis, Prisma ORM
- **Other:** Stripe (Connect), AWS S3