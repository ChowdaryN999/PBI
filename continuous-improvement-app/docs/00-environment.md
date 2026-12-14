# 00 Environment

What has to be in place to build and run this app. Checked on 2026-12-14 (list drawn up, nothing verified on the machine yet). Versions come from the vendor's current documentation, not from memory.

Status is one of: Ready, Missing, Needs an admin. "Not checked" means the owner has not yet pasted the version output.

## 1. Developer machine

| Item | Minimum | Good to have | Installed | Status |
|---|---|---|---|---|
| Node.js | A current LTS version | Newest LTS, with a version manager | Run `node -v` | Not checked |
| npm | Ships with Node.js | | Run `npm -v` | Not checked |
| Git | Any current version | | Run `git --version` | Not checked |
| Editor | Any code editor | Visual Studio Code with Power Platform Tools | | Not checked |
| Power Apps code apps command line (npm based) and client library | Client library 1.0.4 or later | Latest of both | | Not checked |
| Power Platform CLI (`pac`) | Not required when the npm CLI is used | Latest, for listing connections | Run `pac` | Not checked |
| .NET | Only if `pac` is installed as a .NET tool. Must match the PAC CLI major version | | Run `dotnet --version` | Not checked |

## 2. Platform environment

| Item | Needed | Status |
|---|---|---|
| Development environment | A Power Platform environment for this app | Not checked |
| Feature switched on by an admin | Code apps enabled in the environment | Needs an admin (confirm) |
| Developer role in the environment | Maker rights, able to create connections | Not checked |
| Production environment | Separate from development, code apps enabled | Needs an admin |

## 3. Licences

| Item | Needed | Status |
|---|---|---|
| Developer | Power Apps Premium | Not checked |
| Every end user | Power Apps Premium (code app, SQL and Snowflake are premium connectors) | Needs an admin. Count depends on how many DC people use it |

## 4. Data access

| Item | Needed | Status |
|---|---|---|
| Data store | A SQL database for what the app saves (decision 3) | Missing. Not created yet |
| Connection from the app | SQL connection created in Power Apps first. Snowflake connection for the measured numbers | Not checked. Snowflake route unproven (see 03-data) |
| Sign-in method | Microsoft Entra ID. No stored passwords | Not checked |

## 5. Coding agent

| Item | Needed | Status |
|---|---|---|
| Coding agent | Claude | Ready |
| Platform skills or plugin | Microsoft Power Platform skills | Not checked |
| OpEx Engineering Architect skill | Loaded | Ready |

Anything marked Needs an admin goes into `decisions.md` under "Waiting on other people", with the phase it blocks.
