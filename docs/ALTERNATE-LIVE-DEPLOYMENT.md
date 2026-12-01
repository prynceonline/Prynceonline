# MEDIA ACTIVE GHANA — alternate live deployment

Date: 2026-12-01

## Live public homepage
https://mftbsztcfxydadcyedup.supabase.co/functions/v1/media-homepage

The premium homepage from `prynceonline/Prynceonline/index.html` is served by the public Supabase Edge Function `media-homepage`.

- Function status: ACTIVE
- Function version: 1
- JWT verification: disabled intentionally for public read-only homepage access
- Response: verified by an external browser fetch
- Page title: MEDIA ACTIVE GHANA — Ghana in focus
- Metadata and key sections verified: newsroom, television, radio, studio/cinema.

## Why this route
GitHub Pages deployment is blocked because the GitHub integration lacks repository Pages administration permission. Rather than attempting to bypass GitHub permissions, this supported Supabase hosting route publishes the same homepage using the project's already-connected infrastructure.

## Limitations
This deployment publishes the homepage only. News articles are not fabricated; TV/radio cards are official destination links and are not falsely described as embedded live streams. The GitHub Pages URL remains separate and should not be reported as deployed until its own deployment succeeds.
