# Trial guide

Status: **Proposed** (GC-12, [#174](https://github.com/guneet-xyz/shinan/issues/174);
replaces M2-13's guide, [#93](https://github.com/guneet-xyz/shinan/issues/93)).

This guide is the how-to for the trial of Shinan on its own projects, on the
Git-based catalog (v0.4.0,
[plan §4.4](build-plan-git-catalog.md#44-restarting-the-trial)). The
[roadmap](roadmap.md#4-proof-of-concept) owns the rules of the trial; this
guide adds what people and agents do. It covers the **catalog part**, which
restarts now after the pause for the Git rewrite (owner, GD-13). The task
part (M3) and the presence part (M4) are added when they are built.

Every path, command and page name here was checked against v0.4.0 as built
and deployed on 2026-11-29 (Shinan `4af5fb1`,
[infra/musashi#156](https://git.guneet.dev/infra/musashi/issues/156)) and
OpenCode v2.3.0 on Daedalus.

## Contents

1. [For Guneet](#1-for-guneet)
2. [For agents: restarting](#2-for-agents-restarting)
3. [The setup on Daedalus](#3-the-setup-on-daedalus)
4. [Changing the trial catalog](#4-changing-the-trial-catalog)
5. [During the trial](#5-during-the-trial)
6. [How the trial ends](#6-how-the-trial-ends)
7. [Appendix: drafts for the `workspace` repository](#appendix-drafts-for-the-workspace-repository)

## 1. For Guneet

### Before your agent starts (about 10 minutes)

1. **Make a new token for OpenCode on Daedalus** (the setup command asks for
   one, and the old one can't be shown again). In **Your agents**, on
   OpenCode on Daedalus, choose **Replace token…** (sign in again if asked).
   Keep the tab with the token open, and open **Set up this agent** from it.
2. **Run the setup command on Daedalus,** as root, in a terminal (not an
   agent session). First, so the clone lands on the data disk:

   ```sh
   mkdir -p /mnt/projects/shinan-catalog && { [ -e ~/shinan-catalog ] || ln -s /mnt/projects/shinan-catalog ~/shinan-catalog; }
   ```

   Then copy step 2's command from **Set up this agent**, run it, and when it
   asks, go back to the token tab, copy the token and paste it. It ends with
   "Done. The catalog is in ~/shinan-catalog/main."

3. **Check it:**
   - in the same terminal, `git -C ~/shinan-catalog/main ls-remote origin`
     lists `main` without asking for anything;
   - in the browser, **Catalog → Recent changes** shows "Bring the catalog
     over from Shinan 0.3 (revision 18)" by Shinan, pages read as before, and
     none says "Catching up with the latest changes…".
4. **When the coordinator confirms the trial's OpenCode files are updated**
   ([3.2](#32-the-opencode-files); the coordinator applies that change, not
   you), **tell your agent:** "The trial is back on: reload the `shinan`
   skill and follow section 2 of Shinan's docs/trial.md." The paused trial
   session in `/mnt/projects/shinan` can carry on, or start a new one there.

### After your agent has redone the two pages (about 5 minutes)

1. Open **Catalog → Recent changes.** Above the import you should see
   Container registry and Start here, each by "guneet, through OpenCode on
   Daedalus".
2. Open **Settings › Security log.** It shows a **Catalog fetches** entry for
   OpenCode on Daedalus (summarised hourly, so within an hour of the
   agent's first fetch), and the agent's test push refused as "Push refused:
   it held a secret".
3. Open **Start here** and one page you know well (Musashi), and check they
   read right.

That's it. The weekly comparison starts again
([5.2](#52-the-weekly-comparison)), and your trial time stays under an hour a
week.

Never paste the token anywhere but the setup command's prompt: not into an
agent session, an issue or a file. If it leaks, revoke it in **Your agents**
([3.4](#34-if-the-token-leaks-or-the-trial-pauses)).

## 2. For agents: restarting

Work from `/mnt/projects/shinan` (or a task worktree there), where the trial
configuration loads the `shinan` skill. Load the skill first; it is the
reference for reading and pushing the catalog. Never read, print or copy the
token file.

1. **Open the trial's tracking issue** in `guneet-xyz/shinan`, labelled
   `trial`: one long-lived issue, with a comment per restart step and per
   week ([5.2](#52-the-weekly-comparison)).
2. **Check the setup and the push checks** ([3.3](#33-checks-after-the-setup),
   the agent's part): the skill loads, `shinan.catalog` and `shinan.by`
   answer, `ls-remote` works, a branch can be pushed and deleted, a fake
   secret is refused, and a push over 64 MiB is refused with 413. Record
   each result in the tracking issue.
3. **Redo waiting proposal #8 (`service/container-registry`).** M2 held it
   because the secret check flagged its pinned link to Shinan's decision
   D-054 ([#157](https://github.com/guneet-xyz/shinan/issues/157), fixed in
   GC-3a); v0.4.0 did not apply it (GD-12). Fetch, and check whether
   `service/container-registry.md` is on `origin/main`:
   - if not, seed it from its owning sources as [4.2](#42-how-each-fact-is-recorded)
     says (its map entry is `catalog/services/container-registry.md` in the
     `workspace` repository), and add the relations to it that other trial
     pages left out because it was missing;
   - if it is, recheck it the same way and record what changed.

   Push it as the skill's `references/changing.md` says. Nothing is copied
   from the old proposal or from memory: copying is not checking.

4. **Redo waiting proposal #19 (Start here)** after #8, since its steps point
   to the trial pages. Write `start-here.md` with the two paths of
   [catalog §11](catalog.md#11-start-here):
   - **for agents:** the `workspace` repository's policies by URL, because
     policies stay there during the trial (D-018): `AGENTS.md`,
     `docs/access-and-safety.md`, `docs/maintenance.md` and
     `docs/collaboration.md`; then the trial note
     ([appendix A](#a-trial-note-in-docscollaborationmd)); then the lists
     `discrepancies` and `known-unknowns`;
   - **for people:** the three projects and their deployments, the three
     machines, the services the projects depend on, and the owner.

   Lists are `discrepancies`, `due-for-recheck`, `known-unknowns` or
   `recent-changes`; the old `waiting-for-approval` list is gone and is
   refused (`start-here-invalid`).

5. **Tell the owner** the two pages are pushed, with `main`'s commit, so they
   can do [the second part of section 1](#after-your-agent-has-redone-the-two-pages-about-5-minutes).
6. **Open the `workspace` repository PR** for the trial note and the Daedalus
   entry ([appendix](#appendix-drafts-for-the-workspace-repository)), through
   that repository's own workflow (a Forgejo issue, a task worktree, review).
   The owner reviewing it is recommended; merging it needs no deployment
   approval.
7. **Take the first R6 sample** in the first week
   ([5.4](#54-what-to-record)): 30 facts rechecked at their owning sources,
   from the seeded pages.

## 3. The setup on Daedalus

Decided (owner, M2-Q3, implementing O-38): Shinan is enabled for the trial
projects only, by OpenCode files in their folders. What changed with the
Git-based catalog (D-059, D-063): agents read and change the catalog in a Git
clone, with the `shinan` skill, instead of through MCP.

### 3.1 What is where

| What                               | Where                                                                                                                                                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The token                          | `/root/.config/shinan/token`, `0600` in a `0700` folder, written by the setup command                                                                                                                               |
| The clone                          | `/mnt/projects/shinan-catalog/main`, reached as `~/shinan-catalog/main` (`/root/shinan-catalog` is a link to `/mnt/projects/shinan-catalog`); agents' worktrees go beside it, `/mnt/projects/shinan-catalog/<task>` |
| Git's credential helper            | In the clone's own configuration (`.git/config`), only for `https://shinan.guneet.dev`, written by the setup command                                                                                                |
| `shinan.catalog`, `shinan.by`      | Root's global Git configuration: the clone's folder, and `guneet via opencode-daedalus`                                                                                                                             |
| The skill, for trial projects only | `/mnt/projects/shinan/opencode.jsonc`, `/mnt/projects/mon/opencode.jsonc`, `/mnt/projects/easyshell/opencode.jsonc` ([3.2](#32-the-opencode-files))                                                                 |

Only one thing differs from the generic **Set up an agent** page: the clone's
folder. The page's command clones into `~/shinan-catalog/main`; on Daedalus,
agents' work belongs on the data disk under `/mnt/projects/<project>/<task>`,
so `~/shinan-catalog` is made a link to `/mnt/projects/shinan-catalog` first
(section 1, step 2). The command itself is not copied here: it is the page's,
built and tested in `@shinan/skill/setup`
([agent integrations](agent-integrations.md#setting-up-an-agent-with-a-hand-made-token)),
and has already changed once.

The page's step 3 (merging the skill into the global OpenCode config) is also
replaced on Daedalus by the three folder files of 3.2, so that only trial
projects get the skill (O-38).

"Root only" protects the token from other users, not from agents: agent
sessions on Daedalus run as root. The skill's rule is the real control (never
read, print or copy the token); OpenCode's policies in 3.2 are a backstop,
and revocation is the remedy.

### 3.2 The OpenCode files

The three files today (M2) hold the catalog's MCP server and the skill. The
catalog's MCP tools are gone in v0.4.0 (D-063). `/mcp` itself stays, with one
tool, `workspace_context`, for M3's tasks
([plan §2.13](build-plan-git-catalog.md#213-mcp-after-this-change)); the
trial does not use it until M3, so the entry goes (plan §2.12, step 5).

**The coordinator applies this change after this guide is merged,** and
tells the owner (section 1, step 4). These files are outside every
repository; the owner and agents do not edit them themselves. The same new
content goes in all three files:

```jsonc
// Shinan trial: Shinan's skill for this project's folder only.
// Owned by docs/trial.md in guneet-xyz/shinan; recorded in the workspace
// repository's Daedalus entry. Agents reach the catalog through Git, with
// the credential helper in the clone; never put the token here.
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://shinan.guneet.dev/skills/"],
  "policies": [
    {
      "action": "tool.use",
      "resource": "read:/root/.config/shinan/*",
      "effect": "deny",
    },
    {
      "action": "tool.use",
      "resource": "external_directory:/root/.config/shinan*",
      "effect": "deny",
    },
    {
      "action": "tool.use",
      "resource": "shell:*.config/shinan*",
      "effect": "deny",
    },
  ],
}
```

As a change to each of the three files (the record of what changed):

```diff
-// Shinan trial: Shinan's MCP server and skill for this project's folder only.
+// Shinan trial: Shinan's skill for this project's folder only.
 // Owned by docs/trial.md in guneet-xyz/shinan; recorded in the workspace
-// repository's Daedalus entry. The token is read from a root-only file; never
-// write it here.
+// repository's Daedalus entry. Agents reach the catalog through Git, with
+// the credential helper in the clone; never put the token here.
 {
   "$schema": "https://opencode.ai/config.json",
-  "mcp": {
-    "servers": {
-      "shinan": {
-        "type": "remote",
-        "url": "https://shinan.guneet.dev/mcp",
-        "oauth": false,
-        "headers": {
-          "Authorization": "Bearer {file:/root/.config/shinan/token}",
-        },
-      },
-    },
-  },
   "skills": ["https://shinan.guneet.dev/skills/"],
+  "policies": [
+    {
+      "action": "tool.use",
+      "resource": "read:/root/.config/shinan/*",
+      "effect": "deny",
+    },
+    {
+      "action": "tool.use",
+      "resource": "external_directory:/root/.config/shinan*",
+      "effect": "deny",
+    },
+    {
+      "action": "tool.use",
+      "resource": "shell:*.config/shinan*",
+      "effect": "deny",
+    },
+  ],
 }
```

- **The skill** loads from `https://shinan.guneet.dev/skills/`, unchanged;
  OpenCode fetches the new version by itself, since the version is a hash of
  the files.
- **The policies** are a backstop that keeps OpenCode's tools away from the
  token's folder: its `read` tool, its `grep` and other tools that reach
  outside the project (through the `external_directory` check), and shell
  commands that name `.config/shinan`. OpenCode applies policies after every
  agent's own rules and saved approvals, so an agent that allows everything
  (Daedalus has a global one) cannot override them, unlike a `permissions`
  rule. The paths are absolute, as tested. Checked by the reviewer of #217
  with OpenCode v2.3.0, with the paths pointed at a scratch folder: `read`,
  `grep`, `head <file>` and `cd /root && head <relative path>` were all
  refused ("Blocked by configuration policy"); `opencode debug config` loads
  the file. **The shell check is best effort:** OpenCode's scanner reads
  command text, and a command that builds the path some other way can still
  reach the file. The skill's rule is the real control.
- **Scope** is as before: OpenCode merges every `opencode.json(c)` from the
  session's folder up to the root, so each file reaches every session below
  its folder and nothing else. Sessions in `/root/shinan`, `~/workspace` or
  other projects do not get the skill or the policies.

### 3.3 Checks after the setup

From v0.4.0's deployment record
([infra/musashi#156](https://git.guneet.dev/infra/musashi/issues/156),
"For the owner"), split between the owner and the agent so that none is
dropped.

**The owner's** (section 1, step 3), as root in a terminal on Daedalus, and
in the browser:

1. **Fetching works through the helper:**

   ```sh
   git -C ~/shinan-catalog/main ls-remote origin
   ```

   It lists `HEAD` and `refs/heads/main` (at the import, or later once agents
   push) without asking for a password.

2. **The browser:** **Catalog → Recent changes** shows "Bring the catalog
   over from Shinan 0.3 (revision 18)" by Shinan; pages read as before; none
   says "Catching up with the latest changes…". After the agent's checks,
   **Settings › Security log** shows **Catalog fetches** for OpenCode on
   Daedalus (summarised hourly) and "Push refused: it held a secret".

**The agent's** (section 2, step 2), from a session in `/mnt/projects/shinan`,
each result recorded in the tracking issue. Each check uses a throwaway
branch in a worktree beside the clone, and removes it.

1. **The setup:** the `shinan` skill loads;
   `git config --global --get shinan.catalog` prints the clone's folder and
   `git config --global --get shinan.by` prints `guneet via opencode-daedalus`;
   from `/root` or another project's folder, `opencode debug config` shows no
   Shinan skill.
2. **Fetching:** in the clone, `GIT_TERMINAL_PROMPT=0 git ls-remote origin`
   lists `main`.
3. **A branch is pushed and deleted:**

   ```sh
   cd "$(git config --global --get shinan.catalog)" && git fetch -q origin
   git worktree add -q -b trial-check ../trial-check origin/main && cd ../trial-check
   echo "A check of the trial's setup, deleted at once." > trial-check.txt
   git add trial-check.txt && git commit -qm "Check that a branch can be pushed and deleted"
   GIT_TERMINAL_PROMPT=0 git push origin HEAD:refs/heads/trial-check
   GIT_TERMINAL_PROMPT=0 git push origin --delete trial-check
   ```

   Git prints `* [new branch]`, then `- [deleted]`. (Shinan adds `remote:`
   lines to an accepted push only when there are warnings.)

4. **A secret is refused,** with a fake private key made up on the spot (no
   real key):

   ```sh
   cd "$(git config --global --get shinan.catalog)" && git fetch -q origin
   git worktree add -q -b secret-check ../secret-check origin/main && cd ../secret-check
   printf -- '-----BEGIN %s PRIVATE KEY-----\n%s\n-----END %s PRIVATE KEY-----\n' OPENSSH "$(head -c 300 /dev/urandom | base64 -w0)" OPENSSH > secret-check.txt
   git add secret-check.txt && git commit -qm "Check that Shinan refuses a secret"
   GIT_TERMINAL_PROMPT=0 git push origin HEAD:refs/heads/secret-check
   ```

   The push fails with "Shinan refused this push. Nothing was changed.", and
   a line with `secret` and "looks like a private key (value not shown;
   fingerprint sha256:…)".

5. **A push over 64 MiB is refused** before Shinan reads it:

   ```sh
   cd "$(git config --global --get shinan.catalog)" && git fetch -q origin
   git worktree add -q -b size-check ../size-check origin/main && cd ../size-check
   head -c 70M /dev/urandom > size-check.bin
   git add size-check.bin && git commit -qm "Check that Shinan refuses a push over 64 MiB"
   GIT_TERMINAL_PROMPT=0 git push origin HEAD:refs/heads/size-check
   ```

   The push fails with HTTP 413 (Git prints `RPC failed; HTTP 413`).

Then remove the three worktrees and their branches:

```sh
cd "$(git config --global --get shinan.catalog)"
for b in trial-check secret-check size-check; do git worktree remove --force ../$b && git branch -D $b; done
```

### 3.4 If the token leaks or the trial pauses

The owner revokes the token in **Your agents**; it stops working at once
([identity §7.5](identity.md#75-revocation)), and Git then fails with
"Authentication failed" instead of asking for a password. To switch Shinan
off for the trial folders without deleting anything, remove the `skills`
entry from the three files of 3.2. A leaked token is a pause condition
([roadmap §4.6](roadmap.md#46-running-the-trial), RM-10).

## 4. Changing the trial catalog

### 4.1 The trial pages

Decided (owner, O-71, widened by M2-Q9 on 2026-11-18,
[roadmap §4.3](roadmap.md#43-the-catalog-during-the-trial)): 17 entities,
plus `person/guneet`, who owns them. The map entry is the `workspace`
repository file an agent reads to find the owning sources; the four
deployment services have none of their own, so their map is the project
entry's deployment part.

| Page                         | Map entry in the `workspace` repository                                 |
| ---------------------------- | ----------------------------------------------------------------------- |
| `machine/musashi`            | `catalog/machines/musashi.md`                                           |
| `machine/anzen`              | `catalog/machines/anzen.md`                                             |
| `machine/daedalus`           | `catalog/machines/daedalus.md`                                          |
| `service/ingress`            | `catalog/services/ingress.md`                                           |
| `service/container-registry` | `catalog/services/container-registry.md`                                |
| `service/cloudflare-dns`     | `catalog/services/cloudflare-dns.md`                                    |
| `service/obscuro`            | `catalog/services/obscuro.md`                                           |
| `service/email`              | `catalog/services/email.md`                                             |
| `service/forgejo`            | `catalog/services/forgejo.md`                                           |
| `service/monitoring`         | `catalog/services/monitoring.md`                                        |
| `service/shinan`             | `catalog/projects/shinan.md`, "Deployment"                              |
| `service/mon-private`        | `catalog/projects/mon.md`, private board                                |
| `service/mon-public`         | `catalog/projects/mon.md`, public board                                 |
| `service/easyshell`          | `catalog/projects/easyshell.md`, "Deployment and cross-project context" |
| `project/shinan`             | `catalog/projects/shinan.md`                                            |
| `project/mon`                | `catalog/projects/mon.md`                                               |
| `project/easyshell`          | `catalog/projects/easyshell.md`                                         |

Adding more pages needs the owner (O-71, M2-Q9).

### 4.2 How each fact is recorded

The skill (`references/facts.md` and `references/changing.md`) is the
reference; the trial adds these rules:

1. **Entries are a map, not a source.** Read the map entry at the current
   `origin/main` of the `workspace` repository, note its revision, and use
   it only to find owning sources (O-71 as amended, M2-Q10).
2. **Check each fact at its owning source,** within existing access: the
   repository or its README, the infrastructure repository's stack
   documentation, the git host, a public HTTPS request, a public DNS query.
   Pointers (repository URLs, documentation links, IDs) are checked by
   opening them. A fact you cannot check within existing access is
   `unknown`, with a note why; never widen access (P6): no new SSH
   connections, scanning, logins or credentials.
3. **Fact checks by hand:** `checked` is the real time of the check, never
   rounded; `by` is `guneet via opencode-daedalus` (from `shinan.by`), and
   Shinan refuses a fact check that names anyone but the agent that first
   pushed it (D-066).
4. **No secrets.** Only where a secret lives, as a `secrets-in` relation to
   `service/obscuro` with the namespace as its `item`
   ([catalog §7.2](catalog.md#72-where-secrets-live)). Tailnet addresses and
   SSH host-key fingerprints are not secrets.
5. **Relations only between trial pages.** A relation to something outside
   the 17 is written in the body as prose with a link to the owning
   repository, and listed in the session's report.
6. **Dated history stays in the body;** current-state claims become facts
   ([catalog §2.5](catalog.md#25-body)). No `imported_from`: trial pages are
   not imports.
7. **Push** with a commit message naming the map entry's path and revision.
   If Shinan refuses the push, do what the output's last lines say; the
   skill's `references/changing.md` explains every refusal code and what to
   do. A warning (such as a secret-looking value) does not block: fix the
   cause if it is yours.

Each session ends with a short report in its issue: the pages changed, the
facts recorded as `unknown` and why, the relations left out, and anything in
the map entry that the owning source contradicted (a trial finding,
[5.3](#53-trial-findings)).

## 5. During the trial

### 5.1 Keeping both in step

Decided (owner, O-72, a "catalog proposal" read as a push since D-060): when
an agent updates a trial page's entry in the `workspace` repository, it also
pushes the same change to Shinan's catalog, checked the same way, within two
days (the R7 window). Agents in trial folders are told this by the trial
note; agents elsewhere are not, so the weekly comparison catches what they
change. Where the two disagree, agents act on the `workspace` repository's
version ([roadmap §4.3](roadmap.md#43-the-catalog-during-the-trial)).

### 5.2 The weekly comparison

Once a week, by an agent session in `/mnt/projects/shinan`:

1. Take a sample of trial pages, and the `workspace` commits since last week
   that touch their map entries.
2. Compare the clone's `origin/main` with the `workspace` repository's
   `origin/main` (both fetched, revisions noted), page by page for the sample.
3. Note each difference, and whether Shinan got the matching push within two
   days (matched, late or missing); push what is missing, checked at the
   owning source.
4. Recheck where the two disagree and fix it where the evidence shows the
   error (Shinan, or a `workspace` PR); file a finding for each.
5. Add one comment to the tracking issue: both revisions, the counts, the
   differences and the findings.

### 5.3 Trial findings

Bugs, gaps and friction are GitHub issues in `guneet-xyz/shinan` with the
**`trial`** label ([roadmap §4.4](roadmap.md#44-tasks-during-the-trial)),
plus `bug` or `enhancement` where they fit, so they can be recorded even when
Shinan is down. Each says what happened, where (page, push, screen), the
evidence (never secret values or tokens; a refusal's `remote:` lines are
fine), which readiness criterion it touches, and whether it is a pause
condition. A refused push that the skill explains is not a finding by
itself; one the skill does not explain, or repeated refusals that block
work, are.

### 5.4 What to record

Agents prepare every sample and the owner spot-checks (decided, owner, O-77),
for the criteria of [roadmap §5](roadmap.md#5-readiness-criteria):

| Criterion               | What is recorded                                                                                                                                                                       |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R5 Provenance           | That every fact has a state, a source and a check time, or is `unknown`. Checks on push enforce most of it; any exception is a finding.                                                |
| R6 Catalog accuracy     | Samples of 30 facts rechecked at their owning sources: correct, correctly stale or `unknown`, or wrong with the reason. The first sample is taken in the first week after the restart. |
| R7 Catalog kept current | The weekly comparison's counts, and stale or `unknown` facts fixed as a side effect of task work.                                                                                      |
| R11 Security            | Secret refusals and warnings on push; any secret on `main` is a pause condition, removed with a purge (the skill's "After a purge") and rotated at its source.                         |
| R12 Useful to the owner | Each time the owner falls back to the `workspace` repository for a trial question, a finding or a note in the tracking issue.                                                          |
| R13 Useful to agents    | Sessions that took context from Shinan or from the `workspace` repository. Agent sessions are recorded only from M4.                                                                   |
| The owner's time        | Minutes spent on trial work each week, against the one-hour cap (O-77).                                                                                                                |

### 5.5 If Shinan is down or wrong

Agents read the clone as of its last fetch (saying how old it is), carry on
from the `workspace` repository, which stays the source of truth (D-018),
and file a finding; nothing in the trial may block real work
([roadmap §4.4](roadmap.md#44-tasks-during-the-trial)). The pause conditions
are in [roadmap §4.6](roadmap.md#46-running-the-trial) (RM-10): a secret
exposed through Shinan, data loss, Shinan blocking real work for more than a
working day, or an access rule failing. On a pause the owner revokes the
token or removes the skill entry ([3.4](#34-if-the-token-leaks-or-the-trial-pauses));
resuming is the owner's decision.

## 6. How the trial ends

The [roadmap](roadmap.md) owns this; in short:

- **G1** ([roadmap §2](roadmap.md#2-phases)): two weeks after M4 is deployed,
  no pause condition is active and R2, R5 and R11 are met; the owner decides
  whether to continue into phase 2.
- **Length:** at least four weeks with M4 deployed (R1,
  [roadmap §4.6](roadmap.md#46-running-the-trial)).
- **G2:** the owner judges readiness from the weekly readiness report
  ([roadmap §5](roadmap.md#5-readiness-criteria)).
- **Then the migration** of the `workspace` repository, a 30-day rollback
  window, and **G3** ([roadmap §6](roadmap.md#6-migrating-the-workspace-repository)).
- **Or a pause** (5.5), or extending the trial with a reserve project if it is
  too small (R1).

## Appendix: drafts for the `workspace` repository

Text only. An agent proposes it at section 2, step 6, through that
repository's [collaboration](https://git.guneet.dev/guneet/workspace/src/branch/main/docs/collaboration.md)
workflow. The task and plugin parts of the note come with M3 and M4
([roadmap §4.5](roadmap.md#45-agents-in-the-trial)).

### A. Trial note in `docs/collaboration.md`

A new section after "Task authority", three sentences (product owner, #174):

```markdown
## Shinan trial

For Shinan, mon and easyshell, keep [Shinan](../catalog/projects/shinan.md)'s
catalog up to date by pushing to it whenever you update one of its pages
here, as the `shinan` skill says. If Shinan is down, use this repository
alone. Shinan's [trial guide](https://github.com/guneet-xyz/shinan/blob/main/docs/trial.md)
owns the details.
```

### B. Daedalus entry, `catalog/machines/daedalus.md`, under "Storage and agent work placement"

```markdown
- **Shinan trial** (owner decision, <date>,
  [shinan#174](https://github.com/guneet-xyz/shinan/issues/174)): the
  catalog clone is `/mnt/projects/shinan-catalog/main` (reached as
  `/root/shinan-catalog/main`, a link), with agents' worktrees beside it in
  `/mnt/projects/shinan-catalog/<task>`. Git's credential helper for
  `https://shinan.guneet.dev` is in the clone's own configuration and reads
  the root-only token file `/root/.config/shinan/token`, written by the owner.
  The OpenCode files `/mnt/projects/shinan/opencode.jsonc`,
  `/mnt/projects/mon/opencode.jsonc` and `/mnt/projects/easyshell/opencode.jsonc`
  load Shinan's skill for those folders only; they hold no secret. Their
  content is owned by Shinan's
  [trial guide](https://github.com/guneet-xyz/shinan/blob/main/docs/trial.md#32-the-opencode-files).
```

### C. Changelog entry

```markdown
## <date> (Shinan trial restarted on the Git-based catalog)

- Add the [Shinan trial note](docs/collaboration.md#shinan-trial) and record
  the catalog clone and OpenCode files in the
  [Daedalus entry](catalog/machines/daedalus.md). See
  [shinan#174](https://github.com/guneet-xyz/shinan/issues/174) and
  [issue #<n>](https://git.guneet.dev/guneet/workspace/issues/<n>).
```
