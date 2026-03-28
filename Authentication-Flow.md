# Authentication Flow

1. User registers
2. Password hashed with Argon2
3. Email verification required
4. Optional MFA bootstrap by email
5. Login:
   - verify password
   - if MFA enabled, require MFA completion
6. JWT issued in HttpOnly cookie
7. Frontend hydrates session with `/auth/me`

Endpoints:

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/forgot-password`
- `POST /auth/reset-password`
- `POST /auth/mfa/setup`
- `POST /auth/mfa/verify`
- `GET /auth/me`
