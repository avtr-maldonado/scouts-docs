# Documentación de entrega y cierre · Scouts de México (ASMAC)

Este repositorio es el espacio de trabajo de Avattar IT Solutions para la documentación de los aplicativos desarrollados
para la **Asociación de Scouts de México, A.C. (ASMAC)**. Se usa como agente para:

1. Actualizar la documentación previa del proyecto, que quedó desfasada por cambios durante el desarrollo y usa un
   formato antiguo de plantilla.
2. Documentar cosas nuevas para Scouts de México (nuevas funciones, nuevos procesos, nuevos entregables).
3. Producir el **paquete de entrega**: varios PDF con la marca Avattar y un **HTML portable** (`index.html` dentro de un ZIP)
   que funciona como gestor para localizar los documentos.

## Antes de cualquier tarea
- Lee [base-conocimiento/README.md](base-conocimiento/README.md) y los archivos que apliquen al tema.
- Revisa [base-conocimiento/pendientes.md](base-conocimiento/pendientes.md): si la tarea depende de un dato pendiente,
  pregúntalo; no lo supongas.

## Reglas del proyecto
- **Nombres del cliente y de las aplicaciones sin censurar.** Esta documentación se entrega a ASMAC, así que se puede escribir
  «Scouts de México», «ASMAC», «ExplorApp», «CarpetApp» y la URL pública de CarpetApp. Esta excepción la decidió el responsable
  del proyecto en Avattar y aplica **solo** a este repositorio y a este cliente.
- **Nunca** escribas en documentos ni en la base de conocimiento contraseñas, llaves de API, tokens, cadenas de conexión,
  service keys de Supabase, IPs internas ni credenciales. Si aparecen en una fuente, refiérelas como «la credencial» y recomienda
  rotarla.
- **Un solo cliente.** No mezcles información de otros clientes de Avattar.
- **Nada inventado.** No inventes funciones, cifras, fechas, versiones, tecnologías ni decisiones. Todo dato nuevo
  lleva su fuente. Distingue *hecho* (dicho por una fuente), *supuesto* (marcado como tal) y *recomendación*.
- **Marca:** todo documento o pieza visual usa la skill `marca-avattar` (sistema AVATTAR IT SOLUTIONS v4). Cárgala antes de
  generar cualquier PDF, Word o el portal HTML. Voz: español de México, de usted en documentos para el cliente;
  en manuales de una app, la voz de la app.
- **Fuente Clash Display:** se incrusta en los PDF, pero sus archivos `.otf` **no** se entregan al cliente. El HTML del ZIP
  usa Rubik (respaldo de la marca, licencia libre).
- **Revisión humana:** todo entregable para ASMAC lo revisa una persona de Avattar antes de enviarse. Recuérdalo al entregar.

## Estructura
```
base-conocimiento/  # contexto del cliente, aplicaciones, arquitectura, glosario, decisiones y pendientes
fuentes/            # documentación previa y material de origen, tal como llegó (solo lectura)
docs/               # un folder por documento entregable: NN-nombre/doc.md (contenido en Markdown)
portal/             # plantilla del HTML gestor de documentos
build/              # scripts: .md → PDF verificado → portal → ZIP
entregable/         # salida generada (no se versiona)
```

## Mantener la base de conocimiento
- Cuando llegue información nueva, actualiza el archivo del tema, cita la fuente y la fecha
  (p. ej. «Fuente: minuta del 12/03/2026» o «Fuente: responsable del proyecto, 09/12/2026»).
- Si la información resuelve un pendiente, quítalo de `pendientes.md` y pásalo al archivo del tema.
- Si contradice algo registrado, no lo sobrescribas en silencio: anota el cambio en `decisiones.md` (qué cambió, cuándo, fuente).
- Cuando un documento previo en `fuentes/` contradiga la base de conocimiento, gana la información más reciente con fuente;
  anota la diferencia, porque es justo lo que hay que corregir en la documentación de entrega.
