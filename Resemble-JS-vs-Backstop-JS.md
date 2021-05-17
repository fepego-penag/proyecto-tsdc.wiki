## PROS

### Resemble JS

* Excelente documentación para efectuar scripts de comparación
* Corta curva de aprendizaje 
* Los valores de cambios pueden no ser precisos si se tiene diferentes elementos dinámicos, significaría subir los umbrales para que sea efectiva la prueba 
* Puede realizar comparaciones por regiones si se requiere
* Las regiones también podrían ser ignoradas si no es necesaria su validación y optimizar la prueba.

### Backstop JS

* Facilita la evaluación de los cambios ya que los resalta sobre el screenshot
* Soporta varios tipos de vista, los mas comunes phone, tablet y desk
* Permite la comparación de una versión productiva frente a una versión de desarrollo
* Identifica cambios sutiles que para un tester podrían ser difíciles de detectar  
* Cuenta con reportes de errores detectados sobre la interfaz de usuario 

## CONS

### Resemble JS

* Requiere de alto mantenimiento de los casos de prueba, si la GUI cambia con alta frecuencia.
* La comparación de la imagen esta basada en la coincidencia de pixeles, esto puede generar issues que no son de gran relevancia. Para comprender la herramienta es bastante útil, pero quizás esto pueda causar algunas dificultades en aplicaciones de mayor complejidad.

### Backstop JS

* Cuando la pagina tarda en cargar, puede generar falsos positivos al tomar un screenshot incoherente con el escenario ejecutado
* Pueden ocurrir desactualizaciones de los escenarios si la identificación de los selectores se modifica.
* Requiere de conocimientos de programación, no es muy adecuada para testers manuales.