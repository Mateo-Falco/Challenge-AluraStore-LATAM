# Análisis de Datos - Alura Store Latam

## Objetivo del Proyecto

Determinar cuál de las cuatro tiendas de la cadena **Alura Store** debe vender el Sr. Juan para iniciar un nuevo emprendimiento, basándose en un análisis exhaustivo de datos de ventas, rendimiento y satisfacción del cliente.

---

## Estructura del Proyecto

```

Challenge-AluraStore-LATAM/
│
├── AluraStoreLatam_IzzatFalco.ipynb    # Notebook principal con todo el análisis
├── README.md                              # Este archivo
└── data/                                  # Datos de las 4 tiendas (CSV)
    ├── tienda_1.csv
    ├── tienda_2.csv
    ├── tienda_3.csv
    └── tienda_4.csv
```

---

## Análisis Realizados

### 1. Análisis de Facturación
- Cálculo de ingresos totales por tienda
- Visualización comparativa de facturación

### 2. Ventas por Categoría
- Agrupación de productos por categoría
- Comparación de volumen de ventas entre tiendas
- Identificación de categorías más populares

### 3. Calificación Promedio
- Evaluación de satisfacción del cliente
- Comparación de calificaciones entre tiendas
- Análisis de reputación

### 4. Productos Más y Menos Vendidos
- Top 10 productos más vendidos por tienda
- Top 10 productos menos vendidos por tienda
- Visualización de rotación de inventario

### 5. Costos de Envío
- Cálculo de costo promedio de envío por tienda
- Análisis del impacto en la experiencia del cliente

---

## Visualizaciones Incluidas

- **Gráficos de barras:** Ingresos, calificaciones y costos de envío
- **Gráficos de barras agrupadas:** Comparación de ventas por categoría
- **Gráficos de barras horizontales:** Top productos vendidos y menos vendidos

---

## Resultados Principales

### Ranking de Tiendas por Ingresos

| Posición | Tienda    | Ingresos Totales  |
|----------|-----------|-------------------|
| 1º       | Tienda 1  | $1,150,880,400   |
| 2º       | Tienda 2  | $1,116,343,500   |
| 3º       | Tienda 3  | $1,098,019,600   |
| 4º       | Tienda 4  | $1,038,375,700   |

### Ranking por Calificación

| Posición | Tienda    | Calificación |
|----------|-----------|--------------|
| 1º       | Tienda 3  | 4.05         |
| 2º       | Tienda 2  | 4.04         |
| 3º       | Tienda 4  | 4.00         |
| 4º       | Tienda 1  | 3.98         |

---

## Recomendación Final

### Vender: Tienda 4

**Razones principales:**

1. **Menores ingresos totales** - Genera $1,038,375,700, aproximadamente 10% menos que la tienda líder
2. **Sin ventajas competitivas claras** - Aunque tiene el menor costo de envío, no se traduce en mejores ventas
3. **Menor número de transacciones** - 2,358 ventas (la más baja del grupo)
4. **Rendimiento general más bajo** - Ocupa el último lugar en la métrica más importante: ingresos

### Mantener: Tiendas 1, 2 y 3

- **Tienda 1:** Líder en facturación
- **Tienda 3:** Mejor balance entre ingresos y satisfacción del cliente
- **Tienda 2:** Sólido desempeño en ambas métricas

---

## Tecnologías Utilizadas

- **Python 3.x**
- **Pandas** - Manipulación y análisis de datos
- **Matplotlib** - Visualización de datos
- **Jupyter Notebook** - Desarrollo interactivo

---

## Cómo Ejecutar el Proyecto

### Prerrequisitos

```bash
pip install pandas matplotlib jupyter
```

### Ejecución

1. Clona el repositorio:
```bash
git clone <url-del-repositorio>
cd  Challenge-AluraStore-LATAM
```

2. Abre el notebook:
```bash
jupyter notebook AluraStoreLatam_IzzatFalco.ipynb 
```

3. Ejecuta todas las celdas secuencialmente

---

## Métricas Clave Analizadas

| Métrica                    | Tienda 1 | Tienda 2 | Tienda 3 | Tienda 4 |
|----------------------------|----------|----------|----------|----------|
| Ingresos Totales           | $1,150M  | $1,116M  | $1,098M  | $1,038M  |
| Calificación Promedio      | 3.98     | 4.04     | 4.05     | 4.00     |
| Costo Envío Promedio       | $26,019  | $25,216  | $24,806  | $23,459  |
| Total de Transacciones     | 2,359    | 2,359    | 2,359    | 2,358    |

---

## Notas Adicionales

Este análisis se basa exclusivamente en datos cuantitativos. Para una decisión final, se recomienda considerar también:

- Ubicación geográfica y potencial de crecimiento
- Contratos de arrendamiento
- Situación del personal
- Condiciones del mercado local
- Competencia en la zona

---

## Autor

**Izzat Falco**

Proyecto desarrollado como parte del desafío de Data Science de **Alura Latam**.

---

## Licencia

Este proyecto fue desarrollado con fines educativos como parte del programa de formación de Alura Latam.
