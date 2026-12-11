# mpgs: a test harness for Mastercard Gateway integrations

> **Experimental prototype, not an official Mastercard product and not Mastercard
> documentation.** It runs on the MTF test gateway with TEST merchant profiles only.
>
> - **Its aim:** help merchants integrate with the Mastercard Gateway faster and with
>   fewer errors.
> - **Its source:** publicly available Mastercard Gateway (MPGS) documentation.
> - **Your payment service provider comes first:** always follow your provider's
>   guidance; where it differs from this tool, your provider is right.
> - **Use at your own risk:** this is a prototype, provided as is, with no warranty or
>   support.

**`mpgs` is optimized for coding agents.** It is built to be driven by your coding agent
as much as by you: it helps the agent build your integration with the Mastercard Gateway
and test it against the test gateway. Every command answers in JSON with stable exit
codes, `mpgs help agents` is the agent's own guide, and `mpgs path prompt` gives you the
instruction to paste into it.

`mpgs` helps you, or your coding agent, build an integration with the Mastercard Gateway
and **prove it works** before go-live:

- **Integration paths in your terminal:** one buildable route per use case (for example
  "authorize and capture with 3DS, card in hosted fields"), with the guides and
  API reference behind it. Search them in your own words.
- **A test harness for your own backend:** a path's core scenarios, one for each answer
  your backend must handle (approved, declined, 3DS challenge failed, ...), run
  through your endpoints, then the gateway's record of each
  order is checked against the path.
- **A profile check:** what your merchant profile can do (currencies with a working
  acquirer link, tokenization, 3DS), with the evidence for each finding.

**How it fits together:** you find the path for what you want to build, try it on your
profile, build your integration from it (you or your coding agent: `mpgs` does not write
it), then let `mpgs` check what you built.

## What it covers

Every path below has been run end to end on the test gateway, with its test scenarios.
The documentation pack bundled with this version has **25 use cases and 135 paths**. A
use case is one thing you want to build (take a card payment, save a card and charge it
later, Apple Pay, …); its choices (Purchase or Authorize + Capture, 3DS, a gateway token, …)
make its paths, one per combination. `mpgs path list` shows every use case with its
choices.

| Integration method | Use cases | Paths |
|---|---|---|
| Direct API (your server sends the card or a token) | 11 | 83 |
| Hosted Session (card in the gateway's hosted fields or your mobile app) | 4 | 34 |
| Hosted Checkout (the gateway's payment page) | 3 | 9 |
| Hosted Batch (your server uploads CSV batches, validates MIC, polls status) | 4 | 4 |
| Token management (store a card as a gateway token and manage it, no payment) | 1 | 1 |
| Checks (ask the gateway about your setup, a card or a payment, no payment of their own) | 2 | 4 |

**Direct API**

- **Card number:** on its own, with 3DS, or with 3DS done by another
  provider.
- **Gateway token** or **your own network token** (MDES, VTS, AETS): the same three.
- **Stored cards (an agreement: the payer's first payment, then payments you take on
  your own):** the card stored by you, as a gateway token or as your own network token,
  each without 3DS, with it, or with another provider's; signed up with a payment
  or with no charge (a zero-amount verification); a card stored by another provider;
  recurring Apple Pay and Google Pay.
- **Apple Pay and Google Pay, decrypted on your server:** Apple Pay; Google Pay with the
  device card, the saved card, either, or the saved card with 3DS.
- **Google Pay, decrypted by the gateway:** the device card, Purchase or Authorize +
  Capture. The payer's Google Pay sheet makes the token, so `mpgs path run` needs one
  made for your merchant ID (`--wallet-token`, below).
- **Card present:** a chip card on a POS terminal, and Tap on Phone.
- **Aggregated transit fares:** Mastercard and Amex, Visa, EFTPOS.
- **Authentication only:** 3DS from your server with no payment, the result to pay with
  later, here or through another gateway.
- **Standalone Capture:** capture a payment authorized outside the gateway, by your
  acquirer (with its authorization code) or offline by the card's chip on your terminal.

**Token management** (Direct API, no payment)

- **Token lifecycle management:** create a gateway token, read it back, replace its card,
  find it with a search, and delete it. `mpgs test` reads the token back from the gateway
  after each of your steps that changes it.

**Checks** (Direct API)

- **Check what you can accept:** Payment Options Inquiry for your gateway setup (card
  types, currencies, channels) or for a card (brand, scheme, debit or credit).
  `mpgs test` checks the gateway's answer your backend returns.
- **Check a payment's status:** Retrieve Order for reconciliation, or Retrieve
  Transaction when a payment's response never came.

**Hosted Session** (each as Pay or as Authorize + Capture)

- **Card in hosted fields:** pay; pay and store the card as a gateway token; with
  3DS from your server or with the 3DS JavaScript API; add a card without a
  payment (with or without 3DS), then pay with it; a stored token with a fresh
  security code.
- **Several cards for one purchase:** the payer splits the amount across two cards in
  hosted fields on one page; each card is a session and an order of its own, and if
  the second card is declined the first card's payment is voided. `mpgs test` fills
  each card's session (set `session_id` on each card's Create Session step), the
  scenario's card in the last, and checks every card's order.
- **Stored cards (an agreement):** as a gateway token, without 3DS, with it, or
  with the 3DS JavaScript API.
- **Your mobile app (the Mobile SDK):** pay, pay and store the card, add a card without
  a payment, stored cards.
- **Click to Pay** on your payment page, with or without 3DS (the 3DS JavaScript API).

**Hosted Checkout**

The gateway's payment page as a redirect, embedded in yours, or as a payment link, each
as Pay or as Authorize + Capture;
verify the card on the page, then charge it from your server; sign up on the page, then
charge the stored card on your own.

**Hosted Batch**

CSV file-based batches from your server (`PUT` CSV, `POST .../validate` SHA-1 MIC, `GET
.../status`, `GET .../response`): bulk Pay; merchant-initiated billing on stored cards
(each payer signs up once over the Direct API, then each billing run authorizes in one
batch and captures in a second); Authorize at checkout over the Direct API, then Capture
in a daily batch; and bulk Create tokens (`TOKENIZE`).

**Add-ons** (on the paths they apply to, each run on the test gateway on some of them;
`mpgs path get <id>` lists a path's add-ons): statement
descriptor, sub-merchant details (payment facilitators), airline data, cruise data,
account funding, Payment Options Inquiry, the order's status after the payment (Retrieve Order), industry-practice charges you take after the
payment, estimated authorization, deferred authorization, phone and mail orders, a
surcharge you calculate, Level 2 and 3 data, Visa marketplace (retailer location),
high-risk securities and cryptocurrency, customer internet data, on card present tip,
cashback and cash advance, and on the payment page 3DS control, line items, redirect and retry settings, and Click to Pay as a separate option.

**Not covered:** Apple Pay where the gateway decrypts the token (no test token works on
the test gateway), Google Pay where the gateway decrypts a saved card's token or a
recurring payment's, and dynamic currency conversion.

## What you need

- macOS, Linux or Windows (tested on Windows 11 in PowerShell, except the scenarios that
  drive a browser)
- [uv](https://docs.astral.sh/uv/) or [pipx](https://pipx.pypa.io/), with Python 3.11 or
  later. uv installs Python for you if you have none. On Windows, install uv in PowerShell
  with `irm https://astral.sh/uv/install.ps1 | iex`, then open a new terminal so `uv` (and
  later `mpgs`) is on your PATH; or use pipx, as below
- A **TEST merchant profile** on the MTF test gateway: its merchant ID (it starts with
  `TEST`) and its API password, from your payment service provider
- The release: the wheel `mpgs_cli-<version>-py3-none-any.whl`, from the
  [releases](https://github.com/marekjanos/mpgs-cli-prototype/releases). It carries the CLI
  and the documentation it serves.
- Only for the 3DS challenge scenarios, 3DS JavaScript API paths and Hosted Checkout paths: Google Chrome and
  the [`agent-browser`](https://www.npmjs.com/package/agent-browser) CLI (each `mpgs`
  command uses its own browser session; set `AGENT_BROWSER_SESSION` to name one)

## 1. Install

```bash
uv tool install https://github.com/marekjanos/mpgs-cli-prototype/releases/download/v0.19.0/mpgs_cli-0.19.0-py3-none-any.whl
# (or download the wheel and install the file)
mpgs --version        # the CLI version and the documentation release it carries
```

With pipx instead of uv (here on Windows, in PowerShell; you need Python 3.11 or later:
`py --version`, or `winget install Python.Python.3.13` and open a new terminal):

```powershell
py -m pip install --user pipx
py -m pipx ensurepath          # then open a new terminal, so mpgs is on your PATH
py -m pipx install https://github.com/marekjanos/mpgs-cli-prototype/releases/download/v0.19.0/mpgs_cli-0.19.0-py3-none-any.whl
mpgs --version
```

On macOS or Linux, install pipx with your package manager (`brew install pipx`,
`sudo apt install pipx`), then `pipx install` the same URL.

The first command unpacks the documentation into `~/.mpgs`; there is nothing else to
download. Later, `mpgs update` brings a newer `mpgs` and newer documentation.

## 2. Give it your TEST credentials

The CLI reads your merchant ID and API password, in this order, from:

1. Environment variables: `MPGS_MERCHANT_ID` and `MPGS_API_PASSWORD`
2. An `.env` file your backend already uses: `mpgs --env-file .env --env-keys MY_MID,MY_PASSWORD …`
3. Your operating system's password store (macOS Keychain, Linux Secret Service, Windows
   Credential Manager): `mpgs login TESTYOURMID` asks for the password once and stores
   it; then set only `MPGS_MERCHANT_ID`. On macOS, the first read may show a dialog asking
   whether Python may use the item: choose "Always Allow". On a Linux machine with no
   password store (a server, a container), or on Windows over SSH or from a service
   (Credential Manager needs an interactive sign-in), use 1 or 2 instead.

A merchant ID without the `TEST` prefix is refused before any call, and the CLI calls
`https://mtf.gateway.mastercard.com` only. The password never goes into a log or file.

Check it works, and see what your profile can do:

```bash
export MPGS_MERCHANT_ID=TESTYOURMID
# PowerShell: $env:MPGS_MERCHANT_ID = "TESTYOURMID"
mpgs doctor
```

## 3. Find your integration path

Say what you want to build, in your own words:

```bash
mpgs path find "authorize and capture with 3ds, using hosted session"
mpgs path find "recurring payments with a stored card"
mpgs path find 3ds
mpgs path find                   # what you can search by, with counts
```

The first line says how your words were read (`Understood: Authorize + Capture ·
3-D Secure · Hosted Session`). Results come grouped by use case; each starts with the
**path ID**, the name every other command takes, then the choices it is built with.
`mpgs path list` shows every use case and its choices.

A use case's ID with `--choose` names a path too, so you can go by the choices instead
of the ID:

```bash
mpgs path get card-payment                                        # its default path
mpgs path get card-payment --choose flow=auth-capture,3ds=server  # Authorize + Capture with 3DS
```

Every path page also lists the other ways to build its use case, each a link.

## 4. Read it

```bash
mpgs path get <path ID>               # an overview: the steps, where each runs, what is next
mpgs path get <path ID> --full        # the whole path
mpgs path get <path ID> --out path.md # the whole path, as a file for your agent
```

A path gives you, for each step: which call it is (or what runs in the payer's browser or
your app), the fields the request needs and why, an example request, what to read from
the response and what to do with it. Then the test cards for every outcome, and a
server-only way to test it. Links in a path open with `mpgs docs get <link>`.

The documentation behind the paths (the guides, the API reference, the JavaScript SDK
reference) is searchable too:

```bash
mpgs docs                                          # what is in it, how to search it
mpgs docs find "3ds challenge"                     # pages, best match first
mpgs docs grep "storedOnFile"                      # exact text, by page
mpgs docs field order.amount --operation transaction/pay   # one API field
mpgs docs get guides/supportedFeatures/testAndGoLive       # a page
```

## 5. Try the path on your profile, before you write code

```bash
mpgs path run <path ID>
```

The CLI runs this path with your TEST merchant ID on the MTF test gateway: it sends the
path's own example requests, so there is nothing to write or set up, just run it. It
tells you three things before you build anything:

- **Whether your profile can do this path at all** (acquirer link, 3DS, tokens).
  A failure here is your profile or your PSP's configuration, not your code: the
  explanation under the failed step says which, and `mpgs doctor` shows what your
  profile is configured for.
- **What every request and response looks like on your profile.** The output names each
  order; `mpgs logs --order <order ID> --full` shows every request and response.
- **The reference your integration is compared with:** the gateway's record of each
  transaction is saved, and step 7 checks your orders against it field by field. It
  belongs to this version of the path: after a documentation update, run it again.

## 6. Build your integration

`mpgs` does not write your integration: you, or your coding agent, build it from the
path. Each step that runs on your server becomes one call in your backend, sending what
the step's example request sends; each step in the payer's browser or your app becomes a
change there, with the code the path gives.

For a coding agent, the CLI prints the instruction to paste:

```bash
mpgs path prompt <path ID>
```

It tells the agent to read the path and build the integration from it (the server calls,
and your checkout page or app wired to them, so a payer can pay), look things up in the
documentation, use your TEST merchant ID on the test gateway without printing the
password, and prove the result with `mpgs check`.

Before step 7, your backend must be able to take a payment on the test gateway with your
TEST merchant ID: it creates the order, and you know its order ID.

## 7. Check what you built

Check one order your code created:

```bash
mpgs check <path ID> --order <your order ID>
```

It reads the gateway's record of the order and checks it against the path: each step's
success rules, and every field the path sends, against the reference from step 5. Then
let the CLI run the path's core scenarios through your backend:

```bash
mpgs adapter init <path ID>     # writes mpgs.toml and mpgs-adapter.md
# map the path's steps onto your own endpoints in mpgs.toml (mpgs-adapter.md explains how)
mpgs adapter check <path ID>    # backend reachable, {env:…} set, nothing paid; names unmapped steps
mpgs test <path ID>             # the core scenarios: approve, decline, …
```

`mpgs.toml` says how your backend is already called: which endpoint performs which path
step, where the card, order ID and amount go (placeholders such as `{card}`, `{orderId}`,
`{authTransactionId}`),
where your response names the order, and where it carries the 3DS redirect. A
step that stands for path steps on both sides of the challenge (one resume endpoint for
Authenticate Payer and the payment) is called again after the challenge, as the payer's
browser calls it. A scenario that declines a later merchant-initiated payment changes
the card's expiry at that step (the test gateway declines by card value): map the step
to an endpoint that takes the card from the request, a test route if yours charges the
stored card. On a Hosted Batch path, `{batchName}` is the name each batch is uploaded
under (its own per batch) and `{records}` the rows to put in it, one CSV row each
(`mpgs adapter init` writes the details into `mpgs-adapter.md`). You write no test scripts. A step can also be a command (`exec = "…"`) that prints one JSON
object. On Windows, write it in single quotes (TOML's literal string, so backslashes stay)
and put a path with spaces in double quotes inside it.

Every check says what it could not see ("blind"): calls the gateway rejected before they
created a transaction, and steps that run in the payer's browser.

Each step's command ends with a `Next:` line: what to run after it.

## Command reference

Every command takes `--json`, before or after the command (`mpgs --json path get <id>`,
`mpgs doctor --json`), and
`mpgs <command> --help` shows its options with examples. Exit codes: `0` pass, `1` a test
or check failed, `2` usage, `3` configuration (credentials, documentation, `mpgs.toml`),
`4` the gateway or its firewall refused, `5` not available in the prototype.

**Coding agents:** `mpgs help agents` is their guide (the rules, the route, the JSON
shapes); `mpgs path prompt <id>` points them to it.

Which commands call the test gateway:

| Command | Calls the gateway | Creates orders |
|---|---|---|
| `path run`, `test` | yes | yes |
| `doctor`, `check` | yes, reads only | no |
| `path find / list / get / prompt`, `docs`, `logs`, `evidence`, `help` | no | no |

### `mpgs path find "<words>"` · `path list`

Searches the paths in your own words: integration method (direct API, hosted session,
hosted checkout, hosted batch), flow (purchase, authorize and capture, standalone capture, authentication only, refund,
token management, checks such as payment options or order status), capabilities (3DS, token,
recurring, Apple Pay, Google Pay, Click to Pay, network token, add a card, mobile app,
…) and add-ons (aggregator, airline, …). With no words, it shows what you can search by.

```
$ mpgs path find "pay with apple pay"
Understood: Purchase · Apple Pay
3 paths

Pay with Apple Pay (apple-pay), Direct API
  pay-apple-pay-merchant-decrypted-direct
    default choices
  pay-agreement-apple-pay-merchant-decrypted-direct
    Later payments under an agreement
  …

Next: mpgs path get pay-apple-pay-merchant-decrypted-direct
```

`--tag` and `--method` filter exactly (for scripts and agents). With `--json`, `paths`
lists the matching paths and `use_cases` groups their IDs by use case.

### `mpgs path get <id>` · `path get <use case> --choose switch=value`

A use case's ID opens its default path; `--choose` (repeat it, or separate with commas)
changes one choice at a time, with the IDs `mpgs path list` shows. `path prompt` and
`path run` take the same. An overview: the steps, where each runs (your server, the payer's browser, your app)
and which call it makes, the add-ons, the API pages behind the steps, and what to run
next. `--full` shows the whole path, `--out FILE` writes it, `--format json` as JSON.

```
$ mpgs path get pay-3ds-session-direct
pay-3ds-session-direct
Pay with 3DS
Integration method: Hosted Session
…
Steps
   1. Create Session                     your server  POST session/create-session
   3. Collect the card in the hosted fields   payer's browser
  10. Pay                                your server  PUT transaction/pay
```

### `mpgs path run <id>`

The CLI runs the path with your TEST merchant ID on the MTF test gateway, using the
path's own example requests, and saves the gateway's record as the reference for
`check`. `--scenario challenge` runs a 3DS challenge card through the gateway's
test page (needs Google Chrome and `agent-browser`); `--addon <id>` adds an add-on the
path lists (repeat it for several), and saves the reference for the path with them:
give `check`, `adapter init` and `test` the same add-ons. The reference is a file in your
mpgs home (`mpgs where` shows it), `reference/<path id>-<fingerprint>.json`: the
fingerprint is the path's requests, add-ons included, so each set of add-ons has its
own. When `check` or `test` finds none, it says which file it looked for and the
`mpgs path run` that saves it (`reference_file` in `--json`).

A Google Pay path where the gateway decrypts the token starts with the payer picking a
card in Google Pay, which the CLI cannot do for you (Google asks the payer to sign in).
Make a token first: on a page served from `localhost` in a browser where you are signed
in to Google, call the Google Pay API with `environment: 'TEST'` and a
`tokenizationSpecification` of type `PAYMENT_GATEWAY`, `gateway: 'mpgs'` and
`gatewayMerchantId` your TEST merchant ID, pick a card, and save what `loadPaymentData()`
returns. Then `mpgs path run pay-google-pay-direct --wallet-token <file>` (the whole
payment data JSON, or its `paymentMethodData.tokenizationData.token`). A token works only
for the merchant ID it was made for; the gateway answers "You are not authorized to use
this Google Pay payment token" otherwise.

```
$ mpgs path run pay-apple-pay-merchant-decrypted-direct
Ran pay-apple-pay-merchant-decrypted-direct with TESTYOURMID on the MTF test gateway.

PASS  1. Pay   order mpgs-ref-1794565573-a1b2c3 · transaction pay-1 · APPROVED

Passed: your profile can do this path. …
See every request and response: mpgs logs --order mpgs-ref-1794565573-a1b2c3 --full
```

### `mpgs path prompt <id>`

Prints the instruction to paste into your coding agent: read the path and the CLI's
agent guide, build the integration (the server calls, and your checkout page or app wired
to them, so a payer can pay), use your TEST merchant ID without printing the password,
prove it with `mpgs check`.

### `mpgs docs`

The documentation behind the paths: `find "<words>"` (pages, best match first),
`grep "<exact text>"` (by page, the pages with most matches first), `field <field>
--operation <group/operation>` (one API field's type, existence and description; without
`--operation`, every operation that has it), `get <page>` (a page; links copied from a
path work as they are). With no arguments, it shows what is there.

### `mpgs login <TESTMID>`

Asks for the API password once and stores it in your OS password store. On Windows, run it
in PowerShell or Windows Terminal (not a non-console pipe such as Git Bash's mintty), or
pass `--env-file`.

### `mpgs doctor`

What your profile is configured for, from Payment Options Inquiry: one call for the whole
profile, then one per card type it takes, for that card type's currencies. It creates
nothing on the gateway, and takes a few seconds.

```
$ mpgs doctor
From your profile's configuration (Payment Options Inquiry, 8 calls)
  payment operations        AUTHORIZE, PURCHASE
  currencies (configured)   AED, AUD, … USD
  card types                AMEX, EFTPOS, MASTERCARD, VISA, …
  …

Currencies per card type
  eftpos       AED … AUD … USD  (co-badged with Mastercard)
  Mastercard   AED … USD
  Visa         AED … USD
    Configured is not the same as usable: a currency works only where your
    acquirer link is configured for it.
```

A currency your profile lists can still lack an acquirer link on the test gateway: a
`path run` in it then fails with "No valid Merchant Acquirer Relationship available".

### `mpgs check <id> --order <order ID>` · `--token <token>`

Reads the gateway's record of each order (or `--token` for bulk tokenization paths) you name (no payment is made) and checks it
(a token management path makes no orders and ends by deleting its token: `mpgs test`
checks it, and `check` answers exit 5):
the path's success rules for each transaction, and every field the path sends against
the reference from `path run`. Your payer's own data (name, billing and shipping
address, browser details) must be there, but its values are theirs and are not compared;
so are the terms of an agreement (`agreement.type` UNSCHEDULED where the path's sample is
RECURRING, when your amounts vary). Each transaction is checked against its own step:
on a path that makes two payments (the payer's, then a later one you take on your own),
the first payment is checked against step 1 and the second against step 2, so name every
order your code made for the path. On a path where no step of yours makes a transaction
(the gateway's payment page takes the payment), the order's own status is checked against
the path's Retrieve Order step (`CAPTURED` for a payment). Exit `1` when a check fails.

With `--addon <id>` (repeatable; the add-ons you ran `path run --addon` with), the add-on's
fields are checked too: one with a fixed value (account funding's `order.purchaseType`)
must match; the rest are your data (a booking reference, a passenger) and must be there,
whatever their values. When none of an add-on's fields is on the order, the check fails:
your integration does not send it. A step an add-on adds (Payment Options Inquiry) is
listed as blind when it is not a transaction on the order.

```
$ mpgs check pay-3ds-token-direct --order my-order-123
PASS  step 4 AUTHENTICATION response.gatewayRecommendation expected PROCEED got PROCEED
PASS  step 7 PAYMENT result expected SUCCESS got SUCCESS
PASS  step 7 PAYMENT response.gatewayCode expected APPROVED got APPROVED

Blind (25): what the gateway's record of the order cannot show (not a pass, not a fail)
  - calls the gateway rejected before they created a transaction
  - steps 3, 5 run in the payer's browser
…
Passed.
```

### `mpgs adapter init <id>` · `adapter check`

`init` writes `mpgs.toml` (which of your endpoints performs which path step) and
`mpgs-adapter.md` (how to fill it). `init <id> --addon <id>` adds the add-on's steps and
records the add-ons in `mpgs.toml` (`addons = ["airline"]`), so `adapter check` and
`test` use them without the flag. `check` sees that `base_url` answers, each `exec` command
exists and each `{env:NAME}` is set in your shell (unset, the CLI would send it empty);
it calls no endpoint and pays nothing: `mpgs test` is the first to call them.

On a Hosted Session path, the payer types the card into the gateway's fields. `mpgs test`
does that for them in one of two ways: it creates a session with the test card and
passes it to your backend as `{sessionId}`, or, when your backend creates the session
itself (to set the order's amount), you name that session with `session_id = "$.…"` on
the step that returns it, and `mpgs test` types into it (the card, or only the security
code when the card is stored) before the next step. On a path that uses the 3DS JavaScript
API (`threeDS.js`), your backend sends `{orderId}` as `order.id` and `{authTransactionId}`
(generated per scenario by the CLI, like `{orderId}`) as `transaction.id` on Update
Session, and sends `{authTransactionId}` as `authentication.transactionId` on the payment;
`mpgs test` then drives `ThreeDS.configure()`, `initiateAuthentication()` and
`authenticatePayer()` in headless Chrome on a local page with that session, answers any
challenge in the gateway's test page, and lets the browser go on to
`authentication.redirectResponseUrl` as a payer's browser would, before calling your
backend's next step.

Each `[step.<name>]` is named after the path step it performs (as `init` writes them), or
says so with `path_step = 2` (a number or ID, or a list when one endpoint does several).
A scenario ends where the path says it does: a decline at the sign-up stops there, and
the steps tied to a later path step are not called. Some start at a later step (a
declined merchant-initiated payment, a declined card change): the steps before it run with
the approve card, and the scenario fails when no step of `mpgs.toml` performs the step it
starts at. `adapter check <id>` names the path steps `mpgs.toml` does not map.

A path that moves money also offers the requests you send after the payment: Void,
Partial Capture and Refund (`mpgs path get <id>` shows them under "After the payment"). If
your backend has a route for one, map it in a table of its own, `[after.void-pay]`,
`[after.void-authorize]`, `[after.void-capture]`, `[after.partial-capture]`,
`[after.void-remainder]` or `[after.refund]` (`init` writes them commented out; they take
`post`, `get` or `exec` and `body` as a step does). Their placeholders are `{orderId}`,
`{targetTransactionId}` (the gateway's ID of the transaction to cancel: a payment, an
authorization or a capture), and for a refund or partial capture `{amount}` and
`{currency}`. Without these tables nothing changes: those requests are not run.

### `mpgs test <id>`

Runs each scenario through your backend as `mpgs.toml` maps it, creating orders on the
test gateway, then checks each order. The scenarios are the path's own, each verified on
the MTF test gateway: `mpgs path get <id>` lists them with the card, expiry and result.
On a token management path your backend's Create Token step returns the gateway's token as `token` in its JSON answer, and its update step takes the payer's new card as `{card}`; `mpgs test` reads the token from the gateway after each step that creates, updates or deletes it, and checks that it holds the card it should (by its last four digits) or is gone.

On a check path (a gateway inquiry with no payment and no order, such as Payment Options Inquiry), your backend returns the gateway's JSON response for each step unchanged, and `mpgs test` checks each step's success rules and the scenario's expected fields against that response (`mpgs check` answers exit `5`).

`approve` is checked as `check` does, and fails when a step of your backend answered an
HTTP error (the order's record cannot show every step, such as a token update); a decline scenario passes only when the gateway
gave its own answer (`decline` DECLINED, `expired-card` EXPIRED_CARD, `timed-out`
TIMED_OUT and so on) and, with `declined` in `mpgs.toml`, your backend reported it (the
first step that reports a decline ends the scenario: later steps are not called); a
scenario that must stop the payment (a 3DS challenge the payer fails) passes when
nothing was charged. A scenario marked `*` works on the test gateway but is not in the
integration guides. `challenge` (a 3DS challenge card) is added on paths with
3DS. A scenario that starts at a later step (`mpgs path get` shows "from step
2") runs the steps before it with the approve card. A step that runs only when a
condition holds (the resubmission of a declined payment) is called only by a scenario
that starts or ends there, and `check` does not require it. A scenario that declines a
step and then recovers (a declined transit fare, then its debt recovery) sends its card
to that step only, and the decline there does not end it: the steps that follow only an
approval (the period's Capture) are not called, and the CLI then calls the recovery steps,
with the approve card. Scenarios that send a field the path
does not are not run here. By default `mpgs test` runs the path's core scenarios:
one for each way your backend must handle an answer (approved, declined, an expired card,
3DS rejected, and so on). `--all` adds the others, which take the same branch as a
core one with another card or answer (timed out and acquirer error are handled as an
expired card is). `--scenario` runs one. The add-ons are those in `mpgs.toml`, or
`--addon <id>` (repeatable) in their place: each scenario then runs the path with them,
and `approve` checks their fields as `check --addon` does. With `--json`, each scenario
lists `orders`: every order it made (a sign-up and each later payment have their own), so
`mpgs check <id> --order <first> --order <second> …` can check them all again.

Most scenarios share one card number (the test gateway answers by its expiry), and
`mpgs test` runs them one after another against the same backend. Anything your backend
keeps about a card carries over: a deny list that holds the card after `decline` refuses
every later scenario before it reaches the gateway. Clear that state between scenarios,
or run each with `--scenario <name>` on a fresh backend.

For each `[after.*]` table in `mpgs.toml`, `mpgs test` also runs a scenario after the
path's own: it makes a payment through your backend, calls your Void, Partial Capture or
Refund route, and reads the gateway's record of the order. `void-pay` and `void-capture`
need the request's transaction approved (VOID_PAYMENT, VOID_CAPTURE) and the order
CANCELLED or AUTHORIZED; `void-authorize` stops the payment before its Capture and needs
VOID_AUTHORIZATION and CANCELLED; `partial-capture` and `multi-capture` (from
`[after.partial-capture]`) stop before the path's full Capture, capture half the amount
once or twice, and need an approved CAPTURE, the order PARTIALLY_CAPTURED or CAPTURED, and
the amount captured on the order equal to the sum sent; `void-remainder` captures half the
amount, voids the remaining authorization, and needs VOID_AUTHORIZATION, the order
CAPTURED, and the captured amount unchanged (whether a remainder can be voided depends
on your acquirer: where it cannot, the gateway refuses the void); `refund-full` and `refund-partial` (half the
amount) need an approved REFUND, the order REFUNDED or PARTIALLY_REFUNDED, and the amount
refunded on the order equal to the amount sent. `--scenario void-pay` (and the others)
runs one, and `mpgs test` without `--scenario` runs every one your manifest maps.

On a path that updates a token with a new card (a card change under an agreement), a
profile that keeps one token per card refuses the update when an earlier run stored that
card on another token ("already exists against token"). When a step of your backend fails
with that refusal, `mpgs test` deletes the token that holds the scenario's card and the
one holding the path's new card on your TEST profile, and runs the scenario once more;
`mpgs test --json` lists each token it deleted in the scenario's `notes`. Pass the
gateway's error text through in your backend's error response, or `mpgs test` cannot
tell this refusal from others. A profile that keeps several tokens per card never refuses,
and nothing is deleted.

On a path that uses the 3DS JavaScript API (`threeDS.js`, without Click to Pay),
`mpgs test` runs the three browser steps (`configure`, `initiateAuthentication`,
`authenticatePayer`) headless on a local page with your backend's session (needs Google
Chrome and `agent-browser`), answers any challenge from the scenario's choice, and lets
the browser go on to `authentication.redirectResponseUrl`.
On a Hosted Checkout path (the payment page, embedded or a payment link), set
`session_id` (JSONPath) on the step whose response names the checkout session, or
`payment_link` on the one that names the link's URL: `mpgs test` opens the gateway's page
in a visible Chrome window and pays on it with the scenario's card, as the payer would.
If your merchant profile has Click to Pay, the page opens the card option on a Click to
Pay tab with the payer's Click to Pay cards listed and the first one selected; a payer who
presses Pay there pays with that Click to Pay card, not the one they meant to type, and
the scenario's test card never applies. `mpgs test` switches to "Pay with another card"
first. The add-on `checkout-click-to-pay-display` sends
`interaction.displayControl.paymentMethod.clickToPay.displayMode` = `ACCORDION`, so the
page lists the card, Click to Pay and any other method as separate options and the card
opens straight on its fields. Add it only if your profile has Click to Pay: on a profile
without it the gateway rejects Initiate Checkout ("No valid Merchant Acquirer
Relationship available").
Paths whose browser steps run on your own page (Click to Pay, Google Pay) differ for every shop:
`mpgs test` answers exit `5` with that reason. Pay on your
checkout in a browser with the path's test cards (`mpgs path get <id>` lists them), then
run `mpgs check <id> --order <order ID>` on each order.

```
$ mpgs test pay-3ds-token-direct
PASS approve                order mpgs-approve-1794…
PASS decline                order mpgs-decline-1794…
PASS expired-card           order mpgs-expired-card-1794…
…
PASS challenge              order mpgs-challenge-1794…

Every scenario passed: your integration does what the path says on the test gateway.
```

### `mpgs logs` · `mpgs evidence`

`logs` lists the calls the CLI made (`--order <id>`, `--last n`), with gateway errors
explained; `--full` adds each request and response, card data masked. `evidence` adds
up your runs (`--since YYYY-MM-DD`).

### `mpgs where`

Where this `mpgs` lives, in one place: the Python interpreter it runs on, its package
folder, its home (`~/.mpgs`), the CLI version, the documentation release, and the engine
and Python API versions. `--python` prints only the interpreter's path, for a script that
must run the same Python (`$(mpgs where --python) -c "import mpgs.engine"`). With
`--json`: `cli_version`, `docs_version`, `engine_api`, `facade_api`, `home`, `package`,
`python`. It makes no network call.

### `mpgs update` · `mpgs --version`

`update` first looks for a newer `mpgs` in the
[releases](https://github.com/marekjanos/mpgs-cli-prototype/releases). When there is one,
on macOS and Linux it downloads the wheel, checks it against its published checksum and
size, and installs it with the tool you installed this one with (`uv tool install --force`,
or `pipx install --force`), on the same Python; the new `mpgs` then fetches the
documentation (the paths, guides and API reference), checked the same way, so documentation
that needs the new version installs in the same run. On Windows, where a running program
cannot replace its own `.exe`, `update` updates the documentation and prints the exact
`uv tool install --force` (or `py -3.x -m pipx install --force`, your Python's version)
command to install the new `mpgs`.
On Windows the printed command installs a wheel that `update` has already downloaded and
checked, from `~/.mpgs/downloads/`. `--no-cli` updates only the documentation and keeps
your `mpgs`. `update --check` only reports what `update` would install (the CLI and the
documentation release, and whether `mpgs` would restart): it downloads and changes
nothing, and exits `5` when the release server cannot be reached. With `--json`:
`cli`, `documentation` (each `installed` and `available`, `null` when nothing newer is
out; `documentation` also `available_commit`, the newer pack's commit), `engine_api`,
`facade_api` and `restart`. An `mpgs` not installed
with uv or pipx (from source, say) is not replaced: `update` says a newer one is out, and
you install it as in step 1. `--version` names the CLI and the documentation release.

A path that needs a newer `mpgs` than yours is still listed and readable, but `path run`
and `test` refuse it: "This path needs a newer mpgs: run `mpgs update`." (exit `5`).

## Using the engine from Python

`mpgs.engine` is the engine's Python API, for your own test tooling: it loads the
installed paths and runs them, as `mpgs path run` does. Use the interpreter
`mpgs where --python` prints.

```python
import mpgs.engine as engine
print(engine.FACADE_API, engine.ENGINE_API)
```

**Versioning:** `FACADE_API` changes when a name below, a parameter or a return shape
changes incompatibly. Adding a name or an optional keyword is not a change. `ENGINE_API`
is the path features this engine runs (a path names the one it needs).

- `pack_info()`: the installed documentation (`version`, `commit`, `engine_api`, `sha256`, `root` folder), or `None`.
- `list_paths()`, `load_path(id)`, `load_addon(id)`: the paths and add-ons, as `run` takes them.
- `capabilities()`: capability id to title.
- `api_reference(operation)`: an operation's request fields (`"transaction/pay"`).
- `use_cases()`, `resolve(use_case, choose)`: the use cases with their choices and combinations, and the path for a use case and choices (`{"flow": "auth-capture"}`), as `--choose` picks it. A use case, choice or value the documentation has renamed keeps its old ID in `was`, and `resolve` accepts it.
- `scenarios(path)`, `scenario_card(...)`, `with_addons(...)`: a path's test scenarios, their cards, and a path with add-ons merged in. The steps come out the same whatever order you name the add-ons in.
- `after_actions(path)`, `after_path(path, action)`, `AFTER_ACTIONS`: the requests a path offers after its payment (voids, captures, refunds), and the path with one of them as its last step.
- `during(path)`, `with_during(path, picks)`: read-only checks you can add inside a path (Retrieve Order, Retrieve Transaction, Retrieve Token, the 3-D Secure result) and the steps each may follow; the path with them added (`[{"id": "retrieve-order", "after": "authorize"}]`), its values carried from that step. A check changes nothing on the gateway, so the path's other requests stay the ones it was tested with. Add add-ons first.
- `run(path, merchant, transport, order, ...)`: runs a path step by step and returns a `StepResult` for each; `on_step` is called after each step, `continue_on_fail` names steps that may fail without stopping the run. `run_passed(path, results)` says whether it passed.
- `make_transport(creds, log_path)`, `Credentials`, `mask`, `explain`: the CLI's own transport (paced, masked, logged) and its helpers.
- `hosted_fields_page`, `hosted_checkout_page`, `threeds_page`, `click_to_pay_page`: the payer's pages the browser steps use.
- `EngineError`: raised when a path, add-on or documentation is missing.

**Guardrails:** the bundled transport calls the MTF test gateway only, and `run()` refuses
a merchant ID without the `TEST` prefix unless you pass `force=True`. Any other transport
you pass in is your own responsibility.

## What it stores

Everything lives in `~/.mpgs` (or `$MPGS_HOME`): the documentation, `log.jsonl` (every
call the CLI made, card numbers and security codes masked), `runs/` (a summary per run,
no card data), `reference/`, and on Windows `downloads/` (the last checked `mpgs` wheel
that `update` downloaded). Delete it at any time; the next command unpacks the
documentation again.

The CLI sends requests to the MTF test gateway, in `mpgs test` to your own backend, and
in `mpgs update` to its GitHub releases. No telemetry. Only the test cards from the paths' test tables are used.

It checks HTTPS certificates against your operating system's certificate store, as your
browser does, so it works behind a company proxy that inspects HTTPS wherever your browser
works. `mpgs update` has uv do the same when it installs a new `mpgs`.

## Troubleshooting

| You see | Meaning |
|---|---|
| `… is not a TEST merchant profile` | Use your TEST merchant ID |
| `Invalid credentials` | Wrong API password or merchant ID |
| `No valid Merchant Acquirer Relationship available` | Your profile has no acquirer link for that currency and card: try another currency `mpgs doctor` lists for the card type; ask your PSP |
| HTTP 400 "Application Security Module Event Detected" (exit 4) | The gateway's firewall: too many calls too fast. Wait about 10 minutes; run at most two clients at once |
| `no OS password store available` | Use `MPGS_API_PASSWORD` or `--env-file` instead of `mpgs login` |
| `… does not answer: is the backend running?` | `mpgs adapter check` cannot reach `base_url` in `mpgs.toml` |
| `{env:NAME} is not set in this shell` | `mpgs.toml` uses a variable your shell lacks: export it (PowerShell: `$env:NAME = "…"`) before `mpgs test`, or the CLI sends it empty |
| `the gateway asked for a 3DS challenge … names no answer` (`mpgs test`) | The scenario's card is challenged on this path but the scenario has no answer for it: the path's test data, not your backend. `mpgs update` may bring a fix |
| `no documentation installed` | Reinstall the CLI (`uv tool install --force ./mpgs_cli-…whl`) |
| `certificate is not trusted` or `certificate verify failed` | Your network inspects HTTPS with a root certificate your operating system does not trust: ask your IT team to install it system-wide |
| `the download of … stopped after 0 of … bytes` (`mpgs update`) | A network filter, such as a company proxy, blocked the file. Your documentation is unchanged: try another network |
| `invalid peer certificate: UnknownIssuer` (`uv tool install`, or `mpgs update` from `mpgs` 0.7.0 or older) | Your network inspects HTTPS: add `--native-tls` to `uv tool install` (or set `UV_NATIVE_TLS=1` before `mpgs update`) so uv uses your operating system's certificates |
| `uv could not install mpgs …` (`mpgs update`, exit `3`) | Your `mpgs` and documentation are unchanged: install the release as in step 1, or `mpgs update --no-cli` for the documentation only |

## Uninstall

```bash
uv tool uninstall mpgs-cli      # or: pipx uninstall mpgs-cli (Windows: py -m pipx uninstall mpgs-cli)
rm -rf ~/.mpgs                  # optional: documentation, logs, run summaries
# PowerShell: Remove-Item -Recurse -Force ~/.mpgs
```
