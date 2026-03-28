# Email Communication

El sistema usa `Nodemailer` y resuelve la configuración SMTP efectiva en este orden:

1. configuración persistida desde `ADMIN -> Masters -> Correo SMTP`
2. variables de entorno (`MAIL_*`)
3. fallback local a `mailpit:1025`

## Casos de uso de correo

- verificación de cuenta
- recuperación de contraseña
- MFA por correo
- prueba SMTP manual desde panel admin

## Entornos

- local: `Mailpit`
- cloud: SMTP externo como AWS SES vía SMTP
- tests backend: `jsonTransport`

## Observación actual

La configuración SMTP visible en la demo pública se resuelve actualmente desde `environment`, pero el panel admin ya permite inspeccionarla y sobrescribirla.
