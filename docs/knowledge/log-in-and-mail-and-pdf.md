# სესია „log in and Mail and PDF“: SAM / RAM login, მეილები და Daily Digest

განახლდა: 2026-12-03. ეს ფაილი სამუშაოს გადასაცემადაა დაწერილი: აგენტმა, რომელსაც ეს ჩატი არ უნახავს, აქედან უნდა შეძლოს გაგრძელება. დეტალური პროდუქტის სპეციფიკაცია `HANDOFF.md`-შია, აქ მოკლე ვერსია, გადაწყვეტილებები და სამუშაო პროცესია.

---

## 1. მიზანი

ვაკეთებთ syniotec-ის ორი პროდუქტის, **SAM** და **RAM**-ის, ინტერაქტიულ დიზაინ-პროტოტიპებს. სამუშაო ოთხ ნაწილად იყოფა:

1. **Login და აქტივაციის flow.** მოწვევის ლინკი, პაროლის დაყენება, Google / Microsoft SSO, პაროლის აღდგენა და შეცდომის ეკრანები: ლინკი გამოყენებულია, ლინკი გატეხილია, ადმინისტრატორს ანგარიში არ დაუმატებია.
2. **მოწვევის მეილები** SAM-ისა და RAM-ისთვის.
3. **SAM Daily Resource Digest მეილი.** ყოველდღიური შეჯამება პროექტის პასუხისმგებელ პირებსა და დისპეჩერს: ახალი მოთხოვნები (requests), პირდაპირი ჯავშნები (direct bookings) და ჯავშნები (bookings). მას ორი ვერსია (A და B) და ცალკე PDF აქვს.
4. **Figma.** დიზაინები Figma-შიც გადაგვაქვს, დიზაინერების გუნდისთვის.

რატომ: დიზაინერი (მომხმარებელი) პროტოტიპებით ამოწმებს და აზუსტებს UX-ს. შედეგი დეველოპერებისთვის handoff-ია: ლაივ ლინკები, `HANDOFF.md` და Figma ფრეიმები.

---

## 2. რა გაკეთდა

### ფაილები (რეპოს ძირში)

| ფაილი | რა არის |
|---|---|
| `SAM Login Deploy.dc.html` | მთელი login/აქტივაციის flow ერთ კომპონენტში. ნაბიჯები URL hash-ით იცვლება (`#login`, `#welcome`, `#invalid` …). |
| `RAM Login Deploy.dc.html` | იგივე კომპონენტი `brand="RAM"`-ით. |
| `SAM 01`–`SAM 17 *.dc.html`, `RAM 01`–`RAM 17 *.dc.html` | ცალკეული ეკრანები კანვასისთვის (Login, Forgot password, Enter code, New password, Password updated, Welcome, Activation link used, Link broken, Not invited e-mail/Google/Microsoft). |
| `SAM Email Deploy.dc.html`, `RAM Email Deploy.dc.html`, `SAM/RAM Invitation Email.dc.html` | მოწვევის მეილები. |
| `SAM Daily Digest Email.dc.html` | digest-ის მთავარი კომპონენტი. `variant`: `email` (A) \| `email-b` (B, grid) \| `pdf`. `period`: `weekday` \| `monday`. `header`: `classic` \| `recap`. `showSummary`. |
| `SAM Daily Digest Email B.dc.html` | wrapper: `variant="email-b"`. |
| `SAM Daily Digest PDF.dc.html` | wrapper: `variant="pdf"`. |
| `SAM Daily Digest Email Header Test.dc.html` | **ახალი, ტესტისთვის.** wrapper: `variant="email" header="recap"`. |
| `SAM Architecture.dc.html` | ეკრანებისა და მათ შორის კავშირების რუკა. |
| `SAM Excavator Interactive.dc.html`, `excavator-scene.js` | login-ის ვიზუალი (ექსკავატორის სცენა). |
| `compat.json` | კანვასის მანიფესტი: გვერდების სია და სახელები. ახალი `.dc.html` გვერდი აქაც უნდა დარეგისტრირდეს. |
| `HANDOFF.md`, `handoff-src.html`, `SAM RAM Handoff.html` | handoff დოკუმენტაცია. HTML ვერსიები სკრიპტით გენერირდება. |
| `exports/SAM-daily-digest-email.html`, `exports/SAM-daily-digest-email-B.html`, `exports/SAM-daily-digest.pdf` | ცალკე, standalone ექსპორტები. |
| `downloads/SAM-digest-2026-10-21.pdf` (weekday), `downloads/SAM-digest-2026-10-26.pdf` (monday) | PDF ნიმუშები. |
| `uploads/` | ფონტები (Montserrat 400/500/600/700 woff2, ABC Favorit), სურათები, `syniotec-email-header.png`. |
| `index.html`, `digest/`, `digest-b/`, `digest-pdf/`, `sam-welcome/`, `ram-welcome/`, `sam-invitation/`, `ram-invitation/`, `sam-link-invalid/`, `ram-link-invalid/` | GitHub Pages-ის მთავარი გვერდი და მოკლე ლინკები (გადამისამართებები). |
| `pdf-designs/` | RAM Handover Report-ის PDF შაბლონი, შემოტანილი რეპოდან `syn-pdf-and-mail`. |
| `support.js`, `image-slot.js` | Claude Design-ის runtime, რომელიც `.dc.html`-ს ბრაუზერში არენდერებს. |

### ბოლო ეტაპზე გაკეთებული (PR #43–#50)

- **#43, #44: Digest B (grid).** ერთი dense ცხრილი თითო პროექტზე, AG Grid-ის სტილში. Requests, Direct bookings და Bookings ცხრილში group row-ებად ჩანს.
- **#45: Login.** წითელ ღილაკებზე თეთრი ტექსტი.
- **#46: B ვერსია.** ამოღებულია Created სვეტი, Tag, Weight და Additional information. A-სა და PDF-ში ეს ველები დარჩა.
- **#47: B ვერსია, Qty.** მოთხოვნის Qty არასოდეს არის „—“. თუ რაოდენობა არ არის მითითებული, ჩანს `1`.
- **#48: ახალი header-ის ტესტი.** მომხმარებლის მობაილის მეილის დიზაინიდან (Figma frame „Rental report email“, node `8236:4417`) ავიღეთ წითელი kicker „24 h  Recap“ (ორშაბათს „72 h  Recap“), ქვემოთ კი სურათი: შავი ზოლი თეთრი syniotec-ით და ტელეფონით (`uploads/syniotec-email-header.png`, 900×158 px). ჩაირთვება `header="recap"`-ით. A, B და PDF ძველი (classic) header-ით დარჩა.
- **#50: Qty და პოზიცია.** B-ში direct bookings და bookings-საც აქვთ Qty `1`. პერსონის ჯავშნის სათაურში კვალიფიკაციის ბილიკის ნაცვლად ერთი პოზიციაა: „Lukas Brandt · P-20318 · Foreman“ (ადრე „Site management › Foreman“), „Anja Vogel · P-21104 · Welder“ (ადრე „Welder › Structural steel“). ეს ცვლილება A-ში, B-სა და PDF-შიც აისახა.

### Figma

- ფაილი `uNTCaDLpRs00HJFMOWXxP6`, გვერდი „Email And Log in“ (`7819:18282`).
- Digest B ფრეიმი: `8283:12`, „SAM · E-mail · Daily digest B (grid)“, x=1400, y=8653, 1280×2282. Qty ველები („1“) ტექსტური node-ებია `8283:254` და `8283:271`.
- რეფერენსი, მომხმარებლის მობაილის header: `8236:4417` („Rental report email“, 400×421). მისი header სურათი node `8236:4419`-ია.
- Login ეკრანებიც Figma-შია, ადრეულ ეტაპზე გადატანილი.

---

## 3. გადაწყვეტილებები და მიზეზები

**დიზაინ-სისტემა**
- ყველა ფერი **Syn design system**-იდანაა, Figma-ს სახელებით. კონტრასტის კომპრომისები `HANDOFF.md`-შია ჩაწერილი: მაგალითად, წითელზე თეთრი 3.9:1-ია და დიზაინერის არჩევანია.
- Login-ზე შეცდომები **Honey `#ffb30f`** ფერისაა და არა Vermilion. მიზეზი: Vermilion მუქ ფონზე მხოლოდ 4.0:1-ს იძლევა.

**Flow**
- Onboarding wizard ამოღებულია. აქტივაცია login ეკრანზე მთავრდება, შეტყობინებით „Your account is activated“.
- SAM და RAM ერთ კომპონენტზე მუშაობს (`brand` prop). ეს დუბლიკაციას გვაცილებს: RAM მხოლოდ ბრენდინგითა და ტექსტით განსხვავდება.

**Digest-ის შინაარსი**
- ერთი ველი ორჯერ არ ჩანს: თუ სათაური რესურსს უკვე ასახელებს, ველად აღარ მეორდება. ამიტომ person request-ს „Qualification“ ველი არ აქვს.
- ყველა თარიღი დიაპაზონია, დასაწყისითა და დასასრულით, თითოეულში თარიღი და დრო.
- Weight min/max ცალ-ცალკე ველებია: `20 t – 25 t` / `min. 40 t` / `max. 4 t`.
- Period-ში დროის ზონა არ იწერება. ფუტერი ამბობს, რომ დრო Europe/Berlin-ისაა.
- პროექტის ფერი 16px წერტილით ჩანს. ეს ფერი არ შეიძლება იყოს Amber ან Dodger Blue: ისინი ტიპების აღსანიშნავადაა დაკავებული.
- მეილიდან ამოღებულია „Download PDF“ ღილაკი, „View in SAM“ ღილაკები და preheader. მომხმარებელმა ასე ითხოვა.

**B ვერსია**
- B-ს მიზანი სწრაფი სკანირებაა. ამიტომ აქ ნაკლები ველია, ვიდრე A-ში და PDF-ში.
- Qty-ის ნაგულისხმევი მნიშვნელობა 1-ია, რადგან მოთხოვნა ყოველთვის მინიმუმ 1 ერთეულზეა. ჯავშანი (direct booking / booking) ყოველთვის 1 რესურსია, ამიტომ მას Qty `1` აქვს.
- პერსონის ჯავშანში (direct booking / booking) იწერება პოზიცია, ერთი დონით, და არა კვალიფიკაციის ბილიკი. მრავალდონიანი ბილიკი (`Electrician › High voltage`) მხოლოდ person request-ის სათაურშია, რადგან იქ ის კვალიფიკაციაა.

**Header-ის ტესტი**
- გაკეთდა ცალკე გვერდად და prop-ით, რომ A და B არ შეცვლილიყო.
- ზოლი ერთი სურათია, რადგან მეილის კლიენტებში ყველგან ერთნაირად ჩანს.
- ცნობილი ხარვეზი: წყარო 900px სიგანისაა, ამიტომ retina ეკრანზე ოდნავ რბილია.

**მფლობელის გადაწყვეტილებები (2026-12-03)**
- **„Recap“ header მხოლოდ B ვერსიაშია.** მფლობელს მოეწონა, მაგრამ A-ზე არ გადადის. A და PDF classic header-ით რჩება. B-ში ჩაირთვება `header="recap"`-ით. ჯერ მხოლოდ ჩაწერილია (აქ და `HANDOFF.md`-ში): B-ს wrapper ჯერ არ შეცვლილა, ექსპორტები და PDF ხელახლა არ დაგენერირებულა.
- **Header-ის სურათი: ერთი PNG, Figma-დან 3x ექსპორტი** (1536px სიგანე; მინიმუმ 2x, 1024px), ეკრანზე 512px. HTML/CSS ზოლი არ ავირჩიეთ. მიზეზი: მეილის კლიენტები web ფონტს არ ტვირთავს, ამიტომ თეთრი syniotec ლოგო და ტელეფონი მაინც სურათი იქნებოდა; Outlook-ისა და Gmail-ის dark mode CSS ფონს ფერს უცვლის, სურათს კი არა. სურათი ყველგან ერთნაირად ჩანს. HTML-ში აუცილებელია: `width="512"` ატრიბუტი (Outlook Windows-ზე CSS სიგანეს არ ცნობს და სურათს სრული ზომით აჩვენებს), `alt="syniotec"` და Eerie Black `#151515` ფონი უჯრაზე, რომ სურათის დაბლოკვისას ზოლი მაინც შავი დარჩეს. ექსპორტი ჯერ არ გაკეთებულა.
- **Truck transport digest-ში შედის.** მეოთხე რესურსის ტიპია (Equipment, Person, Crew-ის შემდეგ) A-ში, B-სა და PDF-ში.
- **Figma:** ამ გადაწყვეტილებების გამო Figma არ შეცვლილა. Figma-ს შეხება მხოლოდ მფლობელის ცალკე თხოვნით.

**ჰოსტინგი**
- ჰოსტინგი GitHub Pages-ზეა (`main` branch, root), რადგან Netlify-ის კრედიტები 2026-11-20-ს ამოიწურა. ძველი Netlify საიტები აღარ ახლდება.

---

## 4. ტექნიკური დეტალები

### რეპო და ბრენჩი
- რეპო: `easyvibesuxui-sketch/Log-in-and-email`. სამუშაო ბრენჩი: `claude/optimistic-meitner-18fs9q`. საბაზისო ბრენჩი: `main`.
- ლაივ საიტი: https://easyvibesuxui-sketch.github.io/Log-in-and-email/ (ყოველი merge `main`-ში საიტს ანახლებს).
- კანვასი (Claude Design artifact): https://claude.ai/artifact/VaUcMFtHrmoi1TmfEW8WxM. ბოლო ვერსია v69-ია.
  - კომენტარები მოდის `https://claude.ai/code/artifact/e76c711b-c628-45d3-b051-0dd272a95e26`-ზე.
  - კომენტარს პასუხი მის thread-ში ეწერება, მაგრამ **resolve არ კეთდება**.
- RAM Handover Report-ის რევიუს გვერდი: https://claude.ai/artifact/2UkZ3Mc3y3zWPTeMs5sWyY

### სტეკი
- **Claude Design `.dc.html` კომპონენტები**, runtime `support.js` (React 18.3.1 + Babel standalone 7.29.0, CDN-იდან). სინტაქსი:
  - `{{ hole }}` ჩასმები;
  - `<sc-for>` / `<sc-if value="{{ … }}">`;
  - ლოგიკა: `<script type="text/x-dc" data-dc-script data-props="…">`, `class Component extends DCLogic { renderVals() { … } }`;
  - `data-props` HTML-escaped JSON-ია და prop-ების სქემას შეიცავს: editor, options, default, tsType, section;
  - wrapper გვერდები სხვა კომპონენტს `<dc-import name="…" variant="…">`-ით იძახებენ;
  - სტილი ხშირად inline-ია ან `renderVals`-ის style ობიექტებით;
  - მობაილის წესები `@media (max-width: 860px)` და `(max-width: 560px)`-შია, მაგალითად `.dg-pad`.
- **ფონტები:**
  - ABC Favorit Expanded (`FavoritExp`), სათაურებისა და პატარა UPPERCASE ლეიბლებისთვის;
  - ABC Favorit Extended (`FavoritExt`), Login UI-სთვის;
  - Montserrat, digest-ის ტექსტისა და რიცხვებისთვის.
  - Figma-ში `FavoritExp` → „ABC Favorit Expanded“, `FavoritExt` → „ABC Favorit Extended“.
  - Dinamo-ს ფონტები ლიცენზირებულია: production-ს web ლიცენზია სჭირდება.
- **Syn ფერები:** Eerie Black `#151515`, Jet `#343434`, Silver Chalince `#a7b0b3`, Cultured `#f1f1f1`, Smoke `#fbfbfb`, Candy Apple `#ff1900`, Amber `#fe7d00` (direct booking), Dodger Blue `#459af7` (booking), Mantis `#71c562`, Honey `#ffb30f`, Vermilion `#ec0808`, Gray X `#b9b9b9`.

### Digest-ის მონაცემების სტრუქტურა (კომპონენტში ჩაშენებული sample)
- ორი პროექტი: `4711-200` „Neubau Logistikzentrum Hamburg-Billbrook“ (ფერი Xanthous `#f4b642`) და `4711-315` „Sanierung Brücke B75 Lübeck“ (Dark Sienna `#411817`).
- თითო item-ს აქვს:
  - `kind`: request / direct booking / booking;
  - რესურსის ტიპი: Equipment, Person, Crew, Truck transport;
  - სათაური, `createdAt`;
  - `details`: `{label, value}` სია, მაგალითად dates, by, qty, Tag, Weight, certificate, categories, qualifications, Additional information.
- B-ს mapping `kindGroups`-შია: Tag, Weight და created date აქ იფილტრება; `qty: qty ? qty.value : "1"` ყველა ჩანაწერზე მოქმედებს (`hasQty: true`).
- B-ს grid: `gridTemplateColumns: "30px 120px minmax(0,1fr) 40px 120px 120px 150px"`. სვეტები: # / Resource / Item / Qty / Start / End / Requested / booked by.
- პროექტის ლინკი: `https://app.syniotec.com/projects/<cc>` (mock).

### სამუშაო პროცესი (ყოველი ცვლილებისთვის)
1. ფაილების რედაქტირება.
2. რენდერის შემოწმება Playwright-ით:
   - ლოკალური სერვერი: `python3 -m http.server 8765` რეპოს ძირიდან;
   - CDN მოთხოვნები ლოკალურ `node_modules`-ზე გადაიმისამართება;
   - ორი სიგანე: 375px და 720px (B-სთვის 1280px);
   - Chromium წინასწარაა დაყენებული, `require('playwright')` მუშაობს.
3. თუ digest შეიცვალა, თავიდან უნდა დაგენერირდეს PDF-ები (`downloads/`, `exports/`), standalone ექსპორტები (A და B) და handoff HTML.
   - ამას წინა სესიის scratchpad-ის სკრიპტები აკეთებდა: `digest_ship.sh`, `prev_b.txt`, `makepdf.js`, `handoff_regen.py`. ისინი რეპოში **არ არის** და ახალ კონტეინერში აღარ იარსებებს.
   - თავიდან დაწერის შემთხვევაში:
     - PDF: Playwright `page.pdf()` `SAM Daily Digest PDF.dc.html`-ზე, A4. ორშაბათის ვერსიისთვის wrapper-ში `period="monday"` უნდა ჩაისვას;
     - standalone ექსპორტი: დარენდერებული `.dg-outer`-ის outerHTML და მისი `<style>`, ფონტები base64-ით ჩაშენებული.
4. კანვასზე გამოქვეყნება:
   - Artifact publish, `url`-ით: `root` = საქაღალდე, რომელშიც `project/<ფაილი>` სტრუქტურაა; `file_path` = `project/compat.json`; `files`-ში შეცვლილი ფაილები;
   - თუ publish უარს ამბობს ფაილების წაუკითხაობის გამო, ჯერ Artifact `read` `paths`-ით, მერე ხელახლა publish.
5. Commit (ინგლისური მესიჯი, trailer-ით), push ბრენჩზე, PR `main`-ში `gh api` REST-ით.
   - GraphQL / `gh pr` აქ არ მუშაობს;
   - merge მეთოდი: `merge`;
   - ბოლოს ბრენჩის fast-forward `main`-ზე და push.
6. Figma-ში ცვლილება მხოლოდ მომხმარებლის თხოვნით. html_to_figma-ს შემდეგ ფონტი უნდა გადაიმაპოს ABC Favorit-ზე.
7. მომხმარებელს პასუხი ქართულად, ან ინგლისურად, თუ ინგლისურად წერს.

### მნიშვნელოვანი წესები
- `compat.json`-ში ყოველი ახალი გვერდი უნდა დარეგისტრირდეს. ჯგუფების რიგი: ჯერ SAM, მერე RAM; ჯერ Login, მერე E-mail, ბოლოს Docs.
- ახალი SAM ეკრანის გვერდს RAM-ის ტყუპი სჭირდება (`brand="RAM"`).
- ცვლილება A-ში, B-ში თუ PDF-ში `HANDOFF.md`-შიც უნდა აისახოს (ინგლისურად, რეპოს სტილში).

---

## 5. რა დარჩა და ცნობილი პრობლემები

**ღია საკითხები**
- სამივე წინა საკითხი (Recap header, header-ის სურათი, Truck transport) 2026-12-03-ს გადაწყდა, იხ. ნაწილი 3, „მფლობელის გადაწყვეტილებები“.

**გადაწყვეტილი, მაგრამ ჯერ გასაკეთებელი**
- B ვერსიაში `header="recap"`-ის ჩართვა (`SAM Daily Digest Email B.dc.html`), შემდეგ B-ს standalone ექსპორტის განახლება.
- header-ის სურათის 3x ექსპორტი Figma-დან (node `8236:4419`) და `uploads/syniotec-email-header.png`-ის ჩანაცვლება. Figma-ში ექსპორტისთვისაც მფლობელის ნებართვაა საჭირო.
- `handoff-src.html` და `SAM RAM Handoff.html` ჯერ ძველ ტექსტს აჩვენებს (Truck transport „ღიაა“). HANDOFF.md-დან თავიდან უნდა დაგენერირდეს.
- Figma-ს B ფრეიმის (`8283:12`) header-ის განახლება, მხოლოდ მფლობელის თხოვნით.

**ცნობილი შეზღუდვები**
- Direct booking (Amber) და Booking (Dodger Blue) თეთრი ტექსტით WCAG 4.5:1-ს ვერ აკმაყოფილებს. ეს დიზაინერის არჩევანია.
- Production-ისთვის საჭიროა:
  - table-based მეილის HTML;
  - ხელმოწერილი აქტივაციის და PDF ლინკები;
  - რეალური Google OAuth და Microsoft Entra ID;
  - backend: პროტოტიპი არაფერს ამოწმებს.
- ძველი Netlify საიტები მოძველებულია. მხოლოდ GitHub Pages-ის ლინკები გამოიყენეთ.

---

## 6. ტერმინები და ბიზნეს-ლოგიკა

**პროდუქტები და როლები**

| ტერმინი | მნიშვნელობა |
|---|---|
| **SAM** | Smart Asset Manager, syniotec-ის პროდუქტი რესურსების (ტექნიკა, ადამიანები, ბრიგადები, ტრანსპორტი) პროექტებზე დასაგეგმად. |
| **RAM** | syniotec-ის მეორე პროდუქტი (rental / handover-ის მხარე; მაგალითად RAM Handover Report). იმავე login flow-ს იყენებს, განსხვავებული ბრენდინგით. |
| **syniotec** | კომპანია (syniotec GmbH). |
| **Syn** | syniotec-ის design system: ფერები, ფონტები, ღილაკები. |
| **Responsible person / further responsible persons / dispatcher** | digest-ის მიმღებები, პროექტის მიხედვით. |
| **Administrator** | უგზავნის მომხმარებელს მოწვევას. ანგარიში, რომელიც ადმინისტრატორს არ დაუმატებია, ვერ შედის, SSO-თიც კი („not added by an administrator“). |

**Digest-ის ერთეულები**

| ტერმინი | მნიშვნელობა |
|---|---|
| **Request** | რესურსის მოთხოვნა პროექტისთვის. რაოდენობა (Qty) ≥ 1. |
| **Direct booking** | რესურსი, რომელიც მოთხოვნის გარეშე პირდაპირ დაიჯავშნა. ფერი Amber. |
| **Booking** | რესურსი, რომელიც მოთხოვნაზე მიენიჭა. ფერი Dodger Blue. |
| **Resource types** | Equipment, Person, Crew, Truck transport. |
| **Cost center** | პროექტის კოდი, მაგალითად `4711-200`. |
| **Qualification path** | პიროვნების კვალიფიკაცია 1–3 დონით, მაგალითად `Electrician › High voltage`. გამოიყენება person request-ის სათაურში. |
| **Position** | პერსონის პოზიცია ჯავშანში (direct booking / booking), ერთი დონით, მაგალითად `Foreman`, `Welder`. სათაურის ფორმატი: სახელი · პერსონალის ნომერი · პოზიცია. |

**Digest-ის განრიგი და რიგი**
- **განრიგი:** ორშაბათიდან პარასკევამდე 07:00 Europe/Berlin, წინა 24 საათზე. შაბათ-კვირას მეილი არ იგზავნება. ორშაბათის მეილი პარასკევ–კვირას მოიცავს და სათაურად „Weekend Resource Digest“ აქვს (`period="monday"`).
- **რიგი:** პროექტი → Requests → Direct bookings → Bookings → რესურსის ტიპის მიხედვით → შექმნის რიგით.

**აქტივაციის ლინკი**
- **Activation link states (`linkState`):** `valid` → Welcome, `used` → Login შეტყობინებით, `broken` → „This link is no longer valid“.
- **პაროლის წესები:** ≥8 სიმბოლო, მინიმუმ 1 ციფრი, 1 დიდი ასო, 1 პატარა ასო და 1 სპეციალური სიმბოლო.
- **ვერიფიკაციის კოდი:** 6 ციფრი; თავიდან გაგზავნამდე 30 წამი.

**Charging Rules:** ამ სესიაში არ განხილულა.
