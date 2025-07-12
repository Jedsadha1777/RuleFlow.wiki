# RuleFlow Complete Guide
## Part 1: Introduction & Overview

### 1.1 What is RuleFlow?

RuleFlow is a Business Logic Engine for PHP that allows developers to write business rules using JSON configuration instead of complex hard-coded logic.

**Core Principles:**
- Convert business logic into JSON configuration
- Process with secure Expression Engine (no eval() usage)
- Generate optimized PHP functions for production

### 1.2 Core Features Overview

| Feature | Description | Use Case |
|---------|-------------|----------|
| **Expression Formulas** | Mathematical calculations | Price calculations, scoring |
| **Switch/Case Logic** | Conditional branching | Category classification, approval workflows |
| **Nested Logic (AND/OR)** | Complex conditional logic | Loan approval, risk assessment |
| **Multi-dimensional Scoring** | Matrix-based evaluation | Performance reviews, credit scoring |
| **Accumulative Scoring** | Progressive rule evaluation | Point systems, rating calculations |
| **Custom Functions** | Domain-specific extensions | Business-specific calculations |
| **Template System** | Pre-built configurations | Rapid development, best practices |
| **Code Generation** | Convert rules to PHP functions | Performance optimization |

### 1.3 Business Problems it Solves

#### **Traditional Approach Problems:**
```php
// Hard-coded business logic
if ($customer->type === 'premium' && $order->amount > 1000) {
    if ($customer->loyaltyPoints > 500 || $customer->yearsMember > 2) {
        $discount = 0.15;
    } else {
        $discount = 0.10;
    }
} else {
    $discount = 0.05;
}
```

**Issues:**
- Business logic scattered throughout code
- Hard to modify without developer intervention
- Difficult to test business rules independently
- No audit trail for rule changes

#### **RuleFlow Approach:**
```json
{
  "formulas": [
    {
      "id": "customer_discount",
      "switch": "trigger", 
      "when": [
        {
          "if": {
            "and": [
              {"op": "==", "var": "customer_type", "value": "premium"},
              {"op": ">", "var": "order_amount", "value": 1000}
            ]
          },
          "result": {
            "switch": "loyalty_check",
            "when": [
              {
                "if": {
                  "or": [
                    {"op": ">", "var": "loyalty_points", "value": 500},
                    {"op": ">", "var": "years_member", "value": 2}
                  ]
                },
                "result": 0.15
              }
            ],
            "default": 0.10
          }
        }
      ],
      "default": 0.05
    }
  ]
}
```

**Benefits:**
- ✅ Business rules separated from application code
- ✅ Non-programmers can modify rules
- ✅ Easy testing and validation
- ✅ Complete audit trail
- ✅ Version control for business logic

### 1.4 When to Use RuleFlow

```mermaid
graph TD
    A[Business Logic Needed] --> B{Is it complex?}
    B -->|Simple| C[Regular PHP Code]
    B -->|Complex| D{Changes frequently?}
    D -->|No| C
    D -->|Yes| E{Multiple conditions?}
    E -->|No| C
    E -->|Yes| F[🎯 Use RuleFlow]
    
    G[Non-programmers need control?] --> F
    H[Need audit trail?] --> F
    I[Multiple environments?] --> F
```

#### **Ideal Use Cases:**

| Scenario | Traditional Code | RuleFlow |
|----------|------------------|----------|
| **Pricing Rules** | Hard-coded if-else | Dynamic configuration |
| **Approval Workflows** | Complex nested conditions | Clear JSON rules |
| **Scoring Systems** | Manual calculations | Automated scoring rules |
| **Feature Flags** | Code deployments | Configuration changes |
| **A/B Testing** | Code branches | Rule variations |

#### **When NOT to Use:**
- Simple calculations (single formula)
- Logic that never changes
- Performance-critical tight loops
- Real-time systems requiring microsecond response

### 1.5 Installation & Setup

#### **Requirements:**
- PHP 7.4 or higher
- JSON extension (built-in)
- No external dependencies

#### **Basic Setup:**
```php
<?php
require_once 'src/RuleFlow.php';

// Initialize RuleFlow
$ruleFlow = new RuleFlow();

// Verify installation
$systemInfo = $ruleFlow->getSystemInfo();
echo "RuleFlow version: " . $systemInfo['version'];
```

#### **Directory Structure:**
```
your-project/
├── src/
│   ├── RuleFlow.php              # Main class
│   ├── FormulaProcessor.php      # Core engine
│   ├── ExpressionEvaluator.php   # Safe expression parser
│   └── Functions/                # Custom functions (auto-loaded)
│       └── YourCustomFunctions.php
├── examples/                     # Sample configurations
└── tests/                       # Test suites
```

### 1.6 Your First Rule Configuration

#### **Example: Simple Discount Calculator**

**Step 1: Create Configuration**
```php
$discountConfig = [
    'formulas' => [
        [
            'id' => 'order_total',
            'formula' => 'price * quantity',
            'inputs' => ['price', 'quantity']
        ],
        [
            'id' => 'discount_rate',
            'switch' => 'customer_tier',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'gold'], 'result' => 0.1],
                ['if' => ['op' => '==', 'value' => 'silver'], 'result' => 0.05]
            ],
            'default' => 0
        ],
        [
            'id' => 'final_price',
            'formula' => 'order_total * (1 - discount_rate)',
            'inputs' => ['order_total', 'discount_rate']
        ]
    ]
];
```

**Step 2: Prepare Input Data**
```php
$orderData = [
    'price' => 100,
    'quantity' => 2,
    'customer_tier' => 'gold'
];
```

**Step 3: Execute Rules**
```php
$result = $ruleFlow->evaluate($discountConfig, $orderData);

echo "Order Total: $" . $result['order_total'];     // $200
echo "Discount Rate: " . ($result['discount_rate'] * 100) . "%"; // 10%
echo "Final Price: $" . $result['final_price'];     // $180
```

#### **Understanding the Flow:**

```mermaid
graph LR
    A[price: 100<br/>quantity: 2<br/>tier: gold] --> B[order_total<br/>100 × 2 = 200]
    A --> C[discount_rate<br/>gold → 0.1]
    B --> D[final_price<br/>200 × 0.9 = 180]
    C --> D
```

#### **Validation and Testing:**
```php
// Validate configuration
$validation = $ruleFlow->validateConfig($discountConfig);
if (!$validation['valid']) {
    foreach ($validation['errors'] as $error) {
        echo "Error: $error\n";
    }
}

// Test with different inputs
$testCases = [
    ['price' => 50, 'quantity' => 1, 'customer_tier' => 'silver'],
    ['price' => 200, 'quantity' => 3, 'customer_tier' => 'bronze'],
    ['price' => 75, 'quantity' => 4, 'customer_tier' => 'gold']
];

foreach ($testCases as $testCase) {
    $result = $ruleFlow->evaluate($discountConfig, $testCase);
    echo "Input: " . json_encode($testCase) . "\n";
    echo "Result: Final price = $" . $result['final_price'] . "\n\n";
}
```

#### **Key Concepts Learned:**
- **Configuration Structure**: How to define formulas
- **Input Dependencies**: How formulas reference each other
- **Switch Logic**: Conditional value assignment
- **Validation**: Ensuring configuration correctness
- **Testing**: Verifying results with sample data

---

**Next:** [Part 2: Basic Rule Types →](part2-basic-rule-types.md)