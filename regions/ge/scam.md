# Georgia: scam check

Run this on a listing before the viewing and before any money moves. Facts and sources live in `pack.yaml` (red_flags, scams, legal_flags), `rules.md` section 10, `contract.md` section A and `market.md`.

## Verdict

Set one verdict per listing from the signals below. The worst signal wins.

- **ok**: no red flags, price inside the district range, photos unique or explained by several agents, owner ready to give the cadastral code and show an ID. Humans: go to the viewing; money only at signing, with keys.
- **caution**: soft flags (price 20-30% below, the same flat under another agent with another price, extract not seen yet, renting from a tenant, season terms unclear in Batumi, karma or a water heater with an unclear flue). Humans: clear the flag first, pay nothing.
- **danger**: hard flags (money before viewing, owner abroad with a courier for keys, payment to another person or in crypto, photos of another building, name in the extract differs without a power of attorney, seizure in the extract, refuses a viewing and a video call). Humans: stop and skip the listing.

Never decide or pay for the user. The agent flags; the user chooses.

## Red flags

- **Prepayment to book or to view**: the most common rental scam here ([Madloba, updated 2026-11](https://madloba.info/en/blog/real-estate-in-georgia/5-major-traps-when-renting-housing-in-georgia)).
- **Price 30% or more under the median** with designer photos.
- **Same photos, different address or agent**: reposting is normal, different districts are not.
- **Owner abroad**, "the code of the door comes after payment".
- **Payment to a third party**, a card of a "manager", crypto.
- **No cadastral code, no extract, no ID.**
- **Fake agent**: shows the flat, takes the deposit, is not known to the owner. Call the owner before paying.
- **Double renting**: several tenants pay for the same flat, mostly cheap studios in big Batumi towers.
- **"Pawned" flat (გირავდება)**: you lend the owner a large sum and live rent-free. Not a lease; skip.
- **Winter price shown as the yearly price** in Batumi.
- **Paid database, paid viewing.**
- **Pressure**: "three people are coming tonight".
- **"Договор не нужен"**: no proof of the term, the price and the deposit.

## Verification steps

Each step gives one signal.

1. **Duplicates.** Search the same flat on ss.ge, myhome.ge and Telegram by building name, floor, kitchen and view. Note the cheapest agent and, if found, the owner's own ad.
2. **Reverse image search.** 2-3 photos in Yandex Images and Google Lens. Found on Airbnb or Booking = it may go to nightly rent in summer, ask. Found in another city or as a developer render = danger.
3. **Price vs district.** Compare with the city pack `price_ref` and `market.md`. 10-20% below: ask why (karma, ground floor, hill, old stock, winter only). 20-30%: caution. Over 30% or with any other flag: danger.
4. **Prepayment before viewing.** Asked for money before a viewing or a live call? Danger.
5. **Owner documents.** Cadastral code, then the extract from napr.gov.ge (13 GEL, one working day, anyone can order), then the ID. Match names: extract, ID, lease, bank recipient.
6. **Season (Batumi).** Ask in writing: one price for 12 months including summer, no move-out in June. A vague answer = caution.
7. **Gas and heating.** Photo of the boiler or karma and its flue. A heater without a flue in a bathroom or bedroom = caution until fixed, and tell the user why.

## Owner documents

- **Public registry extract (ამონაწერი საჯარო რეესტრიდან)**: owner, address, area, mortgage, seizure, registered leases. Ask for the cadastral code or a fresh PDF, best order it yourself on napr.gov.ge.
- **Owner's ID card or passport**: the name must match the extract.
- **Power of attorney** (notarised) for relatives and agents; for management companies, the contract with the owner.
- **Utility customer numbers**: the bank app shows the subscriber's name and balance. A matching name is a good extra signal.
- **Renting from a tenant**: master lease, its end date, the owner's written consent (Civil Code art 549).
- Ask for photos with the personal number and document number covered. The agent never stores ID numbers and never copies them into the CRM; if a photo arrives uncovered, record only "seen, name matches".

## Payment check

Run right before the user pays, even when the verdict is ok.

- Lease signed, address and cadastral code match, dates, price for all months, deposit return days.
- The recipient's name in the bank app matches the extract. Cash only with a signed receipt (date, amount, period, flat).
- Keys in hand, heating and hot water checked on the spot, meter photos taken.
- Agent fee: agreed in writing, after the keys.

## What the agent writes in the CRM

- One signal per check: title ≤ 60 chars, detail ≤ 120 chars, in the hunter's language.
- Status: `ok`, `warn`, `todo`.
- Examples: `ok` «Фото встречаются только у агентов» / «ss.ge и Telegram, один адрес, цена 700-750»; `warn` «Похоже, цена только до мая» / «Батуми, агент не ответил про лето»; `todo` «Выписка NAPR» / «Попросили кадастровый код».
- Then set the verdict with a one-line reason.
- Never put ID, passport, card or account numbers into signals or summaries. Write «имя в выписке совпадает» instead.

## Asking for documents

Russian:
> Здравствуйте! Квартира понравилась, хотим двигаться дальше. Пришлёте, пожалуйста, кадастровый код? Закажем свежую выписку, чтобы спокойно подписать

> Спасибо! Подскажите, договор подписываете вы сами или по доверенности? Оплату сделаем после подписания на счёт собственника

English:
> Hi! We really like the flat and want to move on. Could you send the cadastral code? We'd like to order a fresh extract before signing

Georgian:
> გამარჯობა! ბინა ძალიან მოგვეწონა. შეგიძლიათ გამოგვიგზავნოთ საკადასტრო კოდი? ხელმოწერამდე ამონაწერს გადავამოწმებთ
