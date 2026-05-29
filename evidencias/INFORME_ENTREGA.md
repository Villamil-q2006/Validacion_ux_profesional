# Informe final de entrega

## 1. Descripción del proyecto

Explica brevemente qué hace el proyecto.

Respuesta: | El proyecto consiste en una aplicación SPA (Single Page Application) denominada "Registro inteligente de talleres comunitarios", cuyo objetivo es capturar, limpiar, validar e impedir la duplicidad de datos de participantes en el frontend antes de almacenarlos localmente mediante la API de LocalStorage. El sistema calcula el progreso del llenado en tiempo real, genera resúmenes en vivo, gestiona estadísticas básicas y permite exportar la información recolectada en formatos estructurados JSON y CSV.

## 2. Cambios realizados

Describe mínimo tres cambios realizados en el código.

| Cambio | Archivo modificado | Explicación técnica |
|---|---|---|
| Robustecimiento de validación territorial | `js/validators.js` | Se implementó un patrón de expresión regular `/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/` en la función `validateMunicipality` para restringir la entrada exclusivamente a texto alfabético con tildes, impidiendo símbolos o números sueltos. |
| Optimización del Feedback de Error Visual | `css/styles.css` | Se rediseñó la clase `.is-invalid` vinculando una regla de animación por fotogramas clave (`@keyframes fieldErrorPulse`) para generar un efecto elástico vibratorio que optimiza la respuesta UX ante datos erróneos. |
| Inserción de ítems en base de datos estática | `js/data.js` | Se expandieron los arreglos globales inyectando un nuevo objeto de curso formativo (`analitica-datos`) en el catálogo de talleres y una cadena adicional (`Villa del Sol`) en el vector de autocompletado. |

## 3. Validaciones revisadas o mejoradas

Explica qué validaciones probaste o modificaste.

Respuesta: | Se auditó y probó todo el espectro lógico del formulario (campos vacíos, nombres con números, documentos alfanuméricos, edades menores de 13 años, correos sin estructura regular y celulares de menos de 10 dígitos). La intervención principal se aplicó sobre el campo de localización geográfica (`municipality`), logrando que el sistema rechace strings inconsistentes o con caracteres especiales, garantizando la integridad de las estadísticas territoriales finales.

## 4. Mejoras de UX

Explica qué elemento visual, mensaje o interacción mejoraste.

Respuesta: | Se mejoró la respuesta micro-interactiva del sistema cuando ocurren fallas. El comportamiento base solo cambiaba sutilmente el color del borde del input; mediante la inyección en `css/styles.css`, los elementos que presentan discrepancias ejecutan una pulsación física transitoria (`fieldErrorPulse`), reduciendo el esfuerzo cognitivo del usuario para identificar los datos por corregir. Adicionalmente, la inserción de la sugerencia predictiva "Villa del Sol" agiliza el llenado del campo territorial.

## 5. Pruebas realizadas

Resume las pruebas más importantes.

Respuesta: | Las pruebas más importantes consistieron en: 1) Inyección de datos vacíos para comprobar la restricción general y la barra de progreso en 0%. 2) Captura y bloqueo de strings alfanuméricos en el campo de documento y celular para proteger el parseo numérico. 3) Verificación del control de duplicidad impidiendo almacenar registros con la misma cédula, teléfono o correo. 4) Evaluación de la nueva Regex territorial con la cadena inválida "Medellín #1". 5) Descarga exitosa de archivos planos CSV y JSON verificando la codificación de caracteres.

## 6. Evidencias anexas

Lista las capturas entregadas.

1. | `captura_vscode_entorno.png` - Captura del espacio de trabajo con los scripts corregidos y guardados.
2. | `captura_navegador_inicial.png` - Visualización del formulario corriendo en Live Server con los selects poblados.
3. | `captura_errores_activos.png` - Despliegue de los nuevos mensajes y efectos elásticos de error en inputs inválidos.
4. | `captura_registro_exitoso.png` - Fila guardada en la tabla inferior reflejando la adición del nuevo taller y actualización de estadísticas.
5. | `captura_consola_limpia.png` - Pestaña Console de las DevTools mostrando ausencia total de excepciones de sintaxis tras corregir la coma.

## 7. Reflexión final

¿Qué harías para convertir este proyecto en una aplicación profesional con backend y base de datos?

Respuesta: | Para transformar este prototipo en una plataforma empresarial robusta, sustituiría el archivo `js/storage.js` por peticiones HTTP asíncronas utilizando `fetch` o `axios` dirigidas a los endpoints de una API REST armada en FastAPI o Node.js. Los registros se almacenarían en un motor relacional como PostgreSQL para estructurar restricciones estrictas de integridad y llaves primarias en lugar de depender del LocalStorage del navegador. Finalmente, duplicaría de forma exacta todas las expresiones regulares de `js/validators.js` en la lógica del servidor, puesto que cualquier validación en el cliente puede ser saltada o manipulada manipulando el DOM de la aplicación.

}