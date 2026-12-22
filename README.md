# CyberSecure Website

A Next.js cybersecurity-services website with a real-time attack-graph visualization area. The homepage is assembled from reusable sections for the header, hero, company overview, services, vision, core services, testimonials, proposal request and footer.

The page also opens a WebSocket connection to receive graph data and passes received data to a Cytoscape-based graph component.

## Stack

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS
- Cytoscape / React Cytoscape
- MongoDB / Mongoose and MySQL client dependencies
- WebSocket / Socket.IO client dependencies

## Run locally

```bash
git clone https://github.com/PRIYANSHUSINGH2003/CyberSecure-Website.git
cd CyberSecure-Website
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Configuration

The client reads `NEXT_PUBLIC_WS_URL` for its WebSocket endpoint and falls back to the deployed endpoint currently present in the source. Configure the appropriate endpoint for your environment.

Never commit a real `.env` file or credentials. This repository currently tracks an `.env` file; remove it from version control, add it to `.gitignore`, and rotate any credentials that were stored in it. A later commit cannot erase secrets from Git history.

## Build

```bash
npm run build
npm start
```

## Security note

The graph is a visualization component. Do not treat displayed data as a validated security finding without checking the ingestion source, authorization, event schema and backend controls.
