# AI-Powered Intelligence Briefing System

> Automated news aggregation workflow using n8n and Google Gemini AI for intelligent content prioritization

![Workflow Diagram](assets/workflow-screenshot.png)

## Overview

An intelligent automation system that aggregates news from 6 RSS sources, uses Google Gemini AI to score article importance, and delivers a curated morning briefing of the top 15 high-priority stories via email.

**Problem**: Tracking 224+ daily articles across multiple sources was overwhelming and time-consuming.

**Solution**: Automated workflow that filters noise, prioritizes by relevance, and delivers only high-impact stories (score 7+/10).

## Key Features

- **Multi-Source Aggregation**: 6 RSS feeds (Foreign Affairs, TechCrunch AI, BBC World, Gothamist, The Hindu, The Record)
- **AI-Powered Scoring**: Gemini API evaluates relevance for tech management/cybersecurity (1-10 scale)
- **Smart Filtering**: Only displays articles scoring 7+/10
- **Priority Categories**: CRITICAL (9-10), IMPORTANT (8), HIGH (7)
- **Automated Delivery**: Daily email at 8:00 AM EST with full article descriptions
- **Curated Output**: Top 15 most relevant articles only

## Results

| Metric | Before | After |
|--------|--------|-------|
| Time Spent | ~45 min/day scanning manually | 0 min (fully automated) |
| Articles Reviewed | 224+ raw articles | 12-15 curated picks |
| Noise Reduction | — | 94% fewer articles |
| Relevance | Mixed quality | 100% high-priority (7+/10) |

## Tech Stack

- **Workflow Engine**: [n8n](https://n8n.io/) (open-source automation)
- **AI/ML**: Google Gemini API (content scoring)
- **Languages**: JavaScript (async/await, Fetch API)
- **APIs**: RSS, Gmail API
- **Scheduling**: Cron-based triggers

## Architecture

```
Schedule Trigger (8 AM EST)
        │
        ├──► Foreign Affairs (RSS)
        ├──► The Record (RSS)
        ├──► TechCrunch AI (RSS)
        ├──► Gothamist (RSS)
        ├──► BBC World (RSS)
        └──► The Hindu (RSS)
                │
                ▼
         Merge (append all feeds)
                │
                ▼
     Code Node (JavaScript)
       ├─ Call Gemini API per article
       ├─ Score relevance 1-10
       ├─ Filter score >= 7
       ├─ Sort by score descending
       ├─ Limit to top 15
       └─ Generate styled HTML email
                │
                ▼
         Gmail Send
```

## Setup Instructions

### Prerequisites
- n8n installed ([Installation Guide](https://docs.n8n.io/hosting/))
- Google Gemini API key ([Get Free Key](https://makersuite.google.com/app/apikey))
- Gmail account with OAuth2 or app password

### Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/poojalohit/Daily-Newsletter-.git
   cd Daily-Newsletter-
   ```

2. **Import workflow into n8n**
   - Open n8n (usually at `http://localhost:5678`)
   - Click **+** → **Import from File**
   - Select `workflow/intelligence-briefing-workflow.json`

3. **Configure API Keys**
   - Open the "Code in JavaScript" node
   - Replace `YOUR_GEMINI_API_KEY` with your actual Gemini key (line 2)

4. **Set up Gmail**
   - Double-click the "Send a message" node
   - Add your Gmail OAuth2 credentials
   - Update the recipient email address

5. **Activate workflow**
   - Click **Publish** in the top right
   - The workflow will run daily at 8:00 AM EST

For detailed instructions, see [docs/setup-guide.md](docs/setup-guide.md).

## Customization

### Adjust Priority Threshold

In the Code node, modify these constants:
```javascript
const MIN_SCORE = 7;      // Change to 6, 8, or 9 as needed
const MAX_ARTICLES = 15;  // Increase/decrease article limit
```

### Add or Remove RSS Sources

1. Add a new **RSS Read** node in n8n
2. Connect it from the Schedule Trigger
3. Connect its output to the Merge node
4. Update the Merge node's `numberInputs` parameter

### Customize the Scoring Prompt

Modify the prompt inside the `scoreArticle()` function to match your interests:
```javascript
const prompt = `Score this news article's importance for a [YOUR ROLE]
interested in [YOUR TOPICS] on a scale of 1-10. Only respond with a number.

Title: ${title}
Description: ${description}`;
```

## Code Highlight: Gemini Integration

The core logic calls Gemini to score each article's relevance:

```javascript
async function scoreArticle(title, description) {
  const prompt = `Score this news article's importance for a tech
  management student interested in cybersecurity, AI, and global
  business on a scale of 1-10. Only respond with a number.

  Title: ${title}
  Description: ${description}`;

  const response = await fetch(`${GEMINI_API_URL}?key=${API_KEY}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      contents: [{ parts: [{ text: prompt }] }]
    })
  });

  const data = await response.json();
  return parseInt(data.candidates[0].content.parts[0].text);
}
```

## Learning Outcomes

This project demonstrates:
- **API Integration** — Gemini AI, Gmail, and RSS feeds working together
- **Async Programming** — JavaScript promises and async/await in n8n Code nodes
- **Workflow Automation** — Visual node-based orchestration with n8n
- **Data Processing** — Filtering, sorting, and HTML formatting of aggregated content
- **AI Application** — Practical use of LLMs for content curation and prioritization

## Contributing

Issues and pull requests are welcome! Ideas for improvement:
- [ ] Add Slack/Discord notification options
- [ ] Implement sentiment analysis
- [ ] Create a web dashboard for article browsing
- [ ] Add keyword extraction and topic clustering

## License

MIT License — see [LICENSE](LICENSE) for details.

## Author

**Pooja Lohit**
- GitHub: [@poojalohit](https://github.com/poojalohit)
