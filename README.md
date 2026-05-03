# Shopify Engineer

A Principal Engineer-level AI agent specialized in the Shopify ecosystem, built for [Claude Code](https://claude.ai/claude-code).

## What It Does

This agent transforms Claude Code into a Shopify expert capable of:

- **Building apps from scratch** — scaffolding, configuration, GraphQL APIs, extensions, Functions, deployment
- **Auditing existing apps** — compliance checks, security review, performance analysis, App Store readiness
- **Security hardening** — HMAC validation, OAuth best practices, GDPR compliance, CSP, session management
- **Performance optimization** — Lighthouse scores, bundle sizes, GraphQL cost optimization, caching
- **Agentic commerce** — UCP/MCP integration, Storefront AI agents, Catalog API, checkout automation

## Quick Start

### Option 1: Clone and Work Inside the Repo

```bash
git clone https://github.com/cwm777/Shopify-Engineer.git
cd Shopify-Engineer

# Claude Code will automatically load CLAUDE.md
claude
```

### Option 2: Install as a Claude Code Skill

Copy the `skills/shopify-engineer.md` file to your Claude Code skills directory:

```bash
# Copy skill to your global skills
cp skills/shopify-engineer.md ~/.claude/skills/shopify-engineer.md
```

Then invoke in any project:
```
/shopify-engineer
```

### Option 3: Reference in Your Project

Add to your project's `CLAUDE.md`:

```markdown
For Shopify development tasks, follow the guidelines in:
https://github.com/cwm777/Shopify-Engineer/blob/main/CLAUDE.md
```

## Usage Examples

### Build a New App

```
> Build a Shopify app that adds a custom discount function
  for volume-based pricing with an admin UI for configuration.
```

### Audit an Existing App

```
> Audit this Shopify app for App Store compliance. Check security,
  performance, GDPR webhooks, and API best practices.
```

### Security Review

```
> Review the security of this Shopify app. Check OAuth implementation,
  webhook HMAC verification, access scopes, and data handling.
```

### Build an AI Shopping Agent

```
> Build a Storefront AI agent using Claude API and Shopify MCP
  that can search products, manage cart, and guide checkout.
```

### Performance Optimization

```
> Analyze this app's performance impact on the storefront.
  Check Lighthouse scores, bundle size, and GraphQL query costs.
```

## Knowledge Coverage

| Area | Depth |
|------|-------|
| App Architecture | Embedded, standalone, extension-only patterns |
| GraphQL Admin API | Queries, mutations, pagination, bulk ops, rate limits |
| Storefront API | Tokenless/public/private auth, directives, caching |
| Shopify CLI | All commands, workflows, configuration |
| Extensions | Admin, checkout, theme, POS, customer account, Flow |
| Shopify Functions | Rust/JS, all function types, resource limits |
| Authentication | OAuth, session tokens, token exchange, managed install |
| Webhooks | HMAC, delivery methods, GDPR compliance, idempotency |
| Metafields | App-owned, merchant-owned, app-data, access control |
| Polaris | Web components, design patterns, accessibility |
| App Bridge | Direct API, intents, navigation, title bar |
| Hydrogen | React Router, Oxygen deployment, Storefront API |
| Agentic Commerce | UCP, MCP servers, Catalog API, AI agents |
| Themes | Liquid, Online Store 2.0, theme app extensions |
| Security | HMAC, CSRF, CSP, PCI, GDPR, least privilege |
| Performance | Lighthouse, Web Vitals, CDN, lazy loading |
| App Store | Listing, review, billing API, common rejections |
| Subscriptions | Selling plans, contracts, payment methods |
| Payments | Extension types, operations, compliance |
| Discounts | Functions, classes, automatic/code-based |

## Project Structure

```
Shopify-Engineer/
├── CLAUDE.md              # Agent knowledge base (loaded by Claude Code)
├── README.md              # This file
├── skills/
│   └── shopify-engineer.md  # Installable Claude Code skill
└── .claude/
    └── settings.json      # Pre-configured permissions
```

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI, Desktop, or IDE extension
- Node.js 18+ (for Shopify CLI)
- [Shopify CLI](https://shopify.dev/docs/apps/tools/cli) (`npm i -g @shopify/cli@latest`)
- Shopify Partner account

## Contributing

This agent's knowledge base is maintained in `CLAUDE.md`. To improve it:

1. Fork the repository
2. Update `CLAUDE.md` with new Shopify platform knowledge
3. Submit a pull request with references to official Shopify documentation

## License

MIT
