# Matriz de pruebas manuales

Completa esta tabla con tus resultados reales.

| ID | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido | ¿Pasó? | Evidencia |
|---|---|---|---|---|---|---|
| P01 | Enviar formulario vacío | Sin datos | Debe mostrar errores en campos obligatorios | Bloqueó el envío y pintó mensajes de error en rojo debajo de cada campo obligatorio. | Sí | `captura_errores_activos.png` |
| P02 | Nombre inválido | `Ana 123` | Debe rechazar números en el nombre | Mostró la alerta: "El nombre no debe contener números." | Sí | `captura_errores_activos.png` |
| P03 | Documento inválido | `12A` | Debe rechazar letras | Mostró el error indicando que el documento solo debe contener números. | Sí | `captura_errores_activos.png` |
| P04 | Edad menor a 13 | `10` | Debe rechazar por edad mínima | Indicó en pantalla que la edad mínima permitida es 13 años. | Sí | `captura_errores_activos.png` |
| P05 | Celular con letras | `300abc` | Debe rechazar letras | El campo alertó que el celular no debe contener letras, espacios ni símbolos. | Sí | `captura_errores_activos.png` |
| P06 | Celular corto | `300123` | Debe pedir 10 dígitos | Desplegó el mensaje: "El celular debe tener exactamente 10 dígitos." | Sí | `captura_errores_activos.png` |
| P07 | Correo inválido | `correo.com` | Debe pedir formato válido | Disparó el mensaje requiriendo la estructura estándar nombre@dominio.com. | Sí | `captura_errores_activos.png` |
| P08 | Municipio corto / inválido | `Medellín #1` | Debe pedir mínimo 3 caracteres y rechazar símbolos | Activó la nueva regla Regex rechazando símbolos y caracteres especiales. | Sí | `captura_errores_activos.png` |
| P09 | Registro correcto | Datos completos válidos | Debe guardar en tabla | El formulario se reseteó y los datos se listaron limpios en la tabla inferior. | Sí | `captura_registro_exitoso.png` |
| P10 | Registro duplicado | Mismo documento/correo/celular | Debe rechazar duplicado | Interceptó la coincidencia y arrojó el mensaje de bloqueo por registro existente. | Sí | `captura_errores_activos.png` |
| P11 | Exportar JSON | Clic en exportar JSON | Debe descargar archivo JSON | Generó y descargó inmediatamente el archivo plano estructurado `registros_semana13.json`. | Sí | `captura_consola_limpia.png` |
| P12 | Exportar CSV | Clic en exportar CSV | Debe descargar archivo CSV | Procesó las filas y descargó el archivo plano `registros_semana13.csv` para Excel. | Sí | `captura_consola_limpia.png` |

## Conclusión de pruebas

Escribe qué pruebas fallaron, qué corregiste y qué aprendiste.

Respuesta: | Al ejecutar el ciclo de pruebas iniciales con la captura de pantalla de los selectores vacíos, descubrimos que la aplicación completa fallaba de raíz por un error de sintaxis en `js/data.js` (una coma faltante) que congelaba los listeners de `js/app.js`. Tras corregir dicho error e inyectar la nueva expresión regular para restringir la entrada de caracteres especiales en el campo de municipio (`js/validators.js`), se repitieron todas las pruebas de la P01 a la P12 de forma manual. El formulario superó exitosamente cada escenario de datos válidos, inválidos y duplicados. Aprendí que el testing estructurado es indispensable para asegurar que las restricciones de software funcionen de forma armónica con la interfaz gráfica.

}