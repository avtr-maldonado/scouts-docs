# Base de conocimiento · Scouts de México (ASMAC)

Índice del contexto del proyecto. Cada archivo indica la fuente de sus datos.

| Archivo | Contenido |
|---|---|
| [cliente.md](cliente.md) | ASMAC, sus miembros y cómo se agrupan (jóvenes y adultos) |
| [aplicaciones/explorapp.md](aplicaciones/explorapp.md) | App móvil para scouts jóvenes |
| [aplicaciones/carpetapp.md](aplicaciones/carpetapp.md) | App web para adultos |
| [aplicaciones/etl.md](aplicaciones/etl.md) | Sincronización de datos de ASMAC hacia la base de las apps |
| [arquitectura.md](arquitectura.md) | Cómo se conectan los tres aplicativos y la base de datos compartida |
| [glosario.md](glosario.md) | Términos del cliente y del proyecto |
| [decisiones.md](decisiones.md) | Cambios y decisiones relevantes durante el proyecto |
| [pendientes.md](pendientes.md) | Datos que faltan; no se suponen, se preguntan |
| [entregables.md](entregables.md) | Inventario de documentos del paquete de cierre |

## Resumen en un párrafo
Avattar desarrolló para la Asociación de Scouts de México (ASMAC) tres aplicativos: **ExplorApp**, app móvil nativa para
scouts jóvenes, hecha en FlutterFlow y publicada en App Store y Google Play; **CarpetApp**, app web para adultos, hecha
primero en FlutterFlow y migrada después a Next.js, publicada en servidores de ASMAC en https://app.scouts.org.mx/; y un
**ETL**, desplegado en servidores de ASMAC, que sincroniza la información de los scouts desde las bases de datos de ASMAC
hacia la base de datos de las aplicaciones. ExplorApp y CarpetApp comparten esa base de datos: un **Supabase self-hosted**
en la infraestructura de ASMAC.

Fuente: responsable del proyecto en Avattar, 09/12/2026.
