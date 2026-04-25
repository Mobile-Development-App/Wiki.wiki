<html>
<body>
<html>
<head></head>
<body>

<hr>
<h1>Sprint 3 — InventarIA Wiki</h1>

<h2>Members</h2>

<p><strong>Team 27 · Flutter</strong></p>
<ul>
<li>Borbon Holguin, Luis Alfredo</li>
<li>Torres Lopez, Daniel Felipe</li>
<li>Salcedo Suarez, Brayan Estiven</li>
</ul>

<p><strong>Team 27 · Swift / iOS</strong></p>
<ul>
<li>Angel Peñaranda</li>
<li>Juan Felipe Ledesma</li>
<li>Santiago Orduz</li>
</ul>

<hr>

<h2>Table of Contents</h2>
<ol>
<li>Business Questions (BQs)</li>
<li>Eventual Connectivity Strategy</li>
<li>Local Storage Strategy</li>
<li>Multi-threading / Concurrency Strategy</li>
<li>Cache Strategy</li>
</ol>

<hr>

<h2>1. Business Questions (BQs)</h2>

<p>
The Business Questions (BQs) in Sprint 3 are designed to evaluate
<strong>system performance, user behavior, and operational decision-making</strong>.
These questions extend the analytical baseline defined in Sprint 2 and are
computed entirely on-device using instrumented data pipelines and usage tracking.
</p>

<hr>

<h3>1.1 Sprint 2 — Business Questions (Context)</h3>

<p>
Sprint 2 established the analytical foundation by defining metrics over inventory
state and user interaction patterns.
</p>

<table border="1" cellspacing="0" cellpadding="6">
<thead>
<tr>
<th>No.</th>
<th>Business Question</th>
<th>Type</th>
<th>Data Source</th>
</tr>
</thead>
<tbody>
<tr>
<td>BQ1</td>
<td>Average latency between receiving an inventory event and database persistence</td>
<td>Type 1</td>
<td>In-memory pipeline logs</td>
</tr>
<tr>
<td>BQ2</td>
<td>Total inventory valuation</td>
<td>Type 2</td>
<td>Product catalog × cost</td>
</tr>
<tr>
<td>BQ3</td>
<td>Time between low-stock alert and restock</td>
<td>Type 2</td>
<td>Alerts vs updates</td>
</tr>
<tr>
<td>BQ4</td>
<td>Product prioritization near expiration</td>
<td>Type 2</td>
<td>Alerts + actions</td>
</tr>
<tr>
<td>BQ5</td>
<td>Most used screens/actions</td>
<td>Type 2</td>
<td>Usage tracking</td>
</tr>
<tr>
<td>BQ6</td>
<td>Peak activity time</td>
<td>Type 2</td>
<td>Event timestamps</td>
</tr>
<tr>
<td>BQ7</td>
<td>Scan vs manual accuracy</td>
<td>Type 2</td>
<td>Tracking logs</td>
</tr>
<tr>
<td>BQ8</td>
<td>Feature usage frequency</td>
<td>Type 2</td>
<td>Analytics events</td>
</tr>
</tbody>
</table>

<p>
Type 1 BQs measure <strong>system-level performance</strong>, while Type 2 BQs capture
<strong>user behavior and business insights</strong>.
</p>

<hr>

<h3>1.2 Sprint 3 — Flutter BQ Implementation</h3>

<p>
The Flutter application extends these BQs by introducing
<strong>pipeline instrumentation and behavioral analytics tracking</strong>.
</p>

<ul>
<li><strong>BQ1 (Latency)</strong>: computed using in-memory logs across pipeline stages.</li>
<li><strong>BQ3 (Restock delay)</strong>: derived from alert and update timestamps.</li>
<li><strong>BQ4 (Expiration prioritization)</strong>: analyzes user reactions to near-expiry alerts.</li>
<li><strong>BQ5 (Peak usage behavior)</strong>: aggregates navigation events.</li>
<li><strong>BQ7 (Accuracy comparison)</strong>: compares scan vs manual corrections.</li>
<li><strong>BQ8 (Feature usage)</strong>: measures engagement with analytics features.</li>
</ul>

<hr>

<h3>1.3 Flutter BQ Architecture (What was built and why)</h3>

<p><strong>1. Pipeline Logging Layer</strong><br>
Captures execution metrics for each processing stage to support performance analysis.</p>

<p><strong>2. Usage Tracking Layer</strong><br>
Records interactions such as navigation, edits, alerts, and input methods.</p>

<p><strong>3. Data Processing Layer</strong><br>
Transforms raw logs into metrics like time intervals, distributions, and comparisons.</p>

<hr>

<h3>1.4 Flutter Team Contributions (Detailed)</h3>

<ul>
<li><strong>Luis Alfredo Borbon</strong>: pipeline logging and latency metrics</li>
<li><strong>Daniel Felipe Torres</strong>: usage tracking and event logging</li>
<li><strong>Brayan Estiven Salcedo Suarez</strong>: data aggregation and analytics</li>
</ul>

<hr>

<h3>1.5 Swift / iOS BQ Implementation</h3>

<p>
The iOS application exposes BQs as <strong>on-device analytical cards</strong>,
computed using structured concurrency.
</p>

<ul>
<li>Concurrent analyzers</li>
<li>Offline computation</li>
<li>Cache integration</li>
</ul>

<hr>

<h3>1.6 Swift Team Contributions</h3>

<ul>
<li>Juan Felipe Ledesma: analyzers and dashboard</li>
<li>Angel Peñaranda: analytical models</li>
<li>Santiago Orduz: data pipeline</li>
</ul>

<hr>

<h2>2. Eventual Connectivity Strategy</h2>

<p><strong>Offline-First architecture</strong> ensuring full functionality without connectivity.</p>

<ul>
<li>Immediate local operations</li>
<li>Eventual synchronization</li>
<li>Conflict resolution</li>
</ul>

<hr>

<h2>3. Local Storage Strategy</h2>

<p>Multiple storage mechanisms optimized per use case.</p>

<hr>

<h2>4. Multi-threading / Concurrency Strategy</h2>

<ul>
<li>Non-blocking UI</li>
<li>Parallel execution</li>
<li>Background processing</li>
</ul>

<hr>

<h2>5. Cache Strategy</h2>

<p><strong>Two-layer cache:</strong> in-memory (L1) + persistent (L2).</p>

<hr>

</body>
</html>
</body>
</html>