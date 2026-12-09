# Arquitectura general

Fuente: responsable del proyecto en Avattar, 09/12/2026. Solo incluye lo confirmado; lo demás está en
[pendientes.md](pendientes.md).

```mermaid
flowchart LR
  subgraph ASMAC["Infraestructura de ASMAC"]
    BD[("Bases de datos de ASMAC")]
    ETL["ETL"]
    SB[("Supabase self-hosted<br/>base compartida")]
    WEB["CarpetApp · Next.js<br/>app.scouts.org.mx"]
  end
  BD -->|sincroniza datos de scouts| ETL --> SB
  WEB <--> SB
  MOVIL["ExplorApp · FlutterFlow<br/>App Store / Google Play"] <--> SB
  JOV(["Jóvenes<br/>Manada · Tropa · Comunidad · Clan"]) --> MOVIL
  ADU(["Adultos<br/>Scouters · Dirigentes"]) --> WEB
```

## Componentes
| Componente | Dónde vive | Papel |
|---|---|---|
| Bases de datos de ASMAC | Infraestructura de ASMAC | Fuente de la información de los scouts |
| ETL | Servidores de ASMAC | Lleva la información de los scouts a Supabase |
| Supabase self-hosted | Infraestructura de ASMAC | Base de datos compartida por ExplorApp y CarpetApp |
| CarpetApp | Servidores de ASMAC (https://app.scouts.org.mx/) | App web para adultos |
| ExplorApp | Dispositivos de los usuarios; se distribuye por App Store y Google Play | App móvil para jóvenes |

## Notas
- Las flechas de lectura y escritura de las apps hacia Supabase son un **supuesto**: se sabe que la comparten, pero no
  qué operaciones hace cada una.
- Al documentar, no pongas IPs, nombres de servidores internos ni credenciales.
