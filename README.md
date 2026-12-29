# a-song-a-day

Serverless Python bot that posts one unposted track per day from a Spotify playlist to Twitter/X, scheduled on [Modal](https://modal.com/).

## How It Works

1. Runs daily via `modal.Cron("15 12 * * *")` in `post_song.py`.
2. Refreshes the Twitter OAuth 2.0 token and persists the rotated token back to Modal Secrets.
3. Fetches tracks from the configured Spotify playlist (`fetch_songs.py`), compares them against previously posted tweets, and publishes the next unposted track as:

```text
a song a day, day <N>
<Track Name> - <Artists>
<Spotify URL>
```

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Generate an initial Twitter OAuth 2.0 token locally with `gen_twitter_token.py` (requires `twitter_secrets.json` with `client_id` and `client_secret`).
3. Create two Modal secrets:
   - `a-song-a-day-secrets`: `TWITTER_CLIENT_ID`, `TWITTER_CLIENT_SECRET`, `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`
   - `twitter-token`: `TWITTER_TOKEN` (serialized token from step 2)
4. Update `TWITTER_USER_ID`, `playlist_id`, and `epoch_first_tweet` in `post_song.py`, then deploy or run:
   ```bash
   modal deploy post_song.py   # schedule daily cron
   python post_song.py         # run once
   ```

## Files

- `post_song.py` — Modal cron job, Twitter OAuth 2.0 refresh, tweet history check, and posting.
- `fetch_songs.py` — Spotify client-credentials auth and playlist track extraction.
- `gen_twitter_token.py` — Local Flask helper for initial Twitter OAuth 2.0 PKCE authorization.
