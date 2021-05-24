## Entregable Semana 7

# Estrategias Escenarios de Prueba

Se desarrollaron 3 estrategias de pruebas:

* Pool de datos a-priori
* Pool de datos dinámico (pseudo aleatorio)
* Escenarios aleatorios:
    * Escenario aleatorio FAKER
    * Escenario aleatorio KRAKEN

## Descripción de la generación de los casos:

## 1. Estrategia escenario a priori: Instrucciones Pruebas con datos Aleatorios MOCKAROO - Cypress

Se realizaron escenarios de pruebas bajo la estrategia de escenarios aleatorios usando Mockaroo como herramienta de generación de datos. Las pruebas se encuentran en cypress/integration/pool-datos-a-priori.

Cada escenario utilizado fue probado creando diferentes entradas no determinísticas que cambian en una nueva ejecución, tomando la data de los json generados con la herramienta, probando diferentes longitudes, caracteres especiales, cadenas vacías y forzando a generar errores sobre campos y formularios.

Para ejecutarla utilizar una instancia de Ghost version 3.42.5. Asegurarse que el puerto de salida es 2369. http://localhost:2369

Realizar la ejecución de instalación de dependencias npm install
Ejecutar Cypress desde node modules con el siguiente comando: ./node_modules/.bin/cypress open
No hay orden determinado para cada escenario de prueba se pueden ejecutar en desorden.

## 2. Instrucciones Pruebas Con Pool de Datos Dinámico (Pseudo Aleatorio): MOCKAROO - Cypress

Se implemento una api en Mockaroo con el fin de poder consumir dinamicamente los datos y poder aplicar correctamente la estrategia, para verificar el esquema guardado y la api construida se puede ingresar a:

1. https://mockaroo.com/
2. Con el correo j.zamudiop@uniandes.edu.co y password:Jhotec2013.
3. El json generado con el API REST (GET) es: https://my.api.mockaroo.com/miso_test_pruebas_automatizadas.json?key=467c1d80

Para ejecutarla utilizar una instancia de Ghost version 3.42.5. Asegurarse que el puerto de salida es 2368. http://localhost:2368
* Realizar la ejecución de instalación de dependencias `npm install`
* No olvide configurar el archivo login_credentials.json con el correo y password del administrador creado en la versión de Ghost 3.42.5
* Ejecutar Cypress desde node modules con el siguiente comando: `./node_modules/.bin/cypress open`
* No hay orden determinado para cada escenario de prueba se pueden ejecutar en desorden.

## 3. Instrucciones Pruebas Escenario Aleatorio 

### CYPRESS con FAKER

Se realizaron escenarios de pruebas bajo la estrategia de escenarios aleatorios usando Faker como herramienta de generación de datos. Las pruebas se encuentran en cypress/integration/datos-aleatorios-faker.

Cada escenario utilizado fue probado creando diferentes entradas no deterministicas que cambian en una nueva ejecución, probando diferentes longitudes, caracteres especiales, cadenas vacías y forzando a generar errores sobre campos y formularios.

Para ejecutarla utilizar una instancia de Ghost version 3.42.5. Asegurarse que el puerto de salida es 2369. http://localhost:2369

Realizar la ejecución de instalación de dependencias npm install
Ejecutar Cypress desde node modules con el siguiente comando: ./node_modules/.bin/cypress open
No hay orden determinado para cada escenario de prueba se pueden ejecutar en desorden.

### KRAKEN con FAKER

Tener funcionando Ghost en su versión 3.42.5 de forma local, asegurándose que el puerto de salida es http://localhost:2368/
Tener configurado Kraken en la maquina en la que se vaya a ejecutar la carpeta con las pruebas.
Tener ChomeDriver con la versión del navegador que se este usando.
Para cada una de las pruebas detalladas en los .feature, se debe tener las credenciales de acceso como administrador Ghost.
Los datos usados en las pruebas son : ma.zapataf@uniandes.edu.co como usuario admin y misomazf88 como contraseña.
Ejecutar por medio de consola el siguiente comando: bundle exec kraken-mobile setup y seleccionar 3 dispositivos web.
Ejecutar por medio de consola el siguiente comando: bundle exec kraken-mobile run.
La herramienta Kraken se ejecutará y podrá visualizar los snapshots de cada una de las pruebas.
Para visualizar el reporte en html puede hacerlo desde la ruta: "reports/*" en cada carpeta se encuentra cada uno de los 20 escenarios propuestos, para cada escenario se cuenta con 3 datos aleatorios ingresados a los campos usando faker.

Nota: Ver en el README los escenarios implementados con KRAKEN.