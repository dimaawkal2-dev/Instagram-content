# Instagram skills for normal Claude chat

13 skills from [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)
(MIT license, see `LICENSE-instagram-agent-skill.txt`), one ZIP per skill, unchanged.

## Upload

1. Download the ZIPs you want (each file, then **Download**).
2. In claude.ai: **Settings → Capabilities → Skills → Upload skill**, one ZIP at a time.
   (Code execution must be on in Capabilities for skills to run.)
3. Turn the skill on. In a chat, ask normally: "write a reel about bedtime battles".

## Start with these

| ZIP | Use it for |
|---|---|
| `ig-reel.zip` | Reel scripts: scored hooks, script, on-screen text, timing |
| `ig-caption.zip` | Captions and hashtags |
| `ig-carousel.zip` | Carousel slides |
| `ig-plan.zip` | Weekly posting plan |
| `ig-story.zip` | Story sequences |

The rest: `ig-audit`, `ig-comment`, `ig-dm`, `ig-human`, `ig-profile`, `ig-reply`,
`ig-repurpose`, `ig-viral`.

## Your voice profile

The skills look for `~/.claude/instagram/voice.md`, which does not exist in normal
chat. Instead, create a **Project** in claude.ai, add `voice.md` from this repo to
its project knowledge, and chat inside that Project.

## Known limits

- The bundled scoring scripts (`hookscore.py`, `beats.py`, `detect.py`,
  `humanize.py`) only count English words. On Arabic text their scores are not
  reliable, and `humanize.py` removes right-to-left marks that Arabic needs.
- `ig-viral` needs web access to find Reels.
- The skills write drafts only. Nothing is posted.
