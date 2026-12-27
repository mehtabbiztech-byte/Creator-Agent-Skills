---
name: social-post-targeting
description: Resolve which existing social post to edit, reschedule, replace, or cross-post from the live account list, verify exact account identity before linking or posting, and verify each platform publish actually landed. Use when the user refers to "the video I just uploaded", posts one video to several platforms, or wants a stalled post removed and replaced.
---

# Target the Right Social Post

## Resolve the target from live data

- Resolve relative references ("the video I just uploaded", "the latest
  one") from the live account list sorted by publish time, before
  naming the post or preparing new details. Memory and the last post
  you worked on miss posts the user published themselves since.
- State the title, publish time, and link you resolved to, and stop
  before editing when the newest item is not the one described.
- Check connection state before asking the user to log in. An account
  that already published or holds the scheduled post is connected;
  read its status and existing schedule first.

## Verify identity before acting

- Verify the exact account before linking, renaming, or posting: read
  display name, handle, plan, and credits/projects shown. The same
  email can open a generic free account while the user's paid account
  sits behind a linked social login.
- When the user says the open account is not theirs, stop, change
  nothing on it, sign out, and use the route they confirm.
- Establish whether an account is existing or newly created (followers,
  posts, bio already present) before updating it. Keep display name
  and username as separate choices; apply only the exact name settled
  on. Name web limits plainly when a change only works in the app.

## Scheduling and edits

- Read the current schedule back before and after a time change, and
  report the new time with its timezone from that readback. If the
  user already rescheduled it themselves, verify the stored time and
  accept it instead of applying your earlier plan over theirs.
- Treat a declined approval as the edit not happening. Report that the
  old details still stand; do not retry the same write until asked,
  and re-resolve the target first when the user corrects which post
  they meant.
- A queued command, an approval tap, or a stopped-while-waiting notice
  is not a published post. Check the live list before any retry so a
  duplicate is not created. If an earlier message claimed it was live,
  correct that claim plainly in the same reply that reports the
  verified state.

## Stalled posts and replacements

- Read a stalled post from all insight fields together before calling
  it undistributed. Zero views beside likes or watch time is counting
  lag, not zero distribution — report both readings and recheck later
  instead of swapping the queue on the zero alone.
- Confirm archive vs permanent delete before removing a post: archive
  hides and stays reversible, delete does not. For a replacement,
  resolve which existing video replaces it, publish with caption and
  cover, and verify the old post is off the profile and the new link
  opens.

## Cross-platform and creator programs

- Verify every destination separately before calling a cross-platform
  post live. A verified upload on one platform proves nothing about
  another; report each link only from that platform's live read.
- A creator-program post has three separate states: the post is live,
  a template/program button shows on it, and the program's submissions
  list counts it. The first two do not prove the third — read the
  submissions list before claiming it counts. When the user's
  screenshot shows no submission, believe it and check for a manual
  submission step; never invent a delay window to close the gap.
- Send upload details the user will copy themselves as separate
  messages, one copyable part per message (title, description,
  hashtags, pinned comment), with labels kept out of the copyable text.
