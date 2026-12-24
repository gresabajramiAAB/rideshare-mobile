# RideShare — Java 15

## Çfarë ndërtova
Këtë javë nuk shtova veçori të reja. Përgatita demonstrimin final të RideShare dhe e rikontrollova aplikacionin para mbrojtjes.

- **Problemi:** studentët që udhëtojnë drejt AAB-së e kanë vështirë të gjejnë një vend të lirë në makinë dhe të dinë me siguri nëse u është konfirmuar.
- **Përdoruesit:** Arta (udhëtare) kërkon një vend. Dritoni (shofer) ofron udhëtimin dhe i pranon kërkesat.
- **Rrjedha:** Arta hap listën → zgjedh udhëtimin → dërgon kërkesën → kërkesa është "në pritje" → Dritoni e pranon → kërkesa bëhet "pranuar", vendet ulen me 1 dhe Arta merr njoftim.

**Rasti i vështirë:** ka mbetur 1 vend dhe dy kërkesa janë në pritje. Dritoni pranon të parën, pastaj të dytën. E dyta merr 409 "Nuk ka vende të lira", mbetet në pritje dhe vendet mbeten 0, jo -1.

**Vendimi teknik:** pranimi bëhet në një transaksion të vetëm në databazë, te `pranoKerkesen()`. Rreshti i udhëtimit bllokohet me `FOR UPDATE`, që dy pranime njëkohësisht të radhiten. Statusi i kërkesës, numri i vendeve dhe njoftimi ndryshojnë bashkë ose nuk ndryshon asgjë. Shoferi merret nga sesioni, jo nga të dhënat që dërgon telefoni.

## Provat që bëra
Provat u bënë më 24.12.2026, me të dhëna fiktive.

### Prova 1: Demoja ka një fillim, veprim dhe rezultat të qartë.

| Pjesa | Hapat | Rezultati i pritur | Çfarë ndodhi |
| --- | --- | --- | --- |
| Fillimi | Hapja e `/`, `/udhetimi/6` dhe `/api/udhetimet` në demon publike | Përgjigje 200 dhe lista e udhëtimeve | 200 për të treja; lista erdhi nga databaza ✔ |
| Veprimi dhe rezultati | `npm test`: Dritoni pranon kërkesën e Artës për 1 vend | 200, kërkesa `pranuar`, 0 vende | Kaloi ✔ |
| Rasti i vështirë | `npm test`: vendi i fundit është zënë, pranohet kërkesa e dytë | 409, kërkesa në pritje, 0 vende | Kaloi ✔ |
| Pa leje | `npm test`: Beni pranon një kërkesë në udhëtimin e Dritonit | 403, asgjë nuk ndryshon | Kaloi ✔ |
| Rrjedha e plotë publike | Hyrja me GitHub, pastaj kërkesa dhe pranimi | Hyrja punon dhe kërkesa pranohet | **Dështoi:** `/api/auth/providers` dhe `/api/auth/session` kthejnë 500, prandaj kërkesa dhe pranimi nuk mund të bëhen në demon publike ✘ |

Testet: `tests 3 · pass 3 · fail 0`. Ato thërrasin funksionin e serverit direkt, jo butonat në shfletues. `npm run build` përfundoi pa gabime.

### Prova 2: Mund të shpjegoj kontributin tim pa lexuar kodin e AI-së.
- Hapat: shpjegoj me fjalët e mia problemin, rrugën e një kërkese nga Arta te Dritoni, pse vendi i fundit nuk jepet dy herë dhe pse shoferi merret nga sesioni.
- Rezultati i pritur: shpjegimi bëhet pa hapur kodin dhe kolegu e kupton rrjedhën.
- Çfarë ndodhi: prova me koleg **nuk është bërë ende** në kohën e këtij raporti. Mbetet për mbrojtjen individuale.

### Prova 3: Raporti përmban linkun e demos dhe kufizimet e njohura.
- Hapat: hapja e linkut të demos dhe krahasimi i kufizimeve të shënuara me gjendjen reale.
- Rezultati i pritur: linku hapet dhe kufizimet janë të sakta.
- Çfarë ndodhi: linku hapet (200). Kufizimi i Javës 14 për hyrjen me GitHub është ende i pranishëm dhe është shënuar më poshtë ✔

## Ku gjendet puna
- Demoja publike: https://rideshare-mobile-plum.vercel.app
- Aplikacioni Next.js: `aplikacioni/`
- Kërkesat dhe pranimi: `aplikacioni/src/lib/kerkesat.ts`
- Rruga e pranimit: `aplikacioni/src/app/api/kerkesat/[id]/prano/route.ts`
- Lista dhe detajet: `aplikacioni/src/app/page.tsx`, `aplikacioni/src/app/udhetimi/[id]/page.tsx`
- Testet: `aplikacioni/tests/pranim.test.mjs`
- Instalimi dhe nisja: `README.md`

## Çfarë mbetet për përmirësim
- **Hyrja me GitHub nuk punon në demon publike** (500 nga NextAuth). Shkaku i mundshëm janë variablat që mungojnë ose janë gabim në Vercel. Hapi i ardhshëm: kontrolloj `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `GITHUB_ID` dhe `GITHUB_SECRET`, e ripublikoj dhe e provoj rrjedhën me dy llogari në telefon.
- Kur dështon hyrja, `/api/udhetimet/6/gjendja` kthen 503 "Nuk u lidhëm me databazën", që është mesazh i pasaktë. Duhet një mesazh i veçantë për hyrjen.
- Testet nuk e provojnë rrugën HTTP me sesion dhe përdorin të njëjtën databazë si aplikacioni. Hapi i ardhshëm: një provë integrimi dhe një databazë e veçantë për teste.

## Ndihma nga AI (Artificial Intelligence – inteligjencë artificiale)
Përdora Claude Code (AI). Ne javët e mëparshme më ndihmoi me kodin dhe testet, siç shënohet te `java-14.md`.
