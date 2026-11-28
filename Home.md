# TinyTop Wiki

TinyTop es un monitor autohospedado y ligero para servidores. Recolecta métricas del sistema y sondea targets, persiste histórico en SQLite y expone un dashboard web, una TUI y una API JSON/Prometheus. Funciona como **un solo binario**, sin Prometheus ni servicios externos.

## Páginas

- [Instalación](Installation) — Linux, *BSD, Docker y compilación desde código.
- [Configuración](Configuration) — `config.toml`, variables de entorno, targets, alertas, notificaciones y auth.
- [API](API) — endpoints, formatos, exportación y Prometheus.
- [Operación y Troubleshooting](Operations) — systemd/rc.d, recarga, persistencia, seguridad y resolución de problemas.
- [Desarrollo](Development) — build, tests, calidad, hooks y convenciones.

## Estado actual

- Versión: **v1.1.0** (`Cargo.toml`)
- Rust: **1.88+**, edition 2024
- Plataformas: Linux y *BSD (FreeBSD/OpenBSD/NetBSD), Docker multi-arch
- DB: SQLite en WAL, con migraciones, rollups y pruning

## Enlaces

- [Repositorio](https://github.com/dev1lsconf/tinytop)
- [Releases](https://github.com/dev1lsconf/tinytop/releases)
- [CHANGELOG](https://github.com/dev1lsconf/tinytop/blob/master/CHANGELOG.md)
- [README](https://github.com/dev1lsconf/tinytop/blob/master/README.md)
