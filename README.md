# 📱 E-Commerce Analytics — Electrónica & Tecnología 2025

**Análisis integral de negocio para empresa importadora con canal online y sucursales físicas**

[![Portfolio](https://img.shields.io/badge/Portfolio-AIM%20Analytics-021859?style=flat-square)](https://gondss7.github.io/ecommerce-analytics/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Excel](https://img.shields.io/badge/Excel-Advanced-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](https://microsoft.com/excel)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4-FF6384?style=flat-square)](https://chartjs.org)

---

## 📋 Descripción del proyecto

Sistema de análisis de datos end-to-end para una empresa importadora de electrónica y tecnología con **60.000 transacciones anuales**, operaciones en múltiples canales (marketplace, tienda propia online, tiendanube) y **6 sucursales físicas** distribuidas en Argentina.

El proyecto incluye modelado de datos, análisis financiero con tipo de cambio flotante, seguimiento de aranceles de importación y dashboards interactivos para la toma de decisiones comerciales y financieras.

> 💡 **Insight clave del proyecto:** $13.1B en cuotas por cobrar en ARS durante 2026, mientras el costo de reposición de la mercadería es en USD. El riesgo cambiario queda visible y cuantificado por primera vez para el negocio.

---

## 🏗️ Estructura del dataset

El proyecto incluye un workbook Excel con **12 hojas relacionadas**:

| Hoja | Descripción | Filas |
|------|-------------|-------|
| `transacciones` | Registro completo de ventas con canal, sucursal, producto y forma de pago | 60.000 |
| `productos` | Catálogo con categorías, costos en USD, precios en ARS y margen por SKU | ~450 |
| `clientes` | Segmentación por tipo, frecuencia y valor de vida | ~28.000 |
| `sucursales` | Datos por ubicación: Casa Central CABA, Palermo, GBA Norte, GBA Sur, Córdoba, Rosario | 6 |
| `tipo_de_cambio` | TC ARS/USD diario para todo 2025 ($1.133 enero → $1.886 diciembre) | 365 |
| `compras_importaciones` | Órdenes de compra con aranceles discriminados (arancel externo + estadística + IVA) | ~380 |
| `cuotas` | Plan de cuotas vigente con fechas de vencimiento y estado de cobro | ~42.000 |
| `devoluciones` | Registro de devoluciones con motivo, canal, costo de reposición | ~2.200 |
| `gastos_operativos` | Costos por sucursal: alquiler, sueldos, servicios | mensual |
| `iva_posicion` | Débito y crédito fiscal mensual con posición IVA | mensual |
| `kpis_mensuales` | Dashboard base con agregaciones por mes | mensual |
| `cashflow_proyectado` | Proyección de cobros y egresos 2026 | mensual |

---

## 📊 Dashboards

### Dashboard Comercial
Análisis de ventas por canal y sucursal, evolución mensual de ingresos, top productos, mix de categorías y métricas de devolución.

**KPIs principales:**
- Ingresos brutos: **$57.4B** | 60.000 transacciones
- Ticket promedio: **$1.40M** | 1.2 unidades por venta
- Canal líder: **MercadoLibre (30.5%)** seguido de Tienda Propia (20.5%)
- Tasa de devolución: **2.9%** — dentro del benchmark para electrónica

### Dashboard Financiero
Estado de resultados con impacto del tipo de cambio, posición IVA mensual, cashflow proyectado 2026 y análisis del riesgo cambiario en cuotas a cobrar.

**KPIs financieros:**
- CMV sobre ingresos: **59.0%** — impactado por devaluación del ARS
- Margen bruto: **31.1%** — refleja estructura de importador
- Cuotas por cobrar 2026: **$13.1B** en ARS (riesgo de descalce cambiario)
- IVA: **a favor todo el año** — crédito fiscal de importaciones supera débito

---

## 🔍 Análisis destacados

### 1. Impacto del tipo de cambio
El TC pasó de **$1.133 en enero a $1.886 en diciembre** (+66.5%). El modelo incorpora el TC diario para calcular el costo real de cada importación en el momento de la compra, permitiendo ver el impacto real sobre los márgenes mes a mes.

### 2. Riesgo cambiario en cuotas
Las ventas en cuotas generan derechos de cobro en ARS a futuro, mientras que la reposición de stock se paga en USD al TC vigente al momento de la compra. El dashboard cuantifica este descalce: **$3.69B a cobrar en enero 2026** frente a un TC proyectado significativamente más alto.

### 3. Rentabilidad por sucursal
El análisis incorpora costos operativos fijos por sucursal (alquiler + personal) para calcular la contribución neta real de cada punto de venta más allá del margen bruto de producto.

### 4. Estructura de importaciones
Las compras incluyen:
- Arancel externo común (AEC): varía por categoría (0% a 35%)
- Tasa estadística: 3%
- IVA de importación: 21% + percepción adicional

---

## 🛠️ Stack técnico

```
Python 3.11
  ├── pandas          # ETL, transformación de datos, modelado
  ├── numpy           # Cálculos numéricos y tipo de cambio
  └── openpyxl        # Generación del workbook Excel

Excel Avanzado
  ├── Tablas dinámicas y Power Query
  ├── BUSCARX, ÍNDICE+COINCIDIR, SUMAR.SI.CONJUNTO
  └── Formato condicional y validación de datos

JavaScript / HTML
  ├── Chart.js 4.4.1  # Visualizaciones interactivas
  └── CSS Grid + DM Sans / DM Mono
```

---

## 💡 Decisiones de negocio que habilita este sistema

| Pregunta | Respuesta que da el dashboard |
|----------|-------------------------------|
| ¿Qué canal es más rentable después de comisiones y logística? | Margen neto por canal discriminando todos los costos |
| ¿Cuándo conviene vender en cuotas vs contado? | Comparativa de margen ajustado por riesgo cambiario |
| ¿Qué sucursal tiene mejor contribución neta? | Resultado por sucursal descontando costos fijos locales |
| ¿Cuánto IVA voy a pagar el mes que viene? | Proyección de posición fiscal basada en compras comprometidas |
| ¿Cuánto dinero real voy a cobrar en 2026? | Cronograma detallado de cuotas por mes |

---

## 📁 Archivos del proyecto

```
ecommerce-electronica-2025/
├── ecommerce_electronica_2025.xlsx    # Dataset completo (12 hojas)
├── dashboard_electronica_2025.html    # Dashboard interactivo
└── README.md
```

---

## 👤 Autor

**Gonzalo Dalmasso Müller** — Business & Data Analyst

🌐 [Portfolio](https://gondss7.github.io/ecommerce-analytics/) &nbsp;|&nbsp;
💼 [LinkedIn](https://linkedin.com/in/gonzalo-dalmasso-486094206) &nbsp;|&nbsp;
🐙 [GitHub](https://github.com/GonDss7) &nbsp;|&nbsp;
📧 gonzalodalmasso7@hotmail.com
