# Ontología EDINT de Sistemas de Vehículos Compartidos

[![Documentación](https://img.shields.io/badge/documentaci%C3%B3n-edint.es-blue)](https://edint.es/def/vehiculos-compartidos)
![Prefijo](https://img.shields.io/badge/prefijo-edintvehcom-informational)
[![Licencia](https://img.shields.io/badge/licencia-CC%20BY--SA%204.0-lightgrey)](LICENSE)

La ontología de sistemas de vehículos compartidos representa los datos de los sistemas públicos y privados de vehículos compartidos en las ciudades, tales como bicicletas, patinetes, coches, etc.


## Propósito y alcance de la ontología (purpose and scope of the ontology)

La ontología de vehículos compartidos representa los datos de sistemas de vehículos compartidos. Los modelos de sistemas representados incluyen: (1)  Basados en estaciones con sensores en sus anclajes y (2) Libres, es decir aquellos sistemas que permiten que el vehículo se encuentre en algún lugar de aparcamiento permitido y que son ubicados a través de sus datos geoespaciales. 
Además, se representan datos de los trayectos realizados por estos vehículos incluyendo el punto de origen y de destino.

## Prefijo y espacio de nombres de la ontología (Prefix and namespace of the ontology)

El prefijo de esta ontología es `edintvehcom` y se publica bajo el espacio de nombres https://edint.es/def/vehiculos-compartidos#

## Modelo conceptual de la ontología (Ontology conceptualization)

Modelo conceptual de vehículos y rutas

![Modelo conceptual de vehiculos](diagrams/diagrama-conceptual-vehiculos.png)

Modelo conceptual de estaciones, anclajes y sensores

![Modelo conceptual de estaciones](diagrams/diagrama-conceptual-estaciones.png)

## Estructura del repositorio (Repository structure)

El repositorio contiene los siguientes directorios:
| Carpeta | Descripción |
|--------|--------------|
| **diagrams/** | Contiene diagramas y otros recursos que representan el modelo conceptual de la ontología (por ejemplo, jerarquías de clases, relaciones). |
| **documentation/** | Contiene la documentación de la ontología y artefactos relacionados en formato HTML o dirigida a usuarios. |
| **kos/** | Contiene la implementación de vocabularios controlados o KOS, generalmente implementaciones SKOS en RDF.|
| **ontology/** | Contiene los archivos de implementación de la ontología en formatos como .owl, .rdf, .ttl o .jsonld |
| **requirements/** | Contiene todos los documentos utilizados para definir los requisitos de la ontología: ejemplos de datos, preguntas de competencia, requisitos funcionales, casos de uso, etc. |
| **shapes/** | Contiene las restricciones SHACL utilizadas para validar datos respecto a la ontología.  |

## Relación con ontologías anteriores (Relationship with previous ontologies)

Esta ontología sustituye a la ontología `http://vocab.ciudadesabiertas.es/def/transporte/bicicleta-publica`, desarrollada en el proyecto Ciudades Abiertas (repositorio [CiudadesAbiertas/vocab-transporte-bicicleta-publica](https://github.com/CiudadesAbiertas/vocab-transporte-bicicleta-publica)). La ontología anterior está deprecada: sus ficheros la marcan con `owl:deprecated` e indican, término a término, el término de esta ontología que lo sustituye (`dcterms:isReplacedBy`) o el más próximo (`rdfs:seeAlso`). Su URI se mantiene por compatibilidad, pero los datos nuevos deben usar esta ontología.

Las correspondencias entre ambas ontologías están en [`alignments/ontologia-anterior.ttl`](alignments/ontologia-anterior.ttl) (`skos:exactMatch` para equivalencias exactas y `skos:closeMatch` para aproximadas).

Esta ontología amplía el ámbito de la anterior, que solo cubría bicicletas públicas con estación, a cualquier vehículo compartido, con o sin estación.

*This ontology supersedes the deprecated ontology `http://vocab.ciudadesabiertas.es/def/transporte/bicicleta-publica`; the old one keeps its IRIs for backwards compatibility.*

## Mantenimiento del proyecto (Maintenance and evolution)

Para manejar las incidencias o mejoras sugeridas con respecto a la ontología, recomendamos seguir las guías proporcionadas en ([Issues Management](./ISSUES.md)) para generar una incidencia.

## Financiación (Funding)

Esta ontología ha sido desarrollada en el contexto del Espacio de Datos para las Infraestructuras Urbanas Inteligentes ([EDINT](https://edint.es/)). 

![Logos](./resources/EDINT_UE_V-Color.png)
