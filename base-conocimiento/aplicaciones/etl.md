# ETL · Sincronización de datos de scouts

| Dato | Valor | Fuente |
|---|---|---|
| Función | Sincroniza la información de los scouts desde las bases de datos de ASMAC hacia la base de datos de ExplorApp y CarpetApp | Responsable del proyecto, 09/12/2026 |
| Destino | Supabase self-hosted en la infraestructura de ASMAC (base compartida por ambas apps) | Ídem |
| Despliegue | Servidores de ASMAC | Ídem |

## Por confirmar
- Tecnología o lenguaje del ETL.
- Bases de datos de origen en ASMAC (motor y sistema al que pertenecen).
- Qué información sincroniza (entidades: scouts, grupos, secciones, etc.).
- Dirección: hoy se sabe que va de ASMAC hacia Supabase; confirmar si también escribe de regreso.
- Frecuencia o disparador (programado, manual, en tiempo real) y forma de ejecución (cron, servicio, contenedor).
- Manejo de errores, bitácoras y cómo se vuelve a ejecutar una carga fallida.
- Ubicación del repositorio de código y quién lo opera.
