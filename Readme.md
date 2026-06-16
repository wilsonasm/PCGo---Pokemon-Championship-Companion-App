# Pokemon Championship Companion App - PCGo
---
## Summary

## Core Feature Map


|Area |	Goal |	Key Features
Team builder |	Refined Champions-focused builder |	Live analysis, import/export, synergy tools
Team sharing/import	| Easy reuse of others’ teams |	URLs, codes, in-app discovery
Accounts & social |	Secure + “quick friend find” |	Strong auth, profiles, friend graph
Meta highlights	 | What’s popular right now | Usage stats, sets, items, moves
Suggested comps	| Build around one Pokémon | Role-aware teammate suggestions


1. Team builder (Champions-focused, refined vs Smogon)
Format selection:  
Label: Champions formats
Pick regulation (e.g., Reg M-A), ladder type, singles/doubles, etc.

Builder UX:  
Label: Slots & live analysis

6 slots with inline Pokémon search (by name, type, role).

Panels: type chart, speed tiers, threat coverage, and role balance (wall, breaker, support, speed control).

Set editing:  
Label: Competitive details

Moves, item, ability, nature, EVs, Tera type.

“Meta set” presets + “Custom” mode.

Analysis extras:  
Label: Synergy & gaps

Flags unchecked top threats in the current format.

Shows overlapping weaknesses and missing resistances.

Role tags (e.g., “You have no hazard removal”, “No speed control”).

2. Team sharing and import
Team identifiers:  
Label: Shareable codes

Short team code (e.g., CHM-ABCD12).

Shareable URL (/team/CHM-ABCD12).

Import sources:  
Label: Paste & link

Paste Pokémon Showdown / PokePaste text.

Import by URL (your site, PokePaste, maybe Showdown link if public).

“Scan clipboard” button for quick import.

Public vs private:  
Label: Visibility controls

Private (only you).

Friends-only.

Public (discoverable, can be liked/favorited).

3. Accounts, security, and friend finding
Security baseline
Auth:  
Label: Strong login

Email + password with strict rules.

Optional OAuth (Google, Discord).

Mandatory 2FA toggle for “ranked” or “tournament” profiles.

Protection:  
Label: Account safety

Rate-limited login attempts.

Password hashing with a modern algorithm (e.g., Argon2 or bcrypt).

Session management with refresh tokens and device list (“Log out of all devices”).

Social & friend graph
Profiles:  
Label: Competitive identity

Username, avatar, favorite formats, favorite Pokémon.

Public teams, “featured team”, recent activity.

Friend finding:  
Label: Quick connect

Search by username, email hash, or “trainer tag”.

“You might know” suggestions based on:

Shared teams, formats, or mutual friends.

People who favorited your teams.

Friend requests + simple messaging (even just “DM with team link”).

4. Highlight page: meta Pokémon, stats, moves, items
Global meta view:  
Label: Most used Pokémon

Per format: top 50 Pokémon by usage.

For each: usage %, common teammates, common checks/counters.

Per-Pokémon detail:  
Label: Deep dive

Top moves, items, abilities, EV spreads, Tera types.

Win-rate or performance score if you track games later.

“Popular cores” section (e.g., Pokémon X + Y + Z).

Integration with builder:  
Label: One-click add

“Add this set to builder” button.

“Clone and tweak” for any highlighted set.

5. Suggested team comp around a chosen Pokémon
This is the fun engine.

Input:  
Label: Anchor Pokémon

User picks a Pokémon + format.

Optionally picks a role (e.g., “bulky offense”, “support”, “sweeper”).

Suggestion logic:  
Label: Data-driven teammates

Start from real teammate usage data for that Pokémon in the chosen format.

Score candidates by:

How often they appear with the anchor.

How much they fix type weaknesses.

How they cover top threats.

Build a 6-Pokémon skeleton: anchor + 2–3 high-synergy picks + 1–2 role-fillers (hazard, removal, speed control).

User control:  
Label: Editable template

Show “Suggested Team v1” in the builder.

Let user lock/unlock slots and reroll suggestions for remaining slots.

Explain choices with short notes (“This Pokémon patches your weakness to X”, “Provides speed control via Y”).

If you want, next step we can:

Sketch the data model (tables for Pokémon, formats, teams, users, usage stats).

Pick a stack (e.g., React + Node + Postgres) and outline API endpoints.

Design the flow for “Pick Pokémon → Generate suggested comp → Edit → Save → Share”.

Where do you want to dive first—data model, UX wireframes, or tech stack?

Understood. Let's dive right in.

For the website, we’ll integrate a refined team-building interface and a robust social layer. Accounts will feature strong authentication and friend-finding tools so users can quickly connect. The highlight page will show the most popular Pokémon, their stats, moves, and items, while the team suggestion tool will help users build a team around their favorite Pokémon. Let’s get started on the next steps.