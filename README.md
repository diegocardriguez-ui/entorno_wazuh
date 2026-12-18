# Laboratorio SIEM con Wazuh en Docker

Despliegue de una instancia de **Wazuh** mediante Docker Compose, conexión de un agente Linux y validación de reglas de detección y monitorización en tres escenarios prácticos de seguridad.

## Arquitectura y requisitos

El laboratorio consta de un despliegue single-node de Wazuh (`v4.7.0`) en contenedores y un agente Linux conectado para la recolección de eventos y telemetría:

* **Componentes:** Wazuh Manager, Wazuh Indexer, Wazuh Dashboard y agente Wazuh en Linux.
* **Recursos recomendados:** 4 núcleos de CPU, 8 GB de RAM y 50 GB de espacio libre en disco.
* **Software:** Docker Engine (20.10+), Docker Compose v2 y Git.
* **Puertos habituales:** `443` (o `8443` si se reasigna), `1514` (comunicación de agentes), `1515` (registro) y `9200` (Indexer).

## Despliegue paso a paso

1. **Clonar el repositorio oficial de Wazuh (`v4.7.0`) y entrar en `single-node`:**
   ```bash
   git clone [https://github.com/wazuh/wazuh-docker.git](https://github.com/wazuh/wazuh-docker.git) -b v4.7.0
   cd wazuh-docker/single-node
   ```

2. **Generar los certificados TLS:**
   ```bash
   docker compose -f generate-indexer-certs.yml run --rm generator
   ```

3. **Arrancar los servicios en segundo plano y comprobar su estado:**
   ```bash
   docker compose up -d
   docker compose ps
   ```

   > Si el puerto `443` ya está en uso, puede cambiarse el mapeo en `docker-compose.yml` (por ejemplo, a `8443:5601`) y acceder en `https://localhost:8443`, aceptando el certificado autofirmado en el navegador.

4. **Instalar y activar el agente en la máquina Linux:**
   Desde el Dashboard (*Agents → Deploy new agent*), se genera el comando con la IP del servidor Wazuh y se instala el paquete `.deb` correspondiente. Tras instalarlo, se habilita y arranca el servicio:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable wazuh-agent
   sudo systemctl start wazuh-agent
   sudo systemctl status wazuh-agent
   ```

   ![Agente activo en Wazuh](evidencias/agente.png)

## Escenarios de detección y verificación

### 1. Intentos fallidos de autenticación SSH (fuerza bruta)
* **Objetivo:** Comprobar la detección de múltiples accesos fallidos por SSH y la generación de alertas de seguridad.
* **Prueba:** Con el servicio `ssh` activo en la máquina monitorizada, se lanzaron múltiples intentos de conexión con credenciales/usuarios incorrectos (mediante un bucle `for` o `sshpass`).
* **Verificación:** Revisión en *Security Events* / *Threat Hunting* filtrando por el agente y buscando reglas de autenticación SSH fallida (`5710`–`5712`) y múltiples fallos (`5720`).

![Alertas de autenticación SSH](evidencias/primera_prueba.png)

### 2. Monitorización de integridad de ficheros (FIM)
* **Objetivo:** Verificar el seguimiento de cambios (creación, modificación y eliminación) sobre ficheros en directorios críticos como `/etc`.
* **Prueba:** creación/modificación/eliminación de `/etc/wazuh_test.txt` y pruebas con reinicio remoto del agente desde el contenedo de wazuh manager con `exec -it <nombre_contenedor_manager> /var/ossec/bin/agent_control -r -u <ID_AGENTE>`.
* **Verificación:** Revisión en Integrity Monitoring (FIM: Recent events) filtrando por el agente y la `ruta /etc/wazuh_test.txt`, comprobando los eventos de creación (added, regla 554), modificación (modified, regla 550) y eliminación (deleted, regla 553) junto con su marca de tiempo.

![Alertas de gestion de archivos](evidencias/segunda_prueba.png)

### 3. Detección de usuario añadido al grupo sudoers 
* **Objetivo:** Verificar la detección de cambios en cuentas y privilegios del sistema al crear un usuario y añadirlo al grupo `sudo`.
* **Prueba:** Creación de `usuario_prueba_wazuh` con `useradd -m`, incorporación al grupo `sudo` con `usermod -aG sudo` y posterior limpieza del usuario de prueba.
* **Verificación:** Revisión en *Integrity Monitoring* filtrando por el agente y los ficheros afectados, comprobando los eventos `modified` (regla `550`, nivel `7` — *Integrity checksum changed.*) sobre `/etc/group`, `/etc/passwd-` y `/etc/subuid-`.
* **creacion del usuario y subida de privilegios**
* ![Alertas de gestion de archivos](evidencias/tercera_prueba1.png)
* **Eliminacion del usuario**
* ![Alertas de gestion de archivos](evidencias/tercera_prueba2.png)
## Comandos útiles de operación

| Acción | Comando |
| :--- | :--- |
| Estado de contenedores | `docker compose ps` |
| Logs en tiempo real | `docker compose logs -f` |
| Detener entorno | `docker compose down` |
| Reiniciar entorno | `docker compose restart` |
| Shell en el Manager | `docker exec -it single-node-wazuh.manager-1 bash` |
| Alertas en tiempo real (CLI) | `sudo tail -f /var/ossec/logs/alerts/alerts.json` |
| Estado / reinicio del agente | `sudo systemctl status wazuh-agent` / `sudo systemctl restart wazuh-agent` |
