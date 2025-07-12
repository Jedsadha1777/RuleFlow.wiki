# RuleFlow Guide
## Part 2: Basic Rule Types

### 2.1 Expression Formulas

Expression formulas are used for mathematical calculations and data manipulation.

#### **Basic Syntax:**
```json
{
  "id": "formula_name",
  "formula": "mathematical_expression",
  "inputs": ["required_variables"]
}
```

#### **Mathematical Operations:**

| Operator | Description | Example |
|----------|-------------|---------|
| `+` | Addition | `price + tax` |
| `-` | Subtraction | `revenue - cost` |
| `*` | Multiplication | `price * quantity` |
| `/` | Division | `total / count` |
| `**` | Power | `radius ** 2` |
| `%` | Modulo | `amount % 100` |
| `()` | Grouping | `(a + b) * c` |

#### **Variable References ($notation):**
```json
{
  "formulas": [
    {
      "id": "subtotal",
      "formula": "price * quantity",
      "inputs": ["price", "quantity"],
      "as": "$subtotal"
    },
    {
      "id": "total_with_tax",
      "formula": "$subtotal * (1 + tax_rate)",
      "inputs": ["$subtotal", "tax_rate"]
    }
  ]
}
```

#### **Built-in Functions:**

| Function | Description | Example |
|----------|-------------|---------|
| `max(a, b)` | Maximum value | `max(salary, minimum_wage)` |
| `min(a, b)` | Minimum value | `min(score, 100)` |
| `abs(x)` | Absolute value | `abs(profit_loss)` |
| `round(x, digits)` | Round number | `round(price, 2)` |
| `ceil(x)` | Round up | `ceil(days_needed)` |
| `floor(x)` | Round down | `floor(discount_rate * 100)` |
| `sqrt(x)` | Square root | `sqrt(area)` |
| `percentage(part, whole)` | Percentage | `percentage(correct, total)` |

#### **Examples:**

**BMI Calculator:**
```json
{
  "formulas": [
    {
      "id": "height_meters",
      "formula": "height_cm / 100",
      "inputs": ["height_cm"]
    },
    {
      "id": "bmi",
      "formula": "weight / (height_meters ** 2)",
      "inputs": ["weight", "height_meters"]
    },
    {
      "id": "bmi_rounded",
      "formula": "round(bmi, 1)",
      "inputs": ["bmi"]
    }
  ]
}
```

**Loan Payment Calculator:**
```json
{
  "formulas": [
    {
      "id": "monthly_rate",
      "formula": "annual_rate / 12 / 100",
      "inputs": ["annual_rate"],
      "as": "$rate"
    },
    {
      "id": "payment_factor",
      "formula": "$rate * ((1 + $rate) ** months) / (((1 + $rate) ** months) - 1)",
      "inputs": ["$rate", "months"]
    },
    {
      "id": "monthly_payment",
      "formula": "principal * payment_factor",
      "inputs": ["principal", "payment_factor"]
    }
  ]
}
```

### 2.2 Switch/Case Logic

Switch logic is used for conditional value selection, similar to if-else or switch statements.

#### **Basic Syntax:**
```json
{
  "id": "result_name",
  "switch": "variable_to_check",
  "when": [
    {"if": {"op": "operator", "value": "comparison_value"}, "result": "output_value"}
  ],
  "default": "default_value"
}
```

#### **Comparison Operators:**

| Operator | Description | Example |
|----------|-------------|---------|
| `==` | Equal | `{"op": "==", "value": "VIP"}` |
| `!=` | Not equal | `{"op": "!=", "value": 0}` |
| `>` | Greater than | `{"op": ">", "value": 1000}` |
| `>=` | Greater or equal | `{"op": ">=", "value": 18}` |
| `<` | Less than | `{"op": "<", "value": 100}` |
| `<=` | Less or equal | `{"op": "<=", "value": 65}` |
| `between` | Range check | `{"op": "between", "value": [18, 65]}` |
| `in` | Value in list | `{"op": "in", "value": ["A", "B", "C"]}` |
| `not_in` | Value not in list | `{"op": "not_in", "value": ["blocked", "suspended"]}` |

#### **Multiple Conditions:**
```json
{
  "id": "shipping_cost",
  "switch": "weight",
  "when": [
    {"if": {"op": "<=", "value": 1}, "result": 50},
    {"if": {"op": "<=", "value": 5}, "result": 100},
    {"if": {"op": "<=", "value": 10}, "result": 150}
  ],
  "default": 200
}
```

#### **Using set_vars for Multiple Outputs:**
```json
{
  "id": "credit_decision",
  "switch": "credit_score",
  "when": [
    {
      "if": {"op": ">=", "value": 750},
      "result": "approved",
      "set_vars": {
        "$interest_rate": 3.5,
        "$max_amount": 500000
      }
    },
    {
      "if": {"op": ">=", "value": 650},
      "result": "approved",
      "set_vars": {
        "$interest_rate": 5.0,
        "$max_amount": 300000
      }
    }
  ],
  "default": "rejected"
}
```

#### **Examples:**

**Student Grading System:**
```json
{
  "formulas": [
    {
      "id": "final_score",
      "formula": "homework * 0.3 + midterm * 0.3 + final * 0.4",
      "inputs": ["homework", "midterm", "final"]
    },
    {
      "id": "letter_grade",
      "switch": "final_score",
      "when": [
        {"if": {"op": ">=", "value": 90}, "result": "A"},
        {"if": {"op": ">=", "value": 80}, "result": "B"},
        {"if": {"op": ">=", "value": 70}, "result": "C"},
        {"if": {"op": ">=", "value": 60}, "result": "D"}
      ],
      "default": "F"
    }
  ]
}
```

**Insurance Premium Calculator:**
```json
{
  "formulas": [
    {
      "id": "base_premium",
      "switch": "vehicle_type",
      "when": [
        {"if": {"op": "==", "value": "motorcycle"}, "result": 5000},
        {"if": {"op": "==", "value": "car"}, "result": 12000},
        {"if": {"op": "==", "value": "truck"}, "result": 20000}
      ],
      "default": 15000
    },
    {
      "id": "age_multiplier",
      "switch": "driver_age",
      "when": [
        {"if": {"op": "between", "value": [18, 25]}, "result": 1.5},
        {"if": {"op": "between", "value": [26, 35]}, "result": 1.0},
        {"if": {"op": "between", "value": [36, 55]}, "result": 0.9},
        {"if": {"op": ">", "value": 55}, "result": 1.1}
      ],
      "default": 1.2
    },
    {
      "id": "final_premium",
      "formula": "base_premium * age_multiplier",
      "inputs": ["base_premium", "age_multiplier"]
    }
  ]
}
```

### 2.3 Accumulative Scoring

Accumulative scoring ใช้สำหรับการรวมคะแนนจากหลายๆ ปัจจัย เหมาะสำหรับระบบการประเมินที่ซับซ้อน

#### **Basic Syntax:**
```json
{
  "id": "total_score",
  "rules": [
    {
      "var": "variable_name",
      "ranges": [
        {"if": {"op": ">=", "value": 90}, "result": 25},
        {"if": {"op": ">=", "value": 80}, "result": 20}
      ]
    }
  ]
}
```

#### **Progressive Scoring Example:**
```json
{
  "formulas": [
    {
      "id": "employee_performance_score",
      "rules": [
        {
          "var": "sales_achievement",
          "ranges": [
            {"if": {"op": ">=", "value": 120}, "result": 30},
            {"if": {"op": ">=", "value": 100}, "result": 25},
            {"if": {"op": ">=", "value": 80}, "result": 15}
          ]
        },
        {
          "var": "customer_satisfaction",
          "ranges": [
            {"if": {"op": ">=", "value": 4.5}, "result": 25},
            {"if": {"op": ">=", "value": 4.0}, "result": 20},
            {"if": {"op": ">=", "value": 3.5}, "result": 10}
          ]
        },
        {
          "var": "team_collaboration",
          "ranges": [
            {"if": {"op": ">=", "value": 90}, "result": 20},
            {"if": {"op": ">=", "value": 80}, "result": 15},
            {"if": {"op": ">=", "value": 70}, "result": 10}
          ]
        },
        {
          "var": "innovation_projects",
          "if": {"op": ">", "value": 0},
          "result": 15
        }
      ]
    }
  ]
}
```

#### **Credit Scoring Example:**
```json
{
  "formulas": [
    {
      "id": "credit_score_total",
      "rules": [
        {
          "var": "payment_history",
          "ranges": [
            {"if": {"op": "==", "value": "excellent"}, "result": 35},
            {"if": {"op": "==", "value": "good"}, "result": 28},
            {"if": {"op": "==", "value": "fair"}, "result": 15}
          ]
        },
        {
          "var": "credit_utilization",
          "ranges": [
            {"if": {"op": "<=", "value": 10}, "result": 30},
            {"if": {"op": "<=", "value": 30}, "result": 25},
            {"if": {"op": "<=", "value": 50}, "result": 15}
          ]
        },
        {
          "var": "credit_history_years",
          "ranges": [
            {"if": {"op": ">=", "value": 10}, "result": 15},
            {"if": {"op": ">=", "value": 5}, "result": 12},
            {"if": {"op": ">=", "value": 2}, "result": 8}
          ]
        },
        {
          "var": "account_types",
          "ranges": [
            {"if": {"op": ">=", "value": 4}, "result": 10},
            {"if": {"op": ">=", "value": 2}, "result": 7}
          ]
        },
        {
          "var": "new_credit_inquiries",
          "ranges": [
            {"if": {"op": "==", "value": 0}, "result": 10},
            {"if": {"op": "<=", "value": 2}, "result": 5}
          ]
        }
      ]
    },
    {
      "id": "credit_rating",
      "switch": "credit_score_total",
      "when": [
        {"if": {"op": ">=", "value": 90}, "result": "Excellent"},
        {"if": {"op": ">=", "value": 80}, "result": "Very Good"},
        {"if": {"op": ">=", "value": 70}, "result": "Good"},
        {"if": {"op": ">=", "value": 60}, "result": "Fair"}
      ],
      "default": "Poor"
    }
  ]
}
```

### 2.4 Testing & Validation

#### **Configuration Validation:**
```php
// Validate configuration structure
$validation = $ruleFlow->validateConfig($config);

if (!$validation['valid']) {
    echo "Configuration errors:\n";
    foreach ($validation['errors'] as $error) {
        echo "- $error\n";
    }
}

if (!empty($validation['warnings'])) {
    echo "Warnings:\n";
    foreach ($validation['warnings'] as $warning) {
        echo "- $warning\n";
    }
}
```

#### **Input Validation:**
```php
// Validate individual field
$fieldValidation = $ruleFlow->validateField('age', 25, $config);
if (!$fieldValidation['valid']) {
    foreach ($fieldValidation['errors'] as $error) {
        echo "Field error: " . $error['message'] . "\n";
    }
}

// Validate partial inputs (useful for forms)
$partialInputs = ['name' => 'John', 'age' => 30];
$partialValidation = $ruleFlow->validatePartial($partialInputs, $config);

echo "Completion: " . round($partialValidation['overall_progress']) . "%\n";
echo "Missing fields: " . count($partialValidation['missing_required']) . "\n";
```

#### **Error Handling Patterns:**

**Graceful Error Handling:**
```php
try {
    $result = $ruleFlow->evaluate($config, $inputs);
    
    // Check for calculation errors
    if (isset($result['errors']) && !empty($result['errors'])) {
        foreach ($result['errors'] as $error) {
            echo "Calculation warning: $error\n";
        }
    }
    
    // Process results
    processResults($result);
    
} catch (RuleFlowException $e) {
    // Handle configuration or input errors
    logError("RuleFlow error: " . $e->getMessage());
    showUserFriendlyError("Unable to process your request. Please check your inputs.");
    
} catch (Exception $e) {
    // Handle unexpected errors
    logError("Unexpected error: " . $e->getMessage());
    showUserFriendlyError("System error. Please try again later.");
}
```

#### **Testing Strategies:**

**Unit Testing Example:**
```php
class RuleFlowTest extends PHPUnit\Framework\TestCase 
{
    private $ruleFlow;
    private $discountConfig;
    
    public function setUp(): void 
    {
        $this->ruleFlow = new RuleFlow();
        $this->discountConfig = [
            'formulas' => [
                [
                    'id' => 'discount_amount',
                    'formula' => 'order_total * discount_rate',
                    'inputs' => ['order_total', 'discount_rate']
                ]
            ]
        ];
    }
    
    public function testBasicDiscount(): void 
    {
        $inputs = ['order_total' => 100, 'discount_rate' => 0.1];
        $result = $this->ruleFlow->evaluate($this->discountConfig, $inputs);
        
        $this->assertEquals(10, $result['discount_amount']);
    }
    
    public function testZeroDiscount(): void 
    {
        $inputs = ['order_total' => 100, 'discount_rate' => 0];
        $result = $this->ruleFlow->evaluate($this->discountConfig, $inputs);
        
        $this->assertEquals(0, $result['discount_amount']);
    }
    
    public function testInvalidInput(): void 
    {
        $this->expectException(RuleFlowException::class);
        
        $inputs = ['order_total' => 'invalid']; // Missing discount_rate
        $this->ruleFlow->evaluate($this->discountConfig, $inputs);
    }
}
```

**Edge Case Testing:**
```php
$edgeCases = [
    // Zero values
    ['price' => 0, 'quantity' => 1, 'expected' => 0],
    
    // Large numbers
    ['price' => 999999, 'quantity' => 999, 'expected' => 999999 * 999],
    
    // Decimal precision
    ['price' => 10.99, 'quantity' => 3, 'expected' => 32.97],
    
    // Negative values (if allowed)
    ['price' => -50, 'quantity' => 2, 'expected' => -100]
];

foreach ($edgeCases as $testCase) {
    $inputs = [
        'price' => $testCase['price'], 
        'quantity' => $testCase['quantity']
    ];
    
    $result = $ruleFlow->evaluate($config, $inputs);
    assert($result['total'] == $testCase['expected']);
}
```
---

**Next:** [Part 3: Advanced Features →](part3-advanced-features)

