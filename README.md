<h1 align="center">Alimran Asgarov</h1>

<p align="center">
  <b>Full-stack developer · Baku, Azerbaijan</b><br>
  I build web products that businesses use every day — QR menus, table ordering and multilingual websites for restaurants.
</p>

<p align="center">
  <a href="https://qr-menu.az"><img src="https://img.shields.io/badge/qr--menu.az-live-c8a24e?style=flat-square" alt="qr-menu.az — live"></a>
  <a href="https://t.me/imrasg"><img src="https://img.shields.io/badge/Telegram-@imrasg-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram @imrasg"></a>
  <a href="https://alimressi.github.io/QR-menu/"><img src="https://img.shields.io/badge/Portfolio-open-24292f?style=flat-square" alt="Portfolio"></a>
</p>

---

## ⭐ QR Menu — [qr-menu.az](https://qr-menu.az)

<table>
<tr>
<td width="56%" valign="top">

A multi-tenant QR menu and table-ordering platform that I built and run. **Six venues in Baku use it every day.**

- **Delivered turnkey:** the menu, its theme in the venue's brand, and printed QR table stands designed to match the venue's style
- Guests scan the table QR, read the menu in **AZ / RU / EN** and order straight from the table
- Staff see new orders within seconds and move them through *new → preparing → ready → paid*; guests can call a waiter
- Every venue has its own admin panel and edits prices itself — the menu updates within a minute
- A super-admin panel onboards new venues
- Security: HMAC-signed sessions, strict tenant isolation, signed per-table QR keys, bcrypt passwords, image uploads checked by magic bytes

**Stack:** TypeScript · Next.js · React · Tailwind · Prisma · PostgreSQL (Neon) · Cloudflare Workers + R2

[**Live demo →**](https://qr-menu.az/lumiere) &nbsp;·&nbsp; [Code →](https://github.com/Alimressi/QR-menu)

</td>
<td width="22%" valign="top"><a href="https://qr-menu.az/lumiere"><img src="assets/qr-lumiere.jpg" alt="QR Menu — Lumière demo venue"></a></td>
<td width="22%" valign="top"><a href="https://qr-menu.az/uzbechka"><img src="assets/qr-uzbechka.jpg" alt="QR Menu — Uzbechka restaurant"></a></td>
</tr>
</table>

## 📊 Masa CRM — guest CRM for restaurants

<a href="https://masa-crm-bay.vercel.app"><img src="assets/masa-crm.jpg" alt="Masa CRM dashboard"></a>

A CRM built around a restaurant's day: guests sorted into segments automatically (VIP, regular, new, at risk, lost), visit history and favourite dishes, a reservations board that refuses double bookings, cashback loyalty with tiers, stock alerts, and staff roles where hosts never see money.

- Every server action checks the role again; every query is scoped to the venue from a signed session
- No double bookings even under concurrent requests: a per-table lock inside a transaction
- Money in integer qəpik, an append-only cashback ledger, and an audit log of every change
- One-click demo as owner, manager or host, with four months of realistic data

**Stack:** TypeScript · Next.js 16 · React 19 · Tailwind · Prisma · PostgreSQL

[**Live demo →**](https://masa-crm-bay.vercel.app) &nbsp;·&nbsp; [Code and screenshots →](https://github.com/Alimressi/masa-crm)

## 🍽 Restaurant websites

Fast multilingual sites (AZ / RU / EN) with no build step — plain HTML, CSS and JavaScript.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://bahce-restoran.pages.dev"><img src="assets/bahce.jpg" alt="Bahçe Restoran website"></a><br>
<b>Bahçe</b> — Turkish restaurant · <a href="https://bahce-restoran.pages.dev">live</a> · <a href="https://github.com/Alimressi/Bahce-Restoran">code</a>
</td>
<td width="50%" valign="top">
<a href="https://veten-restoran.pages.dev"><img src="assets/veten.jpg" alt="Vətən Restoran website"></a><br>
<b>Vətən</b> — traditional Azerbaijani cuisine · <a href="https://veten-restoran.pages.dev">live</a> · <a href="https://github.com/Alimressi/Veten-Restoran">code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://alimressi.github.io/merlot/"><img src="assets/merlot.jpg" alt="Merlot Wine and Dine website"></a><br>
<b>Merlot Wine &amp; Dine</b> — wine restaurant · <a href="https://alimressi.github.io/merlot/">live</a> · <a href="https://github.com/Alimressi/merlot">code</a>
</td>
<td width="50%" valign="top">
<a href="https://alimressi.github.io/zloy-coffee/"><img src="assets/zloy-coffee.jpg" alt="Zloy Coffee website"></a><br>
<b>Zloy Coffee</b> — coffee shop with its own roastery · <a href="https://alimressi.github.io/zloy-coffee/">live</a> · <a href="https://github.com/Alimressi/zloy-coffee">code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://alimressi.github.io/xanliq/"><img src="assets/xanliq.jpg" alt="Xanlıq restaurant website"></a><br>
<b>Xanlıq</b> — national cuisine in the Old City · <a href="https://alimressi.github.io/xanliq/">live</a> · <a href="https://github.com/Alimressi/xanliq">code</a>
</td>
<td width="50%" valign="top">
<a href="https://alimressi.github.io/genatsvale/"><img src="assets/genatsvale.jpg" alt="Genatsvale restaurant website"></a><br>
<b>Genatsvale</b> — Georgian cuisine · <a href="https://alimressi.github.io/genatsvale/">live</a> · <a href="https://github.com/Alimressi/genatsvale">code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://alimressi.github.io/marani-restaurant/"><img src="assets/marani.jpg" alt="Marani restaurant website"></a><br>
<b>Marani</b> — Georgian cuisine · <a href="https://alimressi.github.io/marani-restaurant/">live</a> · <a href="https://github.com/Alimressi/marani-restaurant">code</a>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

## 💼 What I do for businesses

- **QR menu, turnkey** — a digital menu in AZ / RU / EN with ordering from the table, styled to your brand, plus printed QR table stands designed to match
- **Restaurant websites** — fast, multilingual, with table booking
- **CRM and business systems** — guest base, reservations, loyalty, stock and staff roles, built around how your business works (like Masa CRM)

## 🧰 Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma">
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

## 🚧 What's next

- **Mobile app** — in progress, private for now
- **Masa CRM × QR Menu** — orders from the table flow straight into the guest profile

## 📫 Contact

Telegram **[@imrasg](https://t.me/imrasg)** — open to freelance projects and remote work.
