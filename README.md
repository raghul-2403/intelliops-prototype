# IntelliOps · Cold Chain Guardian

AI-assisted vaccine cold-chain monitoring for coordinators and drivers, built on the SAP stack.
When a reefer warms past 8 °C, IntelliOps predicts the time to breach, raises the S/4HANA
maintenance notification, and asks a human to approve the recovery.

- **Frontend** (this folder): React + Vite. Modules: Login, Cockpit, Incident, Recovery,
  Evidence, History, Live map, Driver.
- **SAP backend** (`btp/`): CAP on SAP BTP with HANA Cloud, Event Mesh, SAP AI Core,
  S/4HANA Plant Maintenance, SAP Build Process Automation, Integration Suite and Joule.

See **[docs/SAP-ARCHITECTURE.md](docs/SAP-ARCHITECTURE.md)** for the service mapping, flow, and
local and BTP setup.

## Quick start

```bash
npm install
cp .env.example .env      # add your Supabase URL/key; VITE_SAP_MODE=mock works with no backend
npm run dev
```

With the SAP backend running locally:

```bash
cd btp && npm install && npm run dev      # CAP on :4004
# then set VITE_SAP_MODE=live in .env and restart `npm run dev` in the root
```

## Logins

**Demo mode** (no Supabase keys in `.env`): the login page has one button per account.
Data is kept in the browser, and tabs sync live, so you can open the coordinator in one tab
and a driver in another. Any password works.

| Account | Email | Carries |
|---|---|---|
| Coordinator | meera@intelliops.demo | whole fleet |
| Raghul | raghul@intelliops.demo | CN-24031 Chennai → Villupuram |
| Nithin Adhithya | nithin@intelliops.demo | CN-24011 Salem → Erode |
| Prakash | prakash@intelliops.demo | CN-24025 Tiruchirappalli → Sivaganga |
| Nithish Barath | nithish@intelliops.demo | CN-24027 Madurai → Melur |
| Sabarish Krishnan | sabarish@intelliops.demo | CN-24029 Madurai → PHC Tirumangalam |

The driver on duty for today's date carries the **CN-24018** excursion instead (marked on the
login page). Only that driver receives the recovery instruction. **Reset demo** in the user menu
clears it all.

## Real Supabase (optional)

1. Supabase → SQL Editor → paste and run `supabase/migrations/001_intelliops_schema.sql`.
   This creates the tables, row-level security, GPS history and realtime. It is safe to rerun,
   and safe on an existing project.
2. Create the six accounts and their shipments (PowerShell):
   ```powershell
   $env:SUPABASE_URL="https://xxxx.supabase.co"
   $env:SUPABASE_SERVICE_ROLE_KEY="service-role-key"   # Settings → API. Never put this in .env or git
   node supabase/seed.mjs
   ```
   All accounts get the password `IntelliOps@2026` (override with `DEMO_PASSWORD`).
   Raghul carries CN-24018 (override with `INCIDENT_DRIVER=driver-3`, etc.).
3. Put the project URL and the **anon** key into `.env` as `VITE_SUPABASE_URL` /
   `VITE_SUPABASE_ANON_KEY`, then restart `npm run dev`.

## Live map

- **Coordinator → Live map** shows every truck with its status. Click a truck in the list to
  follow it; its trail is loaded from `gps_positions`, so it survives a reload.
- **Driver → Start live tracking** sends phone GPS every 8 s / 30 m. **Simulate drive (demo)**
  drives the route without GPS, which is handy on stage.
- Browsers only allow GPS on `https://` or `localhost`.
