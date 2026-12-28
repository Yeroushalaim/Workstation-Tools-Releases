<p align="center"><a href="../README.md">English</a> · <a href="README.fr.md">Français</a> · <b>Español</b> · <a href="README.ca.md">Català</a></p>

<p align="center">
  <img src="../logo.png" width="96" alt="Logotipo de Workstation Tools">
</p>

<h1 align="center">Workstation Tools</h1>

<p align="center"><b>Diagnóstico y reparación de un equipo Windows, con estilo Material Design 3</b><br>
Versión 2.10.0 «Maya» · 1.0 «Gernelle»: versión anterior (PowerShell)</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-F16E22?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/.NET-10-F16E22?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/WPF-Material%20Design%203-F16E22?style=flat-square" alt="WPF Material Design 3">
  <img src="https://img.shields.io/badge/idiomas-FR%20%7C%20ES%20%7C%20CA%20%7C%20EN-F16E22?style=flat-square" alt="Idiomas">
  <img src="https://img.shields.io/badge/derechos-normales-5A4C42?style=flat-square" alt="Derechos normales">
</p>

---

## 🟠 En resumen

Workstation Tools reúne en una sola ventana lo necesario para diagnosticar y solucionar los problemas de un equipo Windows. El **Panel** muestra el estado del equipo en mosaicos de color: verde cuando todo va bien, amarillo para vigilar, rojo si hay un problema, gris cuando el elemento está apagado. Cada mosaico abre la pestaña detallada correspondiente.

| Mosaico | Qué muestra |
|---|---|
| Equipo · Procesador · Memoria | Nombre, versión de Windows, tiempo desde el inicio; carga del procesador y de la memoria en directo |
| Disco del sistema · Tarjeta gráfica | Espacio libre, comprobación solicitada; tarjeta y versión del controlador |
| Red · Internet · Windows · Licencia · Seguridad | Adaptador activo, acceso a Internet y latencia; activación y última actualización; firewall, antivirus, BitLocker, TPM |
| Carga en directo | Procesador, memoria, tarjeta gráfica, disco, batería y temperatura, a elegir; se reduce o se separa en una ventana pequeña |
| Procesador · Tarjeta gráfica | Ventilador en su anillo de velocidad, temperatura, carga, núcleos o memoria de vídeo, curva; ventiladores de la caja debajo (se activa en Opciones › Panel) |

Todas las lecturas se hacen en segundo plano y se guardan en memoria: el cambio de pestaña es inmediato.

## 🎨 Apariencia

<p>
  <img src="https://img.shields.io/badge/Naranja-F16E22?style=for-the-badge" alt="Naranja">
  <img src="https://img.shields.io/badge/Verde-44841A?style=for-the-badge" alt="Verde">
  <img src="https://img.shields.io/badge/Frambuesa-E70052?style=for-the-badge" alt="Frambuesa">
  <img src="https://img.shields.io/badge/Azul-0B9CDA?style=for-the-badge" alt="Azul">
</p>

- Cuatro colores principales, cada uno con su logotipo y su icono.
- Tres temas más con el módulo Temas: Blanco y negro, Aluminio y Arcoíris (color que cambia despacio, se puede desactivar).
- Tema claro, oscuro o automático (el de Windows).
- Francés, español, catalán e inglés.
- Icono junto al reloj: procesador, memoria y modo gaming en la información sobre herramientas; inicio con Windows opcional, minimizado en el área de notificación.

## 🧰 Funciones

| Pestaña | Función |
|---|---|
| **Panel** | Mosaicos de estado y curvas en directo |
| **Usuarios** | Cuentas locales (administrador, último uso), otras cuentas con perfil, grupos locales identificados por SID |
| **Licencias** | Licencias de Windows y Office, con la clave completa cuando Windows la conserva (se selecciona o se copia con clic derecho); siempre oculta en el informe |
| **Dispositivos** | Hardware, dispositivos con error al principio de la lista |
| **Controladores** | Controladores instalados, proveedor, versión y fecha; copia y reinstalación |
| **Internet** | Adaptadores activos (IP, puerta de enlace, DNS, velocidad, MAC) y prueba de acceso |
| **Wi-Fi** | Conexión actual y redes visibles (señal, canal, banda, seguridad) |
| **Seguridad** | Firewall, Microsoft Defender u otro antivirus, BitLocker, TPM, arranque seguro, UAC |
| **Vulnerabilidades** (módulo) | Nota de A a F de este equipo solamente: Windows, programas, controladores, cuentas, protecciones, navegadores, signos de intrusión, copia de seguridad; correcciones reversibles, referencia de seguridad de Microsoft, exportación CSV |
| **Winget** | Aplicaciones instaladas en columnas, búsqueda, instalación, actualización, desinstalación, detención |
| **Directivas** | Valores de directiva aplicados (registro) |
| **Registros** | Eventos críticos, errores y advertencias de los últimos 3 días |
| **Revisión de salud** | Nota sobre 100, puntos que corregir y pestaña que permite hacerlo |
| **Informes** | Informes guardados, comparación de dos informes del mismo equipo o de dos equipos |
| **Ficha de hardware** | Placa base, BIOS, procesador, módulos de memoria, tarjetas gráficas, pantallas |
| **Temperaturas y ventiladores** | Sensores del procesador, de la tarjeta gráfica, de los discos y de la placa base; ventiladores de los ordenadores de juego ASUS, MSI, Lenovo, HP, Dell y Acer; diagnóstico para copiar |
| **Discos** | Salud, temperatura, desgaste y detalle SMART (SATA y NVMe), volúmenes |
| **Batería** | Capacidad original y actual, ciclos, evolución |
| **Pruebas** | Velocidad del disco, de la memoria y del procesador; pantalla, teclado, sonido, micrófono, cámara |
| **Estabilidad** | Pantallas azules explicadas, apagados bruscos, errores, duración de los inicios |
| **Intune y dominio** | Unión, inscripción, sincronización, aplicaciones desplegadas, errores, archivo de diagnóstico |
| **Actualizaciones de Windows** | Pendientes, historial, revisiones, pausa y reanudación |
| **Certificados** | Los del equipo y del usuario, primero los caducados |
| **Puertos y recursos compartidos** | Conexiones y puertos abiertos con su programa, carpetas compartidas, equipos conectados |
| **Procesos** | Carga, memoria, línea de comandos, detención; qué bloquea un archivo |
| **Inicio de Windows** | Todo lo que se abre con Windows: desactivado y reactivado, nunca eliminado |
| **Desinstalación** | Programa quitado y sus restos movidos a una copia que puede reponerse |
| **Reinstalación** | Aplicaciones de Winget, unidades e impresoras de red guardadas en un equipo y repuestas en otro |
| **Espacio en disco · Duplicados** | Mapa visual, archivos más grandes, duplicados por contenido, papelera |
| **Reparaciones rápidas** | Windows Update, red, impresión, búsqueda, hora, Store, firewall, hosts, iconos |
| **Privacidad** | Publicidad, telemetría, sugerencias, Recall, Copilot, aplicaciones preinstaladas; vuelta a los valores originales |

**Modo experto** (en las Opciones):

| Pestaña | Función |
|---|---|
| **Rendimiento** | Planes y modo de energía, ajustes ocultos de los planes, efectos visuales, procesos que más consumen, prioridad alta, **modo gaming** |
| **Registro** | Programas de inicio y programas instalados, duplicados y entradas huérfanas (servicios, rutas de aplicaciones, DLL compartidas); limpieza tras una copia `.reg` |
| **Reparación** | Análisis del disco del sistema (reparación si hay errores), SFC, DISM, punto de restauración comprobado |
| **Herramientas** | Cachés de Windows (tamaño, limpieza), caché DNS, comparación de dos o tres archivos (WinMerge si está instalado), vaciado de los registros de eventos tras una copia `.evtx`, iconos del Escritorio (guardar, restaurar) |

- **Derechos de administrador bajo demanda**: la herramienta se abre con derechos normales. Las acciones que necesitan más llevan un escudo; con su aprobación, la herramienta se vuelve a abrir como administrador en la misma pestaña.
- **Acciones de riesgo**: confirmación y luego punto de restauración (ajustable).
- **Todas las tablas**: copiar una celda, una fila o toda la tabla (clic derecho o Ctrl+C); ordenar por fecha, número o tamaño; mover y redimensionar las columnas.
- **Infografía**: qué hace cada pestaña, en una página con los colores del tema, imprimible o en PDF (icono junto a Opciones).
- **Informe**: HTML con los colores del tema, abierto al terminar, y libro de Excel, en `C:\ProgramData\Workstation Tools\Rapports`.
- **Menú y búsqueda**: menú plegable a la izquierda, con las pestañas ordenadas por grupos, o pestañas arriba en una sola línea, a elegir en Opciones › Apariencia. Ctrl + F busca en las pestañas, las Opciones y las tablas ya leídas. La barra de título de Windows se puede ocultar o mostrar.
- **Alertas junto al reloj**: disco lleno, desgastado o demasiado caliente, memoria casi llena, pantalla azul reciente (se pueden desactivar).
- **Historial de versiones**: página con los colores del tema, desde las Opciones.

### 🧩 Módulos

Archivos `.dll` colocados en la carpeta `Modules`. Un módulo ausente no aparece en ningún sitio. **Temperaturas**, incluido con la herramienta, lee las temperaturas, los ventiladores y las tensiones. Los sensores del procesador y de la placa base necesitan el controlador gratuito [PawnIO](https://pawnio.eu), que la herramienta propone descargar e instalar. **Temas**, incluido también con la herramienta, añade los temas Blanco y negro, Aluminio y Arcoíris (Opciones › Apariencia). Los módulos se actualizan sin reinstalar la herramienta (Opciones › Actualizaciones). **Vulnerabilidades**, también incluido, da una nota a la seguridad de este equipo. Cada módulo se desinstala y se reinstala en Opciones › Módulos.

### ⌨️ Línea de comandos

Sin ventana ni icono: para Intune, una tarea programada o un script.

```
Workstation-Tools.exe --rapport --dossier D:\Rapports --formats html,json
Workstation-Tools.exe --sante --seuil 70
Workstation-Tools.exe --comparer avant.json apres.json
```

Códigos de salida: 0 = bien, 1 = nota por debajo del umbral o diferencias, 2 = error. `--aide` muestra la lista de pestañas.

La versión de Microsoft Store no incluye desinstalación, privacidad, reinstalación, reparaciones, limpieza del registro, módulos ni instalación con Winget.

## 📦 Obtener la herramienta

Las versiones estables se publican en las **[Releases de Workstation-Tools-Releases](https://github.com/Yeroushalaim/Workstation-Tools-Releases/releases/latest)**:

- **`Workstation Tools_vX.Y.Z_Setup.exe`**: instala la herramienta en `C:\Program Files\Workstation Tools`, con un acceso directo en el menú Inicio y en el escritorio. Ejecutar el Setup de una versión más reciente la actualiza y conserva los ajustes. Desinstalación desde Configuración › Aplicaciones.
- **`Workstation Tools_vX.Y.Z.zip`**: versión portable. Descomprimir y ejecutar `Workstation-Tools.exe` (autónomo, sin instalar .NET).

El exe no está firmado: en el primer inicio, Windows puede mostrar «Windows protegió su PC»; haga clic en «Más información» y luego en «Ejecutar de todas formas».

Los ajustes, registros e informes están en `C:\ProgramData\Workstation Tools`, comunes a todas las versiones (en `%LOCALAPPDATA%\Workstation Tools` si no se puede escribir en esa carpeta). Cada versión incluye sus huellas SHA-256. Privacidad: [PRIVACY.md](PRIVACY.md).


## 🐶 Maya

El nombre de la versión viene de Maya, la jack russell de Yerou: pequeña, viva e incansable, inspecciona cada rincón de la casa y no deja pasar nada. Justo lo que se espera de una herramienta de diagnóstico.

## 📜 Licencia

Copyright © 2026-2036 Yerou. Todos los derechos reservados. Uso gratuito para uso personal o no comercial, incluidas las asociaciones; copia y redistribución permitidas sin modificación; modificación, reventa y uso comercial prohibidos sin acuerdo escrito; minería de textos y datos y entrenamiento de IA reservados. Texto completo: [LICENSE.es.md](LICENSE.es.md) (Licencia v1) · versión inglesa de referencia: [LICENSE](../LICENSE) · bibliotecas de terceros: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## ☕ Apoyo

<a href="https://buymeacoffee.com/Yerou"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=1A1A1A&labelColor=FFDD00&color=FFDD00" alt="Buy me a coffee"></a>
