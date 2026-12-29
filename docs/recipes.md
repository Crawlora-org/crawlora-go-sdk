# Crawlora Go SDK Recipes

## Authentication

```go
client := crawlora.NewClient(crawlora.WithAPIKey(os.Getenv("CRAWLORA_API_KEY")))
```

Self-service account endpoints can use JWT auth:

```go
client := crawlora.NewClient(crawlora.WithJWTToken(os.Getenv("CRAWLORA_JWT_TOKEN")))
```

## Typed Endpoints

```go
result, err := client.Bing.SearchTyped(ctx, crawlora.BingSearchParams{
    Q:     "coffee shops",
    Count: crawlora.Int(10),
})
```

Use `crawlora.String`, `crawlora.Int`, `crawlora.Bool`, and
`crawlora.Float64` for optional typed parameters.

## Typed Dynamic Operations

```go
result, err := crawlora.RequestTyped[crawlora.BingSearchResponse](
    client,
    ctx,
    crawlora.OperationBingSearch,
    crawlora.Params{"q": "coffee shops"},
)
```

## Reddit And Brand

Newer platforms are grouped like every other endpoint:

```go
posts, err := client.Reddit.Search(ctx, crawlora.Params{"q": "golang", "subreddit": "programming"})
postWithMetrics, err := client.Reddit.Post(ctx, crawlora.Params{"id": "1v8hy3q", "include_metrics": true})
commentsWithMetrics, err := client.Reddit.Comments(ctx, crawlora.Params{"id": "1v8hy3q", "include_metrics": true, "limit": 25})
brand, err := client.Brand.Retrieve(ctx, crawlora.Params{"domain": "stripe.com"})
```

Omit `include_metrics` for the 1-credit feed mode. Set it to `true` for the
3-credit anonymous HTML mode with public post and comment engagement metrics.

## Formula 1, BoardGameGeek, and Cricbuzz

The 1.51.0 contract adds these public platform groups. The full generated
reference is in [`operations.md`](operations.md).

```go
seasons, err := client.Request(ctx, "formula1-seasons", crawlora.Params{})
taxonomy, err := client.Request(ctx, "boardgamegeek-taxonomy", crawlora.Params{})
navigation, err := client.Request(ctx, "cricbuzz-navigation", crawlora.Params{})
```

## Epic Games, Hearthstone, NHL, and Serebii

The contract now includes free-game promotions, card filters, NHL season discovery,
and Pokémon GO event listings. See [`operations.md`](operations.md) for the full
operation reference.

```go
promotions, err := client.Request(ctx, "epicgames-free-promotions", crawlora.Params{})
filters, err := client.Request(ctx, "hearthstone-filters", crawlora.Params{})
seasons, err := client.Request(ctx, "nhl-seasons", crawlora.Params{})
events, err := client.Request(ctx, "serebii-pokemongo-events", crawlora.Params{"category": "events.shtml"})
```

## NBA and HLTV

Use the new basketball catalog/standings endpoints alongside competitive Counter-Strike rankings.

```go
enums, err := client.Request(ctx, "nba-enums", crawlora.Params{})
standings, err := client.Request(ctx, "nba-standings", crawlora.Params{})
rankings, err := client.Request(ctx, "hltv-rankings", crawlora.Params{})
```

## Company Job Searches

Search public job listings directly from employer career sites:

```go
amazon, err := client.AmazonJobs.Search(ctx, crawlora.Params{"q": "software engineer", "country": "US"})
apple, err := client.AppleJobs.Search(ctx, crawlora.Params{"q": "machine learning", "location": "United States"})
google, err := client.GoogleJobs.Search(ctx, crawlora.Params{"q": "data scientist", "location": "Singapore"})
meta, err := client.MetaJobs.Search(ctx, crawlora.Params{"q": "product manager", "is_remote_only": true})
tesla, err := client.TeslaJobs.List(ctx, crawlora.Params{"query": "manufacturing", "location": "Texas"})
```

## Threads Public Lookups

```go
profile, err := client.Threads.Profile(ctx, crawlora.Params{"username": "zuck"})
post, err := client.Threads.Post(ctx, crawlora.Params{"username": "zuck", "code": "DakyAavlKLZ"})
results, err := client.Threads.Search(ctx, crawlora.Params{"q": "openai"})
posts, err := client.Threads.ProfilePosts(ctx, crawlora.Params{"username": "zuck"})
replies, err := client.Threads.PostReplies(ctx, crawlora.Params{"username": "zuck", "code": "DakyAavlKLZ"})
```

## Box Office Mojo Dataset

Search theatrical box-office records, fetch one title, and facet the same filter set.

```go
titles, err := client.Datasets.BoxofficemojoSearch(ctx, crawlora.Params{"q": "avatar", "sort": "worldwide_desc"})
avatar, err := client.Datasets.BoxofficemojoItem(ctx, crawlora.Params{"title_id": "tt0499549"})
years, err := client.Datasets.BoxofficemojoFacets(ctx, crawlora.Params{"facet": "years_active", "gross_band": "over_1b"})
```

## Software, Reviews, And Market Datasets

Build a Chrome extension competitive-intelligence view without downloading the
whole catalog: create a high-adoption shortlist, load chart-ready market
metrics, watch movers, and audit permission changes or one item's history.

```go
extensions, err := client.Datasets.ChromeExtensionsSearch(ctx, crawlora.Params{"q": "productivity", "min_users": 10000, "sort": "users_desc", "page_size": 20})
metrics, err := client.Datasets.ChromeExtensionsMetrics(ctx, crawlora.Params{"days": 30, "limit": 10})
movers, err := client.Datasets.ChromeExtensionsTrending(ctx, crawlora.Params{"item_type": "extension", "page_size": 20})
permissionChanges, err := client.Datasets.ChromeExtensionsChanges(ctx, crawlora.Params{"change_type": "permissions", "limit": 25})
history, err := client.Datasets.ChromeExtensionsHistory(ctx, crawlora.Params{"id": "fjgncogppolhfdpijihbpfmeohpaadpc", "limit": 90})

cities, err := client.Datasets.NumbeoCitiesSearch(ctx, crawlora.Params{"country": "Portugal", "sort": "quality_of_life_desc"})
software, err := client.Capterra.Search(ctx, crawlora.Params{"q": "project management"})
games, err := client.Metacritic.Browse(ctx, crawlora.Params{"type": "game", "sort": "score"})
```

## Airbnb Host Profiles

Look up a public Airbnb host, then page through their listings and guest reviews.

```go
host, err := client.Airbnb.Host(ctx, crawlora.Params{"id": "65056940"})
listings, err := client.Airbnb.HostListings(ctx, crawlora.Params{"id": "65056940", "page": 1})
reviews, err := client.Airbnb.HostReviews(ctx, crawlora.Params{"id": "65056940", "page": 1})
```



## Airbnb Markets Dataset

Aggregate Airbnb short-term-rental market data — listing supply, ratings and nightly-price bands rolled up by country, metro and geo cell. Aggregate-only.

```go
markets, err := client.Datasets.AirbnbMarketsSearch(ctx, crawlora.Params{"group_by": "country", "sort": "listings_desc"})
fr, err := client.Datasets.AirbnbMarketsItem(ctx, crawlora.Params{"country": "FR"})
density, err := client.Datasets.AirbnbMarketsNearby(ctx, crawlora.Params{"lat": 48.86, "lon": 2.35, "radius_m": 5000})
```

## Airbnb Markets Dataset

Aggregate Airbnb short-term-rental market data — listing supply, ratings and nightly-price bands rolled up by country, metro and geo cell. Aggregate-only.

```go
markets, err := client.Datasets.AirbnbMarketsSearch(ctx, crawlora.Params{"group_by": "country", "sort": "listings_desc"})
fr, err := client.Datasets.AirbnbMarketsItem(ctx, crawlora.Params{"country": "FR"})
density, err := client.Datasets.AirbnbMarketsNearby(ctx, crawlora.Params{"lat": 48.86, "lon": 2.35, "radius_m": 5000})
```

## TrustMRR Verified Startup Revenues

Browse verified startup revenues and the acquisition marketplace on TrustMRR: the marketplace snapshot, the revenue leaderboard, startup detail, and categories.

```go
deals, err := client.TrustMrr.TrustmrrMarketplace(ctx, nil)
board, err := client.TrustMrr.TrustmrrLeaderboard(ctx, crawlora.Params{"metric": "mrr"})
startup, err := client.TrustMrr.TrustmrrStartup(ctx, crawlora.Params{"slug": "stan"})
cats, err := client.TrustMrr.TrustmrrCategories(ctx, nil)
saas, err := client.TrustMrr.TrustmrrCategory(ctx, crawlora.Params{"slug": "saas"})
```

## Retries, Timeouts, And Headers

```go
client := crawlora.NewClient(
    crawlora.WithAPIKey(os.Getenv("CRAWLORA_API_KEY")),
    crawlora.WithRetries(2),
    crawlora.WithRetryDelay(250*time.Millisecond),
)

result, err := client.Bing.Search(
    ctx,
    crawlora.Params{"q": "coffee shops"},
    crawlora.WithRequestTimeout(10*time.Second),
    crawlora.WithRequestHeader("x-client", "example"),
)
```

Request headers override default auth, user-agent, and content headers
case-insensitively. Retryable API responses honor positive `Retry-After`
headers, capped at 30 seconds.

## Text Responses

Response mode must be `crawlora.ResponseAuto`, `crawlora.ResponseJSON`, or
`crawlora.ResponseText`.

```go
text, err := client.YouTube.Transcript(
    ctx,
    crawlora.Params{"id": "VIDEO_ID", "format": "text"},
    crawlora.WithResponseType(crawlora.ResponseText),
)
```

## Errors

```go
var apiErr *crawlora.Error
if errors.As(err, &apiErr) {
    fmt.Println(apiErr.Status, apiErr.Code, apiErr.RawBody, apiErr.Headers)
}
```

Context cancellation and deadline errors are returned directly for
`errors.Is` checks.

## Custom Retries And Observability

```go
client := crawlora.NewClient(
    crawlora.WithRetries(3),
    crawlora.WithMaxRetryDelay(10*time.Second),
    crawlora.WithRetryableStatuses(429, 503),                // or:
    crawlora.WithRetryPredicate(func(status int, err error) bool { return status >= 500 }),
    crawlora.WithOnRetry(func(attempt int, err error, delay time.Duration) {
        log.Printf("retry %d after %v: %v", attempt, delay, err)
    }),
    crawlora.WithRequestID(true), // generate x-request-id; available as (*Error).RequestID
    crawlora.WithLogger(func(event map[string]any) { log.Printf("%v", event) }),
)
```

Classify failures with `errors.Is(err, crawlora.ErrClient | ErrServer | ErrNetwork)`.

## Pagination

```go
// page/offset (auto-detected), per-page callback; return ErrStopPagination to stop early.
_ = client.Paginate(ctx, "ebay-seller-feedback", crawlora.Params{"seller": "acme"}, func(page any) error {
    return nil
})

// per-item iteration
_ = client.PaginateItems(ctx, "ebay-seller-feedback", crawlora.Params{"seller": "acme"}, func(item any) error {
    return nil
})

// cursor/token pagination
_ = client.Paginate(ctx, "producthunt-leaderboard", nil, func(page any) error { return nil },
    crawlora.WithCursorParam("cursor"),
    crawlora.WithNextCursor(func(page any) any {
        if m, ok := page.(map[string]any); ok {
            return m["next_cursor"]
        }
        return nil
    }),
)
```

## Streaming Responses

```go
out, err := client.Bing.Search(ctx, crawlora.Params{"q": "coffee"}, crawlora.WithResponseType(crawlora.ResponseStream))
if err != nil {
    return err
}
body := out.(io.ReadCloser)
defer body.Close()
// read body incrementally
```

## Environment Variables

`CRAWLORA_API_KEY` and `CRAWLORA_BASE_URL` are used when not set explicitly
(precedence: option > env > default).

## Middleware

```go
client := crawlora.NewClient(
    crawlora.WithBeforeRequest(func(req *http.Request) error {
        req.Header.Set("x-signature", sign(req))
        return nil
    }),
    crawlora.WithAfterResponse(func(operationID string, status int, headers http.Header, body any) (any, error) {
        return body, nil // return a replacement to transform
    }),
)
```

## Idempotency And Per-Request Retries

```go
client := crawlora.NewClient(crawlora.WithIdempotencyKeys(true)) // stable key on POST/PATCH retries

// override retry policy for one call
client.Bing.Search(ctx, crawlora.Params{"q": "coffee"},
    crawlora.WithRequestRetries(5),
    crawlora.WithRequestRetryPredicate(func(status int, err error) bool { return status >= 500 }),
)
```

## Rate Limiting

```go
client := crawlora.NewClient(
    crawlora.WithRateLimit(10),     // <= 10 requests/sec
    crawlora.WithMaxConcurrency(4), // <= 4 in flight
)
```

## Ticketmaster, MLB, And Target

```go
events, _ := client.Request(ctx, "ticketmaster-search-events", crawlora.Params{"keyword": "jazz", "page": 1})
schedule, _ := client.Request(ctx, "mlb-schedule", crawlora.Params{"date": "2026-08-01"})
filters, _ := client.Request(ctx, "target-filter-options", crawlora.Params{"category_id": "5xt1a"})
```

## Optional Live Smoke Tests

```sh
CRAWLORA_API_KEY=... go run ./examples/bing-search
CRAWLORA_API_KEY=... CRAWLORA_YOUTUBE_VIDEO_ID=... go run ./examples/youtube-transcript
```

## Etsy

```go
results, _ := client.Request(ctx, "etsy-search", crawlora.Params{"q": "handmade mug"})
listing, _ := client.Request(ctx, "etsy-listing", crawlora.Params{"id": "4474501681"})
shop, _ := client.Request(ctx, "etsy-shop", crawlora.Params{"id": "gaguatelier"})
```

## Twitch And SoundCloud

```go
channel, _ := client.Request(ctx, "twitch-channel", crawlora.Params{"login": "caedrel"})
streams, _ := client.Request(ctx, "twitch-streams", crawlora.Params{"game": "league-of-legends", "limit": 20})
track, _ := client.Request(ctx, "soundcloud-track", crawlora.Params{"url": "https://soundcloud.com/artist/track-name"})
```

## News Publishers And Sports

Fetch the latest stories from a public news publisher or sports desk:

```go
news, err := client.AlCom.AlcomNews(ctx, crawlora.Params{})
sports, err := client.Sportskeeda.News(ctx, crawlora.Params{})
```

## Recipe Search in v1.53.0

Search AllRecipes through the generated client; the full endpoint contract is in [`operations.md`](operations.md).

```go
recipes, err := client.Request(ctx, "allrecipes-search", crawlora.Params{"q": "vegetarian pasta"})
```

## Racing, Golf, and Tennis in v1.53.0

The current contract includes NASCAR race schedules, PGA Tour player records, MotoGP riders, and WTA player and tournament data. See [`operations.md`](operations.md) for every operation.

```go
tracks, err := client.Request(ctx, "nascar-tracks", crawlora.Params{})
players, err := client.Request(ctx, "wta-player-search", crawlora.Params{"q": "Iga Swiatek"})
```


## Additional Platform Catalogs

Yahoo Flea catalog relation lookup:

```go
related, err := client.Request(ctx, "yahooflea-catalog-related-catalogs", crawlora.Params{"catalog_id": "catalog-id"})
```


```go
arenaClub, err := client.Request(ctx, "arenaclub-auction-wins", crawlora.Params{})
refurbished, err := client.Request(ctx, "backmarket-categories", crawlora.Params{"market": "us"})
beckett, err := client.Request(ctx, "beckett-pop-report-card", crawlora.Params{"master_item_id": 12345, "grade_value": "10"})
bunjang, err := client.Request(ctx, "bunjang-categories", crawlora.Params{})
cardTrader, err := client.Request(ctx, "cardtrader-blueprint", crawlora.Params{"id": 123, "game": "magic"})
collectr, err := client.Request(ctx, "collectr-filters", crawlora.Params{"kind": "categories"})
dlsite, err := client.Request(ctx, "dlsite-genres", crawlora.Params{"site": "maniax"})
kream, err := client.Request(ctx, "kream-brand-products", crawlora.Params{"slug": "brand-slug"})
vividSeats, err := client.Request(ctx, "vividseats-categories", crawlora.Params{"category_id": "2"})
auctions, err := client.Request(ctx, "yahooauctions-categories", crawlora.Params{})
flea, err := client.Request(ctx, "yahooflea-barter-fan-favorites", crawlora.Params{"q": "cards"})
yuyutei, err := client.Request(ctx, "yuyutei-card", crawlora.Params{"game": "ws", "set": "set-id", "card_id": "card-id"})
```

```go
crunchbase, err := client.Request(ctx, "crunchbase-filters", crawlora.Params{})
hackernews, err := client.Request(ctx, "hackernews-maxitem", crawlora.Params{})
kworb, err := client.Request(ctx, "kworb-radio", crawlora.Params{})
linkme, err := client.Request(ctx, "linkme-page", crawlora.Params{})
pillar, err := client.Request(ctx, "pillar-page", crawlora.Params{})
stan, err := client.Request(ctx, "stan-page", crawlora.Params{})
steamcharts, err := client.Request(ctx, "steamcharts-search", crawlora.Params{"q": "dota 2"})
taplink, err := client.Request(ctx, "taplink-page", crawlora.Params{})
tcdb, err := client.Request(ctx, "tcdb-card-of-the-day", crawlora.Params{})
```
