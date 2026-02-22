# Setup Guide

Step-by-step instructions for deploying the AI-Powered Intelligence Briefing System.

## 1. Install n8n

### Option A: Docker (Recommended)
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

### Option B: npm
```bash
npm install n8n -g
n8n start
```

Open `http://localhost:5678` in your browser.

## 2. Get a Gemini API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click **Create API Key**
4. Copy the key — you'll need it in step 4

## 3. Import the Workflow

1. Open n8n at `http://localhost:5678`
2. Click the **+** button to create a new workflow
3. Click the three-dot menu (top right) → **Import from File**
4. Select `workflow/intelligence-briefing-workflow.json` from this repository
5. The workflow canvas will populate with all nodes

## 4. Configure the Gemini API Key

1. Double-click the **Code in JavaScript** node
2. Find line 2:
   ```javascript
   const GEMINI_API_KEY = 'YOUR_GEMINI_API_KEY';
   ```
3. Replace `YOUR_GEMINI_API_KEY` with the key from step 2

## 5. Configure Gmail Credentials

1. Double-click the **Send a message** node
2. Click the **Credential** dropdown → **Create New**
3. Choose **Gmail OAuth2**
4. Follow the prompts to authenticate with your Google account
5. Update the **To** field with your email address

## 6. Test the Workflow

1. Click **Test Workflow** (play button) at the bottom of the canvas
2. Wait for all nodes to execute (this may take 1-2 minutes due to API calls)
3. Check your email for the intelligence briefing

## 7. Activate for Daily Execution

1. Click **Publish** in the top right corner
2. The Schedule Trigger is set to run daily at 8:00 AM
3. You can change the time by double-clicking the **Schedule Trigger** node

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Gemini API returns errors | Verify your API key is valid and has quota remaining |
| No articles pass the filter | Lower `MIN_SCORE` from 7 to 6 in the Code node |
| Gmail fails to send | Re-authenticate your Gmail credentials in n8n |
| RSS feed times out | Some feeds may be temporarily down; workflow will retry next day |

## Customizing RSS Sources

To add a new RSS feed:
1. Add a new **RSS Read** node from the node panel
2. Enter the feed URL in the node settings
3. Connect the **Schedule Trigger** output to the new node
4. Connect the new node's output to the **Merge** node (add a new input)
5. Update the Merge node's `numberInputs` parameter

To find RSS feeds for any website, try appending `/feed/`, `/rss/`, or `/rss.xml` to the site URL, or search for "[site name] RSS feed".
