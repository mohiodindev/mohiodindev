<img src="images/hero.svg" width="100%" alt="Ghulam Mohiodin. I build payments that add up, AI that shows its source, mobile and web apps, and products from start to finish.">

I am a full-stack engineer. I take a product from the first screen to the server it runs on: the web and mobile apps, the API and database, the payments and the AI. I started with the MERN stack more than four years ago and now also work in Python, React Native and Rust.

<p>
<a href="https://www.upwork.com/freelancers/~01327e1dc1437b0ebc"><img src="images/upwork.svg" height="40" alt="Hire me on Upwork"></a>&nbsp;
<a href="https://www.linkedin.com/in/ghulammohiodin/"><img src="images/linkedin.svg" height="40" alt="LinkedIn"></a>
</p>

## Products

<p>
<a href="https://koarge.com"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-koarge-dark.svg"><img src="images/card-koarge-light.svg" width="420" alt="Koarge, live: card checkout inside Framer sites, paid straight to the seller's Stripe account"></picture></a>
<a href="https://citewidget.com"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-citewidget-dark.svg"><img src="images/card-citewidget-light.svg" width="420" alt="CiteWidget, live: AI chat that answers from a company's PDFs and shows the page that proves it"></picture></a>
<a href="https://wearown.com"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-wearown-dark.svg"><img src="images/card-wearown-light.svg" width="420" alt="WearOwn, open to testers: a wardrobe app that makes outfits from the clothes a woman already owns"></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="images/card-dhaaba-dark.svg"><img src="images/card-dhaaba-light.svg" width="420" alt="Mera Dhaaba, private code: diners scan a QR code at the table, order, and follow the order live until it is ready"></picture>
</p>

<details>
<summary><b>How Koarge is built</b></summary>
<br>

I built all five parts: the Framer plugin, the API, the website, the seller dashboard and the admin dashboard.

- **Payments:** Stripe Connect for each seller, with separate test and live modes
- **Safe webhooks:** every Stripe event is recorded, so an event that was already processed is not processed again
- **Refunds:** a full refund or a lost dispute updates the order and stops the buyer's downloads
- **Running the business:** licenses, orders, receipts from the seller's own domain, support tickets and staff roles

`Node.js` `Express` `PostgreSQL` `Drizzle` `Stripe Connect` `Next.js` `React` `Socket.io`

</details>

<details>
<summary><b>How CiteWidget is built</b></summary>
<br>

- **Search:** vector and keyword search together, followed by a reranking step
- **Honest answers:** claims are checked against the source, and it says so when the documents have no answer
- **Difficult files:** it reads tables and scanned pages
- **Quality control:** a test set measures retrieval, citations and refusals
- **Easy to install:** one script tag, or packages for React, Vue and [Laravel](https://github.com/mohiodindev/citewidget-laravel), and a [Google Tag Manager template](https://github.com/mohiodindev/citewidget-gtm-template)

`Python` `FastAPI` `PostgreSQL` `pgvector` `TypeScript` `Hono` `React` `Astro` `Docker`

</details>

<details>
<summary><b>How WearOwn is built</b></summary>
<br>

- **AI features:** virtual try-on and a stylist that answers from her own wardrobe
- **Made for real clothes:** suits stay together, unstitched cloth can be seen as a finished suit, and tailor dates are tracked
- **Private by default:** the app works without an account, and clothes stay on the phone until she signs in

`React Native` `Expo` `Python` `FastAPI` `PostgreSQL` `Amazon S3` `Next.js`

</details>

<details>
<summary><b>How Mera Dhaaba is built</b></summary>
<br>

- **At the table:** each table has its own QR code, which opens the restaurant's menu for that table
- **Live status:** when the kitchen changes an order, the diner's page changes with it
- **For the restaurant:** menu, tables, orders and printed bills in one dashboard

`Node.js` `Express` `MongoDB` `Socket.io` `React` `Firebase`

</details>

## What I build by

> "Simplicity is prerequisite for reliability."<br>
> Edsger W. Dijkstra

Four rules I keep coming back to, each shown by something I built.

<p>
<picture><source media="(prefers-color-scheme: dark)" srcset="images/rule-payment-dark.svg"><img src="images/rule-payment-light.svg" width="420" alt="Count every payment once. In Koarge a card is charged, the order is paid, the receipt is sent, a repeated Stripe event is skipped, and a refund turns the files off"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="images/rule-source-dark.svg"><img src="images/rule-source-light.svg" width="420" alt="Show the source. In CiteWidget the answer points to the highlighted line on page 3 of the PDF"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="images/rule-ask-dark.svg"><img src="images/rule-ask-light.svg" width="420" alt="Ask only when it is needed. In WearOwn adding clothes, looks for today and the diary need no account, and the AI try-on asks her to sign in"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="images/rule-failure-dark.svg"><img src="images/rule-failure-light.svg" width="420" alt="Expect things to fail. In the Email API one provider is failing, so email goes through the next"></picture>
</p>

## Client platforms

- **Coaching and membership**<br>Main developer of the API, two admin portals, the member app and the staff app: programmes, bookings, check-ins, coins with in-app purchases, and business insights.<br>`Node.js` `MongoDB` `React` `React Native` `Socket.io`
- **Taxi dispatch**<br>Payments in a team project: Stripe plans, subscriptions and webhooks for taxi companies.<br>`Node.js` `MongoDB` `Stripe`

## More projects

- [**Email API platform**](https://github.com/mohiodindev/email-api-saas)<br>Sends email through several providers, with quotas, signed webhooks and Stripe billing.<br>`Node.js` `PostgreSQL` `Redis` `BullMQ`
- [**Stripe donation widget**](https://github.com/mohiodindev/stripe-widget)<br>A donation popup for any website that pays each organization directly.<br>`Node.js` `Stripe Connect` `React`
- **Banknote checker** (in development)<br>Guides the user to photograph a Pakistani note, reads its value and serial numbers, and explains how to check it by hand.<br>`Flutter` `Rust`
- **Dubbing worker**<br>Transcribes speech, translates it and speaks it in a cloned voice, on a GPU that runs only when needed.<br>`Python` `Whisper` `Docker`
- **Hook audit** (in development)<br>Checks on the user's own machine that Claude Code hooks are healthy and unchanged.<br>`Rust`
- [**CI/CD pipeline demo**](https://github.com/mohiodindev/github-cicd-demo)<br>Moves code from dev to stage, pre-prod and production, with a path for hotfixes.<br>`GitHub Actions` `Jest`

## Tools

<picture><source media="(prefers-color-scheme: dark)" srcset="images/tools-dark.svg"><img src="images/tools-light.svg" width="470" alt="Node.js, Express, TypeScript, JavaScript, Python, FastAPI, Rust, React and React Native, Next.js, Flutter, Tailwind CSS, Astro, Laravel, PostgreSQL, MongoDB, Redis, Docker, Nginx, AWS, GitHub Actions"></picture>

## Let's build something that lasts

If you have a product to start, or one that has to stop breaking, tell me about it on [Upwork](https://www.upwork.com/freelancers/~01327e1dc1437b0ebc) or [LinkedIn](https://www.linkedin.com/in/ghulammohiodin/).
