# Home Server Configuration

Documentation of my self-hosted home server.

## Principles

My reasons for self-hosting can be split into three:

### Control

By self-hosting, I control things that are impossible (or unrealistic) to do with services available on the internet. I control the content of the services, meaning I can control (and eliminate!) any ads I see, remove useless content blocks, and host services that align with my priorities. I also don't have to worry about many third party APIs, rate limiting, inconvenient or opaque service updates, and single points of failure that come with proprietary, third-party cloud services.

### Privacy

"Privacy" is basically an extension of "Control," but it is so central to the services I host that I figured it should be its own section. Self-hosting allows me to host my own data and the data of those close to me. Data minimization is the guiding principle. Every external connection becomes an attack vector, and self-hosting allows me to surgically prune those vectors. The default assumption of corporate services is that data equals profit. My goal is to build systems where data remains a utility for my users, not a commodity to be exploited.

### Skill-Building

Hosting, using, and sharing services on my server allow me to build operational mastery that would otherwise be impossible. I am learning how to build, maintain, and recover complex infrastructure. Self-hosting allows me to gain experience in networking, hardening, disaster recovery, and backups, among other important skills for information technology. 

## Services

Always-on services live at the repository root:

| Service | Description |
|---------|-------------|
| [anki](anki/) | Anki sync server |
| [authentik](authentik/) | Identity provider & SSO |
| [degoog](degoog/) | Private search front end (via VPN) |
| [glance](glance/) | Dashboard with feeds |
| [habitica](habitica/) | Habit tracking RPG |
| [immich](immich/) | Photo & video management |
| [jellyfin](jellyfin/) | Media server |
| [mealie](mealie/) | Recipe manager |
| [monitoring](monitoring/) | Prometheus, Loki, Grafana observability stack |
| [ntfy](ntfy/) | Push notifications |
| [owntracks](owntracks/) | Location tracking |
| [radicale](radicale/) | CalDAV/CardDAV server |
| [sure](sure/) | Personal finance |

`on_demand/` holds configurations for services that are started only when needed:

| Service | Description |
|---------|-------------|
| [crafty](on_demand/crafty/) | Minecraft server manager |
| [cryptpad](on_demand/cryptpad/) | Encrypted office suite |
| [donetick](on_demand/donetick/) | Todo list with badges |
| [invidious](on_demand/invidious/) | YouTube front-end |
| [media_stack](on_demand/media_stack/) | Media download & management |
| [neko](on_demand/neko/) | Virtual browser |
| [vdoninja](on_demand/vdoninja/) | Virtual display and video relay |

`archived/` holds retired service configurations, such as [searxng](archived/searxng/), [actual_budget](archived/actual_budget/), and [linguacafe](archived/linguacafe/). SearXNG has been replaced by [degoog](degoog/).

## Structure

Each service directory contains a `docker-compose.yml`; many also include `.env.example` and `README.md`.

`on_demand/cryptpad` and `on_demand/vdoninja` build from upstream code that is not tracked in this repository. Fetch it separately:

- [cryptpad/sso](https://github.com/cryptpad/sso) into `on_demand/cryptpad/sso` (tested at `7c44ebb`)
- [steveseguin/offline_deployment](https://github.com/steveseguin/offline_deployment) into `on_demand/vdoninja` (tested at `77948ff`)

## Setup

1. Clone this repository
2. For each service:
   - Copy `.env.example` to `.env`
   - Edit `.env` with your values
   - Run `docker compose up -d`

See [docs/INSTRUCTIONS.md](docs/INSTRUCTIONS.md) for common setup details and individual service READMEs for service-specific configuration.

## Bulk Updates

Use `update_all.sh` to update all services at once with parallel execution. See [docs/UPDATE.md](docs/UPDATE.md) for details on principles, usage, and customization.

## License

MIT - see [LICENSE](LICENSE).

