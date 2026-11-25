# Implementación de una Arquitectura Integrada Big Data y BI — Maquipesa Ingenieros E.I.R.L.

 **Proyecto Final — Base de Datos Avanzadas y Big Data (NRC: 16811)**  
 **Universidad Privada del Norte (UPN)** | Facultad de Ingeniería — Carrera de Ingeniería de Sistemas Computacionales  
 **Sede:** Cajamarca – Perú | **Período:** 2026-2  
 **Repositorio oficial:** `https://github.com/purizagajean-jpapc/BigData-16811-.git`

---

Resumen Ejecutivo

**Maquipesa Ingenieros E.I.R.L.** (empresa del sector metalmecánico e industrial en Cajamarca y Trujillo dedicada a la fabricación de carrocerías, procesamiento de perfiles metálicos y mantenimiento de maquinaria pesada) ejecutaba sus consultas analíticas directamente sobre su base de datos transaccional normalizada (**3FN**), provocando bloqueos de tablas (`table locks`) y latencias promedio de **1,800 ms** en consultas simples y hasta **8,500 ms** en reportes consolidados mensuales.

Este proyecto diseña, implementa y valida experimentalmente una **arquitectura híbrida e integrada de Inteligencia de Negocios (BI) y Big Data** que desacopla las cargas operacionales (**OLTP**) de las analíticas (**OLAP**) y gestiona volúmenes masivos de registros estructurados y semiestructurados, logrando:

- **Reducción del 84.4 % en la latencia analítica** al pasar del entorno transaccional OLTP (**1,800 ms**) al Almacén de Datos dimensional en Esquema Estrella (**280 ms**).
- **Procesamiento masivo de hasta 500,000 registros a 165 ms** y un *throughput* de **3,030 filas/seg** mediante **Clustered Columnstore Indexes** y particionamiento lógico en SQL Server 2022.
- **Cumplimiento normativo (Ley N.° 29733)** mediante enmascaramiento dinámico de datos personales (`vw_ResumenPagosClientes`) y auditoría inmutable de costos mediante disparadores DML (`trg_AuditarCostoMantenimiento`).

---

Arquitectura de la Solución

La solución adopta una **arquitectura híbrida y desacoplada** organizada en cinco capas funcionales:
```text
+-----------------------------------+   +----------------------------------------+
|       FUENTES OPERACIONALES       |   |       TELEMETRÍA / LOGS DE PLANTA      |
|      BD_MAQUIPESA_OLTP (3FN)      |   |      Archivos CSV / JSON (500k docs)   |
+-----------------+-----------------+   +-------------------+--------------------+
                  |                                         |
                  v                                         v
+-----------------------------------+   +----------------------------------------+
|         ORQUESTACIÓN ETL          |   |       INGESTA MASIVA / BIG DATA        |
|    SSIS 2022 + T-SQL (UPSERT)     |   |  BULK INSERT + Columnstore / MongoDB   |
|       Staging: STG_MAQUIPESA      |   |       Staging_TelemetriaPlanta         |
+-----------------+-----------------+   +-------------------+--------------------+
                  |                                         |
                  +--------------------+--------------------+
                                       |
                                       v
                  +-----------------------------------------+
                  |      DATA WAREHOUSE (DW_MAQUIPESA)      |
                  |     5 Data Marts • Esquema Estrella     |
                  |     Clustered Columnstore + Partic.     |
                  +--------------------+--------------------+
                                       |
                                       v
                  +-----------------------------------------+
                  |       CAPA ANALÍTICA Y BI (OLAP)        |
                  |      SSAS + Power BI Desktop (DAX)      |
                  |       Dashboard Ejecutivo Integral      |
                  +-----------------------------------------+
```
