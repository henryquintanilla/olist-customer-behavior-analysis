# Análisis de Comportamiento y Retención de Clientes | Olist E-commerce

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![DuckDB](https://img.shields.io/badge/SQL-DuckDB-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Contexto del Proyecto

Este proyecto analiza el ciclo de vida transaccional de **Olist**, un integrador de marketplaces brasileño, utilizando un dataset público de Kaggle de **99,000 órdenes** (2016-2018) (https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

El objetivo principal fue diagnosticar la salud de la cartera de clientes y responder dos preguntas estratégicas:
1.  ¿Olist logra retener a sus usuarios a lo largo del tiempo? (Análisis de Cohortes)
2.  ¿Quiénes son los usuarios más valiosos y cómo debemos segmentarlos? (Segmentación RFM)

## 2. Stack Tecnológico

* **Lenguaje:** Python
* **Procesamiento:** Pandas (Limpieza y agregación), DuckDB (Lógica SQL analítica).
* **Visualización:** Seaborn & Matplotlib.
* **Metodología:** Cohort Analysis + RFM Segmentation.

---

## 3. Hallazgos Clave

### a. El Problema de la "Cubeta Agujerada" (Cohortes)
Se realizó un análisis de cohortes mensual para medir la retención.

![Heatmap de Retención](images/cohort_heatmap.png)

**Insight:**
* La retención al mes 1 es consistentemente **< 1%**.
* Esto confirma que el modelo de negocio es puramente **transaccional**. Los usuarios acuden para resolver una necesidad puntual y no generan lealtad orgánica hacia la plataforma.

### b. Segmentación Estratégica (RFM)
Dada la baja recurrencia, se descartó una segmentación tradicional debido a la extrema concentración de clientes de una sola compra y se aplicó un modelo RFM (Recencia, Frecuencia, Monto) adaptado a la realidad del negocio, penalizando fuertemente la inactividad reciente.

![Distribución RFM](images/rfm_distribution.png)

**Insight:**
* **96%** de los clientes son compradores de una única vez (Frecuencia = 1).
* La inmensa mayoría de la base se clasifica como **"New Customers"** (recientes) o **"Lost"** (antiguos sin retorno).
* Los segmentos de alto valor ("Champions") son estadísticamente irrelevantes en volumen, lo que sugiere que las estrategias de fidelización masiva tendrían un ROI negativo.

---

## 4. Recomendaciones de Negocio

Basado en la data, se sugieren los siguientes cambios tácticos:

1.  **Pivotar la Estrategia de Growth:** Dejar de invertir presupuesto en intentos de "Resurrección" de clientes perdidos (Churn masivo).
2.  **Maximizar el AOV (Average Order Value):** Dado que el cliente solo compra una vez, la rentabilidad debe capturarse en esa única transacción mediante estrategias agresivas de **Cross-selling y Up-selling** en el checkout.
3.  **Programa B2B Selectivo:** Identificar manualmente al <1% de "Champions" (probables revendedores) para gestión directa, separándolos del funnel de marketing automatizado.

---

## 5. Estructura del Repositorio

```text
├── data/                      # Datasets crudos (Olist)
├── notebooks/              
│   ├── 01_exploration.ipynb   # Revisión rápida de los csv en la carpeta data
│   └── 02_analysis.ipynb      # Cohortes, SQL y RFM (Main Analysis)
├── images/                    # Gráficos y recursos visuales
├── README.md                  # Resumen ejecutivo
└── requirements.txt           # Dependencias
```
---
##  6. Contaco

Análisis creado por Henry Quintanilla Suáres. https://www.linkedin.com/in/henry-quintanilla/