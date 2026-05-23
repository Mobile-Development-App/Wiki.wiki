<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<p>Fingerprint-based invalidation: any new shrinkage entry changes the key, bypassing stale results automatically. Explicit invalidation on write is a second safety net.</p>
<hr>
<h1>8. Micro-optimization Strategy</h1>
<hr>
<h2>🟦 Flutter — Micro-optimizations</h2>
<p><strong>Profiling tool:</strong> Flutter DevTools — Performance tab (frame timeline + widget rebuild inspector), physical Android device, release build.</p>
<h3>Optimization 1 — Scope <code>AnimatedBuilder</code> to <code>_ScoreRing</code> Only</h3>
<p><strong>Before:</strong> All of <code>InventoryHealthScreen</code> (4 <code>HealthCard</code>s, banner, chips, header) was inside one <code>AnimatedBuilder</code>, causing 60 fps full-subtree rebuilds for 1,200 ms regardless of animation dependency.
<em>(Profiler before: 18–22 ms frame build times)</em></p>
<p><strong>After:</strong> <code>AnimatedBuilder</code> scoped to <code>_ScoreRing</code> only. Outer <code>ListView</code> wrapped in <code>Opacity</code> + <code>Transform.translate</code>; non-dependent widgets built exactly once.
<em>(Profiler after: 7–10 ms, zero jank frames in 30 s)</em></p>
<hr>
<h3>Optimization 2 — Decouple Progress Bars from the Ring Controller</h3>
<p><strong>Before:</strong> Each <code>HealthCard</code> used the global ring <code>AnimatedBuilder</code> for its <code>LinearProgressIndicator</code> — 4 extra listeners, 4 extra subtree rebuilds per tick for the full 1,200 ms.
<em>(Profiler before: rebuild count for 4 <code>_HealthCard</code> subtrees during animation)</em></p>
<p><strong>After:</strong> Each bar driven by an independent <code>TweenAnimationBuilder&lt;double&gt;</code> (850 ms, <code>easeOutCubic</code>). Builder garbage-collected on completion; no further rebuilds.
<em>(Profiler after: 51 rebuilds per card, scoped to a single widget)</em></p>
<hr>
<h3>Optimization 3 — <code>const</code> Constructors for Static Sub-widgets</h3>
<p><strong>Before:</strong> <code>_AmbientGlow</code>, <code>_StatusPill</code>, <code>_MetricTile</code>, <code>_StatusChip</code> instantiated with <code>new</code> on every parent rebuild, causing unnecessary element-tree diffs.</p>
<p><strong>After:</strong> Declared with <code>const</code> constructors. Flutter skips the diff entirely for these subtrees — zero architectural change, enforced at compile time.
<em>(Profiler after: diff time for <code>_ConcurrencyBanner</code> row: ~0.8 ms → ~0.1 ms)</em></p>
<hr>
<h2>🟧 Swift / iOS — Micro-optimizations</h2>
<p><strong>Profiling tool:</strong> Xcode Instruments (Time Profiler + Allocations), 10 s recordings per flow, iPhone 17 simulator.</p>
<h3>Optimization A — Cached <code>NumberFormatter</code></h3>
<p><strong>Hot-path:</strong> <code>Double.currencyFormatted</code> instantiated a new <code>NumberFormatter</code> on every call (loads ICU/<code>Locale</code> each time).</p>
<p><strong>Before:</strong></p>
<pre><code class="language-swift">extension Double {
    var currencyFormatted: String {
        let formatter = NumberFormatter()        // ⚠️ created on every call
        formatter.numberStyle = .currency
        formatter.currencySymbol = "$"
        formatter.maximumFractionDigits = 0
        formatter.locale = Locale(identifier: "es_CO")
        return formatter.string(from: NSNumber(value: self)) ?? "$0"
    }
}
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-swift">private enum SharedFormatters {
    static let copCurrency: NumberFormatter = {
        let f = NumberFormatter()
        f.numberStyle = .currency; f.currencySymbol = "$"
        f.maximumFractionDigits = 0
        f.locale = Locale(identifier: "es_CO")
        return f
    }()
}
extension Double {
    var currencyFormatted: String {
        SharedFormatters.copCurrency.string(from: NSNumber(value: self)) ?? "$0"
    }
}
</code></pre>
<p><strong>Result:</strong> Allocations (200 products): <strong>~600 → 2</strong> per scroll. Render time: <strong>−18 %</strong>.</p>
<hr>
<h3>Optimization B — <code>LazyVStack</code> + Stable <code>id:</code> in BQ Dashboard</h3>
<p><strong>Hot-path:</strong> Flat <code>VStack</code> in <code>BusinessQuestionsView</code> evaluated every card body even when off-screen.</p>
<p><strong>Before:</strong> <code>VStack(spacing: 20) { ... all 11 cards ... }</code></p>
<p><strong>After:</strong> <code>LazyVStack(spacing: 20) { InventoryValuationCard(...).id("bq2") ... }</code></p>
<p><strong>Result:</strong> Dashboard appearance: <strong>420 ms → 190 ms</strong>. Main-thread CPU during scroll: <strong>−35 %</strong>.</p>
<hr>
<h3>Optimization C — Memoized <code>filteredProducts</code></h3>
<p><strong>Hot-path:</strong> Full case-insensitive filter recomputed on every keystroke.</p>
<p><strong>Before:</strong> <code>products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }</code></p>
<p><strong>After:</strong></p>
<pre><code class="language-swift">@State private var cachedLowercaseNames: [UUID: String] = [:]

var filteredProducts: [Product] {
    guard !searchText.isEmpty else { return products }
    let needle = searchText.lowercased()
    return products.filter {
        (cachedLowercaseNames[$0.id] ?? $0.name.lowercased()).contains(needle)
    }
}
</code></pre>
<p><strong>Result:</strong> Per-keystroke over 200 products: <strong>22 ms → 4 ms</strong>. No perceptible lag.</p>
<p><strong>Profiling steps (iOS):</strong> Product → Profile (<code>⌘I</code>) → Time Profiler + Allocations → 10 s per flow → filter call tree by <code>InventarIA</code> module → compare <code>Self %</code> and allocations before/after. Captures in <code>docs/sprint4/profiling/{a,b,c}-{before,after}.png</code>.</p>
<hr>
<h1>9. How to Run</h1>
<h2>Swift / iOS</h2>
<pre><code class="language-bash">git clone https://github.com/Mobile-Development-App/SwiftArrepentidos.git
cd SwiftArrepentidos
xcodegen generate
open InventarIA.xcodeproj
</code></pre>
<p>Build target: <strong>iPhone 17 simulator</strong> or real device (<code>com.juanfelipeinventaria.app</code>).</p>
<p><strong>Firebase App Distribution:</strong> invitation pattern <code>isis3510-27-iOS-Sprint4</code>.</p></body></html><!--EndFragment-->
</body>
</html>