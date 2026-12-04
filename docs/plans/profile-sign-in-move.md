# Plan: move Claude profile sign-ins to another Mac (export, import, retire)

**Status: STOPPED, not built.** On 3 December 2026 the owner stopped this
work after review round 2 (section 15) and signs the profiles in by hand. No
code was written. This file is kept as the record of the design, its two
review rounds and the measurements, for anyone who takes the idea up again.

Base: `origin/main` d808876 (app 3.0.4, build 14). Branch:
`feat/profile-sign-in-export-import`. The text below is the plan as review
round 2 read it; section 12 says what became of each round 1 finding.

## 1. What this is for

The owner moves the fleet's **Claude** profiles of this app from one Mac (the
MacBook) to another (the Mac Studio) by his own hand, without signing in to
each account again. His personal profiles stay on the MacBook. Codex and Grok
profiles are not moved by this tool: he signs those in by hand on the Studio
(his decision of 4 December 2026, "Claude profiles only").

Three commands do it: an **export** on the MacBook, an **import** on the
Studio, and, once the profiles are seen working on the Studio, a **retire**
on the MacBook that deletes their old copies there.

The rules it is built under:

1. No session ever holds a sign-in. Every command is run by the owner's own
   hand. Tests use invented items in a throwaway keychain.
2. The code never prints, logs or writes a secret outside its one bundle.
   Errors name a profile by label or id, never a value.
3. **No moved sign-in is ever on a command line or in a process list**, in
   any of the three commands, whatever the app itself does when it refreshes
   a token. A sign-in that cannot be written without that is not moved.
4. The bundle is encrypted with a passphrase typed at a prompt. No network
   call.
5. A closed list of profiles, fail closed.
6. Refresh tokens are single use: nothing is exported while the app's
   process is alive.
7. Retire deletes sign-ins, so it is the most careful of the three. It
   deletes only what is on the closed list **and** in a receipt that only an
   import of that very bundle can have written. It deletes by item name and
   reads no value. It runs dry unless deletion is asked for. Its typed
   confirmation is the profile's label for one profile, and for more than one
   the batch's name and the number of profiles. It says before the
   confirmation that there is no way back.

A known limit, stated first because it decides how much the tool can help:
the only way to write a Keychain item without putting its value on a command
line is the `security` tool reading its command on its input, and that input
line has a maximum length (section 7; measured). A stored sign-in longer than
that is refused at the export and is signed in by hand. The export's dry mode
says which profiles fit before anything else is done.

## 2. The shape, and why

A small command-line tool inside this repository, built as its own Swift
package: `Tools/SigninMove/` (library `SigninMoveCore`, executable
`cuw-signin-move`, tests `SigninMoveCoreTests`). The app target is not touched:
no file under `Claude Usage/` changes, and the Xcode project is not edited.

Why not new UI in the app, and why not create the app's storage classes:

- `ProfileStore.shared` cannot be created without side effects. Its `init`
  runs `bootstrapCredentials()`: the one-time v2 repair or the Keychain warm,
  then the v3 item rebuild, the write journal and the notifications.
- The tool must run with the app quit on both Macs.
- The app's own writer puts each value on a command line
  (`KeychainService.saveProfileCredential`); rule 3 forbids that here.

**The app's own decoding code is compiled into the tool, not copied.** The
package's core target holds symbolic links to seven source files of the app,
unchanged: `Shared/Models/Profile.swift`, `ClaudeUsage.swift`,
`APIUsage.swift`, `MenuBarIconConfig.swift`, `NotificationSettings.swift`,
`ClaudeLimitResets.swift` and `Shared/Services/ClaudeLoginLifetime.swift`.
One small file of stand-ins
gives them the six app names they mention and the tool never calls
(`ClaudeCodeSyncService.shared.isTokenExpired` and `extractRefreshToken`,
`Constants.UserDefaultsKeys`, `LoggingService.shared.logStorageError`,
`ClaudeCodeError.tokenRefreshFailed`, `CodexResetCredits.rfc3339Date`,
`CodexWindowPlaceholder.advanced`). None of the six is reached from a
decoder: the hand-written decoders in the linked files are the two in
`MenuBarIconConfig.swift` and the one in `NotificationSettings.swift`, and
they call none of them. So "does the app decode this roster"
is answered by `JSONDecoder().decode([Profile].self, …)` with the app's own
`Profile`, the call `ProfileStore.decodeStoredProfiles` makes; and a login's
tag, completeness and dead-marker test are the app's own
`ClaudeLoginLifetime` functions. (Checked by a build before this plan was
written: section 11.)

The rest of the storage contract is mirrored and cited at source in the code:

| Fact | Source |
|---|---|
| Item service `com.claudewidget.<kind>-<PROFILE UUID>`, account `profile-credential`, label `Claude Usage credential` | `KeychainService.profileCredentialService`, `saveProfileCredential` |
| Claude kinds `claude-key`, `api-key`, `cli-creds`; the other two are `codex-creds`, `grok-creds` | `ProfileStore.CredentialKey` |
| Read: `find-generic-password -s … -a … -w`; exit 44 is absent; output trimmed; an empty value is absent; hex-decoded only when all lowercase hex, even length and starting `7b` | `readProfileCredential`, `decodeSecurityToolPassword` |
| Roster: key `profiles_v3`, a Data value holding a JSON array, in the domain `com.claudeusagewidget.app` | `ProfileStore.Keys` |
| An undecodable roster is replaced by two default profiles at the next start | `ProfileManager.loadProfiles` |
| Pointers `activeProfileId`, `activeClaudeProfileId`, `activeCodexProfileId`, `activeGrokProfileId` | `ProfileStore.Keys` |
| Flags `claudeDeadLogins_v1`, `codexDeadLogins_v1`, `grokDeadLogins_v1`, `claudeContaminatedLogins_v1` (arrays of id strings); `autoSwitchQueue` (array of id strings) | the three services, `SharedDataStore` |
| `claudeLoginAccounts_v1`: tag to `{account, deadline}`; `claudeRefusedLogins_v1`: tag to deadline | `ProfileStore` |
| Redeemed-logins record `~/Library/Application Support/Claude Usage/claude-redeemed-logins.json`: tag to `{state, deadline}` | `FileClaudeRedemptionRecord` |
| Migration flags `credentialsRepairedToKeychain_v2`, `keychainItemsRebuiltViaSecurityTool_v3` | `ProfileStore.bootstrapCredentials`, `rebuildKeychainItemsViaSecurityToolIfNeeded` |
| The Claude tool's own login: Keychain item `Claude Code-credentials`, account the user's short name; file `.credentials.json`, then `credentials.json`, in `~/.claude` | `ClaudeCodeSyncService.readKeychainCredentials`, `credentialFileURLs` |

Three checks come before anything else in every command that touches a store:

- **Which stores**: exactly one of `--real` or `--sandbox <dir>` (section 9).
  With neither, the command prints the usage and does nothing.
- **The app's version**: `CFBundleShortVersionString` 3.0.4 and
  `CFBundleVersion` 14 in `/Applications/Claude Usage.app/Contents/Info.plist`;
  anything else is refused. Residual: the version does not name a commit. The
  hand steps install on both Macs the app built from d808876, whose model
  sources are the ones linked into the tool.
- **One run at a time**: an exclusive lock on `~/.cuw-signin-move.lock`
  (created by the tool, never removed; `<dir>/.lock` in a sandbox). A second
  run against the same stores is refused.

## 3. What moves, and what does not

### 3.1 A profile that can move

A listed profile moves only when all of these hold; otherwise the export
refuses it by name, with the reason:

- its row carries no Codex or Grok key (`codexEmail`, `codexAccountSyncedAt`,
  `codexAccountId`, `codexHomePath`, `grokEmail`, `grokAccountSyncedAt`) and it
  has no `codex-creds` or `grok-creds` item;
- it has at least one of the three Claude items; and when its row says
  `hasCliAccount`, its `cli-creds` item exists;
- its `cli-creds` value, when there is one, is a complete login
  (`ClaudeLoginLifetime.isComplete`) and not the tool's login-expired marker
  (`isDeadMarker`);
- it passes the checks of section 4;
- each of its items is short enough to be written privately (section 7).

### 3.2 What is carried for it

1. **Its Claude items**, each kind that exists, as the string the app itself
   would read. `claude-key` and `api-key` are web session keys; they do not
   rotate, and they go with the profile.
2. **Its roster row, byte for byte.** The export cuts the row's own bytes out
   of the `profiles_v3` array and the import puts those same bytes into the
   other Mac's array. The row is never parsed and written again.
3. **The account the app recorded for its login**: the entry of
   `claudeLoginAccounts_v1` under that login's tag, when there is one. It is a
   fact about that exact credential, not a secret. The app uses it to place a
   renewal with the right profile once the stored access token has expired
   (`ClaudeLoginLifetime.cliLoginReplaces`), and an expired token cannot be
   asked again.

Nothing else is carried. In particular no dead flag, no contaminated flag and
no redemption mark is carried, because a profile that has one is not moved
(section 4).

### 3.3 Deliberately not moved

- Codex and Grok profiles, their items, their home folders.
- The tools' own live logins. The tool never writes them. It reads the Claude
  tool's own login for one purpose, in memory: to compute the one-way tag of
  its refresh token and compare it (section 4). Nothing of it is kept.
- `-v3bak` items (section 4, point 8).
- The two app-wide legacy items under `com.claudeusagetracker.`.
- Every setting that is not a profile's row: pointers, flags, the hand-off
  queue, histories, thresholds, display and alert settings, the priming
  policy (it concerns Codex accounts only:
  `WeeklyPrimePolicy.supportedProviders`).
- The refused-grant record and the redeemed-logins record. A login that
  either one names is not moved.

Nothing on the MacBook is changed by the export: it reads only. What leaves
the MacBook leaves by `retire`.

## 4. Which login is the newest, and what the export refuses

A profile's newest Claude login is in its own Keychain item **except where
the Claude tool holds it**. The tool refreshes its login in its own Keychain
item; the app never redeems a login the tool holds
(`ClaudeRefreshPolicy.decide`) and adopts the refreshed pair back into the
owner's profile at a switch (`resyncBeforeSwitching`) and at the end of
sweeps (`adoptSystemLoginByIdentity`). Between adoptions the owner's item can
hold a pair the tool has already replaced. For a profile the tool does not
hold, the app is the only writer: a redemption stores the rotated pair and
waits for the Keychain queue (`flushKeychainWrites`), and marks the old pair
`consumed` in the redeemed-logins record whether or not the new pair's write
succeeded.

The export therefore refuses, by name and with the way out, in this order.
Points 1 to 6 need no Keychain value; 7 to 11 need the listed items, which
are read only after the owner has confirmed the plan.

1. **Settings that disagree.** The settings are read twice, through the
   preferences daemon and from the settings file, and every key used here
   must be equal in both. The file lags a healthy write by up to ten
   seconds; the message says to wait and run again.
2. **A roster the app would not decode**, or one with two rows of the same
   id (ids compared as canonical UUIDs).
3. **No owner that stays.** `activeClaudeProfileId` must name a profile that
   is not on the list and has a `cli-creds` item. That is the state the hand
   steps leave: a staying profile was made active, which is the app's own
   save of the outgoing login.
4. **Unfinished migrations.** Both migration flags must be true (point 8).
5. **Unknown or doubtful accounts, on either side of the list.** A profile's
   account stamp (`claudeAccountUUID`) is what tells two profiles of one
   account apart, and the app's own history shows it can be missing or wrong
   (CLAUDE.md, "Duplicate accounts", "Which side of a shared account to
   fix"). So:
   - a listed profile with a `cli-creds` item must have a stamp and must not
     be flagged contaminated;
   - no profile that is not listed may have the same stamp as a listed one
     (two profiles on one account can hold the same login; moving one would
     spend the other);
   - every profile that is not listed and has a `cli-creds` item must have a
     stamp and not be flagged contaminated, unless it is flagged dead (a dead
     login cannot be a live copy of a listed one). Without a stamp it cannot
     be shown to be another account.

   Ways out named in the message: leave the app running with that profile
   shown until it is stamped; remove its login in the app; or sign the listed
   account in by hand.
6. **A flagged login.** A listed profile flagged dead is refused.
7. **A login the app has already sent to the token endpoint, or that was
   refused there.** A listed login whose tag is in the redeemed-logins record
   (`pending` or `consumed`) or in `claudeRefusedLogins_v1` is refused. A
   record that exists and cannot be read or decoded stops the run.
8. **A migration backup.** A listed profile with any `-v3bak` item is
   refused, and so nothing of a backup is ever read, moved or deleted. With
   the v3 flag true the app itself no longer reads backups
   (`rebuildKeychainItemsViaSecurityToolIfNeeded`).
9. **The Claude tool's own login.** The tool's Keychain item is read under
   its standard name, and its credentials file when there is one, and the tag
   of each is computed; nothing else of them is kept. The run stops when the
   item is not there under that name (this tool cannot tell a signed-out
   tool from one that keeps its login under another name, and does not
   search the keychain for it), when the item or the file cannot be read, or
   when the item holds no refresh token (the tool's login has expired:
   sign it in first). A listed login whose tag equals the item's or the
   file's **is** the tool's current login and is refused.
10. **The same account as the Claude tool's login.** The account of the
    tool's login is the one the app recorded for that exact credential
    (`claudeLoginAccounts_v1` under its tag; the app records it at the end of
    a sweep, `adoptSystemLoginByIdentityDetailed`). When no account is
    recorded for the item's login, the run stops: start the app, wait two
    minutes, quit it. A listed profile whose stamp is that account, or the
    account recorded for the file's login, is refused: its item may be a
    pair the tool has already replaced.
11. **An item that says something else than its row.** When the app recorded
    an account for a listed login's own tag, it must equal the row's stamp.

What these do not prove, stated plainly:

- A Claude Code session that was started while a profile was the active one
  may still hold that profile's login in memory after a switch away from it
  (CLAUDE.md, "Running sessions keep the previous owner's token for a
  while"). If it renews that login after the export, the copy on the Studio
  dies. For the fleet's export every session is stopped first. For the pilot
  the fleet is running by the owner's decision; the pilot's profile is one
  that has not been the active account since the oldest running session
  started.
- The app's switch adopts the outgoing login only when its evidence allows
  (`adoptionDecision`); a login it did not adopt is overwritten in the tool's
  store and that account needs a fresh sign-in on any Mac. That is the app's
  behaviour at every switch today.

## 5. The four files

| File | Made by | Where it lives | Secret |
|---|---|---|---|
| **List** | `profiles --template`, edited by the owner | exporting Mac | no |
| **Bundle** | `export` | crosses to the importing Mac | yes, encrypted |
| **Export record** | `export` | stays on the exporting Mac | no |
| **Receipt** | `import` | made on the importing Mac, crosses back | no |

No output path may be inside `~/Library`, `~/.claude`, `~/.codex`, `~/.grok`
or `~/.codex-accounts`, or name a link, and all the paths given to one run
must be different files. The receipt must be on an APFS volume, because it is
replaced atomically (5.4); the owner copies it to the drive afterwards. The
other files may be anywhere else.

### 5.1 The list

Plain text. A line is a profile id, then anything. Blank lines and lines
starting with `#` are ignored. To move a profile the owner removes the `#`
from its line. Matching is by id only.

- A profile whose id is not an active line is skipped and named.
- An active line whose id matches no profile stops the run.
- A line whose first word is not a full UUID, or an id listed twice, stops
  the run. An empty list stops the run.

The template writes one line per profile: `# <id>  <kind>  <label>`. The
label is written on that one line with every control character and line
separator replaced, so a label can never start a line of its own.

### 5.2 The bundle

One file, at most 16 MiB. Layout, all integers big-endian: 8 bytes magic
`CUWSIGN1`; 4 bytes format version, 1; 4 bytes iteration count; 32 bytes
salt; 12 bytes nonce; then ciphertext and a 16-byte tag.

- Key: PBKDF2-HMAC-SHA512 from CommonCrypto (`CCKeyDerivationPBKDF`), 32
  bytes. The iteration count of version 1 is exactly 3,000,000; a header
  with any other count is refused before anything is derived. The passphrase
  is NFC-normalized UTF-8.
- Cipher: ChaCha20-Poly1305 from CryptoKit (`ChaChaPoly`). The whole 60-byte
  header is the authenticated additional data.
- Salt and nonce: `SecRandomCopyBytes`; a failure of it, or of the key
  derivation, stops the run.
- The plaintext is one JSON document: the batch's name and id, the time, the
  **manifest** (5.3), the **receipt key** (5.4), and per profile its row's
  bytes, its items by kind and its account-record entry.

The passphrase and key buffers are overwritten after use. Values are held as
bytes, never put into an error, an assertion or a description.

### 5.3 The manifest and the export record

The manifest is the non-secret description of exactly what was exported: the
batch's id and name; the exporting Mac's id (a SHA-256 of its hardware UUID);
the value of `activeClaudeProfileId`; and per profile its id, the SHA-256 of
its row's bytes, and for each item exported its kind and the creation and
modification dates the Keychain shows for it (read without its value).

The same manifest bytes go into the bundle and into the export record. The
export record also holds the bundle file's SHA-256 and the public half of
the receipt key. It is written with `O_CREAT|O_EXCL` after the bundle has
been written and verified.

### 5.4 The receipt

At export the tool makes a new Curve25519 signing key (CryptoKit). The
private half exists only inside the bundle's plaintext; the public half goes
into the export record. The import signs its receipt with the private half.
So a receipt that verifies against an export record was written by an import
that opened that very bundle with the passphrase; an older, edited or
foreign file does not verify.

The receipt's signed body: the batch id; the bundle file's SHA-256; the
SHA-256 of the manifest's bytes; the importing Mac's id; the time; and per
profile its id and the kinds written.

The receipt's path holds a **journal** first: before its first write the
import creates the file there (`O_CREAT|O_EXCL`, flushed) in the state
`incomplete`, naming the batch, the bundle's SHA-256 and the SHA-256 and
length of the roster as it was. Only when everything is confirmed is it
replaced, atomically, by the signed receipt.

## 6. The commands

Everything a person types is read from the terminal (`/dev/tty`). The tool
makes no network call: it uses no URL loading and no socket.

### 6.1 `profiles [--template <path>] [--show-addresses]`

Reads the settings only: no Keychain, no login file. May run while the app
runs. Prints one line per profile: its full id, its kind, its label, when its
usage was last read, and what the settings say of it: the active Claude
profile, flagged dead, flagged contaminated, no account stamp, not a
Claude-only profile.

### 6.2 `export --list <file> --batch <name> --out <bundle> --record <file> [--dry]`

`--batch` names the set (`pilot`, `fleet`): letters, digits and dashes.

With `--dry` nothing is written and nothing is asked, and `--out` and
`--record` are not needed: the run makes every check, reads the listed items
in memory, and prints for each listed profile either that it can move or why
it cannot, with the length of each item and the length that fits. A dry run
may be made while the app runs; it says so and that nothing can be exported
in that state.

1. Take the lock. Refuse if the app's process is alive (6.5). Check the
   app's version and the Keychain (section 7).
2. Read the settings both ways. Decode the roster with the app's decoder.
   Read the list and match it.
3. Find which items exist for every profile, without reading a value.
4. Apply points 1 to 6 and 8 of section 4, and 3.1's row checks.
5. Print the plan: the profiles that move and the ones that stay, each by
   label, kind and full id. Ask the owner to type the number that move.
6. Read the redeemed-logins record and the Claude tool's own login (tags
   only). For each listed profile only, and for each of its items: read its
   dates, read its value, read its dates again. A failed read, or dates that
   moved in between, stops the run and names the profile and kind. Apply
   points 7 and 9 to 11 of section 4 and the rest of 3.1.
7. Refuse if `<bundle>` or the export record's path exists. Ask for the
   passphrase twice (6.6).
8. Check again that the app is not alive.
9. Seal the bundle, write it with `O_CREAT|O_EXCL`, mode 0600, flush. Read it
   back, open it with the same key and compare. Write the export record.
   On any failure both files are removed.
10. Check a last time that the app is not alive; if it is, remove both files
    and say so: a login may have rotated while it was being read.
11. Print the batch's name, per profile the kinds exported, the bundle's
    path and SHA-256, and the export record's path.

Items of a profile that is not listed are never read: only their existence
is looked up.

### 6.3 `import --in <bundle> --receipt <file>`

1. Take the lock. Refuse if the app's process is alive. Check the app's
   version and the Keychain.
2. Ask for the passphrase; open the bundle (the file's SHA-256 is taken from
   the same open file). Print the batch and the SHA-256.
3. Look at the receipt's path. A signed receipt there: refuse (this bundle,
   or another, was already imported with it). A journal of **another**
   bundle: refuse. A journal of **this** bundle: this run resumes it (step
   9). Nothing there: a new import.
4. Preflight, everything before any write. The run stops, naming each
   problem and the way out, when:
   - the bundle was exported on this Mac;
   - either migration flag is not true here (6.7);
   - the settings read both ways disagree, or a flag array is not an array
     of strings;
   - the roster here does not decode with the app's decoder, has two rows of
     one id, or would not decode with the bundle's rows put after it; or an
     incoming id is already in it;
   - an incoming id is named by any of the four pointers, by any of the four
     flag arrays or by `autoSwitchQueue` (a leftover that would give the new
     profile a state it does not have);
   - any item, of any of the five kinds or their `-v3bak`, already exists
     for an incoming id (an import that was interrupted is finished by
     running it again with the same receipt path, step 9; without its
     journal such items are left where they are, name no profile the app
     knows, and that account is signed in by hand);
   - an existing profile has the same account stamp as an incoming one; or
     an existing profile has a `cli-creds` item and no stamp, or is flagged
     contaminated, and is not flagged dead;
   - an incoming login's tag is in this Mac's redeemed-logins record or
     refused record, or the record cannot be read; or `claudeLoginAccounts_v1`
     holds another account under an incoming tag;
   - **the Claude tool's own login here** is not in the state the app needs.
     It is read as in section 4, point 9, with the same stops (the tool must
     be signed in on this Mac, under the standard name). Then the run stops
     when an incoming tag equals the item's or the file's; when no account
     is recorded for the item's login; when an incoming stamp is that
     account; or when `activeClaudeProfileId` does not name an existing
     profile that has a `cli-creds` item and whose stamp is that account.
     The last is what lets the app save this Mac's own login before it first
     applies an imported one (`resyncBeforeSwitching` adopts only into the
     owner), and it means the app's launch repair has no owner to infer: a
     sole profile with a login and no pointer would be made the owner
     without being applied (`resolveProviderActiveAccounts`), and the app
     never renews an owner's login (`ClaudeRefreshPolicy.decide`);
   - an item is too long to be written privately with this Mac's Keychain
     path (section 7).
5. Print the plan (profiles by label, kind and full id, and the kinds each
   brings). Ask the owner to type the number to import.
6. Create the journal (5.4).
7. Write, with the interrupt, hang-up, quit and terminate signals held back,
   checking before each of a, b and c that the app is still not alive:
   a. each item, privately and add-only (section 7); read it back and
      compare; note the dates the Keychain now shows for it;
   b. `claudeLoginAccounts_v1`: the dictionary as it is plus the carried
      entries;
   c. the roster, as a Data value: the bytes already in `profiles_v3` are
      kept exactly and the bundle rows' bytes are put inside the array's
      closing bracket (an absent key becomes an array of the new rows). The
      result was decoded with the app's decoder in the preflight.
8. Confirm on disk: the settings file is read until it shows `profiles_v3`
   as data with exactly those bytes and the account entries, for up to 30
   seconds. The daemon gives no answer at write time (CLAUDE.md,
   "Preferences degradation"); the file is the only witness, read the way
   the app's cold-start fallback reads it. Then check that the app is still
   not alive, and replace the journal with the signed receipt.
9. **A run that resumes a journal** makes the same preflight, with these
   differences, and then steps 7 and 8: an item of the bundle that exists
   must hold exactly the bundle's value, and then is taken as written (the
   journal at this path, naming this bundle, is what makes it this import's
   item); an account entry under an incoming tag that is there with the same
   account is taken as written; the roster must be either exactly as the
   journal says it was (then it is appended) or exactly that with the
   bundle's rows appended (then it is taken as written). Anything else stops
   the run, changes nothing, and prints what was found.
10. **A failure in 7 or 8 in the same run is undone, but only what is still
    exactly as this run left it**: the roster is put back and confirmed on
    disk only if it still holds exactly the bytes this run wrote; an account
    entry is taken out only if the dictionary is still what this run wrote;
    an item is deleted only if the Keychain still shows the dates noted when
    this run added it. What is no longer as this run left it is not touched
    and is listed. When everything was undone the journal is removed;
    otherwise it stays and the output says exactly what remains. If the app
    is found alive, nothing is undone: it may have begun to use the
    profiles.
11. Print what was imported, per profile its kinds, and where the receipt
    is. Then ask: type `remove` to delete the bundle. It is deleted only if
    the path still names the very file that was opened.

The import never writes a pointer or a flag, never writes a tool's live
login and never changes a row that was already there.

### 6.4 `retire --list <file> --record <file> --receipt <file> [--delete]`

Run on the Mac the profiles were exported from, after they are seen working
on the other Mac. It deletes the listed profiles' stored sign-ins from this
Mac. It is the only command that deletes. It reads the list, the export
record, the receipt and the settings, and the Keychain's item names and
dates; it reads no item's value and opens no login file.

**Without `--delete` it is the dry mode**: every check below, the list of
what it would delete, and nothing deleted. A batch is retired whole: one run,
one batch.

1. Take the lock. Refuse if the app's process is alive. Check the app's
   version and the Keychain.
2. Read the export record and the receipt. The run stops unless: the export
   record names this Mac as the exporting one; the receipt is signed and its
   signature verifies with the export record's key; the receipt names the
   same batch id, the same bundle SHA-256 and the SHA-256 of this export
   record's manifest; the receipt's importing Mac is another Mac; and the
   receipt's profiles and kinds are exactly the manifest's.
3. Read the list. Its profiles must be exactly the manifest's: a listed
   profile the receipt does not name, and a profile of the batch that is not
   listed, are each refused and named, and nothing is deleted.
4. The state must be the one that was exported. The settings read both ways
   must agree; `activeClaudeProfileId` must be the manifest's; each
   profile's row must still be byte for byte the exported one (its SHA-256).
   The app encodes the whole roster again at every sweep
   (`ProfileStore.applyUsagePatches`) and a renewal stamps the row
   (`cliAccountSyncedAt`), so a changed row shows that the app has run since
   the export: an item here may then hold the only live copy, and the run
   stops.
5. The items must be the ones that were exported. For each profile, the
   items that exist among the five kinds and their `-v3bak` must be exactly
   the manifest's, each with the manifest's creation and modification
   dates; except that an item of the manifest may be absent (a retire that
   was interrupted is run again). An item that is not in the manifest, or
   one whose dates differ, stops the run with nothing deleted.
6. Print the plan: the batch's name and the bundle's SHA-256; each profile by
   label, kind and full id; under it each item that will be deleted, by its
   item name; then the counts. In the dry mode the run ends here, saying
   that nothing was deleted.
7. With `--delete`, say in plain words before asking: these profiles lose
   their sign-in on this Mac; there is no way back; the copy on the other
   Mac is then the only one; that they work there is the owner's own check.
   Then the typed confirmation:
   - a batch of one profile: its label, exactly as the app stores it (when
     the label has a control character, the first eight characters of its id
     instead, and the prompt says so);
   - a batch of more than one: the batch's name, and then the number of
     profiles.

   A wrong label, name or number ends the run with nothing deleted.
8. Check again that the app is not alive. For each item: read its dates once
   more, and only if they are still the manifest's delete it by name
   (`delete-generic-password -s … -a profile-credential`, in the pinned
   Keychain), then check that it is absent.
9. The rows, the flags, the pointers and the records on this Mac stay as
   they are. A profile with no sign-in is skipped by the app's sweep and by
   the auto-switch (`MenuBarManager.sweepPopulation`, `candidateRejection`).
   The hand steps have the owner delete the retired rows in the app before
   any of those accounts is signed in on this Mac again: a retired row keeps
   its account stamp, and the app would name it the owner of such a login
   (`adoptSystemLoginByIdentity` routes by stamp).
10. Print, per profile, the item names that went and their count. Anything
    that could not be deleted is named and the run ends with an error; the
    same command can be run again.

### 6.5 The app-alive check

The run is refused when either of these finds the app: a running application
with bundle id `com.claudeusagewidget.app`, or a process whose executable path
ends in `Claude Usage.app/Contents/MacOS/Claude Usage`. A check that cannot
run is a refusal. There is no flag that turns it off for the real stores.

### 6.6 The passphrase

Read with `readpassphrase(3)` and `RPP_REQUIRE_TTY` into a 1,024-byte buffer:
no terminal, no run; an entry that fills the buffer is refused rather than
cut; an end of input at the prompt ends the run. Export asks twice and
compares; at least 12 characters, counted after normalization. It is never
echoed, never printed and never in an error. A wrong passphrase on import is
reported as "the passphrase is wrong or the bundle is damaged" and nothing
is written.

### 6.7 What the importing Mac needs first

On a Mac where the app has never run, `credentialsRepairedToKeychain_v2` is
unset, and the app's first start runs `runCredentialRepairV2`, which deletes
every roster profile's items and writes them again, each value as an
argument of a child process; the v3 rebuild does the same once. The import
refuses until both migration flags are true, so that no imported item is
put through either. The tool does not set them.

The very first launch of the app shows the setup wizard and no menu-bar icon
(`AppDelegate.shouldShowSetupWizard`), creates "Account 1" and "Account 2"
(`createDefaultProfiles`) and, when Claude Code is signed in on that Mac,
copies its login into Account 1 and claims the pointer
(`syncCLICredentialsToDefaultProfile`). The account stamp and the recorded
account of the tool's login come with the first sweeps. So the hand steps on
the Studio: start the app, finish its setup, let it run a few minutes, quit
it. That is the state the preflight asks for. An account that is already
signed in on the Studio comes off the list: the import refuses it and names
it.

## 7. The Keychain: one keychain, add-only, and no value on a command line

- **One keychain, named on every call.** In the real mode the tool reads the
  user's default keychain and keychain search list and refuses unless the
  list is exactly that one keychain. Every `security` call it makes then
  names that file, so no call can pick an item out of another keychain. (The
  app's own calls name none and so use the same single keychain.)
- **Reads** are `find-generic-password -s … -a … -w <keychain>`: the value
  comes back on a pipe. **Existence and dates** are the same without `-w`:
  `security` then prints the item's attributes and no value.
- **Writes are private.** The tool starts `security -i <nothing else>` and
  writes one line to its input: `add-generic-password -s … -a
  profile-credential -l "Claude Usage credential" -X <the value as
  hexadecimal> "<keychain>"`. The value is never an argument of any process.
  There is no fallback: if a line would be longer than the limit below, the
  profile is refused before anything is written.
- **Writes are add-only**: no `-U`. An item that exists makes the add fail,
  and nothing is replaced.
- **The limit, measured** on a throwaway keychain (section 11): `security -i`
  took a line of 4,050 bytes and refused one of 4,150. The tool refuses to
  build a line longer than 4,000 bytes. A line is about 195 bytes of fixed
  words, names and the keychain's path, plus two characters for each byte of
  the value; so a value of up to about 1,900 bytes can be written. The exact
  test is made on the line itself: at the export with an allowance of 200
  bytes for the other Mac's keychain path, and again in the import's
  preflight with the real path.
- **Deletes** are `delete-generic-password -s … -a profile-credential
  <keychain>` and only in `retire`.

## 8. Output and secrets

- One type owns every line the tool prints. It takes a profile reference, a
  kind, a count, a path, an item name, a date or a status code. It has no way
  to take a credential string. Control characters in a label are replaced
  before it is printed.
- Addresses: a label, and a part of a file path, that contains `@` is printed
  as `(address hidden)` unless `--show-addresses` is given.
- One type starts every child process. Its arguments are fixed words, item
  names, the account word, the label and a keychain path; a value can only be
  given to it as input for `security -i`. Both pipes are read to the end
  before the tool waits. A child's output is never printed; only its exit
  status is reported.
- No log file, no `os_log`, no temporary file. The files the tool creates are
  the template, the bundle, the export record, the receipt and the lock.

## 9. `--real` and `--sandbox <dir>`

`--real` works on this Mac's real stores: the home folder is the account's
own; the run is refused when `HOME` names another folder or
`CLAUDE_CONFIG_DIR` is set, because the app reads both
(`Constants.ClaudePaths`) and the two must agree on where the files are.

`--sandbox <dir>` works only under `<dir>`, which stands in for the home
folder: the keychain is the file `<dir>/keychain-db`, the settings the plist
`<dir>/settings.plist`, the redeemed-logins record
`<dir>/claude-redeemed-logins.json`, the app's version `<dir>/Info.plist`,
the Mac's id `<dir>/mac-id`, the Claude tool's login the keychain item in
that same file and `<dir>/.claude/`. The app-alive check is a stand-in there
that a test can set. It exists for the tests and for a rehearsal with
invented data.

What keeps a test from ever reaching a real store:

- with neither flag a command does nothing; a test never passes `--real`;
- `--real` is refused when the environment holds `CUW_SIGNIN_MOVE_TESTING`,
  which the test harness sets for every process it starts, and the core
  refuses to build the real stores when XCTest is loaded;
- the sandbox stores are their own type, built from the folder, so no call
  can leave the keychain argument out;
- the sandbox folder must be a real folder, not a link, and not the home
  folder or inside its `Library`, `.claude`, `.codex`, `.grok` or
  `.codex-accounts`; every file the tool opens under it is opened without
  following links and must lie inside it; no environment variable is read
  for a path in this mode.

## 10. Tests

`swift test` in `Tools/SigninMove`. Each Keychain test creates its own
keychain with `security create-keychain` on a fresh temporary path with a
test password, plants items it invents (values carry a random marker made in
the test) and deletes the keychain with `security delete-keychain` and its
folder in teardown. A keychain file created on an explicit temporary path is
not added to the user's keychain search list (measured twice, section 11);
each test checks the list is the same after as before. No test cleans up
after an earlier run.

Every child process the tool starts in a test goes through a recorder: its
arguments and its input are kept for the test's assertions.

1. Round trip: export from one sandbox, import into another, retire in the
   first. Every item reads back equal, including a multi-line value and a
   value that looks like hexadecimal; the rows already in the target and the
   imported rows are byte for byte what they were; the account entries
   arrive; the retired items are gone.
2. **Control, a profile off the list.** A planted profile that is not
   listed: its secret is not in the opened bundle, no call ever asked for
   its value (the recorder shows no `-w` for its item names), and the output
   names it as skipped. A list entry that matches no profile stops the run
   and writes no bundle.
3. **Control, no secret anywhere but the bundle.** The real executable is
   run end to end in sandboxes under a pseudo-terminal, with the prompts
   answered as they appear: an export, an import, a dry retire, a retire,
   and runs that fail (a wrong passphrase, an item that already exists, a
   malformed item, a failed write). Searched, for every invented value, for
   each access token, refresh token and session key inside it, and for the
   passphrase, as they are and as hexadecimal in both cases, base64 and
   JSON-escaped text: everything printed; **the arguments of every child
   process**; the export record, the receipt and the journal; every file in
   the sandboxes other than the bundle and the keychain; and an empty folder
   that `TMPDIR` points at, which must stay empty. The search is shown to
   find a planted value in each of those forms.
4. The bundle: a wrong passphrase, a changed header byte, another iteration
   count, a changed ciphertext byte, a truncated file and a file over the
   size limit each fail and write nothing. The passphrase prompt: no
   terminal, an entry that fills the buffer, and an end of input each end
   the run.
5. Export refusals, one test each: every point of section 4 and every row of
   3.1; an item too long for a private write; the app alive, through the
   command and through the check itself (a stand-in process at a path of the
   same shape); another app version; an existing bundle or export-record
   path; an output path inside a reserved folder or naming a link; two
   arguments naming one file.
6. Import refusals, one test each: every line of the preflight in 6.3. The
   roster tests include a row whose `notificationSettings` is empty, a
   malformed row among the rows already there, and two rows of one id.
7. The receipt: a retire refuses a receipt signed with another key, an
   edited receipt, a receipt of another bundle, an export record of another
   Mac, a receipt whose importing Mac is this one, and a journal in place of
   a receipt.
8. Interruption: the import is stopped (the process is killed) after each
   write, in turn: after an item, after the account entries, after the
   roster, and before the receipt replaces the journal. Each time a second
   run with the same bundle finishes the import and leaves exactly the state
   of an uninterrupted one. A journal of another bundle, and an item of a
   different value under an incoming id, each stop the run.
9. Undo: a write that fails part-way leaves the roster, the account entries
   and the items as they were and removes the journal. When something
   changed in between (the roster rewritten, an item written again) that
   thing is left alone and named.
10. Retire, on the throwaway keychain with invented items:
    - it deletes exactly the manifest's items, and every other item in the
      keychain still reads back equal;
    - **control, a profile off the list** (in the receipt, not on the list):
      refused and named, nothing deleted;
    - **control, a listed profile with no import record** (on the list, not
      in the receipt): refused and named, nothing deleted;
    - the dry mode deletes nothing and prints each item name;
    - a wrong label, a wrong batch name and a wrong number each delete
      nothing;
    - a row changed since the export, a pointer changed, an item written
      again (its date moved), an item added, and a `-v3bak` added each stop
      the run with nothing deleted;
    - a retire killed after its first delete is finished by a second run;
    - the recorder shows no call with `-w` or `-g`, and the files opened are
      only the list, the export record, the receipt, the settings and the
      lock.
11. The Keychain rules: a second keychain holding an item of the same name
    is never read, written or deleted; an add over an existing item fails
    and leaves it; in the real-mode locator (given invented `security`
    output) a search list of two keychains is refused.
12. The store guards: `--real` with the test marker set is refused; a
    command with neither flag does nothing; a sandbox folder that is a link,
    one inside a reserved folder, and a link inside the sandbox each are
    refused.
13. The list and the template: a label with a line break, a label with
    control characters and two profiles of one label; the template is read
    back as no active line.
14. The login tag: equal to a value computed with `/usr/bin/shasum`, for a
    JSON login and for a payload only the app's pattern can read.

The real preferences path (the daemon) is not exercised by the tests: they
would have to write a domain under the user's Library. Its result is checked
by the on-disk read-back in step 8 of the import. Its first real run is the
pilot.

## 11. Measured before this plan was written

Run by this plan's author on the shared Mac, each on its own word from the
fleet's desks, on a throwaway keychain file with invented values or with no
keychain at all. No real store was read.

1. **A keychain file created on an explicit temporary path is not added to
   the user's keychain search list.** The list was the same (one entry, equal
   hash) before the create, after it and after the delete, in two runs.
2. **`security -i` with the value as hexadecimal.** Values of 600 to 1,950
   bytes (lines of 1,349 to 4,050 bytes) were written and read back equal;
   2,000 bytes (a line of 4,150) was refused with exit status 1 and nothing
   written.
3. **The same with the value as quoted text** round-tripped up to 3,900
   bytes. It is not used: it would make the tool quote arbitrary text for the
   `security` tool's own line parser, and the hexadecimal form needs none.
4. **Attributes without the value.** `find-generic-password` without `-w`
   returned 0 and printed a creation date and a modification date, to the
   second, and nothing that names a password. Writing the item again moved
   the modification date.
5. **Add-only.** `add-generic-password` without `-U` over an existing item
   returned 45, through `security -i` and as a plain command, and the item
   kept its value. A delete by name returned 0; a find after it, 44.
6. **The app's sources compile outside the app.** A throwaway Swift package
   whose one target held symbolic links to the seven files of section 2, the
   stand-ins and a short main was built with `swift build` (Swift 6.4.2) and
   run. With the app's own `Profile`: two invented rows were encoded and
   decoded back equal; a row whose `notificationSettings` was emptied was
   refused by the decoder; a row whose `hasCliAccount` was written as the
   number 1 was refused by the decoder. (An eighth file, `LimitWindow.swift`,
   was dropped after a first build: it needs a type from the fleet summary,
   and no profile model names it.)

## 12. Review round 1, and what became of each finding

Codex (C, 25 findings: 6 critical, 17 major, 2 minor) and the Opus checker's
two reads (K1 on the first plan, K2 on the head Codex read).

| Finding | Answer |
|---|---|
| C1 a value on a command line | Rule 3; section 7; no fallback; tests 3 and 11 |
| C2, K2-M1 retire not bound to the import, the Mac or the items | 5.3, 5.4, 6.4 steps 2 to 5; test 7 |
| C3, K1-M2 a roster the app replaces | the app's own decoder (section 2); 6.3 step 4; test 6 |
| C4 the Claude ownership checks | section 4 points 5 and 9 to 11 |
| C5, C7, C8 (Codex, Grok), C18, C20 | Codex and Grok are not moved |
| C6 a migration backup deleted | section 4 points 4 and 8; retire deletes only the manifest's items |
| C8 a failed queued write | section 4 point 7: the old pair is marked consumed and refused |
| C9 the pilot under a running fleet | the owner's order stands; stated in section 4 and on the page |
| C10 a login on the importing Mac that no profile owns | 6.3 step 4, the Claude tool's own login |
| C11 ids already referenced | 6.3 step 4; 6.4 step 9 |
| C12 a subset under a batch's name; a split pair | a batch is retired whole (6.4 step 3) |
| C13 races and undo over newer work | the lock; re-checks; 6.3 step 10 |
| C14 a crash after the roster | the journal and the resume (5.4, 6.3 step 9); test 8 |
| C15 the wrong keychain; overwriting | section 7 |
| C16 the redemption merge | nothing is merged: a marked login is not moved |
| C17 the account and refused records | 3.2 point 3; section 4 point 7 |
| C19 the sandbox can reach a real store | section 9; test 12 |
| C21 a label that changes the list | 5.1; test 13 |
| C22 a profile imported in part | 3.1; kinds in the receipt and the output |
| C23 an output path that is a store | section 5; test 5 |
| C24 the tag's fallback | the app's own function is used |
| C25 the cipher's details | 5.2; 6.6; test 4 |
| K1-M1 a sole imported profile made the owner | 6.3 step 4 |
| K1-M3 a login held outside the item | section 4 points 9 and 10; the stated residual |
| K1-M4 a test reaching a real store | section 9 |
| K1-M5 one of two profiles on one account | section 4 point 5 |
| K1-M6 the exporting Mac's app starts again | retire; the window rule in section 13 |
| K2-M2 a refusal that told the owner to start the app | retire no longer has that refusal |
| K2 minors | 6.1 shows when usage was last read; 6.4 steps 7 and 9; section 13 |

## 13. The move, in outline (the full hand steps are a separate page)

Before: both Macs run app 3.0.4 (14) built from d808876. The tool is built
from this branch on the MacBook and its binary's SHA-256 compared on the
Studio. On the Studio the app is started, set up, left running a few minutes
and quit (6.7).

**The pilot. The fleet still runs on the MacBook; its app is quit for about
fifteen minutes.**

1. MacBook, any time before: `profiles --template`; a pilot list of one
   Claude profile that has not been the active account since the oldest
   running session started; `export --dry` with it.
2. MacBook: quit the app. Export the pilot list as the batch `pilot`.
3. Studio, app quit: import. Start the app. The pilot profile is in the
   roster, shows usage read after the import, and can be made active with
   Claude Code answering as that account.
4. MacBook, app still quit: `retire`, dry first, then with `--delete`. Start
   the app. The fleet has its automatic switch back. Delete the retired row
   in the app.

If the import refuses, nothing was written on the Studio and nothing is
retired: the MacBook's app starts as it was.

**The rest, after the owner parks the fleet.**

5. MacBook: every Claude Code session is stopped. In the app a staying
   profile is made the active Claude one, Launch at login is turned off, and
   after a minute the app is quit.
6. Export the rest as the batch `fleet`. Studio: quit the app, import, start
   the app, check each profile.
7. MacBook: `retire` the batch, dry first, then with `--delete`. After that
   its app may start again with the profiles that stayed.

From its export until its retire, a profile exists on both Macs. The rule in
that window: the MacBook's app does not run, and no session installs or
starts it. Retire checks this as far as it can be seen (6.4 step 4).

The tool cannot know that a profile works on the Studio. Retiring one that
does not leaves that account with no working sign-in on either Mac.

Recovery, plainly: a move that is interrupted, or a profile that does not
work on the Studio, is repaired by signing that account in again by hand.
Nothing in the tool can make that impossible.

## 14. Out of scope

- Codex and Grok profiles.
- Deleting the moved profiles' rows on the MacBook (the owner does that in
  the app).
- Moving app-wide settings.
- Any change to the app.

## 15. Review round 2, and why the work stopped

Round 2 read the plan above. Codex: 3 critical, 15 major, 3 minor. The Opus
checker on the same head: no critical, no major, 11 minor. Nothing was folded
after it: the owner stopped the work.

Codex's findings, in its own order:

1. (critical) Rows carried byte for byte can carry a legacy plaintext
   credential key (`claudeSessionKey`, `apiSessionKey`, `cliCredentialsJSON`)
   into the other Mac's settings: the app's decoder ignores unknown keys.
2. (critical) An account stamp can authorize moving the wrong person's
   login: a listed row passes with a stamp and no account record for its
   current credential; a dead flag is by profile, not by credential; two
   incoming rows can share one login.
3. (critical) A receipt proves possession of the opened bundle, not a real
   import on the intended Mac: a sandbox import, or a second destination,
   produces a receipt the real retire accepts.
4. The Claude tool's login can sit under a hashed Keychain name or in the
   second credentials file, unseen by the check.
5. The importing Mac's owner profile may not hold the tool's current pair;
   the first switch then loses it.
6. A complete login can be past its server deadline
   (`deadlineBlocksSwitch`).
7. The app can start, write and exit between two process checks; the tool's
   lock does not bind the app.
8. Item dates are to the second, and the lookup and the delete are two
   steps; the record is not bound to the user and the keychain file.
9. The import's undo can delete an account entry that was there before.
10. Crash recovery collides with the preflight's own refusals; the journal
    has no per-item progress; the outline restarts the exporting Mac's app
    after a partial import.
11. Nothing checks that the manifest inside a bundle matches the payload
    beside it.
12. The keychain's path is put into the `security -i` line as text.
13. Cleanup can remove a file the run did not create; `~/.claude.json` is
    not a reserved path; the template is not created exclusively.
14. A row with only a web session key is reported as a working profile.
15. The pilot's evidence is weak at both ends (a 30-entry switch history; a
    usage time that can advance without a successful read).
16. Personal profiles are not protected independently of the list; an id
    prefix can stand in for the label.
17. "The only copy" can be false: bundle copies remain; the tool's live
    store is not looked at on retire.
18. Core dumps and files created and removed during a run are outside the
    secrecy test.
19. (minor) The dry export reads values while the app runs.
20. (minor) Several descriptions of the source need correcting.
21. (minor) The receipt's atomic replacement needs a staging file; the
    passphrase reader's end-of-input case.

The checker's minors include one that would have stopped every run: the
Claude tool may keep its login under a hashed Keychain item name
(`ClaudeCodeSyncService.resolveServiceName`).

**Why it stopped.** Three kinds of finding came back in both rounds, after
two rewrites, which says the plan was patching symptoms. Each has a closed
fix, and each fix needs something beyond what this tool was allowed:

- **Whose sign-in is this really.** Stamps and pointers can be wrong. The
  certain test is to compare a one-way tag of every profile's stored login,
  the ones that stay included, and of the Claude tool's own login. That
  means reading every sign-in on the Mac in memory, not only the listed
  ones.
- **Did the other Mac really import it.** That needs a key made on the
  importing Mac before the export, and one more crossing of the drive.
- **The app can start in the middle.** Nothing outside the app can close
  that. The app would have to honour the tool's lock, or the export and the
  import would have to be part of the app.

A later attempt should start from the third point: build it into the app,
where one process is the only writer and can also ask the account service
whose login a token is. What this attempt leaves that is still true: the
measurements of section 11; the fact that the app's `Profile` decoder
compiles outside the app from seven source files and six stand-ins; and the
two review rounds as a checklist of what such a feature must answer.
