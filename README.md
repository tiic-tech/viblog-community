# Viblog Community

> **Community Platform for Vibe Coders**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## What is Viblog Community?

Viblog Community is the social platform for Vibe Coders - developers who leverage AI tools to build faster and smarter.

### Key Features

- **Content Hub** - Industry news, tutorials, and trends in AI-assisted development
- **Events** - Hackathons, meetups, and workshops for Vibe Coders
- **Social** - Connect with fellow developers, share your work
- **Viblog Directory** - Showcase your Viblog profile and projects

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16, React 18 |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth (OAuth + Email) |
| Deployment | Vercel |
| Styling | Tailwind CSS, shadcn/ui |

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/archygang/viblog-community.git
cd viblog-community

# Install dependencies
pnpm install

# Set up environment variables
cp .env.local.example .env.local
# Edit .env.local with your Supabase credentials

# Run development server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

---

## Environment Variables

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Optional: Analytics
NEXT_PUBLIC_GA_ID=your-google-analytics-id
```

---

## Project Structure

```
viblog-community/
├── src/
│   ├── app/              # Next.js App Router
│   ├── components/       # React components
│   ├── lib/              # Utilities and helpers
│   └── types/            # TypeScript definitions
├── packages/
│   └── viblog-mcp-server/  # MCP Server (shared with Viblog)
├── supabase/             # Database migrations
└── docs/                 # Documentation
```

---

## Related Projects

- **[Viblog](https://github.com/archygang/Viblog)** - Open-source personal tool for Vibe Coders (Docker-based)

---

## Content Channels

| Platform | Content |
|----------|---------|
| viblog.tiic.tech | Main platform |
| 小红书 | Industry news, trends |
| 微信公众号 | Tutorials, deep dives |
| B站 | Video content, event recordings |

---

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

**Built with vibe for Vibe Coders**