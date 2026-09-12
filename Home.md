# Inicio

## Registraduría Taller de Pruebas de Integración y Sistema

**Registraduría** es un sistema pequeño que simula el registro de votantes: recibe los datos de una persona, valida si es elegible para votar (viva, mayor de edad, con un id válido y no registrada previamente) y persiste el resultado. Un segundo servicio, **certificados**, consulta a Registraduría para saber si puede emitir un certificado de votación para una persona dada.

El propósito de este taller no es el dominio en sí (es deliberadamente simple), sino usarlo como caso de estudio para practicar **los distintos niveles de prueba automatizada**: unitarias con dobles de prueba, de integración contra una base de datos real, de sistema a través de HTTP, contract testing entre dos servicios, y pruebas contra un motor de base de datos productivo con Testcontainers.

### Arquitectura en una frase

El proyecto sigue **arquitectura limpia**: el dominio y las reglas de negocio no dependen de Spring, HTTP ni JDBC — son esos detalles los que dependen del dominio. Esto es lo que permite probar la misma regla de negocio con un mock, con H2, o con PostgreSQL real, sin cambiar una línea del caso de uso. Ver la página **[Arquitectura limpia](Arquitectura-limpia)** para el detalle.

### Qué vas a encontrar en este Wiki

El proyecto sigue **arquitectura limpia**: el dominio y las reglas de negocio no dependen de Spring, HTTP ni JDBC — son esos detalles los que dependen del dominio. Esto es lo que permite probar la misma regla de negocio con un mock, con H2, o con PostgreSQL real, sin cambiar una línea del caso de uso. Ver la página **[Arquitectura limpia](3.-Arquitectura-limpia)** para el detalle.

### Qué vas a encontrar en este Wiki

| Página | Contenido |
|---|---|
| [Tipos de pruebas](2.-Tipos-de-pruebas) | Unitaria vs integración vs sistema: qué verifica cada una y cuándo usarlas |
| [Arquitectura limpia](3.-Arquitectura-limpia) | Las 4 capas del proyecto y cómo se relacionan |
| [Pruebas de Integración con H2](4.-Pruebas-de-Integración-con-H2) | Por qué H2, ejemplo AAA, casos cubiertos |
| [Pruebas con Mockito](5.-Pruebas-con-Mockito) | Dobles de prueba, when/verify/never |
| [Pruebas de Sistema HTTP](6.-Pruebas-de-Sistema-HTTP) | TestRestTemplate, endpoints y respuestas |
| [Testcontainers y divergencia H2/PostgreSQL](7.-Testcontainers-y-divergencia-H2-PostgreSQL) | Por qué H2 no basta, ejemplo real de divergencia |
| [Contract Testing con Pact](8.-Contract-Testing-con-Pact) | El problema que resuelve, flujo consumidor→proveedor |
| [Cobertura JaCoCo](9.-Cobertura-JaCoCo) | Cobertura real por paquete |
| [Matriz de pruebas](10.-Matriz-de-Pruebas-—-Registraduría) | Los 34 casos de prueba, con entrada/salida esperada |
| [Gestión de defectos](11.-Registro-de-Defectos-—-Taller-de-Pruebas-de-Integración-y-Sistema) | El defecto detectado, con evidencia |
| [Conclusiones y reflexión](12.-Conclusiones-y-reflexión) | Reflexión final del taller |

### Integrantes

- David Carvajal — davidcave@unisabana.edu.co
