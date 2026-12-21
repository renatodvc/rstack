---
name: move-session
description: Copy a Claude Code session from another of the user's Claude accounts (another Claude config folder) into the account running this session, so a session blocked by a 5-hour or weekly rate limit can continue here. Use when the user gives a session ID and asks to move, copy, take over or continue that session on this account, or says another account hit its limit.
---

# Move session

A user with several Claude accounts keeps each in its own config folder, chosen by `CLAUDE_CONFIG_DIR` (`~/.claude` when it is unset). A session's files live in the account that started it. When that account hits a rate limit, copy the session into this account and resume it here.

Copy only. Never delete or edit anything in the source account. Never write a path that names this machine's home folder into a command; use `~`, `$HOME` and the globs below.

## Input

A session ID (a UUID). If the user gave none, ask for it. `/status` in the blocked session shows it.

## Steps

1. **Ask the user to close the source session**, if it is still open, and wait for them to confirm. Anything it writes after the copy is lost here.

2. **Find the session.** A transcript is at `<config>/projects/<folder>/<id>.jsonl`. `<folder>` is the session's working directory with every character that is not a letter or digit replaced by `-`. Search the hidden folders in the home folder, newest first. Use `find`, not a glob: zsh aborts a command when one of its globs matches nothing.

   ```sh
   CFG="${CLAUDE_CONFIG_DIR:-$HOME/.claude}"
   find "$HOME" -maxdepth 5 -path "$HOME/[!.]*" -prune -o -name '<id>.jsonl' -path '*/projects/*' -print 2>/dev/null | xargs -r ls -t
   ```

   Ignore the copy under `$CFG`. If no other folder has the session, ask the user where the other account's config folder is. If more than one has it, it moved before: take the most recently modified one and tell the user which folder it came from. Then set:

   ```sh
   FOUND=<the chosen .jsonl>
   SRC_CONFIG="$(dirname "$(dirname "$(dirname "$FOUND")")")"
   FOLDER="$(basename "$(dirname "$FOUND")")"
   ```

3. **Read the source transcript.**
   - The working directory: the `cwd` whose encoded form is `$FOLDER`. Later records follow the session's `cd`s, so do not take the last `cwd`.

     ```sh
     jq -r --arg f "$FOLDER" 'select(.cwd) | .cwd | select(gsub("[^A-Za-z0-9]"; "-") == $f)' "$FOUND" | tail -1
     ```

     If nothing matches, ask the user for the directory. If the directory no longer exists (a removed worktree, for example), tell the user. The session must resume from a directory with that exact path.
   - What was in progress: the last `lastPrompt` (`jq -r 'select(.type == "last-prompt") | .lastPrompt' "$FOUND" | tail -1`) and the last assistant text.
   - Tools the session used that this account may lack: MCP servers (`mcp__<server>__` names) and skills it invoked. Compare them with `claude mcp list` and `$CFG/skills`.

4. **Check the target.** The target is `$CFG/projects/$FOLDER`: every account on this machine encodes the same working directory the same way. If `<id>.jsonl` is already there, the session was moved here before. Work done here after that move is not in that file: it is in a copy with a new session ID. Look for that copy:

   ```sh
   grep -l '"forkedFrom":{"sessionId":"<id>"' "$CFG/projects/$FOLDER"/*.jsonl | xargs -r ls -t
   ```

   If one is listed, stop. Its file name is the new session ID, so give the user only the resume command from step 6, with that ID. If none is listed, the earlier copy was never continued here, so carry on and copy over it.

5. **Copy.** A sandbox may deny writes to this account's own `projects/` and `file-history/`. This write is the purpose of the skill, so run it with the sandbox off. If that is refused, print the commands for the user to run in a terminal instead.

   ```sh
   SRC="${FOUND%.jsonl}"
   DEST="$CFG/projects/$FOLDER"
   mkdir -p "$DEST" && cp -p "$FOUND" "$DEST/" && { [ ! -d "$SRC" ] || cp -Rp "$SRC" "$DEST/"; }
   HIST="$SRC_CONFIG/file-history/<id>"
   [ ! -d "$HIST" ] || { mkdir -p "$CFG/file-history" && cp -Rp "$HIST" "$CFG/file-history/"; }
   ```

   The `<id>/` folder beside the transcript holds subagent transcripts and large tool results. `file-history/<id>` holds the file copies `/rewind` restores. List the targets to confirm they arrived.

6. **Tell the user how to continue.** Give them all three:
   - The command for a new terminal. The `cd` sets the directory the resumed session works in. Quote the path, and write the config folder with `~`. Leave out `CLAUDE_CONFIG_DIR=` when this account uses `~/.claude`. If the user has an alias that starts Claude with this config folder, they can use it instead.

     ```sh
     cd "<working directory>" && CLAUDE_CONFIG_DIR=<this config folder> claude --resume <id>
     ```

   - A warning about the menu that opens with the session. Before the user types anything, Claude Code says the session belongs to another account and offers `Exit Claude Code`, `Change login` and `Copy to <account> and continue`. Choose `Copy to <account> and continue`. `Change login` signs this config folder in again, possibly as the rate-limited account. A confirmation follows with `Go Back` selected, so choose `Continue`. Claude Code then continues in a copy of the session with a new session ID, which `/status` shows. Any later move needs that new ID.
   - A first message to send, written from step 3. It says the session moved from another account after a rate limit, and what was in progress. It names any MCP server or skill from step 3 that this account lacks. It says that paths under `<source config>` belong to the old account, so the session must not write there. It says to check the state of anything that was mid-way, then continue.

## What does not move

- **The account's own setup.** MCP servers, skills, `CLAUDE.md`, permissions and auto-memory are this account's, not the source's.
- **Work that was running** in the old session (background commands, subagents, monitors). It stopped with that session, so the first message names anything the new session must restart.
