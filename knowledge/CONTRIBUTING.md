# Knowledge collection workflow

For future X AI-feed scans, retain knowledge even when no repository is linked.

1. Stay in the native X app and read the complete post using Show more or the native detail screen. Do not intentionally open external websites unless separately requested. If text is incomplete, label it incomplete and do not invent the missing information.
2. Record exact X status URL when available, author, capture date and source completeness. Use an author profile only as a clearly labeled fallback. Deduplicate by status URL or a stable source fingerprint; cross-reference related notes.
3. Write one substantive Markdown note per useful source. Include the main idea, important technical details, practical implementation or evaluation ideas, and caveats. Preserve original link references. Use paraphrase rather than republishing copyrighted long-form posts; short attributed quotes only when necessary.
4. Classify under agents, data, engineering, models, creative, websites, or unverified (add categories only when needed). Keep useful ideas even if there is no repo to fork.
5. For a GitHub repo, check the actual upstream and the personal fork's parent. Create a missing fork individually and verify it. Record upstream, personal fork, status and caveats. For non-GitHub websites, save the link and explain what it is; mark claims not checked as unverified.
6. Add a note to the knowledge index and cross-reference existing catalog material. Keep existing files and earlier information intact. Never add secrets, personal data, or unverified promotional claims as facts to this public repository.
7. Commit and verify the GitHub result. Report the number of unique posts actually read, incomplete posts, notes created, new/existing forks and blockers. Do not report the target count as completed unless verified.

See also [the existing fork and catalog workflow](../WORKFLOW_AND_HANDOFF.md).


## User activity guard (mandatory for Android UI collection)

The user's phone takes priority over collection. On Pixel 8 Pro, a local Python guard is installed at `~/ai-collector/idle_guard.py`. Import `IdleGuard` in the same long-running Python process as the collector and start it before any UI operation. Use `guard.wait_ready()` and `guard.action(...)` for each individual ADB tap or swipe; never send unguarded input. Keep the monitor alive during a batch, and preserve the current progress checkpoint whenever it pauses. Resume after 60 seconds without physical touch/button activity, only when the guard confirms the screen is awake, unlocked and X is foreground. Do not wake, unlock or switch away from the user's app automatically. If the screen is off, continue processing already captured material in GitHub without interacting with the phone. If state or monitor health is unknown, fail closed and retry at a later run. Do not collect or persist raw touch coordinates, key events, or typed contents. The local monitor and its state-machine self-test have been checked; real user-interruption/resume and scheduled collector integration still require end-to-end verification.
