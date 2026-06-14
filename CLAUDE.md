# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Telegram bot + Mini App for internal team coordination. Access-controlled — only approved members with `USER_BASIC` role can use the bot.

**Features:**
- **Role system** — `USER_BASIC` (required), `SUPERVISOR` (single user via env var), plus custom roles created in Mini App. Roles control access and group membership.
- **Birthday manager** — `BIRTHDAY_MANAGER` sets birth dates and configures group birthday notifications.
- **Meeting planner** — `MEETING_MANAGER` creates meetings with time slots; attendees vote in Mini App; results shown in a table.
- **Reminder system** — Shared notification pipeline used by all features; users can snooze reminders (10m, 30m, 1h, 3h).

## Stack

- **Runtime:** Node.js + TypeScript
- **Database:** PostgreSQL + Prisma
- **Backend:** single Express server — Telegram webhook/polling at `/bot`, REST API for Mini App at `/api/*`, static Mini App files at `/*`
- **Mini App:** React + Vite, built to `mini-app/dist/`, served as static by Express
- **Scheduler:** node-cron
- **Timezone:** single for all users, set via `APP_TIMEZONE` env var (e.g. `Europe/Moscow`). All times stored as UTC in DB; converted at read/write boundaries.

## Project Structure

```
table-bot/
├── src/
│   ├── bot/          # Telegraf handlers and middleware
│   ├── api/          # Express REST routes for Mini App
│   ├── services/     # shared business logic (notifications, roles, users)
│   ├── jobs/         # node-cron jobs (birthday check, notification dispatch)
│   └── index.ts      # entry point — starts Express + bot
├── prisma/           # schema.prisma + migrations
├── mini-app/         # React + Vite project (own package.json)
│   └── dist/         # built output served by Express
└── .env.local
```

## User Onboarding

- Any Telegram user sends `/start` → stored in DB with no roles (status: pending)
- SUPERVISOR sees pending users in Mini App → approves → `USER_BASIC` assigned
- Bot middleware checks `USER_BASIC` on every handler; users without it get an access denied reply
- SUPERVISOR is pre-created from `SUPERVISOR_TELEGRAM_ID` env var on first boot

## Role System

- `USER_BASIC` — required minimum; assigned manually by SUPERVISOR
- `SUPERVISOR` — single user set via env var; manages users, roles, and birthday group configs in Mini App
- Custom roles: name + optional description; created/edited/deleted by SUPERVISOR in Mini App
- Role deletion cascades — all user-role assignments for that role are removed
- `/me` command shows the user's username and their roles

## Meeting Planner

- `MEETING_MANAGER` creates a meeting in Mini App: title, target role, list of time slots (day + time range), description
- Bot sends notification to all members of the target role with a WebApp button to open Mini App
- Voting in Mini App: per-slot toggle (✓ can / ✗ cannot); all slots unselected by default; user can update vote at any time
- Results visible in Mini App as a table: rows = users, columns = time slots
- No "final slot" selection — purely informational

## Birthday System

Two entities managed by `BIRTHDAY_MANAGER` in Mini App:

- **`UserBirthday`** `{ user_id, day, month, year }` — set per user
- **`BirthdayGroupConfig`** `{ role_id, notification_time, message_template }` — one config per role; defines which group gets mutual birthday notifications and at what time

**Daily cron logic:**
1. Find all users whose birthday is today
2. For each: find all their roles that have a `BirthdayGroupConfig`
3. For each matching config: find all OTHER members of that role
4. Create `scheduled_notification` records with `send_at = today at notification_time` (converted to UTC)

Message template is shared within the group — only the birthday person's name is substituted. The birthday person does not receive their own notification but does receive notifications about others in the same group.

## Notification System

All notifications go through a single pipeline backed by a `scheduled_notifications` table (`send_at`, `status`, `recipient_telegram_id`, `message`). A node-cron job polls every minute and dispatches pending records via the bot.

**Snooze** — updates `send_at` to `now + snooze_duration`, keeps `status = pending`. No in-memory state.

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `TELEGRAM_BOT_TOKEN` | Bot token from @BotFather |
| `SUPERVISOR_TELEGRAM_ID` | Telegram user ID of the single SUPERVISOR |
| `DATABASE_URL` | PostgreSQL connection string |
| `APP_TIMEZONE` | IANA timezone for all scheduling (e.g. `Europe/Moscow`) |
| `MINI_APP_URL` | Public URL of the Mini App (used in bot WebApp buttons) |

Add to `.env.local` for local development.

## Telegram Development

This project has a custom skill at `.claude/skills/telegram-integration/SKILL.md`. Invoke it with `/telegram-integration` when working on bot or Mini App features. Key principles:
- **Use polling for local development, webhooks for production** — never both simultaneously
- Validate Mini App `initData` server-side before trusting user identity
- Preferred library: **Telegraf** (`npm install telegraf`)

## Mini App Style

Minimalist — maximum two colors:
- Background/text: black or white
- Accent (tables, dividers, buttons, interactive elements): `#168acd` (blue)
