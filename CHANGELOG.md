# Changelog

## 1.0.1

- Verify Email and the connection test call the MailProbe API at its own address, `https://api.mailprobe.dev`. The previous address, `https://mailprobe.dev/api/v1`, keeps working: Zaps and connections need no change.

## 1.0.0

- First version: Verify Email (create/verify_email) checks in real time whether an email address exists and can receive mail, without sending any email, and returns its status, score and flags. The connection asks for a MailProbe API key.
