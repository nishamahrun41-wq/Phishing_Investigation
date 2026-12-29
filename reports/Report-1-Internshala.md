# Report 1: Internshala email

Observed:
- From: internshala.com
- Return-Path: amazonses.com (different from From)
- SPF: pass, DKIM: pass, DMARC: pass

Meaning:
- The Return-Path is different because Internshala sends its mail through
  Amazon's email service. That is normal.
- All three checks passed, so the email really came from Internshala.

Conclusion: This email is safe.
