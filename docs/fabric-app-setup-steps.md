# Setting up a Fabric app: the steps we followed

Written 2026-12-14. These are the steps that worked when we built the OpEx360 test app, in the order we did them, with every snag we hit and its fix.

**What was tested where**

| | Mac (developer tenant) | Windows (company tenant) |
|---|---|---|
| Steps 1 to 4 and 6 to 9 | Done, worked | Steps 1 and 2 done. Step 3 stopped on a network download (see step 3). The rest is expected to work the same way but has not been run yet |
| Step 5, functions | Done, worked | Not run. The install route on Windows is different from the Mac one |

Where a command differs between Mac and Windows, both are shown.

---

## Before you start

**What this gets you:** the SAGE screens running as a Fabric app, behind Fabric sign-in, on sample data.

**What it does not include:** a database connection. That needs functions (step 5) and a SAGE database in the same tenant.

**Three things to settle first**

1. **Which workspace.** Use a development or sandbox workspace, not one business users browse. Fabric admins can see every app in the tenant.
2. **Which machine.** Signing in to a company tenant, or moving files onto a company laptop, may be covered by company policy. Check before you do it.
3. **Nothing personal travels.** Do not copy the test functions or any database address from another tenant into this project.

---

## Step 1: check the tools

Open a terminal. Mac: Terminal. Windows: PowerShell.

```
node -v
npm -v
```

| Result | Meaning |
|---|---|
| Node 20, 22 or 24 | Ideal |
| Node 26 | Works, but prints "Unsupported engine" warnings. Safe to ignore |
| "not recognized" or "command not found" | Node is not installed. Install it first |

---

## Step 2: create the App item in Fabric

In the browser, signed in to Fabric:

1. Open the workspace.
2. Select **New item**, then **App**.
3. Give it a name.
4. Fabric shows a block of instructions. Copy the line that starts with `npm create @microsoft/rayfin@latest`.

It looks like this, with your own names in it:

```
npm create @microsoft/rayfin@latest -- "OpEx360" --template blankapp --workspace "<your workspace name>"
```

If **App** is not in the list, a tenant setting is off. That is a request to the Fabric admins.

---

## Step 3: create the project

In the terminal, go to your home folder and run the line from step 2.

```
cd ~
npm create @microsoft/rayfin@latest -- "OpEx360" --template blankapp --workspace "<your workspace name>"
```

What happens:

1. It asks **Ok to proceed? (y)**. Type `y`.
2. It downloads the tool. Yellow "deprecated" lines are harmless.
3. A browser window may open to sign in. Use the account for that tenant. Check behind other windows if nothing seems to happen.
4. It ends with **Project created successfully!**

| Snag | Fix |
|---|---|
| Spinner for a long time | Normal on a slow or company network. Allow 5 minutes |
| Still stuck after 5 minutes | Press Ctrl C. Run it again with `--loglevel verbose` added straight after `@latest`. The last lines name the address it is stuck on |
| "Directory OpEx360 already exists. Overwrite?" | Left over from a cancelled try. Answer `y` |
| It says "Use default template" and not "blankapp" | Fine. Same starter |
| Red errors with `ECONNRESET` and "Failed to install package @esbuild/win32-x64" | A download was cut off by the network. See "If a download is cut off" below |

### If a download is cut off (ECONNRESET)

Seen on a company Windows laptop on 2026-12-14. Most of the tool downloaded, then one file was cut off: `@esbuild/win32-x64`, a small Windows program the build tool needs. Everything else came through.

**Retry 1: run the same command again**

A single dropped connection is common behind a company security scanner.

```
cd ~
npm create @microsoft/rayfin@latest -- "OpEx360" --template blankapp --workspace "<your workspace name>"
```

If it asks to overwrite the `OpEx360` folder, answer `y`. It is the half-made one from the failed try.

**Retry 2: if it fails the same way, read the settings**

These three lines only read settings. They change nothing.

```
npm config get registry
npm config get proxy
npm config get https-proxy
```

| Answer | Meaning | Next |
|---|---|---|
| Registry is `https://registry.npmjs.org/` and both proxies are `null` | The laptop goes straight to the public site and the network is stopping that one file | Ask IT (wording below) |
| Registry is a company address | The company has its own approved package store | Ask IT whether `@esbuild/win32-x64` is available in it |
| A proxy is set | Downloads should go through it, and one part of the tool may be skipping it | Ask IT, and include the proxy line |

**Retry 3: ask IT**

Same failure twice means a block, not a hiccup. Send this, filled in from your own error:

> I am setting up Microsoft's Fabric Apps developer tool (Rayfin) on my laptop. The install fails on one download:
> `https://registry.npmjs.org/@esbuild/win32-x64/-/win32-x64-0.28.1.tgz`
> Error: `ECONNRESET` (connection reset while reading).
> Other npm packages download normally. Node 24.20.0, npm 11.19.0.
> Can this package be allowed, or is there an approved company npm registry I should use?

**Do not do these on a work laptop**

- Do not switch off certificate checks (`strict-ssl false`).
- Do not tether to a phone or another network to get around the company filter.

Both remove a protection the company put there on purpose. If the download is blocked, the fix is the request above.

---

## Step 4: run it on your machine

```
cd ~/OpEx360
npm run dev
```

It prints a local address such as `http://localhost:5173`. Open it. You should see the Fabric Apps starter page.

**Important habit:** the window running the app is busy. Anything you type into it is ignored. Open a second terminal window for other commands. You are in a free window when the last line is the prompt.

| Snag | Fix |
|---|---|
| "Found another Vite dev process ... (PID 12345)" | An earlier copy is still running. Mac: `kill 12345`. Windows: `Stop-Process -Id 12345`. Then run `npm run dev` again |
| "Port 5173 is in use, trying another one" | Fine. Use the address it prints |
| Commands typed but nothing happens | You are in the busy window. Use the other one, or press Ctrl C first |

---

## Step 5 (optional): functions

Only needed for a database connection. Needs the workspace to be on Fabric or Premium capacity. Skip this for a screens-only test.

```
cd ~/OpEx360
npm run pack:add -- functions
npx rayfin dev functions apply
```

The second line installs Microsoft's Azure Functions Core Tools, which runs functions on your machine. It asks for consent. Answer `y`.

**On a Mac, this is where we hit four snags in a row:**

| Snag | Fix |
|---|---|
| "install failed" with no reason | Homebrew was missing. Check with `brew --version` |
| `command not found: brew` | Install Homebrew from brew.sh, then run the "Next steps" lines it prints |
| "Refusing to load formula ... from untrusted tap" | `brew trust azure/functions` |
| "already installed, it's just not linked" | `brew link azure/functions/azure-functions-core-tools@4` |

Confirm with `func --version`. It should print `4.17.0` or later.

**On Windows:** not run yet. The tool will offer its own install route. If it fails, send the message before trying anything else.

"Process reporting unhealthy ... AzureWebJobsStorage" in the terminal is a harmless warning during local runs.

---

## Step 6: add the SAGE screens

**6a. Install the four libraries the screens use**

In a free terminal window:

```
cd ~/OpEx360
npm install react-router-dom recharts cmdk @fontsource-variable/archivo -w @rayfin-app/frontend
```

**6b. Add the screen files**

Unzip `sage-screens-for-fabric.zip`. It contains a `src` folder with:

- `src/sage/` : the SAGE screens, rules and sample data
- `src/App.tsx` : the file that shows them

Copy both into the project's frontend `src` folder, replacing the `App.tsx` that is there:

| | Path |
|---|---|
| Mac | `~/OpEx360/packages/frontend/src/` |
| Windows | `C:\Users\<you>\OpEx360\packages\frontend\src\` |

When done, that folder should contain `App.tsx` and a `sage` folder, next to the files that were already there.

**6c. Check it locally**

```
npm run dev
```

Open the address. You should see the SAGE Overview, with a pill at the bottom right that says "Sample data: view as". Use it to switch between the five sample people.

---

## Step 7: preview the push

This creates nothing. It shows what would happen.

```
cd ~/OpEx360
npx rayfin up -n --workspace "<your workspace name>"
```

Check three lines in what it prints:

| Line | What you want to see |
|---|---|
| Workspace | The one you intended, and no other |
| Capacity | "Reuse the recorded workspace and keep its current capacity" |
| Rayfin item | "Create or reuse Rayfin item" with your app's name |

**Stop and ask** if it wants to assign a capacity or create a new workspace.

---

## Step 8: push

Stop the local app first (Ctrl C in its window), then:

```
npx rayfin up --workspace "<your workspace name>"
```

It builds and uploads. Allow several minutes. It ends with:

- Component results, each saying `success` or `disabled`
- **Your app is live at:** followed by an address ending in `fabricapps.net`

---

## Step 9: open and check

Open the `fabricapps.net` address and sign in.

| Check | Expected |
|---|---|
| Address bar | Ends in `fabricapps.net` |
| Sign-in | Asked for, or passed through with your work account |
| Page | SAGE Overview with the left bar, search box and chart |
| Role switch | Changing the pill changes the name at the bottom left and what you see |

The app is private. Only people given access to the App item can open it.

---

## What we proved with this route (developer tenant)

| # | Test | Result |
|---|---|---|
| 1 | App item available | Pass |
| 2 | Create, run and deploy an app | Pass |
| 3 | A function reads the SAGE views | Pass, local and deployed |
| 4 | A function saves through the SAGE procedures, rules intact | Pass 5 of 5, local and deployed |
| 5 | The function knows who is signed in | Pass. It is given the ID only, not the email |
| 6 | Trusted email and role for the signed-in person | Not run |
| 7 | Whose identity the app uses | Documented as the App item's owner. Needs a second person to confirm |

---

## Still open

- **Company laptop:** the tool's install is cut off on one download. Open until a retry works or IT allows it.
- **Company tenant:** which capacity the workspace is on, and whether functions are allowed. The App item was created from the Power BI portal, which may mean the Pro route: screens yes, functions no.
- **Owner account:** a Fabric app reaches outside data as the owner of the App item. A service account is not available yet. That is a risk for go-live, not for the build.
- **Windows:** the functions install route (step 5).
- **Screens:** 3 of 10 match the mock-up. The rest are still being rebuilt.
