# Sprint 3

## Members
- Borbon Holguin, Luis Alfredo
- Torres Lopez, Daniel Felipe
- Salcedo Suarez, Brayan Estiven

**Team 27 · Flutter**

---

## Index


## 1. Business Questions (BQs)

## 2. Eventual Connectivity Strategy

## 3. Local Storage Strategy

## 4. Multi-threading/Concurrency Strategy

## 5. Caching Strategy
---
## 1. Business Questions (BQs)
The Business Questions (BQs) addressed in this sprint 3 focus on user experience, retention and operational efficiency, building on the foundations of previous sprints.
## Implemented Business Questions
| Nº  | Business Question | Type | Rationale |
|-----|------------------|------|-----------|
| BQ1 | What is the average processing latency between inventory event reception and database persistence in InventarIA? | Type 2 | This evaluates system performance and data latency, ensuring the app provides reliable and timely inventory information. |
| BQ3 | For a user receiving a low-stock alert, how many days pass before they restock the specific product? | Type 2 | Provides actionable insight for each user to improve alert timing and prevent stockouts. |
| BQ4 | For a user notified of a product nearing expiration, which items do they mark as prioritized for sale or removal in the app? | Type 2 | The user can take immediate action to reduce waste; the app directly supports this daily decision. |
| BQ5 | Which screens or actions does a user engage with most during their peak business hours? | Type 2 | Shows the user which features are most efficient for them in daily operations and can guide shortcuts or tips. |
| BQ7 | How does the use of barcode scanning versus manual entry affect a user’s inventory accuracy over the last 30 days? | Type 2 | Informs feature improvements and recommendations to enhance accuracy for users. |
| BQ8 | Which analytical features (alerts, reports, recommendations) does a user access most in a week, and which do they rarely use? | Type 2 | Guides targeted improvements and simplifies user workflow based on actual usage. |
---
## 2. Eventual Connectivity Strategy

### 2.1 Strategy Description
We have adopted a robust **Offline-First** approach, complemented by a **Retry Queue** mechanism for operations requiring connectivity.

The application prioritizes the availability of local data and ensures that user operations can continue uninterrupted, even without an internet connection. Data is synchronized with the server as soon as connectivity is restored.

### 2.2 Scenarios Considered

- **No internet:**  
  The device has no active network connection (Wi-Fi or mobile data).

- **Intermittent connection:**  
  The network connection is unstable, with frequent drops and reconnections.

- **Data conflicts:**  
  Multiple users (or the same user on different devices) modify the same data, or data is modified both locally and on the server before synchronization.

### 2.3 App Behavior

#### No internet
- The application operates entirely with locally stored data.
- Create, edit, and delete operations are logged in a **Retry Queue**.
- A clear visual indication is displayed to inform the user that the system is operating offline.
- Features that strictly depend on real-time data may:
  - Display outdated data, or  
  - Be temporarily disabled.

#### Intermittent Connection
- The application attempts to synchronize pending operations in the **Retry Queue** when a connection is detected.
- If synchronization fails:
  - The operation remains in the queue.
  - It is retried using an **exponential backoff strategy**.
- Data reads:
  - Prioritize the local cache.
  - Attempt to refresh from the server if the connection allows it and the cache is stale.

#### Data Conflicts
- A Last Write Wins (LWW) strategy is implemented for simple conflicts, where the most recent version (based on timestamp) prevails.
- For more complex conflicts:
  - Server-side resolution logic could be implemented, or the user could be notified for manual resolution.  

---
## 3. Local Storage Strategy

### 3.1 Technology Used
For persistent local storage, we have chosen **sqflite**, an SQLite database implementation for Flutter.

### 3.2 Data Stored Locally

- **User data:**  
  Profile information and application preferences.

- **Authentication tokens:**  
  Used to maintain the user session across app usage.

- **Application data:**  
  Core data required for the app to function, including:
  - Listings of items  
  - Item details  
  - Categories  

- **Pending operations queue:**  
  Write operations (create, edit, delete) that must be synchronized with the server once connectivity is restored.

- **Offline notifications:**  
  Messages or alerts that need to be displayed to the user even without connectivity.


### 3.3 Justification

- **Persistence:**  
  sqflite provides durable storage that survives application and device restarts.

- **Query capabilities:**  
  Supports complex SQL queries, enabling efficient filtering, sorting, and advanced local search functionality.

- **Performance:**  
  SQLite is lightweight and fast, making it well-suited for mobile environments.

- **Flutter ecosystem:**  
  sqflite is a mature and well-supported solution within the Flutter ecosystem.

- **Data structure:**  
  Enables a relational data model, which is ideal for managing interconnected entities.
