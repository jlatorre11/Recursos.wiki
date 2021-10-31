**Juan Felipe Latorre Gil**


# Arquitectura de solución analítica para Marketing – Website Optimization usando Enterprise BI in Azure with Azure Synapse Analytics
## Arquitectura de solución analítica
## 1. Descripción de las características generales de la arquitectura.

Se desea plantear una arquitectura como una solución para un proyecto de analítica descriptiva 1.0, más específicamente para un proyecto de marketing que monitorea el uso de una pagina web y se quiere realizar un tablero de control que permita observar las métricas de interés. La arquitectura que se va aplicar es la Enterprise BI in Azure with Azure Synapse Analytics, desarrollada por Microsoft. El siguiente link se puede ver el [Dasboard.](https://www.idashboards.com/dashboard-examples/marketing-dashboard/)

Esta arquitectura tiene como principal objetivo la extracción, transformación y carga (ETL) de datos desde una conexión vía API de google analytics a una base de datos SQL Server local y luego a Azure Synapse para transformarlos para su análisis usando la herramienta Power BI. 

## 2. Diagrama de la arquitectura propuesta.

A continuación se presenta la estructura general de la arquitectura Enterprise BI in Azure with Azure Synapse Analytics.

![arquitectura](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/data/images/enterprise-bi-synapse.png)

La integración con google analytics se va explicar más adelante.

## 3. Descripción detallada del componente y su justificación.

La arquitectura está compuesta por: 

**Data source:** Para esta arquitectura la fuente de datos será los datos solicitados vía API a google analytics, estos datos se van alojar en una base de datos SQL server local, los servicios de Azure permiten la implementación de esta parte de la arquitectura. Lo anterior es necesario ya que es en este punto donde la arquitectura se une con las fuentes de datos de interés, ya que posiblemente sea de interés conectarse a otras fuentes de información en el futuro y donde se encuentra el Staging Area de arquitectura, donde se extraen los datos necesarios para luego ser transformados. 

**Ingestion and data storage:** Luego de la extracción de datos, el almacenamiento de datos se hace mediante la tecnología Blob Storage, que permite copiar los datos antes de cargarlos en Azure Synapse, que es un sistema distribuido diseñado para realizar análisis de datos grandes. Este componente es relevante ya que es el que permite el correcto almacenamiento y procesamiento de los datos de interés.

**Analysis and reporting:** Los servicios de Microsoft Analysis Services, son las tecnologías que permiten modelar los datos de la solución analítica. Como se va hacer un análisis multidimensional se va a utilizar la tecnología SQL Server Analysis Services (SSAS). Para finalizar la herramienta Power BI va ser la herramienta para la construcción de los análisis OLAP y los tableros de control. Este componente es crucial ya que permite la construcción de la modelación de los datos, para luego hacer su análisis en los entregables solicitados. 

**Authentication:** la herramienta Azure Active Directory autentica a los usuarios que tienen permiso para tratar los datos  en Power bI. Este componente es que permite guardar la seguridad de los datos. 

## 4. Reflexión sobre el uso de la arquitectura propuesta para el proyecto.

Esta arquitectura permite una integración sencilla para las diferentes fuentes de datos que plantea el proyecto.También permite la construcción de modelos de datos multidimensionales que es un requisito clave del proyecto. Debido a lo anterior y su integración natural con Power BI el análisis OLAP y los tableros de control se pueden construir muy fácilmente mediante esta arquitectura. Por lo anterior esta arquitectura se puede aplicar al proyecto propuesto.

