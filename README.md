# 🛡️ Laboratorios de Ciberseguridad

Repositorio personal destinado a documentar análisis de tráfico, pruebas de concepto y proyectos prácticos.

---

## 📌 Proyecto 1: Análisis de Tráfico de un Ataque DDoS (Wireshark)

### 1. Objetivo
Identificar patrones de tráfico anómalo y detectar direcciones IP sospechosas asociadas a una denegación de servicio (DDoS) mediante la inspección de paquetes.

### 2. Herramientas Utilizadas
* **Sistema Operativo:** Kali Linux
* **Analizador de Protocolos:** Wireshark
* **Entorno:** Captura de prueba (archivo `.pcap`)

### 3. Procedimiento y Análisis

1. **Carga y Verificación:** Se importó la captura de tráfico en Wireshark.
2. **Inspección de Protocolos:** En `Statistics > Protocol Hierarchy` se observó un volumen anómalo de peticiones saturando la red.
3. **Identificación de Fuentes:** A través de `Statistics > Endpoints`, se filtraron las direcciones IP con mayor tasa de envío de paquetes.

*(Aquí insertas la captura de pantalla de tu terminal de Kali Linux)*

### 4. Hallazgos
* Se registró un pico inusual de tráfico concentrado en pocos segundos.
* Una IP de origen generó ráfagas continuas hacia el servicio web objetivo.

### 5. Recomendaciones de Mitigación
* Implementar reglas en el Firewall para bloquear las direcciones IP de origen identificadas.
* Configurar límites de velocidad de peticiones (*Rate Limiting*) en el servidor de aplicaciones.S
