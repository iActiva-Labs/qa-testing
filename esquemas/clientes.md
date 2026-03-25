# Esquema: Clientes

## Campos

| Campo | Tipo | Obligatorio | Notas |
|-------|------|-------------|-------|
| id | Número | Sí | Autoincremental |
| nombre | Texto (100) | Sí | |
| apellidos | Texto (150) | Sí | |
| email | Texto (255) | Sí | Único |
| telefono | Texto (20) | No | Formato libre |
| empresa | Texto (200) | No | |
| fecha_alta | Fecha | Sí | Formato YYYY-MM-DD |
| activo | Booleano | Sí | Por defecto: true |

## Notas

- El email debe ser único por cliente
- El teléfono puede incluir prefijo internacional
- El nombre y apellidos pueden contener tildes, apóstrofes y guiones
