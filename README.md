# Mohit Mehta

I'm a frontend engineer. Six years in, mostly React, Next.js and TypeScript.

The work I like is the unglamorous kind — checkout flows, billing screens, dashboards holding more data than fits on a screen, editors that someone non-technical has to use without being scared of. The screens where things actually go wrong.

I'm also happy on the other side of the API. I've written a Python backend, built billing logic in FastAPI and NestJS, and set up the CI, Docker and deploys behind a few products. I'd rather be the frontend person who can go further when it helps than the one who stops at the API boundary.

📫 mohit@himohit.me · [himohit.me](https://himohit.me) · [LinkedIn](https://linkedin.com/in/himohitmehta)

---

## Saroh

[github.com/saroh-labs/saroh.in](https://github.com/saroh-labs/saroh.in) · [saroh.in](https://saroh.in)

A small business selling something online usually ends up with four tools that don't talk to each other — a store, a booking page, a spreadsheet of enquiries, and a website nobody has updated since it launched. Saroh is an attempt to make that one thing. It's source-available, so you can read it, change it, or run it yourself.

A few things in there I'd happily talk about:

**Only the API touches the database.** Every frontend is a thin client that goes through it. That wasn't the original design — database access had quietly spread into five apps over a couple of years, and pulling it back out took seven separate steps that each shipped on their own. One giant branch would have been unreviewable and I'd probably still be merging it.

**You can't get charged twice.** If someone's connection drops during checkout and they hit the button again, the second request returns the first result instead of taking their money again. Stock works the same way — it's held during checkout and either committed or released after, so two people can't buy the last one.

**CI checks more than formatting.** It also looks for circular imports and broken internal links, because those are the failures that stay invisible until someone else is three hours into debugging them.

---

## Before this

**Dattam Labs** · 2025–2026
Lead frontend across a studio's client work. The one I'd point at is a public climate platform where researchers ask questions in plain English and get charts back. I built the chat side of it, including a check on the generated chart definitions — models produce broken output sometimes, and it should degrade quietly rather than take the page down. Also led the frontend rearchitecture there.

**Hivepath** · 2021–2024
Lead frontend on four of their products over three years. Eighteen months of that was the frontend of a multi-channel e-commerce platform — the onboarding, publishing, inventory and billing screens. I also led the rebuild of our first product, moving six apps from Create React App to Next.js App Router without taking anything down.

---

## Tools I reach for

**Frontend** React · Next.js · TypeScript · Tailwind · Radix / shadcn · Material UI · TanStack Query & Table · Zustand · Redux Saga · React Hook Form + Zod · Framer Motion · React Native

**Backend** NestJS · FastAPI · Node · Prisma · SQLAlchemy · PostgreSQL · Redis

**Getting it out the door** GitHub Actions · Docker · AWS · Azure · Vercel

And I care a lot about page speed, keyboard accessibility, design systems that people actually use, and not shipping code I can't explain to someone else.

---

<sub>More at <a href="https://himohit.me">himohit.me</a>.</sub>
