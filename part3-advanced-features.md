# Part 3: Advanced Features

### 3.1 Nested Logic (AND/OR)

Nested logic allows you to create complex conditions by combining AND and OR operators with unlimited nesting depth.

#### **Basic Syntax:**
```json
{
  "if": {
    "and": [
      {"op": ">=", "var": "age", "value": 25},
      {
        "or": [
          {"op": ">", "var": "income", "value": 50000},
          {"op": "==", "var": "has_guarantor", "value": true}
        ]
      }
    ]
  },
  "result": "approved"
}
```

#### **Logic Operators:**

| Operator | Description | Example |
|----------|-------------|---------|
| `and` | All conditions must be true | `{"and": [condition1, condition2]}` |
| `or` | Any condition can be true | `{"or": [condition1, condition2]}` |

#### **Bank Loan Approval Example:**
```json
{
  "formulas": [
    {
      "id": "debt_to_income_ratio",
      "formula": "monthly_debt / monthly_income",
      "inputs": ["monthly_debt", "monthly_income"],
      "as": "$dti_ratio"
    },
    {
      "id": "loan_decision",
      "switch": "application_type",
      "when": [
        {
          "if": {
            "and": [
              {"op": ">=", "var": "age", "value": 21},
              {"op": "<=", "var": "age", "value": 65},
              {
                "or": [
                  {
                    "and": [
                      {"op": ">=", "var": "monthly_income", "value": 50000},
                      {"op": "<=", "var": "$dti_ratio", "value": 0.4}
                    ]
                  },
                  {
                    "and": [
                      {"op": ">=", "var": "credit_score", "value": 650},
                      {"op": "==", "var": "has_collateral", "value": true},
                      {"op": "<=", "var": "$dti_ratio", "value": 0.5}
                    ]
                  }
                ]
              },
              {"op": "!=", "var": "status", "value": "blacklist"}
            ]
          },
          "result": "approved"
        }
      ],
      "default": "rejected"
    }
  ]
}
```

#### **Insurance Risk Assessment:**

This example demonstrates complex OR logic with multiple risk factors:

```json
{
  "formulas": [
    {
      "id": "risk_category",
      "switch": "policy_type",
      "when": [
        {
          "if": {
            "or": [
              {
                "and": [
                  {"op": ">", "var": "age", "value": 65},
                  {"op": "==", "var": "smoker", "value": true}
                ]
              },
              {
                "and": [
                  {"op": "<", "var": "age", "value": 25},
                  {"op": "==", "var": "extreme_sports", "value": true}
                ]
              },
              {"op": ">", "var": "previous_claims", "value": 3}
            ]
          },
          "result": "high_risk"
        },
        {
          "if": {
            "and": [
              {"op": "between", "var": "age", "value": [25, 65]},
              {"op": "==", "var": "smoker", "value": false},
              {"op": "<=", "var": "previous_claims", "value": 1}
            ]
          },
          "result": "low_risk"
        }
      ],
      "default": "medium_risk"
    }
  ]
}
```

**Business Logic Explanation:**
- **High Risk**: Any of these conditions trigger high risk classification
- **Low Risk**: All conditions must be met for low risk
- **Medium Risk**: Default case for everything else

**Risk Assessment Logic Flow:**
```mermaid
graph TD
    A[Insurance Application] --> B{High Risk Conditions?}
    B -->|Age > 65 AND Smoker| C[HIGH RISK]
    B -->|Age < 25 AND Extreme Sports| C
    B -->|Previous Claims > 3| C
    B -->|No| D{Low Risk Conditions?}
    D -->|Age 25-65 AND Non-smoker AND Claims ≤ 1| E[LOW RISK]
    D -->|No| F[MEDIUM RISK]
    
    C --> G[Premium: +50%]
    E --> H[Premium: -10%]
    F --> I[Premium: Standard]
```

**Risk Categories Explained:**

| Risk Level | Conditions | Premium Impact | Reasoning |
|------------|------------|----------------|-----------|
| **High Risk** | • Age > 65 + Smoker<br/>• Age < 25 + Extreme Sports<br/>• Claims > 3 | +50% premium | Statistical high claim probability |
| **Low Risk** | • Age 25-65<br/>• Non-smoker<br/>• Claims ≤ 1 | -10% premium | Optimal demographic profile |
| **Medium Risk** | All other cases | Standard premium | Average risk profile |

#### **Performance Considerations:**

**Best Practices for Nested Logic:**
- Place most selective conditions first (short-circuit evaluation)
- Limit nesting depth to 5-6 levels for readability
- Use meaningful variable names
- Test with edge cases

**Performance Comparison:**
```php
// Instead of multiple separate formulas
$slowConfig = [
    'formulas' => [
        ['id' => 'age_check', 'switch' => 'age', 'when' => [...]],
        ['id' => 'income_check', 'switch' => 'income', 'when' => [...]],
        ['id' => 'final_decision', 'formula' => 'age_check && income_check']
    ]
];

// Use single nested logic (faster)
$fastConfig = [
    'formulas' => [
        [
            'id' => 'decision',
            'switch' => 'trigger',
            'when' => [
                {
                    'if' => [
                        'and' => [
                            ['op' => '>=', 'var' => 'age', 'value' => 25],
                            ['op' => '>=', 'var' => 'income', 'value' => 50000]
                        ]
                    ],
                    'result' => 'approved'
                }
            ]
        ]
    ]
];
```

### 3.2 Multi-dimensional Scoring

Multi-dimensional scoring is used for evaluations that consider multiple factors simultaneously, like matrix tables or decision trees.

#### **Basic Syntax:**
```json
{
  "id": "matrix_score",
  "scoring": {
    "ifs": {
      "vars": ["dimension1", "dimension2"],
      "tree": [
        {
          "if": {"op": ">=", "value": threshold1},
          "ranges": [
            {
              "if": {"op": ">=", "value": threshold2},
              "score": final_score,
              "additional_property": "value"
            }
          ]
        }
      ]
    }
  }
}
```

#### **Employee Bonus Matrix (Performance vs Tenure):**
```json
{
  "formulas": [
    {
      "id": "bonus_percentage",
      "scoring": {
        "ifs": {
          "vars": ["performance_rating", "years_tenure"],
          "tree": [
            {
              "if": {"op": ">=", "value": 90},
              "ranges": [
                {"if": {"op": ">=", "value": 5}, "score": 20, "level": "Top Performer"},
                {"if": {"op": ">=", "value": 2}, "score": 15, "level": "High Achiever"},
                {"if": {"op": ">=", "value": 1}, "score": 12, "level": "Rising Star"}
              ]
            },
            {
              "if": {"op": "between", "value": [75, 89]},
              "ranges": [
                {"if": {"op": ">=", "value": 5}, "score": 12, "level": "Solid Contributor"},
                {"if": {"op": ">=", "value": 2}, "score": 8, "level": "Good Employee"},
                {"if": {"op": ">=", "value": 1}, "score": 6, "level": "Developing"}
              ]
            },
            {
              "if": {"op": "between", "value": [60, 74]},
              "ranges": [
                {"if": {"op": ">=", "value": 5}, "score": 6, "level": "Experienced"},
                {"if": {"op": ">=", "value": 2}, "score": 4, "level": "Standard"},
                {"if": {"op": ">=", "value": 1}, "score": 2, "level": "Basic"}
              ]
            }
          ]
        }
      }
    }
  ]
}
```

#### **Credit Card Limit Matrix (Credit Score vs Income):**
```json
{
  "formulas": [
    {
      "id": "credit_limit",
      "scoring": {
        "ifs": {
          "vars": ["credit_score", "monthly_income"],
          "tree": [
            {
              "if": {"op": ">=", "value": 750},
              "ranges": [
                {"if": {"op": ">=", "value": 8000}, "score": 25000, "tier": "Platinum"},
                {"if": {"op": ">=", "value": 5000}, "score": 15000, "tier": "Gold"},
                {"if": {"op": ">=", "value": 3000}, "score": 10000, "tier": "Silver"}
              ]
            },
            {
              "if": {"op": "between", "value": [650, 749]},
              "ranges": [
                {"if": {"op": ">=", "value": 6000}, "score": 12000, "tier": "Gold"},
                {"if": {"op": ">=", "value": 4000}, "score": 8000, "tier": "Silver"},
                {"if": {"op": ">=", "value": 2000}, "score": 5000, "tier": "Bronze"}
              ]
            },
            {
              "if": {"op": "between", "value": [600, 649]},
              "ranges": [
                {"if": {"op": ">=", "value": 5000}, "score": 6000, "tier": "Silver"},
                {"if": {"op": ">=", "value": 3000}, "score": 3000, "tier": "Bronze"}
              ]
            }
          ]
        }
      }
    }
  ]
}
```

#### **Matrix Visualization:**

**Employee Bonus Matrix:**
| Performance | 1 Year | 2-4 Years | 5+ Years |
|-------------|--------|-----------|----------|
| **90-100** | 12% (Rising Star) | 15% (High Achiever) | 20% (Top Performer) |
| **75-89** | 6% (Developing) | 8% (Good Employee) | 12% (Solid Contributor) |
| **60-74** | 2% (Basic) | 4% (Standard) | 6% (Experienced) |

### 3.3 Custom Functions System

RuleFlow has an auto-discovery mechanism that can automatically load custom functions.

#### **Creating Function Providers:**

**Step 1: Create Function Provider**
```php
<?php
// src/Functions/BusinessFunctions.php

class BusinessFunctions implements RuleFlowFunctionProvider
{
    public static function getFunctions(): array
    {
        return [
            'shipping_cost' => [self::class, 'calculateShippingCost'],
            'tax_amount' => [self::class, 'calculateTax'],
            'loyalty_points' => [self::class, 'calculateLoyaltyPoints']
        ];
    }
    
    public static function getInfo(): array
    {
        return [
            'name' => 'Business Functions',
            'version' => '1.0.0',
            'description' => 'Common business calculation functions'
        ];
    }
    
    public static function calculateShippingCost($weight, $distance, $service_type = 'standard')
    {
        $baseCost = $weight * 2.5;
        $distanceCost = $distance * 0.1;
        
        $multiplier = match($service_type) {
            'express' => 2.0,
            'overnight' => 3.0,
            default => 1.0
        };
        
        return ($baseCost + $distanceCost) * $multiplier;
    }
    
    public static function calculateTax($amount, $rate, $tax_type = 'vat')
    {
        return match($tax_type) {
            'vat' => $amount * ($rate / 100),
            'sales' => $amount * ($rate / 100),
            'luxury' => $amount > 100000 ? $amount * 0.1 : 0,
            default => 0
        };
    }
    
    public static function calculateLoyaltyPoints($purchase_amount, $tier = 'bronze')
    {
        $basePoints = floor($purchase_amount / 100);
        
        return match($tier) {
            'platinum' => $basePoints * 3,
            'gold' => $basePoints * 2,
            'silver' => (int)($basePoints * 1.5),
            default => $basePoints
        };
    }
}
```

#### **Using Custom Functions:**
```json
{
  "formulas": [
    {
      "id": "order_shipping",
      "formula": "shipping_cost(package_weight, delivery_distance, 'express')",
      "inputs": ["package_weight", "delivery_distance"]
    },
    {
      "id": "order_tax",
      "formula": "tax_amount(subtotal, 7, 'vat')",
      "inputs": ["subtotal"]
    },
    {
      "id": "earned_points",
      "formula": "loyalty_points(order_total, customer_tier)",
      "inputs": ["order_total", "customer_tier"]
    },
    {
      "id": "final_total",
      "formula": "subtotal + order_shipping + order_tax",
      "inputs": ["subtotal", "order_shipping", "order_tax"]
    }
  ]
}
```

#### **Domain-Specific Functions Examples:**

**Financial Functions:**
```php
class FinancialFunctions implements RuleFlowFunctionProvider
{
    public static function getFunctions(): array
    {
        return [
            'compound_interest' => [self::class, 'compoundInterest'],
            'loan_payment' => [self::class, 'loanPayment'],
            'future_value' => [self::class, 'futureValue']
        ];
    }
    
    public static function compoundInterest($principal, $rate, $time, $compounds_per_year = 12)
    {
        return $principal * pow((1 + $rate / $compounds_per_year), $compounds_per_year * $time);
    }
    
    public static function loanPayment($principal, $annual_rate, $years)
    {
        $monthly_rate = $annual_rate / 12;
        $num_payments = $years * 12;
        
        if ($monthly_rate == 0) return $principal / $num_payments;
        
        return $principal * ($monthly_rate * pow(1 + $monthly_rate, $num_payments)) 
               / (pow(1 + $monthly_rate, $num_payments) - 1);
    }
}
```

**Date/Time Functions:**
```php
class DateTimeFunctions implements RuleFlowFunctionProvider
{
    public static function getFunctions(): array
    {
        return [
            'days_between' => [self::class, 'daysBetween'],
            'business_days' => [self::class, 'businessDays'],
            'age_years' => [self::class, 'ageInYears']
        ];
    }
    
    public static function daysBetween($date1, $date2)
    {
        $d1 = new DateTime($date1);
        $d2 = new DateTime($date2);
        return abs($d2->diff($d1)->days);
    }
    
    public static function businessDays($start_date, $end_date)
    {
        $start = new DateTime($start_date);
        $end = new DateTime($end_date);
        $businessDays = 0;
        
        while ($start <= $end) {
            if ($start->format('N') < 6) { // Monday = 1, Sunday = 7
                $businessDays++;
            }
            $start->add(new DateInterval('P1D'));
        }
        
        return $businessDays;
    }
    
    public static function ageInYears($birth_date, $reference_date = null)
    {
        $birth = new DateTime($birth_date);
        $reference = $reference_date ? new DateTime($reference_date) : new DateTime();
        return $reference->diff($birth)->y;
    }
}
```

### 3.4 $ Notation & Variable Management

$ notation allows you to store and use values between calculations.

#### **Variable Storage:**
```json
{
  "formulas": [
    {
      "id": "gross_salary",
      "formula": "base_salary + overtime_pay + bonus",
      "inputs": ["base_salary", "overtime_pay", "bonus"],
      "as": "$gross"
    },
    {
      "id": "tax_deduction",
      "formula": "$gross * tax_rate",
      "inputs": ["$gross", "tax_rate"],
      "as": "$tax"
    },
    {
      "id": "net_salary",
      "formula": "$gross - $tax - insurance_premium",
      "inputs": ["$gross", "$tax", "insurance_premium"]
    }
  ]
}
```

#### **Complex Variable References:**
```json
{
  "formulas": [
    {
      "id": "customer_segment",
      "switch": "annual_spending",
      "when": [
        {"if": {"op": ">=", "value": 100000}, "result": "platinum"},
        {"if": {"op": ">=", "value": 50000}, "result": "gold"},
        {"if": {"op": ">=", "value": 20000}, "result": "silver"}
      ],
      "default": "bronze",
      "as": "$segment"
    },
    {
      "id": "discount_rate",
      "switch": "$segment",
      "when": [
        {"if": {"op": "==", "value": "platinum"}, "result": 0.15},
        {"if": {"op": "==", "value": "gold"}, "result": 0.10},
        {"if": {"op": "==", "value": "silver"}, "result": 0.05}
      ],
      "default": 0,
      "as": "$discount"
    },
    {
      "id": "loyalty_multiplier",
      "switch": "$segment",
      "when": [
        {"if": {"op": "==", "value": "platinum"}, "result": 3},
        {"if": {"op": "==", "value": "gold"}, "result": 2},
        {"if": {"op": "==", "value": "silver"}, "result": 1.5}
      ],
      "default": 1,
      "as": "$multiplier"
    },
    {
      "id": "final_price",
      "formula": "order_total * (1 - $discount)",
      "inputs": ["order_total", "$discount"]
    },
    {
      "id": "points_earned",
      "formula": "floor(order_total / 100) * $multiplier",
      "inputs": ["order_total", "$multiplier"]
    }
  ]
}
```

#### **Scope and Conflicts:**

**Variable Naming Best Practices:**
```json
{
  "formulas": [
    // Good: Descriptive variable names
    {"id": "monthly_payment", "formula": "...", "as": "$monthly_pmt"},
    {"id": "total_interest", "formula": "...", "as": "$total_int"},
    
    // Avoid: Generic names that might conflict
    {"id": "calculation", "formula": "...", "as": "$result"},
    {"id": "temp_value", "formula": "...", "as": "$temp"}
  ]
}
```

#### **Variable Dependencies Visualization:**

The $ notation creates a dependency chain that RuleFlow automatically resolves:

```mermaid
graph LR
    A[Input: base_salary] --> D[$gross]
    B[Input: overtime_pay] --> D
    C[Input: bonus] --> D
    
    D --> E[$tax]
    F[Input: tax_rate] --> E
    
    D --> G[Output: net_salary]
    E --> G
    H[Input: insurance] --> G
    
    style D fill:#e1f5fe
    style E fill:#e1f5fe
    style G fill:#c8e6c9
```

**Execution Order:** RuleFlow automatically determines the correct execution sequence based on dependencies.

#### **Variable Scoping Rules:**

| Scope | Description | Example | Best Practice |
|-------|-------------|---------|---------------|
| **Formula Scope** | Variables available within single formula | `base_salary + overtime` | Use input variables directly |
| **Configuration Scope** | $ variables shared across formulas | `$gross`, `$tax` | Prefix with $ and use descriptive names |
| **Global Scope** | Input data available everywhere | `customer_id`, `order_date` | Keep simple, avoid conflicts |

#### **Advanced Expression Patterns:**
```json
{
  "formulas": [
    {
      "id": "risk_score",
      "formula": "max(0, min(100, base_risk + age_factor - experience_factor))",
      "inputs": ["base_risk", "age_factor", "experience_factor"],
      "as": "$risk"
    },
    {
      "id": "premium_adjustment",
      "formula": "($risk / 100) * base_premium * (1 + inflation_rate)",
      "inputs": ["$risk", "base_premium", "inflation_rate"]
    },
    {
      "id": "payment_terms",
      "switch": "$risk",
      "when": [
        {"if": {"op": "<=", "value": 20}, "result": "annual"},
        {"if": {"op": "<=", "value": 50}, "result": "semi_annual"},
        {"if": {"op": "<=", "value": 80}, "result": "quarterly"}
      ],
      "default": "monthly"
    }
  ]
}
```

**Pattern Explanation:**
1. **Risk Calculation** - Uses `max()` and `min()` to constrain score between 0-100
2. **Premium Calculation** - References stored `$risk` variable for percentage-based adjustment
3. **Terms Decision** - Uses calculated risk score to determine payment frequency

**Common Variable Patterns:**

```json
{
  "formulas": [
    // Pattern 1: Calculate and Store
    {"id": "subtotal", "formula": "price * quantity", "as": "$subtotal"},
    
    // Pattern 2: Reference and Modify
    {"id": "with_tax", "formula": "$subtotal * (1 + tax_rate)", "inputs": ["$subtotal", "tax_rate"]},
    
    // Pattern 3: Conditional Reference
    {
      "id": "discount_amount",
      "switch": "$customer_tier",
      "when": [
        {"if": {"op": "==", "value": "premium"}, "result": {"formula": "$subtotal * 0.1", "inputs": ["$subtotal"]}}
      ]
    }
  ]
}
```

---

**Next:** [Part 4: Real-World Applications →](part4-real-world-applications)