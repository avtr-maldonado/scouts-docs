# CarpetApp · App web para adultos

| Dato | Valor | Fuente |
|---|---|---|
| Tipo | Aplicación web | Responsable del proyecto, 09/12/2026 |
| Usuarios | Adultos: secciones Scouters y Dirigentes | Ídem |
| Tecnología actual | Next.js | Ídem |
| Tecnología original | FlutterFlow (después se migró a Next.js; ver [decisiones.md](../decisiones.md)) | Ídem |
| Hospedaje | Servidores de ASMAC | Ídem |
| URL | https://app.scouts.org.mx/ | Ídem |
| Base de datos | Supabase self-hosted en la infraestructura de ASMAC, compartida con ExplorApp | Ídem |
| Origen de los datos de scouts | Sincronizados desde las bases de ASMAC por el [ETL](etl.md) | Ídem |

> La documentación previa probablemente describe la versión en FlutterFlow. Revisar y actualizar todo lo que dependa
> de la tecnología: arquitectura, despliegue, operación y requisitos.

## Por confirmar
- Funciones principales y módulos.
- Fecha y motivo de la migración a Next.js, y si cambió algo funcional.
- Forma de despliegue en los servidores de ASMAC (contenedor, servicio Node, proxy inverso, etc.).
- Ambientes (desarrollo, pruebas, producción) y sus URL.
- Método de inicio de sesión y roles.
- Ubicación del repositorio de código y quién queda como dueño.
