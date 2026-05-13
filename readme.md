<div align="center">
  <h1 style="font-size: 28px; margin: 10px 0;">Kayan Shah — GitHub Profile Projects Featured</h1>
  <p>Self-hosted GitHub stat cards for my profile README, powered by github-readme-stats</p>
</div>

<p align="center">
  <a href="https://kayan-github-profile-projects-featu.vercel.app">
    <img alt="Deployment" src="https://img.shields.io/badge/deployment-live-a3be8c?style=flat-square" />
  </a>
  <a href="https://github.com/KayanShah/kayan-github-profile-projects-featured/blob/main/vercel.json">
    <img alt="Vercel" src="https://img.shields.io/badge/hosted%20on-Vercel-88c0d0?style=flat-square" />
  </a>
  <a href="https://github.com/anuraghazra/github-readme-stats">
    <img alt="Upstream" src="https://img.shields.io/badge/upstream-anuraghazra%2Fgithub--readme--stats-b48ead?style=flat-square" />
  </a>
</p>

---

This is my personal self-hosted deployment of [anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats) — all credit for the underlying API goes to [Anurag Hazra](https://github.com/anuraghazra) and the project's contributors. I'm hosting my own instance to avoid the rate limits on the public endpoint and to keep my profile cards reliable.

The deployment lives at **[kayan-github-profile-projects-featu.vercel.app](https://kayan-github-profile-projects-featu.vercel.app)**, which also includes a live card customiser tool.

---

<details>
<summary>Table of contents (click to show)</summary>

- [Repo Pin Card](#repo-pin-card)
  - [Usage](#usage)
  - [Options](#options)
  - [Demo](#demo)
- [Stats Card](#stats-card)
  - [Usage](#usage-1)
  - [Demo](#demo-1)
- [Top Languages Card](#top-languages-card)
  - [Usage](#usage-2)
  - [Demo](#demo-2)
- [Customiser Tool](#customiser-tool)
- [Deploy Your Own](#deploy-your-own)
- [Credits](#credits)

</details>

---

# Repo Pin Card

Pin any of my repositories as a card directly in a README.

### Usage

Change `repo=` to whichever repository you want to pin.

```md
[![Repo Card](https://kayan-github-profile-projects-featu.vercel.app/api/pin/?username=KayanShah&repo=YOUR_REPO&theme=nord&hide_border=true)](https://github.com/KayanShah/YOUR_REPO)
```

### Options

| Name | Description | Default |
| --- | --- | --- |
| `repo` | Repository name to pin | *(required)* |
| `theme` | Card theme (see [available themes](https://github.com/anuraghazra/github-readme-stats/blob/master/themes/README.md)) | `default` |
| `hide_border` | Hide the card border | `false` |
| `show_owner` | Show the owner username on the card | `false` |
| `bg_color` | Custom background colour (hex) | *(theme default)* |

All common options from the upstream project (title colour, text colour, icon colour, border radius, etc.) are also supported — see the [upstream docs](https://github.com/anuraghazra/github-readme-stats#customization).

### Demo

[![Repo Card](https://kayan-github-profile-projects-featu.vercel.app/api/pin/?username=KayanShah&repo=kayan-github-profile-projects-featured&theme=nord&hide_border=true)](https://github.com/KayanShah/kayan-github-profile-projects-featured)

---

# Stats Card

My GitHub stats card.

### Usage

```md
[![Kayan's GitHub stats](https://kayan-github-profile-projects-featu.vercel.app/api?username=KayanShah&theme=nord&hide_border=true)](https://github.com/KayanShah)
```

### Demo

[![Kayan's GitHub stats](https://kayan-github-profile-projects-featu.vercel.app/api?username=KayanShah&theme=nord&hide_border=true)](https://github.com/KayanShah)

---

# Top Languages Card

Shows my most-used languages across public repositories.

> [!NOTE]
> This reflects language usage by byte count across public repos, not skill level.

### Usage

```md
[![Top Langs](https://kayan-github-profile-projects-featu.vercel.app/api/top-langs/?username=KayanShah&theme=nord&hide_border=true&layout=compact)](https://github.com/KayanShah)
```

### Demo

[![Top Langs](https://kayan-github-profile-projects-featu.vercel.app/api/top-langs/?username=KayanShah&theme=nord&hide_border=true&layout=compact)](https://github.com/KayanShah)

---

# Customiser Tool

The deployment homepage includes a live card customiser — fill in a GitHub username and repo, pick a theme, and get the ready-to-paste markdown instantly.

**[→ Open the customiser](https://kayan-github-profile-projects-featu.vercel.app)**

---

# Deploy Your Own

If you want your own instance, fork [anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats) and deploy to Vercel. You'll need a GitHub Personal Access Token set as `PAT_1` in your Vercel environment variables.

[![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/import/project?template=https://github.com/anuraghazra/github-readme-stats)

See the [full upstream deployment guide](https://github.com/anuraghazra/github-readme-stats#deploy-on-your-own) for step-by-step instructions.

---

# Credits

This repo is a personal deployment of **[github-readme-stats](https://github.com/anuraghazra/github-readme-stats)** by [Anurag Hazra](https://github.com/anuraghazra) and its contributors, licensed under MIT. All API logic, card rendering, and theme system belong to them — I've only added this README, an `index.html` landing page with a customiser, and the `vercel.json` configuration for my deployment.

---

<p align="center">
  Built by <a href="https://github.com/KayanShah">Kayan Shah</a> · Deployed on <a href="https://vercel.com">Vercel</a>
</p>
