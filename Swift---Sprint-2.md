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

# Analytics Pipeline - Sprint 2

## Descripción general

InventarIA implementa un pipeline de analytics completo que fluye desde la recolección de datos transaccionales en el backend hasta la visualización interactiva en el frontend móvil. El pipeline soporta modo híbrido online/offline.

## Diagrama del Analytics Pipeline

```mermaid
flowchart TD
    subgraph "Data Sources (Backend)"
        A1[Firebase Auth<br/>Usuarios y sesiones] 
        A2[Firestore<br/>Productos, Ventas, Alertas]
        A3[Cloud Functions<br/>Lógica de negocio]
    end

    subgraph "REST API Layer"
        B1["/api/dashboard<br/>KPIs agregados"]
        B2["/api/analytics/sales-trend<br/>Tendencia de ventas"]
        B3["/api/analytics/stock-by-category<br/>Stock por categoría"]
        B4["/api/analytics/export<br/>Exportación de reportes"]
        B5["/api/products<br/>Datos de inventario"]
        B6["/api/alerts<br/>Alertas del sistema"]
    end

    subgraph "Networking Layer (iOS)"
        C1[APIClient<br/>HTTP + Auth Headers]
        C2[NetworkMonitor<br/>Conectividad]
        C3[APIResponse wrapper<br/>Parsing genérico]
    end

    subgraph "Data Transformation"
        D1[DTOs<br/>DashboardDTO<br/>SalesTrendItemDTO<br/>StockByCategoryDTO]
        D2[Domain Models<br/>SalesDataPoint<br/>StockLevelData<br/>DashboardStats]
    end

    subgraph "Repository Layer"
        E1[AnalyticsRepository]
        E2[ProductRepository]
        E3[AlertRepository]
        E4[PersistenceService<br/>Cache local]
    end

    subgraph "Business Logic"
        F1["AnalyticsViewModel<br/>• salesTrend (% cambio)<br/>• totalSales<br/>• averageDailySales"]
        F2["InventoryViewModel<br/>• generateAlerts()<br/>• restockNeeded<br/>• profitMargin"]
    end

    subgraph "Presentation Layer"
        G1["AnalyticsView<br/>Charts (Line/Bar/Pie)"]
        G2[HomeView<br/>Dashboard KPIs]
        G3[RestockView<br/>Sugerencias priorizadas]
        G4[NotificationsView<br/>Alertas context-aware]
    end

    A2 --> A3 --> B1 & B2 & B3 & B4 & B5 & B6
    A1 --> C1
    B1 & B2 & B3 & B4 --> C1
    B5 --> C1
    B6 --> C1
    C2 --> E1 & E2 & E3
    C1 --> C3 --> D1 --> D2
    D2 --> E1 & E2 & E3
    E1 & E2 & E3 --> E4
    E4 -.->|Offline fallback| E1 & E2 & E3
    E1 --> F1
    E2 & E3 --> F2
    F1 --> G1 & G2
    F2 --> G3 & G4
``````


Componentes del Pipeline
1. Recolección de datos (Backend)
Firebase Firestore almacena todos los datos transaccionales: productos, ventas, movimientos de stock, alertas
Cloud Functions procesan y agregan datos en tiempo real (totales de ventas, conteo de alertas, stock por categoría)
Los datos se exponen via REST API con endpoints específicos para cada tipo de analítica
2. Transporte (Networking Layer)
APIClient maneja todas las peticiones HTTP con autenticación automática (Bearer token de Firebase Auth + X-Store-Id header)
NetworkMonitor (NWPathMonitor) detecta conectividad en tiempo real para decidir si consultar la API o el cache local
APIResponse<T> wrapper genérico parsea la respuesta estandarizada del backend { success, data, error, pagination }
3. Transformación (DTOs → Domain Models)
DTOs (DashboardDTO, SalesTrendItemDTO, StockByCategoryDTO) mapean el JSON del backend, incluyendo conversión de Firestore Timestamps ({ _seconds, _nanoseconds }) a Date de Swift
El método .toDomain() en cada DTO convierte a modelos de dominio limpios que la capa de UI consume
4. Almacenamiento y Cache (Repository + Persistence)
AnalyticsRepository implementa el patrón online-first con fallback offline: intenta cargar del API, si falla usa datos cacheados
PersistenceService almacena datos localmente usando Codable + FileManager con metadata de cache (timestamp, staleness check)
5. Procesamiento (ViewModels)
AnalyticsViewModel calcula métricas derivadas automáticamente:
salesTrend: porcentaje de cambio entre primera y segunda mitad del periodo
totalSales: suma acumulada
averageDailySales: promedio diario
InventoryViewModel genera alertas context-aware y calcula sugerencias de reabastecimiento
6. Visualización (Views)
Charts framework (iOS 16+) renderiza gráficos interactivos: líneas de tendencia, barras por categoría, distribución pie
Selector de periodo: el usuario puede elegir Semana/Mes/Trimestre/Año, y el pipeline recalcula todo automáticamente
Exportación: generación de reportes CSV/Excel descargables via endpoint del backend

##Flujo de datos para BQ2 (Tendencia de ventas)

Usuario selecciona "Mes" en AnalyticsView
    → AnalyticsViewModel.loadData(for: .month)
    → AnalyticsRepository.fetchSalesTrend(range: "month")
    → APIClient.request(.salesTrend, params: ["range": "month"])
    → GET /api/analytics/sales-trend?range=month
    → Backend agrega ventas diarias del último mes desde Firestore
    → Response: [{ date, totalSales, orderCount }]
    → [SalesTrendItemDTO].map { $0.toDomain() } → [SalesDataPoint]
    → Cache updated via PersistenceService
    → AnalyticsViewModel.salesData = dataPoints
    → AnalyticsViewModel.salesTrend = ((secondHalf - firstHalf) / firstHalf) * 100
    → AnalyticsView re-renders: Line chart + trend badge (↑12.5% or ↓3.2%)


---

## Pagina 3: Architectural Design

```markdown
# Architectural Design - Sprint 2

## 1. Arquitectura general del sistema

InventarIA sigue una arquitectura **cliente-servidor** con un frontend SwiftUI nativo y un backend en Firebase (Cloud Functions + Firestore + Auth). La comunicación es via REST API con autenticación basada en tokens JWT.

### Diagrama de arquitectura de alto nivel

```mermaid
flowchart TB
    subgraph "iOS App (SwiftUI)"
        direction TB
        V[Views Layer<br/>SwiftUI Views]
        VM[ViewModel Layer<br/>ObservableObject + @Published]
        R[Repository Layer<br/>Data Abstraction]
        S[Services Layer<br/>Networking, Persistence, Camera, AI]
    end

    subgraph "Backend (Firebase)"
        CF[Cloud Functions<br/>REST API - Node.js/Express]
        FS[Cloud Firestore<br/>NoSQL Database]
        FA[Firebase Auth<br/>Authentication]
    end

    subgraph "External Services"
        VF[Apple Vision Framework<br/>On-device ML]
        OAI[OpenAI Vision API<br/>Product Recognition]
    end

    V <-->|@EnvironmentObject<br/>@Published bindings| VM
    VM --> R
    R --> S
    S <-->|HTTPS + JWT| CF
    S <-->|Firebase SDK| FA
    CF <--> FS
    CF <--> FA
    S --> VF
    S -.->|Optional| OAI
``````

Rationale: Se eligió una arquitectura en capas (layered architecture) porque:

1. Separation of Concerns: Cada capa tiene una responsabilidad única, facilitando el mantenimiento y testing
2. Independencia de UI: Los ViewModels no conocen las vistas; las vistas solo observan propiedades publicadas
3. Intercambiabilidad del backend: Los Repositories abstraen la fuente de datos; si se cambia el backend, solo se modifica el Repository sin tocar ViewModels ni Views
4. Soporte offline: La capa de Repository decide si usar API o cache local, transparente para el ViewModel
