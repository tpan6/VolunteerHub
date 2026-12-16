# VolunteerHub

A website for finding volunteer shifts near you and signing up for them. Four of us built it for
the 2025 Congressional App Challenge.

Volunteers can browse opportunities on a map, filter by category, date and location, pick a time
slot and book it (a bit like reserving a table on OpenTable), then keep track of their bookings and
hours on a dashboard. Organizations get their own login where they post opportunities and see who
signed up, and there's an admin side for managing users, organizations and bookings.

Built with Flask, SQLAlchemy and SQLite, plain HTML/CSS/JS with Jinja templates, and Google Maps for
the map page.

## Running it locally

Needs Python 3.8 or newer. There are `setup.sh` / `setup.bat` scripts that do most of this for you,
or by hand:

```bash
git clone https://github.com/tpan6/VolunteerHub.git
cd VolunteerHub
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then fill it in, see below
flask init-db
python app.py
```

Then go to http://localhost:3000.

`flask init-db` wipes the database and loads sample organizations and opportunities (all around
Massachusetts) plus a few test accounts:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@volunteerhub.com` | `admin123` |
| Organization | `manager@bostongreen.org` | `org123` |

Volunteers just sign up normally. Change these passwords before putting it anywhere public.

### .env

- `SECRET_KEY`: any long random string.
- `GOOGLE_MAPS_API_KEY`: needed for the map page. Steps in [GOOGLE_MAPS_SETUP.md](GOOGLE_MAPS_SETUP.md).
- `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`: optional, turns on "Sign in with Google". Steps in
  [GOOGLE_OAUTH_SETUP.md](GOOGLE_OAUTH_SETUP.md). Without them you just use email and password.

For hosting it somewhere, see [DEPLOYMENT.md](DEPLOYMENT.md).

## What's where

```
app.py          all the routes (volunteer, organization, admin, Google login) and the init-db command
models.py       User, Organization, Opportunity, TimeSlot, Booking
templates/      the Jinja pages
static/         css and js
```

## Who did what

- **Tobias**: home page
- **Sreehass**: map and browse page
- **Thomas**: booking flow and time slots
- **Eshaan**: login, sign up and the volunteer dashboard

## Stuff we didn't get to

- email reminders before a shift
- calendar export
- reviews for organizations
- a mobile app

## Contact

Open an issue, or email volunteerhub6@gmail.com.

MIT license.
