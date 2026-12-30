# Changelog

## 0.1.29 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.1.28 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.1.26 (2026-12-30)

- Show the product catalog once in the paid account panel. Keep the product website available before purchase and refresh the offer when the purchase dialog opens.

## 0.1.25 (2026-12-29)

- Retry a temporarily occupied tool name once during a DeepSeek Harness reload and cancel pending registration when the workspace closes.

## 0.1.24 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.1.23 (2026-12-28)

- Keep unaffected regression checks available if one tool cannot register with DeepSeek Harness. Release tool handles on workspace close.

## 0.1.22 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.1.21 (2026-12-25)

- DeepSeek Harness: the sign-in and sync page is now opened by the plugin's own local program. No visible change.

## 0.1.20 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.1.19 (2026-12-23)

- In DeepSeek Harness the AI can now use KeepFix by itself: its tools are available in the conversation, with a skill that tells the AI when to call them. Before, KeepFix was only a panel there.

## 0.1.18 (2026-12-23)

- Recommendations of our other tools look the same everywhere: one card with an icon, a title and a line of text. A click anywhere on the card opens the product's page.
- If signing in cannot be finished after the code was accepted, the message now says to ask for a new code instead of blaming the mail service.
- NoteHandoff is described as a notes app for everyone, not only developers.

## 0.1.17 (2026-12-22)

- The Pro window is shorter: it no longer links to the page of the plugin you already have.
- New users see one recommendation of NoteHandoff, our free AI notes app, the first time they open the panel. It appears once per computer, and "don't recommend this" turns it off.
- Recommendations of NoteHandoff share one card design.

## 0.1.16 (2026-12-22)

- Signing in to Pro now works where the home folder cannot be written, such as inside a sandboxed agent. The sign-in is kept in a temporary folder or in memory instead, and the panel says that you may need to sign in again later.

## 0.1.15 (2026-12-22)

- Fixed: the link that switches the payment window between WeChat Pay and a bank card did nothing.
- Easier to read: stronger contrast for the example strip and the payment status, and the price note always matches the amount charged.

## 0.1.14 (2026-12-22)

- What is free changed: viewing, history scans, hints, checks, rebinds and verification are free without a limit on uses or projects, with up to 3 active guards per project. Adding a 4th guard to a project needs Pro. Guards that are already active always stay active and checked, however many there are.
- What you typed into the add-guard form stays there when that step needs Pro.
- The upgrade window says what is free and what the step needs.
- The payment window can switch between WeChat Pay and a bank card.

## 0.1.13 (2026-12-21)

- VS Code: the card payment page opens beside the panel instead of over it, so paying no longer hides the panel (with two or more editor groups open it takes a tab as before).
- Narrow panels: the refund confirmation and error messages are no longer cut off.


## 0.1.12

- Buying by card (outside mainland China): the card form starts loading as soon as the Pro window or the account panel appears, comes back into the panel by itself when it was slow to load, and is drawn dark in a dark panel.
- VS Code: the card payment page opens in the editor's own browser tab (VS Code 1.109 or later) instead of sending you to the system browser.
- An account that already has Pro is no longer handed an unpaid order.


## 0.1.11 (2026-12-18)

- Fixed: a suggestion card could show through the open account panel.
- Suggestions of other Yunfan tools now come from the server and only appear at a pause: right after you finish something, or once a result has been on screen for a while. Never while you are typing or a dialog is open. The card is smaller, uses the host's light or dark colours, and its menu has "Don't recommend this product".
- The account panel lists "More tools", and stays inside the window in narrow panels.
- DeepSeek Harness: the plugin now updates itself when a new version is out; elsewhere a small note says a newer version is available.
- Paying by card: the card form opens inside the panel, and the buy button is always in view.

## 0.1.10 (2026-12-18)

- Brings the fixes first published for DeepSeek Harness in 0.1.9 to VS Code, Cursor, Open VSX and the MCP server: an alert now clears by itself once the fix is restored in a subfolder.

## 0.1.9 (2026-12-18)

- Fixed: an alert stayed in the open panel after the fix was restored in a subfolder. The panel now updates by itself.
- Fixed: in DeepSeek Harness, some text appeared in Chinese when the interface was set to English.
- DeepSeek Harness: after KeepFix has helped, it may ask once whether you want to star it on GitHub, and once more later if you chose "Later". Nothing is asked again after that.
- The public repository is now `gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix`; old links redirect.

## 0.1.8 (2026-12-17)

- Fixed: the KeepFix panel did not open in newer DeepSeek Harness versions (0.3.0 and its previews).

## 0.1.7 (2026-12-17)

- Update public repository and issue tracker links to `https://github.com/gifts1912`.

- Free for your first 5 projects, without sign-in. Everything done on the same project within two hours is one use; the built-in demo never counts.
- Buying shows the WeChat Pay code at once, also inside Claude and Antigravity. Pro unlocks on payment; linking an email comes afterwards.

## 0.1.6 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.1.5 (2026-12-14)

- Pro is now a subscription: ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), with a 7-day free trial for first-time subscribers; cancel any time. The one-time purchase is no longer sold; earlier one-time purchases remain valid forever.
- The 7-day trial without an account is gone. The built-in demo results stay free, and the subscribe page can be closed.
- Refunds: full refund within 7 days of any charge.

## 0.1.4 (2026-12-11)

- New store title "AI Refactor & Regression Guard · KeepFix", with a description and search keywords picked by what people type in each store.
- Refreshed demo GIFs and social preview.

## 0.1.3

- Errors for bad input are readable, empty actions say what happened, and the panel meets WCAG contrast.
- Store listings now share one source (`listing.json`): the title "AI Refactor & Bugfix Guard · KeepFix", core capabilities, and the same search keywords on every host.
- Entry points are easier to find in DeepSeek Harness, Antigravity and Cursor.

## 0.1.2

- The agent tools that look up, check, seal and rebind guards now also work in a folder without Git; a check there compares every guard with the current files.
- Replies are never empty: they say which folder and ledger were read, what was stored after a seal or rebind, and what to do when something is missing.
- A check with an unknown base ref, or in a repository without commits, no longer reports guards as intact without looking at them.

## 0.1.1

- New store title and description: "AI Refactor & Bugfix Guard · KeepFix", with search keywords to match.
- Added demo GIFs, a social preview and a 3-step walkthrough.

## 0.1.0

First release.

- Seal historical bug fixes in `.keepfix/seals.jsonl`: the guard survives line shifts, Prettier/Black/rustfmt/gofmt reformatting and file renames (also renames that are already committed, and plain `mv`).
- `keepfix check` compares the current `git diff` with every guard and reports deleted guards with the original reason, the missing code and the diff.
- Agents get a short warning before they edit a guarded file, and can `rebind` a guard after an equivalent rewrite for you to confirm or reject in the panel.
- Scan Git history for surviving `fix:` commits and turn them into guard candidates.
- Claude Code, Cursor, VS Code, Antigravity and DeepSeek Harness; MCP server `keepfix-mcp`.
