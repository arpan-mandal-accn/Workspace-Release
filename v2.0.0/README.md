# v2.0.0 - 2026-12-25

The platform is now **GenWizard Secure Workspace**. The new name is used everywhere: the dashboard,
emails, folders, services, the database and the package names. Scripts, schedules, API keys and the
API work as before. This release also adds **Deployment** (dev to prod through GitHub packages, with
approval), **Code review**, per-user **colour themes**, allowed recipients for **script email** and a
regrouped **Settings** page.

**Both the server AND the agent changed. A server or device installed before the rename (1.6.x) is
moved with the one-time migration scripts, not the patch.**

> ### Read this before upgrading
>
> **1. Snapshot the server first.** The migration moves folders and renames the database, which is
> effectively one-way. It also takes a copy-only database backup and checks it before anything moves.
>
> **2. Server:** run `setup\migrate.ps1` (elevated) from the extracted Setup or patch zip. It moves
> the code and data to `C:\Program Files\Secure Workspace` and `C:\ProgramData\Secure Workspace`,
> renames the scheduled tasks, firewall rules, IIS site, database and SQL login, installs 2.0.0 and
> verifies the result. It refuses anything but a 1.6.x server and changes nothing if a check fails.
> `setup\update.ps1` on its own refuses a server installed before the rename.
>
> **3. Desktop devices:** run `migrate-agent.ps1` (elevated) on each device, from the extracted agent
> zip or agent patch. The device keeps its enrollment, so no new token is needed. Wait until no
> desktop job is running.
>
> **4. Old folder paths remain as links** to the new folders, so scripts with hard-coded paths keep
> working.
>
> **5. Update mail and ticket rules.** Email subjects now start with `[Secure Workspace]` and
> ServiceNow incidents with `Secure Workspace:`. CyberArk password requests send the reason
> `DesktopRun`.
>
> **6. Deployment stays hidden until it is switched on.** On prod, open **Settings → Deployment →
> Receiving**, switch on **Accept script deployments** and generate the deployment key. On dev, switch
> on **Show Deployment** and enter that key and prod's address under **Connections**.
>
> **7. After the update, tell users what changed:** **System → Send Notification → What's new →
> Post tour**. This release's highlights are filled in.
>
> Try it on the dev server and one dev device first. Keep the 1.6.0 packages: rolling back (steps in
> `setup\SETUP_GUIDE.md`) reinstalls 1.6.0.

## Update of 27 December 2026

The 2.0.0 packages were rebuilt again. The version stays 2.0.0.

- **Servers on 2.0.0:** apply the new `SecureWorkspace-2.0.0-patch.zip` with `setup\update.ps1`
  (elevated) on **both dev and prod**. No `-Deps` needed, no schema change. Dev stops packaging and
  sending libraries; prod stops accepting them.
- **Servers still on 1.6.x:** use `setup\migrate.ps1`; it installs this build.
- **Devices:** the agent did not change.

What changed:

- **Custom libraries stay out of Deployment.** Only administrators maintain custom libraries, on
  each server. A Workspace tool package no longer includes them, the code review and the AI review no
  longer read them, and **Send to the reviewer** no longer offers them. Packages made earlier that
  contain libraries deploy without them.
- **Production never writes a library.** The receiving server ignores any library it is sent and
  stops the deployment, before changing anything, when a library the script uses is missing there:
  an administrator must create it first. **Compare** warns about a missing library instead of
  comparing library code.

## Update of 26 December 2026

The 2.0.0 packages were rebuilt with the changes below. The version stays 2.0.0.

- **A server already on 2.0.0:** apply the new `SecureWorkspace-2.0.0-patch.zip` with
  `setup\update.ps1` (elevated). No `-Deps` needed, no schema change. Do this on prod too: the
  dev server's **Compare** tab reads prod through a new read-only route that only the updated prod has.
- **A server still on 1.6.x:** use `setup\migrate.ps1` as described above; it installs this build.
- **Devices:** the agent did not change. A device on 2.0.0 needs nothing.

What changed:

- **Compare with production** (Requests review, **Compare** tab, Administrators and Platform
  Managers): reads prod when opened, read only, and marks each item of the package **New**,
  **Different** or **Same**, matched the way the deployment matches them. Different items open side
  by side, prod on the left and the package on the right, so edits made in prod by hand show up before
  they are overwritten. For Workspace tools it uses prod's deployment key; prod records each read in
  its audit log.
- **Role access in prod for new Genwizard items:** `SUPER_ADMIN` always gets access to a persona,
  tool or index the deployment creates; other dev roles get it only when a role with the same name
  exists in prod (the pipeline log warns when it does not). Roles are never created, and items prod
  already had keep their access as it is.
- **Deploy and History:** **Deploy** lists upcoming deployments (pending approval, approved, in
  progress); **History** lists finished ones (deployed, failed, rejected, cancelled). Viewers can open
  Deploy read-only to see their teams' upcoming deployments.
- **Admin Guide** under **Help**, for Administrators and Platform Managers: setup, every setting,
  users and teams, Deployment, the code review standard and troubleshooting. The User Guide now covers
  only what editors and operators use.
- **Code review page:** Administrators and Platform Managers see everyone's reviews, with a **Run by**
  column and a person filter; other people's reviews open read-only. Everyone else still sees only
  their own.
- **Saved passwords, tokens and keys** in Settings show as dots instead of an empty box; they cannot be
  revealed, and clicking the box lets you type a new value.
- **Smaller fixes:** the Requests review dialog is wider; the pipeline log has a copy icon inside the
  log; older deployment records show only the steps they ran.

## Packages

| File | Size | Description |
|---|---|---|
| `SecureWorkspace-2.0.0-Setup.zip` | ~66 MB | **Fresh server install.** Includes the offline Python cp312 wheelhouse, no internet required. Run `setup\install.ps1`; a server installed before the rename runs `setup\migrate.ps1` instead. A detailed `setup\INSTALL.html` walkthrough is bundled. |
| `SecureWorkspace-2.0.0-patch.zip` | ~13.7 MB | **Server patch.** Carries `setup\migrate.ps1` for the one-time move of a 1.6.x server, and `setup\update.ps1` for in-place updates of Secure Workspace servers. |
| `SecureWorkspace-Agent-2.0.0.zip` | ~38 MB | **Full agent installer** for a runner device. Bundles its own offline wheelhouse and the FreeRDP client. Run `install.ps1`, or `migrate-agent.ps1` on a device installed before the rename. |
| `SecureWorkspace-Agent-2.0.0-patch.zip` | ~3.8 MB | **Agent patch.** Carries `migrate-agent.ps1` for the one-time move of a device, and `update-agent.ps1` for in-place updates. |

Password: shared separately. It is new for 2.0.0; the 1.6.0 packages keep their earlier password.

<details>
<summary>SHA-256 checksums</summary>

```
f3dc989684f4cec4f6de785949c40ffc83513aea42d8ef2a8fe2821b0403f8bd  SecureWorkspace-2.0.0-Setup.zip
d101de494a45c681cb87332386a70a9a83e146f93f2903c9df47ef09468b555b  SecureWorkspace-2.0.0-patch.zip
8670b3a1d3b79fa6e7b0c849082b84bb4d26a9e5edaac3df36f88403fd47b4ee  SecureWorkspace-Agent-2.0.0.zip
1ece04cd44c01610affdeb12b3fc9d6010b52dd9cd63743163c574ac3dcf06fe  SecureWorkspace-Agent-2.0.0-patch.zip
```

In PowerShell: `Get-FileHash .\SecureWorkspace-2.0.0-patch.zip -Algorithm SHA256`.
</details>

## Added

- **Deployment** (off by default; **Settings → Deployment → Show Deployment**). It moves an item
  from dev to prod in two steps:
  - **Deploy → New → Create package** stores a fixed version in a private GitHub repo and returns a
    **Package ID**: `PKG_` and the UTC time to the millisecond, such as `PKG_20261224153012345`.
    - Each package is one zip in its item's folder (`agents/<name>/PKG_….zip`), so every version of an
      item sits side by side, with a commit, a tag and a release.
    - A live pipeline view shows each step and its log while the package is built.
    - **Deploy → My packages** lists every package you created, so a Package ID can always be found again.
    - A **Genwizard agent** package is found by its **persona ID** in the development Genwizard. It
      holds the persona and, ticked by default, its tools, knowledge indexes, index documents, and
      access roles and policies.
    - A **Workspace tool** package holds a script and, ticked by default, the scripts it calls and the
      names of its config values (never the values). Custom libraries are never packaged, reviewed or
      deployed: administrators maintain them on each server.
  - **Deploy → Request deployment** takes the Package ID, a ServiceNow change or task number
    (`CHG`, `CTASK`, `TASK`, `SCTASK`), test evidence, notes and the planned date and time.

  **Requests** (Administrators and Platform Managers) shows what changes in prod and the package's
  code review report, then approves or rejects. Nothing deploys by itself: an approved request
  waits, approvers are emailed before its planned time and again at it (requesters get a
  confirmation when they create a request, which can be switched off), and it is marked
  **Overdue** once the time has passed. An approver deploys it with **Deploy now**, choosing which parts
  of the package go out (the item itself always does); a failed deployment can be retried with the same
  choice. Deployments run one at a time, and when two approvers act on the same request at once, only
  the first goes through. Every step is recorded. **Deploy** lists the requests (all of the user's teams, or only
  their own) with **Create package** and **Request deployment**. **History** lists deployments and packages; Administrators and Platform Managers see
  everything, other users see their teams' items and their own.

  Deployments create and update in prod and never delete anything there. A Genwizard object that
  already exists in prod is updated (`PUT`); a missing one is created (`POST`). On the first deployment,
  a persona with the same name in prod (capitals ignored) is updated instead of duplicated, and an index
  document with the same file name is replaced. Prod receives Workspace
  tools at `/api/v1/deploy/*`, only while **Accept script deployments** is on and only with its single
  deployment key. **Settings → Deployment → Receiving** shows prod's address and generates or rotates
  the key; rotating stops the old key at once. The key can do nothing else and is not listed under
  API Keys. A deployed script keeps its slug,
  so callers keep working, and gets a new version labelled with the Package ID. Connections (GitHub,
  Genwizard dev and prod, the target Secure Workspace) are set up in **Settings → Deployment**; their
  secrets are encrypted and included in backups. Viewers see only their teams' deployments, past and
  upcoming; they cannot create packages, request deployments or run code reviews.
- **Code review** (with Deployment). Administrators and Platform Managers set the standard in
  **Settings → Code review**, separately for Genwizard agents and Workspace tools: which checks run
  (syntax, hard-coded secrets, code quality, security rules, platform rules, dependencies, and an
  optional AI review by a Genwizard persona), which must pass, and what makes each one fail.
  - A review either passes or fails. **Create package** always reviews the code first; a failed review
    stops the pipeline and no package is created.
  - The **Code review** page lets everyone except viewers check an item before packaging it. Each
    person's reviews are visible only to them, kept for the days set in Settings, and download as a
    PDF.
  - Approvers read the package's full report on the Requests page.
- **GitHub token reminder** (**Settings → Deployment → Connections**). A set number of days after the
  token is saved, a reminder goes out by email, as a ServiceNow incident, or both, and then again at a
  set interval until a new token is saved.
- **Library version history.** Each save of a custom library keeps the
  previous version. **Libraries** shows the versions, compares one with the current code and restores it.
- **One size on every screen.** **Settings → General → Appearance** has **Match display scaling**
  (Windows display scaling from 100% to 175%) and **Ignore browser zoom**. Each user can also set a zoom
  from 80% to 120% in the **Appearance** menu; it is saved in that browser.
- **Allowed recipients for script email** (**Settings → Email → Script email**). When the list is
  on, `send_mail` / `Send-Mail` deliver only to listed addresses or whole domains (`@corp.com`). The
  result's `status` is `sent`, `partial` (some recipients skipped) or `blocked` (nothing sent), and
  `blocked` lists the skipped addresses. Each skipped send is audited. An optional footer, with
  editable text, can go under every script email. Platform emails (alerts, summary, welcome) are not
  filtered. Their footer line is now a separate setting (**Settings → Email → Platform email**):
  on by default, with editable text, or off.
- **Colour themes: Original and Accenture.** The palette button in the top bar opens **Appearance**,
  with Light | Dark and the colour theme. Each user's colour theme is saved to their account. Until
  they choose one, they see the default from **Settings → General → Appearance**, which also sets the
  sign-in page.
- **Settings, regrouped.** The sections sit in 4 groups and are shown one at a time. Search covers
  every section, and each card has its own Save. **ServiceNow** has its own section under
  **Email & alerts**, used by every feature that raises incidents.

## Changed

- **New name** on every page, the sign-in page, the User Guide, emails and notifications, using
  *GenWizard Secure Workspace* in full and *Secure Workspace* for short. The sidebar shows **Workspace**
  and the version, and its first section is now **Tools**.
- **Folders and services:** `C:\Program Files\Secure Workspace`, `C:\ProgramData\Secure Workspace` and
  `C:\ProgramData\Secure Workspace Agent`; scheduled tasks `SecureWorkspace`, `SecureWorkspace-Watchdog`,
  `SecureWorkspace-CertRebind` and `SecureWorkspace-Restart`; agent service `SecureWorkspaceAgent`;
  firewall rules `Secure Workspace (<port>)`; IIS site `SecureWorkspace`.
- **Database and SQL login** are both `secure_workspace` (renamed in place: same data, same login
  password).
- **Packages:** `SecureWorkspace-2.0.0-Setup.zip`, `SecureWorkspace-2.0.0-patch.zip`,
  `SecureWorkspace-Agent-2.0.0.zip` and `SecureWorkspace-Agent-2.0.0-patch.zip`.
- **Backups** are named `SecureWorkspace-backup-…`. Backups and script exports from earlier versions
  are still listed, restored and imported as before.
- **Saved texts** (alert subject, email sign-off, welcome email) and in-app notifications that are
  still showing take the new name during the update; your own wording around it is kept. Run history
  and the audit log stay as recorded.

> **Unchanged:** the `sw*` helpers and libraries (`swmail`, `swfile`, `sw_config`, `get_file`,
> `share_file`, `Get-SwFile`, `Publish-SwFile`, `Send-Mail`): SW now stands for Secure Workspace.
>
> **Schema:** additive, applied by `update.ps1`: new tables `mail_allowlist`, `deploy_packages`,
> `deploy_requests`, `library_versions` and `code_reviews`; new columns `admin_users.ui_theme`,
> `api_keys.can_deploy`, `scripts.deploy_id`, `scripts.deploy_version` and `libraries.updated_by`.
> **Dependencies:** no change.
