# Posting patch notes (for the maintainer)

Each time a version is **released** on Twitch:

1. In `CHANGELOG.md`, change that version's status line to `*Released*` and commit.
2. On GitHub: **Releases → Draft a new release**
   - Tag: `v0.0.3` (create new tag on publish)
   - Title: `v0.0.3 – Premium Studio`
   - Description: copy that version's section from `CHANGELOG.md`.
   - Publish. People who "Watch → Custom → Releases" the repo get notified.
3. If the panel or Settings look changed, replace the pictures in `docs/images` (same file names) so the README shows the new look.
4. Optional: post the same text in your Discord / Twitch chat / socials with a link to the release.

When starting work on the next version, add a new section at the top of `CHANGELOG.md` with `*Status: in development*`.

Never put secrets, keys, emails or real names in the repo – it is public.
