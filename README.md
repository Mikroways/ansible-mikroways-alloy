# mikroways.alloy

Rol de Ansible que instala [Grafana Alloy](https://grafana.com/docs/alloy/) en
hosts Linux y lo configura para enviar por push métricas y logs a un endpoint
configurable. Por defecto el endpoint es el gateway de ingesta de Mikroways,
pero el rol no sabe qué backend hay detrás: sirve igual para enviar directo a
Grafana Cloud o a cualquier Prometheus/Loki con remote write y push.

Qué envía:

- **Métricas de host** (node exporter integrado): CPU, carga, memoria, disco,
  filesystem, red, uptime y **NTP** (`timex`). Alcanzan para un dashboard con
  el método USE (uso, saturación y errores); ver
  [Métricas de host](#métricas-de-host-método-use).
- **Estado de servicios** de systemd que tienen que estar activos y de
  **procesos** que no son units.
- **Textfile collector** en `/var/lib/node_exporter`, el mismo directorio que usa
  `mikroways.restic` para publicar sus métricas de backup.
- **Teleport**: si el host tiene `teleport.service`, vigila el servicio y, si el
  agente expone `diag_addr`, sus métricas (`process_state`).
- **Logs** de journald y de archivos, filtrados en el agente a warning/error
  (configurable).
- **Self-monitoring** de Alloy, para detectar cuando deja de enviar.

Todo lo que se envía pasa por una allowlist de métricas, para cuidar la
cardinalidad y no pasarse del free tier. Todas las series y streams llevan los
labels `cliente`, `host`, `entorno` y `os`.

## Requisitos

- ansible-core 2.19 o superior.
- Hosts soportados: Debian 11, 12 y 13; Ubuntu 20.04, 22.04 y 24.04; RHEL,
  Rocky, AlmaLinux y Oracle Linux 8, 9 y 10; Amazon Linux 2023 (sin CI).
- **Ubuntu 20.04** trae Python 3.8, que ansible-core 2.20 o superior no maneja.
  Para esos hosts, el playbook tiene que usar ansible-core 2.19.
- **EL8** (RHEL/Rocky/Alma/Oracle 8) trae Python 3.6, que ninguna versión
  soportada de ansible-core maneja. Hay que instalar `python3.11` (está en
  AppStream: `dnf install python3.11`) y definir
  `ansible_python_interpreter: /usr/bin/python3.11` para esos hosts.
- Salida HTTPS desde el host hasta el endpoint (directa o por proxy) y hasta
  GitHub para bajar el paquete (o ver `alloy_download_on_controller` y
  `alloy_download_base_url`).

## Instalación

```yaml
# requirements.yml
roles:
  - name: mikroways.alloy
    version: 0.3.0
```

```bash
ansible-galaxy install -r requirements.yml
```

## Cómo funciona

- **Instalación:** baja el `.deb` o el `.rpm` del
  [release de GitHub](https://github.com/grafana/alloy/releases) de la versión
  fijada en `alloy_version`, verifica su sha256 contra el `SHA256SUMS` del
  release y lo instala. No agrega repos de Grafana al host: un `apt upgrade` o
  `dnf upgrade` no cambia la versión. En Debian/Ubuntu, además, el paquete queda
  en `hold`. El paquete descargado se borra después de instalar.
- **Config:** un archivo `.alloy` por señal en `/etc/alloy/conf.d/`. El rol
  primero los genera en `/etc/alloy/.staging/` (de root, fuera del home del
  usuario `alloy`) y valida el conjunto con
  `alloy validate`. Si valida, respalda `conf.d/`, sincroniza y aplica la config
  con `/-/reload` (o arranca el servicio). **Si Alloy no carga la config
  nueva, el rol restaura la anterior y falla:** una config inválida nunca deja al
  host sin enviar.
- **Secretos:** van en `/etc/alloy/secrets/` (`root:alloy`, `0640`) y la config
  los lee por ruta. Nunca están en el archivo de config ni en la salida de
  Ansible (`no_log`).
- **Avisos:** lo que el rol no corrige pero conviene mirar (una unit pedida que
  no existe, un log que `alloy` no puede leer, un repo de Grafana configurado,
  Grafana Agent corriendo, TLS sin verificar) sale como `[WARNING]` de Ansible,
  con el host. Para verlos juntos al final de una corrida en lote, después del
  `PLAY RECAP`, activá las custom stats:
  `ANSIBLE_SHOW_CUSTOM_STATS=true ansible-playbook …` (o
  `show_custom_stats = true` en `ansible.cfg`). Quedan bajo `alloy_avisos`, por
  host. Con `display_ok_hosts = false` el `[WARNING]` en línea no se ve, pero
  las custom stats sí.

## Métricas de host (método USE)

El rol envía estas series para cada recurso. Todas pasan por
`alloy_metrics_allowlist_items`.

| Recurso | Uso | Saturación | Errores |
| ------- | --- | ---------- | ------- |
| CPU | `node_cpu_seconds_total` | `node_load1/5/15`, `node_procs_running`, `node_procs_blocked`, `node_context_switches_total`, `node_pressure_cpu_waiting_seconds_total` | — |
| Memoria | `node_memory_*_bytes` (incluye swap) | `node_pressure_memory_waiting_seconds_total`, `node_pressure_memory_stalled_seconds_total`, `node_vmstat_pswpin`, `node_vmstat_pswpout`, `node_vmstat_pgmajfault` | `node_vmstat_oom_kill` |
| Disco | `node_disk_io_time_seconds_total`, `node_disk_(read\|written)_bytes_total`, `node_filesystem_*` | `node_disk_io_time_weighted_seconds_total`, `node_pressure_io_waiting_seconds_total` | `loki_process_custom_disk_errors_total` (ver "Errores de disco") |
| Red | `node_network_(receive\|transmit)_bytes_total` | `node_netstat_Tcp_RetransSegs` / `node_netstat_Tcp_OutSegs` (% de retransmisiones), `node_netstat_TcpExt_ListenOverflows`, `node_netstat_TcpExt_ListenDrops`, `node_network_*_drop_total` | `node_network_*_errs_total`, `node_netstat_Tcp_InErrs`, `node_netstat_Udp_InErrors` |

El uptime sale de `time() - node_boot_time_seconds`.

- **PSI:** las series `node_pressure_*` necesitan un kernel 4.20 o superior con
  `CONFIG_PSI` (en RHEL/Rocky 8 hay que agregar `psi=1` a la línea de comandos
  del kernel). Si el host no tiene `/proc/pressure/`, esas series no llegan y
  el resto sigue igual: el rol no falla.

## Errores de disco

El node exporter no tiene una métrica de errores de disco. El rol la arma en
el host con `alloy_disk_errors_enabled` (encendido por defecto):

1. Alloy lee el journal, solo las entradas con `_TRANSPORT=kernel`.
2. Cuenta las líneas que matchean `alloy_disk_errors_regex`: `I/O error`,
   `blk_update_request`, `Buffer I/O error`, `EXT4-fs error`, `XFS .*error` y
   los timeouts de `nvme` y `ata`.
3. Descarta todas las líneas. **Ninguna línea de log sale del host.**
4. Manda solo el contador `loki_process_custom_disk_errors_total`, con un solo
   label propio: `device` (`sda`, `sdb1`, `dm-0`, `nvme0`, `ata1.00`). Nunca
   lleva el mensaje ni el sector. Si la línea no nombra un device, la serie no
   tiene `device`.

Condiciones:

- Funciona con `alloy_logs_journal_enabled: false`. El rol suma el usuario
  `alloy` al grupo `systemd-journal` para leer el journal.
- El contador sale por el `/metrics` de Alloy (`90-self.alloy`). Con
  `alloy_self_monitoring_enabled: false`, el rol igual scrapea ese `/metrics`,
  pero solo deja pasar el contador.
- Una serie sin errores nuevos no desaparece:
  `alloy_disk_errors_max_idle_duration` vale `8760h` (el default de Alloy es
  `5m`).
- En la primera corrida no se cuentan errores viejos:
  `alloy_disk_errors_max_age` vale `1m`.
- La serie de un device aparece con el primer error, ya en `1`, y vuelve a
  empezar si Alloy se reinicia. `increase()` no ve ese primer error. Para la
  alerta, usá por ejemplo:
  `increase(loki_process_custom_disk_errors_total[15m]) > 0 or (loki_process_custom_disk_errors_total unless loki_process_custom_disk_errors_total offset 15m)`.

## Variables

Las obligatorias con `alloy_state: present` son `alloy_labels_cliente`,
`alloy_labels_entorno` y `alloy_metrics_url` (y `alloy_logs_url` si hay logs
encendidos). El rol falla con un mensaje claro si falta alguna.

| Variable | Default | Descripción |
|---|---|---|
| `alloy_state` | `present` | `present` instala y configura; `absent` desinstala todo. |
| `alloy_version` | `1.21.1` | Versión fija de Alloy. `latest` no se acepta. |
| `alloy_download_base_url` | release de GitHub | Base de descarga; para un mirror interno con la misma estructura de rutas. |
| `alloy_download_on_controller` | `false` | Bajar el paquete en el controlador y copiarlo. |
| `alloy_metrics_url` | `""` | URL de Prometheus remote write. |
| `alloy_logs_url` | `""` | URL de Loki push. |
| `alloy_auth` | `{type: none}` | Auth común: `none`, `basic`, `bearer`, `header` u `oauth2` (ver ejemplos). |
| `alloy_metrics_auth` / `alloy_logs_auth` | `{}` | Campos que pisan `alloy_auth` para un solo endpoint. |
| `alloy_proxy_url` / `alloy_no_proxy` | `""` | Proxy de salida para los endpoints, el `token_url` y la descarga. |
| `alloy_tls_ca_pem` / `alloy_tls_ca_file` | `""` | CA propia, como PEM o como ruta en el host. |
| `alloy_tls_insecure_skip_verify` | `false` | No verificar el certificado (solo pruebas; el rol avisa). |
| `alloy_labels_cliente` / `alloy_labels_entorno` | `""` | Labels obligatorias. |
| `alloy_labels_host` | `inventory_hostname` | Label `host` (y `instance`). |
| `alloy_extra_labels` | `{}` | Labels extra en todas las series y streams. No pueden ser `cliente`, `entorno`, `host` ni `os`. |
| `alloy_scrape_interval` | `60s` | Intervalo de scrape (cuida las DPM del free tier). |
| `alloy_host_metrics_enabled` | `true` | Métricas de host. |
| `alloy_unix_collectors` | lista corta | Collectors del node exporter (incluye `timex`, `pressure`, `vmstat` y `netstat`). Si se pisa en el inventario, sumar esos tres para tener las métricas de saturación y errores. |
| `alloy_netdev_device_exclude` | `lo`, `veth*`, `docker*`, `br-*`, `cali*` | Interfaces que no se miden. |
| `alloy_metrics_allowlist_items` | ver `defaults/main.yml` | Nombres de métrica que se envían (regex por ítem). |
| `alloy_textfile_directory` | `/var/lib/node_exporter` | Directorio del textfile collector. |
| `alloy_textfile_allowlist` | `restic_.*\|kopia_.*\|backup_.*` | Métricas de textfile que se envían. |
| `alloy_systemd_units` | `[]` | Units que tienen que estar activas, de cualquier tipo (`.service`, `.timer`, `.mount`…). Sin sufijo se toma `.service`. Un alias se vigila por su nombre canónico (`sshd.service` → `ssh.service` en Ubuntu), que es el que lleva la serie. |
| `alloy_systemd_restarts` | `false` | Enviar también `node_systemd_service_restart_total`. |
| `alloy_ntp_autodetect` | `true` | Detectar y vigilar chrony, timesyncd, ntpsec o ntpd: la unit que corre o, si ninguna corre, la primera instalada. |
| `alloy_processes` | `[]` | Procesos a vigilar: `[{name, cmdline_regex}]`. |
| `alloy_teleport_enabled` | `auto` | `auto` (si existe `teleport.service`), `true` o `false`. |
| `alloy_teleport_diag_addr` | `""` | `diag_addr` del agente de Teleport, para sus métricas. |
| `alloy_logs_journal_enabled` | `true` | Logs de journald. |
| `alloy_logs_min_priority` | `warning` | Prioridad mínima: `emerg` … `debug`. |
| `alloy_logs_journal_max_age` | `12h` | Historial máximo en la primera corrida. |
| `alloy_logs_journal_unit_rewrites` | ver `defaults/main.yml` | Reglas `{regex, replacement}` que normalizan el label `unit` de journald. |
| `alloy_log_files` | `[]` | Archivos: `[{path, name, labels, level_regex}]`. `name` (opcional, `[a-z0-9_]+`) fija el id del componente. |
| `alloy_log_files_default_level_regex` | warn/error/crit… | Líneas que se envían si el ítem no define `level_regex`. |
| `alloy_self_monitoring_enabled` | `true` | Métricas del propio Alloy. |
| `alloy_disk_errors_enabled` | `true` | Contador de errores de disco del kernel, sin enviar logs (ver "Errores de disco"). |
| `alloy_disk_errors_regex` | ver `defaults/main.yml` | Mensajes del kernel que cuentan como error de disco (RE2, sin anclar). |
| `alloy_disk_errors_max_age` | `1m` | En la primera corrida, no se cuentan errores más viejos que esto. |
| `alloy_disk_errors_max_idle_duration` | `8760h` | Tiempo sin errores nuevos hasta que se borra la serie de un device. |
| `alloy_extra_config_files` | `[]` | Archivos `.alloy` propios: `[{name, content}]`. |
| `alloy_extra_groups` | `[]` | Grupos extra para el usuario `alloy` (por ejemplo, para leer logs). Si el rol lee el journal, suma `systemd-journal`. |
| `alloy_remove_user` | `false` | En `absent`, borrar también el usuario y el grupo `alloy`. |

Labels de los logs: journald lleva `unit` y `level` (los keywords de Alloy:
`error`, `warning`, `crit`…); los archivos llevan `filename` y los `labels` del
ítem.

El label `unit` de journald se normaliza para que no abra un stream por cada
login, `systemd-run` o contenedor (`alloy_logs_journal_unit_rewrites`):

| Unit original | `unit` |
|---|---|
| `session-123.scope` | `session.scope` |
| `run-r3f2a….scope`, `run-u12.service` | `run.scope`, `run.service` |
| `user@1000.service`, `user-runtime-dir@1000.service` | `user@.service`, `user-runtime-dir@.service` |
| `docker-<id>.scope` (y `libpod-`, `cri-containerd-`, `crio-`) | `docker.scope`… |
| `sshd@…service`, `ssh@…service`, `systemd-coredump@…service` | `sshd@.service`… |

Las demás instancias de templates (`openvpn@cliente.service`) quedan como
están. Para sumar reglas, redefiní la lista completa: cada regla es
`{regex, replacement}`, el regex se ancla entero y en `replacement` `$1` es el
primer grupo (si después viene una letra o `_`, usá `${1}`).

Cada archivo de log es un componente cuyo id sale del `name` del ítem o, si no
tiene, del `path` (`/var/log/app/*.log` → `archivo_var_log_app_log`). Las
posiciones de lectura van por id: reordenar `alloy_log_files` no las pierde,
pero cambiar el `path` de un ítem sin `name` sí (vuelve a leer desde el
final). Dos ítems no pueden dar el mismo id. El `job` es fijo por señal: `integrations/node_exporter`,
`integrations/process_exporter`, `integrations/teleport`, `integrations/alloy`,
`integrations/journal` e `integrations/logfile`.

## Ejemplos

### Host Linux enviando al gateway con API key

```yaml
- hosts: vms
  become: true
  roles:
    - role: mikroways.alloy
      vars:
        alloy_labels_cliente: acme
        alloy_labels_entorno: prod
        alloy_metrics_url: https://ingest.mikroways.net/api/prom/push
        alloy_logs_url: https://ingest.mikroways.net/loki/api/v1/push
        alloy_auth:
          type: header
          header_name: X-Api-Key
          header_value: "{{ vault_alloy_api_key }}"   # cifrado (vault o sops)
        alloy_systemd_units: [nginx.service, postgresql.service]
        alloy_log_files:
          - path: /var/log/nginx/error.log
            labels: {app: nginx}
```

### Gateway con OAuth2 (Keycloak)

```yaml
alloy_auth:
  type: oauth2
  oauth2:
    token_url: https://sso.mikroways.net/realms/ingest/protocol/openid-connect/token
    client_id: acme-vms
    client_secret: "{{ vault_alloy_client_secret }}"
    scopes: []
```

### Bastión con Teleport y NTP

NTP se detecta solo. Teleport también, si existe `teleport.service`. Para sus
métricas, el agente tiene que exponer `diag_addr` (en `mikroways.teleport`,
`teleport_diag_addr`).

```yaml
- hosts: bastions
  become: true
  roles:
    - role: mikroways.alloy
      vars:
        alloy_labels_cliente: acme
        alloy_labels_entorno: prod
        alloy_metrics_url: https://ingest.mikroways.net/api/prom/push
        alloy_logs_url: https://ingest.mikroways.net/loki/api/v1/push
        alloy_auth: {type: header, header_name: X-Api-Key, header_value: "{{ vault_alloy_api_key }}"}
        alloy_teleport_diag_addr: 127.0.0.1:3000
```

### Cliente con proxy y mirror interno

```yaml
alloy_proxy_url: http://proxy.acme.local:3128
alloy_no_proxy: localhost,127.0.0.1
# Mirror con la misma estructura que los releases de GitHub.
alloy_download_base_url: https://nexus.acme.local/repository/github-grafana-alloy
# O, si el host no llega ni al mirror:
# alloy_download_on_controller: true
```

### Envío directo a Grafana Cloud

En Grafana Cloud, métricas y logs tienen usuarios distintos (el id de cada
instancia) y comparten el token. Las claves que genera el alta de stacks se
mapean así:

| Alta de stacks (LABSMW-26) | Rol |
|---|---|
| `grafana_cloud_metrics_url` | `alloy_metrics_url` |
| `grafana_cloud_metrics_username` | `alloy_metrics_auth.username` |
| `grafana_cloud_logs_url` | `alloy_logs_url` |
| `grafana_cloud_logs_username` | `alloy_logs_auth.username` |
| `grafana_cloud_token` | `alloy_auth.password` |

```yaml
alloy_metrics_url: "{{ grafana_cloud_metrics_url }}"
alloy_logs_url: "{{ grafana_cloud_logs_url }}"
alloy_auth:
  type: basic
  password: "{{ grafana_cloud_token }}"
alloy_metrics_auth:
  username: "{{ grafana_cloud_metrics_username }}"
alloy_logs_auth:
  username: "{{ grafana_cloud_logs_username }}"
```

### Desinstalar

```yaml
alloy_state: absent
alloy_remove_user: true
```

Borra el paquete, `/etc/alloy` (con staging y backup), el archivo de entorno,
`/var/lib/alloy` y el directorio de textfile solo si lo creó el rol.

## Antes de aplicar en un cliente

**Nunca se aplica en hosts de clientes sin mostrar antes el diff y tener
confirmación.** Primero:

```bash
ansible-playbook playbook.yml -l <host> --check --diff
```

En `--check` el rol muestra los cambios de la config (en staging) sin tocar el
servicio, informa `conf.d cambiaría: True` si la config nueva difiere de la que
corre, y no muestra secretos. Recién con la confirmación se corre sin
`--check`.

## Desarrollo

```bash
uv sync
uv run yamllint . && uv run ansible-lint
uv run ansible-playbook -i tests/inventory tests/asserts.yml   # validaciones
uv run ansible-playbook -i tests/inventory tests/rol.yml       # render, avisos y empaquetado
uv run molecule test -s default                               # o cualquier escenario
```

Escenarios de Molecule (contenedores con systemd y un receptor falso con
Prometheus, Loki, nginx con auth/TLS y tinyproxy):

| Escenario | Qué prueba |
|---|---|
| `default` | Todas las señales con basic auth y CA propia, NTP con una unit parada y otra corriendo, units sin sufijo, `.timer` y `.mount`, `unit` de journald normalizado, `--check` con un cambio de config, una sola carga en la primera corrida, migración desde 0.1.0, config rota rechazada, rotación de password. Debian 12, Ubuntu 22.04/24.04, Rocky 8/9. |
| `version` | Downgrade manual y paquete removido sin purgar (`rc`): el rol vuelve a la versión fijada y deja el `hold`. Ubuntu 24.04, Rocky 9. |
| `auth-bearer`, `auth-header`, `auth-oauth2` | Cada modo de autenticación. Ubuntu 24.04. |
| `proxy` | Host sin salida directa: todo por tinyproxy y paquete bajado en el controlador. Ubuntu 24.04, Rocky 9. |
| `teleport` | Detección del agente y scrape de su `diag_addr`. Ubuntu 24.04. |
| `absent` | Desinstalación limpia e idempotente. Ubuntu 24.04, Rocky 9. |
| `errores-disco` | Contador de errores de disco con logs y self-monitoring apagados: cuenta cada formato, no cuenta errores viejos ni mensajes que no son de disco o no son del kernel, no envía logs y la serie sigue después de 5m. Debian 12, Ubuntu 24.04, Rocky 8. |

Para probar una sola plataforma:
`uv run molecule test -s default --platform-name alloy-debian12`. El CI corre
`default` y `version` con un job por plataforma.

Con podman en lugar de Docker:
`export DOCKER_HOST=unix:///run/user/$(id -u)/podman/podman.sock`.

## Licencia

MIT
