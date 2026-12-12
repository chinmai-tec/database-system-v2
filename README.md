# database-system-v2
# Esports Database System (v2)

A Flask + SQLite web app for managing esports players, teams, and tournaments. It has an admin dashboard, a public player sign-up page, and a read-only database viewer.

## What's New in v2

- **Database viewer** (`/database`): a read-only view of every table exactly as stored, with row counts
- **Public registration** (`/register`): players can sign themselves up without logging in
- **Duplicate protection**: the same gamertag can't be registered twice on the same team (case-insensitive)
- Shared validation logic for the admin "Add Player" form and the public registration form

## Features

- **Admin login** with session-based authentication
- **Dashboard** with totals (players, teams, tournaments, games), team rosters, and the 5 latest tournaments
- **Players**: list, add, delete
- **Teams**: list with player counts, delete (also removes the team's players)
- **Tournaments**: list, delete
- **Raw database viewer** for inspecting any table
- **Public player registration**
- New teams are created automatically when a player is added to a team that doesn't exist yet
- Per-game accent colors (Valorant, CS2, League of Legends, with fallback colors for other games)
- Form validation: all fields required, age must be between 10 and 60

## Tech Stack

- **Backend:** Python, Flask
- **Database:** SQLite (`esports.db`)
- **Frontend:** Jinja2 templates, HTML, CSS

## Project Structure

```
database-system/
├── app.py              # Flask app, routes, and database helpers
├── esports.db          # SQLite database
└── templates/
    ├── login.html
    ├── register.html
    ├── dashboard.html
    ├── players.html
    ├── add_player.html
    ├── teams.html
    ├── tournaments.html
    └── database.html
```

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/chinmai-tec/database-system.git
cd database-system

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install flask
```

### Run

```bash
python app.py
```

Open **http://127.0.0.1:5000**.

- Admins log in at `/login`
- Players can sign up at `/register`

## Configuration

Settings are read from environment variables:

| Variable         | Default                      | Description               |
|------------------|------------------------------|---------------------------|
| `SECRET_KEY`     | `change-me-before-deploying` | Flask session signing key |
| `ADMIN_USER`     | `admin`                      | Admin username            |
| `ADMIN_PASSWORD` | `admin`                      | Admin password            |

> **Important:** change all three before deploying anywhere public, and run with `debug=False`.

```bash
export SECRET_KEY="a-long-random-string"
export ADMIN_USER="myadmin"
export ADMIN_PASSWORD="a-strong-password"
python app.py
```

## Database Schema

**Teams**

| Column      | Description         |
|-------------|---------------------|
| `TEAM_ID`   | Primary key         |
| `TEAM_NAME` | Team name           |
| `GAME`      | Game the team plays |
| `COUNTRY`   | Team's country      |

**Players**

| Column      | Description            |
|-------------|------------------------|
| `PLAYER_ID` | Primary key            |
| `GAMERTAG`  | In-game name           |
| `REALNAME`  | Real name              |
| `AGE`       | Age                    |
| `ROLE`      | In-game role           |
| `TEAM_ID`   | Foreign key to `Teams` |

**Tournaments**

| Column          | Description              |
|-----------------|--------------------------|
| `TOURNAMENT_ID` | Primary key              |
| ...             | Other tournament details |

## Routes

| Route                      | Method   | Access | Description                       |
|----------------------------|----------|--------|-----------------------------------|
| `/login`, `/logout`        | GET/POST | Public | Admin authentication              |
| `/register`                | GET/POST | Public | Player self-registration          |
| `/`                        | GET      | Admin  | Dashboard                         |
| `/players`                 | GET      | Admin  | List players                      |
| `/players/add`             | GET/POST | Admin  | Add a player                      |
| `/players/<id>/delete`     | POST     | Admin  | Delete a player                   |
| `/teams`                   | GET      | Admin  | List teams                        |
| `/teams/<id>/delete`       | POST     | Admin  | Delete a team and its players     |
| `/tournaments`             | GET      | Admin  | List tournaments                  |
| `/tournaments/<id>/delete` | POST     | Admin  | Delete a tournament               |
| `/database`                | GET      | Admin  | Read-only viewer for all tables   |

## Roadmap

- Edit players, teams, and tournaments
- Add tournaments from the UI
- Search and filtering
- Protect the public registration form against spam

## License

Add your license here (e.g., MIT).
