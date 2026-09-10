# Ontología de Dispositivos Médicos de Alto Riesgo (MDR/IVDR)

Ontología OWL que modela información sobre dispositivos médicos de alto riesgo y de diagnóstico in vitro dentro del marco regulatorio europeo (Reglamentos **MDR** y **IVDR**), incluyendo fabricantes, clases de riesgo, incidentes notificados y acciones correctivas de seguridad (FSCA).

**Documentación navegable**: [`docs/index-en.html`](docs/index-en.html) — generada con [Widoco](https://github.com/dgarijo/Widoco).

## Propósito

Permitir el intercambio de información sobre dispositivos médicos entre fabricantes, autoridades regulatorias, hospitales y profesionales sanitarios de forma estructurada, sin ambigüedad y con trazabilidad.

Casos de uso contemplados:

- Un hospital consulta qué dispositivos de su inventario tienen incidencias activas o acciones correctivas en curso.
- Una agencia nacional agrega incidencias por fabricante, clase de riesgo o tipo de dispositivo.

## Preguntas que la ontología permite responder

- ¿Qué dispositivos están registrados y a qué clase de riesgo MDR/IVDR pertenecen?
- ¿Qué fabricante es responsable de cada dispositivo?
- ¿Qué incidentes están vinculados a un dispositivo y qué riesgos implican?
- ¿Qué acciones correctivas siguen activas y cuáles se han completado?

## Contenido del modelo

| Elemento | Cantidad |
|---|---|
| Clases | 31 |
| Propiedades de objeto | 9 |
| Propiedades de datos | 14 |
| Instancias | 45 |
| Reglas SWRL | 3 |
| Enlaces a DBpedia (`sameAs`) | 10 |

**Jerarquías principales**: `Device` (Active, Implantable, In Vitro Diagnosis, SingleUse), `Risk` (Material, Malfunction, Cybersecurity, Infection, Radiation, Software, Contamination, Diagnosis, Injury, Interference), `Incident` (Near Miss, Serious), `CorrectiveAction` (Recall, Safety Alert, In Situ Correction, User Notice), `RiskClass` (MDR, IVDR), `Manufacturer`, `CompetentAuthority`, `Country`.

Incluye restricciones de cardinalidad (por ejemplo, un fabricante tiene exactamente un correo de contacto), reglas SWRL para inferencia automática de tipos de dispositivo, y enlaces `owl:sameAs` a **DBpedia** para fabricantes y países.

## Tecnologías utilizadas

- **Protégé** — modelado de la ontología
- **OWL 2 / Turtle** — lenguaje de representación
- **SWRL** — reglas de inferencia
- **Pellet / HermiT** — razonamiento y validación de consistencia
- **Widoco** — generación de la documentación
- **WebVOWL** — visualización del grafo
- **FOOPS!** — evaluación de principios FAIR

## Validación

La ontología pasa la comprobación de consistencia con el razonador **Pellet** sin clases mal categorizadas ni contradicciones.

## Archivos

| Archivo | Descripción |
|---|---|
| [`docs/ontology.ttl`](docs/ontology.ttl) | Ontología en formato Turtle |
| [`docs/ontology.owl`](docs/ontology.owl) | Ontología en formato RDF/XML |
| `docs/` | Documentación HTML navegable, generada con Widoco |

## Contexto

Proyecto realizado en la asignatura *Representación del Conocimiento* del Grado en Ingeniería Informática (UOC). El enunciado original se ha omitido por respeto a la propiedad intelectual de la universidad; este repositorio contiene únicamente el modelo, la documentación generada y las decisiones de diseño propias.

---
**Autor**: Manuel Membrilla Martinez — [LinkedIn](https://www.linkedin.com/in/mmembrillam)
