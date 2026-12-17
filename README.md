# Horizon

One band above the Claude Code prompt that combines three mods. The look is Ribbon's: a warm dark strip and a WARM/COLD chip, in compact text on the desktop. The figures are Token Weather Usage's. The prompt-cache guard and keepwarm come from Cache Tax. It also adds a handoff note, written while the cache is still cheap to read. The terminal and the desktop app get the same features.

![Horizon in the desktop app, card open](assets/horizon-desktop-open.png)

![Horizon in the terminal, folded](assets/horizon-terminal-folded.png)

In the terminal, one row:

```
☀ 129k 13% ▂▅▃█ ▲+8k   5H ━━━━╍╍╍─── 72% · 2h30 ⚠ out in 58m   7D ━━━╍╍───── 41% · 3d0h → 72% at reset   [ WARM ] 42m left · next $0.05 ♨ 5h12   ≈$41.07 (+$0.58 · +1.5pt 5h)   ⚙ 2 running · 7   [ Show ]
```

## Install

In Claude Code (terminal or desktop app):

```
/plugin install horizon --marketplace iLikeToLie/Horizon
```

Answer `y` to add the marketplace, pick the **user** scope, then start a new session (or run `/reload-plugins`). Needs a Claude Code version with mods (2.1.287 or later). Uninstall Ribbon, Token Weather Usage or Cache Tax first if you have them.

## What the band shows

- **Context:** the tokens in context, with a weather icon for how full the window is (☀ ☁ ☂ ☇ ↯). Then the share of the window, one bar per recent prompt, and the last prompt's change.
- **5H / 7D:** Token Weather Usage's bar. It is solid up to the share **used**; the gap to the time elapsed is dashed, in the bar's color when you are using faster than time passes and grey when you have margin. Green means behind the clock, amber ahead of it, red well ahead (15 points) or past 90% used. Then the time to reset, and where the pace so far ends up: `→ 72% at reset`, or `⚠ out in 58m` / `⚠ out Sun night` when it would run out before the reset.
- **Cache:** `WARM` with the time left and what the next message costs. Under 10 minutes it turns yellow and shows what is at stake. `COLD` appears once the 1-hour warm period is over, with how long you have been idle and the price of rewriting the cache. `♨` shows a keepwarm window: green while the pings left in it cost less than one cold rewrite, amber `♨≥` once they cost as much or more. With keepwarm off, a dim `♨` appears in the last 10 minutes, green when a 6-hour window would pay for itself. `✎ note` shows a handoff note is ready; once your next message puts it out of date, a dim `✎` stays for the rest of the session to say one was written (`/handoff show` still prints it).
- **Cost:** the session cost, what the last prompt added, and the 5-hour points it used. On a subscription these are API-price equivalents, not a bill.
- **Agents:** the segment shows running and total agents (`⚙ 2 running · 7`). Click it to open the Agents sidebar. In the terminal you can also focus the band with ctrl+x tab and press `a`. Click again, the pane's ✕, or Esc to close it.

**Show / Hide** (hotkey `w`) opens a card with:

- the cache state
- the warm and cold price of the next message on Opus, Sonnet and Haiku, with yours marked `YOU`
- keepwarm, with a **Keep warm 6h** / **Stop keepwarm** button (`k`), and whether it pays: what one ping costs, how many pings one cold write is worth, and what the pings left in the window come to
- the handoff note, with a **Clear and copy** button (`h`), or **Write note now** (`n`) when there is none
- the guard mode and the cold writes paid this session

The card opens by itself when the cache goes cold. In the terminal, click a button, or focus the band with ctrl+x tab and use its hotkey.

## Agents sidebar

![The Agents sidebar docked beside the transcript in the terminal](assets/horizon-agents-docked.png)

Click the agents segment, or run `/horizon agents`, to open the sidebar. In the terminal you can also focus the band (ctrl+x tab) and press `a`. In the desktop app, and in the terminal's fullscreen layout from 110 columns, it docks on the right with the full layout (tree, Done group, timeline, detail page). Elsewhere in the terminal (main screen, tmux, narrower windows) it sits above the prompt in a compact form: one line per agent, finished agents folded into one `Done (N)` line, no timeline.

![The compact form above the prompt](assets/horizon-agents-compact.png)

It is a live list of every subagent this session:

- nested under the agent that started it, with `⎿`
- each running agent's current tool call, model and elapsed time
- finished agents kept under a dim `Done (N)` group
- each agent's model, tokens and steps (its requests so far)
- a timeline with one lane per agent (full layout only), with a `◆` where a skill was called

The full layout also has:

- **the turn's receipt** under the header: how long the turn has run (`✶` while it runs), the agents it started, its edits, its failed calls and the cost it added: `turn 3m12s · 4 agents · 7 edits · 1 error · +$0.41`
- **Loops:** model loops with no row of their own, such as compactions (`⟲`) and forks
- **calls:** one row per tool for every call this turn, the main loop's and the agents', most used first, with a bar and the count. Failed calls (refused, errored or thrown) show as a red `✗ N`, and calls still running as `⧗`. MCP tools share one `mcp` row that names the servers, and skills share one `skill` row that names them. Click a row for its last 5 calls and who made each (`main` or the agent). Press `t` (or click `turn`) to count the whole session instead. The compact form shows the turn's call count and failures in its header.

An agent's detail page lists its calls by tool above its recent calls.

Click a row for its detail page: the task, its to-dos, recent tool calls and the result. From there, **Open transcript** opens the agent's transcript, and **■ Stop** stops a running agent (press it twice). Hotkeys there: `b` back, `o` open transcript, `s` stop (press twice). Click again, the pane's ✕, or Esc closes the sidebar. The sidebar never opens or closes by itself.

<img src="assets/horizon-agents-detail.png" alt="An agent's detail page in the sidebar" width="560">

The features follow [Apiarius](https://github.com/yusuflkq/apiarius), and the look follows [claude-agentpane](https://github.com/xuanji86/claude-agentpane).

## When the cache goes cold

From 50k tokens of context, the first message you type after the 1-hour warm period is **held once** and its rewrite price is shown. Send it again to pay. Keepwarm then holds the cache for 3 hours. Or run `/handoff`. Prompts no person sent (background notifications, scheduled prompts) are sent anyway, with the price logged.

## Handoff note

After 50 idle minutes, while the cache is still warm, the mod forks the conversation once and asks for a short handoff note. That fork reads the cached prefix at the cache-read rate, so it costs cents rather than the dollars of a cold rewrite. It also refreshes the cache once. No note is written while keepwarm is on, or for contexts under 50k tokens. `/handoff` clears the conversation and copies the note to your clipboard, so you can change the model or effort before pasting and sending it (where no clipboard takes it, the note goes in the prompt box instead). `/handoff show` prints the note, or the last one marked out of date. `/horizon handoff off` turns it off.

`/handoff now` writes a note at once, whatever the idle time or the switch, in the background; a toast says when it is ready. On a cold cache it first shows the rewrite price, and a second `/handoff now` within 2 minutes pays it.

`/handoff go` does both in one command: it writes a note (or takes the one that is ready), then clears the conversation and copies the note, as `/handoff` does. On a cold cache it shows the rewrite price first, and a second `/handoff go` within 2 minutes pays it.

## Commands

    /keepwarm               keep the cache warm for 6 hours (a ping every 50 idle minutes)
    /keepwarm 90m           a window of your own (2h30m, 6h…)
    /keepwarm always        every session, until 6 hours after its last turn
    /keepwarm status | off
    /horizon                the cache card as text
    /horizon agents         open the Agents sidebar
    /horizon guard warn     show the price and send, never hold
    /horizon guard refuse   hold a cold send once (default)
    /horizon handoff on|off
    /handoff [now | go | show]

Pings cost tokens: a cache read plus a one-word answer. A one-hour cache is the default on a subscription. On an API key, set `promptCacheTtl` to `"1h"`.

The 1-hour clock counts only requests that got a response: a request refused or failed before any reply (an overloaded API, the usage limit) touched no cache, so it does not reset the clock or push the next ping later. The cache can still be gone before the hour, for example when the server evicts it early. A ping that finds it gone has already written the context again, so that write is counted as a cold write paid, the cache counts as warm from that ping, and keepwarm carries on. If two pings in a row find the cache gone, keepwarm stops: the cache is lasting less than the ping period, most likely because it is a 5-minute cache (an API key without `promptCacheTtl: "1h"`, or extra usage).

## Don't install it alongside

If Ribbon, Token Weather Usage or Cache Tax is also installed, you get two bands, two guards on every cold send, and possibly two keepwarm pings. The mod logs a warning if it sees Cache Tax.

## Credits and license

Apache-2.0; see `LICENSE` and `NOTICE`. Based on [Token Weather Usage](https://github.com/augiefra/claude-mods) by Eric Cologni (Apache-2.0), [Cache Tax](https://github.com/karanb192/cache-tax) by Karan Bansal (MIT) and [ribbon](https://github.com/robonuggets/ribbon) by Jay E / RoboNuggets (MIT). The Agents sidebar's features come from [Apiarius](https://github.com/yusuflkq/apiarius) by yusuflkq (MIT), and its look from [claude-agentpane](https://github.com/xuanji86/claude-agentpane) by xuanji86 (MIT). Prices come from Cache Tax's list-price table in `hooks/keepwarm.ts`; edit `PRICES` there when they change.

## Develop

    claude plugin validate .
    claude plugin test .
