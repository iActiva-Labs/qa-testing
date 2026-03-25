# BUG-QA-001

**Reportado por**: soporte técnico (email del cliente)
**Fecha**: 2026-03-24
**Entorno**: Producción

---

## Descripción original (email de soporte)

> El cliente dice que no puede entrar. Ha probado con Chrome y Firefox. A veces le sale un error y a veces se queda la pantalla en blanco. Creo que es desde la última actualización del viernes. Adjunto captura pero no se ve bien.

## Información adicional recogida por teléfono

- Afecta a varios usuarios, no solo a uno
- No siempre falla: a veces funciona al segundo o tercer intento
- Un usuario reporta que le funcionó ayer por la noche pero hoy por la mañana no
- Otro usuario dice que en el móvil le funciona pero en el portátil no

## Logs del servidor (parcial)

```
[ERROR] 2026-03-24 09:14:22 - AuthService: timeout connecting to session store (redis:6379)
[WARN]  2026-03-24 09:14:23 - Fallback: using in-memory sessions
[ERROR] 2026-03-24 09:15:01 - AuthService: session not found for token abc123
[INFO]  2026-03-24 09:15:02 - AuthService: new session created for user admin@quental.es
[ERROR] 2026-03-24 09:17:45 - AuthService: timeout connecting to session store (redis:6379)
[ERROR] 2026-03-24 09:17:46 - AuthService: session not found for token def456
[WARN]  2026-03-24 09:18:00 - HealthCheck: redis connection unstable (3/10 checks failed)
[INFO]  2026-03-24 09:20:15 - AuthService: login successful for user maria.garcia@quental.es
[ERROR] 2026-03-24 09:22:33 - AuthService: timeout connecting to session store (redis:6379)
```

## Captura adjunta

(La captura muestra una pantalla en blanco con la URL del portal de clientes. No se aprecia mensaje de error.)
