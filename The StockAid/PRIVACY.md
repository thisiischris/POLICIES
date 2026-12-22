# Privacy Policy

_Last updated: December 2026_

StockAid does not collect, store, or transmit any personal information.

---

## What we store

User preferences (colour theme, header metrics, ticker watchlist) are saved **locally on your device** using encrypted storage (Expo SecureStore). This data never leaves your device and is not accessible to us.

## Network requests

When you search for a ticker or load a company, the app fetches financial data from [Financial Modeling Prep](https://financialmodelingprep.com) via a Cloudflare Worker proxy. These requests contain only the stock symbol you queried — no user identifiers, account information, or device data are included or logged.

## Aid (AI chat)

When you use Aid, your chat messages, the ticker you have open, your watchlist symbols and the app's valuation results go through the Cloudflare Worker proxy to Cloudflare Workers AI, which answers Aid's chat. Cloudflare lists this model as zero data retention. When Aid searches the web, the search query goes to Google's Gemini API with Google Search; Gemini also answers if Workers AI fails. If you have a portfolio in the Allocator, its weights (each holding's percentage) go with your questions so Aid can answer about it. Dollar amounts are never sent. If you use the mic, your phone's own speech recognition turns your words into text on the device, and no audio leaves your phone. On phones or app versions that can't do that, the voice recording goes the same way to Gemini to be turned into text, and is deleted from your device once sent. The chat history is saved on your device and can be cleared with NEW. On Gemini's free tier, Google may use and review prompts to improve its products.

## Third-party services

- **Financial Modeling Prep** — data provider. Subject to their own [privacy policy](https://financialmodelingprep.com/privacy-policy).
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
