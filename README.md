# thread-convos

A Claude Code mod for asking follow-up questions about one part of a long answer without losing your place.

Select text in one of Claude's answers and type `/ask`. A Slack-style thread opens in a panel on the right, with its own reply box and trackpad scrolling. Close it (or press ▁) and it collapses to a line under the message, `╰──▸ <your selection> · N questions`; click the line to reopen it.

The reply box has the keyboard when the thread opens. While a thread is open, Tab moves between the main prompt and the thread; from the main prompt, only while it is empty. Each thread has a number (`╰──▸ #2 …`): alt+2 opens thread 2, and pressing it again collapses it. alt+← and alt+→ show the thread before or after the one shown, while the box you are in is empty (with text in it they move by word, as before). On macOS, alt is the Option key, sent as Alt: WezTerm does this for the left Option key by default; Ghostty does for US layouts (else set `macos-option-as-alt = left`); iTerm2 needs Profiles → Keys → Left Option key: Esc+, and Terminal.app "Use Option as Meta key".

- Type `/ask <question>` to ask straight away, e.g. `/ask why is this O(n log n)?`. After its first question a thread titles itself (a few words, like Claude Code's session titles); until then it is labelled with the selection.
- Answers come from a side call that sees the whole conversation but adds nothing to the main chat. Your questions are drawn on a grey bar and the answers as Claude's replies are: Markdown, code blocks with syntax colours, inline code. The pane scrolls to each new answer.
- Each thread is saved to `~/.claude/threads/<session id>/`. When you collapse a thread, or the main chat moves 10 prompts past it, the thread is compacted to a one-paragraph summary, and that summary is added to the main chat, once. It shrinks again at 20 prompts (two sentences) and 40 (one line). Each earlier version is kept in `archive/`, which the main chat never reads. Opening or asking in a thread restarts its count, and it continues from whatever summary is left.
- ⑂ fork continues the thread as a full conversation: it uses Claude Code's built-in `/branch` if your version has one, otherwise it opens a new iTerm tab with `claude --resume … --fork-session` (iTerm only).

Needs Claude Code's fullscreen layout (`/config`), because `/ask` reads your mouse selection. Summaries use the `haiku` model.

## First use

1. Turn on the fullscreen layout: run `/config` and switch it on. `/ask` can only read your mouse selection there.
2. Ask Claude something that gets a long answer.
3. Select a few words of the answer with your mouse, then type `/ask`. The thread opens on the right.
4. Type your question in the panel's reply box. Ask follow-ups as long as you like.
5. Press ▁ or close the panel when you're done. The thread folds into a line under the message; click it to reopen.

If `/ask` replies "Select text in the chat first (fullscreen layout only)", either nothing was selected or the fullscreen layout is off. Sessions that were already open when you installed need `/reload-plugins` before `/ask` appears.

## Install

At the prompt of a terminal session:

```
/plugin install thread-convos --marketplace samarth-clone/thread-convos
```

From a shell:

```
claude plugin install thread-convos --marketplace samarth-clone/thread-convos
```

In the desktop app, where `/plugin` does not run: click + next to the prompt box, then Plugins, Add marketplace with `samarth-clone/thread-convos`, then Add plugin.
