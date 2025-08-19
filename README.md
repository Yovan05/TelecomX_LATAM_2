# 📊 Análisis de perdida de clientes de TelecomX

Esta es la continuacion del analisis de TelecomX

## 📂 Datos utilizados
Los datos provienen del archivo csv disponibles en GitHub:


- **[datos_tratados](https://github.com/Yovan05/TelecomX_LATAM_2/blob/b14afb03ca076fa3e05fd9a5d892d835572dd924/datos_tratados.csv)**

El archivo contiene:
- `customerID`: número de identificación único de cada cliente
- `Churn`: si el cliente dejó o no la empresa
- `gender`: género (masculino y femenino)
- `SeniorCitizen`: información sobre si un cliente tiene o no una edad igual o mayor a 65 años
- `Partner`: si el cliente tiene o no una pareja
- `Dependents`: si el cliente tiene o no dependientes
- `tenure`: meses de contrato del cliente
- `PhoneService`: suscripción al servicio telefónico
- `MultipleLines`: suscripción a más de una línea telefónica
- `InternetService`: suscripción a un proveedor de internet
- `OnlineSecurity`: suscripción adicional de seguridad en línea
- `OnlineBackup`: suscripción adicional de respaldo en línea
- `DeviceProtection`: suscripción adicional de protección del dispositivo
- `TechSupport`: suscripción adicional de soporte técnico, menor tiempo de espera
- `StreamingTV`: suscripción de televisión por cable
- `StreamingMovies`: suscripción de streaming de películas
- `Contract`: tipo de contrato
- `PaperlessBilling`: si el cliente prefiere recibir la factura en línea
- `PaymentMethod`: forma de pago
- `Charges.Monthly`: total de todos los servicios del cliente por mes
- `Charges.Total`: total gastado por el cliente
- `gasto_diario`: gasto diario del cliente

## 🛠 Tecnologías utilizadas
- **Python** como lenguaje de programacion
- **Pandas** para la manipulación de datos
- **pickle** para la exportancion del modelo
- **sklearn** para el entrenamiento de los modelos
- **Plotly** para la visualizacion de graficas dinamicas   
- **Google collab** para la ejecución y documentación del análisis
  
## 📋 Secciones del proyecto

1. **Preparacion de datos**  
   Se subio el archivo a Google collab y desde ahi se cargo el archivo de la base de datos usando `pd.read_csv`.

2. **Correlacion y seleccion de variables**  
   Se analizaron los datos y posteriormente se limpiaron y depuraron de tal forma que se eliminaran las inconsistencia y se tranformaron los tipos de datos para una mejor manipulacion de los mismos, ademas de analizar su correlacion entre los mismo.

3. **Modelado predictivo**  
   Se crearon y entrenaron los distintos modelos.

4. **Interpretacion y conclusiones**  
   Se recopilaron los datos recabados y se expusieron en este apartado de forma de que quedara mas claro todos los hallazgos encontrados, asi como exponer la conclusion y proposicion de recomendaciones.

