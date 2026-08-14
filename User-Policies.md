# User Policies

The canonical truth for how Proton Pulse handles user-facing lifecycle rules. When the site UI, the Decky plugin, and this page disagree, this page wins and the code is the bug. Each section below is the policy the linked issues implement.

## Contents

- [Report editing](#report-editing)
- [Unpublishing a report](#unpublishing-a-report)
- [Deleting a report](#deleting-a-report)
- [Account deletion and anonymization](#account-deletion-and-anonymization)
- [Report approval and re-review](#report-approval-and-re-review)

---

## Report editing

Reports are snapshots in time. Editing a very old report muddies the historical record and hides what was actually reported back then.

- You can freely edit your own report for **30 days after submission**. The edit screen shows how many days remain.
- Editing a currently published report puts it back into **pending review** until the daily pipeline re-approves it. This is stated on the edit screen, not a popup.
- **After 30 days the report locks.** The Edit / Delete / Unpublish buttons on your profile disable; clicking one explains the policy and links here.
- Corrections to a locked report go through a moderator (ask on [Discord](https://discord.gg/3XskyBRswp)): the moderator can delete it entirely or anonymize it. If your experience with the game changed, submit a fresh report instead -- that is the intended path, and it keeps the historical trail honest.

Tracking: #389 (window + edits-become-new-reports), #398 (moderator resolution).

## Unpublishing a report

Unpublish is **never destructive** (#408).

- Unpublishing sets the report hidden: it disappears from the public game page but stays on your profile with an **Unpublished** badge and a **Publish** button to bring it back, any time, in place.
- Unpublish is available inside the 30-day window. After the window locks the report, visibility changes also go through a moderator.
- Reports hidden **by a moderator** (flagged) cannot be self-republished; fix the flagged content and resubmit, or appeal on Discord.

## Deleting a report

- **You** can delete your own reports from your profile inside the 30-day window. Delete removes the report and its edit history.
- **Moderators** resolving a locked or problematic report choose between two terminal actions:
  - **Permanently delete** -- the report and its history are removed. Used for junk, duplicates, or content that should not exist.
  - **Anonymize and keep** -- the compatibility data stays (it is still a valid datapoint for the game) but every identity link is scrubbed: the report appears as if submitted by an anonymous user. This is the same scrub an account deletion applies.
- Every moderator resolution is recorded in the admin audit log.

Tracking: #398.

## Account deletion and anonymization

Deleting your account (profile Danger Zone) erases your identity but keeps anonymized compatibility data:

- Reports and configs are anonymized: author linkage nulled, client id replaced with a fresh unguessable token, `anonymized_at` stamped.
- Votes, hardware systems, site events, plugin links, and avatars are **deleted** outright.
- Report **notes are public and permanent** -- they stay on anonymized reports, which is why the submit form warns against putting personal information in them.

## Report approval and re-review

- New reports enter **pending review**; the daily pipeline approves them (content-hash based, so any edit re-opens review automatically).
- Content moderation (banned phrases, VirusTotal URL scanning, flagging) is documented in [Content-Moderation](Content-Moderation).
