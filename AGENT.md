# Guess the Word Project Guide

## Project Overview

- Project name: `guess-the-word`
- Product goal: build a multiplayer web mini-game platform, starting with a semantic "guess the word" game.
- First game: players submit words and receive a semantic similarity score against a hidden target word.
- Multiplayer modes to support:
  - Simultaneous guessing: multiple players can answer in real time.
  - Turn-based guessing: one active player answers while others watch or wait.
- Later integration target: Discord, after the browser-based web version is stable.

## Current Repository State

- The workspace starts from a new Vite + React + TypeScript project.
- Package manager: `pnpm` is preferred because `pnpm-lock.yaml` is present.
- Current app entry points:
  - `src/main.tsx`
  - `src/App.tsx`
  - `src/index.css`
- Current scripts:
  - `pnpm dev`
  - `pnpm build`
  - `pnpm lint`
  - `pnpm preview`

## Required Technology Stack

- Frontend: Vite + React + TypeScript
- Realtime multiplayer transport: Socket.IO
- Styling: Tailwind CSS
- UI components: shadcn/ui
- Future platform integration: Discord

When adding dependencies, prefer `pnpm add` / `pnpm add -D`. Use the shadcn CLI through the project package runner, for example `pnpm dlx shadcn@latest ...`.

## Architecture Direction

The project should keep game logic, realtime transport, and UI composition separated.

Recommended source layout:

```text
src/
  app/
    App.tsx
    providers/
  components/
    ui/              # shadcn/ui generated components
    layout/
    game/
  features/
    guess-word/
      components/
      hooks/
      state/
      types.ts
      rules.ts
  games/
    registry.ts
    types.ts
  lib/
    socket/
    similarity/
    utils.ts
  styles/
server/
  index.ts
  rooms/
  games/
  similarity/
shared/
  types/
```

### Game Model

- Treat each mini-game as a module with explicit metadata, room lifecycle hooks, and client UI.
- Keep shared game contracts in TypeScript types that can be reused by client and server.
- The first game module should define:
  - room state
  - player state
  - target word state
  - guess submission payload
  - similarity result payload
  - scoring and win condition rules

### Realtime Model

- Socket.IO should own connection, room membership, game events, and presence.
- Events should be typed and centralized instead of scattered string literals.
- Server should remain authoritative for:
  - target word
  - similarity score result
  - turn order
  - score updates
  - game start/end state

### Similarity Service

- Hide semantic similarity implementation behind an adapter interface.
- The game should call a local service API such as `scoreGuess({ target, guess })`.
- Do not bind UI components directly to a specific embedding provider or model.
- Store enough result metadata for the UI to explain score, rank, and progress without exposing the hidden target.

### Discord Integration

- Discord should be treated as a later platform adapter.
- Keep web room/game logic independent from Discord-specific auth, commands, or activity APIs.
- Platform-specific code should call into shared game services rather than duplicating game rules.

## Coding Standards

- Use TypeScript for new application code.
- Prefer explicit domain types for game events, room state, and server responses.
- Keep React components focused on rendering and interaction.
- Put reusable business logic in pure functions under feature or library modules.
- Avoid global mutable game state on the client; server is authoritative for multiplayer state.
- Use `pnpm build` and `pnpm lint` before handing off meaningful code changes.
- Do not commit generated or local-only artifacts unless they are required by the project.

## React Guidelines

- Prefer function components and hooks.
- Keep state as local as possible, but move cross-room or realtime state into dedicated hooks/stores.
- Avoid duplicating server state in multiple unrelated components.
- Use stable keys and clear component boundaries for player lists, guesses, scoreboards, and room panels.
- Keep game UI responsive for both desktop and mobile.

## Tailwind and shadcn/ui Guidelines

- Use shadcn/ui components before custom styled markup.
- Use semantic tokens such as `bg-background`, `text-foreground`, `text-muted-foreground`, and `bg-primary`.
- Use component variants before custom styles.
- Use `gap-*` for spacing instead of `space-x-*` / `space-y-*`.
- Use `size-*` when width and height are equal.
- Use `cn()` for conditional class names.
- Use `Badge` for statuses, `Alert` for callouts, `Skeleton` for loading states, `Separator` instead of custom borders, and `sonner` for toast feedback.
- Use full shadcn component composition patterns, for example `CardHeader`, `CardTitle`, `CardDescription`, `CardContent`, and `CardFooter`.
- Dialog, Sheet, and Drawer components must include accessible titles.
- Use icon components inside buttons instead of text-only controls when the action is visually standard.

## Naming Conventions

- Feature folders use kebab-case, for example `guess-word`.
- React components use PascalCase.
- Hooks use `use` prefix.
- Socket event names should be centralized and named by domain, for example `room:join`, `game:guess-submit`, `game:state-sync`.
- Shared payload types should use clear suffixes such as `Payload`, `Result`, `State`, or `Event`.

## Development Priorities

1. Establish Tailwind and shadcn/ui foundation.
2. Replace the starter Vite screen with a usable game lobby and room UI.
3. Add Socket.IO server and typed realtime event contracts.
4. Implement the guess-word room lifecycle and scoring flow.
5. Add semantic similarity adapter with a local/mock implementation first.
6. Add real semantic scoring provider after the multiplayer loop is stable.
7. Add Discord integration as a platform adapter after web gameplay works.

