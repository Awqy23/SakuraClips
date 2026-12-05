# SakuraClips — Winter Edition

A mobile-first English gaming clip community. Animated snow, Christmas landscape and a monthly podium (2, 1, 3).

## Preview
Serve this repository root as static files. On GitHub Pages, publish main / root. No build step. A private repository needs a compatible GitHub plan to use Pages; alternatively deploy later on another host. The site is in preview mode until a database is configured.

## Backend (not provisioned)
Use a dedicated Supabase project. Review setup.sql, enable email/password auth, turn off email confirmation for the synthetic username mapping, and execute the schema. Set the public URL and publishable key in config.js. NEVER place service_role/secret keys in the repository. Registration uses a synthetic address internally, with no email collected; users cannot recover passwords by email. Before launching, test auth and RLS, configure abuse protection (including CAPTCHA integration if enabled), storage quotas/rate limits against direct uploads, monitoring, reporting/moderation, and a privacy notice and contact for removals. Test the Medal embed with real clips; the original link is always available. File uploads support MP4 and WebM, max 50 MB. SQL currently limits published clips to 15 per user per 24 hours; this is not a complete storage-abuse control.

## Updates
Update the files on main. Once GitHub Pages or another Git-based hosting service is configured, commits trigger new deployments. No need for a manual ZIP upload.

## Status
Frontend and database integration source committed. Live database and hosting activation are separate steps. No demo clips or creators are represented as real users.
