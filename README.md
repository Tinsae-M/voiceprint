# voiceprint

A [Claude Code](https://claude.com/claude-code) skill that learns how someone writes on LinkedIn, then checks new drafts against it.

![voiceprint turns past posts into a voice guide and checks new drafts line by line](assets/banner.png)

Give it someone's past posts and it will:

1. **Read every post:** how they open, how long their paragraphs run, the words they keep coming back to, how they use emoji and how they end.
2. **Write a voice guide:** each pattern backed by real quotes and counts, plus a list of habits that don't appear in their writing at all.
3. **Check any new draft:** flags each line that doesn't sound like them, says why, and suggests a rewrite in their own patterns without changing what they meant.

No guessing. Every pattern in the guide quotes the posts it came from.

## Why this exists

If you write for founders, or for yourself, you know the problem. A draft can be correct and still sound like nobody. You read it and think "that's not how they'd say it", but it's hard to say why.

I've written LinkedIn content for executives for years, and the fix is always the same: study their past posts until you can hear them. This skill does that study, writes down what it finds, and uses it as a checklist for every new draft.

## See it work

The [`examples`](examples) folder runs voiceprint on 15 of my own LinkedIn posts:

- [`posts.md`](examples/posts.md): the input
- [`voice-guide.md`](examples/voice-guide.md): the voice guide it produced
- [`draft-check.md`](examples/draft-check.md): a generic "Excited to announce" draft, checked line by line against my voice

## Requirements

- [Claude Code](https://claude.com/claude-code)
- A Claude account with access to Claude Code, which may need a paid plan. The skill itself is free under the MIT licence.
- At least 8 posts by the same person, pasted in or saved in a file

## Install

```bash
git clone https://github.com/Tinsae-M/voiceprint.git ~/.claude/skills/voiceprint
```

Already installed? Get the latest version with:

```bash
cd ~/.claude/skills/voiceprint && git pull
```

That's it. Restart Claude Code and `/voiceprint` is available as a slash command.

## Usage

In Claude Code:

```
/voiceprint
```

Then choose what you want:

- **Build a voice guide:** paste the posts or give the path to a file. It saves `voice-guide.md` in your folder and shows the 3 strongest patterns.
- **Check a draft:** paste the draft and point to a saved voice guide. You get a table of the lines to fix and a one line verdict.

## Not using Claude Code?

Copy [`prompt.md`](prompt.md) into Claude, ChatGPT or any assistant, paste your posts underneath, and you'll get the same voice guide.

## How it decides

**Evidence only.** A pattern makes the guide only if it shows up in at least 2 posts, with the exact words quoted. Something that appears once goes under Notes.

**Counts over opinions.** Where it can, it counts: how many posts open with a question, how many end with hashtags, how many use emoji.

**"Not seen", never "never".** The guide describes the sample you gave it, so it says what's missing from the posts, not what the person would never do.

**Meaning stays put.** Draft checks change how a line is said, never what it says.

Only use it on your own writing, or on writing you have permission to use, such as a client you write for.

## Repo structure

```
voiceprint/
├── SKILL.md              # the skill prompt Claude Code reads
├── prompt.md             # the same instructions for any assistant
├── templates/
│   └── voice-guide.md    # the sections every voice guide fills in
├── examples/
│   ├── posts.md          # sample input: 15 of my posts
│   ├── voice-guide.md    # sample output
│   └── draft-check.md    # sample draft check
└── README.md
```

## License

MIT. See [LICENSE](LICENSE).

Built by [Tinsae M.](https://github.com/Tinsae-M), Growth and Marketing Operations.
