# YouTube Agent Skills

Project-local installation of [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill), licensed under MIT.

Eleven skills are installed in `.claude/skills/` for use with Claude Code:
`/yt-script`, `/yt-package`, `/yt-edit`, `/yt-comment`, `/yt-plan`, `/yt-viral`, `/yt-retention`, `/yt-shorts`, `/yt-seo`, `/yt-chapters`, and `/yt-audit`.

The Python helper scripts use Python 3 and the standard library. From this repository root, for example:

```powershell
python .claude/skills/yt-script/hookscore.py --hook "Your opening line"
python .claude/skills/yt-package/title.py --title "Video title" --thumb "Thumbnail text"
python .claude/skills/yt-chapters/chapters.py transcript.srt
```

Copy `templates/voice.md` to `~/.claude/youtube/voice.md` and fill it in to personalize writing.

**Important:** These are YouTube planning, writing, and analysis skills. They do not create cartoon animation, generate voiceovers, render videos, or publish to YouTube. They do not run as a website. The previous Script2Toon website and GitHub Pages workflow were replaced at your request.

Nothing is published automatically. Review outputs and upload them yourself.

See [LICENSE](LICENSE). Original project: https://github.com/Jakeschincariol/youtube-agent-skill
