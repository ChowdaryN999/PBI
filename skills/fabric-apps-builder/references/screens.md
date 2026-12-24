# Screens

Splitting a mock-up into files, moving screens into the app, showing PDFs, and Microsoft charts.

**In this file**

- Bringing existing screens into a Fabric app
- Visual components

## Bringing existing screens into a Fabric app

The starter is React and Vite, so an existing React app moves across as a folder.

- Put it in its own folder under `packages/frontend/src/` and render it from `App.tsx`. Keep the starter's sign-in wrapper in place.
- Use hash routes so every screen works from the one hosted page.
- **The starter resets default browser spacing.** Anything that relied on a browser default breaks quietly. Known case: a `<dialog>` drops into the top-left corner. Fix with `margin: auto` on the dialog.
- After moving screens, compare every screen and every pop-up against the original, not only the landing page. A pixel comparison in a headless browser finds what the eye misses.
- If screens run on sample data, say so on the screen with a visible label, and keep it clear of buttons.
- **The starter follows the computer's dark mode.** It adds a `dark` class to the page and turns the body text white. Screens with their own light look then show white text on white: headings and numbers vanish while muted text stays. If the app has one look, say so: set `data-theme="light"` on the document element when the app loads (the starter's theme hook respects it) and state the body text colour in the app's own stylesheet. Check every screen with the computer in dark mode, not only in light.
- **Check at the width the owner really uses.** A preview pane inside an editor is often under 860 pixels wide, where a side menu designed for desktop slides out of view. If the mock-up has no way to open the menu at that width, add a top bar with a menu button and tell the owner it was added.
- Keep database calls behind one interface so the platform can change without touching screens or rules.
- **Plan for the strict security policy.** A tenant admin can switch on a strict content security policy for hosted apps, and no exceptions can be added. Bundle fonts and images as files. Use no outside links, inline scripts, inline style tags or eval, and set styles with `element.style`.
- **Isolate a finished design from the starter's styles** by rendering it in a shadow root with `adoptedStyleSheets`. This stops both the Tailwind reset and dark mode from changing it. Font files still have to be declared in a normal stylesheet outside the shadow root.
- **Fill the window.** A mock-up drawn at a fixed size, such as 1280 x 720, and scaled to fit leaves empty bands on a wide screen. Make the real app fluid from the start: full width and height, a grid that adds columns, and one scrolling area.
- **Tell the truth on sample screens.** Show "Sample data. Nothing is saved. Signed in as (email)", with the email from `useAuth()` at `session?.user?.email`. No message may claim that something was sent, saved or created.
- Set the browser tab title. The starter's says "Fabric App".
- **Showing a PDF inside the app.** iPads show only the first page of a PDF placed in a frame, and SharePoint blocks other sites from framing its pages. Put the PDF in `packages/frontend/public/` and draw it with `pdfjs-dist`, with its worker bundled as a file. Tested in Chrome at desktop, tablet and phone sizes, not yet on a real iPad. Each new version of the PDF needs a push. A link that opens in a new tab is simpler when leaving the app is acceptable.

### Turning one HTML mock-up into app files and a zip

A mock-up is one HTML file with everything inside it. An app needs each kind of thing in its own file, so one part can change without touching the rest. Do this once the owner has approved the screens (stage 5), after the mock-up review in the companion architecture skill, or in `references/planning.md`.

**1. Split it.** `<app>` is a short lower-case name for the app.

| What is in the HTML | Where it goes |
|---|---|
| Screens, buttons and pop-ups | `packages/frontend/src/<app>/<app>.ts` |
| Everything in `<style>` | `packages/frontend/src/<app>/<app>.css` |
| Sample rows, and every read and save | `packages/frontend/src/<app>/<app>-data.ts` |
| A large separate piece, such as a file viewer | Its own file in the same folder |
| Fonts | A font file in the same folder, and `font.css` to declare it |
| Pictures and icons written into the page | Their own files in the same folder |
| Files people open, such as a PDF guide | `packages/frontend/public/` |
| Loading, error and sample or live switch | `packages/frontend/src/App.tsx` |

These come later, at stages 7 and 8. The mock-up does not contain them:

| What | Where it goes |
|---|---|
| Opening and closing the database connection | `packages/functions/src/<app>-db.ts` |
| The fixed queries and procedure calls | `packages/functions/src/<app>-work.ts` |
| The sign-in step and the list of functions | `packages/functions/src/function_app.ts` |

**2. Rules for the split**

- Same look, same words. Splitting is not the time to redesign.
- No made-up rows left in the screens file. All of them sit in the data file, so going live changes that file and not the screens.
- No outside links for fonts, scripts or pictures. They travel in the zip.
- Click handlers written in the HTML move into the code. Styles move into the stylesheet, or are set with `element.style`. A strict security policy blocks inline ones.
- Do not touch `main.tsx`, `Root.tsx`, the sign-in files, `package.json` or `rayfin.yml`. If one must change, tell the owner first.

**3. Test before zipping.** Build it, run the type check, click every screen and pop-up, and compare each one with the mock-up.

**4. Make the zip**

- Paths inside start at `packages/`, exactly as in the project. No extra top folder.
- Only new and changed files. Never `node_modules`, `dist`, `.env` files, `rayfin.yml` or `rayfin/.deployments.json`.
- Give the owner the file list and what could not be tested.

**5. The owner copies it in**, from the project folder, one step at a time:

1. Commit, or zip the current files, so there is a way back.
2. `tar -tf "$HOME\Downloads\<name>.zip"`. A pass is the same list the chat gave.
3. `tar -xmf "$HOME\Downloads\<name>.zip"`. It prints nothing on success.
4. `npm run check`, then `npm run ship`.

**What to say to the other chat:** "Split this mock-up into app files using the fabric-apps-builder skill and give me one zip."

### When another chat holds the newest mock-up

Let that chat make the files, and keep the build and push steps in one place. Ask it for:

1. Files for the Rayfin blankapp template (React 19, TypeScript, Vite 8, Tailwind 4) under `packages/frontend/src`.
2. Changes to `App.tsx` and one new folder only. Nothing in `main.tsx`, `Root.tsx`, the sign-in files or `package.json`, and no new packages.
3. The rules above: security policy, shadow root, fill the window, honest sample messages.
4. A click-through of every screen at several window sizes.
5. One zip with paths starting at `packages/frontend/src`, and a list of what it could not test.

Then, in the project folder:

1. `tar -tf "$HOME\Downloads\<name>.zip"` and read the list. Stop if it holds anything beyond `App.tsx` and the new folder.
2. `tar -xmf "$HOME\Downloads\<name>.zip"`
3. `npm run check`, then `npm run ship`.

Delete the old zip from Downloads before downloading a new one. Windows names the second one `<name> (1).zip`, and the old one gets unzipped by mistake.

## Visual components

From Microsoft's visual components page (learn.microsoft.com/fabric/apps/visual-components), copy dated 19 November 2026. Not used in a real build yet, so everything here is from the page, not from experience.

**What exists**

| Package | Gives |
|---|---|
| `@microsoft/fabric-visuals` | Charts (bar, column, line, area, scatter, pie and more) and KPI cards |
| `@microsoft/fabric-datagrid` | Data grids with sorting, filtering and paging |
| `@microsoft/fabric-slicers` | Slicers: value list, dropdown, date range, number range |
| `@microsoft/fabric-visuals-core` | The shared data format and theme |

Add them with `npm run pack:add -- visuals`. That also adds the visuals skill and a `validate:visual` check. Apps made from the data app template already have them.

**What they do for you**

- Take display names and number formats from the Power BI semantic model and show them on axes, headers, tooltips and labels.
- Let a click on a bar, point, row or filter value filter the other visuals on the page.
- Follow the app's colors and fonts, and switch between light and dark on their own. Never hard-code a color.
- Work with the keyboard (Tab to the chart, Enter, then arrow keys) and with a long press on touch screens.

**When to use them**

| Situation | Use |
|---|---|
| The app is mostly numbers and trends from a Power BI semantic model | These components. Start from the data app template |
| The owner approved a mock-up with its own look | Build to the mock-up. Do not swap in these components, because the look would change |
| One simple table or chart in an app that is mainly forms and workflow | Either. Fewer libraries is better, so weigh what is already in the project |

**Rules**

- Run `validate:visual` before a push. For a chart built while the app runs, it reports `incomplete`. Check those in the browser.
- If a request needs a chart type these do not support, say so before reaching for another library.
- The page does not state row limits, export, licensing or whether these work on the Power BI Pro route. Read each package's README in `node_modules` and test before promising any of those.
