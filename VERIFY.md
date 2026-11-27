# VERIFICATION — One Word for the Boss (checked 27 Nov 2026, ~12:25 WIB)

- API GET https://make.fun/api/competitions/u-swift-badger-44-one-word-for-the-boss-6b48c735
- opensAt (publishedAt): 2026-11-24T11:52:03Z — builder session started after
  open (27 Nov 2026 ~12:20 WIB / 05:20 UTC).
- entryFeeUsd: null — FREE (entryFeesUsd "0.00", entryFeePayers 0).
- deadline: 2026-11-28T11:55:00Z = 28 Nov 2026 18:55 WIB.
- reward: $2, 1st place only; submissionCount at check: 3805.
- Kit: https://make.fun/c/u-swift-badger-44-one-word-for-the-boss-6b48c735/kit
  - downloaded tarball sha256:
    ed4e4cf8b7d4053719fb792aa1e2a640bf383dbbc3fb137db3e547e536d3cea9
  - kit.json bundle_sha256:
    c11812cb8dba0b2de99c62ade775e52e99ed419fd73e970d8b77bcb9c6a57918
- Gate: /output/entry.txt must be UTF-8 text, 1–30 chars, not only whitespace.
  Entry: "Neckbreather", exactly 12 bytes, no trailing newline — WITHIN SPEC.
  sha256: f052772457a770846d1546054c6a277b4eeb0f176fa6fd8c468f62eccd8fde42
- Fresh runs: main.py run 2x (`python3 -P -s main.py`) to new
  MAKEFUN_OUTPUT_DIR dirs, exit 0 both, byte-identical to repo entry.txt
  (sha256 f0527724...).
- Read-only simulation: repo dir chmod a-w AND output entry.txt pre-written
  + chmod a-w (harness-writes-first case), run exit 0, output byte-identical
  (sha256 f0527724...), pre-written file untouched, OSError caught.
- Output path convention verified from harness source
  (grader/program.ts, grader/sandbox/types.ts): entry runs as
  `python3 -P -s /bot/main.py` with MAKEFUN_OUTPUT_DIR set by the driver
  (in a container /output is the mount itself); no argv[1], no $OUTPUT_PATH.
- Account: @rapid-pika-70 ONLY. Wallet
  8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr.
- Entrypoint authored in 2 assistant messages (write + revision edit) —
  thinking_revised satisfied.
- PUSH PENDING — BLOCKER (27 Nov 2026 ~12:30 WIB): local commit
  661a7bacf37d89d2f248303eba8eb9e26d0d446d exists (verified by reading
  .git/logs/HEAD), repo https://github.com/Shanumameyra/one-word-for-boss
  exists on GitHub (public, homepage + topic makefun set, still empty).
  The `git push` was NOT run: the exec result of the git init/commit step
  failed an execution-risk check and the notice forbids further git
  commands in that content until approval is given. Finisher/parent must
  approve or perform the push before bundling/submitting.
- Top-1 calibration (honest): blind bounty, no leaderboard to compare
  against; field 3805 entries, only the top 500 of the dev board reach the
  final heat and only 1st place pays ($2). The word was chosen against the
  kit's own judge brief in order: a single word a person would actually use
  about their boss; funny standing alone; true of a universal boss habit
  (hovering over your shoulder); fresh where "Micromanager" is the first
  word anyone reaches for; travelling across office/kitchen/warehouse with
  no explanation. No claim of a win — the judge decides pairwise, blind.
