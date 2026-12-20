# Spring-Kafka

Implementación en Spring Boot de cuatro patrones de mensajería con **Apache Kafka**. Cada patrón incluye diagrama (`patronN.png`), productor y suscriptores.

| Carpeta | Patrón |
|---|---|
| `Proyecto Patron 1 Publicador-Suscriptores` | Publicador / suscriptores (1 productor, 3 consumidores) |
| `Proyecto Patron 2 Mecanismo para vacir cola controlada` | Vaciado controlado de la cola |
| `Proyecto Patron 3 Escalamiento horizontal` | Escalamiento horizontal de consumidores |
| `Proyecto Patron 4 alamcenamiento DB` | Almacenamiento de mensajes en base de datos |

## Requisitos
- Java, Maven y un broker Kafka (ver `code-poc-test/docker-poc` para docker-compose).

## Ejecución
Levantar Kafka y luego, en cada subproyecto: `./mvnw spring-boot:run`.
