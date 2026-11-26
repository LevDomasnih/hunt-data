# Bali: scam check

Run this on a listing before the viewing and before any money moves. Facts and sources live in `pack.yaml` (red_flags, scams, legal_flags), `rules.md` sections 8 and 10, `contract.md` section 1-2 and `market.md`.

## Verdict

Set one verdict per listing from the signals below. The worst signal wins.

- **ok**: no red flags, price within the district range, photos unique, the person can show the right to rent. Humans: go to the viewing; still no money until the written agreement and the document check.
- **caution**: one or more soft flags (price well below range, duplicate under another contact, photos also on Airbnb, documents not seen yet, sublet without owner contact yet). Humans: pay nothing before the viewing and the owner check; ask for documents before signing.
- **danger**: any hard flag (money asked before viewing, crypto/Western Union/USDT, payment to an account whose name matches nobody, photos found in another city or country, refuses both viewing and live video, names do not match). Humans: stop, do not pay, skip the listing. Tell the user why in one line.

Never decide or pay for the user. The agent flags; the user chooses.

## Red flags

- **Booking fee or deposit before viewing** ("pay to secure", "transfer 5M to hold it"): the main fake-listing pattern; real owners let you view or do a live video first.
- **Price far below the district range** (see Verification step 3): stolen photos of a real villa used as bait.
- **Same photos under another contact or price**: either a reposting agent (normal) or a fake; the cheaper real one is leverage.
- **Owner "abroad", "my manager will hand the keys"**: no one on site can be checked; money first, keys never.
- **Payment to a third-party account**, a personal account of a "manager", crypto, USDT, Western Union: crypto is not lawful payment in Indonesia (UU 7/2011 art. 21); account name must match the owner or the PT.
- **Price only in USD/EUR, "pay abroad"**: payments inside Indonesia must be in IDR; offshore payment leaves you no receipt trail.
- **Refuses a live video call or an in-person viewing**: a real manager can walk through with a phone in minutes.
- **Pressure and urgency** ("three people want it, decide in an hour"): real demand exists (good villas go in 1-3 days), but urgency attached to a transfer request is a scam tell.
- **New number or new profile**, no history in groups, no website, only a first name: typical of the bot → "manager" who disappears.
- **Name mismatch**: the name on the chat, the agreement, the KTP, the certificate and the bank account differ.
- **Sublet with "owner doesn't need to know"**: re-renting without consent is prohibited (KUHPerdata art. 1559); you can be evicted.
- **Daily/nightly listing offered "monthly" with photos from Booking/Airbnb**: the owner may cancel for nightly guests; double-booking risk.
- **Foreigner "owner" claiming freehold**: foreigners cannot hold freehold; ask for the lease deed (hak sewa) or Hak Pakai.

## Verification steps

Each step gives one signal.

1. **Duplicates.** Search the same villa across Telegram chats, Facebook groups/Marketplace, WhatsApp communities and portals (by area + bedrooms + distinctive photo details: pool shape, roof, gate). Same villa under several contacts is normal in Bali (one villa, 3 agents, 3 groups). Note the cheapest contact and price as leverage. Same photos with a different address or very different price = caution.
2. **Reverse image search.** Run 2-3 photos (pool, living room, facade) through Google Lens and Yandex Images. Found on Airbnb/Booking = nightly rental risk (ask availability and whether they will cancel for nightly guests); also a way to find the real manager. Found in another area, island or country, or on a stock site = fake, danger.
3. **Price vs district.** Compare with the city pack `price_ref` (`bukit/`, `canggu/`, `ubud/`, `sanur/`) and the table in `market.md`. 10-25% below the lower bound = note it, ask why (sublet, low season, construction nearby). More than 25-30% below the lower bound with no reason = caution; combined with any other flag = danger. Threshold is a heuristic (unverified as a measured norm). Electricity is usually extra, so compare like with like.
4. **Prepayment before viewing.** Did anyone ask for money before the viewing or the written agreement? Yes = danger. Normal flow: viewing (or live video) → agreement with meterai → deposit + first month with a kwitansi.
5. **Owner documents.** Ask for the documents below before signing (not before the viewing, it scares honest owners off). Match names: KTP ↔ certificate or lease deed ↔ agreement ↔ bank account. Any mismatch without a clean explanation (inherited land in a parent's name, company-owned villa with director ID) = caution; refusal to show anything = danger.

## Owner documents

- **Indonesian owner**: photo of the land certificate, SHM (Sertifikat Hak Milik, freehold) or HGB (Hak Guna Bangunan, right to build), and the owner's KTP (Indonesian ID card). The name on the KTP must match the name on the certificate. Land tax bill (PBB) for the plot is a weaker proxy (unverified practice).
- **Leaseholder (foreigner or local holding a long lease)**: the notarial lease deed (akta sewa / hak sewa) page with the parties, the term and the plot, plus passport or KTP. For re-renting to you: the owner's written consent to sublease or a sublet clause in the deed. Your term must end before the deed's end date.
- **Sublet from a current tenant**: master lease, owner's written consent, owner's name and phone, who holds the original deposit (rules.md section 8).
- **Agency or manager**: PT company name on the agreement, NIB (business ID from OSS), BVRMA verification code for managed villas (check on bvrma.org), real website and office. The bank account holder must be the PT, not a staff member's personal account.
- **Bank account name** must match the owner, the leaseholder or the PT in every case.
- Ask for photos with ID numbers, NIK, address and birth date covered; the name and the plot details are enough. The agent never stores ID numbers and never copies them into the CRM; if a photo arrives uncovered, record only "seen, name matches".

## Payment check

Run right before the user pays, even when the verdict is ok.

- Written agreement exists, signed, Rp10,000 meterai, dates and villa match what was viewed.
- Amount in IDR; usually deposit + first month, not the whole term for a monthly deal.
- Recipient: the bank app shows the account holder name before sending; it must be the owner, the leaseholder or the PT.
- Cash: signed kwitansi with date, amount, period and villa; meterai above 5M IDR.
- Sublet: you pay the person whose name is on the master lease, and the deposit holder is written down.
- Not accepted: crypto, USDT, Western Union, "pay abroad", a staff member's personal account.

## What the agent writes in the CRM

- One signal per check: title ≤ 60 chars, detail ≤ 120 chars, in the hunter's language.
- Status: `ok` (checked and fine), `warn` (flag found), `todo` (not checked yet, for example documents requested).
- Examples: `ok` "Photos unique" / "Lens and Yandex: no matches elsewhere"; `warn` "Same villa 3M cheaper" / "Posted by @agent2 in Canggu chat at 22M"; `todo` "Owner documents" / "Asked for SHM and KTP photos".
- Then set the verdict (ok / caution / danger) with a one-line reason.
- Never put KTP/NIK, passport, card or account numbers into signals or summaries; the CRM refuses them. Write "KTP name matches SHM" instead.

## Asking for documents

English:
> hi! we really like the villa and want to move forward. before we sign could you send a photo of the land certificate (SHM or HGB) and the owner's KTP? feel free to cover the numbers, we only need to check the name matches. thank you 🙏

> thanks for the agreement draft! one more thing: since it's a sublease, could you share the owner's consent and the end date of your lease? then we're ready to sign

Bahasa Indonesia:
> Halo Pak, kami suka villanya dan mau lanjut. Sebelum tanda tangan, boleh kirim foto sertifikat tanah (SHM atau HGB) dan KTP pemilik? Nomornya boleh ditutup, kami cuma cek namanya sama. Terima kasih 🙏

> Halo Bu, terima kasih. Karena ini sewa ulang, boleh kirim surat persetujuan dari pemilik dan tanggal akhir kontrak sewanya? Setelah itu kami siap tanda tangan
