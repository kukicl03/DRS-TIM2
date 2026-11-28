# Specifikacija: Platforma za razmenu planinarskih staza i uspona

Distribuirani računarski sistemi 2026/2027

> Izvor: `docs/spec.pdf` (7 strana). Ovaj fajl je verna Markdown verzija tog dokumenta. Vrednosti označene sa „npr.“ su primeri iz specifikacije, a ne fiksni zahtevi.

---

## 1. Arhitektura sistema

Platforma simulira osnovne funkcionalnosti platforme za razmenu planinarskih staza i iskustava. Sistem ima **četiri komponente**:

1. Korisnički interfejs (**Client**)
2. Servis za obradu zahteva i podataka (**Engine**)
3. Baza podataka (**Database**)
4. Keš baza podataka (**Redis**)

Pored toga postoji **spoljni javni vremenski API**, koji nije komponenta sistema.

### Dijagram (slika 1 iz PDF-a, kao tekst)

Klijent komunicira samo sa Engine-om; Engine jedini pristupa bazi, Redis-u i vremenskom API-ju. Svaka komponenta radi u zasebnom Docker kontejneru (vremenski API je spoljni javni servis).

```
CLIENT (React ili Angular)
   │  REST API  (zahtevi)
   │  WebSocket (real-time događaji)
   ▼
ENGINE (Python Flask) ── obrada zahteva i događaja
   ├── CRUD ─────────────────► DATABASE (PostgreSQL ili MySQL, trajni podaci, ORM)
   ├── keš ──────────────────► REDIS (in-memory key-value: keš, blokade, crna lista, circuit breaker)
   └── HTTP + circuit breaker ► WEATHER API (javni vremenski servis, prognoza za najvišu tačku staze)
```

| Veza | Protokol / namena |
|---|---|
| Client ↔ Engine | REST API + WebSocket |
| Engine ↔ Database | CRUD (preko ORM-a) |
| Engine ↔ Redis | keš i bezbednosni podaci |
| Engine → Weather API | HTTP, zaštićeno circuit breaker-om |

---

## 2. Komponente sistema

### 2.1 Client
- React ili Angular veb aplikacija.
- Sa Engine-om komunicira preko REST API poziva.
- Za real-time funkcionalnosti koristi WebSocket.

### 2.2 Engine
- Python **Flask** aplikacija.
- Opslužuje klijenta i direktno komunicira sa bazom podataka.
- Obrađuje sve REST API zahteve klijenta i emituje real-time događaje.
- Preuzima prognozu sa javnog vremenskog API-ja (vidi [§3.6 Uslovi na vrhu](#36-uslovi-na-vrhu)).

### 2.3 Database
- Centralna komponenta za čuvanje svih podataka.
- Obavezno relaciona (SQL) baza, npr. PostgreSQL ili MySQL.

### 2.4 Keš baza podataka (Redis)
- Redis (Remote Dictionary Server), in-memory key-value baza.
- Čuva često korišćene podatke u RAM-u radi brzog pristupa.
- Koristi se i za praćenje neuspešnih prijava (vidi [§3.1](#31-autentifikacija)).

---

## 3. Specifikacija zadatka

### 3.1 Autentifikacija

Prijava unosom kredencijala:
- Email
- Lozinka

Zahtevi:
- Autentifikacija zasnovana na **JWT** (JSON Web Token).
- U Redis-u pratiti **neuspešne pokušaje prijave** (pogrešan imejl ili lozinka).
- Posle **3 neuspešna pokušaja** privremeno blokirati pristup, npr. na **15 minuta** (ključ sa TTL-om u Redis-u).
- **Odjava**: npr. stavljanjem tokena na **crnu listu u Redis-u** do njegovog isteka.

### 3.2 Upravljanje korisnicima

#### Registracija
Novi nalog se kreira registracijom. Polja:
- Ime
- Prezime
- Email
- Datum rođenja
- Pol
- Država
- Ulica
- Broj

#### Uloge
| Uloga | Opis |
|---|---|
| **planinar** (čitalac) | Podrazumevana uloga svakog novog korisnika. |
| **autor** | Može da postavlja nove staze. Dobija se slanjem zahteva administratoru, koji ga odobrava. |
| **administrator** | Upravlja korisnicima i zahtevima za ulogu autora; generiše izveštaje. |

#### Administrator može da:
- izlista sve korisnike platforme;
- briše korisničke naloge;
- odobri ili odbije zahtev za promenu uloge u **autor**:
  - nakon odluke korisniku koji je poslao zahtev stiže **imejl** obaveštenje;
  - ako je zahtev **odbijen**, administrator mora da napiše **razlog odbijanja**;
- vidi zahteve **u realnom vremenu** (WebSocket).

#### Profil
- Korisnik (planinar ili autor) može da izmeni sve podatke svog profila.
- Može da doda **sliku profila**.

### 3.3 Upravljanje planinarskim stazama

Novu stazu može da postavi **samo korisnik sa ulogom autor**. Polja staze:

| Polje | Napomena / primeri |
|---|---|
| Naziv staze | npr. „Stara planina – uspon na Midžor sa Babinog zuba“ |
| Planinski masiv | Stara planina, Kopaonik, Tara, Zlatibor... |
| Tip staze | kružna, jednosmerna, uspon na vrh, grebenska, staza uz reku... |
| Dužina staze | km |
| Ukupan uspon | m |
| Najviša tačka staze | nadmorska visina u m |
| Koordinate najviše tačke | geografska širina i dužina — **obavezna polja** (potrebna za prognozu) |
| Preporučena sezona | |
| Preporučeno doba dana za polazak | |
| Procenjeno trajanje | |
| Težina staze | laka, srednja, zahtevna |
| Preporučena veličina grupe | |
| Potrebna oprema | |
| Opis rute po deonicama | lista koraka |
| Slika staze | |
| Dodatne oznake | markirana staza, izvor vode na stazi, planinarski dom na stazi, pogodno za decu, dozvoljeni kućni ljubimci |

Pravila:
- Stazu može da **izmeni ili obriše isključivo njen autor** (korisnik koji ju je objavio).
- Ostali korisnici mogu da:
  - **ocene** stazu (skala 1–5);
  - dodaju je u **listu omiljenih**;
  - ostave **komentar** (vidi [§3.7](#37-upravljanje-komentarima)).

### 3.4 Dnevnik prelazaka

Uz svaku stazu korisnik (autor ili planinar) može da zabeleži prelazak. Polja:

| Polje | Napomena |
|---|---|
| Datum prelaska | |
| Vreme prelaska | sati i minuti |
| Pređena distanca | km |
| Vremenski uslovi | sunčano, oblačno, kiša, sneg, magla |
| Slika sa staze | opciono |

Pravila:
- Korisnik može da vidi, izmeni i obriše **svoje** zapise.
- Na stranici staze prikazuje se:
  - lista prelazaka te staze;
  - **rekordni (najbrži)** prelazak na njoj.

### 3.5 Omiljene staze i praćenje

- Korisnik može da doda stazu u **listu omiljenih**.
- Korisnik može da **prati** stazu. Svaki pratilac dobija obaveštenje **u realnom vremenu (WebSocket)** kada neko zabeleži novi prelazak te staze.

### 3.6 Uslovi na vrhu

Na stranici svake staze prikazuju se vremenski uslovi za **najvišu tačku staze**:
- trenutna temperatura;
- vetar;
- padavine;
- vidljivost;
- prognoza za **naredna 3 dana**.

Podaci se preuzimaju sa javnog vremenskog API-ja (npr. **Open-Meteo**) na osnovu koordinata najviše tačke koje autor unosi. **API poziva isključivo Engine, nikada klijent.**

#### 3.6.1 Keširanje prognoze
- Prognoza se kešira u Redis-u, npr. **TTL 30 minuta**.
- **Ključ** = koordinate **zaokružene na dve decimale** → staze sa istim vrhom dele jedan keš zapis.
- Čuva se i **rezervna kopija** sa dužim TTL-om (npr. **6 sati**), koja se koristi kada API nije dostupan.

#### 3.6.2 Circuit breaker
Poziv ka vremenskom API-ju mora da ima **timeout** i da bude zaštićen circuit breaker-om sa tri stanja:

| Stanje | Ponašanje |
|---|---|
| **zatvoren** (closed) | Pozivi idu ka API-ju; uzastopne greške i timeout-i se broje. |
| **otvoren** (open) | Nakon praga grešaka (npr. **5**) pozivi ka API-ju se obustavljaju na kratko (npr. **60 s**). Engine odmah vraća rezervnu kopiju iz keša **uz oznaku da podaci možda nisu aktuelni**, ili poruku da prognoza trenutno nije dostupna ako kopije nema. |
| **poluotvoren** (half-open) | Nakon pauze propušta se **jedan probni poziv**; ako uspe → zatvoren, ako ne uspe → ponovo otvoren. |

- Stanje breaker-a čuva se **u Redis-u (ključ sa TTL-om)** da bi bilo zajedničko za sve worker procese.
- Nedostupnost vremenskog API-ja **ne sme da utiče na ostatak stranice staze**.

#### 3.6.3 Upozorenje o nevremenu
- **Zaseban proces (worker)** periodično (npr. na svakih **30 minuta**) proverava prognozu za najviše tačke staza koje imaju **bar jednog pratioca**.
- Ako se za **naredna 24 sata** najavi nevreme (npr. grmljavina, vetar iznad zadatog praga, obilne padavine), svi pratioci te staze dobijaju **upozorenje u realnom vremenu (WebSocket)** sa:
  - nazivom staze;
  - vrstom najavljenog nevremena.
- **Pragovi** (npr. vetar iznad 60 km/h) zadaju se **u konfiguraciji** i isti su za sve staze.
- Upozorenje se **čuva i u bazi** i prikazuje u **listi obaveštenja**, da bi ga pratilac koji nije bio prijavljen video pri sledećem ulasku.
- Ako API nije dostupan, provera **preskače taj ciklus**.
- **Deduplikacija**: za istu stazu i isti događaj upozorenje se šalje **samo jednom** (ključ sa TTL-om u Redis-u).
- Provera koristi **isti keš i isti circuit breaker** kao prikaz prognoze.
- Ovaj odeljak se boduje u okviru stavki o kešu i procesima.

### 3.7 Upravljanje komentarima

Korisnik (autor ili planinar) može da ostavi komentar na stazu. Polja:
- Naslov
- Tekst
- Slika sa staze (opciono)

Kada se ostavi komentar, **autoru staze stiže imejl** sa:
- ko je ostavio komentar;
- na koju stazu;
- tekstom komentara.

### 3.8 Pregled profila autora

Drugi korisnici mogu da otvore stranicu sa informacijama o autoru staze. Prikazuje se:
- osnovni podaci o autoru;
- datum pridruživanja platformi;
- ukupan broj njegovih staza;
- prosečna ocena;
- **najviši osvojeni vrh** = najveća nadmorska visina među stazama koje je **zabeležio u dnevniku prelazaka**;
- lista svih staza koje je objavio.

### 3.9 Generisanje izveštaja (administrator)

Administrator vidi:
- ukupan broj korisnika (autora i planinara);
- ukupan broj staza.

Može da generiše **PDF izveštaj** koji sadrži:
- **top 5 autora** po prosečnoj oceni;
- **najposećeniji planinski masiv** (masiv sa najviše zabeleženih prelazaka);
- **ukupan broj zabeleženih prelazaka**.

### 3.10 Upotreba Redis-a

Pored praćenja neuspešnih prijava (i crne liste tokena), Redis se koristi za:
- keširanje liste **najpopularnijih staza** (npr. po oceni ili broju omiljenih);
- keširanje **top liste autora**;
- keširanje **vremenske prognoze**, čuvanje **stanja circuit breaker-a** i sprečavanje **duplih upozorenja** o nevremenu;
- **invalidaciju keša** pri promeni podataka (nova ocena, nova staza, brisanje).

Pravila:
- **Obavezno definisati TTL i strategiju invalidacije** keša.
- Keš prognoze se **ne invalidira ručno**, već ističe po TTL-u — **izuzetak**: izmena koordinata vrha staze.

### 3.11 Upotreba procesa

Obavezno je na smislenim mestima koristiti **zasebne procese** (multiprocessing ili worker), npr.:
- generisanje PDF izveštaja;
- slanje imejl obaveštenja (da ne blokira HTTP zahtev);
- periodična provera prognoze i slanje upozorenja o nevremenu pratiocima.

---

## 4. Deployment (opciono)

Aplikacija se može javno pustiti u rad na besplatnim servisima. Predlog:

| Komponenta | Besplatna opcija |
|---|---|
| Client | Vercel, Netlify ili Cloudflare Pages |
| Engine (Flask + WebSocket) | Render (free web service) |
| Baza | Neon ili Supabase (PostgreSQL) |
| Redis | Upstash ili Redis Cloud (free tier) |
| Imejl | Brevo, Mailtrap ili Gmail SMTP sa app password-om |
| Slike | Cloudinary (free tier) |
| Vremenska prognoza | Open-Meteo (bez API ključa) ili OpenWeatherMap (free tier) |

Napomene:
- Besplatni Render servisi obično nemaju trajni disk → slike ne čuvati lokalno, već na Cloudinary-ju ili u bazi.
- Besplatni backend „zaspi“ posle neaktivnosti → prvi zahtev traje duže.
- Konfiguraciju (ključevi, URL-ovi, JWT secret) držati u **environment promenljivama**, ne u kodu.
- **CORS** podesiti tako da dozvoljava samo URL klijenta.
- Za WebSocket u produkciji koristiti odgovarajući server (npr. gunicorn sa eventlet/gevent workerom).
- Uslovi besplatnih planova se menjaju — proveriti aktuelna ograničenja pre izbora.

---

## 5. Napomene (obavezni tehnički zahtevi)

- Validacija **i na klijentu i na serveru**.
- Lozinke se čuvaju **hešovane**, nikako u čitljivom obliku.
- Relaciona SQL baza (PostgreSQL ili MySQL) — **SQLite je zabranjen**.
- Istražiti organizaciju projekta (struktura foldera) i u React/Angular-u i u Flask-u.
- Ako se koristi React → koristiti **Vite**.
- Za bazu koristiti **ORM** (npr. SQLAlchemy).
- Koristiti **virtuelno okruženje** (venv, pipenv...).
- Na odbranu doći sa **pripremljenim test podacima**.

---

## 6. Način ocenjivanja

| Stavka | Poeni |
|---|---|
| Aplikacija je funkcionalna i postoji Flask aplikacija + baza podataka | 51 |
| Zaseban UI projekat (React, Angular...) koji komunicira sa Engine-om | 10 |
| Implementacija keš baze podataka | 14 |
| Korišćenje procesa prilikom implementacije | 5 |
| Dokerizacija aplikacije (moraju **sve** komponente) | 10 |
| Pokretanje na više računara | 5 |
| Prisustvo na vežbama | do 5 |

**Broj osvojenih poena se množi sa 0.9.**
