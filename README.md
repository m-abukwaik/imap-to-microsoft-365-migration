# Migrate Email from IMAP / Roundcube to Microsoft 365

Move a company's email from a shared-hosting mail server (cPanel / Roundcube / any IMAP) to Microsoft 365 with no lost mail and minimal downtime.

## The plan
```mermaid
flowchart LR
    A[Prepare<br/>domain + users] --> B[Sync old mail<br/>IMAP batch]
    B --> C[Cut over<br/>MX + DNS]
    C --> D[Final sync<br/>+ complete]
    D --> E[Secure<br/>SPF · DKIM · DMARC]
    E --> F[Clean up<br/>old server]
```

## Example used in this guide
| Item | Value |
|---|---|
| Domain | `<your-domain>` |
| Old IMAP server | `mail.<your-domain>`, port `993` (SSL) |
| New platform | Microsoft 365 (Exchange Online) |

---

## ⚠️ Before you start
- Admin access to: **Microsoft 365**, the **DNS** of `<your-domain>`, and the **old hosting panel** (e.g. cPanel).
- A list of all mailboxes, aliases and forwarders on the old server.
- **Lower the MX record TTL** to 5 minutes, **24 hours before** the cutover.
- Tell users the plan + date. Ask them to avoid deleting or moving mail during migration.

### What IMAP migration does NOT move
| Item | Solution |
|---|---|
| Contacts, calendars | Export from the old webmail (VCF / ICS) → import into Outlook |
| Messages larger than ~35 MB | Save manually / PST |
| Rules, signatures | Recreate in Outlook |

---

## Phase 1: Prepare Microsoft 365

### 1.1 Add and verify the domain
**Microsoft 365 admin center → Settings → Domains → Add domain**
1. Enter `<your-domain>`.
2. Add the **TXT** verification record at your DNS provider → **Verify**.
3. When asked about DNS records, choose to **add them yourself later**. **Don't change MX yet.**

### 1.2 Create the users
**Users → Active users → Add a user**
- Same addresses as the old server: `name@<your-domain>`
- Assign a license (e.g. Microsoft 365 Business Basic / Standard)
- Recreate **aliases** and **shared mailboxes** / **groups** for old forwarders

---

## Phase 2: Copy the old mail (IMAP migration)

### 2.1 Prepare the CSV
Save as `imap-batch.csv`:
```
EmailAddress,UserName,Password
user1@<your-domain>,user1@<your-domain>,<old-password-1>
user2@<your-domain>,user2@<your-domain>,<old-password-2>
```
- `EmailAddress` = the new Microsoft 365 mailbox
- `UserName` / `Password` = the **old IMAP** login

> Don't know users' passwords? Set **temporary passwords** in the old hosting panel for the migration. Delete the CSV when finished.

### 2.2 Create the migration batch
**Exchange admin center → Migration → Add migration batch**
1. Name: `IMAP-Batch-1` → **Migration to Exchange Online**
2. Migration type: **IMAP migration**
3. Create a **migration endpoint**:
| Setting | Value |
|---|---|
| IMAP server | `mail.<your-domain>` |
| Port | `993` |
| Encryption | SSL |
| Authentication | Basic |
4. Upload `imap-batch.csv`
5. (Optional) Exclude folders such as `Trash`, `Junk`
6. Start the batch

> Large mailboxes can take hours. The batch keeps **syncing new mail every 24 hours** until you complete it.

### 2.3 Check progress
**Migration → batch → each user**: status **Synced**, with item counts close to the old mailbox.

> **Tip:** Run a **pilot batch** (2–3 users) first.

---

## Phase
