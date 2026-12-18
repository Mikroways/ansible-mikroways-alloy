# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es/1.1.0/) y
versionado semántico.

## [0.3.0] - sin publicar

Métricas de saturación y errores para dashboards de hosts con el método USE.
Cada host suma 17 series (más una por disco). Contador de errores de disco del
kernel, armado en el host, sin enviar logs.

### Agregado

- Collectors `pressure`, `vmstat` y `netstat` en `alloy_unix_collectors`.
- En la allowlist:
  - CPU: `node_procs_running`, `node_procs_blocked`,
    `node_context_switches_total` y `node_pressure_cpu_waiting_seconds_total`.
  - Memoria: `node_pressure_memory_waiting_seconds_total`,
    `node_pressure_memory_stalled_seconds_total`, `node_vmstat_pswpin`,
    `node_vmstat_pswpout`, `node_vmstat_pgmajfault` y `node_vmstat_oom_kill`.
  - Disco: `node_disk_io_time_weighted_seconds_total` y
    `node_pressure_io_waiting_seconds_total`.
  - Red: `node_netstat_Tcp_OutSegs`, `node_netstat_Tcp_RetransSegs`,
    `node_netstat_Tcp_InErrs`, `node_netstat_TcpExt_ListenOverflows`,
    `node_netstat_TcpExt_ListenDrops` y `node_netstat_Udp_InErrors`.
- Contador `loki_process_custom_disk_errors_total{device}` de errores de disco
  del kernel (`alloy_disk_errors_enabled`, encendido por defecto). Alloy lee el
  journal (solo `_TRANSPORT=kernel`), cuenta las líneas que matchean
  `alloy_disk_errors_regex` y las descarta: ninguna línea sale del host.
  Funciona con los logs apagados. Variables nuevas: `alloy_disk_errors_enabled`,
  `alloy_disk_errors_regex`, `alloy_disk_errors_max_age` (`1m`) y
  `alloy_disk_errors_max_idle_duration` (`8760h`).
- El usuario `alloy` se suma al grupo `systemd-journal` cuando el rol lee el
  journal (logs o contador).
- `90-self.alloy` se genera también con `alloy_self_monitoring_enabled: false`
  si el contador está encendido. En ese caso solo deja pasar el contador.
- Escenario de Molecule `errores-disco`.
- README: tabla de métricas por recurso (uso, saturación y errores) y sección
  "Errores de disco".

### Notas para actualizar

- Si el inventario pisa `alloy_unix_collectors`, hay que sumar `pressure`,
  `vmstat` y `netstat` para recibir las métricas nuevas.
- Sin PSI en el kernel (`/proc/pressure/`), las series `node_pressure_*` no
  llegan. El rol no falla.
- El contador de errores de disco está encendido por defecto. Para apagarlo:
  `alloy_disk_errors_enabled: false`.
- Si el inventario pisa `alloy_metrics_allowlist_items`, hay que sumar
  `loki_process_custom_disk_errors_total`.

### Pruebas

Cambio solo del CI y de Molecule. El rol no cambia.

- Pipelining en todos los escenarios: cada tarea corre en un solo `docker exec`.
- El CI corre `default` y `version` en un job por plataforma.
- `auth-bearer`, `auth-header`, `auth-oauth2` y `teleport` corren solo en
  Ubuntu 24.04. El código que cambia por distro (instalar, desinstalar y leer
  la versión) lo prueban `default`, `version`, `proxy` y `absent`.
- `errores-disco` inyecta los errores en `side_effect`. La espera de 5m cuenta
  desde la inyección.
- Cache de las colecciones de Ansible en el CI.

## [0.2.0] - 2026-10-23

Mejoras de la revisión de la 0.1.0 (LABSMW-38). Sin cambios de variables que
rompan inventarios existentes, salvo los asserts nuevos.

### Cambiado

- NTP: se vigila la unit que está corriendo; si ninguna corre, la primera
  instalada. Antes podía vigilar un chrony instalado y parado y dar una falsa
  alerta. Se suma `ntpsec.service` a las candidatas.
- journald: el label `unit` se normaliza (`session-N.scope` → `session.scope`,
  `run-*`, `user@N.service`, scopes de contenedores, `sshd@…`,
  `systemd-coredump@…`). Reglas en `alloy_logs_journal_unit_rewrites`.
- Units sin sufijo en `alloy_systemd_units` se toman como `.service`. La
  existencia se comprueba con `systemctl show`, así `.timer`, `.mount` e
  instancias de templates ya no dan un aviso falso. El collector de systemd ya
  no descarta `.mount` ni `.scope` pedidos.
- Las units se vigilan por su nombre canónico: pedir un alias
  (`sshd.service`, que en Ubuntu es `ssh.service`) ya no deja la unit sin
  métricas. La serie lleva el nombre canónico.
- Los avisos son warnings de Ansible (action plugin `mikroways_alloy_aviso`) y
  quedan en las custom stats `alloy_avisos`, visibles al final de la corrida
  con `ANSIBLE_SHOW_CUSTOM_STATS=true`.
- Ids de los archivos de log derivados de `name` o del `path`: reordenar
  `alloy_log_files` no pierde las posiciones de lectura. **Al actualizar desde
  0.1.0 cambian los ids**: cada archivo se vuelve a leer desde el final una vez
  (no se reenvía historial).
- Staging, backup de `conf.d` y la marca del textfile pasan a
  `/etc/alloy/.staging`, `/etc/alloy/.conf.d.prev` y
  `/etc/alloy/.textfile-created`, de root. Los de `/var/lib/alloy` se borran o
  migran.
- Las colecciones de las pruebas pasan de `meta/requirements.yml` a
  `molecule/requirements.yml`: Galaxy ya no las procesa para quienes consumen el
  rol.
- `robertdebock/galaxy-action` fijada por SHA (1.2.1).

### Corregido

- `--check` informaba `conf.d cambiaría: False` aunque la config fuera a
  cambiar.
- En la primera corrida, después del reinicio se mandaba además un reload por
  los secretos.
- Un paquete removido sin purgar (estado `rc`) se tomaba como instalado y el rol
  fallaba al habilitar el servicio. `absent` lo purga igual.
- `absent` solo borra el directorio de textfile si la marca es un archivo de
  root que nombra `alloy_textfile_directory`. La marca de la 0.1.0 vivía en el
  home de `alloy` y se seguía sin validar.

### Agregado

- Assert: `alloy_extra_labels` no puede pisar `cliente`, `entorno`, `host` ni
  `os`.
- Asserts de `alloy_log_files`: `path` obligatorio, `name` válido e ids sin
  repetir; y de `alloy_logs_journal_unit_rewrites`: `regex` y `replacement`.
- `tests/rol.yml`: render de ids, avisos visibles y empaquetado.

## [0.1.0] - 2026-10-23

Primera versión, solo Linux.

### Agregado

- Instalación de Alloy 1.21.1 desde el release de GitHub, con verificación de
  sha256, versión fija, `hold` en Debian/Ubuntu, mirror propio
  (`alloy_download_base_url`) y descarga en el controlador.
- Config en `/etc/alloy/conf.d/` generada en staging, validada con
  `alloy validate` y aplicada con `/-/reload`. Si Alloy no la carga, se
  restaura la anterior.
- Envío a Prometheus remote write y Loki push con auth `basic`, `bearer`,
  `header` u `oauth2`, por endpoint, con proxy y CA propia.
- Labels comunes `cliente`, `host`, `entorno` y `os` en todas las series y
  streams.
- Señales: métricas de host con allowlist, NTP, units de systemd, procesos,
  textfile (compatible con `mikroways.restic`), Teleport, logs de journald y de
  archivos filtrados por nivel, y self-monitoring.
- Desinstalación limpia con `alloy_state: absent`.
- Molecule con receptor falso (8 escenarios) y GitHub Actions con publicación
  en Galaxy.
