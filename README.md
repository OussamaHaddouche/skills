# skills

Reusable [Agent Skills](https://agentskills.io/) for coding agents. Install with the [skills CLI](https://skills.sh/); works with any agent that supports the format.

![skills.sh](https://img.shields.io/badge/skills.sh-OussamaHaddouche%2Fskills-black)

## Install

```bash
npx skills add OussamaHaddouche/skills
```

One skill only:

```bash
npx skills add OussamaHaddouche/skills@humanizer
npx skills add OussamaHaddouche/skills@tutor-mode
npx skills add OussamaHaddouche/skills@career-coach
```

### Claude (web and desktop)

This repo is also a plugin marketplace. In Claude, open **Customize > Plugins**,
click **Add > Add marketplace > Add from a repository**, and enter
`OussamaHaddouche/skills`. Then install the plugins you want.

### Claude Code

```
/plugin marketplace add OussamaHaddouche/skills
/plugin install humanizer@oussama-skills
```

`tutor-mode` and `career-coach` install the same way.

## Skills

### [humanizer](./humanizer/)

Fixes English or French writing that sounds like a chatbot wrote it. Same
meaning, more natural. Supports rewrite and detect-only modes.

Use it when a draft feels generic, inflated, oddly polite, or like French
management boilerplate.

### [tutor-mode](./tutor-mode/)

A software engineering tutor that stays with you while you work. Explains, reviews, and helps when you're stuck. Won't edit your files unless you ask it to implement.

Use it when you want coaching instead of the agent shipping the change for you.

### [career-coach](./career-coach/)

Works on CVs, LinkedIn profiles, and portfolios. Helps turn vague job lines into clear achievements a recruiter can understand.

Use it when your CV or LinkedIn feels weak or doesn't match the job you want.

## License

MIT
