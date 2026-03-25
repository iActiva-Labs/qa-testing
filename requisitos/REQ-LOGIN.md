# REQ-LOGIN: Autenticación de usuarios

**Prioridad**: Alta

## Descripción

El sistema debe permitir el acceso mediante email y contraseña.

## Reglas de negocio

- Email debe tener formato válido
- Contraseña mínimo 8 caracteres
- Máximo 3 intentos fallidos → bloqueo temporal (15 min)
- Sesión expira tras 30 minutos de inactividad
- Mensaje de error genérico (no revelar si el email existe)

## Campos del formulario

| Campo | Tipo | Obligatorio | Notas |
|-------|------|-------------|-------|
| Email | Input texto | Sí | Formato email válido |
| Contraseña | Input password | Sí | Mínimo 8 caracteres |
| Recordar sesión | Checkbox | No | Extiende sesión a 7 días |
| Olvidé mi contraseña | Enlace | — | Redirige a flujo de recuperación |
| Iniciar sesión | Botón | — | Deshabilitado si campos vacíos |

## Flujo principal

1. El usuario accede a la página de login
2. Introduce email y contraseña
3. Pulsa "Iniciar sesión"
4. El sistema valida las credenciales
5. Si son correctas, redirige al dashboard
6. Si son incorrectas, muestra mensaje de error genérico

## Flujo alternativo: bloqueo por intentos

1. El usuario introduce credenciales incorrectas 3 veces
2. El sistema bloquea el acceso durante 15 minutos
3. Se muestra mensaje indicando el bloqueo temporal
4. Tras 15 minutos, el contador se reinicia

## Requisitos de seguridad

- Las contraseñas no se transmiten en texto plano
- No se revela si el email está registrado o no
- El token de sesión se regenera tras cada login exitoso
- Los intentos fallidos se registran en log de auditoría
