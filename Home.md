rsslay it's a **relay that creates virtual nostr profiles for each RSS feed submitted**.

Checkout the **working relay: `wss://rsslay.nostr.moe`**.

Frontend available in **[rsslay.nostr.moe](https://rsslay.nostr.moe).**


# What is rsslay?
- A Nostr relay implementation based on [relayer](https://github.com/fiatjaf/relayer/) by [fiatjaf](https://fiatjaf.com).
- Doesn't accept any events, only emits them.
- Does so by manually reading and parsing RSS feeds.

# What is **not** rsslay
- A relay where you can publish events with any client (you can only read).

# Features
- Advanced parsing of RSS feeds to Nostr profiles (with improved parsing for [Nitter](https://nitter.net/about) feeds and different encodings).
- **Not recommended:** Propagation of events from RSS feeds to other relays of confidence (used as *mirror relays* to attempt to make the events and the profile more reachable). May not be needed in a near future 😃
- Scalable solution with LiteFS and SQLite.
- Automatic [NIP-05](https://github.com/nostr-protocol/nips/blob/master/05.md) registrations for all created profiles (based on the current domain and using the feed URL).
- Containerized app.
- Quick deploy to [Railway](https://railway.app/) and [Fly.io](https://fly.io/).
- API to programmatically create and retrieve feed profiles.
- Checking for opened connections and updating them with newer entries.
- Nice UI made with [Bulma CSS](https://bulma.io/) and using [Font Awesome icons](https://fontawesome.com/).
- Caching (in-memory with [BigCache](https://github.com/allegro/bigcache) or with [Redis](https://redis.io/)) enabled by default to improve performance.
- [Prometheus](https://prometheus.io/) instrumenting with metrics exposed on `/metrics` path.
