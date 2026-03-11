# Social Media & Platform Scrapers

A collection of Jupyter notebooks for scraping user-generated content from X (Twitter), Google Maps, YouTube, and Google Play Store. Built for research, sentiment analysis, and NLP tasks.

---

## Notebooks

| Notebook | Platform | Auth Required | Min. Output |
|---|---|---|---|
| `x_scraper.ipynb` | X / Twitter | Cookie (`.env`) | Tweets by hashtag |
| `google_maps_scraper.ipynb` | Google Maps | Cookie (`.env`) | Place reviews |
| `youtube_scraper.ipynb` | YouTube | API Key (`.env`) | Video comments |
| `playstore_scraper.ipynb` | Google Play Store | None | App reviews |

---

## Requirements

- Python 3.10+
- Jupyter Notebook or JupyterLab

Install all dependencies at once:

```bash
pip install twikit selenium webdriver-manager google-api-python-client \
            google-play-scraper pandas openpyxl nest_asyncio python-dotenv
```

---

## Environment Variables

Sensitive credentials are stored in a `.env` file — **never committed to version control**.

Create a `.env` file in the project root:

```env
# X (Twitter) — from browser DevTools > Application > Cookies > x.com
X_AUTH_TOKEN=your_auth_token
X_CT0=your_ct0_value

# Google Maps — export from Cookie-Editor extension on maps.google.com
GMAPS_COOKIES_JSON=[{"name":"SID","value":"..."},...]

# Alternative: manual Google cookies
# GMAPS_SID=...
# GMAPS_HSID=...
# GMAPS_SSID=...
# GMAPS_APISID=...
# GMAPS_SAPISID=...
# GMAPS_1PSID=...
# GMAPS_3PSID=...

# YouTube — from Google Cloud Console
YOUTUBE_API_KEY=your_api_key
# YOUTUBE_API_KEY_2=optional_backup_key
```

> The `.env` file is listed in `.gitignore` and will not be pushed to GitHub.

---

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
pip install -r requirements.txt
```

### 2. Configure credentials

Copy the example env file and fill in your values:

```bash
cp .env.example .env
```

### 3. Run a scraper

```bash
jupyter notebook x_scraper.ipynb
```

Run all cells. When prompted, enter:
- The hashtag or keyword to search
- The number of items to collect (`Enter` = collect all)
- Optional filters (language, sort order, etc.)

---

## Scrapers

### X (Twitter) — `x_scraper.ipynb`

Scrapes tweets by hashtag or keyword using cookie-based authentication with `twikit`.

**How to get cookies:**
1. Log in to [x.com](https://x.com)
2. Open DevTools (`F12`) → **Application** → **Cookies** → `https://x.com`
3. Copy `auth_token` and `ct0` → paste into `.env`

**Collected fields:**

| Field | Description |
|---|---|
| `tweet_id` | Unique tweet ID |
| `username` | @handle |
| `display_name` | Display name |
| `tweet_text` | Full tweet content |
| `date` | Posted datetime |
| `likes` | Like count |
| `retweets` | Retweet count |
| `replies` | Reply count |
| `quotes` | Quote count |
| `language` | Detected language |
| `url` | Direct link to tweet |

---

### Google Maps — `google_maps_scraper.ipynb`

Scrapes place reviews using Selenium with injected Google session cookies.

**How to get cookies:**

**Option A (recommended):** Install the [Cookie-Editor](https://cookie-editor.com) browser extension → navigate to [maps.google.com](https://maps.google.com) while logged in → **Export → JSON** → paste into `GMAPS_COOKIES_JSON` in `.env`.

**Option B (manual):** Open DevTools (`F12`) → **Application** → **Cookies** → `https://www.google.com` → copy values for `SID`, `HSID`, `SSID`, `APISID`, `SAPISID`, `__Secure-1PSID`, `__Secure-3PSID`.

**Requires:** Google Chrome installed on your machine.

**Collected fields:**

| Field | Description |
|---|---|
| `username` | Reviewer name |
| `rating` | Star rating (1–5) |
| `review_text` | Review content |
| `review_date` | Relative or absolute date |

---

### YouTube — `youtube_scraper.ipynb`

Scrapes comments from any YouTube video using the official **YouTube Data API v3**.

**How to get a free API key:**
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project
3. Search **YouTube Data API v3** → Enable
4. Go to **Credentials** → **Create Credentials** → **API key**
5. Add to `.env` as `YOUTUBE_API_KEY`

**Free quota:** 10,000 units/day ≈ 100,000 comments/day per key. Add multiple keys (`YOUTUBE_API_KEY_2`, etc.) for automatic rotation.

**Collected fields:**

| Field | Description |
|---|---|
| `comment_id` | Unique comment ID |
| `username` | Display name |
| `comment_text` | Comment content |
| `likes` | Like count |
| `date` | Posted datetime |
| `is_reply` | `True` if a reply |
| `reply_count` | Number of replies (top-level only) |

---

### Google Play Store — `playstore_scraper.ipynb`

Scrapes app reviews using `google-play-scraper`. No credentials or browser required.

**Accepted inputs:**
- App name: `Gojek`
- App ID: `com.gojek.app`
- Play Store URL: `https://play.google.com/store/apps/details?id=com.gojek.app`

**Collected fields:**

| Field | Description |
|---|---|
| `review_id` | Unique review ID |
| `username` | Reviewer name |
| `rating` | Star rating (1–5) |
| `review_text` | Review content |
| `review_date` | Submitted datetime |
| `likes` | Thumbs-up count |
| `developer_reply` | Developer response (if any) |
| `app_version` | App version at review time |

---

## Output

Each scraper exports data in three formats:

```
tweets_python_20250101_120000.csv
tweets_python_20250101_120000.xlsx
tweets_python_20250101_120000.json
```

The Excel file includes multiple sheets (e.g. All / Positive / Negative for Play Store; All / Top-Level / Replies for YouTube).

---

## Project Structure

```
.
├── x_scraper.ipynb
├── google_maps_scraper.ipynb
├── youtube_scraper.ipynb
├── playstore_scraper.ipynb
├── .env               # credentials — NOT committed
├── .env.example       # template for credentials
├── .gitignore
├── requirements.txt
└── README.md
```

---

## .gitignore

```
.env
*.json
*.csv
*.xlsx
x_cookies.json
debug_*.png
__pycache__/
.ipynb_checkpoints/
```

---

## Notes

- **Cookies expire.** Refresh `auth_token` / `ct0` (X) and Google cookies every few weeks.
- **Rate limits.** Each platform enforces its own rate limits. The scrapers handle these gracefully with automatic retries or clear error messages.
- **Terms of Service.** Use scraped data responsibly and in accordance with each platform's Terms of Service. This toolset is intended for academic research and personal analysis only.

---

## License

MIT
