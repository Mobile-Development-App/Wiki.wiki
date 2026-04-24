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

<img width="1500" height="135" alt="diagram" src="https://github.com/user-attachments/assets/9787e210-2a0d-4f70-968e-1ce41da78d1c" />

---

## 3. Local Storage Strategy

### 3.1 Technology Used
For persistent local storage, we have chosen **sqflite**, an SQLite database implementation for Flutter.

### 3.2 Data & Justification

| Data Type | Description | Justification |
|----------|------------|--------------|
| User Data | Profile information and application preferences | Enables personalized experience and persistence across sessions |
| Authentication Tokens | Maintains user session | Avoids repeated logins and supports offline continuity |
| Application Data | Items, item details, categories | Core data required for app functionality and offline access |
| Pending Operations Queue | Create, edit, delete operations pending sync | Supports Offline-First strategy and ensures data consistency |
| Offline Notifications | Alerts/messages shown without connectivity | Keeps user informed even without internet |
| Database Choice (sqflite) | SQLite-based local storage | Provides persistence, high performance, relational structure, and strong Flutter support |

---
## 4. Multi-threading / Concurrency Strategy

### 4.1 Approach
In Flutter, concurrency is handled using the following mechanisms:

- **async/await:**  
  Used for asynchronous operations that must not block the main (UI) thread, such as network requests, database operations, and file handling.

- **Isolates:**  
  Used for computationally intensive tasks. Isolates run on separate threads and do not share memory with the main thread, communicating through message passing.

<img width="1500" height="280" alt="diagram (2)" src="https://github.com/user-attachments/assets/e7dc857e-6fff-4626-ba24-51f052a14d8a" />


### 4.2 Use Cases

| Use Case | Implementation |
|----------|--------------|
| API Calls | async/await |
| Local Database Operations (sqflite) | async/await |
| Image Processing | Isolates (when resource-intensive) |
| Background Data Synchronization | async/await (+ Isolates for large volumes) |
| Advanced Search & Filtering | Isolates (for large datasets) |


### 4.3 Problems Solved

The implemented concurrency strategy addresses the following key challenges:

- UI Blocking: Prevents the interface from freezing during long-running operations by executing tasks asynchronously or in separate threads.

- Performance: Improves responsiveness by allowing operations to run in parallel or in the background.

- User Experience: Ensures a smooth and fluid interaction, which is critical for the perceived quality of the application.
---
## 5. Caching Strategy

### 5.1 Cache Type

| Type | Description |
|------|------------|
| In-memory | Used for frequently accessed data during the current session |
| On-disk | Used for data that must persist between sessions and reduce network requests |


### 5.2 Cached Data

The application caches the following types of data:

- **API Data:** Responses such as item listings, item details, and categories (e.g., home screen data).

- **Images:** User profile pictures, item thumbnails, and detailed images.

- **Configuration & Preferences:** Data that does not change frequently and is required for consistent app behavior.

### 5.3 Cache Policies

#### Expiration (TTL - Time To Live)

| Cache Type | Policy |
|------------|--------|
| In-memory | Short expiration (e.g., 5–10 minutes) or invalidated on specific events |
| On-disk | Longer expiration (e.g., 1 hour to 24 hours), depending on data criticality |


#### Invalidation

Cache invalidation is handled through the following strategies:

- **Manual / On Event:** Data is invalidated after successful write operations (create, edit, delete).  

- **Expiration Policy:** Cached data is automatically removed once its TTL has expired.

- **On Logout:** All user-related cached data is cleared to ensure privacy and proper data loading for the next session.