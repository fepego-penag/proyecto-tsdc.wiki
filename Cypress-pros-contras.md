Para el desarrollo de las pruebas E2E se decidió por parte de los integrantes del grupo utilizar la herramienta Cypress y realizar los 20 escenarios solicitados, a continuación se describen los pros y contras de la herramienta Cypress:

**Pros**
1. Las apis de automatización de pruebas nos permiten realizar pruebas E2E para validar el sistema en escenarios más complejos y gracias a las pruebas realizadas podemos descubrir errores en el software y corregirlos a tiempo sin generar percances en ambientes de producción.
2. Cypress permite realizar la implementación de pruebas, sin necesidad de tener total dominio de la aplicación bajo pruebas.
3. Permite manejar diferentes niveles de búsqueda de elementos en el DOM, permitiendo generar una herramienta versátil ya que no siempre los developers manejan los mismos estandares para nombrar y colocar ids. permite generar pruebas con bastante confiabilidad de detección de errores y asserts sobre modales.
4. Nos permite realizar ‘screenshots’ y al mismo tiempo realiza videos con el paso a paso de la ejecución de los test, el dashboard nos permite ver reportes concretos y fiables de nuestros casos de prueba.

**Contras**
1. Es muy importante que la aplicación que se este evaluando cumpla con estándares mínimos de codificación y tenga patrones definidos en su diseño y arquitectura, ya que esto puede volver complejo la programación de scripts con cypress.
2. No permite ejecutar pruebas de más de un navegador en simultanea en la misma máquina.
3. Al ser una herramienta javascript sufre por los problemas generados por temas de seguridad como cross domain, redirecciones y pueden generar problemas con frameworks para entender paths relativos. 
4. Es una herramienta que no tiene soporte en navegadores como IE, Safari u Opera, y en dado caso de tener un requisito de que las aplicaciones web se ejecuten sin problemas en todos los navegadores, Cypress puede no seria una buena opción.
