# Gramazio Kohler Research: Onboarding

<img src="./images/hib-at-night.jpg" alt="The HIB building at night, lit from inside" width="800" />

_The HIB building. Photo: Daniel Erne_

This guide helps new members of Gramazio Kohler Research (GKR) at ETH Zurich get set up. It covers accounts, tools and people, including the things the official docs miss.

The [quick checklist](#quick-checklist) lists what you need to do and links to the details. For contacts, see [Who is who](#who-is-who).

The group maintains this page together. If something is out of date, please fix it.

## Prerequisites

Before you begin, ETH should have provided:

- Global email: `<username>@ethz.ch`
- Department email: `<username>@arch.ethz.ch`
- Global password, used for email, network drives, Google and Microsoft logins, etc.
- Network password, used only for Wi-Fi (eduroam) and VPN

Both email addresses point to the same mailbox.

For Wi-Fi and VPN, you log in with a username that depends on your role and your **network password** (see [Wi-Fi](#31-wi-fi)). For every other ETH service, you use `<username>@ethz.ch` and your **global password**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/passwords-dark.svg" />
  <img src="./images/passwords-light.svg" alt="The network password is only for Wi-Fi and VPN, with a username that depends on your role. The global password is for every other ETH service, with username@ethz.ch." width="800" />
</picture>

## 1. First day

You'll get an office tour and an introduction to the campus [food options](#11-food-and-coffee). These people coordinate your onboarding:

| Person | Topic |
| --- | --- |
| _TODO_ | Welcome and organization |
| Tanja Fehr | Employment and administration |
| Matthias Helmreich | IT and hardware |
| Alessandra Gabaglio | Communications and documentation |

## 2. Hardware

Matthias Helmreich will prepare your workstation. Decide which keyboard layout you want (US, DE or CH), and check that you receive:

- Laptop
- Screen
- Keyboard
- Mouse

## 3. Getting connected

### 3.1 Wi-Fi

Connect to the `eduroam` network. Your username is not one of your email addresses, and your password is the **network password**, which you can set or reset at <https://password.ethz.ch>.

| Your role | Wi-Fi username |
| --- | --- |
| Staff (professors, assistants, post-docs, technical staff) | `<username>@staff-net.ethz.ch` |
| Student, including PhD students | `<username>@student-net.ethz.ch` |
| Visitor | `<username>@eth-visitors.ethz.ch` |

Linux and Android need [extra configuration](https://unlimited.ethz.ch/en/help/network/manuals-and-documentation/manuals-wlan-wifi/wifi-linux-and-android).

### 3.2 Email and calendar

We recommend Outlook because it keeps you aligned with the rest of the team. You can use another client if you prefer.

1. Go to <https://outlook.office.com/mail/>.
2. Sign in with your `@ethz.ch` account.
3. Add the shared calendar `itaevent@ethz.ch` to see the events happening in the building.

### 3.3 Network drives (GKR Server)

The GKR Server stores the group's projects, documentation, images, videos and templates. The group website also draws on its project folders, so their structure is fixed (see [The GKR Database](#5-the-gkr-database)).

Once you're connected to eduroam, you can reach the server at:

```
\\nas22.ethz.ch\arch_ita_gramazio_kohler
```

To map it as a network drive on Windows:

1. At **This PC**, click the three dots (…) and select **Map network drive**.

   <img src="./map-network-drive-1.jpg" alt="This PC context menu with Map network drive highlighted" width="550" />

2. Fill in the dialog:

   - In **Drive**, select the letter `M:` (or any other available letter).
   - In **Folder**, enter `\\nas22.ethz.ch\arch_ita_gramazio_kohler`.
   - Check **Reconnect at sign-in**.
   - Check **Connect using different credentials**.

   <img src="./map-network-drive-2.jpg" alt="Map Network Drive dialog with drive letter and folder path" width="550" />

3. Enter your global email and password.

   <img src="./map-network-drive-3.jpg" alt="Windows Security dialog to enter network credentials" width="400" />

The first connection may be slow, with no feedback for about 2 minutes.

### 3.4 VPN

You need the VPN to reach some internal services from outside the campus network. Follow the [ETH VPN instructions](https://unlimited.ethz.ch/en/help/network/vpn) and log in with the same username and network password as for [Wi-Fi](#31-wi-fi).

### 3.5 Printing

Printing is free for ETH staff.

1. Go to the staff print website, <https://webprint-staff.ethz.ch/user>.
2. Log in with your ETH username and your email password (the global password). The login page calls it "ETH Passwort für E-Mail (Active Directory)".

   <img src="./images/print-login.png" alt="Login page titled Welcome at ETH Print Service for employees" width="350" />

3. Upload the documents you want to print.
4. Go to a printer and scan your ETH card.
5. Release your print.

PhD students use the staff website too, even though their Wi-Fi login is a student one. Other students use a different website, <https://webprint.ethz.ch/user>.

## 4. Software

Slack, GitHub and Zoom don't need a license request. For Google and Microsoft, request a license yourself through [Unlimited](https://unlimited.ethz.ch/en/help), ETH's self-service portal.

### 4.1 Slack

The team will send an invite to your `@arch.ethz.ch` address. Accept it to join the group workspace.

### 4.2 GitHub

The group's code lives at [github.com/gramaziokohler](https://github.com/gramaziokohler), with one repository per project.

1. Accept the invite the team sends to your `@arch.ethz.ch` address. If it doesn't arrive, email the GitHub manager, Gonzalo Casas (casas@arch.ethz.ch).
2. Ask to be added to the project repositories you'll work on.

### 4.3 Zoom

Log in with your `@ethz.ch` email and global password. You get a license automatically.

### 4.4 Google Workspace

1. [Request a Google Workspace license](https://unlimited.ethz.ch/en/help/googlews/getting-started/first-steps). Approval takes about 10 minutes.
2. Log in to Google services with your `@ethz.ch` email and global password.
3. Ask the team to add you to the shared project drives.

### 4.5 Microsoft 365

1. [Request an M365 license](https://unlimited.ethz.ch/en/help/m365/getting-started/m365-first-steps). Approval takes about 5 minutes.
2. Log in to Teams with your `@ethz.ch` email and global password.

### 4.6 Rhino

Matthias Helmreich handles non-ETH software licenses (Rhino, Autodesk, etc.). Ask Matthias or your supervisor to get you set up.

### 4.7 Other tools

- [Zotero](https://www.zotero.org/) is a reference manager.
- [ORCiD](https://orcid.org/) gives you a persistent researcher identifier. It is worth registering if you'll publish.

## 5. The GKR Database

The GKR Database holds each project's descriptions, images, publications, events and contacts. The [public website](https://gramaziokohler.arch.ethz.ch/) is generated from it.

You save project files to your project's folder on the [GKR Server](#33-network-drives-gkr-server), and specific folders are synced into the database. You create and manage the project's text, captions and image details directly in the database.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/gkr-database-dark.svg" />
  <img src="./images/gkr-database-light.svg" alt="You save files to the GKR Server, which feeds specific folders into the GKR Database. You also create and manage entries in the database directly. The database generates the public website." width="800" />
</picture>

> [!WARNING]
> Every project folder follows a fixed template. Follow its structure and naming conventions exactly. Renaming or adding folders breaks the sync.

The template for research projects is at `01_Projekte\_Templates\XXX_Research` on the GKR Server:

```
XXX_Research
├── 01_Dokumentation        final documentation
│   ├── 00_Preselection     put images for the website here
│   ├── 01_Bilder           syncs with the website, do not add images
│   ├── 02_Videos
│   ├── 03_Plans
│   ├── 04_Diagrams
│   ├── 05_Texts
│   ├── 06_Booklets
│   └── 07_PowerPoint
├── 02_Image_Material       raw and work-in-progress images and videos
├── 03_Design
├── 04_Tools
├── 05_Production
├── 06_Research
└── 07_Administration
```

To get images onto the website, put your final selection in `00_Preselection`. Alessandra Gabaglio has to approve it. Do not put images in `01_Bilder` yourself, because that folder syncs directly with the website. The `ReadThis.txt` file in the template has the full rules, including how to name files.

To get started:

1. Set up your project folder(s) on the GKR Server, following the template.
2. Book a GKR Database intro meeting with Alessandra Gabaglio (gabaglio@arch.ethz.ch).

Use the shared project drive on Google Drive only for collaborative working documents, such as budgets and texts. Final files stay on the server. Never put the `01_Dokumentation` folder on Google Drive, because the sync depends on it.

## 6. Coding

The group codes mostly in Python, and its tools are built around the [COMPAS](https://compas.dev/index.html) framework. You'll most likely collaborate on one of the group's COMPAS packages. This walkthrough uses `compas_timber` as the example and takes about 10 minutes.

### 6.1 Install the tools

1. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Install a code editor or IDE. [VS Code](https://code.visualstudio.com/) is the common choice.
3. Install [uv](https://docs.astral.sh/uv/), which manages Python environments. Use the command for your system, or any other method from the [uv install docs](https://docs.astral.sh/uv/getting-started/installation/):

   ```powershell
   # Windows
   winget install astral-sh.uv
   ```

   ```bash
   # macOS
   brew install uv
   ```

   ```bash
   # Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

4. Open a new terminal. Terminals that were already open won't find `uv`.

On Windows, typing `python` may open the Microsoft Store. Ignore it: `uv` brings its own Python.

### 6.2 Set up the package you'll work on

```powershell
git clone https://github.com/gramaziokohler/compas_timber.git
cd compas_timber
uv sync --extra dev
uv run pytest
```

If the tests pass, you're ready to work.

`uv sync` created a virtual environment (`.venv`) and installed everything from the repo's lock file. `compas_timber` itself is installed as editable, so changes you make to the code take effect without reinstalling. Its dependencies, including `compas`, are pinned releases from PyPI, the public Python package registry. You don't need a local copy of COMPAS core to work on a package built on it.

`uv run <command>` uses the project's `.venv` automatically, so you don't need to activate it. Some group material activates it with `.venv\Scripts\activate`, which is equivalent.

You may also see `invoke test` used to run the tests. It is equivalent to `uv run pytest` in a terminal, but it can hang in automated environments (a known upstream issue).

As a group member you have write access, so clone the repository directly and work on branches. The fork workflow in `CONTRIBUTING.md` is for external contributors.

### 6.3 See it in Rhino

Rhino 8 comes with its own Python (CPython 3.9), separate from the environment you just created. Installing a package in one doesn't install it in the other. In Rhino, a `# r:` comment at the top of a script installs the packages it names, so you don't need to install anything by hand.

1. In Rhino, run `ScriptEditor`.
2. Choose **File > New > Python 3**.
3. Paste this script and run it:

   ```python
   # r: compas
   from compas.geometry import Box
   from compas.scene import Scene

   scene = Scene()
   scene.add(Box(1))
   scene.draw()
   ```

A box appears in the viewport:

<img src="./images/rhino-compas-box.png" alt="The script in ScriptEditor next to the resulting box in the Perspective viewport" width="800" />

For details, see [COMPAS in Rhino 8](https://compas.dev/compas/latest/userguide/cad.rhino8.html).

Packages with Grasshopper components, including `compas_timber`, can also be installed without code through Rhino's `PackageManager` (Yak). The published version can lag behind GitHub.

### 6.4 Resources and guidelines

Set up a coding guidelines intro meeting with Gonzalo Casas (casas@arch.ethz.ch) or Chen Kasirer (kasirer@arch.ethz.ch), and bookmark these:

- [COMPAS documentation](https://compas.dev/index.html)
- [COMPAS in Rhino](https://compas.dev/compas/latest/userguide/cad.rhino8.html)
- [COMPAS FAB 2.0 workshop](https://github.com/gramaziokohler/workshop_compas_fab_2)

The official COMPAS docs still recommend conda and don't mention uv. Both work: `conda create -n research -c conda-forge compas` is roughly `uv venv` followed by `uv pip install compas`. The FAB workshop uses uv with an activated environment (see [section 6.2](#62-set-up-the-package-youll-work-on)).

## 7. Mailing lists and recurring meetings

Tanja adds you to the GKR mailing list.

Ask to be added to the invites for the recurring meetings:

- Team meeting
- Weekly cross section
- COMPAS dev meeting (bi-weekly)

## 8. Building access and training

### HIB

For after-hours building access you need your card and a password, which you [set in ETHIS](https://ethis.ethz.ch/sap/bc/ui2/flp?#ZHR_ESS_pin-change), ETH's administration portal.

### RFL (Robotic Fabrication Laboratory)

You get access only after an in-person instruction by the RFL staff. Arrange it through Matthias Helmreich, the first contact for anything RFL-related.

<img src="./images/rfl.jpg" alt="The RFL hall with robots hanging from the ceiling gantries" width="600" />

_Photo: Gramazio Kohler Research_

The RFL concrete lab has its own instruction, given by the concrete lab leader, Jonathan Leu.

### IDL (Immersive Design Lab)

Request access and training from Fabio Scotto.

<img src="./images/idl.jpg" alt="The IDL room with white columns standing in a ring" width="600" />

_Photo: Michael Lyrenmann_

## 9. Admin and perks

### Absences

Record holidays, sick leave and other absences in **both** ETHIS and the GKR Database (under ADMIN > FERIEN). Also inform your responsible postdoc and your project team.

The office manual only requires recording absences, not daily presence. Some contracts require recording presence as well, so check with Tanja.

### Halbtax

The Halbtax is the SBB half-fare travelcard. Request it through Tanja. Details are on the [ETH travel page](https://ethz.ch/staffnet/de/finanzen-und-controlling/reisen.html).

### ETH Group Management (ACLs)

Access to shared resources depends on your ETH group memberships. Ask your supervisor to add you to the relevant groups.

## 10. Reading

- Everyone: the [office manual](https://docs.google.com/document/d/1euW5XSU6QVSIet2KUi013lvJ1MWaPeFY13_or5XQymM) (maintained in Google Docs).
- New PhDs: the PhD study guides by ETH (received by email).

## 11. Food and coffee

Hours and menus change each semester. Check the [live page](https://ethz.ch/en/campus/getting-to-know/cafes-restaurants-shops/gastronomy/restaurants-and-cafeterias/hoenggerberg.html).

<img src="./images/hoenggerberg-food-map.png" alt="Map of the Hönggerberg campus with building codes and cutlery icons at the food places" width="700" />

_Map: Campus Services 2025-07, © ETH Zürich, © swisstopo (JA100120/JD100042)_

| Place | What to expect |
| --- | --- |
| [FUSION meal & coffee](https://maps.app.goo.gl/EuoSGRFboac5KGyY7) | Free-flow restaurant (classic/veg, pasta, buffet) and adjacent coffee shop, HCI building |
| [Food Market](https://maps.app.goo.gl/zjg8U73At9AwHuJs8) | Counter run by SV, the campus caterer (pizza/pasta, grill, veg), HPR building |
| [Alumni quattro Lounge](https://maps.app.goo.gl/cGtFkSMN6dCLm8Mj8) | Lounge café |
| [Rice UP!](https://maps.app.goo.gl/5nKEjqt3zGEhrJY9A) | Asian rice bowls |
| [Mendokoro](https://maps.app.goo.gl/wgPFVYDUpktqSjxy7) | Japanese ramen and snacks, takeaway, HXE building |
| [Restaurant Bellavista](https://maps.app.goo.gl/wWmT2XTKVNs43WGVA) | Table service, pricier |
| [Coop supermarket](https://maps.app.goo.gl/7Zzzgq639gCaZWWcA) | On campus |

From August to December, food trucks come to campus Monday to Friday from 11:00. [Stefano-Franscini-Platz](https://maps.app.goo.gl/NMJCScv9bo2ssMJC7) has coffee and snacks, and [Joseph-von-Deschwanden-Platz](https://maps.app.goo.gl/iFgtBzVB6viNLat5A) has hot meals. Vendors rotate each semester, so check the [street food page](https://ethz.ch/en/campus/getting-to-know/cafes-restaurants-shops/gastronomy/street-food.html).

## Quick checklist

**Arrival and hardware** (sections [1](#1-first-day) and [2](#2-hardware))

- [ ] Take the office tour and campus food intro
- [ ] Receive your laptop, screen, keyboard (US/DE/CH) and mouse

**Getting connected** (section [3](#3-getting-connected))

- [ ] Connect to eduroam (role-based username and network password)
- [ ] Log in to Outlook (`@ethz.ch` and global password)
- [ ] Map the GKR Server as a network drive
- [ ] Set up the VPN

**Software and database** (sections [4](#4-software) and [5](#5-the-gkr-database))

- [ ] Accept the Slack invite (`@arch.ethz.ch`)
- [ ] Accept the GitHub invite (`@arch.ethz.ch`) and join the project repos
- [ ] Log in to Zoom (`@ethz.ch` and global password)
- [ ] Request a Google Workspace license and get added to the shared drives
- [ ] Request a Microsoft 365 license
- [ ] Request a Rhino license
- [ ] Set up your project folders on the GKR Server and the Google Drive shared drive
- [ ] Book the GKR Database intro with Alessandra Gabaglio

**Coding** (section [6](#6-coding))

- [ ] Install git, VS Code and uv
- [ ] Get your package's tests to pass locally
- [ ] Draw the COMPAS box in Rhino 8
- [ ] Book the coding guidelines intro with Gonzalo Casas or Chen Kasirer

**Settling in** (sections [7](#7-mailing-lists-and-recurring-meetings), [8](#8-building-access-and-training), [9](#9-admin-and-perks) and [10](#10-reading))

- [ ] Get added to the GKR mailing list (Tanja)
- [ ] Get the recurring meeting invites (team, cross section, COMPAS dev)
- [ ] Set your password for after-hours access to HIB
- [ ] Get RFL access and security training
- [ ] Get IDL access and training
- [ ] Record absences in ETHIS **and** the GKR Database (ADMIN > FERIEN)
- [ ] Request the Halbtax (Tanja)
- [ ] Get added to the ETH groups (ACLs)
- [ ] Read the office manual
- [ ] PhDs: read the ETH PhD study guides

## Who is who

| Where | Role | People |
| --- | --- | --- |
| GKR | Admin, finance and HR | Tanja (fehr@arch.ethz.ch) |
| GKR | Postdocs | Oliver (bucklin@arch.ethz.ch), Inés (ariza@arch.ethz.ch), Anja (akunic@ethz.ch) |
| GKR | IT, hardware, infrastructure and RFL | Matthias Helmreich (helmreich@arch.ethz.ch) |
| GKR | GitHub and software | Gonzalo (casas@arch.ethz.ch) |
| GKR | PR, communication, website and database | Alessandra (gabaglio@arch.ethz.ch) |
| GKR | MAS / teaching | _TODO_ |
| NCCR | Management | Russell (loveridge@dfab.ch), Kaitlin (mcnally@dfab.ch), Blanca (hren@dfab.ch) |
| NCCR | Budget and expenses | Tanja (fehr@arch.ethz.ch), Blanca (hren@dfab.ch) |
| NCCR | Software ecosystem | Tom (van.mele@arch.ethz.ch), Chen (kasirer@arch.ethz.ch), Gonzalo (casas@arch.ethz.ch) |
| RFL | Lab team | Michael "Mike" Lyrenmann (lyrenmann@arch.ethz.ch), Philippe Fleischmann, Luca Petrus, Jonathan Leu (concrete lab) |
| ITA | Coordinator, RQEs | _TODO_ |
