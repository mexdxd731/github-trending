# WhatsApp Chat Lock Authentication Bypass (Meta Bug Bounty Report #122212540058251853)

Javna tehnička dokumentacija i arhivski dokaz odgovorno prijavljene i ispravljene bezbednosne ranjivosti u aplikaciji **WhatsApp** (Android i Windows Desktop klijenti), identifikovane u okviru zvaničnog **Meta Whitehat / Bug Bounty** programa.

| Polje | Podatak iz zvanične Meta arhive |
| :--- | :--- |
| **Istraživač** | **Dušan Balešević** (Meta Whitehat nalog: `Mark House`) |
| **Referentni broj prijave** | `122212540058251853` |
| **Naziv prijave** | `WhatsApp Chat Lock Bypass via Share Function (No Authentication Required)` |
| **Datum prijave i inicijalne trijaže** | `07. avgust 2025.` (`11:30` prijava -> `20:55` potvrđena evaluacija Meta Security tima) |
| **Testirane platforme i verzije** | WhatsApp Android (stabilna verzija, avgust 2025, Android 15 / Samsung Galaxy A54) i WhatsApp Desktop (Windows 11, stabilna verzija, avgust 2025) |
| **Klasifikacija propusta** | Cross-Platform Authentication & Authorization Bypass (`CWE-287`, `CWE-863`) |
| **Status ranjivosti** | Ispravljeno od strane kompanije Meta (Patched) / Dodeljena nagrada (`Bonus Offset -$200` u Meta Researcher izvozu) |

---

## 1. Tehnički Opis Ranjivosti (SR)

Funkcija **Chat Lock** u aplikaciji WhatsApp namenjena je zaštiti osetljivih razgovora pomoću biometrije (otisak prsta) ili PIN koda. Kada je razgovor zaključan:
- sakriven je iz glavne liste razgovora,
- ne pojavljuje se u standardnoj pretrazi kontakata i poruka bez prethodne autentifikacije,
- nije moguće otvoriti razgovor niti poslati poruku zaključanom kontaktu bez unosa PIN-a ili biometrijske potvrde.

### Uzrok propusta
Analizom internog toka za prosleđivanje i deljenje medija (**Share / Forward** funkcija) utvrđeno je da komponenta za izbor primaoca (**Recipient Picker**) na Androidu i na povezanom Windows 11 Desktop klijentu nije primenjivala `Chat Lock` bezbednosnu barijeru:
1. Pretragom imena zaključanog kontakta unutar prozora za prosleđivanje medija, sakriveni kontakt se pojavljivao u čistom tekstu (enumeracija zaključanih kontakata bez autentifikacije).
2. Izborom tog kontakta i slanjem fotografije ili fajla, poruka se uspešno isporučivala direktno u zaključani razgovor **bez ikakvog zahteva za PIN ili otisak prsta**.
3. Propust je bio reproduktibilan na više platformi istovremeno (**Android 15** mobilni klijent i **Windows 11 WhatsApp Desktop** klijent).

---

## 2. Technical Summary & Reproduction Steps (EN)

When a WhatsApp thread is protected via **Chat Lock** (secured by PIN or biometric fingerprint), the thread is hidden from main conversation views and blocked from unauthenticated search or messaging. However, the internal **Forward / Share** recipient picker failed to enforce the `Chat Lock` authorization gate across both Android and Windows Desktop builds.

### Reproduction Flow (Android 15 - Samsung Galaxy A54, August 2025 Stable Build)
1. Enable **Chat Lock** (PIN or fingerprint) on any target WhatsApp conversation.
2. Verify that searching or opening the conversation from the main screen requires biometric/PIN authentication.
3. Open any unlocked conversation containing an image or document and tap **Forward** (or **Share**).
4. Query the name of the locked contact inside the Forward recipient search field.
5. **Observed flaw:** The locked contact is exposed in the search list and accepts media delivery immediately **without prompting for PIN or biometric verification**.

### Reproduction Flow (WhatsApp Desktop - Windows 11, August 2025 Stable Build)
1. Open the linked WhatsApp Desktop client on Windows 11.
2. Select any media item in an unlocked thread and click **Forward**.
3. Search for the locked contact in the recipient selector.
4. **Observed flaw:** Even though Desktop lacked local biometric unlock parity for hidden chats, the locked contact remained visible, selectable, and writable without authentication.

---

## 3. Arhivski Dokaz (Meta Researcher Data Export)

Kompletan originalni HTML izvoz iz Meta Bug Bounty sistema nalazi se u ovom repozitorijumu:
- [`evidence/meta_bug_bounty_report_122212540058251853.html`](evidence/meta_bug_bounty_report_122212540058251853.html)
- [`advisory/ADVISORY-122212540058251853.json`](advisory/ADVISORY-122212540058251853.json)

> Napomena o nalogu i objavi: Originalni Meta izvoz generisan je `24. avgusta 2025.` pre gašenja starog Facebook naloga (`Mark House`), sa zabeleženim referentnim brojem prijave `122212540058251853`, hronologijom odgovora Meta Security tima i evidentiranim `Bonus Offset -$200` zapisom u sekciji Bug Bounty programa. Dokument se objavljuje u edukativne i portfolio svrhe nakon što je propust u potpunosti otklonjen u novijim verzijama aplikacije WhatsApp.

## Autor
**Dušan Balešević** (Security & Developer Handle: `Mark House` / `@MrHouse111`)
- Inženjerski i R&D portfolio: https://dusan-balesevic.vercel.app