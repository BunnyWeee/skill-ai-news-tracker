---
name: ai-news-tracker
description: >
  Fetch and summarize the latest news from the three major AI vendors — Anthropic (Claude), OpenAI,
  and Google Gemini. Use this skill whenever the user asks about recent AI news, new model releases,
  what's new in AI, the latest from Claude/GPT/Gemini, AI announcements, or wants a roundup of AI
  vendor updates. Trigger on "AI 最新消息", "OpenAI 最新", "Gemini 有什麼新功能", "幫我看 AI 新聞",
  "三大廠商最新動態", "latest AI news", "what's new in AI", "any new models?" etc. — even if the
  user doesn't say "skill" or "tracker".
---

# AI News Tracker

Fetch and present the latest news from Anthropic (Claude), OpenAI, and Google Gemini.

## Data Sources

| Vendor | Method | Source |
|--------|--------|--------|
| Anthropic / Claude | WebFetch (direct) | https://www.anthropic.com/news |
| OpenAI | WebSearch | site:openai.com news |
| Google Gemini | WebSearch | Google DeepMind / Gemini blog |

anthropic.com/news and can be fetched directly. OpenAI and Google block direct scraping, so use WebSearch instead.

## How to Run

Execute all three fetches in parallel (they're independent):

1. **Anthropic**: `WebFetch` → `https://www.anthropic.com/news` — extract the 5 most recent post titles, dates, and URLs; focus on model releases, research, and product announcements
2. **OpenAI**: `WebSearch` → `"OpenAI news {current_year}"` — extract the 5 most recent items; only include articles published within the last 30 days (verify by checking the date in each result)
3. **Google Gemini**: `WebSearch` → `"Google Gemini DeepMind announcement {current_year}"` — extract the 5 most recent items; only include articles published within the last 30 days

Always use the current date to form accurate search queries. For each WebSearch result, check the publication date before including it — skip any article older than 30 days and replace with the next most recent result.

## Output Format

Present results as a single Markdown report with three vendor sections. All text must be in Traditional Chinese (繁體中文) — translate article titles and write summaries in Chinese even if the source is in English.

Each article gets one line:

```
- **[中文標題翻譯](URL)** `日期` — 一句話說明這篇在講什麼
```

### Report Template

```
# AI 三大廠商最新消息
_更新時間：{date}_

## 🟠 Anthropic / Claude
- **[中文標題](https://www.anthropic.com/news/...)** `2026-05-19` — 摘要說明

## 🟢 OpenAI
- **[中文標題](URL)** `2026-05-15` — 摘要說明

## 🔵 Google Gemini
- **[中文標題](URL)** `2026-05-19` — 摘要說明

---
📌 資料來源：anthropic.com/news、openai.com/news、Google DeepMind
```

## Output Rules

- **標題**：翻譯成繁體中文，意思忠於原文，不要意譯太遠
- **日期**：每篇文章都要標示發布日期（格式 `YYYY-MM-DD`），這讓用戶確認資訊的新鮮度
- **摘要**：一句話，30 字以內，說清楚這篇的核心內容
- 若搜尋結果找不到日期，寫 `日期不明` 並優先換成其他有日期的結果
- 若搜尋結果資訊不足以寫摘要，寫「（請點連結查看詳情）」而不是猜測

## Error Handling

- If WebFetch on anthropic.com/news fails, fall back to WebSearch for Anthropic news.
- If a search returns no results or clearly outdated articles, note it under that vendor's section rather than leaving it blank.
- Always show all three vendor sections even if one has sparse results.
