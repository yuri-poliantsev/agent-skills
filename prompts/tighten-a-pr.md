# Tighten a PR

Paste when a branch works but the diff is larger than the change.

The PR works. Do not add features.

1. Diff against main. List files not required for the stated change.
2. Remove those files from the PR.
3. Drop comments, logs, and unrelated renames.
4. Keep tests that fail if the change is reverted.
5. Reply with files removed, lines removed, and the one risk you accepted.
