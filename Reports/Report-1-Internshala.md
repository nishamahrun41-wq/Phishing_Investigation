# Report 1: Internshala email

**Date:** 29 Dec 2026

**Observed (facts I saw):**
- From: internshala[.]com
- Return-Path: amazonses[.]com (different from From)
- SPF: pass
- DKIM: pass
- DMARC: pass
- Suspicious links or files: none checked

**Meaning (what the facts show):**
- Internshala sends emails through Amazon's email service, so a different Return-Path is normal.
- All three checks passed, so the email was not forged.
- Passing checks do not prove the content is harmless.

**Conclusion:** Low risk. This looks like a real Internshala email.

**Recommended action:** None needed.

**What I checked myself:** I read the From, Return-Path, SPF, DKIM and DMARC in Gmail's "Show original".
