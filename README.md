# ServerLab TP – Instalación y Configuración de Servidores

## 📌 Descripción del proyecto

ServerLab TP es un sitio web educativo desarrollado por el **Grupo 6 – La Marraqueta**, cuyo objetivo es enseñar de manera clara y práctica el proceso de instalación y configuración de servidores.

El proyecto explica los conceptos fundamentales de los servidores, las herramientas necesarias, los procedimientos técnicos y la solución de problemas frecuentes. Además, incluye un laboratorio práctico realizado con Ubuntu Server y Oracle VirtualBox.

## 👥 Integrantes

- Isaac Palacios
- Nicolás Zuleta

**Grupo:** 6 – La Marraqueta  
**Especialidad:** Programación  
**Asignatura:** Sistemas Operativos  
**Tema:** Instalación y Configuración de Servidores.

## 🎯 Objetivos

- Comprender qué es un servidor y cuál es su función.
- Aprender a instalar Ubuntu Server en una máquina virtual.
- Configurar una dirección IP estática mediante Netplan.
- Instalar y habilitar servicios de red como OpenSSH y Apache2.
- Configurar un firewall mediante UFW.
- Comprobar la conectividad y el funcionamiento del servidor.
- Identificar y solucionar errores frecuentes.

## 🛠️ Herramientas utilizadas

| Herramienta | Función |
|---|---|
| Oracle VirtualBox | Crear y ejecutar la máquina virtual. |
| Ubuntu Server | Sistema operativo del servidor. |
| Netplan | Configurar la red y la dirección IP estática. |
| OpenSSH | Permitir conexiones remotas seguras. |
| Apache2 | Proporcionar un servicio de alojamiento web. |
| UFW | Administrar el firewall y controlar los puertos. |
| Windows PowerShell | Realizar pruebas de conectividad desde el equipo cliente. |
| Google Stitch | Diseñar y generar la interfaz del sitio web. |
| Gemini | Apoyar la investigación y elaboración del contenido. |

## 💻 Laboratorio práctico

Se implementó un servidor Ubuntu Server dentro de Oracle VirtualBox, configurado en modo **Adaptador puente** para permitir la comunicación con el equipo anfitrión.

### Configuración del servidor

- **Hostname:** servidor-01
- **Usuario:** nikotina
- **Interfaz de red:** enp0s3
- **Dirección IP:** 192.168.196.150/24
- **Puerta de enlace:** 192.168.196.203
- **DNS:** 8.8.8.8 / 1.1.1.1

### Servicios implementados

- **OpenSSH:** permite administrar el servidor remotamente mediante una conexión segura.
- **Apache2:** permite alojar y mostrar páginas web mediante HTTP.
- **UFW:** protege el servidor controlando las conexiones entrantes.

### Resultados obtenidos

- Configuración correcta de la IP estática.
- Conectividad comprobada mediante el comando `ping`.
- Conexión remota SSH realizada correctamente desde Windows.
- Página predeterminada de Apache2 visible desde el navegador.
- Servicios SSH y Apache2 funcionando correctamente.
- Firewall UFW activo con los puertos necesarios habilitados.

## 📚 Contenido del sitio web

El sitio está organizado en 11 secciones principales:

1. **Inicio:** presentación del proyecto y sus integrantes.
2. **Introducción:** explicación de qué es un servidor.
3. **Objetivos:** aprendizajes esperados.
4. **Fundamentos técnicos:** conceptos de redes y servidores.
5. **Herramientas:** programas y comandos utilizados.
6. **Tutorial:** guía paso a paso de configuración.
7. **Laboratorio:** descripción del entorno práctico.
8. **Evidencias:** galería de las 13 capturas del procedimiento.
9. **Diagnóstico:** errores encontrados y sus soluciones.
10. **Evaluación:** cuestionario interactivo de conocimientos.
11. **Bibliografía:** fuentes de información consultadas.

## 📸 Evidencias

El proyecto incorpora 13 capturas reales del laboratorio, que muestran:

- Instalación e inicio de Ubuntu Server.
- Configuración de VirtualBox.
- Identificación de la interfaz de red.
- Configuración de IP estática mediante Netplan.
- Instalación y configuración de Apache2.
- Activación del firewall UFW.
- Conexión remota mediante SSH.
- Pruebas de conectividad.
- Verificación del estado de los servicios.

## 🌐 Publicación

El sitio web fue desarrollado utilizando Google Stitch, exportando el código frontend para su posterior publicación en un servicio de alojamiento web.

**Enlace del sitio web:** [Agregar aquí la URL publicada]

## 📖 Bibliografía y documentación

- [Ubuntu Server Documentation](https://ubuntu.com/server/docs)
- [Netplan Documentation](https://netplan.readthedocs.io/)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/2.4/)
- [Microsoft Learn](https://learn.microsoft.com/es-es/)
- [Oracle VirtualBox Manual](https://www.virtualbox.org/manual/)

## 🤖 Uso de Inteligencia Artificial

Se utilizaron herramientas de inteligencia artificial como apoyo durante el desarrollo del proyecto:

- **Google Stitch:** diseño de la interfaz y generación del código frontend.
- **Gemini:** apoyo en la investigación, organización del contenido y revisión de comandos.

El contenido fue revisado y ajustado utilizando los datos y resultados obtenidos durante nuestro laboratorio práctico.

---

**Proyecto educativo – Grupo 6: La Marraqueta**  
*Instalación y Configuración de Servidores – Sistemas Operativos.*
