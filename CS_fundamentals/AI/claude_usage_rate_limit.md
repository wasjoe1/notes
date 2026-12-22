# Claude usage & rate limits (subscription plan: Pro)

## 5 hours rolling window
- window begins when 1st message after the prev window expires (lets say this is 5pm => expiry is at 10pm then)
- at 10pm, this window resets to 0%
- if 100% is hit b4 10pm, usage is blocked

## 7 day weekly cap
- resets weekly on a fixed day & time (mine;s every mon 6am SGT); doesnt matter whether claude was used or not

## Additionaly notes
- "Current session 10%" bar => means usage across all platforms (chrome, claude code cli, etc.)
- usage measured in tokens

# herdr
Read ~/.config/herdr-app/AGENTS.md, then tell me what you can change in Herdr.
