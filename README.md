<div align="center">

# ◆ Wall of Followers ◆

**A Twitch panel that shows every follower, ranked from #1 – and keeps long-time followers' ranks safe.**

[**Install on Twitch**](https://dashboard.twitch.tv/extensions/2z59ufwfeho545sd9whx64uj2fpp5g) · [What's new](CHANGELOG.md) · [Report a bug](../../issues/new?template=bug_report.yml) · [Suggest a feature](../../issues/new?template=feature_request.yml) · [Privacy](https://follower-wall.necro-leviathan.workers.dev/privacy)

<img src="docs/images/themes.png" alt="The panel in its three themes: Abyss, Frost and Neon" width="760">

</div>

---

## What it does

- **Every follower, in order.** From your very first follower to the newest, with profile pictures and the date each one followed.
- **Ranks are protected.** If Twitch removes a follow by mistake, that person keeps their place. Followers of 30+ days keep their number for good.
- **Viewers can find themselves.** They can search by name or by `#rank`, or press **Me** to jump straight to their own row.
- **First followers and Newest.** Two tabs, and you choose which one the panel opens on.
- **Three free themes.** Abyss, Frost and Neon – plus five more with Premium.
- **No setup work.** Install it, click **Connect with Twitch**, and you're done. New followers show up within about 3 hours.

<div align="center"><img src="docs/images/me-and-search.png" alt="Search by name, press Me to jump to your own row, or switch to the Newest tab" width="760"></div>

## Set it up (2 minutes)

1. Open the [extension page](https://dashboard.twitch.tv/extensions/2z59ufwfeho545sd9whx64uj2fpp5g) and click **Install**.
2. Go to **Creator Dashboard → Extensions → My Extensions**, find **Wall of Followers**, and click the **gear icon (Settings)**.
3. Click **Connect with Twitch** and approve *"View your channel's follower list"*.
4. Click **Activate → Panel**. The wall appears on your channel's **About** page within a minute.

## Premium

Premium is optional. **The free wall keeps working exactly as it is.**

| | Free | Premium |
|---|:-:|:-:|
| Every follower, ranked, with rank protection | ✓ | ✓ |
| Search, **Me**, First/Newest tabs | ✓ | ✓ |
| Themes | 3 | 8 |
| **Studio**: your own title, subtitle, tab names and labels | | ✓ |
| Studio: fonts (9) and every colour, with live preview | | ✓ |
| Studio: row size, corners, show/hide pictures, dates, count, badges | | ✓ |
| Your own rank rules (lock age 7–180 days, grace 1–30 days) | | ✓ |
| Download your followers as a CSV file | | ✓ |

<div align="center">
<img src="docs/images/premium-themes.png" alt="The five premium themes: Sakura, Emerald, Inferno, Royal and Mono" width="900">
<br><br>
<img src="docs/images/studio.png" alt="Studio in Settings: change text, fonts and colours with a live preview" width="560">
</div>

**How to get it:** subscribe to [Necro_Leviathan on Twitch](https://www.twitch.tv/subs/necro_leviathan) – any tier, Prime or a gifted sub all count. Then open the extension's Settings and press **Check again**.

- **7-day free trial** the first time you open the new Settings page.
- **Cancel any time.** Premium stays on until the end of the month you paid for, plus 3 extra days. Your design is saved, so it comes back if you subscribe again.
- Your subscription supports the server that keeps every wall running.

## How rank protection works

| What happens | Result |
|---|---|
| Someone new follows | They get the next number |
| Someone disappears from Twitch's list | They're kept and shown normally for **7 days** |
| They come back within 7 days | Same number, same original date |
| Still gone after 7 days, followed **30+ days** | Number kept for good, shown as **"former follower"**. If they follow again, they get it back |
| Still gone after 7 days, followed **under 30 days** | Removed; everyone below moves up one |
| Many disappear at once | Treated as a possible Twitch problem and **held** until you choose in Settings |

<details>
<summary><b>The Settings page</b> (click to see)</summary>
<br>
<img src="docs/images/settings.png" alt="Settings: connection, theme, status, fix tools, recent activity" width="520">
</details>

## FAQ

<details><summary><b>My wall isn't updating.</b></summary>

New followers are picked up about every 3 hours. The full list (which notices unfollows) is checked whenever the numbers don't add up, and at least once a day. To update right now, open Settings and click **Sync now** (once every 10 minutes).
</details>

<details><summary><b>It says "Large channel support is coming soon".</b></summary>

Very large channels are being enabled step by step. Your wall will start on its own – you don't need to reconnect or do anything.
</details>

<details><summary><b>It says the Twitch login expired.</b></summary>

Open Settings and click **Reconnect**. This happens if you change your Twitch password or remove the extension's access. Your wall and protected ranks are kept.
</details>

<details><summary><b>A viewer doesn't want to be shown.</b></summary>

Settings → **Fix one follower** → type their name → **Hide name**. They keep their place but show as "Hidden follower". **Remove from wall** takes them off completely.
</details>

<details><summary><b>Someone lost their follow before I installed this.</b></summary>

Settings → **Add a past follower** → their name and the date they originally followed.
</details>

<details><summary><b>"Mass removal detected" – what do I do?</b></summary>

A lot of people disappeared in one check, which is usually a Twitch-side problem. Choose **Keep all their ranks** if it looks like a glitch, or **Treat as normal unfollows** if they really left.
</details>

<details><summary><b>I subscribed but Premium didn't turn on.</b></summary>

Open Settings and press **I subscribed – check again**. Make sure you subscribed with the **same Twitch account** as the channel that has the panel. If it still doesn't unlock after a few minutes, [open a bug report](../../issues/new?template=bug_report.yml) with your channel name (no other personal info).
</details>

<details><summary><b>My Premium design disappeared.</b></summary>

Your subscription or trial ended, so the panel went back to the free look. The design is still saved – it comes back as soon as Premium is active again.
</details>

<details><summary><b>Does the extension update by itself?</b></summary>

Yes. When a new version is released on Twitch, every channel gets it automatically. Your settings and ranks are kept. See [What's new](CHANGELOG.md).
</details>

<details><summary><b>How do I delete everything?</b></summary>

Settings → **Disconnect and delete data**. This removes the Twitch connection and permanently deletes your channel's wall. Uninstalling alone does not delete the data.
</details>

<details><summary><b>I'm a viewer – how do I get my name removed?</b></summary>

Ask the streamer: they can hide or remove you from their Settings in a few seconds.
</details>

## Need help?

- **Bug or something broken?** [Open a bug report](../../issues/new?template=bug_report.yml).
- **Idea for a new feature?** [Suggest it](../../issues/new?template=feature_request.yml), and give a 👍 to ideas you like.
- **Anything private** (for example, about your account): email **cosmicryzendragon@gmail.com**.

> ⚠️ Issues are **public**. Never post passwords, tokens, emails or other personal information in them.

## Privacy

Wall of Followers stores only what it needs: followers' names, profile pictures and follow dates for channels that connect. There are no ads, no tracking, and nothing is sold. Read the full [privacy notice](https://follower-wall.necro-leviathan.workers.dev/privacy).

---

<div align="center"><sub>Made by <a href="https://www.twitch.tv/necro_leviathan">Necro_Leviathan</a>. This repository is for support and feedback; the extension's source code is not public.</sub></div>
