# fullstack-react-node-mssql

Full-stack application — React (Vite + TypeScript) · Node.js (Express + TypeScript) · MSSQL

## Project Structure

```
├── client/          # React frontend (Frontend UI Engineer)
├── server/          # Express API (Backend API Architect)
├── database/        # Migrations, seeds, schemas (DBA)
├── shared/          # Shared types used by both client and server
└── .agents/         # Agent persona definitions
    └── agents.md
```

## Getting Started

```bash
# Install all dependencies
npm run install:all

# Start both client and server in dev mode
npm run dev
```

## Agent Personas

See [`.agents/agents.md`](.agents/agents.md) for the three specialized agent
personas (Frontend UI Engineer, Backend API Architect, Database Administrator)
and their file ownership rules and coding standards.

## Environment Variables

Copy `.env.example` to `.env` in the `server/` directory and fill in values.
