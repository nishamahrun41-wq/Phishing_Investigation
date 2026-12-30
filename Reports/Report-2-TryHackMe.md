# Report 2: Your holiday watchlist (TryHackMe promotional email)

**Date:** 30 Dec 2026

**Observed (facts I saw):**
- From: tryhackme[.]com
- Return-Path: cio56239[.]tryhackme[.]com (a subdomain of tryhackme[.]com, so it belongs to the same domain as From)
- SPF: pass
- DKIM: pass
- DMARC: pass
- Links in the email: 62 found; (verified links from Hunt.io)
- IOCs: none found

**Meaning (what the facts show):**
- The sender's domain matches the Return-Path and all three checks passed, so the email was not forged.
- The Return-Path is a subdomain of tryhackme[.]com. The "cio" part appears to belong to customer[.]io, the email service I found in the email, which is a common setup for bulk senders.
- No warning was shown for the email or its links.

**Conclusion:** Low risk. This is a promotional email from TryHackMe, because the header checks pass and the domains match.

**Recommended action:** No action needed.

**What I checked myself:**
- I looked up customer[.]io, which was mentioned in the email. It is a tool businesses use to send automatic emails based on what users do.
- I checked the format of the Return-Path online to understand it.
