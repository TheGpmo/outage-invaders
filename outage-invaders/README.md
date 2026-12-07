# Outage Invaders

> Fight back against outage-based boredom.

A tiny Space-Invaders-style browser game. Instead of aliens, you're shooting down the services whose outages keep blocking your sprint — with Matrix-style code streams.

**▶ Play:** `https://<your-github-user>.github.io/outage-invaders/`
**…or** download `index.html` and double-click it. No install, no internet needed.

## Controls

| Action | Keys / mouse |
|---|---|
| Move | ← → or A / D, or move the mouse |
| Fire | Space or click (hold to keep firing) |
| Pause | P |
| Start / restart | Enter or click |

## The enemies

- **The usual suspects:** GitHub, Claude, Snyk, Website, O365, Teams, Slack, Jira, Confluence, Tempo. Each one tells you how it failed when you take it down.
- **Scope Creep:** shows up mid-wave, grows the longer you ignore it, and makes everything come down faster. Bonus points for descoping it.
- **AWS Outage:** the boss, every third wave. Bring it down and us-east-1 is restored… until next time.

- **???:** there's a hidden boss. Nobody puts it on the calendar. It just… shows up.

You get 3 lives. Your high score is saved in your own browser.

## Hosting it on GitHub Pages

1. Push this repo to GitHub (public).
2. Repo **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the game is live at `https://<your-github-user>.github.io/<repo-name>/`.

## Running the tests

The game rules are tested in the browser. From this folder:

```bash
python3 -m http.server 8765
```

Then open <http://localhost:8765/tests/logic.test.html> — it should end with `SUMMARY: 22/22 passed`.

## Disclaimer

A fan joke made by a team that has spent too long watching status pages. Not affiliated with or endorsed by any company or product named here. All icons are original drawings, not official logos; the names are used only to identify what's being joked about.
