<picture>
  <source media="(prefers-reduced-motion: no-preference) and (prefers-color-scheme: dark)" srcset="assets/profile-intro-dark.gif">
  <source media="(prefers-reduced-motion: no-preference) and (prefers-color-scheme: light)" srcset="assets/profile-intro-light.gif">
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-intro-dark.svg">
  <img src="assets/profile-intro-light.svg" alt="Portrait of Mingyun Chae" width="100%">
</picture>

# Mingyun Chae

Senior full-stack engineer and tech lead based in Seoul, South Korea. I build and run TriAstra as a solo developer and contribute fixes to the tools I use. Open to remote work and relocation.

<a href="https://github.com/mg-mg-mg/ai-development-lessons"><img src="assets/badge-lessons.svg" width="191" height="34" alt="AI Development Lessons"></a>
<a href="https://triastra.ai"><img src="assets/badge-triastra.svg" width="126" height="34" alt="Visit TriAstra"></a>
<a href="https://www.linkedin.com/in/mg-chae/"><img src="assets/badge-linkedin.svg" width="92" height="34" alt="LinkedIn"></a>

[Email](mailto:coalsrbs7@gmail.com) · [Open-source fixes](#selected-open-source-fixes) · [Experience](#engineering-leadership-and-recognition)

## TriAstra

TriAstra compares independently calculated Western, Vedic, and Korean Saju charts. Astra, its AI adviser, answers questions using the charts saved in each user's profile.

**2,400+ registered users** as of December 2026. The first 2,000 signed up without paid marketing.

**Built solo:** Rust for the chart engine and backend, TypeScript for the web app and interactive charts, and Flutter for the iOS and Android apps. The mobile apps are not currently available.

[Open the web app](https://app.triastra.ai/home) · [Use TriAstra in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_699eac35bfd481919778eb627e41f5e1?q=triastra)

<details>
<summary>7 supported languages</summary>

English, Korean, Japanese, Hindi, Spanish, French, and German.

</details>

## AI Development Lessons

I wrote [AI Development Lessons](https://github.com/mg-mg-mg/ai-development-lessons) for developers who use coding agents. It explains how I scope tasks, check changes, and verify a deployment.

**Start with:** [Define a task](https://github.com/mg-mg-mg/ai-development-lessons/blob/HEAD/docs/issues-and-delivery.md) · [Verify a change](https://github.com/mg-mg-mg/ai-development-lessons/blob/HEAD/docs/verification-and-review.md) · [Operate and recover](https://github.com/mg-mg-mg/ai-development-lessons/blob/HEAD/docs/reliability-and-operations.md)

<details>
<summary>See the workflow from issue to verified deployment</summary>

<a href="https://github.com/mg-mg-mg/ai-development-lessons"><img src="assets/delivery.svg" width="840" alt="Delivery process: issue, implementation, checks, independent review, merge, and deploy verification. Requested changes return to implementation for another round of checks and review."></a>

</details>

## Selected open-source fixes

![Merged](assets/badge-merged.svg) All four changes below were merged upstream.

- **OpenTelemetry Rust** · [PR #3791](https://github.com/open-telemetry/opentelemetry-rust/pull/3791)  
  A flush keeps the first export error and still processes the remaining batches.
- **oh-my-pi** · [PR #15834](https://github.com/can1357/oh-my-pi/pull/15834)  
  An agent reply sent over messaging no longer reports “no output.”
- **jcode** · [PR #1714](https://github.com/1jehuang/jcode/pull/1714)  
  Continuous typing, including Korean IME input, can be undone in one step.
- **ts-rs** · [PR #508](https://github.com/Aleph-Alpha/ts-rs/pull/508)  
  Regression tests cover both export orders for shared enums.

[Full contribution history and issue reports](https://github.com/mg-mg-mg/mg-mg-mg/blob/HEAD/CONTRIBUTIONS.md)

### GitHub activity

<a href="https://github.com/mg-mg-mg#js-contribution-activity"><img src="assets/github-activity.svg" width="620" alt="View the GitHub contribution graph. Snapshot through November 30, 2026: 30,793 total contributions and a 103-day longest streak."></a>

## Engineering leadership and recognition

### Products and teams

- **Hyperconnect / Azar:** I led a backend unit and built reporting and moderation tools. Azar had **540M+ cumulative downloads** as of February 2021.
- **NBT / Adrun:** I led development of the ad platform, which handled **30M+ requests per day**.
- **Sports platform:** I co-founded the company, led **15+ engineers**, built most of the backend, and owned architecture and deployment infrastructure.
- **Blockchain gaming:** I led engineering on a **13-person team** and built the TypeScript backend with NestJS.
- **Identity verification:** As tech lead, I built the TypeScript backend with NestJS and worked in English with a remote team across Europe and North America.

### Patents and awards

I'm a named inventor on a method for evaluating the reliability of user reports. [US12137302B2](https://patents.google.com/patent/US12137302B2/en) · [KR102503049B1](https://patents.google.com/patent/KR102503049B1/en)

I received awards at **6 hackathons**, with **4 first-place track finishes**.

<details>
<summary>See all 6 hackathons and projects</summary>

| Result | Event and track | Project |
| --- | --- | --- |
| 1st | DAO Global Hackathon 2023 (Aragon), Most Creative Use of Aragon OSx | [0xKYC 1Vote](https://github.com/0xKYC/0xkyc-1vote-aragon-plugin) |
| 1st | Aptos Seoul Hack 2023, Gaming | [AptoPlay](https://github.com/catze-labs/AptosSeoulHack2023-AptoPlay-info) |
| 1st | Coinbase Hackathon: Buidl The Future, XDC Open Ideas | [R3plica](https://github.com/catze-labs/CoinbaseBuidlTheFuture-R3plica-info) |
| 1st | Klaymakers22 Global Hackathon, NFT & Metaverse | [KUP](https://github.com/catze-labs/Klaymakers2022-KUP-info) |
| 2nd | BNB Chain Innovation Hackathon Seoul | [R3plica](https://github.com/catze-labs/BNBChainInnovationHackathon-r3plica-info) |
| Prizes | ETHGlobal Tokyo, Polygon Pool Prize and Scroll (Just Deploy) | [Jury DAO](https://github.com/catze-labs/jury-dao-info) |

</details>

## Stack

<table>
  <tr>
    <td><b>AI &amp; agents</b></td>
    <td><a href="https://github.com/can1357/oh-my-pi"><img alt="omp (oh-my-pi)" src="https://img.shields.io/badge/omp%20(oh--my--pi)-1F2937?style=for-the-badge"></a> <a href="https://github.com/1jehuang/jcode"><img alt="jcode" src="https://img.shields.io/badge/jcode-111111?style=for-the-badge"></a> <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white"> <img alt="Codex" src="https://img.shields.io/badge/Codex-10A37F?style=for-the-badge"> <img alt="Aside browser agent" src="https://img.shields.io/badge/Aside%20browser%20agent-4B5563?style=for-the-badge"><br>
      <img alt="OpenAI API" src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square"> <img alt="Anthropic API" src="https://img.shields.io/badge/Anthropic%20API-191919?style=flat-square&logo=anthropic&logoColor=white"> <img alt="Gemini API" src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"> <img alt="MCP" src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white"> <img alt="OpenAI Apps SDK" src="https://img.shields.io/badge/OpenAI%20Apps%20SDK-412991?style=flat-square"><br>
      <img alt="CodeGraph" src="https://img.shields.io/badge/CodeGraph-0E7490?style=flat-square"> <img alt="Understand Anything" src="https://img.shields.io/badge/Understand%20Anything-7C3AED?style=flat-square"> <a href="https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f"><img alt="LLM Wiki" src="https://img.shields.io/badge/LLM%20Wiki-B45309?style=flat-square"></a> <img alt="Obsidian" src="https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white"></td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td><img alt="Rust" src="https://img.shields.io/badge/Rust-B7410E?style=flat-square&logo=rust&logoColor=white"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"> <img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white"> <img alt="Java" src="https://img.shields.io/badge/Java-E76F00?style=flat-square"> <img alt="Ruby" src="https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white"><br>
      <img alt="SQL" src="https://img.shields.io/badge/SQL-336791?style=flat-square"></td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td><img alt="Django" src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white"> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"> <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"> <img alt="Ruby on Rails" src="https://img.shields.io/badge/Ruby%20on%20Rails-D30001?style=flat-square&logo=rubyonrails&logoColor=white"><br>
      <img alt="Axum" src="https://img.shields.io/badge/Axum-8B4513?style=flat-square"> <img alt="Tokio" src="https://img.shields.io/badge/Tokio-000000?style=flat-square&logo=tokio&logoColor=white"> <img alt="Fastify" src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white"> <img alt="REST / OpenAPI" src="https://img.shields.io/badge/REST%20%2F%20OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white"> <img alt="WebSockets · SSE" src="https://img.shields.io/badge/WebSockets%20%C2%B7%20SSE-4A4A55?style=flat-square"></td>
  </tr>
  <tr>
    <td><b>Frontend & mobile</b></td>
    <td><img alt="React" src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white"> <img alt="Flutter" src="https://img.shields.io/badge/Flutter-027DFD?style=flat-square&logo=flutter&logoColor=white"> <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"> <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"></td>
  </tr>
  <tr>
    <td><b>Data</b></td>
    <td><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"> <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"> <img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"> <img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white"><br>
      <img alt="BigQuery" src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white"> <img alt="SQLx" src="https://img.shields.io/badge/SQLx-DEA584?style=flat-square"></td>
  </tr>
  <tr>
    <td><b>Cloud & delivery</b></td>
    <td><img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"> <img alt="GCP" src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white"> <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white"> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"> <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"> <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white"> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"><br>
      <img alt="Spinnaker" src="https://img.shields.io/badge/Spinnaker-139BB4?style=flat-square"></td>
  </tr>
  <tr>
    <td><b>Observability & testing</b></td>
    <td><img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"> <img alt="Sentry" src="https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white"> <img alt="Vitest" src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"> <img alt="Jest" src="https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white"><br>
      <a href="https://langfuse.com/"><img alt="Langfuse" src="https://img.shields.io/badge/Langfuse-7C3AED?style=flat-square"></a>
      <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white"> <img alt="Datadog" src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white"> <img alt="New Relic" src="https://img.shields.io/badge/New%20Relic-1CE783?style=flat-square&logo=newrelic&logoColor=white"> <img alt="PostHog" src="https://img.shields.io/badge/PostHog-F54E00?style=flat-square&logo=posthog&logoColor=white"> <img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square"></td>
  </tr>
  <tr>
    <td><b>Web3</b></td>
    <td><img alt="Solidity" src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white"><br>
      <img alt="Ethereum" src="https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white"> <img alt="Solana" src="https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white"></td>
  </tr>
</table>

I use Langfuse to trace and evaluate Astra's consultation responses.

## Education

- **Inha University** · B.S. in Computer Engineering, 2014–2021
- **TU Chemnitz, Germany** · Computer Engineering exchange program, 2020–2021

