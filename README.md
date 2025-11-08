# Análisis Descriptivo y Dashboard Power BI

Este repositorio contiene un **análisis de negocio** desarrollado en **Power BI**, que incluye la construcción de un modelo relacional entre distintas tablas y un **dashboard interactivo** con indicadores clave de desempeño.  
También se incorpora un **informe descriptivo en PDF** con conclusiones, recomendaciones estratégicas y posibles aplicaciones de modelos de IA o ML para generar ventajas competitivas.

---

## Contenido del repositorio

- **`PruebaData.pbix`** → Dashboard en Power BI con las visualizaciones y métricas desarrolladas.  
- **`Análisis descriptivo.pdf`** → Documento con el análisis del comportamiento del negocio, hallazgos clave y recomendaciones.  

---

## Estructura del modelo de datos

El modelo relacional se construyó a partir de tres tablas principales:

- **VENTAS:**  
  Contiene los registros de ventas asociadas a cada cliente (nombre y apellido).  
  Un cliente puede tener una o varias ventas.

- **CLIENTES:**  
  Incluye información de la **ubicación** (ciudad y país) y el **tipo de cliente** (persona o empresa).

- **COBROS:**  
  Relacionada con las **VENTAS** mediante el **Nro de Factura**.  
  Una venta puede dividirse en varios cobros.

---

## Indicadores desarrollados

El análisis incluye las siguientes métricas y visualizaciones:

1. Relaciones correctas entre tablas del modelo.  
2. **Volumen de facturas** discriminado por **impuestos, mes y día**.  
3. **Cantidad de clientes** por **mes y día**.  
4. **Cantidad de ventas** por **mes y día**.  
5. **Cantidad de ventas por ubicación** (ciudad y país).  
6. **Cantidad de cobros realizados** por **mes y día**.  
7. **Volumen de cobros** por **mes y día**.  
8. **Análisis descriptivo general** del estado del negocio.

---

## Análisis y recomendaciones

El documento PDF presenta:

- Análisis detallado del comportamiento de cada métrica.  
- Identificación de tendencias de ventas y cobros.  
- Comparación de desempeño por ubicación.  
- Recomendaciones estratégicas para la toma de decisiones.  
- Propuestas de uso de **IA o ML** para predicciones y optimización de resultados.

---

##  Autor

**Laura Serrano**  
Ingeniera de Datos | Power BI | SQL | Machine Learning  
serranolaura337@gmail.com

---
