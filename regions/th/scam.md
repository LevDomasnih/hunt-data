# Thailand: scam check

Run this on a listing before the viewing and before any money moves. Facts and sources live in `pack.yaml` (red_flags, scams, legal_flags), `rules.md` sections 8 and 10, `contract.md` section A and `market.md`.

## Verdict

Set one verdict per listing from the signals below. The worst signal wins.

- **ok**: no red flags, price within the district range, photos unique, the owner or a POA holder can show the title deed and ID. Humans: go to the viewing; a booking fee only after the viewing, with a receipt naming the unit.
- **caution**: one or more soft flags (price well below the district range, duplicate under another contact or price, photos also on Airbnb, documents not seen yet, sublet, agent asks the tenant for commission). Humans: pay nothing before the viewing and the owner check; confirm the owner with the juristic office before the booking fee.
- **danger**: any hard flag (booking fee or deposit before viewing or a live video, payment to a third person's account, crypto/USDT, photos found in another city or country, refuses viewing and video, names do not match the title deed, daily rental in a condo dressed as a lease). Humans: stop, do not pay, skip the listing. Tell the user why in one line.

Never decide or pay for the user. The agent flags; the user chooses.

## Red flags

- **Booking fee or deposit before viewing or video call**: classic fake-listing scam. A booking fee itself is normal in Thailand (5,000-20,000 THB or one month), but only after the viewing and with a receipt.
- **Rent far below the district median, hotel-like photos**: bait listing with reused photos.
- **Same photos under another contact or price**: a co-broking agent (normal, keys often sit at the juristic office) or a fake; the cheaper real one is leverage.
- **Owner "abroad", "pay my friend"**: no one can be checked; the title deed name will not match the account.
- **Payment to a third person's account, crypto, USDT, Western Union**: pay only to the owner named on the title deed or to a company with a POA.
- **Refuses a live video walkthrough or viewing**: real agents send videos and book slots the same day.
- **Pressure and urgency** tied to a transfer ("another client pays today"): stop until the viewing.
- **New LINE/Telegram/FB account**, no website, impostor of a known agent: contact agents through the number on their own website.
- **Name mismatch**: lessor in the chat, ID, title deed and bank account differ.
- **Owner refuses to show the title deed, ID or to file TM30**: risk of a fake owner or an illegal sublet; TM30 is legally the owner's duty.
- **Daily/weekly (รายวัน) or under-30-day "lease" in a condo**: breaches the Hotel Act and condo rules; keycards may be blocked.
- **Foreign "owner" of a house or land**: foreigners cannot own land; expect a registered lease or a Thai company, ask who signs.
- **Agent asks the tenant for commission on a 12-month lease**: not standard; the owner pays.

## Verification steps

Each step gives one signal.

1. **Duplicates.** Search the same unit on DDproperty, Hipflat, Livinginsider, Facebook groups/Marketplace and Telegram chats (by building name, floor, view, layout). Same unit under several agents is normal (co-broking). Note the cheapest contact and price as leverage; the owner's own post is the best lead. Same photos with a different building or a very different price = caution.
2. **Reverse image search.** Run 2-3 photos through Google Lens and Yandex Images. Found on Airbnb/Booking = nightly rental risk (in a condo also a Hotel Act problem); ask whether it is free for your whole term. Found in another city or country, or on a developer brochure = fake, danger.
3. **Price vs district.** Compare with the city pack `price_ref` (`bangkok/`, `phuket/`, `chiang_mai/`, `pattaya/`, `koh_phangan/`) and `market.md`. Check the term: a 12-month price quoted for 1-3 months is a bait (short terms cost more, Phuket high season 1.5-2x). 10-25% below the lower bound = ask why. More than 25-30% below with no reason = caution; combined with any other flag = danger. Threshold is a heuristic (unverified as a measured norm).
4. **Prepayment before viewing.** Did anyone ask for a booking fee or deposit before the viewing or a live video with today's date? Yes = danger. Normal flow: viewing → booking fee with a receipt naming unit, rent, move-in, term and refund condition → lease signing at move-in with deposit + advance.
5. **Owner documents.** Ask for the documents below before the booking fee. Match names: ID or passport ↔ title deed ↔ lease ↔ bank account. For condos, call or visit the juristic office to confirm the owner of the unit and the rules (pets, under-30-day ban). Mismatch without a POA or company documents = caution; refusal = danger.

## Owner documents

- **Condo**: condo title deed อ.ช.2 (หนังสือกรรมสิทธิ์ห้องชุด, sometimes called "condo chanote") with the unit number and owner name. Owner's Thai ID card, or passport for a foreign condo owner (foreigners may own condo units).
- **House or villa**: land title Chanote (โฉนดที่ดิน) or Nor Sor 4 Jor; lesser titles (Nor Sor 3 Gor) are weaker evidence (unverified for rentals). House registration book (ทะเบียนบ้าน, Tabien Baan) shows the house and residents, useful for TM30. Owner's Thai ID card. A foreign lessor holds a registered lease or a Thai company: ask for the lease registered at the Land Office or the company affidavit (หนังสือรับรองบริษัท) and the director's ID.
- **Juristic office** (condos): confirms who owns the unit, whether the owner is current on common fees and whether the tenant can get keycards.
- **Agent or relative signing**: power of attorney (หนังสือมอบอำนาจ) with the owner's ID copy; pay to the owner's account where possible.
- **Sublet or lease takeover**: master lease covering your whole term, the owner's written consent, owner contact (rules.md section 8).
- **Bank account name** must match the owner, the company or the POA terms.
- Ask for copies with the ID number, address and birth date covered, or the usual Thai practice of a signed ID copy marked "for rental to {name} only". The agent never stores ID or passport numbers and never copies them into the CRM; if a copy arrives uncovered, record only "seen, name matches".

## Payment check

Run right before the user pays, even when the verdict is ok.

- Booking fee: only after the viewing, with a receipt naming the unit, rent, move-in date, term, deposit and refund condition.
- Lease: signed by the owner or the POA holder, unit number and dates match, electricity rate per kWh written.
- Recipient: the bank app or PromptPay shows the account name before sending; it must match the title deed owner or the company.
- Deposit + advance as agreed (usually 2 + 1 months for 12 months); covered businesses max 3 months in total.
- Owner agreed to file TM30 and send the receipt.
- Not accepted: crypto, USDT, Western Union, a "manager's" personal account.

## What the agent writes in the CRM

- One signal per check: title ≤ 60 chars, detail ≤ 120 chars, in the hunter's language.
- Status: `ok` (checked and fine), `warn` (flag found), `todo` (not checked yet, for example title deed requested).
- Examples: `ok` "Juristic confirmed owner" / "Office says unit 1205 owner is the lessor, no pets"; `warn` "Same unit 3k cheaper" / "Hipflat, other agent, 18k vs 21k"; `todo` "Title deed and ID" / "Asked agent for อ.ช.2 and owner ID copy".
- Then set the verdict (ok / caution / danger) with a one-line reason.
- Never put Thai ID, passport, card or account numbers into signals or summaries; the CRM refuses them. Write "ID name matches อ.ช.2" instead.

## Asking for documents

English:
> hi! we liked the unit and want to go ahead. before the booking fee could you send a copy of the title deed (อ.ช.2) and the owner's ID? you can cover the numbers, we just check the name. thank you!

> thanks! since you are signing for the owner, could you share the power of attorney and the owner's ID copy? then we can book

Thai:
> สวัสดีครับ ชอบห้องนี้และอยากเช่าครับ ก่อนโอนค่าจอง รบกวนส่งสำเนาหนังสือกรรมสิทธิ์ห้องชุด (อ.ช.2) และบัตรประชาชนเจ้าของได้ไหมครับ ปิดเลขได้ครับ ขอเช็คแค่ชื่อ ขอบคุณครับ

> ขอบคุณค่ะ ถ้าตัวแทนเป็นผู้เซ็นสัญญา รบกวนส่งหนังสือมอบอำนาจและสำเนาบัตรประชาชนเจ้าของด้วยได้ไหมคะ
