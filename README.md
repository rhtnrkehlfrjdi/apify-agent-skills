# apify-agent-skills

Free Agent Skills (`SKILL.md`) and import-ready n8n workflow templates (`.json`) for calling the five `ydududu` pure-HTTP Apify Store Actors (`256 MB`, no browser, `useApifyProxy: false`).

이 저장소는 Apify Store에 배포된 `ydududu` 5종 액터를 Claude Code·Cursor·Codex 및 n8n에서 바로 연결할 수 있도록 제공하는 **무료 MIT 오픈소스 연동 키트**입니다. (액터 본체 파서 코드는 Apify Store에 호스팅되며 이 저장소에는 포함되지 않습니다.)

> **Disclosure / 안내:** All five Skills and five n8n templates route to **author-owned paid Pay-Per-Event (PPE) Apify Store Actors** maintained by `ydududu`. Start fee is `$0`, blocked/error responses are not billed, and no affiliate or referral parameters are used. Always check each Actor's live **Pricing** tab on Apify Store before large runs.

## Quick Install (Agent Skills)

```bash
npx skills add rhtnrkehlfrjdi/apify-agent-skills
```

Or copy any individual directory under `skills/` into your agent's skills folder (e.g. `~/.claude/skills/`, `~/.cursor/skills/`, or `.agents/skills/`).

## Actors, Skills & n8n Workflows

| Actor (Apify Store) | Agent Skill (`SKILL.md`) | n8n Template (`.json`) | What It Does |
| --- | --- | --- | --- |
| [`ydududu/naver-seo-aeo-tracker`](https://apify.com/ydududu/naver-seo-aeo-tracker) | [`skills/apify-korean-aeo-seo/`](skills/apify-korean-aeo-seo/SKILL.md) | [`n8n/naver-aeo-daily-tracker.json`](n8n/naver-aeo-daily-tracker.json) | Naver mobile AI Briefing citations, follow-up questions, brand/competitor gap & organic ranks |
| [`ydududu/kr-game-community-pulse`](https://apify.com/ydududu/kr-game-community-pulse) | [`skills/apify-korean-game-pulse/`](skills/apify-korean-game-pulse/SKILL.md) | [`n8n/kr-game-liveops-pulse-monitor.json`](n8n/kr-game-liveops-pulse-monitor.json) | DCInside & Inven 7-game presets, keyword search, comment cleaning & free `PULSE_SUMMARY` KV |
| [`ydududu/naver-blog-news-scraper`](https://apify.com/ydududu/naver-blog-news-scraper) | [`skills/apify-naver-blog-news/`](skills/apify-naver-blog-news/SKILL.md) | [`n8n/naver-blog-news-brand-monitor.json`](n8n/naver-blog-news-brand-monitor.json) | Naver Blog & News search/directUrls full body + news comments (chains from `naver-seo-aeo-tracker`) |
| [`ydududu/substack-newsletter-scraper`](https://apify.com/ydududu/substack-newsletter-scraper) | [`skills/apify-substack-newsletter/`](skills/apify-substack-newsletter/SKILL.md) | [`n8n/substack-newsletter-digest-monitor.json`](n8n/substack-newsletter-digest-monitor.json) | Substack archive, posts (Markdown), comments & leaderboards; skips charges on `paywalled_teaser` |
| [`ydududu/yc-companies-jobs-scraper`](https://apify.com/ydududu/yc-companies-jobs-scraper) | [`skills/apify-yc-companies-jobs/`](skills/apify-yc-companies-jobs/SKILL.md) | [`n8n/yc-hiring-startups-tracker.json`](n8n/yc-hiring-startups-tracker.json) | Y Combinator directory, founders & hiring radar with free flattened `YC_JOBS` KV board |

## Quick Setup for n8n Workflows

1. Import any `.json` file from `n8n/` into n8n (**Workflows → Import from File** or paste its raw GitHub URL).
2. Create an **HTTP Header Auth** credential in n8n:
   - Header Name: `Authorization`
   - Header Value: `Bearer <YOUR_APIFY_TOKEN>`
3. Select that credential on the Apify HTTP Request node(s). Never hardcode tokens inside workflow JSON or URL query strings.
4. Set `webhookUrl` in **Set Config** to your Slack or Discord webhook URL, then test once manually before activating the schedule.

## License

MIT — see [`LICENSE`](LICENSE). Issues and feedback for individual Actors can be opened on each Actor's Apify Store **Issues** tab.
