# Bitácora de aprendizaje

Completa esta bitácora mientras trabajas.

## Datos generales

- Nombre: Juan Villamil
- Fecha: 29/05/2026
- Actividad: Taller práctico de validación de formularios, integridad de datos y UX
- Integrantes, si aplica: David Calderon

## 1. Exploración inicial

¿Qué entendiste del propósito del proyecto?

Respuesta: El propósito de este proyecto es asimilar de manera práctica cómo se relacionan la estructura semántica de una página (HTML), el diseño visual que comunica estados (CSS) y la lógica matemática que controla datos (JavaScript) para procesar inscripciones seguras en el navegador sin depender de un servidor externo. Se busca asegurar que la información recolectada sea verídica, esté limpia de duplicaciones y guíe al usuario en lugar de frustrarlo cuando comete un error tipográfico.

## 2. Archivos revisados

Marca los archivos que abriste y escribe qué función cumplen.

| Archivo | Lo revisé | Qué entendí |
|---|---|---|
| `index.html` | Sí / No | Define la estructura del formulario de inscripción, organizando las secciones con fieldsets y asociando textos de ayuda y error accesibles. |
| `css/styles.css` | Sí / No | Gobierna la presentación estética, el diseño responsive para celulares y define los colores y bordes de los estados .is-valid e .is-invalid. |
| `js/data.js` | Sí / No | Centraliza los listados base de la aplicación (talleres, horarios, municipios) y guarda las estructuras de los objetos para pruebas de inyección. |
| `js/validators.js` | Sí / No | Alberga las funciones lógicas de limpieza de strings, conversiones numéricas y las expresiones regulares que validan o rechazan los datos. |
| `js/storage.js` | Sí / No | Administra de forma aislada la API de localStorage para persistir los registros de manera local y estructurar las exportaciones JSON y CSV. |
| `js/ui.js` | Sí / No | Se encarga de la manipulación directa del DOM para pintar visualmente los errores, actualizar barras de progreso, resumir datos y renderizar tablas. |
| `js/app.js` | Sí / No | Actúa como el script coordinador o mediador principal que escucha los eventos del formulario y dispara las validaciones y flujos de guardado. |

## 3. Cambios realizados

| Cambio | Archivo | Por qué lo hice | Cómo lo probé |
|---|---|---|---|
| Robustecimiento de validación territorial | `js/validators.js` | Para impedir que un usuario introduzca caracteres especiales, números aislados o símbolos de puntuación en el campo de municipio. | Escribí el texto con errores "Medellín #1" y el sistema bloqueó el envío, mostrando la alerta restrictiva. |
| Animación elástica y feedback de error dinámico | `css/styles.css` | Para mejorar la UX visual capturando la atención inmediata del usuario a través de una animación de parpadeo al detectar fallas. | Cargué el botón de ejemplo inválido, presioné enviar y verifiqué el comportamiento físico del input en la pantalla. |
| Expansión de ofertas e inserción de catálogos | `js/data.js` | Para añadir el taller técnico de "Analítica de Datos" y la sugerencia de geolocalización "Villa del Sol" exigidos en el taller. | Desplegué los menús interactivos en el navegador web y verifiqué la correcta renderización de las nuevas opciones. |

## 4. Errores encontrados

| Error | Posible causa | Solución aplicada |
|---|---|---|
| El formulario no reaccionaba al enviar y las opciones de los selects aparecían completamente vacías. | Un error de sintaxis (`SyntaxError`) en `js/data.js` debido a la ausencia de una coma `,` de separación entre los dos últimos objetos del vector `workshops`. Esto rompía la carga del objeto global `window.AppData`, deteniendo la inicialización de la UI y los listeners del orquestador principal. | Abrí el archivo `js/data.js`, localicé el cierre del objeto de inteligencia artificial e inserté la coma `,` correspondiente antes de la declaración del taller de analítica de datos. Se recargó con Live Server y la página funcionó al 100%. |

## 5. Reflexión final

¿Qué aprendiste sobre validación de formularios?

Respuesta: | Aprendí que la validación en el frontend constituye la primera línea de interacción directa con el usuario. Permite interceptar fallas comunes de digitación en tiempo real sin someter al sistema a cargas innecesarias de procesamiento o comunicación.

¿Qué aprendiste sobre integridad de datos?

Respuesta: | Aprendí que un software puede tener un diseño visual impecable, pero si carece de controles lógicos para filtrar duplicados o textos basura (como números en campos de nombre), la información almacenada pierde total valor analítico y operativo para una empresa.

¿Qué aprendiste sobre experiencia de usuario UX?

Respuesta: | Aprendí que la UX en formularios no se limita a usar colores atractivos, sino a guiar de manera empática al usuario. Un sistema interactivo de calidad debe indicarle claramente qué campo requiere atención, por qué falló y proporcionarle textos predictivos y ejemplos para agilizar su proceso de corrección.
