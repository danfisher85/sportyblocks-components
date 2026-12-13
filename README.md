# SportyBlocks free components

20 free sports UI components for React and Tailwind CSS 4: scoreboards, player cards, standings, fixtures, results, line-ups, rosters, tickets and more. For football, soccer, basketball, hockey and other team sports. Each one is a single JSX file with sample data written in, light and dark mode, and no packages to add beyond `@heroicons/react` for one of them.

They are the free part of [SportyBlocks](https://sportyblocks.com?ref=github), a library of 87 sports components with React and HTML versions and Figma files.

Version 1.2.1. [CHANGELOG.md](CHANGELOG.md) lists what changed in each version, so you know which components to install again.

## Install with the shadcn CLI

In a project with Tailwind CSS 4 and [shadcn](https://ui.shadcn.com/docs/installation):

```bash
npx shadcn@latest add https://sportyblocks.com/r/scoreboard-1.json
```

The component lands in `components/sportyblocks/`, and the SportyBlocks colour tokens are added to your CSS. To use short names, add the registry once:

```bash
npx shadcn@latest registry add @sportyblocks=https://sportyblocks.com/r/{name}.json
npx shadcn@latest add @sportyblocks/scoreboard-1
```

With the registry added, AI agents that use the shadcn MCP server (Claude Code, Cursor and others) can search the components and install them for you.

## Copy by hand

1. Add the tokens in [theme.css](theme.css) to your main CSS file, after `@import 'tailwindcss';`.
2. Copy a file from [components/](components) into your project and render it.

Dark mode follows a `dark` class on the page, as in shadcn projects; theme.css sets that up. A few components take the page's text colour, so give the dark page light text (shadcn projects already do).

## For AI coding agents

[AGENTS.md](AGENTS.md) indexes the components with what each one shows, so Claude Code, Cursor, Codex and other agents reuse one instead of writing new markup ([CLAUDE.md](CLAUDE.md) points Claude Code to it). It ends with a short block to paste into your own project's AGENTS.md or CLAUDE.md.

## Components

### Scoreboard 1

Match result scoreboard card: both teams with crests, names, cities and scores, plus the league and date.

![Scoreboard 1](screenshots/scoreboard-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/scoreboard-1.json
```

Source: [components/scoreboard-1.jsx](components/scoreboard-1.jsx). More versions: [Scoreboards](https://sportyblocks.com/blocks/sports/scoreboards?ref=github).

### Scoreboard 9

One-row scoreboard between two team-colour bars: crests and short names, the score, the league and the start time.

![Scoreboard 9](screenshots/scoreboard-9.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/scoreboard-9.json
```

Source: [components/scoreboard-9.jsx](components/scoreboard-9.jsx). More versions: [Scoreboards](https://sportyblocks.com/blocks/sports/scoreboards?ref=github).

### Player card 1

Player profile card with photo, shirt number, name, position and a wins, losses and points summary.

![Player card 1](screenshots/player-card-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/player-card-1.json
```

Source: [components/player-card-1.jsx](components/player-card-1.jsx). More versions: [Player cards](https://sportyblocks.com/blocks/sports/player-cards?ref=github).

### Player card 3

Player profile card with photo, team crest, shirt number, name and position, plus country, age, height and weight.

![Player card 3](screenshots/player-card-3.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/player-card-3.json
```

Source: [components/player-card-3.jsx](components/player-card-3.jsx). More versions: [Player cards](https://sportyblocks.com/blocks/sports/player-cards?ref=github).

### Standings 1

Compact league standings table for a sidebar: eight teams with crests, wins, losses, draws, points and goal difference.

![Standings 1](screenshots/standings-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/standings-1.json
```

Source: [components/standings-1.jsx](components/standings-1.jsx). More versions: [Standings](https://sportyblocks.com/blocks/sports/standings?ref=github).

### Standings 4

Full league table: eight teams with crests, names and cities, wins, losses, draws, points, goal difference, current streak, six more stat columns and a total.

![Standings 4](screenshots/standings-4.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/standings-4.json
```

Source: [components/standings-4.jsx](components/standings-4.jsx). More versions: [Standings](https://sportyblocks.com/blocks/sports/standings?ref=github).

### Match schedule 1

Fixtures list for the month: each match with day and weekday, both teams with crests, venue and league, broadcaster and kickoff time.

![Match schedule 1](screenshots/match-schedule-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/match-schedule-1.json
```

Source: [components/match-schedule-1.jsx](components/match-schedule-1.jsx). More versions: [Match schedules](https://sportyblocks.com/blocks/sports/match-schedules?ref=github).

### Match schedule 2

Next match card: both teams with crests and team colours, kickoff time and time zone, venue, broadcaster, league and date.

![Match schedule 2](screenshots/match-schedule-2.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/match-schedule-2.json
```

Source: [components/match-schedule-2.jsx](components/match-schedule-2.jsx). More versions: [Match schedules](https://sportyblocks.com/blocks/sports/match-schedules?ref=github).

### Latest results 1

Latest results grouped by competition and date: both teams with crests and names, the score and an arrow at the winner.

![Latest results 1](screenshots/latest-results-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/latest-results-1.json
```

Source: [components/latest-results-1.jsx](components/latest-results-1.jsx). More versions: [Latest results](https://sportyblocks.com/blocks/sports/latest-results?ref=github).

### Player stats 1

Player profile banner: photo, name, position and status, team, hometown, birthdate, nationality and experience, plus age, height, weight, shirt number and games.

![Player stats 1](screenshots/player-stats-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/player-stats-1.json
```

Source: [components/player-stats-1.jsx](components/player-stats-1.jsx). More versions: [Player stats](https://sportyblocks.com/blocks/sports/player-stats?ref=github).

### Featured player 1

Featured player card: photo, name, position, shirt number, age and games, wins, losses and points for the season and career, and three shooting accuracy rings.

![Featured player 1](screenshots/featured-player-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/featured-player-1.json
```

Source: [components/featured-player-1.jsx](components/featured-player-1.jsx). More versions: [Featured players](https://sportyblocks.com/blocks/sports/featured-players?ref=github).

### Head to head 1

Head-to-head match stats for two teams: fouls, yellow and red cards, shots on goal, offsides and corners, compared side by side.

![Head to head 1](screenshots/head-to-head-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/head-to-head-1.json
```

Source: [components/head-to-head-1.jsx](components/head-to-head-1.jsx). More versions: [Head to head](https://sportyblocks.com/blocks/sports/head-to-head?ref=github).

### Player matchup 1

Player matchup: two players from opposing teams with photos, names and positions, comparing goals, assists and fouls on team-colour bars.

![Player matchup 1](screenshots/player-matchup-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/player-matchup-1.json
```

Source: [components/player-matchup-1.jsx](components/player-matchup-1.jsx). More versions: [Player matchups](https://sportyblocks.com/blocks/sports/player-matchups?ref=github).

### Team card 1

Team card with a large crest, team name and city, and a wins, losses and games summary.

![Team card 1](screenshots/team-card-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/team-card-1.json
```

Source: [components/team-card-1.jsx](components/team-card-1.jsx). More versions: [Team cards](https://sportyblocks.com/blocks/sports/team-cards?ref=github).

### Team lineup 1

Team line-up list: the starting players with shirt numbers, photos, names, positions and match events such as cards, goals and substitutions, plus the substitutes.

![Team lineup 1](screenshots/team-lineup-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/team-lineup-1.json
```

Source: [components/team-lineup-1.jsx](components/team-lineup-1.jsx). More versions: [Team lineups](https://sportyblocks.com/blocks/sports/team-lineups?ref=github).

### Team roster 1

Team roster table: players by position with shirt number, photo, name, age, height, weight, wins, losses, cards, points and status, plus substitutes and staff.

![Team roster 1](screenshots/team-roster-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/team-roster-1.json
```

Source: [components/team-roster-1.jsx](components/team-roster-1.jsx). More versions: [Team rosters](https://sportyblocks.com/blocks/sports/team-rosters?ref=github).

### Team stats 1

Team stats banner: large crest, team name and city, country flag and social links, plus wins, losses, games and championships.

![Team stats 1](screenshots/team-stats-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/team-stats-1.json
```

Source: [components/team-stats-1.jsx](components/team-stats-1.jsx). More versions: [Team stats](https://sportyblocks.com/blocks/sports/team-stats?ref=github).

### Team tactic 1

Team tactics board: a 4-3-3 formation on a football pitch with each player's photo, shirt number and name. For football (soccer) clubs and leagues.

![Team tactic 1](screenshots/team-tactic-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/team-tactic-1.json
```

Source: [components/team-tactic-1.jsx](components/team-tactic-1.jsx). More versions: [Team tactics](https://sportyblocks.com/blocks/sports/team-tactics?ref=github).

### Ticket 1

Match ticket card with team crests, kickoff date and time, a buy tickets button and a live countdown to kickoff.

![Ticket 1](screenshots/ticket-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/ticket-1.json
```

Source: [components/ticket-1.jsx](components/ticket-1.jsx). More versions: [Tickets](https://sportyblocks.com/blocks/sports/tickets?ref=github).

### Match overview 1

Match overview card: highlights video thumbnail, final score, league and date, and a team comparison of wins, losses and points.

![Match overview 1](screenshots/match-overview-1.png)

```bash
npx shadcn@latest add https://sportyblocks.com/r/match-overview-1.json
```

Uses `@heroicons/react`, which the CLI installs for you.

Source: [components/match-overview-1.jsx](components/match-overview-1.jsx). More versions: [Match overviews](https://sportyblocks.com/blocks/sports/match-overviews?ref=github).

## Licence

These 20 components are free under the [MIT licence](LICENSE). The rest of the SportyBlocks library is sold under the [SportyBlocks licence](https://sportyblocks.com/license?ref=github).
