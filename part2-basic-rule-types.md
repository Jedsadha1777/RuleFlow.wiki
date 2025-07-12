# Part 2: Basic Rule Types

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

#### **Variable References ($notation):**

Store intermediate calculations for reuse:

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

**Calculation Flow:**
```mermaid
graph LR
    A[price: 100] --> C[subtotal: 200]
    B[quantity: 2] --> C
    C --> D[total_with_tax: 220]
    E[tax_rate: 0.1] --> D
    
    style C fill:#e1f5fe
    style D fill:#c8e6c9
```

#### **Real-World Examples:**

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
      "id": "monthly_payment",
      "formula": "principal * ($rate * ((1 + $rate) ** months)) / (((1 + $rate) ** months) - 1)",
      "inputs": ["principal", "$rate", "months"]
    }
  ]
}
```

### 2.2 Switch/Case Logic

Switch logic is used for conditional value selection, similar to if-else statements.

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
| `not_in` | Value not in list | `{"op": "not_in", "value": ["blocked"]}` |

#### **Decision Flow Example:**

**Shipping Cost Calculator:**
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

**Logic Flow:**
```mermaid
graph TD
    A[Package Weight] --> B{Weight ≤ 1kg?}
    B -->|Yes| C[50 THB]
    B -->|No| D{Weight ≤ 5kg?}
    D -->|Yes| E[100 THB]
    D -->|No| F{Weight ≤ 10kg?}
    F -->|Yes| G[150 THB]
    F -->|No| H[200 THB]
```

#### **Using set_vars for Multiple Outputs:**

Set multiple variables based on a single condition:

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

#### **Student Grading System:**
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

**Grading Scale:**

| Score Range | Letter Grade | Description |
|-------------|--------------|-------------|
| 90-100 | A | Excellent |
| 80-89 | B | Good |
| 70-79 | C | Satisfactory |
| 60-69 | D | Needs Improvement |
| 0-59 | F | Fail |

### 2.3 Accumulative Scoring

Accumulative scoring combines points from multiple factors to calculate a total score.

#### **Basic Syntax:**
```json
{
  "id": "total_score",
  "rules": [
    {
      "var": "variable_name",
      "ranges": [
        {"if": {"op": ">=", "value": 90}, "result": 25}
      ]
    }
  ]
}
```

#### **Employee Performance Example:**

```json
{
  "formulas": [
    {
      "id": "performance_score",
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

**Scoring Breakdown:**

| Category | Weight | Excellent | Good | Satisfactory |
|----------|--------|-----------|------|--------------|
| **Sales Achievement** | 30pts | ≥120%: 30pts | ≥100%: 25pts | ≥80%: 15pts |
| **Customer Satisfaction** | 25pts | ≥4.5: 25pts | ≥4.0: 20pts | ≥3.5: 10pts |
| **Team Collaboration** | 20pts | ≥90: 20pts | ≥80: 15pts | ≥70: 10pts |
| **Innovation** | 15pts | >0: 15pts | 0: 0pts | |
| **Total** | 90pts | Outstanding | Good | Needs Improvement |

**Scoring Logic Flow:**
```mermaid
graph TD
    A[Employee Evaluation] --> B[Sales Achievement]
    A --> C[Customer Satisfaction]
    A --> D[Team Collaboration]
    A --> E[Innovation Projects]
    
    B --> F[Score Calculation]
    C --> F
    D --> F
    E --> F
    
    F --> G{Total Score}
    G -->|≥80 points| H[Outstanding]
    G -->|60-79 points| I[Good]
    G -->|40-59 points| J[Satisfactory]
    G -->|<40 points| K[Needs Improvement]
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
        }
      ]
    },
    {
      "id": "credit_rating",
      "switch": "credit_score_total",
      "when": [
        {"if": {"op": ">=", "value": 80}, "result": "Excellent"},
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

Always validate your configuration before use:

```php
// Validate configuration structure
$validation = $ruleFlow->validateConfig($config);

if (!$validation['valid']) {
    echo "Configuration errors:\n";
    foreach ($validation['errors'] as $error) {
        echo "- $error\n";
    }
}
```

#### **Input Validation:**

Check individual fields and partial data:

```php
// Validate individual field
$fieldValidation = $ruleFlow->validateField('age', 25, $config);

// Validate partial inputs (useful for progressive forms)
$partialInputs = ['name' => 'John', 'age' => 30];
$partialValidation = $ruleFlow->validatePartial($partialInputs, $config);

echo "Completion: " . round($partialValidation['overall_progress']) . "%\n";
```

#### **Error Handling Best Practices:**

```php
try {
    $result = $ruleFlow->evaluate($config, $inputs);
    
    // Process results
    processResults($result);
    
} catch (RuleFlowException $e) {
    // Handle configuration or input errors
    logError("RuleFlow error: " . $e->getMessage());
    showUserFriendlyError("Please check your inputs and try again.");
    
} catch (Exception $e) {
    // Handle unexpected errors
    logError("Unexpected error: " . $e->getMessage());
    showUserFriendlyError("System error. Please try again later.");
}
```

#### **Testing Strategies:**

**Edge Cases to Test:**

| Test Case | Input | Expected Behavior |
|-----------|-------|------------------|
| **Zero Values** | `price: 0, quantity: 1` | Should handle gracefully |
| **Large Numbers** | `price: 999999` | Should not overflow |
| **Negative Values** | `discount: -10` | Should validate appropriately |
| **Missing Data** | `price: null` | Should provide clear error |
| **Invalid Types** | `price: "invalid"` | Should reject with error message |

**Unit Testing Example:**
```php
class BasicRuleTest extends PHPUnit\Framework\TestCase 
{
    private $ruleFlow;
    
    public function setUp(): void 
    {
        $this->ruleFlow = new RuleFlow();
    }
    
    public function testBasicCalculation(): void 
    {
        $config = [
            'formulas' => [
                [
                    'id' => 'total',
                    'formula' => 'price * quantity',
                    'inputs' => ['price', 'quantity']
                ]
            ]
        ];
        
        $inputs = ['price' => 100, 'quantity' => 2];
        $result = $this->ruleFlow->evaluate($config, $inputs);
        
        $this->assertEquals(200, $result['total']);
    }
    
    public function testGradingSystem(): void 
    {
        $config = [
            'formulas' => [
                [
                    'id' => 'grade',
                    'switch' => 'score',
                    'when' => [
                        {'if' => ['op' => '>=', 'value' => 90], 'result' => 'A'},
                        {'if' => ['op' => '>=', 'value' => 80], 'result' => 'B'}
                    ],
                    'default' => 'F'
                ]
            ]
        ];
        
        // Test excellent score
        $result1 = $this->ruleFlow->evaluate($config, ['score' => 95]);
        $this->assertEquals('A', $result1['grade']);
        
        // Test good score
        $result2 = $this->ruleFlow->evaluate($config, ['score' => 85]);
        $this->assertEquals('B', $result2['grade']);
        
        // Test failing score
        $result3 = $this->ruleFlow->evaluate($config, ['score' => 70]);
        $this->assertEquals('F', $result3['grade']);
    }
}
```

**Key Testing Points:**
- **Configuration Validity**: Ensure JSON structure is correct
- **Input Validation**: Test with various data types and edge cases
- **Business Logic**: Verify calculations match requirements
- **Error Handling**: Confirm graceful failure for invalid inputs
- **Performance**: Test with realistic data volumes

---

**Next:** [Part 3: Advanced Features →](part3-advanced-features.md)