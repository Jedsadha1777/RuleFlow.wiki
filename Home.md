<html><head></head><body><h1>RuleFlow Guide</h1>
<h2>Part 1: Introduction &amp; Overview</h2>
<h3>1.1 What is RuleFlow?</h3>
<p>RuleFlow is a Business Logic Engine for PHP that allows developers to write business rules using JSON configuration instead of complex hard-coded logic.</p>
<p><strong>Core Principles:</strong></p>
<ul>
<li>Convert business logic into JSON configuration</li>
<li>Process with secure Expression Engine (no eval() usage)</li>
<li>Generate optimized PHP functions for production</li>
</ul>
<h3>1.2 Core Features Overview</h3>

Feature | Description | Use Case
-- | -- | --
Expression Formulas | Mathematical calculations | Price calculations, scoring
Switch/Case Logic | Conditional branching | Category classification, approval workflows
Nested Logic (AND/OR) | Complex conditional logic | Loan approval, risk assessment
Multi-dimensional Scoring | Matrix-based evaluation | Performance reviews, credit scoring
Accumulative Scoring | Progressive rule evaluation | Point systems, rating calculations
Custom Functions | Domain-specific extensions | Business-specific calculations
Template System | Pre-built configurations | Rapid development, best practices
Code Generation | Convert rules to PHP functions | Performance optimization


<h4><strong>When NOT to Use:</strong></h4>
<ul>
<li>Simple calculations (single formula)</li>
<li>Logic that never changes</li>
<li>Performance-critical tight loops</li>
<li>Real-time systems requiring microsecond response</li>
</ul>
<h3>1.5 Installation &amp; Setup</h3>
<h4><strong>Requirements:</strong></h4>
<ul>
<li>PHP 7.4 or higher</li>
<li>JSON extension (built-in)</li>
<li>No external dependencies</li>
</ul>
<h4><strong>Basic Setup:</strong></h4>
<pre><code class="language-php">&lt;?php
require_once 'src/RuleFlow.php';

// Initialize RuleFlow
$ruleFlow = new RuleFlow();

// Verify installation
$systemInfo = $ruleFlow-&gt;getSystemInfo();
echo "RuleFlow version: " . $systemInfo['version'];
</code></pre>
<h4><strong>Directory Structure:</strong></h4>
<pre><code>your-project/
├── src/
│   ├── RuleFlow.php              # Main class
│   ├── FormulaProcessor.php      # Core engine
│   ├── ExpressionEvaluator.php   # Safe expression parser
│   └── Functions/                # Custom functions (auto-loaded)
│       └── YourCustomFunctions.php
├── examples/                     # Sample configurations
└── tests/                       # Test suites
</code></pre>
<h3>1.6 Your First Rule Configuration</h3>
<h4><strong>Example: Simple Discount Calculator</strong></h4>
<p><strong>Step 1: Create Configuration</strong></p>
<pre><code class="language-php">$discountConfig = [
    'formulas' =&gt; [
        [
            'id' =&gt; 'order_total',
            'formula' =&gt; 'price * quantity',
            'inputs' =&gt; ['price', 'quantity']
        ],
        [
            'id' =&gt; 'discount_rate',
            'switch' =&gt; 'customer_tier',
            'when' =&gt; [
                ['if' =&gt; ['op' =&gt; '==', 'value' =&gt; 'gold'], 'result' =&gt; 0.1],
                ['if' =&gt; ['op' =&gt; '==', 'value' =&gt; 'silver'], 'result' =&gt; 0.05]
            ],
            'default' =&gt; 0
        ],
        [
            'id' =&gt; 'final_price',
            'formula' =&gt; 'order_total * (1 - discount_rate)',
            'inputs' =&gt; ['order_total', 'discount_rate']
        ]
    ]
];
</code></pre>
<p><strong>Step 2: Prepare Input Data</strong></p>
<pre><code class="language-php">$orderData = [
    'price' =&gt; 100,
    'quantity' =&gt; 2,
    'customer_tier' =&gt; 'gold'
];
</code></pre>
<p><strong>Step 3: Execute Rules</strong></p>
<pre><code class="language-php">$result = $ruleFlow-&gt;evaluate($discountConfig, $orderData);

echo "Order Total: $" . $result['order_total'];     // $200
echo "Discount Rate: " . ($result['discount_rate'] * 100) . "%"; // 10%
echo "Final Price: $" . $result['final_price'];     // $180
</code></pre>
<h4><strong>Understanding the Flow:</strong></h4>
<pre><code class="language-mermaid">graph LR
    A[price: 100&lt;br/&gt;quantity: 2&lt;br/&gt;tier: gold] --&gt; B[order_total&lt;br/&gt;100 × 2 = 200]
    A --&gt; C[discount_rate&lt;br/&gt;gold → 0.1]
    B --&gt; D[final_price&lt;br/&gt;200 × 0.9 = 180]
    C --&gt; D
</code></pre>
<h4><strong>Validation and Testing:</strong></h4>
<pre><code class="language-php">// Validate configuration
$validation = $ruleFlow-&gt;validateConfig($discountConfig);
if (!$validation['valid']) {
    foreach ($validation['errors'] as $error) {
        echo "Error: $error\n";
    }
}

// Test with different inputs
$testCases = [
    ['price' =&gt; 50, 'quantity' =&gt; 1, 'customer_tier' =&gt; 'silver'],
    ['price' =&gt; 200, 'quantity' =&gt; 3, 'customer_tier' =&gt; 'bronze'],
    ['price' =&gt; 75, 'quantity' =&gt; 4, 'customer_tier' =&gt; 'gold']
];

foreach ($testCases as $testCase) {
    $result = $ruleFlow-&gt;evaluate($discountConfig, $testCase);
    echo "Input: " . json_encode($testCase) . "\n";
    echo "Result: Final price = $" . $result['final_price'] . "\n\n";
}
</code></pre>
<h4><strong>Key Concepts Learned:</strong></h4>
<ul>
<li><strong>Configuration Structure</strong>: How to define formulas</li>
<li><strong>Input Dependencies</strong>: How formulas reference each other</li>
<li><strong>Switch Logic</strong>: Conditional value assignment</li>
<li><strong>Validation</strong>: Ensuring configuration correctness</li>
<li><strong>Testing</strong>: Verifying results with sample data</li>
</ul>
