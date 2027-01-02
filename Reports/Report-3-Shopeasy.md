# Report 3: Urgent: Your account will be closed (practice email)

**Date:** 02 Jan 2027
**Note:** This was a simulated practice email, not a real incident.

**Observed (facts I saw):**
- From: "ShopEasy Support" support[@]shopeasy-secure[.]com (the real company domain is shopeasy[.]com)
- Return-Path: bounce[@]mailer-x91[.]example (different from From)
- Reply-To: helpdesk847[@]mail-inbox[.]example (a third, different domain)
- SPF: fail (203[.]0[.]113[.]57 is not permitted to send for shopeasy-secure[.]com)
- DKIM: none
- DMARC: fail
- Link text: www[.]shopeasy[.]com/verify
- Real link destination: hxxp[://]shopeasy-secure[.]com[.]verify-login[.]example/confirm
- Attachment: Invoice_4471.html (not opened)
- Greeting: "Dear Customer" (no name)
- IOCs: shopeasy-secure[.]com, verify-login[.]example, mail-inbox[.]example, mailer-x91[.]example, 203[.]0[.]113[.]57, Invoice_4471.html

**Meaning (what the facts show):**
- The sender domain is a lookalike of shopeasy[.]com, with the extra word "secure".
- From, Return-Path and Reply-To point to three different domains.
- SPF and DMARC failed and DKIM is missing, so the sender could not be verified.
- Read from right to left, the link destination ends in verify-login[.]example, so it belongs to someone else. The shopeasy-secure[.]com at the front is a trick.
- The email creates urgency ("closed in 24 hours") and uses a generic greeting, both common in phishing.
- An HTML attachment is a common way to show a fake login page.

**Conclusion:** Phishing, because the sender is a lookalike domain, the authentication checks failed, the link goes to a different domain, and the message uses urgency. The likely goal is to steal the customer's login details.

**Recommended action:**
- Do not click the link or open the attachment.
- Escalate to a senior analyst.
- Block the sender domain, the link domain and the IP.
- Search other mailboxes for the same email and delete it.
- If anyone clicked or opened the attachment, reset their password and check for unusual logins.
- Advise the customer to delete the email and report it.

**What I checked myself:**
- I compared the sender domain with the real company domain.
- I read the real link destination from right to left.
- I looked up what SPF, DKIM and DMARC mean.
