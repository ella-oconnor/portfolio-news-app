# Personalised Portfolio News App (MVP)

## 1. Target User

- Everyday retail investors who want to build wealth but don’t have the skillset or confidence to navigate investing.
- People who are overwhelmed by the amount of financial news and don’t know where to start.
- Users who want clarity: “What matters to *my* portfolio today?”

## 2. Problem

- There’s too much financial news and not enough guidance on which information actually matters.
- Beginners often:
  - Don’t know what to buy or what happens after they buy an asset.
  - Give up because information is scattered, complex, and intimidating.
  - End up just “saving” instead of investing because the path feels unclear.

## 3. MVP Solution

A simple web app where users:

1. Input their holdings (for MVP: a small list of US stock tickers, e.g. AAPL, MSFT, TSLA).
2. The app fetches relevant news headlines for each ticker.
3. AI analyses each article and returns:
   - Sentiment: positive / negative / neutral / uncertain.
   - A short “Why this matters” explanation.
4. The user sees a clear snapshot:
   - “Here’s the news that might impact your portfolio today.”

## 4. MVP Flow

1. User goes to dashboard.
2. User pastes tickers into a text box.
3. Backend fetches recent news for each ticker.
4. Backend calls OpenAI to analyse each article.
5. Frontend shows:
   - Holdings.
   - Number of positive/negative/neutral articles per holding.
   - A list of articles with sentiment tags and one-sentence impact summaries.

## 5. Out of Scope for MVP

- No buy/sell recommendations.
- No personalised financial advice.
- No complex tax or goal-based planning.
- No support for every asset type (MVP: US stocks only).

## 6. MVP Success Criteria

- User can paste a few tickers and get analysed news within ~10 seconds.
- News summaries are understandable to a beginner.
- Users feel more informed and less overwhelmed after using the app.
