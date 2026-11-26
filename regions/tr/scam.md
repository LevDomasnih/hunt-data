# Turkey: scam check

Run this on a listing before the viewing and before any money moves. Facts and sources live in `pack.yaml` (red_flags, scams, legal_flags), `rules.md` sections 8 to 10, `contract.md` section A and `market.md`.

## Verdict

One verdict per listing, the worst signal wins.

- **ok**: no red flags, price within the area range, photos unique, owner ready to show tapu and ID, 101 days or more (or a permit number). Humans: go to the viewing; money only after the lease is signed.
- **caution**: a soft flag (price 20-30% below the area, agent who says he is the owner, tapu not seen yet, rent in foreign currency for Turkish residents, formerly closed mahalle and someone needs an ikamet). Humans: no payment before the owner check.
- **danger**: a hard flag (kapora before viewing, IBAN in another name, owner abroad with a courier for keys, photos found elsewhere, refuses viewing and live video, undated eviction undertaking). Humans: stop, skip the listing, one line why.

Never decide or pay for the user. The agent flags; the user chooses.

## Red flags

- **Kapora, ön ödeme or rezervasyon before viewing**: the main scam; the police cyber unit Siberay published a warning on 13.07.2026.
- **Price well under the area** ("acil", "taşınıyoruz"), posted yesterday, one blurry photo.
- **Same photos under another agent, city or price.** In a 2026 case in Avcılar a real building was used for a fake ad.
- **Owner abroad or out of town**, keys through a courier, lots of "other people waiting".
- **IBAN or name mismatch**: tapu, ID, lease and account must carry one name.
- **Hijacked office account**: scammers phish agents and post from their profiles (2026 press). Call the office on the number from its own site.
- **Payment link in a chat** ("Param Güvende", "güvenli ödeme"): fake portals are common. Type the address yourself.
- **Cash only**: illegal for rent and gives you no proof.
- **No tapu, "it is in my father's name"**, no power of attorney.
- **Tenant subletting** without the owner's written consent (TBK 322).
- **Under 101 days without a permit number** (Law 7464): the flat is not legal for a short stay.
- **"İkamet olur, sorun değil"** in a formerly closed mahalle: nobody can promise a permit (rules.md 4.3).
- **Tahliye taahhütnamesi** with a blank date.
- **Villas in June to August** in Antalya, Kemer, Kaş at half price.

## Verification steps

Each step gives one signal.

1. **Duplicates.** Search the same photos, floor plan and building on sahibinden, hepsiemlak and emlakjet (search by site name, mahalle, m2, floor). The same flat under several offices is normal, keep the cheapest and the owner's own ad. Same photos, another address = danger.
2. **Reverse image search.** 2-3 photos in Yandex Images and Google Lens. Found on Airbnb or a developer's render = ask; found in another city = danger.
3. **Listing and authorisation.** The ad number, the office licence number and the EİDS mark; compare the office phone with its own site.
4. **Price vs area.** Compare with `districts.yaml` price, the city pack `price_ref` and the area table in `market.md`. 20-30% below without a reason (ground floor, old building, no furniture, far from the sea) = caution, more than 30% or with any other flag = danger. Foreign-currency ads: convert at the day rate (50.3 TRY per USD on 18.11.2026).
5. **Prepayment.** Any money before the viewing = danger. The normal order: viewing, tapu and ID, lease signed, then first month, deposit and fee by bank with receipts.
6. **Owner documents.** Names match across tapu, ID, lease, IBAN. Several owners: all sign or a power of attorney. Refusal without a reason = danger.
7. **Permit check.** Under 101 days: permit number of the flat (izin belgesi no). Someone needs an ikamet: mahalle status before signing.

## Owner documents

- **Tapu** (title deed): mavi (blue) tapu means a flat in a finished building, a share of a parcel (arsa payı / hisseli) needs questions. The owner can share an e-Devlet "tapu bilgileri" printout with the same data.
- **Owner's ID** (kimlik or passport): only to compare the name. Ask to cover the numbers.
- **DASK policy**: owner's name, flat address, valid date.
- **Agent**: office name and licence (Taşınmaz Ticareti Yetki Belgesi), authorisation contract for this flat.
- **Power of attorney** (vekaletname) for anyone who signs instead of the owner: notarized, with the right to let and collect.
- The agent never stores ID, tapu or passport numbers and never copies them into the CRM; record "seen, name matches".

## Payment check

Right before paying, even when the verdict is ok.

- Lease signed, dates and flat number match, deposit at most three months, return rule written.
- IBAN in the owner's name, note "kira {ay}", receipts saved.
- Agent fee at most one month + VAT, paid to the office against an invoice.
- Keys, delivery protocol and readings the same day.

## What the agent writes in the CRM

- One signal per check: title up to 60 characters, detail up to 120, in the hunter's language.
- `ok` «Фото уникальные» / «Lens и Яндекс: совпадений нет»; `warn` «Та же квартира на 5 тыс. дешевле» / «emlakjet, другой офис, тот же этаж»; `todo` «Тапу» / «Попросили тапу и имя владельца».
- Then the verdict (ok / caution / danger) and one line of reason.
- Never ID, passport, card or account numbers; the CRM refuses them.

## Asking for documents

Turkish:
> Merhaba, daireyi çok beğendik. İmzadan önce tapunun ve kimliğin fotoğrafını görebilir miyiz? Kimlik numarasını kapatabilirsiniz, sadece ismi karşılaştıracağız

> Teşekkürler! Sözleşmeyi siz mi imzalayacaksınız, yoksa vekil mi? Ödemeyi imzadan sonra sizin adınıza kayıtlı IBAN'a yapacağız

English:
> We really like the flat. Before signing, could you send a photo of the tapu and the ID with the numbers covered? We only compare the name

> Will you sign yourself or through a representative? We transfer after signing, to the IBAN in the owner's name

Russian:
> Квартира нам очень понравилась. Перед подписанием пришлёте, пожалуйста, фото тапу и удостоверения? Номера можно закрыть, нам важно сверить имя

> Подскажите, подписываете сами или через представителя? Оплатим после подписания на IBAN владельца
