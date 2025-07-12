# Part 4: Real-World Applications

### 4.1 Financial Services

#### **Loan Approval System (Nested Logic)**

**Business Requirements:**
- Multi-criteria evaluation (age, income, credit, collateral)
- Complex approval logic with multiple paths
- Risk-based interest rate calculation

```json
{
  "formulas": [
    {
      "id": "debt_to_income",
      "formula": "monthly_debt / monthly_income",
      "inputs": ["monthly_debt", "monthly_income"],
      "as": "$dti"
    },
    {
      "id": "loan_approval",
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
                      {"op": "<=", "var": "$dti", "value": 0.4}
                    ]
                  },
                  {
                    "and": [
                      {"op": ">=", "var": "credit_score", "value": 650},
                      {"op": "==", "var": "has_collateral", "value": true}
                    ]
                  }
                ]
              }
            ]
          },
          "result": "approved",
          "set_vars": {
            "$approved": true
          }
        }
      ],
      "default": "rejected"
    },
    {
      "id": "interest_rate",
      "switch": "$approved",
      "when": [
        {
          "if": {"op": "==", "value": true},
          "result": {
            "switch": "credit_score",
            "when": [
              {"if": {"op": ">=", "value": 750}, "result": 4.5},
              {"if": {"op": ">=", "value": 700}, "result": 5.0},
              {"if": {"op": ">=", "value": 650}, "result": 5.5}
            ],
            "default": 6.0
          }
        }
      ],
      "default": 0
    }
  ]
}
```

**Loan Approval Decision Tree:**
```mermaid
graph TD
    A[Loan Application] --> B{Age 21-65?}
    B -->|No| C[REJECTED]
    B -->|Yes| D{High Income Path?}
    D -->|Income ≥ 50K AND DTI ≤ 40%| E[APPROVED]
    D -->|No| F{Credit + Collateral Path?}
    F -->|Credit ≥ 650 AND Has Collateral| E
    F -->|No| C
    
    E --> G{Interest Rate}
    G -->|Credit ≥ 750| H[4.5%]
    G -->|Credit ≥ 700| I[5.0%]
    G -->|Credit ≥ 650| J[5.5%]
    G -->|Default| K[6.0%]
```

#### **Credit Scoring (Multi-dimensional)**

**Credit Score Matrix System:**

```json
{
  "formulas": [
    {
      "id": "credit_assessment",
      "rules": [
        {
          "var": "payment_history_score",
          "ranges": [
            {"if": {"op": ">=", "value": 90}, "result": 35},
            {"if": {"op": ">=", "value": 80}, "result": 28},
            {"if": {"op": ">=", "value": 70}, "result": 20}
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
          "var": "income_stability",
          "if": {"op": "==", "value": "stable"},
          "result": 20
        }
      ]
    },
    {
      "id": "credit_grade",
      "switch": "credit_assessment",
      "when": [
        {"if": {"op": ">=", "value": 90}, "result": "A+"},
        {"if": {"op": ">=", "value": 80}, "result": "A"},
        {"if": {"op": ">=", "value": 70}, "result": "B+"},
        {"if": {"op": ">=", "value": 60}, "result": "B"}
      ],
      "default": "C"
    }
  ]
}
```

**Credit Scoring Components:**

| Factor | Weight | Excellent | Good | Fair | Poor |
|--------|--------|-----------|------|------|------|
| **Payment History** | 35% | 90-100: 35pts | 80-89: 28pts | 70-79: 20pts | <70: 0pts |
| **Credit Utilization** | 30% | ≤10%: 30pts | 11-30%: 25pts | 31-50%: 15pts | >50%: 0pts |
| **Credit History** | 15% | 10+ years: 15pts | 5-9 years: 12pts | 2-4 years: 8pts | <2 years: 0pts |
| **Income Stability** | 20% | Stable: 20pts | Unstable: 0pts | | |

#### **Risk Assessment (Portfolio Management)**

```json
{
  "formulas": [
    {
      "id": "portfolio_risk",
      "scoring": {
        "ifs": {
          "vars": ["investment_amount", "risk_tolerance"],
          "tree": [
            {
              "if": {"op": ">=", "value": 1000000},
              "ranges": [
                {"if": {"op": "==", "value": "conservative"}, "score": 2, "category": "Low Risk"},
                {"if": {"op": "==", "value": "moderate"}, "score": 4, "category": "Medium Risk"},
                {"if": {"op": "==", "value": "aggressive"}, "score": 7, "category": "High Risk"}
              ]
            },
            {
              "if": {"op": "between", "value": [100000, 999999]},
              "ranges": [
                {"if": {"op": "==", "value": "conservative"}, "score": 3, "category": "Low-Medium Risk"},
                {"if": {"op": "==", "value": "moderate"}, "score": 5, "category": "Medium Risk"},
                {"if": {"op": "==", "value": "aggressive"}, "score": 8, "category": "High Risk"}
              ]
            }
          ]
        }
      }
    },
    {
      "id": "recommended_allocation",
      "switch": "portfolio_risk_category",
      "when": [
        {"if": {"op": "==", "value": "Low Risk"}, "result": "20% Stocks, 80% Bonds"},
        {"if": {"op": "==", "value": "Medium Risk"}, "result": "60% Stocks, 40% Bonds"},
        {"if": {"op": "==", "value": "High Risk"}, "result": "80% Stocks, 20% Bonds"}
      ],
      "default": "50% Stocks, 50% Bonds"
    }
  ]
}
```

### 4.2 Insurance & Healthcare

#### **Premium Calculation (Complex Formulas)**

**Multi-factor Premium Engine:**

```json
{
  "formulas": [
    {
      "id": "base_premium",
      "switch": "policy_type",
      "when": [
        {"if": {"op": "==", "value": "life"}, "result": 1200},
        {"if": {"op": "==", "value": "health"}, "result": 8000},
        {"if": {"op": "==", "value": "auto"}, "result": 15000}
      ],
      "default": 5000,
      "as": "$base"
    },
    {
      "id": "age_factor",
      "switch": "age",
      "when": [
        {"if": {"op": "between", "value": [18, 30]}, "result": 0.8},
        {"if": {"op": "between", "value": [31, 45]}, "result": 1.0},
        {"if": {"op": "between", "value": [46, 60]}, "result": 1.3},
        {"if": {"op": ">", "value": 60}, "result": 1.8}
      ],
      "default": 1.5,
      "as": "$age_mult"
    },
    {
      "id": "lifestyle_adjustment",
      "rules": [
        {
          "var": "smoker",
          "if": {"op": "==", "value": true},
          "result": 0.5
        },
        {
          "var": "exercise_regularly",
          "if": {"op": "==", "value": true},
          "result": -0.1
        },
        {
          "var": "high_risk_job",
          "if": {"op": "==", "value": true},
          "result": 0.3
        }
      ],
      "as": "$lifestyle"
    },
    {
      "id": "final_premium",
      "formula": "$base * $age_mult * (1 + $lifestyle)",
      "inputs": ["$base", "$age_mult", "$lifestyle"]
    }
  ]
}
```

**Premium Calculation Flow:**
```mermaid
graph LR
    A[Policy Type] --> B[Base Premium]
    C[Age] --> D[Age Factor]
    E[Lifestyle Factors] --> F[Lifestyle Adjustment]
    
    B --> G[Final Premium Calculation]
    D --> G
    F --> G
    
    G --> H[Premium Result]
    
    subgraph "Lifestyle Factors"
    E1[Smoker: +50%]
    E2[Exercise: -10%]
    E3[High Risk Job: +30%]
    end
```

#### **Health Risk Classification (Multi-dimensional)**

**BMI vs Blood Pressure Risk Matrix:**

```json
{
  "formulas": [
    {
      "id": "health_risk_score",
      "scoring": {
        "ifs": {
          "vars": ["bmi", "blood_pressure"],
          "tree": [
            {
              "if": {"op": "between", "value": [18.5, 24.9]},
              "ranges": [
                {"if": {"op": "<=", "value": 120}, "score": 10, "risk": "Low"},
                {"if": {"op": "<=", "value": 140}, "score": 25, "risk": "Medium"},
                {"if": {"op": ">", "value": 140}, "score": 40, "risk": "High"}
              ]
            },
            {
              "if": {"op": "between", "value": [25, 29.9]},
              "ranges": [
                {"if": {"op": "<=", "value": 120}, "score": 20, "risk": "Low-Medium"},
                {"if": {"op": "<=", "value": 140}, "score": 35, "risk": "Medium"},
                {"if": {"op": ">", "value": 140}, "score": 50, "risk": "High"}
              ]
            },
            {
              "if": {"op": ">=", "value": 30},
              "ranges": [
                {"if": {"op": "<=", "value": 120}, "score": 30, "risk": "Medium"},
                {"if": {"op": "<=", "value": 140}, "score": 45, "risk": "Medium-High"},
                {"if": {"op": ">", "value": 140}, "score": 60, "risk": "Very High"}
              ]
            }
          ]
        }
      }
    }
  ]
}
```

**Health Risk Matrix:**

| BMI Category | BP ≤120 | BP 121-140 | BP >140 |
|--------------|---------|------------|---------|
| **Normal (18.5-24.9)** | 10pts (Low) | 25pts (Medium) | 40pts (High) |
| **Overweight (25-29.9)** | 20pts (Low-Med) | 35pts (Medium) | 50pts (High) |
| **Obese (≥30)** | 30pts (Medium) | 45pts (Med-High) | 60pts (Very High) |

### 4.3 E-commerce & Retail

#### **Dynamic Pricing (Nested + Variables)**

**Smart Pricing Engine:**

```json
{
  "formulas": [
    {
      "id": "customer_tier",
      "switch": "lifetime_value",
      "when": [
        {"if": {"op": ">=", "value": 100000}, "result": "platinum"},
        {"if": {"op": ">=", "value": 50000}, "result": "gold"},
        {"if": {"op": ">=", "value": 20000}, "result": "silver"}
      ],
      "default": "bronze",
      "as": "$tier"
    },
    {
      "id": "dynamic_price",
      "switch": "trigger",
      "when": [
        {
          "if": {
            "and": [
              {"op": "==", "var": "season", "value": "high"},
              {
                "or": [
                  {"op": "<=", "var": "inventory_level", "value": 10},
                  {"op": ">=", "var": "demand_score", "value": 80}
                ]
              }
            ]
          },
          "result": {
            "formula": "base_price * 1.2 * tier_multiplier",
            "inputs": ["base_price", "tier_multiplier"]
          }
        },
        {
          "if": {
            "and": [
              {"op": "==", "var": "season", "value": "low"},
              {"op": ">=", "var": "inventory_level", "value": 50}
            ]
          },
          "result": {
            "formula": "base_price * 0.8 * tier_multiplier",
            "inputs": ["base_price", "tier_multiplier"]
          }
        }
      ],
      "default": {
        "formula": "base_price * tier_multiplier",
        "inputs": ["base_price", "tier_multiplier"]
      }
    },
    {
      "id": "tier_multiplier",
      "switch": "$tier",
      "when": [
        {"if": {"op": "==", "value": "platinum"}, "result": 0.85},
        {"if": {"op": "==", "value": "gold"}, "result": 0.90},
        {"if": {"op": "==", "value": "silver"}, "result": 0.95}
      ],
      "default": 1.0
    }
  ]
}
```

**Pricing Strategy Decision Tree:**
```mermaid
graph TD
    A[Product Request] --> B[Determine Customer Tier]
    B --> C{Market Conditions}
    
    C -->|High Season + Low Inventory| D[Premium Pricing +20%]
    C -->|Low Season + High Inventory| E[Discount Pricing -20%]
    C -->|Normal Conditions| F[Standard Pricing]
    
    D --> G[Apply Customer Discount]
    E --> G
    F --> G
    
    G --> H{Customer Tier}
    H -->|Platinum| I[-15% Discount]
    H -->|Gold| J[-10% Discount]
    H -->|Silver| K[-5% Discount]
    H -->|Bronze| L[No Discount]
    
    I --> M[Final Price]
    J --> M
    K --> M
    L --> M
```

#### **Customer Segmentation (Multi-dimensional)**

**RFM Analysis Implementation:**

```json
{
  "formulas": [
    {
      "id": "customer_segment",
      "scoring": {
        "ifs": {
          "vars": ["purchase_frequency", "average_order_value"],
          "tree": [
            {
              "if": {"op": ">=", "value": 12},
              "ranges": [
                {"if": {"op": ">=", "value": 5000}, "score": 100, "segment": "Champions"},
                {"if": {"op": ">=", "value": 2000}, "score": 85, "segment": "Loyal Customers"},
                {"if": {"op": ">=", "value": 500}, "score": 70, "segment": "Potential Loyalists"}
              ]
            },
            {
              "if": {"op": "between", "value": [6, 11]},
              "ranges": [
                {"if": {"op": ">=", "value": 3000}, "score": 75, "segment": "Need Attention"},
                {"if": {"op": ">=", "value": 1000}, "score": 60, "segment": "About to Sleep"},
                {"if": {"op": ">=", "value": 200}, "score": 45, "segment": "At Risk"}
              ]
            },
            {
              "if": {"op": "<", "value": 6},
              "ranges": [
                {"if": {"op": ">=", "value": 2000}, "score": 50, "segment": "Cannot Lose Them"},
                {"if": {"op": ">=", "value": 500}, "score": 35, "segment": "Hibernating"},
                {"if": {"op": "<", "value": 500}, "score": 20, "segment": "Lost"}
              ]
            }
          ]
        }
      }
    },
    {
      "id": "marketing_strategy",
      "switch": "customer_segment_segment",
      "when": [
        {"if": {"op": "==", "value": "Champions"}, "result": "Reward program, VIP treatment"},
        {"if": {"op": "==", "value": "Loyal Customers"}, "result": "Upsell premium products"},
        {"if": {"op": "==", "value": "Need Attention"}, "result": "Limited time offers"},
        {"if": {"op": "==", "value": "At Risk"}, "result": "Win-back campaigns"},
        {"if": {"op": "==", "value": "Lost"}, "result": "Ignore or minimal effort"}
      ],
      "default": "Standard marketing"
    }
  ]
}
```

**Customer Segmentation Matrix:**

| Frequency | High Value (>$3K) | Medium Value ($500-$3K) | Low Value (<$500) |
|-----------|-------------------|-------------------------|-------------------|
| **High (12+ orders)** | Champions | Loyal Customers | Potential Loyalists |
| **Medium (6-11 orders)** | Need Attention | About to Sleep | At Risk |
| **Low (<6 orders)** | Cannot Lose Them | Hibernating | Lost |

#### **Promotion Rules (Switch + set_vars)**

**Tiered Promotion System:**

```json
{
  "formulas": [
    {
      "id": "promotion_eligibility",
      "switch": "cart_total",
      "when": [
        {
          "if": {"op": ">=", "value": 5000},
          "result": "free_shipping_and_discount",
          "set_vars": {
            "$shipping_cost": 0,
            "$discount_rate": 0.15,
            "$free_gift": true
          }
        },
        {
          "if": {"op": ">=", "value": 2000},
          "result": "free_shipping",
          "set_vars": {
            "$shipping_cost": 0,
            "$discount_rate": 0.05,
            "$free_gift": false
          }
        },
        {
          "if": {"op": ">=", "value": 1000},
          "result": "discount_only",
          "set_vars": {
            "$shipping_cost": 200,
            "$discount_rate": 0.05,
            "$free_gift": false
          }
        }
      ],
      "default": "no_promotion",
      "set_vars": {
        "$shipping_cost": 200,
        "$discount_rate": 0,
        "$free_gift": false
      }
    },
    {
      "id": "final_total",
      "formula": "(cart_total * (1 - $discount_rate)) + $shipping_cost",
      "inputs": ["cart_total", "$discount_rate", "$shipping_cost"]
    },
    {
      "id": "savings",
      "formula": "(cart_total * $discount_rate) + (200 - $shipping_cost)",
      "inputs": ["cart_total", "$discount_rate", "$shipping_cost"]
    }
  ]
}
```

**Promotion Tiers:**

| Cart Value | Promotion | Discount | Shipping | Free Gift | Customer Saves |
|------------|-----------|----------|----------|-----------|----------------|
| **≥$5,000** | Premium Package | 15% | Free | Yes | 15% + $200 |
| **$2,000-$4,999** | Free Shipping Plus | 5% | Free | No | 5% + $200 |
| **$1,000-$1,999** | Discount Only | 5% | $200 | No | 5% |
| **<$1,000** | No Promotion | 0% | $200 | No | $0 |

### 4.4 HR & Operations

#### **Performance Reviews (Accumulative)**

**Comprehensive Employee Evaluation:**

```json
{
  "formulas": [
    {
      "id": "performance_score",
      "rules": [
        {
          "var": "goal_achievement",
          "ranges": [
            {"if": {"op": ">=", "value": 120}, "result": 30},
            {"if": {"op": ">=", "value": 100}, "result": 25},
            {"if": {"op": ">=", "value": 80}, "result": 15}
          ]
        },
        {
          "var": "quality_rating",
          "ranges": [
            {"if": {"op": ">=", "value": 4.5}, "result": 25},
            {"if": {"op": ">=", "value": 4.0}, "result": 20},
            {"if": {"op": ">=", "value": 3.5}, "result": 15}
          ]
        },
        {
          "var": "teamwork_score",
          "ranges": [
            {"if": {"op": ">=", "value": 90}, "result": 20},
            {"if": {"op": ">=", "value": 80}, "result": 15},
            {"if": {"op": ">=", "value": 70}, "result": 10}
          ]
        },
        {
          "var": "leadership_potential",
          "ranges": [
            {"if": {"op": ">=", "value": 4}, "result": 15},
            {"if": {"op": ">=", "value": 3}, "result": 10}
          ]
        },
        {
          "var": "innovation_contribution",
          "if": {"op": ">", "value": 0},
          "result": 10
        }
      ]
    },
    {
      "id": "performance_rating",
      "switch": "performance_score",
      "when": [
        {"if": {"op": ">=", "value": 90}, "result": "Outstanding"},
        {"if": {"op": ">=", "value": 80}, "result": "Exceeds Expectations"},
        {"if": {"op": ">=", "value": 70}, "result": "Meets Expectations"},
        {"if": {"op": ">=", "value": 60}, "result": "Below Expectations"}
      ],
      "default": "Unsatisfactory"
    },
    {
      "id": "salary_increase_percentage",
      "switch": "performance_rating",
      "when": [
        {"if": {"op": "==", "value": "Outstanding"}, "result": 8},
        {"if": {"op": "==", "value": "Exceeds Expectations"}, "result": 5},
        {"if": {"op": "==", "value": "Meets Expectations"}, "result": 3}
      ],
      "default": 0
    }
  ]
}
```

**Performance Evaluation Breakdown:**

| Category | Weight | Excellent | Good | Satisfactory |
|----------|--------|-----------|------|--------------|
| **Goal Achievement** | 30pts | ≥120%: 30pts | ≥100%: 25pts | ≥80%: 15pts |
| **Quality Rating** | 25pts | ≥4.5: 25pts | ≥4.0: 20pts | ≥3.5: 15pts |
| **Teamwork** | 20pts | ≥90: 20pts | ≥80: 15pts | ≥70: 10pts |
| **Leadership** | 15pts | ≥4: 15pts | ≥3: 10pts | <3: 0pts |
| **Innovation** | 10pts | >0: 10pts | 0: 0pts | |

#### **Access Control (Nested Logic)**

**Role-Based Security System:**

```json
{
  "formulas": [
    {
      "id": "system_access",
      "switch": "requested_resource",
      "when": [
        {
          "if": {
            "or": [
              {
                "and": [
                  {"op": "==", "var": "role", "value": "admin"},
                  {"op": "in", "var": "department", "value": ["IT", "Security"]}
                ]
              },
              {
                "and": [
                  {"op": "==", "var": "role", "value": "manager"},
                  {"op": ">=", "var": "clearance_level", "value": 4},
                  {"op": "==", "var": "active_status", "value": true}
                ]
              },
              {"op": "==", "var": "emergency_override", "value": true}
            ]
          },
          "result": "granted"
        }
      ],
      "default": "denied"
    },
    {
      "id": "access_duration",
      "switch": "system_access",
      "when": [
        {
          "if": {"op": "==", "value": "granted"},
          "result": {
            "switch": "role",
            "when": [
              {"if": {"op": "==", "value": "admin"}, "result": 480},
              {"if": {"op": "==", "value": "manager"}, "result": 240},
              {"if": {"op": "==", "value": "employee"}, "result": 120}
            ],
            "default": 60
          }
        }
      ],
      "default": 0
    }
  ]
}
```

**Access Control Logic:**
```mermaid
graph TD
    A[Access Request] --> B{Access Granted?}
    
    B -->|Admin in IT/Security| C[GRANTED]
    B -->|Manager with Level 4+ Clearance| C
    B -->|Emergency Override| C
    B -->|None Match| D[DENIED]
    
    C --> E{Session Duration}
    E -->|Admin| F[8 hours]
    E -->|Manager| G[4 hours]
    E -->|Employee| H[2 hours]
    E -->|Default| I[1 hour]
    
    D --> J[No Access]
```

#### **Workflow Automation (Switch + Functions)**

**Approval Workflow Engine:**

```json
{
  "formulas": [
    {
      "id": "approval_workflow",
      "switch": "request_amount",
      "when": [
        {
          "if": {"op": ">=", "value": 100000},
          "result": "ceo_approval",
          "set_vars": {
            "$approvers": ["department_head", "finance_director", "ceo"],
            "$sla_hours": 72
          }
        },
        {
          "if": {"op": ">=", "value": 50000},
          "result": "director_approval",
          "set_vars": {
            "$approvers": ["department_head", "finance_director"],
            "$sla_hours": 48
          }
        },
        {
          "if": {"op": ">=", "value": 10000},
          "result": "manager_approval",
          "set_vars": {
            "$approvers": ["department_head"],
            "$sla_hours": 24
          }
        }
      ],
      "default": "auto_approved",
      "set_vars": {
        "$approvers": [],
        "$sla_hours": 2
      }
    },
    {
      "id": "notification_urgency",
      "switch": "approval_workflow",
      "when": [
        {"if": {"op": "==", "value": "ceo_approval"}, "result": "high"},
        {"if": {"op": "==", "value": "director_approval"}, "result": "medium"},
        {"if": {"op": "==", "value": "manager_approval"}, "result": "normal"}
      ],
      "default": "low"
    },
    {
      "id": "escalation_time",
      "formula": "$sla_hours * 0.8",
      "inputs": ["$sla_hours"]
    }
  ]
}
```

**Approval Workflow Hierarchy:**

| Request Amount | Approval Level | Approvers Required | SLA | Urgency |
|----------------|----------------|-------------------|-----|---------|
| **≥$100,000** | CEO Level | Dept Head + Finance + CEO | 72h | High |
| **$50,000-$99,999** | Director Level | Dept Head + Finance | 48h | Medium |
| **$10,000-$49,999** | Manager Level | Dept Head Only | 24h | Normal |
| **<$10,000** | Auto-Approved | None | 2h | Low |

#### **Employee Scheduling & Resource Allocation:**

**Smart Shift Assignment System:**

```json
{
  "formulas": [
    {
      "id": "shift_assignment",
      "scoring": {
        "ifs": {
          "vars": ["experience_level", "availability_score"],
          "tree": [
            {
              "if": {"op": ">=", "value": 5},
              "ranges": [
                {"if": {"op": ">=", "value": 90}, "score": 10, "shift": "peak_hours", "priority": "high"},
                {"if": {"op": ">=", "value": 70}, "score": 8, "shift": "regular_hours", "priority": "medium"},
                {"if": {"op": ">=", "value": 50}, "score": 6, "shift": "off_peak", "priority": "low"}
              ]
            },
            {
              "if": {"op": "between", "value": [2, 4]},
              "ranges": [
                {"if": {"op": ">=", "value": 80}, "score": 7, "shift": "regular_hours", "priority": "medium"},
                {"if": {"op": ">=","value": 60}, "score": 5, "shift": "off_peak", "priority": "low"}
              ]
            },
            {
              "if": {"op": "<", "value": 2},
              "ranges": [
                {"if": {"op": ">=", "value": 70}, "score": 4, "shift": "training", "priority": "low"}
              ]
            }
          ]
        }
      }
    },
    {
      "id": "overtime_eligibility",
      "switch": "weekly_hours",
      "when": [
        {
          "if": {
            "and": [
              {"op": ">", "var": "weekly_hours", "value": 40},
              {"op": "==", "var": "overtime_approved", "value": true},
              {"op": ">=", "var": "performance_rating", "value": 3}
            ]
          },
          "result": "eligible"
        }
      ],
      "default": "not_eligible"
    }
  ]
}
```

**Shift Assignment Matrix:**

| Experience Level | High Availability (90%+) | Medium Availability (70-89%) | Low Availability (50-69%) |
|------------------|---------------------------|-------------------------------|----------------------------|
| **Senior (5+ years)** | Peak Hours (10pts) | Regular Hours (8pts) | Off-Peak (6pts) |
| **Mid-level (2-4 years)** | Regular Hours (7pts) | Off-Peak (5pts) | Training (3pts) |
| **Junior (<2 years)** | Training (4pts) | Training (2pts) | Training (1pt) |

**Shift Types Explained:**
- **Peak Hours**: High-traffic periods requiring experienced staff
- **Regular Hours**: Standard business operations
- **Off-Peak**: Low-activity periods suitable for less experienced staff
- **Training**: Learning periods for new employees

**Resource Allocation Flow:**
```mermaid
graph TD
    A[Staff Scheduling Request] --> B{Experience Level}
    
    B -->|Senior 5+ years| C{Availability Score}
    B -->|Mid-level 2-4 years| D{Availability Score}
    B -->|Junior <2 years| E{Availability Score}
    
    C -->|High 90%+| F[Peak Hours - Priority: High]
    C -->|Medium 70-89%| G[Regular Hours - Priority: Medium]
    C -->|Low 50-69%| H[Off-Peak - Priority: Low]
    
    D -->|High 80%+| G
    D -->|Medium 60-79%| H
    D -->|Low <60%| I[Training - Priority: Low]
    
    E -->|Any 70%+| I
    E -->|Low <70%| J[Not Scheduled]
    
    F --> K[Overtime Check]
    G --> K
    H --> K
    I --> K
    
    K --> L{Overtime Eligible?}
    L -->|Yes: >40h + Approved + Rating≥3| M[Overtime Approved]
    L -->|No| N[Standard Schedule]
```

**Business Value Summary:**

Each application demonstrates how RuleFlow transforms complex business logic into manageable, auditable configurations:

| Industry | Key Benefit | Complexity Handled | Business Impact |
|----------|-------------|-------------------|-----------------|
| **Financial** | Risk-based decision making | Multi-criteria loan approval | Reduced defaults, faster processing |
| **Insurance** | Accurate risk assessment | Health factors + lifestyle | Fair pricing, reduced claims |
| **E-commerce** | Dynamic customer experience | Real-time pricing + segmentation | Increased revenue, customer retention |
| **HR/Operations** | Automated workflows | Performance evaluation + access control | Improved efficiency, compliance |

**Common Patterns Across Industries:**
1. **Multi-factor Decision Making**: Combining multiple criteria for comprehensive evaluation
2. **Tiered Processing**: Different rules for different levels (customer tiers, approval levels)
3. **Dynamic Calculations**: Real-time adjustments based on current conditions
4. **Compliance & Audit**: Transparent, traceable business logic
5. **Scalability**: Rules that adapt to business growth and changing requirements

---

**Next:** [Part 5: Production Implementation →](part5-production-implementation)