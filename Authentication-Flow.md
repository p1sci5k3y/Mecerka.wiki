# Authentication Flow

1. User registers
2. Password hashed with Argon2
3. Optional MFA setup
4. Login:
   - Verify password
   - If MFA enabled → require TOTP
5. JWT issued
6. Token stored in memory (never localStorage)

Endpoints:

POST /auth/register
POST /auth/login
POST /auth/mfa/setup
POST /auth/mfa/verify
GET /auth/me
