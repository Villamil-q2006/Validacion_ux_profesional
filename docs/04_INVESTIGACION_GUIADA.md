# Investigación guiada

Responde con tus propias palabras. Puedes consultar documentación, videos o tutoriales confiables.

## Preguntas técnicas

1. ¿Qué diferencia hay entre validación del lado del cliente y validación del lado del servidor?

Lado del cliente: Se ejecuta directamente en el navegador del usuario usando HTML5 y JavaScript. Su objetivo principal es la experiencia de usuario (UX), ya que da respuestas inmediatas sin recargar la página, pero puede ser desactivada o manipulada por usuarios avanzados.

Lado del servidor: Se ejecuta en la computadora donde está alojada la aplicación (backend). Es la barrera de seguridad definitiva e indispensable, ya que el usuario no puede modificarla ni evadirla, asegurando que los datos que entren a la base de datos sean 100% confiables.

2. ¿Por qué no es suficiente validar solo con HTML?

La validación nativa de HTML (como usar required, type="email" o maxlength) es muy fácil de saltar o alterar. Cualquier usuario con conocimientos básicos puede abrir las herramientas de desarrollador (F12), borrar estos atributos del código y enviar datos vacíos o corruptos al sistema. Además, HTML no permite validar reglas complejas o lógicas cruzadas, como comprobar si un correo ya existe en una lista de registros.

3. ¿Para qué sirve `localStorage`?

Es una propiedad de la API de almacenamiento web del navegador que permite guardar datos en formato de texto (clave-valor) de manera persistente en la computadora del usuario. A diferencia de las cookies, puede almacenar más información (aproximadamente 5MB) y los datos no se borran al cerrar el navegador ni al apagar el equipo.

4. ¿Qué riesgos tiene guardar información sensible en `localStorage`?

localStorage no tiene capas de cifrado ni de seguridad interna; es texto plano accesible para cualquier script que se ejecute en la página. Si la aplicación sufre un ataque de inyección de código malicioso (XSS), un atacante podría leer fácilmente los datos guardados. Por ello, nunca se deben almacenar contraseñas, tokens de autenticación críticos, ni datos personales privados en este espacio.

5. ¿Qué es una expresión regular?

También conocida como Regex, es una secuencia de caracteres que forma un patrón de búsqueda matemático y lógico. Se utiliza en programación para buscar, extraer o validar si una cadena de texto cumple con una estructura específica (por ejemplo, verificar si un texto tiene la estructura exacta de un correo con su @ y dominio, o si contiene caracteres prohibidos).

6. ¿Qué significa UX?

Significa User Experience (Experiencia de Usuario). Se refiere al conjunto de factores y elementos relacionados con el proceso de interacción de un usuario con un entorno digital. Una buena UX busca que la plataforma sea intuitiva, rápida, accesible, fácil de comprender y agradable, reduciendo la frustración al mínimo.

7. ¿Qué es accesibilidad web?

Es la práctica de diseñar y estructurar sitios web para que todas las personas puedan usarlos e interactuar con ellos sin barreras, incluyendo a personas con discapacidades visuales, auditivas, motoras o cognitivas. Esto incluye el uso correcto de etiquetas de lectura para lectores de pantalla, contrastes de color adecuados y soporte para navegación usando solo el teclado.

8. ¿Por qué los mensajes de error deben ser claros?

Porque un mensaje genérico o críptico (como "Error 400" o simplemente pintar un campo de rojo) confunde al usuario y no le explica qué hizo mal. Un mensaje de error claro y descriptivo ayuda a identificar el fallo exacto y le enseña al usuario cómo corregirlo rápidamente, mejorando la conversión y la usabilidad de la página.

9. ¿Qué es una prueba manual de software?

Es el proceso donde un desarrollador o un analista de calidad (QA) ejecuta la aplicación simulando el comportamiento de un usuario real, ingresando datos a mano y haciendo clics sin usar herramientas automatizadas de código. Su meta es validar si las pantallas, flujos y restricciones responden exactamente según los resultados esperados del diseño.

10. ¿Qué significa depurar código?

También conocido como debugging, es el proceso técnico de buscar, rastrear, analizar y corregir errores de sintaxis o de lógica en el código fuente de un programa. Consiste en inspeccionar variables, revisar la consola del navegador y seguir el flujo de los datos para entender por qué el software no se comporta como debería.


## Mini investigación aplicada

Busca un formulario real en internet, por ejemplo de inscripción, contacto o registro.

Analiza:

- Qué campos solicita.

Nombre completo, Número de documento de identidad, Teléfono celular, Correo electrónico y Contraseña.

- Qué validaciones parece tener.

Control de campos obligatorios vacíos, máscara numérica para el documento sin permitir letras, formato de correo con patrón estándar, y longitud mínima de 8 caracteres con números para la contraseña.

- Qué mensajes de error muestra.

Debajo del campo de contraseña indica: "La contraseña debe tener al menos 8 caracteres y un número". Si el correo no tiene un formato válido, muestra: "Ingresa una dirección de correo válida".

- Qué mejorarías en su UX.

Añadir un inyector visual (un icono de "ojo") para permitir que el usuario visualice la contraseña que está escribiendo en tiempo real, evitando errores tipográficos antes de enviar el formulario.

- Qué datos podrían quedar mal si no se validan.

Si no se validara el campo de correo, los usuarios podrían registrar textos incompletos o erróneos. Esto dañaría la integridad de la base de datos, haciendo imposible enviar correos de confirmación de pedidos, facturas electrónicas o alertas de seguridad.

## Producto esperado

Entrega un texto corto de 1 a 2 páginas o una tabla comparativa con tus respuestas.
