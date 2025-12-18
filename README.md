# RÚBRICA – EXAMEN
**Puntaje total:** 50 puntos  

| Criterio | Descripción | Puntaje |
|--------|-------------|--------|
| Estructura obligatoria del proyecto | Respeta exactamente la estructura solicitada (`Examen/`, `docker-compose.yml`, `app/`, `Dockerfile`, `img/`) | 5 pts |
| Dockerfile (servicio web) | Dockerfile funcional para Node.js, la imagen construye sin errores | 8 pts |
| Servicio Web (Node.js) | La web levanta correctamente y responde por navegador/HTTP | 7 pts |
| Servicio Base de Datos | Servicio de base de datos definido y operativo | 5 pts |
| Healthcheck en BD | Healthcheck correctamente implementado y funcional | 7 pts |
| Dependencia entre servicios | Uso correcto de `depends_on` con condición de salud | 6 pts |
| Docker Compose | Archivo claro, coherente y sin errores de sintaxis | 6 pts |
| Ejecución en Linux por consola | Proyecto ejecuta completamente en entorno Linux solo por consola | 6 pts |
| **Total** |  | **50 pts** |

```text
Examen/
├── docker-compose.yml
│   ├── servicio: web
│   │   └── depends_on: bd
│   └── servicio: bd
│       └── healthcheck
└── app/
    ├── Dockerfile
    └── img/
```

```yaml
services:
  web:
    healthcheck:
    depends_on:
      - bd
  bd:
    healthcheck:

