<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 — InventarIA Wiki · Team 27</h1>
<h2>Team Members</h2>

Platform | Members
-- | --
Flutter | Luis Alfredo Borbon Holguin · Daniel Felipe Torres Lopez · Brayan Estiven Salcedo Suarez
Swift / iOS | Angel Peñaranda · Juan Felipe Ledesma · Santiago Orduz


<p><strong>BQ10 invalidation:</strong> Fingerprint-based — any new shrinkage entry produces a different key and bypasses the stale result automatically. Explicit invalidation via <code>WasteStore</code> provides a second safety net.</p>
<hr>
<h1>8. Micro-optimization Strategy</h1>
<h2>🟦 Flutter</h2>
<p><strong>Profiling tool:</strong> Flutter DevTools — Performance tab (frame timeline + widget rebuild inspector), on a physical Android device running the release build.</p>
<h3>Optimization 1 — Scoping the Animated Rebuild to the Score Ring</h3>
<p><strong>Before:</strong> The entire <code>InventoryHealthScreen</code> subtree was inside a single <code>AnimatedBuilder</code>, rebuilding all widgets at 60 fps for 1,200 ms regardless of animation dependency.
<em>(Profiler before: frame build times 18–22 ms during animation)</em></p>
<p><strong>After:</strong> <code>AnimatedBuilder</code> scoped to <code>_ScoreRing</code> only. The outer <code>ListView</code> uses <code>Opacity</code> and <code>Transform.translate</code> (sample once per frame, no subtree rebuild). Non-animation widgets build exactly once.
<em>(Profiler after: frame build times 7–10 ms, zero jank frames in a 30-second session)</em></p>
<h3>Optimization 2 — Decoupling Card Progress Bars from the Global Controller</h3>
<p><strong>Before:</strong> Each <code>HealthCard</code> subscribed to the global ring controller via its own <code>AnimatedBuilder</code>, creating four extra subtree rebuilds per tick for the full 1,200 ms.</p>
<p><strong>After:</strong> Each progress bar uses an independent <code>TweenAnimationBuilder&lt;double&gt;</code> (850 ms, <code>easeOutCubic</code>). Once complete, the builder is garbage-collected — no ongoing rebuild budget consumed.
<em>(Profiler after: rebuild count reduced to 51 per card, scoped to a single widget)</em></p>
<h3>Optimization 3 — <code>const</code> Constructors for Static Sub-widgets</h3>
<p><strong>Before:</strong> <code>_AmbientGlow</code>, <code>_StatusPill</code>, <code>_MetricTile</code>, and <code>_StatusChip</code> instantiated with <code>new</code> on every parent rebuild, triggering unnecessary element tree diffs.</p>
<p><strong>After:</strong> All fixed-property widgets declared <code>const</code>. Flutter skips the element tree diff entirely for these subtrees.
<em>(Profiler after: element tree diff time for <code>_ConcurrencyBanner</code> and status chip row: ~0.8 ms → ~0.1 ms per rebuild)</em></p>
<hr>
<h2>🟧 Swift / iOS</h2>
<p><strong>Profiling tool:</strong> Xcode Instruments (Time Profiler + Allocations), 10-second recordings per flow on the iPhone 17 simulator.</p>
<h3>Optimization A — Cached <code>NumberFormatter</code></h3>
<p><strong>Hot-path:</strong> Every <code>ProductRow</code>, BQ cell, and total called <code>Double.currencyFormatted</code>, which instantiated a new <code>NumberFormatter</code> (loads ICU/<code>Locale</code>) on each call.</p>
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
        f.numberStyle = .currency
        f.currencySymbol = "$"
        f.maximumFractionDigits = 0
        f.locale = Locale(identifier: "es_CO")
        return f
    }()
    static let groupedInt: NumberFormatter = {
        let f = NumberFormatter()
        f.numberStyle = .decimal
        f.groupingSeparator = "."
        return f
    }()
}

extension Double {
    var currencyFormatted: String {
        SharedFormatters.copCurrency.string(from: NSNumber(value: self)) ?? "$0"
    }
}
</code></pre>
<p><strong>Result:</strong> Allocations over 200 products: ~600 → 2 per full scroll. Catalog render time: −18 %.</p>
<hr>
<h3>Optimization B — <code>LazyVStack</code> + Stable <code>id:</code> in BQs</h3>
<p><strong>Hot-path:</strong> <code>BusinessQuestionsView</code> used a flat <code>VStack</code>, evaluating every card body even when off-screen.</p>
<p><strong>Before:</strong></p>
<pre><code class="language-swift">ScrollView {
    VStack(spacing: 20) {
        InventoryValuationCard(...)
        PeakActivityHoursCard(...)
        // ... 10 more cards
    }
}
</code></pre>
<p><strong>After:</strong></p>
<pre><code class="language-swift">ScrollView {
    LazyVStack(spacing: 20) {
        InventoryValuationCard(...).id("bq2")
        PeakActivityHoursCard(...).id("bq6")
        // ... 10 more cards
    }
}
</code></pre>
<p><strong>Result:</strong> Dashboard appearance time: ~420 ms → ~190 ms on iPhone 12. CPU during scroll: −35 %.</p>
<hr>
<h3>Optimization C — Memoized <code>filteredProducts</code></h3>
<p><strong>Hot-path:</strong> <code>InventoryView</code> recomputed the full filter on every keystroke using <code>localizedCaseInsensitiveContains</code>, which re-lowercases every product name on each call.</p>
<p><strong>Before:</strong></p>
<pre><code class="language-swift">var filteredProducts: [Product] {
    products.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
}
</code></pre>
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
<p><strong>Result:</strong> Per-keystroke filtering over 200 products: ~22 ms → ~4 ms. No perceptible lag while typing.</p>
<h3>How We Profiled (iOS)</h3>
<ol>
<li>Xcode → <strong>Product → Profile</strong> (<code>⌘I</code>)</li>
<li>Select <strong>Time Profiler</strong> (CPU) and <strong>Allocations</strong> (memory)</li>
<li>Record 10 s per flow (scroll catalog / open BQs / type in search); filter call tree by <code>InventarIA</code> module; note <code>Self %</code> and <code>Allocations</code> before and after each change</li>
<li>Captures saved in <code>docs/sprint4/profiling/{a,b,c}-{before,after}.png</code></li>
</ol>
<hr>
<h1>9. How to Run</h1>
<h2>Swift / iOS</h2>
<pre><code class="language-bash">git clone https://github.com/Mobile-Development-App/SwiftArrepentidos.git
cd SwiftArrepentidos
xcodegen generate
open InventarIA.xcodeproj
</code></pre>
<p>Build target: <strong>iPhone 17 simulator</strong> or real device (free provisioning, bundle ID <code>com.juanfelipeinventaria.app</code>).</p>
<h2>Distribution (Firebase App Distribution)</h2>
<p>See Sprint 4 delivery section for installable build instructions. Invitation pattern: <code>isis3510-27-iOS-Sprint4</code>.</p></body></html><!--EndFragment-->
</body>
</html>