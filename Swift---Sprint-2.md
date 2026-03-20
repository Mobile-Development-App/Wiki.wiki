# Business Questions

# Business Questions (BQs) - Sprint 2

## Listado de Business Questions implementadas

| # | Business Question | Tipo | Implementación | Rationale |
|---|-------------------|------|----------------|-----------|
| BQ1 | ¿Cuáles productos necesitan reabastecimiento inmediato y en qué cantidad? | **Type 2 - Prescriptive** | `RestockView.swift` + `InventoryViewModel.swift` | No basta con saber qué productos están bajos (descriptivo); el sistema debe **recomendar acciones concretas**: qué productos reabastecer, en qué orden de prioridad, y cuántas unidades pedir. Esto guía la toma de decisiones del dueño de tienda. |
| BQ2 | ¿Cuál es la tendencia de ventas en un periodo y cómo se compara con periodos anteriores? | **Type 2 - Predictive/Prescriptive** | `AnalyticsViewModel.swift` + `AnalyticsView.swift` | El dueño necesita entender si su negocio está creciendo o decreciendo. El sistema calcula automáticamente el porcentaje de cambio entre la primera y segunda mitad del periodo seleccionado, permitiendo anticipar tendencias y tomar decisiones de inventario. |
| BQ3 | ¿Qué productos están en riesgo de vencimiento o pérdida y qué acción se debe tomar? | **Type 2 - Prescriptive** | `InventoryViewModel.generateAlerts()` + `NotificationsView.swift` | Las alertas context-aware no solo informan (descriptivo), sino que priorizan automáticamente por urgencia (HIGH/MEDIUM/LOW) y generan recomendaciones de acción, como liquidar antes de vencimiento o reabastecer productos agotados. |
| BQ4 | ¿Cuál es el margen de ganancia real por producto y cuáles son los más rentables? | **Type 1 - Descriptive/Diagnostic** | `Product.profitMargin` + `AnalyticsView.swift` | El cálculo automático de margen `((salePrice - costPrice) / costPrice) * 100` permite al dueño identificar cuáles productos son más rentables sin necesidad de cálculos manuales. Esto es fundamental para decisiones de pricing. |
| BQ5 | ¿Cuál es el valor total del inventario y cómo se distribuye por categoría? | **Type 1 - Descriptive** | `AnalyticsRepository.fetchStockByCategory()` + `AnalyticsView.swift` | Conocer la distribución del valor del inventario por categoría ayuda al dueño a entender dónde está concentrada su inversión y si hay desbalances que requieran atención. |

## Clasificación de tipos de BQ

- **Type 1 (Descriptive/Diagnostic):** Responden "¿Qué pasó?" o "¿Por qué pasó?" — Muestran datos históricos y métricas calculadas.
- **Type 2 (Predictive/Prescriptive):** Responden "¿Qué va a pasar?" o "¿Qué debería hacer?" — Generan recomendaciones automáticas basadas en análisis de datos.

## Nota sobre cambios desde Sprint 1

Las BQs se mantienen consistentes con las propuestas en Sprint 1. Se refinó BQ1 para incluir la priorización automática por urgencia (no solo listar productos bajos, sino ordenarlos y sugerir cantidades). BQ2 se enriqueció con cálculo automático de tendencia porcentual.
