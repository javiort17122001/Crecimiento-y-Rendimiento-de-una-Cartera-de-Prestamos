# Analisis de una cartera de prestamós

Mejorar la toma de decisiones basada en datos en áreas clave de la operación de prestamos con la recopilacion, procesamiento y almacenacion de datos que permitan usar los datos con eficiencia con el objetivo de hacer un seguimiento de su rendimiento y crecimiento y preparar una serie de informes que ayuden al equipo a comprender mejor sus datos. Debido a esto se recopilara, preocesara y almacenara datos con BigQuery y se realizara informes mediante el uso de Looker para responder  preguntas comerciales en GCP.

# BigQuery

# Preguntas comerciales

* ¿Cómo podemos supervisar el flujo de dinero de mejor manera para asegurarnos de que el importe de los préstamos que otorgamos cada mes no sea mayor que los ingresos?
* ¿Cómo podemos identificar las principales razones por las que los clientes obtienen un préstamo de nuestra empresa?
* ¿Cómo podemos conocer la ubicación donde los clientes obtuvieron los préstamos?

# Descripcion y Procedimiento

Se tiene las tablas de customers y loan (prestamos) los que seran de principal utilidad para responder las preguntas comerciales, sin embargo no se tiene los estados en estos csv aunque por otro lado se tiene los estados en state (este arvhivo esta en Cloud Storage), por lo que es necesario extraerlo y crear una tabla en BigQuery. <br/>

<img width="900" height="600" alt="Captura de pantalla (9)" src="https://github.com/user-attachments/assets/553346de-e040-4ece-8c3a-0d3cdd69423b" /><br/>

Una vez creado esta tabla en BigQuery, para responder una de las preguntas comerciales es necesario ver la ubicacion de los clientes, por lo que se uniran las tablas loan y state mediante una consulta en BigQuery, mostrando los ID de los prestamos, la cantidad del prestamo y el estado de donde vino el prestamo.<br/>
<img width="900" height="600" alt="Captura de pantalla (10)" src="https://github.com/user-attachments/assets/69af016a-0349-4fd1-8f47-6bf8ce338e89" /><br/>

Y para crear un analisis a parte de estos datos es importante crear una tabla a partir de esta consulta<br/><br/>
<img width="900" height="600" alt="Captura de pantalla (11)" src="https://github.com/user-attachments/assets/d1e4f958-a645-497f-8b00-0a19b9049368" /><br/>

Por otro lado necesitamos las razones de los prestamos, las cuales estan como datos anidados en la tabla loan, por lo que es necesarion consultarlos.<br/><br/>
<img width="900" height="600" alt="Captura de pantalla (12)" src="https://github.com/user-attachments/assets/547d163e-4e98-436a-8dd1-6091104c62e6" /><br/>

Sin embargo se observa desde primera vista que hay razones repetidas, debido esto es importante a que solo es necesario todas las razones distintas dentro de la base de datos, para esto es necesario aplicar una consulta con el uso de la funcion DISTINCT

Ahora para supervisar el flujo del dinero en los prestamos, es necesario ver el numero de prestamos, asi como la cantidad de dinero total de cada uno de los años, para esto se realizan las siguientes consultas<br/><br/>

<img width="900" height="600" alt="Captura de pantalla (14)" src="https://github.com/user-attachments/assets/0dadc469-3b00-4a45-ac0a-f6ea8cf81723" /><br/><br/>

<img width="900" height="600" alt="Captura de pantalla (19)" src="https://github.com/user-attachments/assets/6c02dde5-7de7-44d0-99f9-fb7961cb2cb0" /><br/><br/>

# Looker

# Preguntas comerciales

* ¿Cuál es el importe total pendiente de todos los préstamos?
* ¿Cuál es el porcentaje de préstamos pendientes en cada categoría de estado?
* ¿Qué estados tienen la mayor cantidad de préstamos pendientes?
* ¿Qué clientes son propietarios de su vivienda y tienen préstamos vigentes?

# Descripcion y Procedimiento
Para responder cada una de las preguntas comerciales, se realizara un grafico para cada pregunta comercial, los cuales se describiran a continuacion

1. Para saber el importe total de los prestamos, se calculara la suma de los prestamos de la tabla loan y se mostrara en una visualizacion de un solo valor, esta visualizacion esta a la derecha, llamda Total Amount of Outstanding Loans
3. Para obtener el porcentaje de cada estado de los prestamos, lo mejor es usar un grafico circular o de pastel, esto eligiendo la dimension de estado de los prestamos con la medida de la suma de los prestamos
4. Para saber lps estados con mayor cantidad de préstamos, una grafica de barras es una buena visualizacion con el uso de dimension stados y con la medida del recuento de prestamos y asignar un limite de 10 barras
5. Para esta ultima pregunta comercial, se visualizaron los clientes con mayor ingreso, junto a su estado y su interes de prestamo en una tabla para mostrar toda esta informacion claramente filtrando aquellos clientes con propiedad propia y tengan prestamos vigentes.

Al final se obtiene el panel en Looker
<img width="1700" height="700" alt="Captura de pantalla (22)" src="https://github.com/user-attachments/assets/ecc6e8f2-731f-4fc7-9191-9352e3e1a1c0" />

# Conclusiones

Mediante BigQuery se realizo el proceso ETL y analice tablas con transacciones mayores a 200 mil filas y mostre un dashboard con dichos datos para contestar preguntas comerciales, la combinacion de BigQuery y Looker es una visualizacion estable  para analizar varios años de datos historicos en unos pocos segundos, todo esto en la plataforma de Google Cloud, mejorando las velocidades de transformacion de datos, consulta y visualizacion sin la necesidad de herramientas extrernas 

Ademas l diseño de dashboard en Looker permitio explorar, crear métricas clave asi como filtrar las transacciones por region o año. Por otro lado se definieron métricas con LookML eliminando la discrepancia en los informes.

El analisis de BigQuery y Looker permitio notar la cantidad de prestamos, las razones de los prestamos y los estados de donde provienen los prestamos, esto ayudo a garantizar la salud financiera de la empresa y la estabilizacion del sistema, asi como se identifico patrones de los clientes con mayores prestamos y zonas del pais de Estados Unidos  con mayores prestamos, asi se identifico aquellos agentes y estados con mayor demanda de capital, asi como posiblemente mejor historial crediticio lo que permite oportunidades de mejores y mayores prestamos.





