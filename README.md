# Implementación de una Arquitectura Integrada Big Data e Inteligencia de Negocios para la Optimización del Procesamiento Analítico y Gestión Operativa en Maquipesa Ingenieros E.I.R.L.

[![Universidad](https://img.shields.io/badge/UPN-Ingenier%C3%ADa%20de%20Sistemas%20Computacionales-003366?style=for-the-badge)](https://www.upn.edu.pe/)
[![Curso](https://img.shields.io/badge/Curso-Base%20de%20Datos%20Avanzadas%20y%20Big%20Data-1f6feb?style=for-the-badge)]()
[![NRC](https://img.shields.io/badge/NRC-16811%20%7C%202026--2-2ea043?style=for-the-badge)]()
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2022%20Developer-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)]()
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-PySpark%20%2F%20Spark%20SQL-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)]()
[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%26%20Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)]()

> **Institución:** Universidad Privada del Norte (UPN) — Sede Cajamarca, Perú  
> **Facultad:** Facultad de Ingeniería — Carrera de Ingeniería de Sistemas Computacionales  
> **Asignatura:** Base de Datos Avanzadas y Big Data (`NRC: 16811`)  
> **Docente:** Ing. Uriarte Cortegana, Kenny Jhoel  
> **Empresa Caso de Estudio:** Maquipesa Ingenieros E.I.R.L. (Cajamarca y Trujillo)  
> **Versión Entregable:** `v1.0.3` (Período Académico `2026-2`)

---

## Tabla de Contenidos

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [Contexto Empresarial y Problema de Ingeniería](#2-contexto-empresarial-y-problema-de-ingeniería)
3. [Objetivos del Proyecto](#3-objetivos-del-proyecto)
4. [Stakeholders, Requerimientos y Criterios de Éxito](#4-stakeholders-requerimientos-y-criterios-de-éxito)
5. [Arquitectura Integrada y Decisiones de Ingeniería](#5-arquitectura-integrada-y-decisiones-de-ingeniería)
6. [Diseño de la Solución de Inteligencia de Negocios (BI)](#6-diseño-de-la-solución-de-inteligencia-de-negocios-bi)
7. [Diseño de la Solución Big Data y Procesamiento Distribuido](#7-diseño-de-la-solución-big-data-y-procesamiento-distribuido)
8. [Seguridad, Gobernanza, Auditoría y Ética de Datos](#8-seguridad-gobernanza-auditoría-y-ética-de-datos)
9. [Estructura del Repositorio](#9-estructura-del-repositorio)
10. [Guía de Instalación, Despliegue y Reproducibilidad](#10-guía-de-instalación-despliegue-y-reproducibilidad)
11. [Diseño Experimental y Resultados Cuantitativos](#11-diseño-experimental-y-resultados-cuantitativos)
12. [Hallazgos Analíticos y Visualizaciones](#12-hallazgos-analíticos-y-visualizaciones)
13. [Manifiesto de Evidencias Técnicas (E-01 a E-16)](#13-manifiesto-de-evidencias-técnicas-e-01-a-e-16)
14. [Equipo de Desarrollo y Contribuciones](#14-equipo-de-desarrollo-y-contribuciones)
15. [Declaración de Uso Responsable de Inteligencia Artificial](#15-declaración-de-uso-responsable-de-inteligencia-artificial)
16. [Referencias Bibliográficas](#16-referencias-bibliográficas)

---

## 1. Resumen Ejecutivo

El presente repositorio contiene el código fuente, modelos dimensionales, paquetes ETL, cuadernos de procesamiento distribuido, tableros ejecutivos y evidencias experimentales desarrollados para **Maquipesa Ingenieros E.I.R.L.**, empresa del sector metalmecánico e industrial con sedes operativas en **Cajamarca** y **Trujillo**.

Ante la degradación operativa generada por ejecutar consultas analíticas complejas directamente sobre tablas transaccionales normalizadas en Tercera Forma Normal (`3FN`), se diseñó e implementó una **arquitectura híbrida desacoplada** que integra:

* **Capa Operacional (`BD_MAQUIPESA_OLTP`):** Base de datos transaccional en Microsoft SQL Server 2022 con integridad referencial estricta, vistas seguras con enmascaramiento de identidad (`vw_ResumenPagosClientes`) y auditoría inmutable de costos mediante disparadores DML (`trg_AuditarCostoMantenimiento`).
* **Capa Analítica Dimensional (`DW_MAQUIPESA`):** Almacén de Datos diseñado bajo la metodología *bottom-up* de Ralph Kimball en **Esquema Estrella**, compuesto por **5 Data Marts** (`Ventas`, `Mantenimiento`, `Inventario`, `Nómina` y `Flota`) alimentados mediante flujos ETL automatizados en **SQL Server Integration Services (SSIS)** y procedimientos `MERGE` (`UPSERT`).
* **Capa de Procesamiento Masivo y Distribuido (Big Data):** Optimización de almacenamiento columnar en SQL Server 2022 mediante **Clustered Columnstore Indexes** y particionamiento lógico por fecha, complementada con un entorno de análisis exploratorio distribuido en **Apache Spark (`PySpark` / `Spark SQL`)** sobre Google Colab.
* **Capa de Visualización Ejecutiva:** Tableros interactivos en **Microsoft Power BI Desktop / Service** con indicadores financieros, operativos y de inventario filtrables por sede y período.

### Impacto Cuantitativo Validado

| Métrica Clave | Línea Base (`OLTP 3FN`) | Solución BI (`DW Estrella`) | Solución Optimizada (`Columnstore`) | Mejora Lograda |
| :--- | :---: | :---: | :---: | :---: |
| **Latencia Media de Consulta** | `1,800 ms` | `280 ms` | `165 ms` | **-84.4%** (DW) / **-90.8%** (CCI) |
| **Throughput de Lectura** | `55 filas/s` | `535 filas/s` | `3,030 filas/s` | **9.7x** (DW) / **55.1x** (CCI) |
| **Consumo de CPU** | `80%` | `25%` | `30%` | **-68.7%** carga de procesador |
| **Bloqueos en Producción (`Table Locks`)** | Frecuentes | `0` (Desacoplado) | `0` (Desacoplado) | **100% eliminación de bloqueos** |

### Accesos Directos a Entregables Externos

* **Repositorio Oficial GitHub:** [`https://github.com/purizagajean-jpapc/BigData-16811-.git`](https://github.com/purizagajean-jpapc/BigData-16811-.git)
* **Tablero Ejecutivo Interactivo (Power BI Service):** [Abrir Dashboard Maquipesa E.I.R.L.](https://app.powerbi.com/links/Hj5G9AqbuM?ctid=48ba00e0-002e-4cb0-b501-07385d34ec34&pbi_source=linkShare)
* **Cuaderno Analítico Distribuido (Google Colab - PySpark / Spark SQL):** [Abrir `MaquipesaEIRL.ipynb`](https://colab.research.google.com/drive/1Dm79edmZ8BuW6WmNylyCk-cTViEB-SzA?usp=sharing)

---

## 2. Contexto Empresarial y Problema de Ingeniería

### 2.1 Perfil de la Organización
**Maquipesa Ingenieros E.I.R.L.** es una empresa industrial dedicada a la fabricación de carrocerías (furgones, tolvas, cisternas), procesamiento de perfiles metálicos (planchas y tubos de acero, inox, cobre, bronce, titanio, aluminio y PVC) y mantenimiento preventivo/correctivo de maquinaria pesada (tornos convencionales, fresadoras, cizallas CNC, soldadoras MIG/TIG, prensas excéntricas, cabinas de pintura y bombas hidráulicas).

### 2.2 Diagnóstico de la Problemática
En su operación diaria, la empresa registra ventas, contratos, turnos de trabajo, horas extras, órdenes de mantenimiento, movimientos de almacén y pagos en un entorno transaccional (`OLTP`). Sin embargo, la toma de decisiones estratégicas enfrentaba tres cuellos de botella críticos:

1. **Contención de Recursos y Bloqueos (`Table Locks`):** Ejecutar consultas analíticas con múltiples uniones (`JOIN`) y agrupaciones (`GROUP BY`) directamente sobre las tablas normalizadas (`3FN`) de producción generaba bloqueos y degradaba la concurrencia del personal operativo.
2. **Alta Latencia Analítica:** Las consultas analíticas simples promediaban **`1.8 segundos` (`1,800 ms`)**, mientras que los reportes consolidados mensuales alcanzaban hasta **`8.5 segundos`**, impidiendo el monitoreo ágil de rentabilidad e inventario.
3. **Fragmentación e Inconsistencia de Datos:** La ausencia de un repositorio histórico unificado y de controles de auditoría dificultaba rastrear modificaciones en costos de mantenimiento y consolidar indicadores entre las sedes de Cajamarca y Trujillo.

### 2.3 Formulación del Problema
> *¿De qué manera una arquitectura integrada de Inteligencia de Negocios y Big Data optimiza el tiempo de procesamiento analítico y la toma de decisiones en la empresa industrial Maquipesa Ingenieros E.I.R.L.?*

---

## 3. Objetivos del Proyecto

### 3.1 Objetivo General
Diseñar e implementar una solución integral de Inteligencia de Negocios y Big Data para la empresa **Maquipesa Ingenieros E.I.R.L.**, reduciendo la latencia de procesamiento de consultas analíticas en al menos un **70%** y consolidando la información operativa en tableros estratégicos verificables.

### 3.2 Objetivos Específicos
* **OE-01 (Modelado Dimensional):** Modelar e implementar un Data Warehouse dimensional (`DW_MAQUIPESA`) con cinco Data Marts (`Ventas`, `Nómina`, `Mantenimiento`, `Inventario` y `Flota`) bajo esquemas en estrella siguiendo la metodología de Ralph Kimball.
* **OE-02 (Automatización ETL y Gobernanza T-SQL):** Desarrollar flujos automatizados de Extracción, Transformación y Carga (`ETL`) en SSIS y lógica procedimental en base de datos (`Stored Procedures`, funciones de enmascaramiento y `Triggers` de auditoría) asegurando integridad transaccional y calidad de datos al 100%.
* **OE-03 (Procesamiento Masivo y Distribuido):** Implementar almacenamiento columnar (`Clustered Columnstore Indexes`) y particionamiento en SQL Server 2022, complementado con un entorno de análisis exploratorio distribuido basado en **Apache Spark (`Spark SQL` / `PySpark`)** en Google Colab para ejecutar consultas multidimensionales, tablas de contingencia (`stat.crosstab`) y validaciones estadísticas.
* **OE-04 (Validación Experimental):** Ejecutar un experimento controlado que compare cuantitativamente el rendimiento (latencia, *throughput* y uso de CPU/RAM) entre consultas transaccionales (`OLTP 3FN`), dimensionales (`OLAP Estrella`) y estructuras columnares masivas.

---

## 4. Stakeholders, Requerimientos y Criterios de Éxito

### 4.1 Matriz de Stakeholders y KPIs de Negocio

| Stakeholder / Rol | Necesidad de Información / Decisión | Indicador Clave (KPI) | Granularidad | Meta / Criterio de Éxito |
| :--- | :--- | :--- | :--- | :--- |
| **Gerente General** *(Luis Miguel Gutiérrez Díaz)* | Conocer la rentabilidad neta por cliente y línea de carrocería (furgón, tolva, cisterna) para definir políticas de precios. | Margen Neto % y Total Ingresos | Mensual / Cliente / Producto | Margen neto `> 20%` y tablero BI con latencia `< 500 ms` |
| **Jefe de Producción / Taller** | Supervisar el avance de órdenes, carga operativa por equipo/agente y disponibilidad de maquinaria de corte y soldadura. | Disponibilidad de Maquinaria % y Costo de Mantenimiento | Equipo / Servicio / Mes | Disponibilidad `> 95%` y trazabilidad inmutable de costos al 100% |
| **Administrador** | Evaluar el impacto de las horas extras del personal técnico en el gasto consolidado de planilla. | Porcentaje de Horas Extras (`HE / Horas Base * 100`) | Quincenal / Técnico / Sede | Reducción de sobrecostos de nómina en `15%` (`HE < 5%`) |
| **Encargado de Almacén** | Controlar el stock físico y la rotación de planchas y tubos metálicos para planificar compras a proveedores. | Índice de Rotación de Inventario y Valor de Movimientos | Insumo / Almacén / Mes | Rotación `> 4 veces` y visibilidad en tiempo real de egresos |

### 4.2 Requerimientos Funcionales y No Funcionales

* **RF-01 (Carga ETL Automatizada):** Extracción, transformación y carga incremental (`UPSERT`) desde `BD_MAQUIPESA_OLTP` hacia `DW_MAQUIPESA` fuera del horario operativo mediante paquetes SSIS y SQL Server Agent.
* **RF-02 (Data Marts Dimensionales):** Estructuración de 5 Data Marts en Esquema Estrella dentro de SQL Server 2022 con claves sustitutas y manejo explícito de valores desconocidos (`clave -1`).
* **RF-03 (Procesamiento Analítico Masivo):** Soporte para agregaciones sobre volúmenes históricos de hasta 500,000+ registros mediante índices agrupados columnares y análisis distribuido en PySpark.
* **RNF-01 (Latencia y Rendimiento):** Tiempo de respuesta de consultas analíticas multidimensionales `<= 500 ms` (reducción mínima del 70% respecto a los `1,800 ms` de la línea base OLTP) y renderizado visual en Power BI `< 1 segundo`.
* **RNF-02 (Desacoplamiento y Disponibilidad):** Cero bloqueos de tablas (`0% table locks`) sobre la base operacional durante la ejecución de reportes gerenciales o cargas masivas.
* **RNF-03 (Seguridad y Privacidad - Ley N.° 29733):** Enmascaramiento dinámico/estructural de DNI, RUC y teléfonos en vistas analíticas (`vw_ResumenPagosClientes`) y auditoría DML inmutable (`trg_AuditarCostoMantenimiento`).

---

## 5. Arquitectura Integrada y Decisiones de Ingeniería

### 5.1 Evaluación de Alternativas Arquitectónicas

| Alternativa Evaluada | Criterios Ponderados | Ventajas Técnicas | Limitaciones / Riesgos | Decisión |
| :--- | :--- | :--- | :--- | :---: |
| **Alt. 1: Arquitectura Híbrida (SQL Server 2022 + SSIS + Spark SQL en Colab + Power BI)** | Rendimiento (40%), Escalabilidad (30%), Costo (30%) | Desacopla OLTP y OLAP; combina índices columnares en SQL Server con procesamiento distribuido en Spark SQL sin licenciamiento cloud adicional. | Requiere cargar scripts/datasets al reiniciar la sesión efímera de Google Colab. | **SELECCIONADA** |
| **Alt. 2: 100% Relacional (Solo SQL Server 3FN)** | Costo (40%), Complejidad (40%), Rendimiento (20%) | Curva de aprendizaje baja y administración centralizada. | Saturación de I/O en disco y bloqueos severos al cruzar tablas transaccionales masivas. | Descartada |
| **Alt. 3: Data Lake 100% en la Nube (AWS / Azure)** | Escalabilidad (50%), Disponibilidad (30%), Costo (20%) | Escalabilidad elástica sin mantenimiento de hardware local. | Costo mensual recurrente elevado para el presupuesto operativo de la PYME. | Descartada |

### 5.2 Flujo de Datos End-to-End

```text
+-----------------------------------------------------------------------------------+
|                        1. CAPA OPERACIONAL (BD_MAQUIPESA_OLTP)                    |
|  Microsoft SQL Server 2022 (Modelo Normalizado 3FN: Ventas, Taller, Almacén, RRHH) |
|  • Seguridad: Vistas enmascaradas (vw_ResumenPagosClientes - Ley N.° 29733)       |
|  • Auditoría: Triggers DML inmutables (trg_AuditarCostoMantenimiento)             |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          | Extracción Delta / Logs CSV (BULK INSERT)
                                          v
+-----------------------------------------------------------------------------------+
|                   2. ÁREA DE ENSAYO Y ORQUESTACIÓN ETL (SSIS 2022)                |
|  • Staging Area (STG_MAQUIPESA): Limpieza (LTRIM/RTRIM), estandarización, dedup.  |
|  • Calidad de Datos: Asignación de clave sustituta (-1) para nulos/huérfanos.     |
|  • Carga Incremental: Estrategia UPSERT (MERGE T-SQL) y SCD Tipo 1 / Tipo 2.       |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          | Carga Dimensional Nocturna (SQL Agent)
                                          v
+-----------------------------------------------------------------------------------+
|                 3. DATA WAREHOUSE Y PROCESAMIENTO MASIVO (DW_MAQUIPESA)            |
|  • 5 Data Marts en Esquema Estrella (Kimball Bottom-Up)                           |
|  • Optimización Big Data: Clustered Columnstore Indexes + Particionamiento Fecha  |
+--------------------+--------------------------------------------+-----------------+
                     |                                            |
        Conexión Nativa (DAX)                        Ingesta de Scripts / Catálogo SQL
                     v                                            v
+---------------------------------------+    +--------------------------------------+
|    4A. INTELIGENCIA DE NEGOCIOS       |    |   4B. ANALÍTICA DISTRIBUIDA (SPARK)  |
|    Microsoft Power BI Desktop         |    |   Apache Spark (PySpark / Spark SQL) |
|  • Panel Gestión Comercial/Financiera |    |   Google Colab (MaquipesaEIRL.ipynb) |
|  • Panel Control Operativo/Inventario |    |  • Matrices stat.crosstab & Skewness |
+---------------------------------------+    +--------------------------------------+
```

---

## 6. Diseño de la Solución de Inteligencia de Negocios (BI)

El Almacén de Datos **`DW_MAQUIPESA`** fue modelado bajo la metodología dimensional *bottom-up* de Ralph Kimball en **Esquema Estrella**, desnormalizando las dimensiones para minimizar el número de uniones (`JOIN`) y maximizar la velocidad de agregación en Power BI.

### 6.1 Esquemas Dimensionales Implementados

1. **Data Mart de Ventas y Comercial (`hechos_ventas` / `Fact_Ventas`)**
   * **Métricas (Hechos):** `total_venta`, `cantidad`, margen neto.
   * **Dimensiones:**
     * `dim_tiempo` (`id_tiempo`, `fecha`, `dia`, `mes`, `trimestre`, `año`, `dia_semana`, `semana_año`)
     * `dim_cliente` (`id_cliente`, `nombre_completo`, `apellidos_cliente`, `direccion`, `ciudad`, `pais`, `email`, `telefono`)
     * `dim_producto` (`id_producto`, `nombre_producto`, `tipo_producto`, `categoria_producto`, `precio_unitario`, `stock_minimo`)
     * `dim_tienda` (`id_tienda`, `nombre_tienda`, `direccion`, `ciudad`, `pais`, `region`, `gerente`)
     * `dim_empleado` (`id_empleado`, `nombre_completo`, `apellidos_empleado`, `cargo`, `fecha_contratacion`, `salario`)

2. **Data Mart de Mantenimiento y Tickets (`hechos_tickets` / `Fact_Mantenimiento`)**
   * **Métricas (Hechos):** `tiempo_resolucion`, `tiempo_respuesta`, `valoracion_satisfaccion`, costo de servicio.
   * **Dimensiones:** `dim_fecha_apertura`, `dim_usuario`, `dim_agente`, `dim_servicio` (maquinaria/servicio técnico), `dim_prioridad`.

3. **Data Mart de Inventario y Movimientos (`hechos_movimientos` / `Fact_MovimientosInventario`)**
   * **Métricas (Hechos):** `cantidad_stock`, `valor_stock`.
   * **Dimensiones:** `dim_fecha`, `dim_articulo` (`nombre_articulo`, `tipo_articulo`, `categoria_articulo`, `stock_minimo`), `dim_almacen` (`nombre_almacen`, `ubicacion`, `capacidad_total`), `dim_proveedor` (`nombre_proveedor`, `contacto_principal`, `telefono`), `dim_tipo_movimiento`.

4. **Data Mart de Nómina (`Fact_PagosNomina`)**
   * **Métricas (Hechos):** Salario base, monto horas extras, bonificaciones, gasto total planilla.
   * **Dimensiones:** `Dim_Empleado`, `Dim_Cargo`, `Dim_Sede`, `Dim_Tiempo`.

5. **Data Mart de Flota (`Fact_UsoFlota`)**
   * **Métricas (Hechos):** Horas operativas, kilometraje/uso, disponibilidad mecánica.
   * **Dimensiones:** `Dim_Equipo`, `Dim_Chofer`, `Dim_Ubicacion`, `Dim_Tiempo`.

### 6.2 Calidad y Reglas ETL (`STG_MAQUIPESA` $\rightarrow$ `DW_MAQUIPESA`)

* **Completitud (`100%`):** Todo registro proveniente de `BD_MAQUIPESA_OLTP` con atributos foráneos nulos (`98.5%` completitud inicial) es mapeado automáticamente a una fila miembro desconocida con clave sustituta **`-1`**, erradicando registros huérfanos.
* **Unicidad (`0%` duplicados):** Eliminación del `0.5%` de duplicados detectados en origen mediante filtrado determinístico en el área de ensayo (`Staging`) antes de ejecutar las sentencias `MERGE` (`UPSERT`).
* **Estandarización:** Limpieza de espacios (`LTRIM`/`RTRIM`), homologación de cadenas a mayúsculas y validación de tipos fuertes (`INT`, `DECIMAL(10,2)`, `DATETIME2`, `VARCHAR`).

---

## 7. Diseño de la Solución Big Data y Procesamiento Distribuido

Para responder a la creciente volumetría de registros históricos y logs de telemetría industrial sin incurrir en costos de infraestructura cloud de pago, la arquitectura combina dos motores complementarios:

### 7.1 Ingeniería Columnares y Particionamiento en SQL Server 2022
* **Ingesta Masiva por Lotes (`BULK INSERT`):** Carga de archivos planos `.CSV` de telemetría y eventos de planta (`500,000+` registros) hacia `Staging_TelemetriaPlanta` utilizando `TABLOCK`, alcanzando tasas de ingesta sostenidas de **`2,800 filas/s`** sin afectar las tablas transaccionales.
* **Índices Agrupados Columnares (`Clustered Columnstore Indexes`):** Aplicados sobre las tablas de hechos masivas, logrando una compresión física en disco de hasta **80%** y acelerando las agregaciones analíticas al leer únicamente las columnas proyectadas.
* **Particionamiento Lógico por Fecha (`IdFecha`):** Habilita *partition pruning* en el optimizador de consultas de SQL Server, reduciendo drásticamente las lecturas de I/O en disco.

### 7.2 Procesamiento Distribuido con Apache Spark (`PySpark` / `Spark SQL`)
En el cuaderno reproducible **`MaquipesaEIRL.ipynb`** (Google Colab), se levanta una sesión distribuida de Apache Spark para ingestar los scripts del modelo relacional y dimensional (`Tablas.sql`, `Inserts.sql`, `Hechos_y_Dim.sql` y `Llenado de Modelos Estrella.sql`) y ejecutar analítica avanzada en memoria:
* **Consultas SQL Distribuidas:** Cruce multidimensional sobre `hechos_ventas`, `dim_cliente`, `dim_producto` y `dim_tiempo`.
* **Matrices de Contingencia (`stat.crosstab`):** Análisis cruzado de frecuencia de compra entre los clientes principales y los períodos mensuales (`2026-01` a `2026-05`).
* **Evaluación Estadística Descriptiva:** Cálculo distribuido de media, mediana, desviación estándar y coeficiente de asimetría (*skewness*) sobre los montos facturados (`total_venta`).

---

## 8. Seguridad, Gobernanza, Auditoría y Ética de Datos

El proyecto cumple rigurosamente con la **Ley N.° 29733 (Ley de Protección de Datos Personales del Perú)**, el **Código de Ética del Colegio de Ingenieros del Perú (CIP - Ley N.° 28858)** y el **Código de Ética de la ACM**:

1. **Enmascaramiento de Datos Personales (`vw_ResumenPagosClientes`):**  
   Se restringió el acceso directo de los usuarios analíticos/Power BI a las tablas base transaccionales. En su lugar, consumen vistas seguras que enmascaran los dígitos centrales de documentos de identidad mediante T-SQL:
   ```sql
   CREATE VIEW vw_ResumenPagosClientes AS
   SELECT
       c.ClienteID,
       c.RazonSocial,
       STUFF(c.NumeroDocumento, 4, 4, 'XXXX') AS DocumentoEnmascarado,
       SUM(f.MontoTotal) AS TotalFacturado
   FROM Clientes c
   JOIN Facturas f ON c.ClienteID = f.ClienteID
   GROUP BY c.ClienteID, c.RazonSocial, c.NumeroDocumento;
   ```
2. **Auditoría Inmutable de Costos (`trg_AuditarCostoMantenimiento`):**  
   Para prevenir alteraciones accidentales o fraudulentas en los costos históricos de mantenimiento de maquinaria, se implementó un disparador `AFTER UPDATE` que registra automáticamente en `AuditoriaCostosMantenimiento` el identificador de orden, costo anterior, costo nuevo, usuario (`ORIGINAL_LOGIN()`) y marca de tiempo de alta precisión (`SYSDATETIME()`).
3. **Control de Acceso Basado en Roles (RBAC) y Respaldos:**  
   Separación estricta entre roles de lectura para BI (`db_datareader` sobre vistas/DW), roles de ejecución ETL y roles administrativos, respaldados bajo el modelo `Full Recovery Model` de SQL Server con copias completas, diferenciales y de log de transacciones.

---

## 9. Estructura del Repositorio

```text
BigData-16811-/
├── README.md                                      # Documentación técnica principal del repositorio
├── docs/
│   └── 2026-2_ISC-Informe_Proyecto_Final_BASAV.pdf # Informe técnico completo (Capítulos I-VIII y Anexos)
├── sql/
│   ├── 01_BD_Maquipesa_OLTP_DDL.sql               # Creación de tablas relacionales 3FN e integridad referencial
│   ├── 02_Seguridad_Vistas_Triggers.sql           # Vista vw_ResumenPagosClientes y Trigger trg_AuditarCostoMantenimiento
│   ├── 03_DW_Maquipesa_Esquema_Estrella.sql       # DDL de los 5 Data Marts (Tablas de Hechos y Dimensiones)
│   ├── 04_ETL_Procedures_y_BulkInsert.sql         # Procedimientos MERGE (UPSERT), manejo clave -1 y BULK INSERT
│   ├── 05_Optimizacion_Columnstore_Particiones.sql # Clustered Columnstore Indexes y particionamiento por fecha
│   └── 06_Experimentos_Rendimiento.sql            # Consultas comparativas EXP-01, EXP-02 y EXP-03
├── etl/
│   └── Maquipesa_ETL_Package.dtsx                 # Paquetes de integración en SQL Server Integration Services (SSIS)
├── notebooks/
│   └── MaquipesaEIRL.ipynb                        # Cuaderno PySpark / Spark SQL ejecutado en Google Colab (E-16)
├── bi/
│   └── Dashboard_Maquipesa_EIRL.pbix              # Modelo tabular DAX y tableros ejecutivos en Power BI Desktop
└── evidencias/
    ├── E-01_Dataset_Original_OLTP/                # Perfiles y muestras anonimizadas de BD_MAQUIPESA_OLTP
    ├── E-02_Dataset_Procesado_DW/                 # Perfiles de calidad y conciliación de DW_MAQUIPESA
    ├── E-03_Datasets_Carga_Masiva/                # Archivos CSV/JSON sintéticos (500,000 registros de telemetría)
    ├── E-05_Diagramas_Arquitectura_Estrella/      # Diagramas ER y modelos dimensionales de los Data Marts
    ├── E-07_E-09_Logs_Metricas_Experimentos/      # Salidas de STATISTICS TIME/IO y tablas comparativas
    └── E-10_E-15_Capturas_Auditoria_Validacion/   # Capturas de ejecución, triggers, SSIS y actas de aceptación
```

---

## 10. Guía de Instalación, Despliegue y Reproducibilidad

### 10.1 Requisitos del Entorno
* **Hardware de Referencia:** Procesador Intel Core i7 / AMD Ryzen 7, `16 GB RAM`, almacenamiento `SSD NVMe 1 TB`.
* **Software Local:**
  * Microsoft SQL Server 2022 (Developer o Enterprise Edition) + SQL Server Management Studio (SSMS).
  * Visual Studio 2022 con la extensión *SQL Server Integration Services Projects (SSIS)*.
  * Microsoft Power BI Desktop (última versión).
* **Entorno Cloud Gratuito:** Cuenta de Google con acceso a **Google Colab** (Python 3.x + `pyspark`).

### 10.2 Pasos de Despliegue Secuencial

#### Paso 1: Despliegue de la Base de Datos Operacional (`OLTP`) y Seguridad
1. Abrir SSMS y conectarse a la instancia local de SQL Server 2022.
2. Ejecutar `sql/01_BD_Maquipesa_OLTP_DDL.sql` para crear la base `BD_MAQUIPESA_OLTP`, sus tablas en `3FN` y cargar los datos base (`100,000` registros).
3. Ejecutar `sql/02_Seguridad_Vistas_Triggers.sql` para habilitar la vista enmascarada `vw_ResumenPagosClientes` y el disparador inmutable `trg_AuditarCostoMantenimiento`.

#### Paso 2: Creación del Data Warehouse (`DW_MAQUIPESA`) y Estructuras Columnares
1. Ejecutar `sql/03_DW_Maquipesa_Esquema_Estrella.sql` para crear los cinco Data Marts dimensionales.
2. Ejecutar `sql/05_Optimizacion_Columnstore_Particiones.sql` para habilitar los `Clustered Columnstore Indexes` y el particionamiento lógico por `IdFecha`.

#### Paso 3: Ejecución de Flujos ETL y Carga Masiva
1. Abrir el proyecto `etl/Maquipesa_ETL_Package.dtsx` en Visual Studio (o ejecutar `sql/04_ETL_Procedures_y_BulkInsert.sql`) para poblar las dimensiones y tablas de hechos (`150,000` filas de hechos conciliadas al 100%).
2. Ajustar la ruta local del archivo CSV de telemetría en la instrucción `BULK INSERT Staging_TelemetriaPlanta` para ingerir los `500,000` registros de prueba masiva.

#### Paso 4: Visualización en Power BI y Análisis en Spark
1. **Power BI:** Abrir `bi/Dashboard_Maquipesa_EIRL.pbix`, actualizar el origen de datos apuntando a su instancia local de `DW_MAQUIPESA` y presionar **Actualizar**.
2. **Apache Spark (Google Colab):** Abrir [`MaquipesaEIRL.ipynb`](https://colab.research.google.com/drive/1Dm79edmZ8BuW6WmNylyCk-cTViEB-SzA?usp=sharing), cargar los archivos SQL (`Tablas.sql`, `Inserts.sql`, `Hechos_y_Dim.sql`, `Llenado de Modelos Estrella.sql`) en el entorno de ejecución y correr todas las celdas secuencialmente.

---

## 11. Diseño Experimental y Resultados Cuantitativos

### 11.1 Hipótesis Experimental
> *La implementación del Almacén de Datos dimensional (`DW_MAQUIPESA`) reduce el tiempo de respuesta (latencia) de las consultas analíticas en al menos un **70%** en comparación con la ejecución directa sobre el modelo relacional normalizado (`3FN`), optimizando la concurrencia y erradicando los bloqueos de tablas.*

### 11.2 Protocolo de Control de Caché
Para evitar sesgos por lectura en memoria caché, antes de cada corrida experimental se purgaron los búferes del motor en SSMS y se ejecutaron **10 iteraciones consecutivas** por escenario:

```sql
CHECKPOINT;
GO
DBCC DROPCLEANBUFFERS;
DBCC FREEPROCCACHE;
GO
SET STATISTICS TIME ON;
SET STATISTICS IO ON;
GO
```

### 11.3 Matriz Comparativa de Escenarios y Resultados

| ID Escenario | Arquitectura / Configuración | Escala de Datos | Latencia Fría / Media | Latencia Caliente | Throughput | Consumo Recursos | Evidencia |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **EXP-01** | **OLTP Relacional (`3FN`)** — Joins múltiples sin índices analíticos (`BD_MAQUIPESA_OLTP`) | `100,000` filas | `1,840 ms` (Media: **`1,800 ms`**) | `1,780 ms` | `55 filas/s` | CPU: `80%` / RAM: `1.2 GB` | `E-07` |
| **EXP-02** | **Solución BI (`DW_MAQUIPESA`)** — Consultas multidimensionales en Esquema Estrella | `150,000` filas | `310 ms` (Media: **`280 ms`**) | `250 ms` | `535 filas/s` | CPU: `25%` / RAM: `400 MB` | `E-08` |
| **EXP-03** | **Optimización Masiva SQL** — `Clustered Columnstore Indexes` y vistas indexadas | `500,000` registros | **`165 ms`** | `< 165 ms` | `3,030 filas/s` | CPU: `30%` / Alta escalabilidad | `E-09` / `E-14` |

**Validación de Hipótesis:** La reducción de latencia entre `EXP-01` (`1,800 ms`) y `EXP-02` (`280 ms`) alcanza el **`84.44%`**, superando ampliamente el umbral objetivo del `70%` (`RNF-01 < 500 ms`).

---

## 12. Hallazgos Analíticos y Visualizaciones

### 12.1 Tableros Ejecutivos en Power BI Desktop / Service (`E-13`)
El modelo tabular en Power BI consolida dos vistas gerenciales interactivas con segmentadores dinámicos por **Ciudad (`Cajamarca` / `Trujillo`)** y **Mes (`1` al `6` - Semestre 1, 2026)**:

1. **Panel de Gestión Comercial y Financiera:**
   * **KPIs Principales:** Total Ingresos (**`470.56 mil`**), Total Transacciones (**`87`**), Total Egresos de Materiales (**`944.45 mil`**) y Ticket Promedio de Venta (**`5.41 mil`**).
   * **Distribución Operativa:** Seguimiento de tickets por servicio/equipo (`90` tickets distribuidos equitativamente entre 15 equipos críticos como *Bomba Hidráulica, Cizalla CNC, Soldadora MIG/TIG, Torno Convencional*), stock físico por artículo (liderado por *Tubo Inox 2*, *Tubo PVC 2* y *Tubo Circular 3*) e ingresos por cliente corporativo (*Ingeniería Total, Acabados Premium, Metalúrgica Perú*).
2. **Panel de Control Operativo e Inventario:**
   * **KPIs Principales:** Total Stock Físico (**`19 mil`** unidades), Carga Operativa Total (**`8 mil`** horas), Total Tickets Registrados (**`180`**) y Tiempo Promedio de Resolución (**`42.27`** horas).
   * **Análisis de Materiales y Planilla:** Gráfico en cascada (*waterfall*) de egresos mensuales por tipo de material (*Inox, Cobre, Bronce, Plástico, Acero, Zinc, Aluminio, Titanio*), volumen de acuerdos vigentes por cliente y distribución salarial promedio por colaborador.

### 12.2 Analítica Exploratoria Distribuida en Apache Spark (`E-16`)
El procesamiento distribuido sobre `hechos_ventas` ($n = 540$ registros en Google Colab) reveló dos patrones estadísticos clave:
* **Matriz de Frecuencia (`stat.crosstab`):** Los 10 clientes con mayor recurrencia (*Edificaciones Sur E.I.R.L., Constructora Norte S.A.C., Consorcio Vial S.R.L., Servicios Globales S.A.C., Metalúrgica Perú S.A.C., Transportes Max S.A., Agroindustrial X S.A.C., Ferretería Gigante E.I.R.L., Minería Cajamarca E.I.R.L. y Proyectos Alpha S.A.C.*) concentran sus operaciones en bloques mensuales cerrados de `36` a `39` compras por período, con un pico total de `141` compras en `2026-01` y una estabilización entre `105` y `117` compras de `2026-02` a `2026-04`.
* **Distribución de Montos Facturados (`hechos_ventas.total_venta`):** Presenta una distribución aproximadamente simétrica con un coeficiente de asimetría (*skewness*) de **`0.1845`**, una media de **`5,141.02`** y una mediana de **`4,560.00`**, validando la consistencia estadística de las cargas en el modelo dimensional.

---

## 13. Manifiesto de Evidencias Técnicas (`E-01` a `E-16`)

Cada artefacto del proyecto está indexado con un código único para garantizar trazabilidad completa entre el informe técnico y el repositorio:

| Código | Descripción de la Evidencia | Artefacto / Ubicación | Versión | Responsable |
| :---: | :--- | :--- | :---: | :--- |
| **`E-01`** | Dataset original y ficha de procedencia (`BD_MAQUIPESA_OLTP`) | `evidencias/E-01_Dataset_Original_OLTP/` | `1.0.0` | Jean Purizaga |
| **`E-02`** | Dataset procesado y perfil de calidad (`DW_MAQUIPESA`) | `evidencias/E-02_Dataset_Procesado_DW/` | `1.0.0` | Jose Quiroz |
| **`E-03`** | Datasets de carga masiva y pruebas de volumen (`500k` logs) | `evidencias/E-03_Datasets_Carga_Masiva/` | `1.0.0` | Cristofer Mantilla |
| **`E-04`** | Scripts de diseño experimental y configuraciones de entorno | `sql/06_Experimentos_Rendimiento.sql` | `1.0.0` | Jean Purizaga |
| **`E-05`** | Diagramas de arquitectura y modelos en Esquema Estrella | `evidencias/E-05_Diagramas_Arquitectura_Estrella/` | `1.0.1` | Elder Gamboa |
| **`E-06`** | Paquetes ETL (`.dtsx` en SSIS) y Stored Procedures T-SQL | `etl/` & `sql/04_ETL_Procedures_y_BulkInsert.sql` | `1.0.1` | Jairo Sáenz |
| **`E-07`** | Resultados de rendimiento de la solución OLTP (`EXP-01`) | `evidencias/E-07_E-09_Logs_Metricas_Experimentos/` | `1.0.1` | Ricardo De La Cruz |
| **`E-08`** | Resultados de rendimiento del Data Warehouse (`EXP-02`) | `evidencias/E-07_E-09_Logs_Metricas_Experimentos/` | `1.0.1` | Cristofer Mantilla |
| **`E-09`** | Comparación de escenarios y métricas de procesamiento masivo | `evidencias/E-07_E-09_Logs_Metricas_Experimentos/` | `1.0.1` | Elder Gamboa |
| **`E-10`** | Capturas de pantalla, logs y trazas de ejecución | `evidencias/E-10_E-15_Capturas_Auditoria_Validacion/` | `1.0.1` | Cristofer Mantilla |
| **`E-11`** | Conclusiones técnicas y matriz de consistencia | `docs/` (Capítulo VII) | `1.0.1` | Jhon Marin |
| **`E-12`** | Registro de retroalimentación y disparadores de auditoría | `sql/02_Seguridad_Vistas_Triggers.sql` | `1.0.1` | Jose Quiroz |
| **`E-13`** | Solución BI funcional y Tableros ejecutivos en Power BI | `bi/Dashboard_Maquipesa_EIRL.pbix` | `1.0.1` | Jhon Marin |
| **`E-14`** | Módulo de procesamiento masivo con índices columnares | `sql/05_Optimizacion_Columnstore_Particiones.sql` | `1.0.1` | Jairo Sáenz |
| **`E-15`** | Alteración y evolución estructural de tabla de hechos estrella | `sql/03_DW_Maquipesa_Esquema_Estrella.sql` | `1.0.2` | Cristofer Mantilla |
| **`E-16`** | Cuaderno de análisis exploratorio con Spark SQL / PySpark | `notebooks/MaquipesaEIRL.ipynb` | `1.0.3` | Jean Purizaga |

---

## 14. Equipo de Desarrollo y Contribuciones

Proyecto desarrollado bajo la metodología **RUP** por estudiantes de Ingeniería de Sistemas Computacionales (UPN):

| Integrante | Código UPN | Rol y Contribuciones Técnicas Principales |
| :--- | :---: | :--- |
| **Purizaga Cahuana, Jean Pierre Alejandro** | `N00414126` | Arquitectura general, diseño e implementación de `BD_MAQUIPESA_OLTP`, gestión del repositorio GitHub y cuaderno PySpark/Spark SQL en Google Colab (`E-01`, `E-04`, `E-16`). |
| **Mantilla Gaona, Cristofer Anthony** | `N00431101` | Implementación de disparadores de auditoría inmutable (`trg_AuditarCostoMantenimiento`), vistas con enmascaramiento de datos (`Ley N.° 29733`), pruebas de carga masiva y dashboards Power BI (`E-03`, `E-08`, `E-10`, `E-15`). |
| **Gamboa Cuenca, Elder Yeison** | `N00432880` | Modelado dimensional en Esquema Estrella, diseño de tableros ejecutivos en Power BI Desktop, consolidación experimental y redacción del informe técnico (`E-05`, `E-09`). |
| **De La Cruz Lopez, Ricardo Manuel** | `N00039509` | Construcción del Almacén de Datos dimensional (`DW_MAQUIPESA`), desarrollo de paquetes ETL en SSIS y pruebas de línea base transaccional (`E-07`). |
| **Quiroz Velezmoro, Jose Abelardo** | `N00426782` | Modelado de dimensiones secundarias, perfilado de calidad de datos, integración de scripts de ensayo y control de trazabilidad (`E-02`, `E-12`). |
| **Marin Caruajulca, Jhon Alex** | `N00411325` | Validación funcional de la solución BI en Power BI, elaboración de matriz de consistencia y conclusiones técnicas (`E-11`, `E-13`). |
| **Sáenz Huaripata, Jairo Smith** | `N00445325` | Orquestación de paquetes `.dtsx` en SSIS, procedimientos almacenados `T-SQL` e implementación de índices agrupados columnares (`E-06`, `E-14`). |

---

## 15. Declaración de Uso Responsable de Inteligencia Artificial

En cumplimiento con las políticas de integridad académica de la Universidad Privada del Norte (UPN), el equipo declara que se emplearon herramientas de asistencia basada en IA (**Google Gemini** y **Anthropic Claude**) exclusivamente como apoyo metodológico y sintáctico:

* **Finalidad:** Estructuración formal del documento bajo normas APA 7.ª edición, revisión de sintaxis `T-SQL`, expresiones `DAX` y validación conceptual de los esquemas en estrella.
* **Supervisión Humana:** Todo el código fuente (`DDL`, `DML`, `Triggers`, `SSIS`, `PySpark`) y las fórmulas analíticas fueron ejecutados, depurados y verificados línea por línea por los integrantes del equipo en entornos reales (`SQL Server 2022`, `Power BI Desktop` y `Google Colab`).
* **Privacidad:** Cero exposición de información confidencial; se trabajó exclusivamente con esquemas académicos y datos sintéticos anonimizados.

---

## 16. Referencias Bibliográficas

* Chen, Y. (2020). Performance evaluation of NoSQL databases for industrial IoT data management. *Journal of Manufacturing Systems*, 56, 120–135. https://doi.org/10.1016/j.jmsy.2020.05.001
* García, J., & López, M. (2023). Implementación de Inteligencia de Negocios para la optimización de la cadena de suministro en PYMES metalmecánicas. *Revista de Ingeniería Industrial*, 15(2), 45–60.
* Inmon, W. H. (2005). *Building the data warehouse* (4.ª ed.). John Wiley & Sons.
* Kimball, R., & Ross, M. (2013). *The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling* (3.ª ed.). John Wiley & Sons.
* Marz, N., & Warren, J. (2015). *Big Data: Principles and best practices of scalable realtime data systems*. Manning Publications.
* Microsoft. (2022). *SQL Server Integration Services (SSIS) Documentation*. https://learn.microsoft.com/en-us/sql/integration-services/sql-server-integration-services
* Pérez, C., & Gómez, A. (2023). Diseño de esquemas multidimensionales para el control financiero operativo. *Anales de Ciencia de Datos Aplicada*, 8(1), 112–128.
* Rodríguez, M., Pérez, L., & Silva, R. (2021). Automatización de procesos ETL en entornos ERP fragmentados: Un enfoque basado en calidad de datos. *Simposio Internacional de Sistemas de Información*, 34–42.
* Smith, A., & Lee, B. (2022). Predictive maintenance of heavy machinery using Apache Spark and NoSQL architectures. *International Journal of Big Data Intelligence*, 9(4), 210–225.