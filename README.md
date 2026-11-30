### Hi there 👋

I build automation and AI solutions for real needs, in business and day to day: what actually works, when a simple solution is enough, and how to keep control of the process.

[Book a meeting to look at a solution](https://baruchiro.com) · [Website and blog (Hebrew)](https://baruchiro.com/blog) · [Projects](https://baruchiro.com/projects)

I also build open-source developer tools, contribute to existing projects, and take part in [Ma’akaf (מעקף)](https://discord.com/invite/a2VyCjRk2M), an Israeli community that helps people start contributing to open source.

## Developer tools

[![PR Review Loop](https://img.shields.io/static/v1?label=vscode%20extension&message=baruchiro.pr-review-loop&color=eff1f3&logo=visualstudioappcenter&link=https://marketplace.visualstudio.com/items?itemName=baruchiro.pr-review-loop)](https://marketplace.visualstudio.com/items?itemName=baruchiro.pr-review-loop)
![GitHub License](https://img.shields.io/github/license/baruchiro/pr-status-vscode)
![Visual Studio Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/baruchiro.pr-review-loop)
![Visual Studio Marketplace Downloads](https://img.shields.io/visual-studio-marketplace/d/baruchiro.pr-review-loop)

[PR Review Loop](https://github.com/baruchiro/pr-status-vscode)- A VS Code extension paired with the [pr-review-loop Claude Code plugin](https://github.com/baruchiro/skills). The plugin handles PR review threads and writes `pr-status.json`; the sidebar shows the next PR that needs you, every PR in review order, and whose turn it is (you / Claude / CI / CodeRabbit), with auto refresh.

<img src="https://raw.githubusercontent.com/baruchiro/pr-status-vscode/main/media/screenshot.png" alt="PR Review Loop sidebar showing the next PR that needs you and each PR's review status" width="420">

| Project | What it does | Availability |
| --- | --- | --- |
| [URL Title Preview](https://github.com/baruchiro/url-title-preview) | Shows a web page’s title when hovering over its URL in VS Code. | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=baruchiro.url-title-preview) |
| [PRStuck](https://github.com/baruchiro/gh-prstuck) | CLI for tracking dependencies between GitHub pull requests. | Source and installation instructions |
| [gh-local-changes](https://github.com/baruchiro/gh-local-changes) | Finds local Git repositories with unpushed branches or uncommitted changes. | GitHub CLI extension |
| [JMESPath query helper](https://github.com/baruchiro/jmespath-skill) | Skill, syntax reference and script for building and testing queries against JSON. | Public source |
| [Claude Code skills](https://github.com/baruchiro/skills) | Personal skills and plugins, including the PR Review Loop companion and waiting-light, which signals through Home Assistant when a session needs attention. | Source marketplace and installation instructions |
| [Buzz Hebrew RTL](https://github.com/baruchiro/buzz-hebrew-rtl) | Local Buzz desktop plugin for Hebrew and Arabic message layout. | Source and manual installation |

The same review-status file can also be viewed through the [Herdr mod](https://github.com/baruchiro/herdr-pr-review-loop).

## Automation and integrations

| Project | What it does |
| --- | --- |
| [Paperless-ngx nodes for n8n](https://github.com/baruchiro/n8n-nodes-paperless-ngx) | Community nodes for documents, tags and document details. Source and development instructions available. |
| [Location Reminders](https://github.com/baruchiro/lovelace-location-reminders) | Experimental Home Assistant integration and card for location-based reminders. |

### MCP servers (forks I develop)

Both are forks of existing open-source projects, not projects I started.

| Project | What it does | Upstream |
| --- | --- | --- |
| [Actual Budget MCP](https://github.com/baruchiro/actual-mcp) | MCP server connecting AI tools to Actual Budget. | [s-stefanov/actual-mcp](https://github.com/s-stefanov/actual-mcp) |
| [Paperless-ngx MCP](https://github.com/baruchiro/paperless-mcp) | MCP server for working with Paperless-ngx documents, tags and correspondents. | [nloui/paperless-mcp](https://github.com/nloui/paperless-mcp) |

## Open-source contributions

| Project | Focus | My role |
| --- | --- | --- |
| [Overlay](https://github.com/os-scar/overlay) | Browser extension for evaluating open-source packages. | Core maintainer |
| [Caspion / כספיון](https://github.com/brafdlog/caspion) | Importing Israeli bank and credit-card transactions for budget tracking. | Core maintainer |
| [Israeli Bank Scrapers](https://github.com/eshaham/israeli-bank-scrapers) | Library for retrieving data from supported Israeli banks and credit-card companies. | Maintainer |
| [2MS](https://github.com/Checkmarx/2ms) | Scanning files and connected systems for exposed secrets. | Contributor |

## Public experiments

| Project | Current scope |
| --- | --- |
| [History Map](https://github.com/baruchiro/history-map) | Historical map and reviewed event-list contributions. [Try the public site](https://baruchiro.github.io/history-map/). |
| [Timelines Map](https://github.com/baruchiro/timelines-maps) | Another public map-and-timeline experiment, with a Hebrew UI and local run instructions. |
| [agent-board](https://github.com/baruchiro/agent-board) | Early self-hosted board receiving lifecycle reports from coding agents. Ingest and the live board are implemented; agent spawning and answering permission prompts are not. |

## Earlier published tools

| Project | What it does | Package |
| --- | --- | --- |
| [Pursuit Rotor Task](https://github.com/baruchiro/pursuit-rotor-task) | Web component for embedding a pursuit-rotor task in a web application. | [npm](https://www.npmjs.com/package/pursuit-rotor-task) |
| [NetworkConnection](https://github.com/baruchiro/NetworkConnection) | .NET library for an authenticated connection to a network share. | [NuGet](https://www.nuget.org/packages/NetworkConnection/) |
| [dll-props](https://github.com/baruchiro/dll-props) | Archived .NET tool for reading DLL properties. | [NuGet](https://www.nuget.org/packages/DllProps.Tool) |

## Archived

[use-route-as-state](https://github.com/baruchiro/use-route-as-state) uses a React Router route and query string as component state. [npm package](https://www.npmjs.com/package/use-route-as-state).

## Achievements

<p>
    <a href="https://vaunt.dev">
        <img src="https://api.vaunt.dev/v1/github/entities/baruchiro/contributions?format=svg" width="350" />
        <img src="https://api.vaunt.dev/v1/github/entities/baruchiro/achievements?format=svg&limit=3" width="350" />
    </a>
</p>

<!--
How this README is maintained (regenerate from principles and sources, not by editing text):

Principles
- Open with what is built and the value it gives (real needs, simple solutions, control of the process); no "here I share" openers.
- Call to action: book a meeting to look at a solution, via https://baruchiro.com.
- Do not mention partners or that projects are taken on; keep dating, family, finance, job-search and other private material out.
- Every project line is verified against its repository (description, license, archived/fork flag, package registry) and against https://baruchiro.com/projects; forks, early experiments and archived tools are labelled, never presented as launches.
- A claim that cannot be verified from a live source is removed, not kept.
- Role in a shared project comes from GitHub evidence, never from the project's own wording: contributor = merged PRs only, no write access; maintainer = write or admin access and among the top mergers of recent merged PRs; core maintainer = maintainer who is also a top-two committer of the repository. Re-check repository permissions, merged-by counts and the contributors list before changing a role.

Sources
- Positioning, tone and call to action: the owner's canonical BIO note (private).
- Projects: https://baruchiro.com/projects and the GitHub repositories linked above (README, GitHub API).
- Packages: VS Code Marketplace, npm and NuGet registries.
- Communities: https://baruchiro.com/communities.
-->
