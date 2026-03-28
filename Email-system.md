# Sistema De Correo

El sistema usa `Nodemailer` y el SDK oficial de AWS para SES. La configuración efectiva de correo resuelve en este orden:

1. configuración persistida desde `ADMIN -> Masters`
2. variables de entorno (`MAIL_*`)
3. fallback local a `mailpit:1025`

Conectores soportados:

- `SMTP`
- `AWS SES`

## Casos de uso del correo

- verificación de cuenta
- recuperación de contraseña
- MFA por correo
- prueba manual del conector desde panel admin

## Entornos

- local: `Mailpit`
- cloud: `SMTP` externo o `AWS SES`
- tests backend: `jsonTransport`

## Observación actual

La configuración visible en la demo pública se resuelve actualmente desde `environment`, pero el panel admin ya permite inspeccionarla y sobrescribirla sin reexponer secretos guardados. Los secretos persistidos se almacenan cifrados y dependen de `SYSTEM_SETTINGS_MASTER_KEY` en producción.
