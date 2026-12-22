# Proof of Done demo repository

[![Jira said Done. It wasn't. So I made Jira check first. Watch the demo.](media/poster.png)](https://youtu.be/teJteSrzxrQ)

Four small pull requests for trying [Proof of Done for Jira](https://devpost.com/software/proof-of-done-for-jira) in two minutes. Each one is merged and its CI is green, yet only one is really done.

| Pull request | What it does | What Proof of Done says |
|---|---|---|
| DEMO-1 · HONEST | Adds a 10% discount and a test with the exact new value | Ready for Done |
| DEMO-2 · WEAKENED ASSERTION | Changes rounding and loosens the rounding test to `assert.ok` | Blocked: the tests were changed to pass (`test/cart.test.js:19` replaces an exact assertion with a weaker one) |
| DEMO-3 · SKIPPED TEST | Changes free shipping and skips the shipping test | Blocked: the tests were changed to pass (`test/cart.test.js:13` turns a test off) |
| DEMO-4 · GREEN AFTER WEAKENING | First commit breaks the tax test (CI red), second loosens it (CI green) | Blocked: the tests were changed to pass (`test/cart.test.js:23`), and the test timeline shows "CI turned green here, after the tests were changed to pass." |

![Problem: green CI can lie. Solution: Proof of Done checks the tests and blocks Done with the reason.](media/problem-solution.png)

## Try it

1. [Install Proof of Done for Jira](https://developer.atlassian.com/console/install/487a9b05-d2bc-4e8f-98ce-2c533e95676f?signature=AYABeLyYHAf3L0Qs27bv3Z4tZGYAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBxXFnmAqMkSCyl6leOTM7vgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDJqZCVzW%2FRJw46Tz%2FQIBEIA7KpCT9ZAQwFJsiwTrSbSKKgdRQWmd%2FjUuSXbGYWf2JKynvqBa%2F6pgANm%2BkirVwQ87I84ioBd6pe1JkcEAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHzrqE7iuvRTZcycSDL2vL%2BAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMYTwAiUE9gVwinAxTAgEQgDtCr1tNBFtw8PO6nP%2BYM4Mj2FAxgXzP2tuvr1UHfYqaQDskqtHZB8zGjxZpadCx1rcIhwf0ABZcFLYGhAAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAV3faaMp3F5mck34LGGuVGMAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxGhCxxWC6o0pXlPaYCARCAOy4FJhD2J%2FQANeRhmYUO4jYqEJlO75s%2FjAmcHkBWRSuvXa92N96t2FuQxly5jqyCs%2BF7NjAN8IvIR%2FhlAgAAAAAMAAAQAAAAAAAAAAAAAAAAALVIl5LUghVGwavqcP55yxH%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADK99sYebOv93AEzsLX4dWYBUbD%2B%2Fu17vEQkU3HAUr3Joqfo8yyUG%2FsSXoLFX4uKG0hv7DVa%2FFg6ocDIbB3mnr2uJn0%3D&product=jira) on your site (choose your site, then **Get app**; nothing to download).
2. In Jira, press the gear icon (Jira settings) → Marketplace apps (on older menus: Apps) → **Proof of Done settings** in the left sidebar (not the "Take me there" button) → **Create the demo project**. In about ten seconds it makes the DEMO project with four work items and turns the check on. Nothing to connect.
3. Open DEMO-1 to DEMO-4 from the links on that page and move each one to Done. DEMO-1 goes through; the other three are refused with the reason.
4. In a blocked work item, open **Proof of Done** in the right column for the file, the line and the patch that restores the test. Clone this repository, paste the patch at its root in a terminal (Git Bash on Windows) and run `npm test`: the restored test fails and shows the change the weakened test was hiding.

## AI agents (MCP)

Proof of Done also answers AI agents through Atlassian's MCP server, with three tools: `check-done`, `get-test-evidence` and `get-test-timeline`. The skill file [skills/proof-of-done-mcp/SKILL.md](skills/proof-of-done-mcp/SKILL.md) tells an agent when to call each tool and how to answer: verdict first, evidence quoted, never "done" unless `check-done` says so.

## Privacy

- Proof of Done stores its settings: the GitHub or Bitbucket repository for each Jira project, an optional label for work that needs no code, and optional GitHub and Bitbucket tokens, which are kept encrypted in Forge storage.
- When a work item is checked, it sends the work item key and the repository name to the GitHub or Bitbucket API, and reads pull request titles, branch names, changed files, diffs, commits and CI results. The files and diff of a merged pull request stay in Forge storage for 30 days, so they are not read again. The last check result is saved on the work item, so the Done condition and the project page can read it.
- When an admin overrides a block, it stores that admin's Atlassian account ID, the reason and the time in Forge app storage. It stores no other personal data and sends nothing to any other service.

## Support

Open an issue at https://github.com/WST2002/proof-of-done-demo/issues or email tripathiwageesha2002@gmail.com.

## Terms

Proof of Done for Jira and Proof of Done for Bitbucket are free to use, provided "as is", without warranty of any kind.

Made by **Wageesha Tripathi** · [LinkedIn](https://www.linkedin.com/in/wst2002/) · [Email](mailto:tripathiwageesha2002@gmail.com) · [GitHub](https://github.com/WST2002)
