# Plan: move profile sign-ins to another Mac (export and import)

Status: plan, before any code. Base: `origin/main` d808876 (app 3.0.4, build 14).
Branch: `worktree-profile-sign-in-export-import`.

## 1. What this is for

The owner moves the fleet's profiles of this app from one Mac (the MacBook) to
another (the Mac Studio) by his own hand, without signing in to each account
again. His personal profiles stay on the MacBook. There is no export today.

This is red-list work by content: it handles every stored sign-in. The rules
it is built under:

1. No session ever holds a sign-in. The export and the import are run by the
   owner's own hand. Tests use invented items in a throwaway keychain.
2. The code never prints, logs or writes a secret outside its one bundle.
   Errors name a profile by label or id, never a value. The bundle is
   encrypted with a passphrase typed at a prompt. No network call.
3. A closed list of profiles, fail closed.
4. Refresh tokens are single use: the export refuses while the app's process
   is alive.

## 2. The shape, and why

A small command-line tool inside this repository, built as its own Swift
package: `Tools/SigninMove/` (library `SigninMoveCore`, executable
`cuw-signin-move`, tests `SigninMoveCoreTests`). The app target is not touched:
no file under `Claude Usage/` changes, and the Xcode project is not edited.

Why not new UI in the app, and why not link the app's storage classes:

- `ProfileStore.shared` cannot be created without side effects. Its `init`
  runs `bootstrapCredentials()`: the one-time v2 repair or the Keychain warm,
  then the v3 item rebuild, the write journal and the notifications. A tool
  that created it would run those against the owner's real store.
- The tool must run with the app quit on both Macs, and on the Studio before
  the app holds any real profile.
- A tool of about a thousand lines with its own tests is smaller to review
  than a new settings screen plus an import path inside the running app.

What the tool does reuse is the app's storage contract, mirrored exactly and
cited at source in the code:

| Fact | Source |
|---|---|
| Item service `com.claudewidget.<kind>-<PROFILE UUID>`, account `profile-credential`, label `Claude Usage credential` | `KeychainService.profileCredentialService`, `saveProfileCredential` |
| Kinds `claude-key`, `api-key`, `cli-creds`, `codex-creds`, `grok-creds` | `ProfileStore.CredentialKey` |
| Items are read and written only through `/usr/bin/security` | `KeychainService`, "security-CLI backend" |
| Read: `find-generic-password -s … -a … -w`, exit 44 is absent, output trimmed, hex-decoded only when all hex, even length and starting `7b` | `readProfileCredential`, `decodeSecurityToolPassword` |
| Write: `add-generic-password -U -s … -a … -l … -w <value>` | `saveProfileCredential` |
| Roster: key `profiles_v3` (JSON bytes, no secrets) in the domain `com.claudeusagewidget.app` | `ProfileStore.Keys`, `Profile.CodingKeys` |
| Owner pointers `activeClaudeProfileId`, `activeCodexProfileId`, `activeGrokProfileId` | `ProfileStore.Keys` |
| Flags `claudeDeadLogins_v1`, `codexDeadLogins_v1`, `grokDeadLogins_v1`, `claudeContaminatedLogins_v1` (arrays of profile ids) | the three services |
| Redeemed-logins record `~/Library/Application Support/Claude Usage/claude-redeemed-logins.json`, tag to `{state, deadline}` | `FileClaudeRedemptionRecord`, `ClaudeRedemptionEntry` |
| Login tag: first 32 hex of SHA-256 of `cuw-login-tag-v1:` + refresh token | `ClaudeLoginLifetime.loginTag` |
| First-run flag `credentialsRepairedToKeychain_v2` | `ProfileStore.bootstrapCredentials` |

The tool is built against this storage format. Both Macs must run app 3.0.4
(14); the hand steps check it.

## 3. What a profile's move consists of

For each profile on the list, the bundle carries:

1. **Its Keychain items**, each kind that exists, as the string the app
   itself would read. All five kinds are checked. `claude-key` and `api-key`
   are web session keys, not rotating tokens; they go with the profile.
2. **Its roster row**: the profile's JSON object from `profiles_v3`, as parsed
   (label, account stamps, display and alert settings, cached usage). The row
   holds no secret (`Profile.CodingKeys`). One field is dropped on import:
   `codexHomePath` (see 3.3).
3. **Its flags**: whether its id is in each of the four flag arrays.
4. **Its redemption mark**, for a Claude login: the record's entry for that
   login's tag, when there is one (see 3.2).

### 3.1 The `-v3bak` items do not go

A `<kind>-v3bak` item is a backup the one-time v3 rebuild writes and deletes
again. It is not part of a profile. The export reads one only when the
profile's real item of that kind is absent: the backup's value then goes as
the real item, and the output says so by profile and kind. That is the state
the app's own rebuild recovers from ("caught between delete and re-add").
When the real item exists the backup is never read. The import never writes a
`-v3bak` item.

### 3.2 The redeemed-logins record

The record says which Claude logins this app has already sent to the token
endpoint (`pending` or `consumed`). The app refuses to apply, sync or adopt a
marked login, because it may be spent whatever its access token answers
(`applyProfileCredentials`, `activateProfileDetailed`). The record on the
Studio is its own file and knows nothing of the MacBook's history.

So for each exported Claude login the export computes the tag, looks it up in
the MacBook's record and carries the entry if there is one. The import merges
those entries into the Studio's record: an entry already there is kept when
it is `consumed`, otherwise the incoming one is taken. The write is atomic,
flushed (`F_FULLFSYNC`) and read back, as the app's own write is. When there
is nothing to add the Studio's record is not touched.

Fail closed on both sides, the app's own rule: a record that exists and
cannot be read or decoded stops the run. It is never written over. An absent
record is an empty one.

Entries for other logins (predecessors that no longer exist anywhere) do not
go: no store on the Studio can hold those logins.

### 3.3 A Codex profile's home folder does not go

`~/.codex-accounts/<name>` holds an `auth.json`, sessions and logs. None of it
is moved:

- The app treats the profile's Keychain item as the profile's login. A switch
  applies the item (`CodexUsageService.applyProfileCredentials`); the home's
  `auth.json` is a working copy the app rewrites from the item before it runs
  `codex exec` there, and adopts back afterwards (`CodexWindowPrimer.prime`).
- Sessions and logs are history, not a sign-in.

The row's `codexHomePath` names a folder on the MacBook. On import it is
dropped, so the Studio's app derives a home of its own from the profile's
name when a prime or a re-login needs one (`CodexPrimeCommand.home`,
`CodexLoginService.loginHome`, both with a nil remembered path).

### 3.4 Deliberately not moved

- The tools' own live logins: the `Claude Code-credentials` Keychain item,
  `~/.claude/.credentials.json`, `~/.claude.json`, `~/.codex/auth.json`,
  `~/.grok/auth.json`. The tool never reads or writes them.
- Codex home folders, sessions, transcripts, telemetry.
- The two app-wide legacy items under `com.claudeusagetracker.`.
- Every setting that is not a profile's: the owner pointers, the focused
  profile, the hand-off queue, the switch history, burn history, thresholds,
  display mode and menu-bar layout, alert defaults, notification state,
  priming ledger, capacity series. The Studio keeps its own.
- The refused-grant record and the login-account record
  (`claudeRefusedLogins_v1`, `claudeLoginAccounts_v1`). The Studio's app
  learns both again from its own reads; neither one lets a spent login be
  applied.

Nothing on the MacBook is changed by the export: it reads only.

## 4. How the app saves the outgoing sign-in, and what follows from it

A profile's newest login is in its own Keychain item **except for the profile
that owns a tool's live login**:

- Claude: the CLI refreshes its login in the `Claude Code-credentials` item.
  The app never redeems a login the CLI holds (`ClaudeRefreshPolicy`); it
  adopts the CLI's refreshed pair back into the owner's profile, at a switch
  (`resyncBeforeSwitching`, step 1 of `activateProfileDetailed`) and on
  sweeps. Between adoptions the owner's item can hold a pair the CLI has
  already replaced.
- Codex and Grok: the same shape. The CLI refreshes in `~/.codex/auth.json`
  or `~/.grok/auth.json`, and the outgoing owner adopts it back at a switch
  (`adoptAuthFileIfSameAccount`, steps 2 and 3).

For every other profile the app itself is the only writer: it renews
background logins, stores the rotated pair and flushes the Keychain queue
before going on (`flushKeychainWrites`).

So an export taken with the app quit is the newest state of every profile
**that does not own a live login**, and may be stale for one that does. The
tool cannot make the owner's item current without reading a live login, which
it never does. What it does instead:

- **The export refuses a listed profile that owns a provider's live login.**
  The owner is resolved the way the app does (`providerOwnerId`): the
  provider's pointer, or, when there is no pointer, the only profile of that
  provider. The refusal names the profile and says what to do.
- **The hand steps**, before the app is quit: stop every Claude Code, Codex
  and Grok session on the MacBook, then in the app make a profile that stays
  the active one for each provider. That switch is the app's own save of the
  outgoing sign-in. Then quit the app and export.
- A provider with no profile that stays (the one Grok profile, if it moves)
  cannot be handled by a switch. That one profile is left off the list and
  signed in by hand on the Studio.

The export also reads the settings twice, through the preferences daemon and
from the settings file on disk, and stops when the two disagree on the roster,
the pointers or the flags. A stale pointer is how a wrong owner would be
named; the app's own notes record the daemon and the file disagreeing for an
hour (2026-09-03).

Residual, stated plainly: the app's switch adopts the outgoing login only
when its evidence allows (`adoptionDecision`); a login it does not adopt is
overwritten and that profile needs a fresh sign-in. That is the app's
behaviour at every switch today, not something this tool adds. The pilot and
the per-profile check on the Studio are where it would show.

## 5. The commands

All input a person types is read from the terminal (`/dev/tty`), never from
an argument, an environment variable or a file. The tool makes no network
call: it uses no URL loading and no socket.

### 5.1 `cuw-signin-move profiles [--template <path>] [--show-addresses]`

Reads the settings only; no Keychain access. Prints one line per profile: id,
kind (claude, codex, grok), label, and whether it owns a live login or is
flagged dead. May run while the app runs. With `--template` it writes a list
file with every profile as a commented-out line; the path must not exist.

A label that contains `@` is printed as `(address hidden)` unless
`--show-addresses` is given. The same rule holds for every line the tool
prints and for the template, so its output can be pasted anywhere.

### 5.2 The list file

Plain text. A line is a profile id, then anything (the template puts the kind
and the label there as a reminder). Blank lines and lines starting with `#`
are ignored. To move a profile the owner removes the `#` from its line.
Matching is by id only.

- A profile whose id is not an active line is skipped and named.
- An active line whose id matches no profile stops the run.
- A line that is not an id, or an id listed twice, stops the run.
- An empty list stops the run.

### 5.3 `cuw-signin-move export --list <file> --out <bundle>`

In this order; any failure stops the run with nothing written:

1. Refuse if the app's process is alive (5.6).
2. Read the settings both ways and compare (section 4). Read the list.
3. Match the list. Refuse a listed profile that owns a live login.
4. Print the plan: the profiles that move and the profiles that stay, by
   label and kind. Ask the owner to type the number that move.
5. Refuse if `<bundle>` exists. Ask for the passphrase twice (5.5).
6. Read the redeemed-logins record (absent is empty; unreadable stops).
7. For each listed profile only, read its items. A failed read (any status
   but found or absent) stops the run and names the profile and kind. A
   listed profile with no item at all stops the run. Items of a profile that
   is not listed are never read.
8. Check again that the app is not alive.
9. Seal the bundle (5.4), write it with `O_CREAT|O_EXCL`, mode 0600, flush.
   Read it back, open it with the same key and compare. On any failure the
   partial file is removed.
10. Check a last time that the app is not alive; if it is, remove the bundle
    and say so: a login may have rotated while it was being read.
11. Print the counts by kind, the bundle's path and its SHA-256.

### 5.4 The bundle

One file. Layout: magic `CUWSIGN1`, format version, iteration count, 32-byte
salt, 12-byte nonce, then ciphertext and tag.

- Key: PBKDF2-HMAC-SHA512 from CommonCrypto (`CCKeyDerivationPBKDF`),
  3,000,000 iterations, 32 bytes. The passphrase is NFC-normalized UTF-8.
- Cipher: ChaCha20-Poly1305 from CryptoKit (`ChaChaPoly`). The whole header
  is the authenticated additional data, so a changed byte anywhere fails.
- Salt and nonce: `SecRandomCopyBytes`.
- Opening refuses an iteration count outside 1,000,000 to 20,000,000 before
  deriving anything, so a forged header cannot weaken or stall it.
- The plaintext is one JSON document: format, the creation time, and per
  profile the row, the items by kind, the flags and the redemption entry.

Nothing but ciphertext and the header is ever written to disk.

### 5.5 The passphrase

Read with `readpassphrase(3)` and `RPP_REQUIRE_TTY`: no terminal, no run.
Export asks twice and compares; at least 12 characters. It is never echoed,
never printed and never in an error. A wrong passphrase on import is reported
as "the passphrase is wrong or the bundle is damaged" (the cipher cannot tell
the two apart) and nothing is written.

### 5.6 The app-alive check

The run is refused when either of these finds the app: a running application
with bundle id `com.claudeusagewidget.app`, or a process whose executable path
ends in `Claude Usage.app/Contents/MacOS/Claude Usage`. A check that cannot
run is a refusal. There is no flag that turns it off for the real stores.

### 5.7 `cuw-signin-move import --in <bundle>`

1. Refuse if the app's process is alive.
2. Ask for the passphrase; open the bundle. Print its SHA-256.
3. Preflight, everything before any write. The run stops, naming each
   problem, when:
   - `credentialsRepairedToKeychain_v2` is not true in the settings (5.8);
   - the settings read through the daemon and from disk disagree;
   - `profiles_v3` exists and is not a JSON array of objects;
   - a bundle profile's id is already in the roster;
   - any item of any kind, or its `-v3bak`, already exists for a bundle
     profile's id (checked without reading its value);
   - a bundle profile's `claudeAccountUUID` or `codexAccountId` equals an
     existing profile's (two profiles on one account share one quota; the
     app's own Sync refuses that);
   - the redeemed-logins record exists and cannot be read or decoded.
4. Print the plan (profiles by label and kind) and ask the owner to type the
   number to import.
5. Write, in this order, keeping a list of what this run created:
   a. each item, the way the app writes it, then read it back and compare;
   b. the redemption entries (3.2);
   c. the flag arrays: each array becomes its old ids plus the flagged
      bundle ids;
   d. the roster: the bytes already in `profiles_v3` are kept exactly as
      they are and the new rows are appended inside the array (an absent key
      becomes an array of the new rows). The result must parse to the old
      rows, unchanged and in order, followed by the new ones.
6. Confirm the settings on disk: the settings file is read until it shows the
   new rows and flags, for up to 30 seconds. The daemon gives no answer at
   write time (see CLAUDE.md, "Preferences degradation"); the file is the
   only witness.
7. **Any failure in 5 or 6 undoes this run**: every item it created is
   deleted, the roster and flags are put back to the bytes read in the
   preflight, and the output says the import did not happen. Redemption
   entries already merged are left; they are one-way tags that can only make
   the app more careful.
8. Print what was imported. Then ask: type `remove` to delete the bundle
   file. Anything else keeps it.

The import never makes a profile active, never writes a tool's live login and
never changes a row that was already there.

### 5.8 Why the import needs the app to have run once

On a Mac where the app has never run, `credentialsRepairedToKeychain_v2` is
unset. The app's first start then runs `runCredentialRepairV2`, which for
every profile id in the roster deletes all five item kinds and re-adds only
the three it knows from the old format (`claude-key`, `api-key`,
`cli-creds`). Every imported Codex and Grok sign-in would be deleted at that
first start.

So the import refuses until the flag is true. The hand steps: start the app
once on the Studio, wait for its icon, quit it. That run sets the flag with
an empty roster and harms nothing. The tool does not set the flag itself.

### 5.9 `--sandbox <dir>`

Every command takes `--sandbox <dir>`. With it, all three stores live under
`<dir>` and nothing real is touched: the Keychain is the file
`<dir>/keychain-db` (passed to `security` as its keychain argument), the
settings are the plist `<dir>/settings.plist`, the record is
`<dir>/claude-redeemed-logins.json`. The app-alive check is skipped there and
only there, because no real store can be reached. It exists for the tests
and for a rehearsal with invented data.

## 6. Output and secrets

- One type owns every line the tool prints. It takes a profile reference
  (masked label or short id), a kind, a count, a path or a status code. It has
  no way to take a credential string.
- Errors are an enum whose cases carry the same things and nothing else.
- `security` runs with its output captured. Its stdout is the value on a read
  and is never printed. Its stderr is never printed either; only its exit
  status is reported.
- No log file, no `os_log`, no temporary file. The only files the tool
  creates are the bundle, the template, and on import the Studio's record
  when it had none.

**A secret on a command line, stated plainly.** The import writes each item
with `security add-generic-password … -w <value>`, exactly as the app does on
every token refresh. The value is an argument of that short-lived process, so
another process on the same Mac can see it while it runs. This is the app's
standing behaviour on both Macs, not a new exposure, and any process of the
same user can already read these items through `security` without a prompt
(that is why the items are created by that tool). The alternatives were
examined: the Keychain API from the tool would stamp the items with the
tool's own signature and every read by the app would prompt; `security -i`
takes commands on its input, but the length of line it accepts is not
documented and was not measured, so it is not relied on. The export never
puts a value on a command line: a read returns it on a pipe.

## 7. Tests

`swift test` in `Tools/SigninMove`. Nothing under XCTest can reach a real
store: the core refuses to build a non-sandbox environment when XCTest is
loaded.

Each Keychain test creates its own keychain with `security create-keychain`
on a temporary path with a test password, plants items it invents (values
carry a random marker made in the test), and deletes the keychain in
teardown with `security delete-keychain`. `create-keychain` can add the file
to the user's keychain search list, and `delete-keychain` takes it out again;
a run that crashed before teardown can leave a dead entry there, which the
next run's setup deletes by the same command.

1. Round trip: export from one sandbox, import into another; every item
   reads back equal, including a multi-line JSON value (the hex path) and a
   value that looks like hex; rows, flags and redemption entries arrive;
   rows that were already in the target are byte-for-byte unchanged;
   `codexHomePath` is dropped.
2. **Control 1, a profile off the list.** A planted profile that is not
   listed: its secret is not in the opened bundle, the Keychain was never
   asked for it (a recording backend), and the output names it as skipped. A
   list entry that matches no profile stops the run and writes no bundle.
3. **Control 2, no secret in any output.** The real executable is run end to
   end in a sandbox under a pseudo-terminal (`/usr/bin/script`), with the
   prompts answered as they appear. Everything it printed is captured and
   searched for every invented value and for the passphrase; the sandbox is
   listed to show it wrote no file but the bundle. The search itself is shown
   to find a planted value in a sample text.
4. The bundle: a wrong passphrase, a changed header byte, a changed
   ciphertext byte, a truncated file and an out-of-range iteration count each
   fail and write nothing.
5. Refusals: the app alive (an injected check); a listed profile that owns a
   live login, by pointer and by being the only one of its provider; the
   daemon and the file disagreeing; an unreadable record; a failed item read;
   an existing bundle path.
6. Import refusals: the v2 flag unset; an id already in the roster; an
   existing item; a duplicate account; a damaged record.
7. Rollback: a write that fails part-way leaves the target as it was.
8. The login tag against a value computed with `/usr/bin/shasum`.

The real preferences path (the daemon) is not exercised by the tests: they
would have to write a domain under the user's Library. It is the smallest
part of the code (read a key, set a key, synchronize) and its result is
checked by the on-disk read-back in step 6 of the import. Its first real run
is the pilot.

## 8. The move, in outline (the full hand steps are a separate page)

1. Both Macs: app 3.0.4 (14). Build the tool from this commit on each Mac, or
   build once and compare the binary's SHA-256.
2. Studio: start the app once, quit it.
3. MacBook: `profiles --template`, the owner marks what moves.
4. MacBook: stop every Claude Code, Codex and Grok session. In the app, make
   a staying profile active for each provider, turn off Launch at login,
   quit the app.
5. **Pilot**: a list of one Claude and one Codex profile. Export, carry the
   bundle across, import on the Studio, start the app there, confirm each
   pilot profile shows fresh usage and can be made active. Quit the Studio's
   app.
6. The rest: export, carry, import, start the app on the Studio.
7. The MacBook's app is not started again while it still holds the moved
   profiles. The copies left in its Keychain are spent or will be; removing
   them is a separate step, not part of this change.

Recovery, plainly: a move that is interrupted, or a profile that does not
work on the Studio, is repaired by signing that account in again by hand.
Nothing in the tool can make that impossible.

## 9. Out of scope

- Removing the moved profiles from the MacBook.
- Moving app-wide settings.
- Any change to the app.
