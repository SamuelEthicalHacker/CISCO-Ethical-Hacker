
# ¿Cómo amplió este curso mi comprensión de la post-explotación y la persistencia?

Uno de los aspectos que más fortaleció mi formación fue comprender que una prueba de penetración no finaliza al obtener acceso a un sistema. La fase de **post-explotación** resulta fundamental para evaluar el impacto real de una vulnerabilidad, identificar oportunidades de escalamiento de privilegios y demostrar hasta dónde podría llegar un atacante dentro de un entorno comprometido.

El tema que más valor aportó a mi aprendizaje fue el relacionado con **Active Directory** y las técnicas de persistencia en entornos Windows. Hasta ese momento conocía los conceptos generales de post-explotación; sin embargo, el curso me permitió profundizar en herramientas y mecanismos que anteriormente desconocía. Comprender cómo los atacantes pueden aprovechar funcionalidades legítimas del sistema operativo para mantener el acceso, desplazarse lateralmente o administrar equipos comprometidos me permitió apreciar la complejidad de este tipo de entornos y la importancia de protegerlos adecuadamente.

Entre las herramientas y tecnologías que reforzaron mis conocimientos destacan:

* **Meterpreter**; *payload* avanzado de Metasploit que proporciona una consola interactiva para ejecutar comandos, gestionar archivos, obtener información del sistema y realizar diversas tareas de post-explotación sobre un equipo comprometido.

* **Schtasks**; utilidad nativa de Windows utilizada para crear y administrar tareas programadas. Comprender su funcionamiento me permitió entender cómo una característica legítima del sistema puede utilizarse para automatizar procesos o establecer mecanismos de persistencia durante ejercicios de Red Team autorizados.

* **PowerShell**; entorno de automatización y administración de Windows ampliamente utilizado tanto por administradores como por profesionales de ciberseguridad debido a su capacidad para ejecutar scripts y automatizar tareas complejas.

* **PowerShell Remoting**; funcionalidad de PowerShell que permite administrar equipos Windows de forma remota mediante la ejecución de comandos, siendo ampliamente utilizada en entornos empresariales y simulaciones de movimiento lateral.

* **PowerSploit**; colección de scripts desarrollados en PowerShell orientados al reconocimiento, la post-explotación y la evaluación de la seguridad en sistemas Windows.

* **Empire**; framework de post-explotación basado en PowerShell y Python utilizado para simular técnicas empleadas por atacantes y evaluar la capacidad de detección de los controles de seguridad.

* **WMI (Windows Management Instrumentation)**; infraestructura de administración de Windows que facilita la automatización de tareas, la administración remota y la ejecución de determinadas técnicas de persistencia dentro de escenarios controlados.

* **Sysinternals**; conjunto de utilidades desarrolladas por Microsoft que permiten analizar el funcionamiento interno del sistema operativo y realizar tareas avanzadas de administración y diagnóstico.

* **PsExec**; herramienta perteneciente a Sysinternals que permite ejecutar procesos de forma remota sobre equipos Windows, ampliamente utilizada para administración remota y pruebas de seguridad autorizadas.

* **WinRM (Windows Remote Management)**; protocolo de administración remota basado en WS-Management que permite gestionar sistemas Windows mediante comandos ejecutados a distancia.

* **Veil**; framework diseñado para generar cargas útiles orientadas a evaluar la eficacia de soluciones antivirus tradicionales y otros mecanismos defensivos durante ejercicios de Red Team y pruebas de penetración autorizadas.

Además, reforcé mi comprensión sobre diferentes mecanismos de persistencia, comprendiendo cómo acciones como la creación de nuevos usuarios, el uso de tareas programadas o determinadas funcionalidades administrativas pueden convertirse en vectores para mantener el acceso cuando no existen controles adecuados de monitoreo, auditoría y gestión de privilegios.

Finalmente, otro de los conocimientos que más fortaleció mi formación fue comprender la importancia del **scripting** y la **programación** dentro de la ciberseguridad ofensiva. Entendí que el malware, los *scripts* de automatización y muchas de las herramientas utilizadas tanto por atacantes como por investigadores de seguridad están desarrollados mediante código. Por ello, desarrollar competencias en programación resulta fundamental para comprender su funcionamiento, analizar su comportamiento y crear soluciones que automaticen procesos durante evaluaciones de seguridad.
