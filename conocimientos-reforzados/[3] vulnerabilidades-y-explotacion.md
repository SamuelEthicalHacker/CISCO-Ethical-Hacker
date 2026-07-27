
# ¿Qué conocimientos reforcé sobre vulnerabilidades y técnicas de explotación?

Durante el desarrollo del curso amplié mi comprensión sobre diferentes categorías de vulnerabilidades presentes en aplicaciones web, reforzando la importancia de comprender su origen antes de intentar explotarlas. En particular, consolidé conocimientos relacionados con **fallos lógicos**, **fallos en la validación de entradas** y **malas configuraciones**, entendiendo que muchas vulnerabilidades no se originan por errores de programación complejos, sino por decisiones de diseño inseguras o implementaciones incorrectas.

También fortalecí mis conocimientos sobre vulnerabilidades relacionadas con la **autenticación** y la **autorización**, comprendiendo mejor escenarios como la **manipulación de cookies (Cookie Manipulation)**, el uso inseguro de **JSON Web Tokens (JWT)** y los ataques **Type Juggling**. Asimismo, reforcé mi entendimiento sobre vulnerabilidades de autorización como los **IDOR (Insecure Direct Object References)** y el **abuso de APIs**, identificando la importancia de validar correctamente los permisos y controles de acceso implementados por las aplicaciones.

En el ámbito de la obtención de credenciales, amplié mis conocimientos sobre técnicas de **fuerza bruta** y recuperación de contraseñas, incorporando nuevas herramientas a mi conjunto de conocimientos:

* **Hashcat**; herramienta especializada en recuperación y auditoría de contraseñas mediante el uso de GPU, capaz de procesar millones de combinaciones por segundo y soportar una amplia variedad de algoritmos hash.

* **RainbowCrack**; herramienta diseñada para recuperar contraseñas utilizando tablas arcoíris (*Rainbow Tables*), reduciendo significativamente el tiempo necesario para descifrar determinados hashes previamente calculados.

Estas herramientas complementan mi experiencia previa con **John the Ripper**, permitiéndome conocer distintos enfoques para la auditoría y recuperación de credenciales dependiendo del escenario de evaluación.

Otro de los conceptos que más reforzó mis conocimientos fue **Kerberoasting**, técnica utilizada en entornos **Active Directory** que permite solicitar tickets de servicio Kerberos asociados a cuentas con *Service Principal Names (SPN)* para posteriormente intentar recuperar sus contraseñas mediante ataques fuera de línea. Comprender este ataque me permitió entender mejor la importancia de utilizar contraseñas robustas y aplicar el principio de privilegio mínimo en cuentas de servicio.

El curso también amplió mis conocimientos sobre diferentes técnicas de **ingeniería social** y **seguridad física**, reforzando que muchas intrusiones no dependen exclusivamente de vulnerabilidades técnicas. Entre ellas destacan la **vigilancia por encima del hombro (Shoulder Surfing)** y la **clonación de credenciales**, ataques que evidencian la importancia de combinar controles físicos, procedimientos organizacionales y programas de concienciación en seguridad.

La **vigilancia por encima del hombro (Shoulder Surfing)** fue uno de los temas que más captó mi interés durante el curso. Me resultó especialmente interesante comprender cómo un ciberdelincuente puede obtener información crítica únicamente mediante la observación paciente del entorno y el comportamiento de las personas, sin necesidad de emplear herramientas sofisticadas. Este aprendizaje reforzó mi percepción de que la seguridad no depende exclusivamente de controles tecnológicos, sino también de los hábitos y la concienciación de los usuarios.

Asimismo, conocí los fundamentos de los **ataques RFID**, comprendiendo cómo la comunicación por radiofrecuencia puede convertirse en un vector de ataque cuando no se implementan mecanismos adecuados de autenticación y protección de la información almacenada en tarjetas o dispositivos compatibles.

Uno de los temas que mayor valor aportó a mi formación fue la **ingeniería inversa**, ya que anteriormente no comprendía completamente su propósito dentro de la ciberseguridad ofensiva. Gracias al curso entendí su utilidad para analizar el funcionamiento interno de aplicaciones, identificar vulnerabilidades, estudiar malware y comprender el comportamiento del software cuando no se dispone de su código fuente.

Finalmente, conocí **BeEF (Browser Exploitation Framework)**; framework especializado en la explotación posterior al compromiso de navegadores web, permitiendo demostrar cómo un navegador comprometido puede utilizarse para ejecutar diferentes acciones de post-explotación dentro de un entorno controlado.
