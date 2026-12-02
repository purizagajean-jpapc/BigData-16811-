# Implementación de una Arquitectura Integrada Big Data y BI — Maquipesa Ingenieros E.I.R.L.

> **Proyecto Final — Base de Datos Avanzadas y Big Data (NRC: 16811)**  
> **Universidad Privada del Norte (UPN)** · Facultad de Ingeniería · Ingeniería de Sistemas Computacionales · Período `2026-2` · Cajamarca, Perú[cite: 1]

---

## 1. Descripción General y Contexto Empresarial

**Maquipesa Ingenieros E.I.R.L.** es una empresa del sector metalmecánico e industrial con operaciones en **Cajamarca** y **Trujillo**, dedicada a la fabricación de carrocerías (furgón, tolva, cisterna), procesamiento de perfiles metálicos (planchas, tubos y aceros) y mantenimiento correctivo/preventivo de maquinaria pesada[cite: 1].

### Problemática de Ingeniería
La operación transaccional diaria (compras, contratos, turnos, horas extras, órdenes de mantenimiento y pagos) se gestionaba en una base de datos relacional normalizada (**3FN**) mientras se ejecutaban consultas analíticas pesadas directamente sobre las tablas operacionales en producción[cite: 1]. Esto provocaba[cite: 1]:
* Bloqueos de tablas (*table locks*) y degradación de la concurrencia operativa[cite: 1].
* Latencias promedio de **1,800 ms** (`1.8 s`) en consultas analíticas simples y hasta **8,500 ms** (`8.5 s`) en reportes consolidados mensuales[cite: 1].
* Dificultad para evaluar rentabilidad por línea de producto, rotación de inventario de insumos metálicos, sobrecostos por horas extras y disponibilidad de maquinaria[cite: 1].

### Solución Implementada
Se diseñó e implementó una **arquitectura híbrida y desacoplada** que separa[cite: 1]:
1. **Capa Operacional (OLTP):** Base de datos relacional normalizada en 3FN en **Microsoft SQL Server 2022**, respaldada mediante `MaquipesaEIRL.bak`, con vistas de enmascaramiento de datos sensibles (`vw_ResumenPagosClientes`, Ley N.° 29733) y disparadores de auditoría inmutable (`trg_AuditarCostoMantenimiento`).
2. **Capa Analítica Dimensional (DW / OLAP):** Almacén de datos en **Esquema Estrella** con **5 Data Marts** (*Ventas*, *Nómina*, *Mantenimiento*, *Inventario* y *Flota*), procesos de carga/transformación en SQL y tableros ejecutivos en **Microsoft Power BI Desktop** (`Maquipesa.pbix`)[cite: 1, 2].
3. **Capa de Procesamiento Masivo y Distribuido (Big Data):** Optimización analítica con índices agrupados columnares (*Clustered Columnstore Indexes*), particionamiento lógico por fecha, ingesta masiva (`BULK INSERT`) y cuaderno reproducible en **Google Colab** con **Apache Spark (`Spark SQL` / `PySpark`)** (`MaquipesaEIRL.ipynb`)[cite: 1, 2].

---

## 2. Enlaces y Artefactos Principales

| Recurso | Enlace / Archivo en Repositorio |
| :--- | :--- |
| **Repositorio GitHub** | https://github.com/purizagajean-jpapc/BigData-16811-.git[cite: 1] |
| **Informe Técnico Final (PDF)** | `2026-2_ISC-Informe_Proyecto_Final_BASAV 12122.pdf`[cite: 2] |
| **Tablero Power BI (Online)** | https://app.powerbi.com/links/Hj5G9AqbuM?ctid=48ba00e0-002e-4cb0-b501-07385d34ec34&pbi_source=linkShare[cite: 1] |
| **Archivo Power BI Desktop** | `Maquipesa.pbix`[cite: 2] |
| **Respaldo de Base de Datos (`.bak`)** | `MaquipesaEIRL.bak`[cite: 2] |
| **Notebook Google Colab (Enlace)** | https://colab.research.google.com/drive/1Dm79edmZ8BuW6WmNylyCk-cTViEB-SzA?usp=sharing[cite: 1] |
| **Notebook Spark SQL / PySpark** | `MaquipesaEIRL.ipynb`[cite: 2] |

---

## 3. Estructura del Repositorio

```text
Github/
├── 2026-2_ISC-Informe_Proyecto_Final_BASAV 12122.pdf   # Informe técnico completo y anexos
├── Maquipesa.pbix                                       # Modelo tabular y dashboards en Power BI
├── MaquipesaEIRL.bak                                    # Backup completo de base de datos SQL Server
├── MaquipesaEIRL.ipynb                                  # Cuaderno de análisis exploratorio (Spark SQL / PySpark)
├── README.md                                            # Documentación técnica del repositorio
└── SQL/
    ├── DDL/
    │   ├── Tablas.sql                                   # Definición de tablas relacionales (DDL)
    │   ├── Hechos_y_Dim.sql                             # Tablas de hechos y dimensiones (Esquema Estrella)
    │   ├── Procedimientos.sql                           # Stored Procedures y lógica procedimental
    │   ├── Triggers.sql                                 # Disparadores DML de auditoría inmutable
    │   └── Vistas.sql                                   # Vistas seguras y enmascaramiento de datos
    └── DML/
        ├── Inserts.sql                                # Poblado inicial / datos operacionales
        ├── Llenado de Modelos Estrella.sql              # Carga y transformación hacia modelo dimensional
        └── Alterar la tabla hechos.sql                  # Modificaciones/optimizaciones sobre tabla de hechos
```[cite: 2]

---

## 4. Arquitectura y Stack Tecnológico

* **Motor de Base de Datos (`SQL Server 2022 Developer Edition`):** Aloja el núcleo operacional (3FN), el respaldo `MaquipesaEIRL.bak`, el modelo dimensional en Esquema Estrella, vistas de seguridad, triggers de auditoría y estructuras columnares/particionadas[cite: 1, 2].
* **Modelado Dimensional (Metodología *bottom-up* de Ralph Kimball):** Cinco Data Marts orientados a los procesos clave de negocio[cite: 1]:
  * **Ventas / Comercial:** `hechos_ventas` (`dim_cliente`, `dim_producto`, `dim_empleado`, `dim_tienda`, `dim_tiempo`)[cite: 1].
  * **Mantenimiento y Tickets:** `hechos_tickets` / `Fact_Mantenimiento` (`dim_fecha_apertura`, `dim_usuario`, `dim_agente`, `dim_servicio`, `dim_prioridad` / `dim_equipo`)[cite: 1].
  * **Inventario y Movimientos:** `hechos_movimientos` (`dim_articulo`, `dim_almacen`, `dim_proveedor`, `dim_tipo_movimiento`, `dim_fecha`)[cite: 1].
  * **Nómina:** `Fact_PagosNomina` (`dim_empleado`, `dim_cargo`, `dim_sede`, `dim_tiempo`)[cite: 1].
  * **Flota:** `Fact_UsoFlota` (`dim_equipo`, `dim_chofer`, `dim_ubicacion`, `dim_tiempo`)[cite: 1].
* **Seguridad, Privacidad y Auditoría:**
  * Enmascaramiento de datos sensibles (`DNI`, teléfonos, correos/direcciones) mediante vistas como `vw_ResumenPagosClientes` en cumplimiento de la **Ley N.° 29733** (Ley de Protección de Datos Personales del Perú)[cite: 1].
  * Auditoría inmutable de modificaciones en costos mediante disparadores DML (`trg_AuditarCostoMantenimiento`) registrando usuario (`ORIGINAL_LOGIN()`), fecha/hora (`SYSDATETIME()`), valor anterior y valor nuevo[cite: 1].
* **Visualización (`Power BI Desktop` — `Maquipesa.pbix`):** Paneles interactivos con filtros por sede (*Cajamarca* / *Trujillo*) y rango temporal para gestión comercial/financiera, control operativo, inventario, salarios y tickets[cite: 1, 2].
* **Procesamiento Distribuido (`Apache Spark / PySpark` en Google Colab — `MaquipesaEIRL.ipynb`):** Ejecución de consultas SQL distribuidas, tablas de contingencia (`stat.crosstab`) y análisis estadístico descriptivo (media, mediana, asimetría/*skewness* y distribuciones) sin afectar el motor OLTP[cite: 1, 2].

---

## 5. Requerimientos e Indicadores Clave (KPIs)

| Rol / Stakeholder | Necesidad / Pregunta de Negocio | KPI / Criterio de Éxito | Evidencia |
| :--- | :--- | :--- | :--- |
| **Gerente General** *(Luis Miguel Gutiérrez Díaz)* | Rentabilidad neta por tipo de carrocería y cliente | Margen neto % y tablero BI con latencia `< 500 ms` | `E-13` |
| **Jefe de Producción / Taller** | Avance de unidades, costos de mantenimiento y disponibilidad de maquinaria | Disponibilidad `> 95%` y trazabilidad inmutable de costos | `E-13` |
| **Administrador** | Impacto de horas extras en planilla y carga ETL sin bloqueos | Control de sobrecostos de nómina y ejecución nocturna sin bloqueos OLTP | `E-13` |
| **Encargado de Almacén** | Rotación y stock de insumos metálicos (planchas, tubos, aceros) | Rotación de inventario y trazabilidad de entradas/salidas | `E-13` |[cite: 1]

---

## 6. Guía de Reproducibilidad y Despliegue

### Paso 1: Restaurar o Crear la Base de Datos en SQL Server 2022
1. Abre **SQL Server Management Studio (SSMS)** conectado a tu instancia de **SQL Server 2022**[cite: 1].
2. Restaura `MaquipesaEIRL.bak` **o** ejecuta en orden los scripts DDL y DML ubicados en `SQL/`[cite: 1, 2]:
   * `SQL/DDL/Tablas.sql`[cite: 2]
   * `SQL/DDL/Vistas.sql`[cite: 2]
   * `SQL/DDL/Triggers.sql`[cite: 2]
   * `SQL/DDL/Procedimientos.sql`[cite: 2]
   * `SQL/DDL/Hechos_y_Dim.sql`[cite: 2]
   * `SQL/DML/Inserts.sql`[cite: 2]
   * `SQL/DML/Llenado de Modelos Estrella.sql`[cite: 2]
   * `SQL/DML/Alterar la tabla hechos.sql`[cite: 2]

### Paso 2: Verificar Seguridad y Auditoría
* Consulta `vw_ResumenPagosClientes` para validar el enmascaramiento de identificadores sensibles[cite: 1].
* Ejecuta una prueba controlada de `UPDATE` sobre el costo de mantenimiento para verificar el registro automático en la tabla de auditoría mediante `trg_AuditarCostoMantenimiento`[cite: 1].

### Paso 3: Explorar el Dashboard en Power BI
* Abre `Maquipesa.pbix` en **Power BI Desktop** (o accede al enlace publicado en Power BI Service) y valida los filtros por ciudad y período[cite: 1, 2].

### Paso 4: Ejecutar el Análisis Distribuido en Google Colab
* Abre `MaquipesaEIRL.ipynb` en **Google Colab** (o mediante el enlace directo de Colab) y ejecuta las celdas de **Spark SQL / PySpark** para reproducir las consultas multidimensionales, tablas de contingencia (`stat.crosstab`) y métricas estadísticas[cite: 1, 2].

---

## 7. Diseño Experimental y Resultados

### Protocolo de Medición
Para evitar sesgos de caché y garantizar comparabilidad entre escenarios (10 repeticiones por consulta)[cite: 1]:
```sql
CHECKPOINT;
GO
DBCC DROPCLEANBUFFERS;
DBCC FREEPROCCACHE;
GO
SET STATISTICS TIME ON;
SET STATISTICS IO ON;
GO
```[cite: 1]

### Resultados Consolidados
| Escenario | Solución / Configuración | Escala | Latencia Media | Throughput | Recursos | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **EXP-01** | OLTP Relacional (3FN) sin índices analíticos | 100k filas | `1,800 ms` | `55 filas/s` | CPU: `80%` / RAM: `1.2 GB` | `E-07` |
| **EXP-02** | Data Warehouse (`DW_MAQUIPESA`) Esquema Estrella | 150k filas | `280 ms` (**-84.4%**) | `535 filas/s` | CPU: `25%` / RAM: `400 MB` | `E-08` |
| **EXP-03** | Índices Agrupados Columnares (Columnstore) | 500k registros | `165 ms` | `3,030 filas/s` | CPU: `30%` / Escalable | `E-09` / `E-14` |[cite: 1]

### Hallazgos Clave
* **Reducción de latencia del 84.4%** entre `EXP-01` (`1,800 ms`) y `EXP-02` (`280 ms`), superando el umbral objetivo de `< 500 ms` (`RNF-01`)[cite: 1].
* **Alto rendimiento columnar** en `EXP-03` (`165 ms` y `3,030 filas/s` sobre `500k` registros) sin bloquear las operaciones transaccionales[cite: 1].
* **Análisis exploratorio en PySpark (`hechos_ventas`, `n = 540`):** Montos facturados (`total_venta`) con media de `5,141.02`, mediana de `4,560.00` y asimetría (*skewness*) de `0.1845` (distribución aproximadamente simétrica por intervalos discretos), además de patrones de compra concentrados por bloques mensuales en los clientes principales mediante `stat.crosstab`[cite: 1].

---

## 8. Manifiesto de Evidencias (`E-01` – `E-16`)

| Código | Evidencia | Responsable | Versión |
| :--- | :--- | :--- | :--- |
| `E-01` | Dataset original y ficha de procedencia (`BD_MAQUIPESA_OLTP`) | Jean Purizaga | `1.0.0` |
| `E-02` | Dataset procesado y perfil de calidad (`DW_MAQUIPESA`) | Jose Quiroz | `1.0.0` |
| `E-03` | Datasets de carga masiva y pruebas de volumen | Cristofer Mantilla | `1.0.0` |
| `E-04` | Scripts de diseño experimental y configuraciones | Jean Purizaga | `1.0.0` |
| `E-05` | Diagramas de arquitectura y modelos en Esquema Estrella | Elder Gamboa | `1.0.1` |
| `E-06` | Paquetes ETL (`.dtsx` en SSIS) y Stored Procedures T-SQL | Jairo Sáenz | `1.0.1` |
| `E-07` | Resultados de rendimiento de la solución OLTP (`EXP-01`) | Ricardo De La Cruz | `1.0.1` |
| `E-08` | Resultados de rendimiento del Data Warehouse (`EXP-02`) | Cristofer Mantilla | `1.0.1` |
| `E-09` | Comparación de escenarios y métricas de procesamiento masivo | Elder Gamboa | `1.0.1` |
| `E-10` | Capturas de pantalla, logs y trazas de ejecución | Cristofer Mantilla | `1.0.1` |
| `E-11` | Conclusiones técnicas y matriz de consistencia | Jhon Marin | `1.0.1` |
| `E-12` | Registro de retroalimentación y disparadores de auditoría | Jose Quiroz | `1.0.1` |
| `E-13` | Solución BI funcional y Tableros ejecutivos en Power BI | Jhon Marin | `1.0.1` |
| `E-14` | Módulo de procesamiento masivo con índices columnares | Jairo Sáenz | `1.0.1` |
| `E-15` | Alteración de una tabla de hechos de modelo estrella | Cristofer Mantilla | `1.0.2` |
| `E-16` | Cuaderno de análisis exploratorio con Spark SQL / PySpark (`MaquipesaEIRL.ipynb`) | Jean Purizaga | `1.0.3` |[cite: 1, 2]

---

## 9. Ética, Privacidad y Uso Responsable de IA

* **Marco Ético y Legal:** Cumplimiento de la **Ley N.° 29733** (protección de datos personales mediante enmascaramiento), trazabilidad inmutable mediante triggers, uso de datos sintéticos/anonimizados y principios del **Código de Ética del CIP (Ley N.° 28858)** y **ACM**[cite: 1].
* **Uso Responsable de IA:** Se emplearon asistentes de IA (**Gemini** y **Claude**) como apoyo en estructura documental, redacción formal y revisión de sintaxis T-SQL/DAX, con validación humana línea por línea y ejecución directa del equipo sobre SQL Server 2022, Power BI Desktop y Google Colab, sin exponer datos sensibles[cite: 1].

---

## 10. Integrantes del Equipo

* **De La Cruz Lopez, Ricardo Manuel** (`N00039509`)[cite: 1]
* **Gamboa Cuenca, Elder Yeison** (`N00432880`)[cite: 1]
* **Mantilla Gaona, Cristofer Anthony** (`N00431101`)[cite: 1]
* **Marin Caruajulca, Jhon Alex** (`N00411325`)[cite: 1]
* **Purizaga Cahuana, Jean Pierre Alejandro** (`N00414126`)[cite: 1]
* **Quiroz Velezmoro, Jose Abelardo** (`N00426782`)[cite: 1]
* **Sáenz Huaripata, Jairo Smith** (`N00445325`)[cite: 1]

**Docente:** Ing. Uriarte Cortegana, Kenny Jhoel[cite: 1]
