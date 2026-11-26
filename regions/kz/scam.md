# Kazakhstan: scam check

Run this on a listing before the viewing and before any money moves. Facts and sources live in `pack.yaml` (red_flags, scams, legal_flags), `rules.md` sections 8 and 10, `contract.md` section A and `market.md`.

## Verdict

Set one verdict per listing from the signals below. The worst signal wins.

- **ok**: no red flags, price within the district range, photos unique, the owner can show the справка and ID. Humans: go to the viewing; money (and the agent fee) only after the contract is signed and keys are handed over.
- **caution**: one or more soft flags (price 20-30% below the median, duplicate under another contact or price, listed as "хозяин" but looks like an agent, справка not seen yet, renting from a tenant). Humans: pay nothing before the viewing and the owner check; ask for the справка before signing.
- **danger**: any hard flag (money for "booking" or for the viewing, owner "abroad" with a courier for keys, Kaspi invoice from an unrelated ИП or a card of "another person", photos found in another city or listing, refuses viewing and live video, name on the справка differs). Humans: stop, do not pay, skip the listing. Tell the user why in one line.

Never decide or pay for the user. The agent flags; the user chooses.

## Red flags

- **Prepayment to book or to view** ("переведите, чтобы забронировать", "оплата за просмотр"): the main rental scam on Krisha, OLX and Telegram (rules.md section 10).
- **Price 20-30%+ below the market**: Krisha and prosecutors name it as the top sign of a fake listing.
- **Same photos under another contact or price**: a reposting agent or a fake; the cheaper real one is leverage.
- **Owner "abroad" or "in another city", keys by courier**: classic remote-owner scam, no viewing, money first.
- **Payment to a third party**: Kaspi invoice from an ИП, "my cousin's card", a different name. Drop accounts are used to launder scam money; pay only to the person in the справка.
- **Refuses a live video call or a viewing**: a real owner can show the flat and the view from the window today.
- **Pressure and urgency** ("others are waiting, transfer now"): scams peak in the August-October high season.
- **New number or new profile**, no other listings, only a first name, WhatsApp only.
- **Name mismatch**: chat name, ID, справка and the receiving account differ.
- **"Собственник", but the справка names someone else**: agent posing as owner (агент-собственник); then the fee appears at signing.
- **"Договор не нужен"**: written form is mandatory for housing (Civil Code art 601.2); no contract means no deposit protection and no registration.
- **"Регистрацию не дам"**: foreigners staying 30+ days must be registered with the host's confirmation; refusal blocks the stay.
- **Fee 100% + deposit + 2 months upfront**: front-loaded costs beyond the market norm.
- **Daily-rental ad offered "for a month"**: daily rentals carry most fake listings (OLX and prosecutors blocked hundreds in 2025-2026).

## Verification steps

Each step gives one signal.

1. **Duplicates.** Search the same flat on Krisha, OLX and Telegram chats (by ЖК name, floor, layout, distinctive photo details: kitchen, view, bathroom tiles). Same flat under several agents is common. Note the cheapest contact and price as leverage; a "хозяин" listing of the same flat is the best lead. Same photos with another address or ЖК = caution or danger.
2. **Reverse image search.** Run 2-3 photos through Yandex Images (best for KZ/RU listings) and Google Lens. Found on daily-rental pages = the flat may be rented by the night; ask. Found in another city, another ЖК or an old listing years ago = fake, danger.
3. **Price vs district.** Compare with the city pack `price_ref` (`almaty/`, `astana/`) and Krisha medians in `market.md`. 10-20% below = ask why (first/last floor, old stock, needs repair). 20-30% below with no reason = caution; more than 30% below, or 20%+ with any other flag = danger. Compare the same room count and building type; OLX prices skew lower than Krisha.
4. **Prepayment before viewing.** Did anyone ask for money before the viewing or the signed contract? Yes = danger. Normal flow: viewing → справка and ID check → contract signed → first month, deposit and agent fee, keys at the same time.
5. **Owner documents.** Ask for the справка and ID before signing. Match names: удостоверение ↔ справка ↔ contract ↔ Kaspi or bank recipient. Several owners: all sign or give a power of attorney. An agent signs only with a notarized power of attorney. Mismatch without a clean explanation = caution; refusal = danger.

## Owner documents

- **Справка о зарегистрированных правах (обременениях) на недвижимое имущество** (Form 2): the owner orders it on egov.kz or eGov Mobile (free, minutes) or at a ЦОН and sends it. Ask for a fresh one (issued in the last few days). It shows the owner(s) and encumbrances: mortgage (залог) or arrest (арест). An arrest is a stop; a disclosed bank mortgage is acceptable. A third party can request it only with the owner's one-time code. Kaspi Gov Services certificate on property ownership is an alternative.
- **Owner's удостоверение личности** (ID card): the name must match the справка and the person signing.
- **Agent or relative signing**: notarized power of attorney (доверенность) from the owner, plus the owner's справка. Agree the agent fee in writing before the viewing.
- **Krisha mark**: check "хозяин" / "специалист" on the listing; "хозяин" is self-declared, so verify against the справка.
- **Renting from a tenant**: master lease, its end date, the owner's written consent to sublet (Civil Code art 551).
- **Payment**: only after signing, to the owner's own Kaspi or bank account (name matches the справка), with a receipt or a line in the contract.
- Ask for photos with the IIN, ID number and birth date covered; the name and the address are enough. The agent never stores ID or IIN numbers and never copies them into the CRM; if a photo arrives uncovered, record only "seen, name matches".

## Payment check

Run right before the user pays, even when the verdict is ok.

- Written contract signed (paper or ЭЦП), flat number and dates match what was viewed, deposit return deadline in days.
- Owner agreed in writing to confirm the foreigner's registration (by day 30 after entry).
- Recipient: Kaspi shows the recipient's name before sending; it must match the справка. Never an ИП invoice or "a relative's card".
- Agent fee: only after signing and keys, amount agreed in writing before the viewing.
- Cash: receipt with date, amount, period and flat, or a payment line in the contract.
- Keep the listing, the chat, voice messages and the transfer receipts.

## What the agent writes in the CRM

- One signal per check: title ≤ 60 chars, detail ≤ 120 chars, in the hunter's language.
- Status: `ok` (checked and fine), `warn` (flag found), `todo` (not checked yet, for example справка requested).
- Examples: `ok` «Фото уникальные» / «Яндекс и Lens: совпадений нет»; `warn` «Та же квартира на 40k дешевле» / «Krisha, хозяин, ЖК тот же, 5 этаж»; `todo` «Справка о правах» / «Попросили свежую справку с eGov и удостоверение».
- Then set the verdict (ok / caution / danger) with a one-line reason.
- Never put ID, IIN, passport, card or account numbers into signals or summaries; the CRM refuses them. Write «имя в справке совпадает» instead.

## Asking for documents

Russian:
> Здравствуйте! Квартира нам понравилась, хотим двигаться дальше. Перед подписанием пришлёте, пожалуйста, свежую справку о зарегистрированных правах с eGov и фото удостоверения? ИИН и номер можно закрыть, нам важно только сверить имя

> Спасибо! Подскажите, договор будете подписывать вы сами или по доверенности? Если по доверенности, пришлите её фото, пожалуйста. Оплату переводим после подписания на счёт собственника
