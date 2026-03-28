# Flujo De Autenticación

1. La persona usuaria se registra.
2. La contraseña se hashea con Argon2.
3. Se exige verificación por correo.
4. El alta de MFA por correo es opcional.
5. En el login:
   - se verifica la contraseña
   - si MFA está activa, se exige completar MFA
6. El backend emite JWT en cookie HttpOnly.
7. El frontend hidrata la sesión con `/auth/me`.

Endpoints principales:

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/forgot-password`
- `POST /auth/reset-password`
- `POST /auth/mfa/setup`
- `POST /auth/mfa/verify`
- `GET /auth/me`
