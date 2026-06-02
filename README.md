# Sistema de Gestión de Pedidos

Proyecto Spring Boot para integrar cuatro patrones de diseño en un flujo de pedidos: Strategy, Factory, Observer y Facade.

## Estructura

```text
src/main/java/com/empresa/pedidos/
├── PedidosApplication.java
├── dominio/
│   ├── Pedido.java
│   ├── TipoPedido.java
│   ├── EstadoPedido.java
│   ├── PedidoProcesadoEvent.java
│   └── puertos/
│       ├── RepositorioPedidos.java
│       ├── ProcesadorPedido.java
│       └── ServicioNotificacion.java
├── aplicacion/
│   ├── ServicioPedidos.java
│   └── ProcesadorPedidoFactory.java
├── infraestructura/
│   ├── persistencia/
│   │   ├── PedidoEntity.java
│   │   └── RepositorioPedidosJpa.java
│   └── notificaciones/
│       ├── NotificacionEmail.java
│       └── NotificacionLog.java
└── adaptadores/
    ├── procesadores/
    │   ├── ProcesadorPedidoEstandar.java
    │   ├── ProcesadorPedidoExpress.java
    │   └── ProcesadorPedidoInternacional.java
    ├── facade/
    │   └── FachadaPedidos.java
    └── rest/
        └── PedidoController.java
```

## Arquitectura

El diseño sigue una separación por capas con dependencia hacia adentro:

- Dominio: entidades, enums, eventos y puertos.
- Aplicación: orquesta el caso de uso y selecciona el procesador correcto.
- Infraestructura: persistencia JPA y listeners de notificación.
- Adaptadores: estrategias de cálculo, fachada y controlador REST.

### Justificación de los patrones

- Strategy: cada tipo de pedido encapsula su algoritmo de cálculo.
- Factory: la selección del procesador queda centralizada y desacoplada del caso de uso.
- Observer: la publicación de eventos desacopla las notificaciones del flujo principal.
- Facade: el controlador habla con una interfaz simple y no conoce la complejidad interna.

## Métricas esperadas

| Métrica | Antes | Después |
| --- | --- | --- |
| Cyclomatic Complexity del flujo principal | 4 | 1 |
| Cognitive Complexity del servicio principal | 6 | 0 |
| Dependencia directa a JavaMailSender | Sí | No |
| Dependencia directa a JPA Repository desde aplicación | Sí | No |
| Cobertura objetivo | No definida | Mayor al 80% |

## Pruebas

- `ProcesadorPedidosTest`: valida Strategy.
- `ProcesadorPedidoFactoryTest`: valida Factory.
- `NotificacionPedidoProcesadoTest`: valida Observer.
- `FachadaPedidosTest`: valida Facade.
- `PedidosIntegrationTest`: valida el flujo completo con `@SpringBootTest`.
- `ArquitecturaCapasTest`: valida reglas de dependencias con ArchUnit.

## Ejecución local

```bash
mvn clean package
```

```bash
mvn test
```

## SonarQube

Ejecuta el análisis cuando tengas SonarQube disponible:

```bash
mvn clean verify sonar:sonar -Dsonar.projectKey=pedidos-integrado -Dsonar.host.url=http://localhost:9000 -Dsonar.login=<token>
```

## Capturas PNG

La carpeta `capturas/` queda reservada para las evidencias del taller. Debes subir al menos 3 capturas de SonarQube en formato PNG.
