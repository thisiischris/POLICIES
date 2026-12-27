# Privacy Policy

_Last updated: December 2026_

StockAid has no accounts and does not collect your name, email or other identifiers. What you ask Aid, the AI chat, and the app data it needs to answer leave your device, as described below.

---

## What we store

User preferences (colour theme, header metrics), watchlists, private companies with their notes, and portfolios are saved **locally on your device** using encrypted storage (Expo SecureStore). Your notes, portfolios, and how you organise your lists leave your device only when you ask Aid something (see below). Tickers, and the website of a private company, are also used to load prices and logos, as described next.

## Network requests

When you search for a ticker or load a company, the app fetches financial data from [Financial Modeling Prep](https://financialmodelingprep.com) via a Cloudflare Worker proxy. These requests contain only the stock symbol you queried — no user identifiers, account information, or device data are included or logged. Tickers in your watchlists and portfolios are requested the same way to show their prices and logos. If you add a website to a private company, that website address goes to Google's icon service to load its logo. Live cryptocurrency prices and most coins' price history come straight from Coinbase: while a coin is on screen, your device connects to Coinbase for its price and past prices, so Coinbase receives your IP address and which coins are being shown, but no account, amounts or notes.

## News feed

The Feed page loads its headlines through the same proxy. The request says nothing about you, and the publishers don't see it. Tapping a story opens the publisher's website in a browser inside the app, where their own privacy policy applies.

## Aid (AI chat)

When you use Aid, your chat messages, the ticker you have open, your watchlists with their sections and screens, the private companies you added with their websites and notes, your saved portfolios (holdings, folders, percentages and dollar amounts) and the app's valuation results go through the Cloudflare Worker proxy to Cloudflare Workers AI, which answers Aid's chat. Cloudflare lists this model as zero data retention. When Aid searches the web, the search query goes to Google's Gemini API with Google Search; Gemini also answers if Workers AI fails. All of this goes with every question, so Aid can answer about it. If you don't use Aid, your notes, portfolio amounts and list names are never sent. If you use the mic, your phone's own speech recognition turns your words into text on the device, and no audio leaves your phone. On phones or app versions that can't do that, the voice recording goes the same way to Gemini to be turned into text, and is deleted from your device once sent. The chat history is saved on your device and can be cleared with NEW. On Gemini's free tier, Google may use and review prompts to improve its products.

## Third-party services

- **Financial Modeling Prep** — data provider. Subject to their own [privacy policy](https://financialmodelingprep.com/privacy-policy).
- **Coinbase** — live cryptocurrency prices and price history, straight to your device. Subject to their own [privacy policy](https://www.coinbase.com/legal/privacy).
- **Cloudflare Workers AI** — answers Aid's chat. Subject to Cloudflare's [privacy policy](https://www.cloudflare.com/privacypolicy/).
- **Google Gemini API** — Aid's web search, fallback answers and voice transcription. Subject to Google's [Gemini API terms](https://ai.google.dev/gemini-api/terms) and [privacy policy](https://policies.google.com/privacy).
- **SEC EDGAR** — public company filings data, sourced directly from the U.S. Securities and Exchange Commission (sec.gov/edgar). No privacy policy applies since these are public records.
- **Cloudflare** — proxy infrastructure. Subject to their own [privacy policy](https://www.cloudflare.com/privacypolicy/).

## Analytics and tracking

None. StockAid contains no analytics SDKs, crash reporters, ad networks, or tracking of any kind.

## Children

StockAid is not directed at children under 13 and does not knowingly collect any data from minors.

## Changes

If this policy changes materially, the updated date at the top of this document will reflect it.

## Contact

For any privacy-related questions, contact: signatureappssupport+thestockaid@gmail.com
