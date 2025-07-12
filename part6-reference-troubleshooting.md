# Part 6: Reference & Troubleshooting

### 6.1 Complete Configuration Reference

#### **Formula Types Overview**

| Type | Purpose | Key Properties | Example Use |
|------|---------|----------------|-------------|
| **Expression** | Mathematical calculations | `formula`, `inputs` | Price calculations, BMI |
| **Switch** | Conditional logic | `switch`, `when`, `default` | Grading, categorization |
| **Rules** | Accumulative scoring | `rules`, `ranges` | Performance reviews |
| **Scoring** | Multi-dimensional evaluation | `scoring.ifs`, `vars`, `tree` | Credit assessment |

#### **Expression Formulas**

```json
{
  "id": "formula_name",
  "formula": "mathematical_expression",
  "inputs": ["input1", "input2"],
  "as": "$variable_name"
}
```

**Supported Operators:**
- **Arithmetic**: `+`, `-`, `*`, `/`, `**` (power), `%` (modulo)
- **Parentheses**: `(`, `)` for grouping
- **Functions**: `max()`, `min()`, `abs()`, `round()`, `ceil()`, `floor()`, `sqrt()`

#### **Switch Logic**

```json
{
  "id": "result_name",
  "switch": "variable_to_evaluate",
  "when": [
    {"if": {"op": "operator", "value": "comparison_value"}, "result": "output_value"}
  ],
  "default": "fallback_value"
}
```

**All Operators:**

| Operator | Description | Value Type | Example |
|----------|-------------|------------|---------|
| `==` | Equal | Any | `{"op": "==", "value": "premium"}` |
| `!=` | Not equal | Any | `{"op": "!=", "value": 0}` |
| `>` | Greater than | Number | `{"op": ">", "value": 1000}` |
| `>=` | Greater or equal | Number | `{"op": ">=", "value": 18}` |
| `<` | Less than | Number | `{"op": "<", "value": 100}` |
| `<=` | Less or equal | Number | `{"op": "<=", "value": 65}` |
| `between` | Range (inclusive) | Array[2] | `{"op": "between", "value": [18, 65]}` |
| `in` | Value in list | Array | `{"op": "in", "value": ["A", "B", "C"]}` |
| `not_in` | Value not in list | Array | `{"op": "not_in", "value": ["blocked"]}` |

#### **Nested Logic (AND/OR)**

```json
{
  "if": {
    "and": [
      {"op": ">=", "var": "variable1", "value": threshold1},
      {
        "or": [
          {"op": "==", "var": "variable2", "value": "value1"},
          {"op": ">=", "var": "variable3", "value": threshold2}
        ]
      }
    ]
  },
  "result": "output_value"
}
```

**Nesting Rules:**
- `and`: All conditions must be true
- `or`: At least one condition must be true
- Unlimited nesting depth supported
- Use `var` to specify which variable to evaluate
- Short-circuit evaluation (stops at first false `and` or first true `or`)

#### **Variable Management ($notation)**

**Storage:**
```json
{"id": "calculation", "formula": "...", "as": "$variable_name"}
```

**Reference:**
```json
{"id": "next_calc", "formula": "$variable_name * multiplier", "inputs": ["$variable_name", "multiplier"]}
```

**Set Variables:**
```json
{
  "if": {...},
  "result": "approved",
  "set_vars": {
    "$interest_rate": 4.5,
    "$max_amount": 500000
  }
}
```

### 6.2 Common Issues & Solutions

#### **Configuration Errors**

**Issue: Missing Required Fields**
```
Error: Formula must have 'id' field
```
**Solution:**
```json
// Wrong
{"formula": "a + b", "inputs": ["a", "b"]}

// Correct
{"id": "sum", "formula": "a + b", "inputs": ["a", "b"]}
```

**Issue: Circular Dependencies**
```
Error: Circular dependency detected: calc1 -> calc2 -> calc1
```
**Solution:**
```json
// Wrong
[
  {"id": "calc1", "formula": "calc2 + 1", "inputs": ["calc2"]},
  {"id": "calc2", "formula": "calc1 * 2", "inputs": ["calc1"]}
]

// Correct
[
  {"id": "calc1", "formula": "base_value + 1", "inputs": ["base_value"]},
  {"id": "calc2", "formula": "calc1 * 2", "inputs": ["calc1"]}
]
```

**Issue: Invalid Formula Syntax**
```
Error: Invalid expression: 'a +* b'
```
**Solution:**
```json
// Wrong
{"id": "calc", "formula": "a +* b", "inputs": ["a", "b"]}

// Correct
{"id": "calc", "formula": "a + b", "inputs": ["a", "b"]}
```

#### **Performance Problems**

**Issue: Slow Evaluation**
```php
// Problem: Runtime evaluation for high-frequency operations
for ($i = 0; $i < 10000; $i++) {
    $result = $ruleFlow->evaluate($config, $inputs);
}
```
**Solution:**
```php
// Use generated functions for better performance
$generatedFunction = $ruleFlow->generateFunction($config);
for ($i = 0; $i < 10000; $i++) {
    $result = $generatedFunction($inputs);
}
```

**Issue: Memory Usage**
```php
// Problem: Creating new RuleFlow instance repeatedly
foreach ($largeDataset as $item) {
    $ruleFlow = new RuleFlow(); // Creates new instance
    $result = $ruleFlow->evaluate($config, $item);
}
```
**Solution:**
```php
// Reuse instance and use batch processing
$ruleFlow = new RuleFlow();
$generatedFunction = $ruleFlow->generateFunction($config);

foreach ($largeDataset as $item) {
    $result = $generatedFunction($item);
}
```

**Performance Optimization Flow:**
```mermaid
graph TD
    A[Slow Performance] --> B{High Frequency?}
    B -->|Yes| C[Generate Function]
    B -->|No| D{Large Dataset?}
    D -->|Yes| E[Batch Processing]
    D -->|No| F{Complex Logic?}
    F -->|Yes| G[Simplify Rules]
    F -->|No| H[Check Configuration]
    
    C --> I[Improved Performance]
    E --> I
    G --> I
    H --> I
```

#### **Integration Challenges**

**Issue: Data Type Mismatches**
```php
// Problem: String numbers causing calculation errors
$inputs = ['price' => '100.50', 'quantity' => '2'];
$result = $ruleFlow->evaluate($config, $inputs);
```
**Solution:**
```php
// Ensure proper data types
$inputs = [
    'price' => (float) $rawData['price'],
    'quantity' => (int) $rawData['quantity'],
    'is_premium' => (bool) $rawData['premium_flag']
];
```

**Issue: Missing Error Handling**
```php
// Problem: No error handling
$result = $ruleFlow->evaluate($config, $inputs);
$finalPrice = $result['final_price'];
```
**Solution:**
```php
// Proper error handling
try {
    $result = $ruleFlow->evaluate($config, $inputs);
    
    if (isset($result['final_price'])) {
        $finalPrice = $result['final_price'];
    } else {
        throw new Exception('Final price calculation failed');
    }
} catch (RuleFlowException $e) {
    // Handle configuration or calculation errors
    $logger->error('RuleFlow error: ' . $e->getMessage());
    $finalPrice = $fallbackPrice;
} catch (Exception $e) {
    // Handle unexpected errors
    $logger->error('Unexpected error: ' . $e->getMessage());
    throw $e;
}
```

### 6.3 Architecture Patterns

#### **System Integration Strategies**

**Pattern Selection Guide:**

| Use Case | Pattern | Pros | Cons |
|----------|---------|------|------|
| **Real-time pricing** | Logic → Query → Update | Fast response, minimal data | Limited context |
| **Loan approval** | Query → Logic → Action | Complete context, accurate | Slower, more complex |
| **Risk assessment** | Hybrid | Balanced, flexible | Most complex |

#### **Data Flow Optimization**

**Minimize Database Calls:**
```php
// Instead of multiple queries
class SlowApproach 
{
    public function processLoan($applicationId) {
        $applicant = $this->getApplicant($applicationId);         // Query 1
        $creditScore = $this->getCreditScore($applicant['id']);  // Query 2
        $employment = $this->getEmployment($applicant['id']);    // Query 3
        $income = $this->getIncome($applicant['id']);           // Query 4
        
        return $this->ruleFlow->evaluate($config, [
            'age' => $applicant['age'],
            'credit_score' => $creditScore['score'],
            'employment_years' => $employment['years'],
            'monthly_income' => $income['amount']
        ]);
    }
}

// Optimize with single query
class OptimizedApproach 
{
    public function processLoan($applicationId) {
        // Single query with joins
        $completeData = $this->getLoanApplicationData($applicationId);
        
        return $this->ruleFlow->evaluate($config, $completeData);
    }
}
```

**Configuration Caching:**
```php
class ConfigurationCache 
{
    private static array $cache = [];
    
    public static function getConfig(string $name): array 
    {
        if (!isset(self::$cache[$name])) {
            self::$cache[$name] = json_decode(
                file_get_contents("configs/{$name}.json"), 
                true
            );
        }
        
        return self::$cache[$name];
    }
}
```

#### **Scalability Patterns**

**Microservices Integration:**
```mermaid
graph LR
    A[Client Request] --> B[API Gateway]
    B --> C[RuleFlow Service]
    C --> D[Database Service]
    C --> E[Cache Service]
    C --> F[Notification Service]
    
    style C fill:#e1f5fe
```

**Event-Driven Architecture:**
```php
class RuleFlowEventHandler 
{
    public function handleLoanApplicationEvent(LoanApplicationEvent $event): void 
    {
        $config = $this->getConfig('loan_approval');
        $result = $this->ruleFlow->evaluate($config, $event->getApplicationData());
        
        if ($result['decision'] === 'approved') {
            $this->eventDispatcher->dispatch(new LoanApprovedEvent($event->getApplicationId(), $result));
        } else {
            $this->eventDispatcher->dispatch(new LoanRejectedEvent($event->getApplicationId(), $result));
        }
    }
}
```

### 6.4 FAQ & Community Resources

#### **Frequently Asked Questions**

**Q: Can RuleFlow handle database connections directly?**
A: No, RuleFlow focuses on business logic processing. Use custom functions or external services for database operations.

**Q: What's the maximum number of formulas in a configuration?**
A: There's no hard limit, but configurations with 50+ formulas may impact readability. Consider breaking complex rules into templates.

**Q: Can I use RuleFlow for real-time applications?**
A: Yes, especially with generated functions. Average execution time is 1-5ms for typical business rules.

**Q: How do I handle missing input data?**
A: Use default values in formulas or implement validation before calling RuleFlow:
```php
$inputs['optional_field'] = $inputs['optional_field'] ?? 0;
```

**Q: Can RuleFlow generate code for other languages?**
A: Currently only PHP. However, the JSON configuration is language-agnostic and could be implemented in other languages.

**Q: How do I debug complex nested logic?**
A: Use step-by-step evaluation and enable debug mode:
```php
$result = $ruleFlow->evaluate($config, $inputs, ['debug' => true]);
print_r($result['debug_info']);
```

#### **Best Practices Summary**

**Configuration Design:**
- Keep individual formulas simple and focused
- Use meaningful IDs and variable names
- Document complex business logic
- Test with edge cases

**Performance:**
- Use generated functions for high-frequency operations
- Cache configurations in production
- Monitor execution times and memory usage
- Optimize nested logic depth

**Integration:**
- Validate inputs before processing
- Handle errors gracefully
- Use appropriate data flow patterns
- Implement proper logging

**Maintenance:**
- Version control configurations
- Maintain test suites
- Document business rule changes
- Monitor production metrics

#### **Troubleshooting Checklist**

When encountering issues:

**1. Check Configuration Validity**
```php
$validation = $ruleFlow->validateConfig($config);
if (!$validation['valid']) {
    foreach ($validation['errors'] as $error) {
        echo "Error: $error\n";
    }
}
```

**2. Verify Input Data Types**
```php
var_dump($inputs); // Check actual data types
```

**3. Test with Simple Data**
```php
$simpleInputs = ['field1' => 100, 'field2' => 'test'];
$result = $ruleFlow->evaluate($config, $simpleInputs);
```

**4. Review Error Messages**
```php
try {
    $result = $ruleFlow->evaluate($config, $inputs);
} catch (Exception $e) {
    echo "Error: " . $e->getMessage() . "\n";
    echo "Trace: " . $e->getTraceAsString() . "\n";
}
```

**5. Check Dependencies**
- Ensure all referenced variables exist
- Verify formula execution order
- Check for circular dependencies

**Error Diagnosis Flow:**
```mermaid
graph TD
    A[Error Occurred] --> B{Configuration Valid?}
    B -->|No| C[Fix Configuration]
    B -->|Yes| D{Input Data Valid?}
    D -->|No| E[Fix Input Data]
    D -->|Yes| F{Dependencies Correct?}
    F -->|No| G[Check Formula Order]
    F -->|Yes| H{Performance Issue?}
    H -->|Yes| I[Optimize Code]
    H -->|No| J[Check Business Logic]
    
    C --> K[Test Again]
    E --> K
    G --> K
    I --> K
    J --> K
```

#### **Support Resources**

**When to Use RuleFlow:**
- ✅ Complex business rules with multiple conditions
- ✅ Rules that change frequently
- ✅ Need for audit trail and version control
- ✅ Non-programmers need to modify logic

**When NOT to Use RuleFlow:**
- ❌ Simple calculations (single formula)
- ❌ Logic that never changes
- ❌ Performance-critical microsecond operations
- ❌ Real-time systems requiring sub-millisecond response

**Performance Expectations:**

| Complexity | Expected Time | Use Case |
|------------|---------------|----------|
| **Simple** | <1ms | Basic calculations |
| **Medium** | 1-3ms | Switch logic, scoring |
| **Complex** | 3-5ms | Nested logic, multi-dimensional |
| **Very Complex** | 5-10ms | Enterprise workflows |

---

**End of RuleFlow Guide**

This comprehensive guide covers all aspects of RuleFlow from basic usage to production deployment. For additional support, refer to the project documentation and test suites included with the system.