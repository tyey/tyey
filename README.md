# Tomasz Janik

Engineering manager at [Yotpo](https://www.yotpo.com), leading a distributed full-stack team on a B2B SaaS e-commerce platform. Since Q3 2025, coding agents write all of my team's production code. The engineers own the architecture, the specifications, the merge gates and the agent harness.

Before that: CTO and Managing Director at Palturai, a knowledge-graph startup I joined as an early hire, and Java developer for investment banks at GFT. Based in Poznań, Poland.

## Building in public

**[rolegraph](https://github.com/tyey/rolegraph)**, work in progress. A small personal app (FastAPI, React, SQLite) that doubles as a test bed for a software factory I'm building on Claude Code:

- Two loops run headless agent sessions: one implements `ready-for-agent` tickets test-first, with a tester agent writing the failing tests and an implementer that can't edit them; the other reviews the pull requests.
- Low-risk pull requests merge through GitHub auto-merge once CI passes. Migrations, CI config, the factory's own scripts and decision records need a human code-owner review.
- The factory works as its own GitHub user with a minimal token, behind a ruleset on `main`.
- The definition of done is per-module coverage, with mutation testing to prove the tests would catch a wrong change.

The reasoning behind each choice is in the [decision records](https://github.com/tyey/rolegraph/tree/main/docs/adr).

## Stack

Java, Spring Boot, Kafka, Flink, AWS, Kubernetes · Claude Code and agent workflows · Python and TypeScript for tooling and side projects

[LinkedIn](https://www.linkedin.com/in/tomaszjanik)
