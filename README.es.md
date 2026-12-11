[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextCollect

## Propósito

NextCollect obtiene datos automáticamente de fuentes autorizadas en intervalos configurados y registra las observaciones con su procedencia. Facilita conjuntos históricos fiables para el análisis y los informes centrados en las personas y reduce la recopilación manual repetitiva.

**Fuente autorizada → recopilación programada → validación y normalización → almacenamiento idempotente → registro de ejecución y supervisión.**

## Alcance propuesto

- Definir por institución la fuente, el conector, la programación (intervalo o calendario), la zona horaria, los campos permitidos, el destino, la persona responsable y la política de conservación.
- Consultar API, bases de datos o archivos aprobados con conectores versionados y de privilegios mínimos. Conservar marca de tiempo de origen y de recopilación, identificador de fuente, ID de ejecución y versión de esquema.
- Validar registros; guardar los válidos sin duplicados en reintentos; conservar instantáneas históricas o registros incrementales según la política. Registrar ventanas perdidas, errores y resultados de reintentos; permitir reproducir o recuperar datos de forma controlada.
- Mostrar estado de ejecución, última recopilación exitosa y actualidad de los datos. Notificar al personal responsable si persisten fallos. Nunca incluir credenciales en código, registros ni exportaciones.

## Límites entre módulos

NextCollect gestiona trabajos programados, puntos de control e historial de recopilación. NextIntegration gestiona conectores reutilizables; NextData, la gobernanza de datos estructurados y los esquemas; NextStorage, archivos y objetos. NextForm gestiona formularios enviados por personas, no consultas periódicas. NextConfig mantiene la configuración institucional; NextID/NextRole autorizan personas e identidades de servicio; NextLog/NextMonitor y NextAudit brindan supervisión y evidencia de auditoría independiente.

## Criterios de aceptación (propuestos)

Usar datos sintéticos o expresamente autorizados para demostrar recopilación en el intervalo configurado, metadatos correctos de hora y procedencia, reintentos idempotentes, recuperación tras interrupciones de la fuente, validación y cuarentena, aislamiento entre entornos, acceso autorizado y conservación efectiva. Comparar esfuerzo manual y actualidad con una línea base fijada de antemano. Implementar no equivale a demostrar beneficios para las personas.

- **Repositorio independiente del producto:** [NextCollect](https://github.com/human-centered-computing/nextcollect)
- [Especificación del marco](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextCollect/README.md) · [Catálogo del marco](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md) · [Análisis de NextRoadmap](https://github.com/human-centered-computing/nextroadmap/tree/main/NextCollect)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextLog](https://github.com/human-centered-computing/nextlog) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextAudit](https://github.com/human-centered-computing/nextaudit) · [NextForm](https://github.com/human-centered-computing/nextform)

**Estado:** espacio privado de documentación y planificación. Crear el repositorio no autoriza ni acredita un recolector en funcionamiento, planificador, fuente conectada, trabajo periódico, recopilación de producción o despliegue.
