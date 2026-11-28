---
title: "Chennaipy Talk: Claude Code Hooks"
date: 2026-11-28T15:00:00+05:30
draft: false
description: "My November 2026 Chennaipy talk on using Python hooks in Claude Code to check my setup, catch secrets in prompts, and block risky commands."
tags: ["python", "chennaipy", "claude-code", "hooks"]
featureimage: "/images/talks/chennaipy-claude-hooks/title-slide.jpeg"
images: ["/images/talks/chennaipy-claude-hooks/title-slide.jpeg"]
---

I pasted a made-up API key into Claude Code in front of a room full of Python developers. A little Python script caught it and blocked the prompt before it went through.

That was one of three live demos in my Claude Code Hooks talk at the November 2026 Chennaipy meetup at IMSc, Chennai. I wanted to show what happens when a check runs automatically at the point where it matters.

<!--more-->

## The three hooks I demoed

- **`SessionStart`** runs when I open Claude Code. It checks for `uv` and `ruff` and warns me if I’m on `main`.
- **`UserPromptSubmit`** runs when I press Enter. It checks the prompt before Claude Code sends it.
- **`PreToolUse`** runs before Claude Code calls a tool. My demo hook watches shell commands and explains why it blocks one that uses `sudo`.

<div style="margin: 32px 0; text-align: center;">
  <img src="/images/talks/chennaipy-claude-hooks/hook-runtime.webp" alt="Arockiaraj Rayappan presents a diagram showing where SessionStart, UserPromptSubmit, and PreToolUse run in a Claude Code session" style="max-width: 100%; height: auto; border-radius: 10px; border: 2px solid #c8c8c8; box-shadow: 0 8px 32px rgba(0,0,0,0.18);" loading="lazy" decoding="async" />
  <p class="img-caption">Walking through when the three hooks run in a Claude Code session</p>
</div>

## A closer look at the API key block

I pasted a made-up value shaped like an AWS access key ID into a prompt and pressed Enter. Here’s what happened between pressing Enter and seeing the warning.

- **Read the prompt.** Claude Code runs the Python script configured under `UserPromptSubmit` and sends it a JSON object on standard input. The script reads the `prompt` field.
- **Look for the pattern.** The rule looks for `AKIA` followed by 16 uppercase letters or digits. It checks the shape of the value, so a made-up key can trigger the same rule.
- **Return the decision.** If there’s a match, the script writes a masked warning to standard error and exits with code 2. Claude Code blocks the prompt. Otherwise the script exits with code 0, and this check lets the prompt through.

### Configure the hook

The demo repo registers the script in `.claude/settings.json`. When I submit a prompt, the `UserPromptSubmit` entry tells Claude Code to run `prompt_guard.py`. The `CLAUDE_PROJECT_DIR` variable points to the project folder.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR\"/hooks/prompt_guard.py",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

### Check the prompt in Python

Here’s the `main()` function pared down to the single rule I demonstrated. The script imports `json`, `re`, and `sys` and calls it with `sys.exit(main())` so the return value becomes the process exit code.

```python
def main() -> int:
    prompt = json.load(sys.stdin)["prompt"]
    match = re.search(r"AKIA[0-9A-Z]{16}", prompt)

    if match:
        print(
            "Blocked: possible AWS access key ID (AKIA****).",
            file=sys.stderr,
        )
        return 2

    return 0
```

The warning from this shorter version looks like this.

```text
Blocked: possible AWS access key ID (AKIA****).
```

The same check lets an ordinary prompt like “What files are in this folder?” through. The regex catches the format I showed on stage. Other key formats need their own rules.

## Links

- **Slides** · [Download the Claude Code Hooks PDF](/files/2026-11-claude-hooks.pdf)
- **Demo code** · [Claude Code Hooks demo on GitHub](https://github.com/arockiaraj1994/claude-hooks-demo)
- **Project configuration** · [View all three hook registrations](https://github.com/arockiaraj1994/claude-hooks-demo/blob/main/.claude/settings.json)
- **Full script** · [View the Python prompt guard](https://github.com/arockiaraj1994/claude-hooks-demo/blob/main/hooks/prompt_guard.py)
- **Demo walkthrough** · [Reproduce the three demos](https://github.com/arockiaraj1994/claude-hooks-demo/blob/main/DEMO.md)
- **Reference** · [Claude Code hooks documentation](https://code.claude.com/docs/en/hooks)
