<div align="center">

# Hi, I'm tsinglinrain ヾ(•ω•`)o

**红了樱桃，绿了芭蕉。**

Python developer automating everything with Notion · Open source newcomer

[![Blog](https://img.shields.io/badge/Blog-soyet.icu-2f80ed?style=flat-square&logo=hashnode&logoColor=white)](https://soyet.icu)
[![HIT](https://img.shields.io/badge/Harbin_Institute_of_Technology-8B0012?style=flat-square)](https://www.hit.edu.cn)
[![Location](https://img.shields.io/badge/Wuxi,_Jiangsu-555?style=flat-square&logo=googlemaps&logoColor=white)](#)
[![Profile Views](https://komarev.com/ghpvc/?username=tsinglinrain&style=flat-square&color=2f80ed&label=Views)](https://github.com/tsinglinrain)

</div>

---

## About Me

- **Notion is all you need.** I write code to move every piece of my life's data into Notion: bills, audio dramas, RSS feeds, reading notes.
- My main language is **Python**. For backends I usually reach for FastAPI + httpx + notion-client, manage projects with uv, and deploy with Docker.
- Currently learning **TypeScript** and **Go** by rewriting my own Python projects in each of them.
- I have **16 merged PRs** in [notion-sdk-py](https://github.com/ramnes/notion-sdk-py) and contributed a route to [RSSHub](https://github.com/DIYgod/RSSHub).
- GitHub is full of brilliant creators and interesting projects, and the community is warm. I hope to keep getting better here, one step at a time.

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square&logo=mathworks&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

**Frameworks & Tools**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Notion](https://img.shields.io/badge/Notion_API-000000?style=flat-square&logo=notion&logoColor=white)
![Zotero](https://img.shields.io/badge/Zotero-CC2936?style=flat-square&logo=zotero&logoColor=white)

## Featured Projects

<div align="center">

<a href="https://github.com/tsinglinrain/WeChatPay_to_Notion"><img src="./profile/pin-WeChatPay_to_Notion.svg" alt="WeChatPay_to_Notion" /></a>
<a href="https://github.com/tsinglinrain/YuriAudio2Notion"><img src="./profile/pin-YuriAudio2Notion.svg" alt="YuriAudio2Notion" /></a>
<a href="https://github.com/tsinglinrain/RSS2Notion"><img src="./profile/pin-RSS2Notion.svg" alt="RSS2Notion" /></a>
<a href="https://github.com/tsinglinrain/OpenListThemes"><img src="./profile/pin-OpenListThemes.svg" alt="OpenListThemes" /></a>

</div>

| Project | Description | Stack |
| :-- | :-- | :-- |
| [**WeChatPay_to_Notion**](https://github.com/tsinglinrain/WeChatPay_to_Notion) | Bill2Notion: once WeChat Pay / Alipay bills arrive by email, it downloads the attachments, unzips and cleans them, and imports them into a Notion bookkeeping database, with a companion [Notion dashboard](https://tsinglin.notion.site/Notion-Dashboard-2aa99f72bada807082e7ee900eae92d6). No official merchant API required, so anyone can use it. | Python · notion-client · Adapter pattern |
| [**YuriAudio2Notion**](https://github.com/tsinglinrain/YuriAudio2Notion) | Scrapes metadata of Yuri audio dramas (synopsis, cover, price, original work, cast and music credits, etc.) and syncs it into a Notion database, with webhook-based incremental updates and cover upload caching. See the result at [yuriaudio.notion.site](https://yuriaudio.notion.site). | FastAPI · httpx · uv · Docker |
| [**YuriAudio2Notion-Frontend**](https://github.com/tsinglinrain/YuriAudio2Notion-Frontend) | Debugging frontend for YuriAudio2Notion, live at [yuri.coooo.de](https://yuri.coooo.de). | React · TypeScript · Vite |
| [**RSS2Notion**](https://github.com/tsinglinrain/RSS2Notion) | Fetches feeds through RSSHub and imports full-text articles into a Notion database automatically. | Python · RSSHub · Notion API |
| [**NotionFileUpload**](https://github.com/tsinglinrain/NotionFileUpload) | An example wrapper class for the Notion File Upload API. | Python |
| [**OpenListThemes**](https://github.com/tsinglinrain/OpenListThemes) | A theme pack for [OpenList](https://github.com/OpenListTeam/OpenList). Restyle it with a few lines loaded from a CDN: backgrounds, music player, Giscus comments. | HTML · CSS · JavaScript |
| [**EKF_example**](https://github.com/tsinglinrain/EKF_example) | Extended Kalman Filter (EKF) example: three drones cooperatively locating a cruise ship. | MATLAB · LaTeX |


## Open Source Contributions

- **[ramnes/notion-sdk-py](https://github.com/ramnes/notion-sdk-py)**: the Python client for the official Notion API, **16 merged PRs**
  - Reworked error handling to follow notion-sdk-js: added an error namespace, the `invalid_beta` error code, and path traversal validation
  - Added automatic retries with exponential backoff, including `service_overload` (HTTP 529)
  - Attached `ray_id` and edge-proxy diagnostics to HTTP errors; added a `create` method to `blocks.meeting_notes`
  - Fixed `is_full_data_source` accepting partial responses
- **[DIYgod/RSSHub](https://github.com/DIYgod/RSSHub)**: added a [route](https://github.com/DIYgod/RSSHub/pull/18703) for the College of Aerospace and Civil Engineering, Harbin Engineering University

## GitHub Stats

<div align="center">

<img src="./profile/stats.svg" alt="tsinglinrain's GitHub stats" height="165" />
<img src="./profile/top-langs.svg" alt="Top Languages" height="165" />

</div>

## Beyond Code

- **Favorite games**
  - Detroit: Become Human
  - Hearts of Iron IV (Kaiserreich)
  - Genshin Impact
  - Sanguosha (三国杀)
  - Resident Evil 4
- **Also enjoy**: Yuri audio dramas · Travel photography and vlogs · Organizing everything in Notion

---

<div align="center">

*Thanks for visiting! Feel free to say hi, leave a star, or open an issue.*

</div>

<!---
tsinglinrain/tsinglinrain is a special repository because its `README.md` (this file) appears on your GitHub profile.
Cards in ./profile/ are generated by .github/workflows/readme-cards.yml (stats-organization/github-readme-stats-action).
--->
