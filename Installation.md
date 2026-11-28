# Instalación

Guía rápida de instalación por plataforma. Para detalles completos y troubleshooting, ver también [docs/INSTALLATION.md](https://github.com/dev1lsconf/tinytop/blob/master/docs/INSTALLATION.md) y [Requisitos](https://github.com/dev1lsconf/tinytop/tree/master/requirements).

## Requisitos comunes

- `tinytop` compatible con la arquitectura/libc del sistema.
- `config.toml` legible (`--config <ruta>` o `TINYTOP_CONFIG`).
- Directorio de `db_path` escribible (SQLite crea `.db`, `.db-wal`, `.db-shm`).
- Puerto TCP disponible (por defecto `9090`).
- CA/root certs recomendados para checks HTTPS.
- TTY solo para `--tui`.
- Opcionales best-effort: `ping` para `check_type=ping`, `openssl` para días de cert TLS.

## Docker

```bash
docker pull ghcr.io/dev1lsconf/tinytop:1.1.0
docker run -d --name tinytop \
  -p 9090:9090 \
  -v "$PWD/config.toml:/app/config.toml:ro" \
  -v "$PWD/data:/app/data" \
  -e TINYTOP_CONFIG=/app/config.toml \
  -e TINYTOP_DB_PATH=/app/data/tinytop.db \
  ghcr.io/dev1lsconf/tinytop:1.1.0
```

Docker Compose (desde el repo):

```bash
docker compose up -d --build
```

TUI en contenedor: `docker exec -it tinytop tinytop --tui --config /app/config.toml`.

## Linux

### Debian / Ubuntu (.deb amd64)

```bash
sudo apt-get update
sudo apt-get install -y sqlite3 libsqlite3-0 ca-certificates iputils-ping openssl
sudo dpkg -i tinytop_1.1.0_amd64.deb
sudo install -d -o tinytop -g tinytop /var/lib/tinytop
# editar /etc/tinytop/config.toml: db_path = "/var/lib/tinytop/tinytop.db"
tinytop --check-config --deep --config /etc/tinytop/config.toml
```

### RHEL / Fedora (.rpm x86_64)

```bash
sudo dnf install -y sqlite sqlite-libs ca-certificates iputils openssl
sudo rpm -i tinytop-1.1.0-1.x86_64.rpm
tinytop --check-config --deep --config /etc/tinytop/config.toml
```

### Tarball Linux (gnu/musl)

```bash
tar xzf tinytop-v1.1.0-linux-x86_64.tar.gz
cd tinytop-v1.1.0-linux-x86_64
ldd ./tinytop || true
./tinytop --check-config --deep --config ./config.toml
./tinytop --config ./config.toml
```

## *BSD

### FreeBSD (amd64)

```sh
pkg install sqlite3 ca_root_nss
# extraer tarball, instalar binario/config, crear usuario /var/db/tinytop
service tinytop configtest
service tinytop start
```

Plantilla: [`packaging/bsd/tinytop.rc.freebsd`](https://github.com/dev1lsconf/tinytop/blob/master/packaging/bsd/tinytop.rc.freebsd).

### OpenBSD (amd64, ej. 7.9)

```sh
pkg_add sqlite3
# extraer tarball, instalar binario/config
useradd -L daemon -s /sbin/nologin -d /var/empty -c "TinyTop daemon" _tinytop
install -d -o _tinytop -g _tinytop -m 0750 /var/db/tinytop
# config.toml: db_path = "/var/db/tinytop/tinytop.db"
rcctl enable tinytop
rcctl start tinytop
```

Si el binario precompilado falla por librerías/ABI en tu release, compila nativamente:

```sh
pkg_add rust sqlite3
cargo build --release --locked
```

### NetBSD (amd64)

```sh
pkg_add sqlite3 mozilla-rootcerts
/usr/sbin/mozilla-rootcerts install || true
# extraer tarball, instalar binario/config, crear /var/db/tinytop
```

## Compilar desde código

```bash
cargo build --release --locked
./target/release/tinytop --check-config --deep
./target/release/tinytop
```

Requisitos: Rust 1.88+ (edition 2024), cargo, compilador C, `pkg-config`, SQLite3 dev/lib.
