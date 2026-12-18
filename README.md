# lib-iot-client

Cliente WebSocket para dispositivos IoT (servicio de piletería)

**Estado: migrado desde el monorepo `gustagua`** — repo creado según la nomenclatura de [ADR-001](https://github.com/Gustagua/docs-organizacion/blob/main/docs/decisiones/ADR-001-multi-repo-capa-usuario-plataforma.md); el código y su historial vienen del monorepo original.

## Contexto

Parte del sistema [Gustagua](https://github.com/Gustagua). La arquitectura, los flujos y las decisiones viven en la [documentación de la organización](https://github.com/Gustagua/docs-organizacion).

- Antes: `packages/iot-client`. Opcional: solo para apps con IoT. El `iot-service` que el README del monorepo mencionaba **nunca existió en el código**.
- Stack: Dart (paquete `gustagua_iot_client`).

## Sin credenciales de dispositivos

El cliente no guarda credenciales de dispositivos en el código ni en los logs; las recibe por configuración. Hoy es un esqueleto de un solo commit.

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
