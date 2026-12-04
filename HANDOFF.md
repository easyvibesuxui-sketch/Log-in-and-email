# SAM / RAM — Auth & Activation Handoff

Updated: 2026-12-04

## Live prototypes (GitHub Pages)

The repository is published with GitHub Pages from `main` (root), so every merge to `main` updates the site. Start page with every link: https://easyvibesuxui-sketch.github.io/Log-in-and-email/

| Page | URL | Source file |
|---|---|---|
| SAM login + activation flow | https://easyvibesuxui-sketch.github.io/Log-in-and-email/SAM%20Login%20Deploy.dc.html | `SAM Login Deploy.dc.html` |
| SAM activation (invitation CTA) | https://easyvibesuxui-sketch.github.io/Log-in-and-email/sam-welcome/ | forwards to `SAM Login Deploy.dc.html#welcome` |
| SAM invitation email | https://easyvibesuxui-sketch.github.io/Log-in-and-email/sam-invitation/ | `SAM Email Deploy.dc.html` |
| RAM login + activation flow | https://easyvibesuxui-sketch.github.io/Log-in-and-email/RAM%20Login%20Deploy.dc.html | `RAM Login Deploy.dc.html` (wraps SAM Login Deploy, `brand="RAM"`) |
| RAM activation (invitation CTA) | https://easyvibesuxui-sketch.github.io/Log-in-and-email/ram-welcome/ | forwards to `RAM Login Deploy.dc.html#welcome` |
| RAM link no longer valid | https://easyvibesuxui-sketch.github.io/Log-in-and-email/ram-link-invalid/ | forwards to `RAM Login Deploy.dc.html#invalid` |
| RAM invitation email | https://easyvibesuxui-sketch.github.io/Log-in-and-email/ram-invitation/ | `RAM Email Deploy.dc.html` |
| SAM daily digest e-mail (24 h) | https://easyvibesuxui-sketch.github.io/Log-in-and-email/digest/ | `SAM Daily Digest Email.dc.html` |
| SAM daily digest e-mail B (grid) | https://easyvibesuxui-sketch.github.io/Log-in-and-email/digest-b/ | `SAM Daily Digest Email B.dc.html` (`variant="email-b"`) |
| SAM daily digest PDF | https://easyvibesuxui-sketch.github.io/Log-in-and-email/digest-pdf/ | `SAM Daily Digest PDF.dc.html`; files in `downloads/` and `exports/` |
| RAM Handover report | https://easyvibesuxui-sketch.github.io/Log-in-and-email/pdf-designs/pdf/ram-handover/ | `pdf-designs/` |

The "Activate account" button of both deploy e-mails points to these GitHub links: SAM to `sam-welcome/`, RAM to `ram-welcome/` (link used: `RAM Login Deploy.dc.html#used`, broken: `#invalid`). The older Netlify sites (sam-login-cd-e627cbe96f, ram-login-cd-6643e01dd4, sam-invitation-email-cd-de28f29f59, ram-invitation-email-cd-f1b4e9ab68, sam-daily-digest-email) stopped updating when the Netlify account ran out of credits on 2026-11-20 and show an older version.

The SAM and RAM flows run on the same component. The `brand` prop (`"SAM"` default, `"RAM"`) only changes branding and copy, including every product name in the flow ("Join RAM", "Enter RAM", the error messages).

## Deep links (URL hash)

You can open any step directly by adding a hash to the flow URL, e.g. `…/SAM%20Login%20Deploy.dc.html#reset`.

| Hash | Screen | Design file |
|---|---|---|
| `#login` | Sign in (e-mail and password, or Google / Microsoft) | `SAM 01 Login` |
| `#recovery` | Forgot password (enter email) | `SAM 02 Forgot password` |
| `#code` | Enter 6-digit code | `SAM 03 Enter code` |
| `#reset` | Set new password | `SAM 04 New password` |
| `#done` | Password updated | `SAM 05 Password updated` |
| `#welcome` | Invitation landing: set a password or join with Google / Microsoft | `SAM 06 Welcome` |
| `#invalid` | Invitation link invalid or expired: "This link is no longer valid", with "What you can do: Ask your administrator to send you a new invitation." | `SAM 14 Link broken`, `RAM 14 Link broken` |
| `#used` | Login with the "activation link already used" notice | `SAM 13 Activation link used` |
| `#not-invited` | Login: e-mail not added by an administrator (example `k.wagner@example.com`) | `SAM 15 Not invited e-mail` |
| `#not-invited-google` | Login: Google account not added by an administrator | `SAM 16 Not invited Google` |
| `#not-invited-microsoft` | Login: Microsoft account not added by an administrator | `SAM 17 Not invited Microsoft` |

`SAM 13 Activation link used` is the login screen with `linkUsed=true`, which shows a notice that the activation link has already been used. On the flow URL it opens with `#used`.

`SAM Architecture.dc.html` maps all of the screens and links between them. Every SAM screen page (`SAM 01`–`SAM 17`) has a RAM twin (`RAM 01`–`RAM 17`, `brand="RAM"`). In the canvas Pages menu the pages are grouped SAM first, then RAM, each with Login pages before E-mails, then the docs.

## Flows

1. **Invitation:** Email CTA → `#welcome` → set a password **or** join with Google / Microsoft → `#login`, with an "Your account is activated. Sign in to continue." notice and the invited e-mail filled in
2. **Password recovery:** `#login` → `#recovery` → `#code` → `#reset` → `#done` → `#login`
3. **Link edge cases:** the link has already been used → login with notice; the link is broken or expired → `#invalid`
4. **Single sign-on:** `#login` offers "Sign in with Google" and "Sign in with Microsoft" under the Sign in button. Production needs real Google OAuth and Microsoft Entra ID sign-in, and should only accept an account an administrator has added.
5. **Account not added by an administrator:** signing in with an e-mail, Google account or Microsoft account that no administrator has added shows an error and does not sign in. The e-mail error sits under the e-mail field; the Google / Microsoft error sits under those buttons. Both tell the person to ask their administrator for an invitation.

There is no onboarding: the 5-step wizard and its "Setup complete" / "Account activated" end screen have been removed. Activation ends on the login screen.

Where the email CTA points, by `linkState`:
- `valid` → `#welcome`
- `used` → `#login`
- `broken` → `#invalid`

## PDF designs (RAM Handover Report)

`pdf-designs/` holds the RAM Handover Report PDF template (hand out, hand in, bulk, without booking, compare / Last Answer; English and German), brought in with its full history from `easyvibesuxui-sketch/syn-pdf-and-mail`. Start with `pdf-designs/pdf/ram-handover/README.md`; every variant is in `pdf-designs/pdf/ram-handover/examples/` as HTML, JSON and PDF, and `pdf-designs/HISTORY.md` lists the changes. Review page with comments: https://claude.ai/artifact/2UkZ3Mc3y3zWPTeMs5sWyY

## Daily digest e-mail

`SAM Daily Digest Email.dc.html` is the design for the digest sent to the responsible person, further responsible persons and dispatcher of a project when resources were planned for it.

- **Schedule:** Monday to Friday at 07:00 Europe/Berlin, covering the previous 24 hours. No mails on Saturday and Sunday; Monday's mail covers Friday, Saturday and Sunday (`period` prop: `weekday` | `monday`).
- **Dates:** every request and booking date is a range with start and end, each with date and time (`26.10.2026, 07:00 – 13.11.2026, 16:00`), also for truck transport requests and single-day requests (`26.10.2026, 07:00 – 26.10.2026, 16:00`).
- **Weight (equipment requests):** min and max weight are separate, optional fields. Both set: `20 t – 25 t`; only min: `min. 40 t`; only max: `max. 4 t`; neither: no Weight line. The sample shows all three (Excavator, Mobile crane, Telehandler).
- **No repeated fields:** the title already names the resource, so it is not repeated as a field. Person requests have no "Qualification" field (the title is the qualification); person bookings and direct bookings have no "Qualification" field (the title is name · personnel number · position; the position is one level, not a qualification path); crew bookings and direct bookings have no "Crew type" field (the title is crew · crew type).
- **Order:** projects → requests, direct bookings (booked without a request), bookings (resources assigned to a request) → within each group by resource type (Equipment, Person, Crew, Truck transport), then creation order. E-mail and PDF use the same grouping.
- **Content:** one-line title "Daily Resource Digest" ("Weekend Resource Digest" on Mondays; no kicker line), period (one line in Montserrat Medium with start and end date and time, without the time zone; times are Europe/Berlin, as the footer says; no preheader line above the mail), three totals at the top (requests, direct bookings, bookings), a summary with those three counts per project (`showSummary`; on phones each project name gets its own line), then one card per project (black header with cost center, title, counts and "Open project in SAM") holding a Requests, a Direct bookings and a Bookings group; each item shows its resource type, title and the fields from the specification. Person qualifications show 1, 2 or 3 levels as a path (`Electrician › High voltage`). A person request shows the qualification only as its title, with no separate "Qualification" field (see "No repeated fields").
- **Links:** project names (summary and section header) and the black "Open project in SAM" button open the project; every item card is a link to that plan (no separate button). The e-mail has no "Download as PDF" button and no "Change digest settings" link. In the summary, project rows are light grey and the Total row is dark.
- **PDF:** an A4 PDF of the same digest (no longer linked from the e-mail) (`variant` prop: `email` | `pdf`; canvas page `SAM Daily Digest PDF`). It has the header, the four totals (requests, direct bookings, bookings, projects), the summary, then one card per project with the three groups as tables (Resource / Item / Details / Created) with the item title linking to the plan; page numbers in the footer. Sample files: `downloads/SAM-digest-2026-10-21.pdf` (weekday) and `downloads/SAM-digest-2026-10-26.pdf` (Monday, Friday to Sunday). In production the button needs a real, signed PDF URL.
- **Colours (Syn design system):** ink Eerie Black `#151515`, secondary text Jet `#343434`, panels and e-mail ground Cultured `#f1f1f1`, dividers and card borders Silver Chalince `#a7b0b3`, brand bars Candy Apple `#ff1900`. Types: Request outlined in Eerie Black; Direct booking Amber `#fe7d00` and Booking Dodger Blue `#459af7`, both with bold white text as design asked (2.5:1 and 2.9:1, below 4.5:1: Eerie Black text would pass if needed). Summary project rows Cultured `#f1f1f1` with 8px corners (the earlier Misty Rose and red edge read as an error), Total Eerie Black. PDF: the same black header as the e-mails; four separate KPI tiles (12px corners); each project is one card (12px) whose entries are grouped as Requests, Direct bookings and Bookings: the coloured type pill and count, then a table styled like the RAM Handover Report overview (no box, Candy Apple column labels in ABC Favorit Expanded, rows numbered #1, #2 …, a Silver Chalince double rule between rows, none after the last one), columns # / Resource / Item / Details / Created, ordered by resource type, then time. The summary uses the same table look, Total as its last, bold row (in the e-mail a light grey row like the projects). Each project has its own colour, shown as a 16px dot (white ring with a Silver Chalince stroke, 12px colour inside) before the cost center in the summary and the project header, in both e-mail and PDF (the project's colour from SAM, picked from Syn library colours that carry no other meaning: not Amber or Dodger Blue, which mark direct bookings and bookings, and not the status colours Mantis, Honey or Vermilion; sample: 4711-200 Xanthous `#f4b642`, 4711-315 Dark Sienna `#411817`). Project headers are Cultured with a Silver Chalince rule, not black. E-mail and PDF share one look: four KPI tiles (Requests, Direct bookings, Bookings, Projects; number and label centred, label on one line; two per row on phones), the summary as the RAM-style table, and each project as one card with a light header (colour dot, cost center · title, counts, "Open project in SAM") and the three groups. In the e-mail a group lists its entries as numbered rows (#1, resource, red "Created" date, title (no "View in SAM" button, in the e-mail or the PDF), the fields as "Label: value" lines, additional information) under the same double rule; the whole row opens the entry. "Open project in SAM" is a black button in the light project header.
- **Type (Syn):** body text and all numbers in Montserrat (`uploads/Montserrat-400/500/600/700.woff2`, taken from the Syn library; numbers SemiBold 600). Titles (SAM, Daily Resource Digest, project titles) and every small uppercase label (SUMMARY, PERIOD, COST CENTER, column headers, resource type, the Requests / Direct bookings / Bookings pills) in ABC Favorit Expanded Medium, as Syn's Title 5 / Title 6. ABC Favorit Extended is no longer used in the digest.
- **Version B (grid):** `variant="email-b"`, canvas page `SAM · E-mail · Daily digest B (grid)`. Same text, data, KPI tiles and summary as version A (the header differs, see "Recap header" below), in a 960px card, with the entries laid out as a dense data grid (AG Grid style) for quick scanning. Each project has one table with one header row (Smoke, red ABC labels): # / Resource / Item / Qty / Start / End / Requested / booked by (no Created column). Requests, Direct bookings and Bookings are group rows inside that table (type pill and count; a double Silver Chalince rule between groups). Each entry is one line of 12px cells with a 1px Cultured rule between entries; Qty is never a dash: requests show their count (at least 1; no count given shows 1), and direct bookings and bookings show 1. B leaves out Tag, Weight and "Additional information" (they stay in version A and the PDF); the remaining fields (certificate, categories, qualifications) follow on one 11px line under the item, separated by " · ". Below 860px the header row is hidden and each entry becomes a two-column block with small red labels (Start | End, Qty | Requested by). Version A stays the default (`variant="email"`).
- **Phones (max 560px):** item fields stack (label above value); in the summary the column header row is hidden and each count carries its own small label.
- **Truck transport:** part of the digest (decided 2026-12-03). Truck transport is the fourth resource type, after Equipment, Person and Crew, in versions A and B and in the PDF.
- **Recap header (version B only, decided 2026-12-03):** version B gets the "Recap" header: a Candy Apple kicker "24 h  Recap" ("72 h  Recap" on Mondays) in ABC Favorit Expanded Medium 18px, above the black syniotec band image (`header="recap"`). Version A and the PDF keep the classic header; the recap header does not move to A. Status: decided, not yet switched on in the prototype; until then it can be seen on the test page `SAM Daily Digest Email Header Test` (which renders it on version A). The Figma frames are not updated yet.
- **Header band image (decided 2026-12-03):** one PNG image, exported from Figma at 3x (1536px wide; at least 2x, 1024px) and shown at 512px. In the HTML the `<img>` keeps the `width="512"` attribute (Outlook for Windows ignores CSS width and would show the file at its full pixel size), `height:auto`, `alt="syniotec"`, and sits in a table cell with an Eerie Black `#151515` background, so the band stays black with the alt text when images are blocked. Not rebuilt in HTML/CSS: the white syniotec logo and the phone would still have to be images (e-mail clients do not load web fonts), and Outlook / Gmail dark mode may recolour a CSS band but leave an image as it is. The current `uploads/syniotec-email-header.png` (900 × 158 px) is soft on retina screens and still has to be replaced.

## Validation rules in the prototype

- **Buttons are always enabled.** Sign in, Send code, Verify code, Save password and Join never grey out. Pressing one with missing or wrong input keeps the person on the screen, shows the reason under the field in Honey and moves focus to the first field to fix. These errors show after the first press and update while the person types (they disappear once fixed).
- **Login:** empty e-mail "Enter your e-mail.", wrong format "Enter a valid e-mail address.", empty password "Enter your password.". Empty fields no longer sign in.
- **Login e-mail:** the prototype knows one account, `workEmail` (default `m.becker@baugruppe-nord.de`, the invited account from the e-mail; any letter case). Sign in with any other e-mail shows the "not added by an administrator" error; editing the e-mail clears it.
- **Google / Microsoft on login:** sign in by default; with `ssoError` on, they show the "not added by an administrator" error for that provider.
- **Recovery email:** basic `name@domain.tld` pattern. "Send code" with an empty field shows "Enter your e-mail.", with a wrong format "Enter a valid e-mail address." (the format error also shows after leaving a filled field).
- **Code:** 6 inputs, digits only, one per field. "Verify code" with empty cells shows "Enter all 6 digits of the code." and focuses the first empty cell.
- **Resend code:** 30-second cooldown with a countdown, and the inputs are cleared.
- **New password (activation and reset):** five rules, listed under the field (no "*" in front) and each turning Mantis green when met: at least 8 characters, 1 number, 1 uppercase letter, 1 lowercase letter, 1 special character. Pressing "Join" / "Save password" shows "Enter a new password." or "This password doesn't meet all the requirements below." under the first field and "Repeat your new password." or "Passwords don't match." under the second. "Passwords don't match." also shows while typing in the repeat field.

## Forms and accessibility

- **Real forms:** every step with input (login, recovery, code, new password, activation) is a `<form noValidate>` with a `type="submit"` button, so Enter in any field submits. SSO buttons and links stay outside the submit path.
- **Labels:** every field has `<label for>` + `id` (`login-email`, `login-password`, `recovery-email`, `reset-password`, `reset-password-repeat`, `welcome-password`, `welcome-password-repeat`). The code cells are a group "6-digit code" with "Digit 1 of 6" … "Digit 6 of 6". Screen readers say "Email", "Password", "New password", not just "text field".
- **Autofill:** `name` and `autocomplete` on every field: `username` + `current-password` on login, `email` on recovery, `one-time-code` on the first code cell, `new-password` on both new-password fields. The new-password forms carry a hidden `username` field (the invited / recovery e-mail) so password managers save the right account.
- **Errors:** each error sits under its field with an `id`, `role="alert"`; the field gets `aria-invalid="true"` and `aria-describedby` pointing to it (the new-password fields also point to the rules list).
- **"*":** only marks required fields (`required` on the input; the star itself is `aria-hidden`). Errors and password rules no longer start with "*".
- **Wording:** one term, "Sign in": the login heading is "Sign in" and the done screen button "Back to sign in".
- **Eye button:** its name follows the state, "Show password" ↔ "Hide password", with `aria-controls` on the field(s) it toggles.

## Component props (`SAM Login Deploy`)

| Prop | Type | Default | Notes |
|---|---|---|---|
| `startStep` | enum | `welcome` | One of the hash values above. The URL hash overrides it. |
| `errorState` | boolean | false | Shows the e-mail "not added by an administrator" error |
| `ssoError` | boolean | false | Google / Microsoft sign-in shows the "not added by an administrator" error |
| `loginError` | `none` \| `email` \| `google` \| `microsoft` | `none` | Opens Login already showing that error (the `#not-invited…` hashes do the same) |
| `linkUsed` | boolean | false | Shows the "activation link already used" notice |
| `brand` | `SAM` \| `RAM` | `SAM` | Branding |
| `firstName`, `workEmail` | text | `Max`, `m.becker@baugruppe-nord.de` | Name and invited e-mail on the activation screen; `workEmail` is also the account the login accepts |

Invitation email props: `linkState` (`valid`/`used`/`broken`), `expiryDays` (default 7), `showAccessList`, `showLanguageNote`.

## Visual tokens

- **Fonts:** ABC Favorit Expanded (`FavoritExp`) for headlines, ABC Favorit Extended (`FavoritExt`) for UI, with Helvetica as fallback. These are licensed Dinamo fonts and are currently inlined in the prototype, so production needs a proper web license.
- **Palette:** every screen, e-mail and the map use the Syn design system colours (Figma names). Login and activation are dark: ground Eerie Black `#151515`; text White `#ffffff`, supporting copy Cultured `#f1f1f1`, secondary and placeholders Silver Chalince `#a7b0b3` (8.3:1 on Eerie Black); field lines and outline-button borders Silver Chalince (field boundaries need 3:1); dividers, notices and button hover fills Jet `#343434`.
- **Primary button (login):** red `#d91500` with White text, bold 14px: 5.2:1, passes WCAG AA 4.5:1 (changed 2026-12-04 from Candy Apple `#ff1900`, which was 3.9:1). Used by Sign in, Send code, Verify code, Save password, Join and Back to sign in. Candy Apple stays for the logo-level accents (kickers, notice icons, link hover), not as a text background. Hover fades to 74% opacity (Syn hover). There is no disabled state any more (see Validation rules). `#d91500` is not a Syn token yet; it could move into Syn as a darker Candy Apple for button fills.
- **Status:** inline errors Honey `#ffb30f` (10.2:1 on Eerie Black; Syn's error red Vermilion `#ec0808` is only 4.0:1 on the dark ground, so it is not used there) · success Mantis `#71c562` · brand red for kickers and required marks Candy Apple `#ff1900`.
- **Primary button:** 320px max width, 15px vertical padding, 14px bold, no radius
- **Inputs:** one style on every login screen (login, forgot password, new password, activation): 64px line with a Silver Chalince underline, floating label in ABC Favorit Expanded Medium (15px in the field → 12px above it when focused or filled, 130ms), 16px value, eye toggle on password fields. The activation screen uses the same underline fields, no boxed inputs.
- **SSO buttons:** transparent, 1px Silver Chalince `#a7b0b3` border (hover White border, Jet fill), 48px tall, two across in 320px; they wrap to one per row when narrow
- **Invitation e-mails:** ground Cultured `#f1f1f1`, card White, text Eerie Black, secondary text Jet `#343434`, dividers Silver Chalince, header and footer Eerie Black. "Activate account" is a Syn primary button: Eerie Black with Cultured text, hover 74% opacity; the brand red stays on the logo, the kicker and the list bullets.

## Responsive behaviour

- **Auth screens (≤ 960px):** the photo panel is hidden and the form takes the full width with 20px side padding; the 6 code fields share the row.
- Checked at 375px and 1280px: no horizontal scrolling on any step.

## Notes for engineering

- The prototype uses inline styles and local state only. There is no backend: codes, passwords, invites and accounts are not really checked.
- The email is a design mock. It needs rebuilding as table-based HTML for email clients, and the CTA URLs must be replaced with real signed activation links.
- The login visual (the excavator scene) comes from `excavator-scene.js`.
- Removed in November: the 5-step onboarding wizard and its end screen (`SAM 12 Setup complete`, with the globe background `globe-bg.js`), and the old separate copies `SAM Login.dc.html` and `SAM-Login-standalone.html`.
