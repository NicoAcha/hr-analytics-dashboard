# HR Analytics Dashboard | Power BI

Tablero de control de Recursos Humanos desarrollado en Power BI para transformar una tabla plana de datos de personal en un modelo analítico orientado a la toma de decisiones de mandos medios.

## Contexto

La dirección de RRHH de una empresa con operaciones en Buenos Aires, Lima y Montevideo necesitaba pasar de una gestión basada en intuiciones a un enfoque data-driven. El dataset original era una tabla plana con registros históricos y actuales de 292 empleados.

## Arquitectura del modelo

Se implementó un **modelo estrella** con las siguientes tablas:

- **Dim_Employee** — atributos personales del colaborador (nombre, género, estado civil, edad)
- **Dim_Employment** — información del puesto (departamento, cargo, descripción, performance)
- **Fact_Personal** — tabla de hechos con métricas medibles (salarios, satisfacción, fechas, estado)
- **Dim_Date** — tabla de fechas con dos relaciones hacia Fact_Personal: activa por `HireDate` e inactiva por `LeaveDate`, activada dinámicamente con `USERELATIONSHIP` para el cálculo de rotación por período

## Páginas del tablero

### 1. Resumen ejecutivo
KPIs generales: total de empleados, dotación activa, total de bajas y tasa de rotación. Distribución de bajas por departamento y personal por ciudad.

### 2. Rotación y Pay Gap
- Gráfico combinado (barras + línea) de motivos de baja vs. satisfacción promedio, con codificación semántica de colores: rojo para motivos controlables, gris para salidas naturales
- Filtro por departamento
- Matriz de brecha salarial por género y cargo

### 3. Talento en riesgo
- Distribución porcentual de niveles de performance
- Identificación de HiPo en riesgo: empleados con alto desempeño (Exceeds / Fully Meets) y baja satisfacción (1 o 2 sobre 5)
- Distribución por departamento del talento crítico

## Medidas DAX principales

```dax
Dotación Activa = CALCULATE(DISTINCTCOUNT(Fact_Personal[Employee ID]), FILTER(Fact_Personal, ISBLANK(Fact_Personal[Leave Date])))

Total Bajas = CALCULATE(DISTINCTCOUNT(Fact_Personal[Employee ID]), FILTER(Fact_Personal, NOT(ISBLANK(Fact_Personal[Leave Date]))))

Tasa de Rotación = [Total Bajas] / [Total Empleados] * 100

Brecha Salarial = ([Promedio Compensacion Total F] - [Promedio Compensacion Total M]) / [Promedio Compensacion Total] * 100

HiPo en Riesgo = CALCULATE(DISTINCTCOUNT(Fact_Personal[Employee ID]), (Dim_Employment[Performance] = "Exceeds" || Dim_Employment[Performance] = "Fully Meets"), Fact_Personal[Employee Satisfaction] <= 2)
```

## Hallazgos principales

1. **Rotación concentrada y controlable** — Production concentra la mayor parte de las bajas. Los motivos controlables como "Too much Work" y "Toxic Environment" coinciden con los niveles de satisfacción más bajos del dataset, lo que indica oportunidad de intervención directa.

2. **Brecha salarial por género** — Existe una diferencia negativa del 3% en perjuicio de las mujeres a nivel global, con casos puntuales como Administration donde la brecha supera el 20%. Se identificaron además puestos ocupados exclusivamente por hombres.

3. **Talento crítico en riesgo** — 10 empleados con alto desempeño presentan satisfacción de 1 o 2 sobre 5. Production concentra 5 de estos casos, representando el riesgo de fuga más urgente para la organización.

## Tecnologías

- Power BI Desktop
- Power Query (M)
- DAX
- dbdiagram.io (modelado)

## Vista previa del tablero

### Resumen ejecutivo
![Resumen ejecutivo](RRHH_Tablero_Control_NicolasAcha_pages-to-jpg-0001.jpg)

### Rotación y Pay Gap
![Rotación y Pay Gap](RRHH_Tablero_Control_NicolasAcha_pages-to-jpg-0002.jpg)

### Talento en riesgo
![Talento en riesgo](RRHH_Tablero_Control_NicolasAcha_pages-to-jpg-0003.jpg)

## Nota sobre el dataset

El dataset contiene registros históricos por empleado — algunos colaboradores tienen múltiples registros con distintos estados a lo largo del tiempo. Las medidas fueron definidas usando `ISBLANK(LeaveDate)` para activos y `NOT(ISBLANK(LeaveDate))` para bajas, criterio más robusto que filtrar por campo de estado.
