# v2.1.0 - 2027-01-01

This release adds **Okta single sign-on** (OpenID Connect or SAML 2.0), PFX certificate import, and
an HTTPS switch in Settings that now takes effect. With the new settings left at their defaults,
nothing changes for users.

**The server changed. The agent has no code change, so devices on 2.0.0 can stay on it.**

> ### Read this before updating
>
> **1. The server must be on 2.0.0 or later.** `setup\update.ps1` reads the installed version first
> and stops, changing nothing, when it is older than 2.0.0 or newer than the package. A server still
> on 1.6.x moves to 2.0.0 with the 2.0.0 packages first: the 2.1.0 packages no longer carry the
> one-time migration scripts.
>
> **2. Server:** extract `SecureWorkspace-2.1.0-patch.zip` and run `setup\update.ps1` (elevated) on
> dev, then prod. It installs the SAML component (`signxml`, with `lxml`, `tsp-client` and
> `requests`) offline from the patch and adds the `admin_users.upn` column. If the component cannot
> be installed, only SAML sign-in is unavailable.
>
> **3. To use Okta,** see **Admin Guide → Single sign-on (Okta)** for what to ask the Okta team for.
> Run an Active Directory sync once after the update so every user has a principal name to match.
>
> **4. Desktop devices:** no action needed. The agent code did not change; the agent patch only
> updates the install guide and the update script's messages.
>
> **5. After the update, tell users what changed:** **System → Send Notification → What's new →
> Post tour**. This release's highlight is filled in.
>
> Try it on the dev server first. Keep the 2.0.0 packages until 2.1.0 is confirmed on both servers.

## Packages

| File | Size | Description |
|---|---|---|
| `SecureWorkspace-2.1.0-Setup.zip` | ~71 MB | **Fresh server install.** Includes the offline Python cp312 wheelhouse, no internet required. |
| `SecureWorkspace-2.1.0-patch.zip` | ~22 MB | **Server patch** for a server on 2.0.0 or later, applied with `setup\update.ps1`. Bundles the SAML component wheels. |
| `SecureWorkspace-Agent-2.1.0.zip` | ~38 MB | **Full agent installer** for a runner device. Bundles its own offline wheelhouse. |
| `SecureWorkspace-Agent-2.1.0-patch.zip` | ~3.8 MB | **Agent patch** for an installed agent, applied with `update-agent.ps1`. No agent code change in this release. |

All archives are AES-256 encrypted. Extract them with 7-Zip and the distribution password.

## Added

- **Okta single sign-on** (off by default; **Settings → Single sign-on**). When it is on, the
  sign-in page offers **SSO** and **Local account** instead of the Active Directory password.
  - Okta only proves who the person is. They land on the account the Active Directory sync created,
    matched by user principal name and then email, so role, teams and permissions stay the same.
  - No account is created from Okta and no role is read from it.
  - Local accounts keep their password, as the break-glass route (`login.html?local=1`).
  - Only an Administrator can change the Okta settings.
  - Two protocols: **OpenID Connect** (default) or **SAML 2.0** (paste Okta's metadata URL).
  - An optional username box passes the name to Okta, so its page opens filled in.
- **Signed-out message:** signing out returns to the sign-in page with "You have signed out of
  Secure Workspace." and never sends the person straight back to Okta.
- **Product title and subtitle** for the sign-in page and the About page (**Settings → General**).
- **Show maintainer name** on the About page (**Settings → General**, on by default).

## Changed

- The Active Directory sync also stores each user's principal name (new `admin_users.upn` column,
  added automatically).
- The About page footer reads *Built inside Accenture*.
- The **HTTPS** switch in Settings now takes effect at the next restart. It is ignored while IIS
  serves HTTPS with the machine's certificate, and a certificate that cannot be loaded starts the
  server on HTTP instead. `USE_TLS` in `settings.json` works as before.
- **Manage certificate → Import** also accepts a **PFX / P12 file** with its password, so a
  certificate from the certificate team installs without converting it first.
- The packages no longer carry the one-time 1.6 to 2.0 migration (`setup\migrate.ps1`,
  `migrate-agent.ps1` and their helpers), and `update.ps1` needs 2.0.0 or later installed.

> **Schema:** additive, applied by `update.ps1`: new column `admin_users.upn`.
> **Dependencies:** new `signxml` (with `lxml`, `tsp-client`, `requests`, `urllib3`,
> `charset-normalizer`), bundled in the Setup and patch zips; `cryptography` 50.0 or later.
