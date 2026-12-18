# RexKraft Season 11

Found a reward that doesn't match its description? Spotted a typo in a menu? This is where players and developers can check selected server settings, report problems and suggest fixes.

## Report a problem

[Open an issue](https://github.com/Rexmen1/RexKraft-Season-11/issues/new) and tell us what you did, what you expected and what happened instead. Include the quest, tier or menu name if you know it. You can report a bug even if you don't know which file to change.

For example, “The tier 10 reward says five keys, but I received three when I claimed it.” That gives us enough detail to check both the description and the reward.

## Suggest a fix

A **pull request** (PR) lets everyone see your proposed changes side by side with the current version. Opening one leaves the live server unchanged.

1. Find the relevant file under `plugins/` once it has been published.
2. Click the pencil icon to edit. If GitHub asks you to **fork** the repository, that means making your own copy to edit.
3. Make one focused change. Keep the existing indentation and leave unrelated settings alone.
4. Save your edit with **Commit changes**, then open a pull request targeting `Rexmen1/RexKraft-Season-11` on `main`.
5. Explain what the change fixes, how you tested it and whether it affects rewards or game balance. Link the issue if there is one.

You can follow the discussion in [Pull requests](https://github.com/Rexmen1/RexKraft-Season-11/pulls).

## How changes reach the server

- **Review.** A server admin checks the changes and can ask for edits. Approval means the admin agrees with that version.
- **Merge.** A maintainer accepts the change into `main`, the shared version of these files.
- **Restart.** RKSync checks the review and downloads eligible files. Once the update is ready, it takes effect on a server restart. If an admin also edited the same file on the server, the team resolves the conflict first.

You may also see PRs from RKSync. These share settings that staff have already changed on the server. Players can open their own PRs independently.

## What belongs here

Only files explicitly selected by server admins can sync. Adding a new file to this repository cannot make the server load it.

**Everything posted here is public.** Keep passwords, tokens, private player information and unedited logs out of files, issues, screenshots and PRs. If you find exposed credentials or a security issue, contact server staff privately.
