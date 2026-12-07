# Funnel stage F4 of F5: Thank-you page and delivery emails

**Goal:** every buyer knows the first thing to do within seconds, and each product arrives by its own email.

## The thank-you page
1. Build and check as in F2. Output: `dist/thank-you.html`.
2. It has: ✓ and "You're in", **two numbered steps** (1 "Check your email.", 2 the community, or one step if there's none), then a help card after the last step. **It never sells.** A founder quote is still supported (`thankyou.quote`, only words they said or approved) but the default leaves it out: fewer things between the buyer and the two actions.
3. Rules:
   - **Only what the buyer can do from this page.** No guides or bonus step: those live inside the course, and the emails say so. The build flags a third step.
   - **No course button.** A new buyer can only sign in from the email's link, so a page button leads to a login they can't pass. Step 1 says: "I just sent you your access link. Tap 'Open my course' in that email to sign in. It can take a few minutes to arrive, so check spam or Promotions too." Don't repeat "start Day 1" there: the subheadline already says it. The build flags a `course` button; keep one only if the client confirms the portal login works without the email.
   - **Help card at the bottom**, after the community step (David, Dec 7: under step 1 it pushed the community step below the phone fold): "Didn't get the email? Having issues?" then "Write to [`links.support` as one `mailto:` link] and we'll help you get in." (one line on phones). Words in `thankyou.help` (`title`, `text` = shown when there's no support email, `support_before`, `support_after`). `"help": true` on a step puts it under that step instead.
   - Each step carries `data-step="N"`, so tests can count them.
   - **Public page: no paid file links.**
   - Every link lives in `links` in the JSON. An empty one shows a grey button with a note, so the page can go up before every link exists. Fill them all before real traffic.
   - The page can't know what was bought, so never name the bump or the upsell as if everyone had them (if you must, only in a question: "Added [Bump]?").
   - Community: the channel's real picture, one button, and its QR code **on desktop only** (a phone can't scan itself).
   - Face photos in circles: set `photo_position` (e.g. `"50% 0"`) and look at the screenshot so the face isn't cut.

## The emails
1. One email per product: `main`, `bump`, and each upsell slug. GHL can't show a paragraph only to bump buyers, so separate emails are the only safe way.
2. **The main email goes to everyone.** It never names the bump or the upsell (the build fails if it does).
3. Links in the JSON: `[Open my course](login)` becomes GHL's one-click sign-in link, `[log in here](course)` uses `links.course`, `[Join](community)` uses `links.community`. Any key must exist in `links` (Rickey's uses `whatsapp`). An empty link becomes plain bold text, so **check every email again after the links are filled**. The sign-in link works for 24 hours; the first time it asks the buyer to choose a password.
4. Pattern: subject = the win plus the first step ("You're in. Here's Day 1"). Preview = what's inside. Then a numbered list of what they got with one link each, one action for today with the time it takes, the founder's first name, and a P.S. with a real way to get help.
5. `emails.from_name`: the founder. In the founder's voice. No badges, no "Congratulations on enrolling in our program": GHL sends its own messages like that unless they're turned off (GHL Funnel Playbook, Stage 10).
6. Look at `preview/emails.html`, then get the person's yes on each email.

## Done when
- [ ] Thank-you passes at both sizes; every link is filled or listed as open.
- [ ] Each product has its email; the person approved the texts and who they come from.
