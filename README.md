<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="André Wozniack — Software Engineer, C#/.NET & AI-Native Systems" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</div>

<br />

I'm a Software Engineer focused on **C# / .NET** and high-concurrency backend architecture, shipping multi-tenant SaaS systems, cross-platform mobile apps, and **AI-augmented engineering tooling** with real users in production.

**2x Apple WWDC Swift Student Challenge Winner** (2023 &amp; 2024 — Top 350 worldwide) · Apple Developer Academy Alumni · Software Engineering background including **Volvo Group** · Curitiba, Brazil.

## Production Systems &amp; Published Apps

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://awgotech.com/">AWGO Tech</a></h3>
      <sub><code>LIVE SAAS</code> · Go · sqlc · PostgreSQL · Redis · React · Next.js · Desktop POS</sub>
      <br /><br />
      Multi-tenant commercial SaaS platform for restaurants, clubs, venues, and lodging. Enforces strict tenant isolation across SQL and Redis Pub/Sub, powering real-time POS/KDS consoles, white-label SSR booking portals, and Windows/Linux desktop POS installers (<a href="https://github.com/AndreWozniack/awgo-pdv"><code>awgo-pdv</code></a>).
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://ensaiometro.com/">Ensaiômetro</a></h3>
      <sub><code>LIVE WEB + MOBILE APP</code> · Go · React · Expo / React Native · PostgreSQL</sub>
      <br /><br />
      Full-stack rehearsal, repertoire, cast, and festival management suite for dance companies. Delivered as a synchronized ecosystem across Web, iOS/Android mobile app, REST API, and a dedicated owner administration console.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://arcanum.wozniack.com/">Arcanum Master</a></h3>
      <sub><code>LIVE PLATFORM</code> · Go · Next.js · TypeScript · PostgreSQL · SSE / WebSockets</sub>
      <br /><br />
      System-agnostic tabletop RPG rules engine and live table companion featuring guided character builders, optimistic-concurrency sheets with editable Paper Mode, 3D dice, and real-time TV combat displays (also powering <a href="https://t20master.com.br/">T20 Master</a>).
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://receitas.wozniack.com.br/">Recipe Hub</a></h3>
      <sub><code>LIVE WEB APP</code> · TypeScript · React · AWS Lambda · PostgreSQL · Prisma · Firebase</sub>
      <br /><br />
      Digital cookbook and sharing platform with AI-powered recipe extraction and import, automated CI/CD quality pipelines, and serverless cloud architecture (<a href="https://github.com/AndreWozniack/recipe-hub"><code>recipe-hub</code></a>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>FilmFinder</h3>
      <sub><code>PUBLISHED iOS APP</code> · Swift · SwiftUI · Apple App Attest · Cloudflare / Docker</sub>
      <br /><br />
      Native iOS app for natural-language AI movie and series discovery. Combines mood and free-text prompts, watch history, and favorites with zero client-embedded secrets — secured via hardware <strong>Apple App Attest</strong> and Sign in with Apple (<a href="https://github.com/AndreWozniack/FilmFinder"><code>FilmFinder</code></a>).
    </td>
    <td width="50%" valign="top">
      <h3>Chromatic Defender</h3>
      <sub><code>PUBLISHED iOS GAME</code> · Swift · UIKit · SpriteKit · CoreHaptics</sub>
      <br /><br />
      Fast-paced native iOS arcade action game featuring dedicated 1v1 boss showdowns with real-time HUD health tracking, progressive wave balancing, timed power-up cards, asynchronous audio engine, and custom haptics.
    </td>
  </tr>
</table>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/section-pulse-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/section-pulse-light.svg" />
    <img alt="Divider" src="./assets/section-pulse-dark.svg" width="100%" />
  </picture>
</div>

## AI-Augmented Engineering &amp; .NET Architecture

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/ai-architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/ai-architecture-light.svg" />
    <img alt="AI-Augmented Engineering Workflow" src="./assets/ai-architecture-dark.svg" width="100%" />
  </picture>
</div>

- **C# &amp; .NET 10 Architecture:** Modular `.NET 10` Minimal APIs, EF Core + PostgreSQL persistence, isolated container services, and deterministic domain/Monte Carlo engines (`Domain` / `Engine` / `Application` / `Infrastructure` / `Mcp`), plus open C# work like [`simplex-solver`](https://github.com/AndreWozniack/simplex-solver).
- **Custom MCP Servers &amp; Living Codebases:** Project-specific **Model Context Protocol (MCP)** servers built in **C#/.NET** and **Go** that expose AST symbol maps, OpenAPI routes, database schemas, and domain simulators to coding agents — paired with CI gates that fail on architectural boundary violations or stale docs.
- **[Teacher Skill](https://github.com/AndreWozniack/teacher-skill) (Open Source):** Multi-agent programming mentor skill for 40+ AI coding agents (Claude Code, Codex, Antigravity, Cursor, Copilot) with 3 development gears, `PreToolUse` edit-guard hooks, and 6 code-analysis lenses.
- **Apple WWDC &amp; Security Research:** 2x Apple WWDC Winner ([`CosmoBouncer`](https://github.com/AndreWozniack/CosmoBouncer)) and author of machine-learning source-code vulnerability detection research ([`TCC`](https://github.com/AndreWozniack/TCC)).

## Core Stack

| Domain | Technologies |
| :--- | :--- |
| **Backend &amp; Systems** | C# · .NET 10 · ASP.NET Minimal APIs · EF Core · Go · `sqlc` · Node.js · Rust |
| **Web &amp; Mobile** | TypeScript · React · Next.js · Vue 3 · Vite · Expo / React Native · Swift · SwiftUI · UIKit |
| **Data, Cloud &amp; Infra** | PostgreSQL · Redis (Pub/Sub) · Prisma · AWS Lambda · Cloudflare · Docker · Firebase · CI/CD |
| **AI Engineering** | Custom MCP Servers · Multi-Agent Workflows · Tool Guard Hooks · Codemap AST Checks |

## Contribution Graph

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AndreWozniack/AndreWozniack/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AndreWozniack/AndreWozniack/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/AndreWozniack/AndreWozniack/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/section-pulse-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/section-pulse-light.svg" />
    <img alt="Divider" src="./assets/section-pulse-dark.svg" width="100%" />
  </picture>
</div>

## Connect

<div align="center">
  <a href="https://www.linkedin.com/in/andre-wozniack/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:andre_fabriciow@hotmail.com">
    <img src="https://img.shields.io/badge/Email-1F2328?style=for-the-badge&amp;logo=maildotru&amp;logoColor=white" alt="Email" />
  </a>
  <a href="https://awgotech.com/">
    <img src="https://img.shields.io/badge/AWGO_Tech-10B981?style=for-the-badge" alt="AWGO Tech" />
  </a>
  <a href="https://ensaiometro.com/">
    <img src="https://img.shields.io/badge/Ensai%C3%B4metro-6D28D9?style=for-the-badge" alt="Ensaiômetro" />
  </a>
</div>
