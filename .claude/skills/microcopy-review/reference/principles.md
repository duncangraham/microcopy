# Microcopy principles — review rubric

Rubric informed by *Microcopy: The Complete Guide* by Kinneret Yifrah, which is well worth reading in full. Not affiliated with or endorsed by the author; no text from the book is reproduced here. Organized the way a reviewer meets copy: first the checks that apply to every string, then a section per UI element.

Microcopy is the text tied directly to an action: what motivates the person before it, what guides them during it, and what the product says afterwards. Every string in a diff is one of those three.

---

## A. Cross-cutting checks (apply to every string)

### A1. Conversational, not written-formal
Would a good customer-service rep say this out loud to the person's face? If not, rewrite.
- Address the person directly ("you"), in everyday words.
- Active voice. "Choose how to pay", not "Select the preferred payment method".
- Keep the small connecting words that speech has: "Your order details", "Save these settings", "Close the map" — not "Order details", "Save settings", "Close map" when it reads clipped.
- Flag: "please provide", "in the event that", "it is possible to", "for verification purposes", "the following", "yielded", "proceed", "perform this action", "prior to", "utilize".
- Formal ≠ respectful. A bank can still sound like a person. Sloppy ≠ conversational either: grammar, consistency and precision still matter.

### A2. The person is the subject, not the system
Flag any string whose grammatical subject is the system, the process, the data, or the feature.
- "Registration allows you to…" → "Sign up to…"
- "The query returned no results" → "We couldn't find anything for 'X'"
- "Data is unavailable" → say what will be here and when.
- Never expose internals: *system, query, values, validation, session, token, payload, null, undefined, exception, error code*. If the message needs a reference for support, put the code last and small.

### A3. Say what's possible, not what's not
Positive framing is both kinder and more useful: it tells the person the rule.
- "Phone number is invalid" → "Enter a 10-digit phone number"
- "You cannot book this flight" → "Direct flights to Dublin run only in August"
- "Reservation too long" → "Stays can be up to 30 nights"

### A4. Value, then action
On anything that asks the person to do something, the benefit should be visible before or in the ask. Describe what they get, not the mechanism. "Put your debts behind you", not "A variety of tools to manage your finances". Applies to headings, CTAs, sign-up pitches, newsletter invites, optional-field prompts, settings explanations.

### A5. Invite, don't push
No manipulative patterns. Flag 🔴:
- Confirmshaming ("No thanks, I like paying full price").
- Fake urgency the product can't back up.
- Opt-outs worded to confuse.
Be on the person's side; make them feel capable, never stupid.

### A6. As few words as needed — but all the words that are needed
In task flows (forms, checkout, settings) the job of copy is clarity, not charm. Cut explanations for controls everyone understands (a field labeled "Email" doesn't need "Enter your email address"). But never cut the sentence that prevents a mistake, answers "why do you need this?", or reassures. Where the person might hesitate, more words are correct. If the UI needs a paragraph to be usable, that's a UX finding — say so once in the summary.

### A7. Consistency
- One name per concept across the product. If it's "Sign up", pair with "Log in" (not "Sign in", which is easy to misread next to "Sign up"). If it's "Register", say "registration" elsewhere.
- Feature names, capitalization, Oxford comma, "email" vs "e-mail", second person throughout.
- Match the terminology already in the repo's locale files before proposing a new term.

### A8. Humor and personality
Allowed only if the brand voice allows it, and never:
- in error messages at the person's expense, or in a way that delays the fix;
- on frequently repeated actions (funny once, grating the 30th time);
- in place of the plain message (see A9);
- with slang that excludes, or anything sexist/racist/belittling.

### A9. Accessibility of the words
- **The plain message must survive without the visual.** A screen-reader user hears text only: "Diving in soon" must be "Loading — we'll be diving in soon." A green check doesn't replace "Saved." A red outline doesn't replace "Enter a 10-digit phone number."
- **Order: label → helper text → control.** Instructions placed after or below a field are heard too late. Nothing important below the submit button.
- **Instructions must persist.** Anything the person may need while typing (format, rules, limits) can't live only in a placeholder that disappears on focus.
- **Alt and aria-label** on every icon-only button and every informative image: say what it does or where it goes ("Settings", "How to choose a password"), plainly. Decorative images: empty alt.
- **Link and button text makes sense out of context.** "View post" ×3 is useless when tabbing; "Read more" too. Name the destination.
- **No text baked into images.**
- Avoid acronyms, puns and wordplay that need decoding ("magic word" for password).

---

## B. Per-element rubrics

### B1. Buttons and calls to action
- **Functional buttons stay conventional.** Save, Cancel, Edit, Delete, Continue, Add to cart, Checkout, Place order, Upload, Share — don't get clever; deviation raises doubt about what will happen. Purchase buttons especially: the more mundane the better.
- **Conversion buttons carry value and relevance.** Sign up, trial, download, lead-gen: write what the person gets, specific to context. "Get your free guide" > "Download" > "Submit". "Start creating invoices" > "Create account". Length is fine if every word is value.
- **Sign-up button can finish the sentence:** "Sign up and start tracking your runs".
- **Click triggers:** a conversion button may deserve one short line next to it that removes the top concern or restates the value ("No credit card needed", "Cancel anytime", "Free forever"). Flag a bare high-stakes CTA as 🟢.
- **Destructive / cancel confirmations:** "Cancel" on a cancel-subscription dialog is ambiguous. Use Yes/No plus the object: "Yes, cancel my subscription" / "No, keep it". The two options must be unmistakable.
- **Never "Submit", "OK", "Yes" alone** on anything with consequences; name the action.

### B2. Error messages
A good error has exactly two parts, in this order:
1. What happened, as specifically as the system can tell.
2. How to fix it and move on — or, if the person can't fix it, what to do instead (wait, retry later, contact support) and that it isn't their fault.

Flag 🔴 when either part is missing on a non-trivial error. Exception: well-known sign-up/login errors (wrong password, email already registered) can carry one part because the other is obvious — but then offer the shortcut (link to log in / reset password).

Also flag:
- The words *error, failed, failure, invalid, illegal, fatal, unsupported* as the headline. Describe instead.
- Blame and orders: "You must…", "This field is mandatory", "You cannot…", "Not allowed."
- Jargon and codes: "Validation error", "Error 5647GV", "Unhandled exception", "Invalid credentials". A support code may appear, but after the human message.
- One generic message reused for several distinct failures. If the code knows which case it is, the copy should too; each required field deserves its own message ("Enter your email so we can send your receipt"), not "This field is required".
- Negative framing where a positive rule exists (A3).
- Humor that slows the fix.
- Communication/server failures: say it's on our side, what to try, and when.

Error messages are written by the UX writer, not left to whatever the exception said. If a PR adds a new error path with raw technical text, that's a 🔴.

### B3. Success and confirmation messages
Three jobs: give certainty it worked; tell the next step; leave a good feeling. Simple frequent actions (saved, sent) need only the first, in two or three words. Important actions (signed up, paid, published, submitted a request) should do all three.

Flag:
- The template "X was successfully completed / submitted / received" as the whole message — 🟡. Rewrite to talk to the person, not about the process: "You're in. Check your inbox to confirm your email."
- No next step after an important action: what happens now, when, where to look (inbox), what to do next.
- Missing confirmation entirely on a non-obvious action (the UI changed nothing visible).
- Acronyms and in-jokes the whole audience won't get.

### B4. Empty states
An empty state that only says what's missing ("No items", "No results", "Nothing here yet") is a dead end — 🟡. It should say what *will* be here, why it's worth having, and the first step (with a link/button).

- **Before first use:** what this feature does for them + how to start. "No projects yet" → "Projects keep each client's work in one place. Create your first project."
- **Empty cart / history:** confirm it's empty, then point somewhere useful (popular items, where they left off).
- **No search results:** say plainly nothing matched *their term*; then offer a way forward — check spelling, broader/more specific term, browse a category, "did you mean", similar items, save the search. Never "No records matched the query" or "try again."
- **Accessibility:** keep the plain statement ("There are no new notifications") alongside any wit.

### B5. Placeholders
- A placeholder is **not a label.** Label-in-field vanishes on focus and the person forgets what the field was for. 🔴 if a label exists only as placeholder (unless a floating-label pattern keeps it visible — check).
- A placeholder is **not an instruction** the person needs while typing (format, length, rules) — those go in helper text under or beside the label, persistent. 🔴 for password rules or format hints living only in the placeholder.
- A placeholder that **repeats the label** is noise; remove it. Empty fields draw the eye; cluttered ones don't.
- Good uses: an example of the expected format ("415 555 0123"), a lead-in for an open text field ("What made you cancel?"), a question in the one field the product lives on ("Where do you want to go?").
- Must be high-contrast if it carries information.

### B6. Field labels and option labels
- Short, concrete, no verb needed ("Email", not "Enter your email").
- No internal or invented terms; no abstract nouns; no jargon the audience doesn't use. If a term can't be simplified, add an explanation (tooltip or helper text).
- Dropdown / radio / checkbox options: each instantly understood, distinguishable from the others, implications clear. If multiple selection is allowed, say so — people don't know checkbox vs radio semantics.
- Required vs optional: mark one of them unambiguously (asterisk, or "Optional"). 🔴 if the person could only learn a field is required from the error.

### B7. Helper text, instructions and tooltips
Write it where friction is likely, and nowhere else. Four questions it answers:
1. **What's that?** — unfamiliar term or feature name → one-line definition or example.
2. **What does that do?** — toggle/checkbox with non-obvious effect → say what turns on/off and the consequence. If you want them to enable it, phrase as value, not neutral-technical.
3. **Where do I find this?** — account numbers, IDs, codes → say where to look; mention whether to type dashes/spaces.
4. **How do I use this?** — only for novel interactions. Standard controls need none.

Also:
- Format/length/size limits stated *before* the person types: "5–40 characters", "PDF or PNG, up to 10 MB", "DD/MM/YYYY" (or better, make the system accept any format).
- Irreversible or surprising consequences stated prominently, even if "obvious" (leaves the flow, opens new window, clears the form, can't be changed later).
- "You can change this later" wherever that's true — it unblocks hesitation. "This can't be changed later" wherever that's true.
- Shortest phrasing: "Must be between 5 and 40 characters" → "5–40 characters".
- Critical information doesn't hide behind a (?) icon; put it in view. Tooltips are for background, long detail, or things veterans don't need again. Tooltip trigger icons need an aria-label saying what's inside.
- Instructions are service, not orders: "Drag your file here", not "File must be dragged into the drop zone."

### B8. Alleviating concerns (privacy, money, commitment)
Where the person is asked for something, the copy should pre-empt the worry:
- **Email:** how often you'll write, that you won't share it, easy unsubscribe.
- **Phone, birth date, address, gender:** why you need it (required) or what they gain (optional), and that it's used only for that.
- **Social sign-in:** you won't post for them; you won't share their data.
- **Payment:** that checkout is secure, right at the cart→checkout button and on the card field; shipping and return costs stated before they're asked to pay.
- **Free trial:** no card needed — or, if needed, you won't charge without explicit action.
- **Downloads/installs:** nothing bundled.
- **Settings during onboarding:** "you can change this any time".
- **Effortful optional steps (photo, bio):** one line on why it's worth it.
Flag a sensitive field or a payment step with none of this as 🟡.

### B9. Sign-up, login, password recovery
- Page heading says what the page is (sign up / log in) *and* is welcoming. Don't label people "users" ("New user", "Existing user"). Nav links stay plain ("Sign up", "Log in") — creativity only on the page itself.
- Sign-up page gives 1–3 concrete reasons to sign up (what they can do after that they can't now), promises it's quick, and addresses spam/privacy/payment fears.
- Returning-user login can be warm in one line; password recovery should be short and purely practical — the person wants one thing.
- Standard error set exists and is worded: email already registered (→ link to log in), email format, password rules (shown up front), passwords don't match, each required field, terms not accepted, unknown email on login (→ link to sign up), wrong password / don't-match (don't reveal which if security requires), missing field.

### B10. Loading and waiting
- Must say, plainly, that something is loading/processing (A9), then may add personality.
- Long waits: show stages, give a tip, or suggest what to do meanwhile.
- Don't be clever on frequent operations.

### B11. 404 / not found
In plain words: the page isn't here (no need to lead with "404" or "error"), a note of empathy, and a way out — links to main areas, search, home. Optional: humor in brand voice, a way to report the broken link. The way-out links are mandatory; design and jokes are not.

### B12. Notifications, emails, push
- Subject/first line says the one thing that matters, from the person's point of view.
- Permission prompts for push/email address the spam fear ("only when a teammate replies").
- Every notification answers: what happened, why I care, what to do.

### B13. Link text and headings
- Links name their destination; buttons name their action. Not "here", "this", "Read more", "Learn more" alone.
- Headings in forms/flows say where the person is and what happens here; marketing headings state value (A4).

---

## C. Register: consumer vs. professional/complex systems
In expert and internal tools, professional terminology is *correct* — it's how the audience finds things and trusts the system. But professional means plain and precise, not academic. "Where does your ad appear?" beats "Ad Distribution Trends and Examples". Error messages still take the person's point of view and tell them how to proceed in *their* workflow terms. Tooltips can be longer and more numerous. Empty states explain how the system works. Routine, repeated actions get zero cleverness. If the person's work is high-pressure, the kindest copy is the clearest copy.

---

## D. Quick reviewer checklist (before posting)
- [ ] Every error: what happened + how to proceed, no "error/invalid/failed" headline, no jargon.
- [ ] Every success on an important action: certainty + next step, not "successfully completed".
- [ ] Every empty state: what belongs here + first step.
- [ ] No label or needed instruction living only in a placeholder.
- [ ] Required/optional unambiguous; limits and formats stated up front.
- [ ] Conversion buttons state value; functional buttons stay standard; confirmations unambiguous.
- [ ] Sensitive asks explain why / what's in it for them; payment says it's secure.
- [ ] Active voice, "you", no lawyer-speak, person is the subject.
- [ ] Plain message survives without icon/color; label precedes control; alt/aria on icon buttons; links name destinations.
- [ ] Terms consistent with the rest of the product.
- [ ] Nothing manipulative.
