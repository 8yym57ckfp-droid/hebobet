# EC PAY v44
- Persistent user dark theme across all user pages using localStorage theme key.
- Added dark theme styling for user app and admin panel.
- Admin panel has persistent theme toggle.
- Added team admin accounts with individual login, roles, password, email, and demo 2FA settings.
- Added admin Profileim page to change email, password, 2FA toggle and demo 2FA code.
- Demo accounts: admin@ecpay.local/Admin123! (2FA 123456), finance@ecpay.local/Finance123! (2FA 123456), support@ecpay.local/Support123!, content@ecpay.local/Content123!.
- This remains a static/localStorage demo; production auth must be server-side with secure password hashing, real TOTP, sessions, RBAC, recovery, audit logs and database storage.
