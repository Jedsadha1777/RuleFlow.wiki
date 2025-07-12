# Part 5: Production Implementation

### 5.1 Performance Optimization

#### **Code Generation**

RuleFlow can convert JSON configurations into optimized PHP functions for production use.

**Basic Code Generation:**
```php
// Generate standalone PHP function
$config = ['formulas' => [/* your configuration */]];
$generatedCode = $ruleFlow->generateFunctionAsString($config);

// Save to file for production use
file_put_contents('generated_rules.php', $generatedCode);

// Performance comparison
$iterations = 1000;

// Runtime evaluation (slower)
$startTime = microtime(true);
for ($i = 0; $i < $iterations; $i++) {
    $ruleFlow->evaluate($config, $testInputs);
}
$runtimeDuration = microtime(true) - $startTime;

// Generated function evaluation (faster)
$generatedFunction = $ruleFlow->generateFunction($config);
$startTime = microtime(true);
for ($i = 0; $i < $iterations; $i++) {
    $generatedFunction($testInputs);
}
$generatedDuration = microtime(true) - $startTime;

echo "Speedup: " . round($runtimeDuration / $generatedDuration, 1) . "x faster\n";
```

**Generated Code Example:**
```php
// Input configuration
{
  "formulas": [
    {
      "id": "discount",
      "switch": "customer_tier",
      "when": [
        {"if": {"op": "==", "value": "gold"}, "result": 0.1}
      ],
      "default": 0.05
    }
  ]
}

// Generated PHP function
function generated_rule_function(array $context): array {
    // discount calculation
    $switchValue = $context['customer_tier'] ?? null;
    if ($switchValue == 'gold') {
        $context['discount'] = 0.1;
    } else {
        $context['discount'] = 0.05;
    }
    
    return $context;
}
```

#### **Caching Strategies**

**Configuration Caching:**
```php
class ProductionRuleFlow 
{
    private array $configCache = [];
    private array $functionCache = [];
    
    public function evaluateWithCache(array $config, array $inputs): array
    {
        $configHash = md5(json_encode($config));
        
        // Check for cached compiled function
        if (!isset($this->functionCache[$configHash])) {
            // Validate configuration once
            $validation = $this->validateConfig($config);
            if (!$validation['valid']) {
                throw new Exception('Invalid configuration');
            }
            
            // Generate and cache function
            $this->functionCache[$configHash] = $this->generateFunction($config);
            $this->configCache[$configHash] = $config;
        }
        
        return $this->functionCache[$configHash]($inputs);
    }
}
```

**Performance Optimization Flow:**
```mermaid
graph TD
    A[JSON Configuration] --> B{Cached Function?}
    B -->|Yes| C[Execute Cached Function]
    B -->|No| D[Validate Configuration]
    D --> E[Generate PHP Function]
    E --> F[Cache Function]
    F --> G[Execute Function]
    C --> H[Return Results]
    G --> H

```

#### **Batch Processing**

**Memory-Efficient Large Dataset Processing:**
```php
class BatchProcessor 
{
    private $ruleFlow;
    private $generatedFunction;
    
    public function __construct($config)
    {
        $this->ruleFlow = new RuleFlow();
        $this->generatedFunction = $this->ruleFlow->generateFunction($config);
    }
    
    public function processBatch(array $inputBatch): array
    {
        $results = [];
        
        foreach ($inputBatch as $inputs) {
            try {
                $results[] = ($this->generatedFunction)($inputs);
            } catch (Exception $e) {
                $results[] = ['error' => $e->getMessage()];
            }
        }
        
        return $results;
    }
    
    public function processLargeDataset(string $csvFile, int $batchSize = 1000): void
    {
        $handle = fopen($csvFile, 'r');
        $header = fgetcsv($handle);
        $batch = [];
        $processed = 0;
        
        while (($row = fgetcsv($handle)) !== false) {
            $inputs = array_combine($header, $row);
            $batch[] = $inputs;
            
            if (count($batch) >= $batchSize) {
                $results = $this->processBatch($batch);
                $this->saveBatchResults($results, $processed);
                
                $batch = [];
                $processed += $batchSize;
                
                // Memory management
                if ($processed % 10000 === 0) {
                    gc_collect_cycles();
                }
            }
        }
        
        // Process remaining items
        if (!empty($batch)) {
            $results = $this->processBatch($batch);
            $this->saveBatchResults($results, $processed);
        }
        
        fclose($handle);
    }
}
```

#### **Performance Benchmarks**

| Scenario | Runtime Evaluation | Generated Function | Speedup |
|----------|-------------------|-------------------|---------|
| Simple calculation | 0.8ms | 0.2ms | 4x |
| Switch logic | 1.2ms | 0.3ms | 4x |
| Nested conditions | 2.1ms | 0.6ms | 3.5x |
| Multi-dimensional scoring | 3.5ms | 1.2ms | 2.9x |
| Complex business rules | 5.2ms | 1.8ms | 2.9x |

### 5.2 Template System

#### **Using Pre-built Templates**

```php
// List available templates
$templates = $ruleFlow->getTemplates();
foreach ($templates as $template) {
    echo "Template: {$template['name']} - {$template['category']}\n";
    echo "Description: {$template['description']}\n\n";
}

// Get specific template
$loanTemplate = $ruleFlow->getTemplate('loan_application');
$customerInputs = [
    'age' => 35,
    'monthly_income' => 75000,
    'credit_score' => 720,
    'employment_years' => 5
];

$result = $ruleFlow->evaluate($loanTemplate['config'], $customerInputs);
```

#### **Creating Custom Templates**

**Template with Parameter Substitution:**
```php
// Define template configuration
$creditScoringTemplate = [
    'name' => 'Credit Scoring Template',
    'category' => 'Financial',
    'description' => 'Comprehensive credit assessment for loan applications',
    'parameters' => [
        'min_age' => 21,
        'max_age' => 65,
        'min_income' => 30000,
        'excellent_credit_threshold' => 750
    ],
    'config' => [
        'formulas' => [
            [
                'id' => 'age_score',
                'switch' => 'age',
                'when' => [
                    ['if' => ['op' => 'between', 'value' => ['{{min_age}}', 35]], 'result' => 20],
                    ['if' => ['op' => 'between', 'value' => [36, 50]], 'result' => 25],
                    ['if' => ['op' => 'between', 'value' => [51, '{{max_age}}']], 'result' => 15]
                ],
                'default' => 0
            ],
            [
                'id' => 'income_score',
                'switch' => 'monthly_income',
                'when' => [
                    ['if' => ['op' => '>=', 'value' => '{{min_income * 3}}'], 'result' => 30],
                    ['if' => ['op' => '>=', 'value' => '{{min_income * 2}}'], 'result' => 25],
                    ['if' => ['op' => '>=', 'value' => '{{min_income}}'], 'result' => 15]
                ],
                'default' => 0
            ]
        ]
    ]
];

// Register template
$ruleFlow->registerTemplate('custom_credit_scoring', $creditScoringTemplate);

// Use template with parameter substitution
$customizedTemplate = $ruleFlow->getTemplate('custom_credit_scoring', [
    'min_age' => 18,
    'max_age' => 70,
    'min_income' => 25000,
    'excellent_credit_threshold' => 800
]);
```

#### **Template Management**

**Template Operations:**
```php
// Search templates by category
$financialTemplates = $ruleFlow->getTemplates('financial');

// Search by keyword
$loanTemplates = $ruleFlow->searchTemplates('loan');

// Export template for sharing
$templateJson = $ruleFlow->exportTemplate('loan_application');
file_put_contents('loan_template.json', $templateJson);

// Import template
$importedJson = file_get_contents('shared_template.json');
$ruleFlow->importTemplate($importedJson);

// Clone and modify template
$baseTemplate = $ruleFlow->getTemplate('employee_review');
$modifiedTemplate = $baseTemplate;
$modifiedTemplate['name'] = 'Senior Employee Review';
$modifiedTemplate['config']['formulas'][0]['when'][0]['result'] = 25; // Higher score threshold

$ruleFlow->registerTemplate('senior_employee_review', $modifiedTemplate);
```

**Template Categories:**

| Category | Templates | Use Cases |
|----------|-----------|-----------|
| **Financial** | Loan approval, Credit scoring | Banking, Lending |
| **Healthcare** | BMI assessment, Risk evaluation | Medical, Insurance |
| **HR** | Performance reviews, Salary calculations | Human Resources |
| **E-commerce** | Dynamic pricing, Customer segmentation | Retail, Marketing |
| **Education** | Student grading, Assessment scoring | Schools, Training |

### 5.3 Architecture & Data Flow

#### **System Integration Patterns**

```mermaid
graph TD
    A[Client Request] --> B{Integration Pattern}
    B -->|Pattern 1| C[Query → Logic → Action]
    B -->|Pattern 2| D[Logic → Query → Update]
    B -->|Pattern 3| E[Hybrid Approach]
    
    C --> F[Database Query]
    F --> G[RuleFlow Processing]
    G --> H[Business Actions]
    H --> I[Database Update]
    
    D --> J[RuleFlow Processing]
    J --> K[Selective Query]
    K --> L[Database Update]
    
    E --> M[Basic Query]
    M --> N[Initial RuleFlow]
    N --> O[Additional Query]
    O --> P[Final RuleFlow]
    P --> Q[Actions & Updates]
```

#### **Pattern 1: Query → Logic → Action**

**When to Use:**
- Complex data requirements from multiple tables
- Business logic needs historical context
- Comprehensive evaluation required

**Implementation:**
```php
class LoanApprovalService 
{
    public function processApplication(int $applicationId): array
    {
        // 1. Query comprehensive data
        $applicantData = $this->getApplicantData($applicationId);
        $creditHistory = $this->getCreditHistory($applicantData['customer_id']);
        $employmentHistory = $this->getEmploymentHistory($applicantData['customer_id']);
        
        // 2. Prepare data for RuleFlow
        $ruleInputs = [
            'age' => $applicantData['age'],
            'monthly_income' => $applicantData['monthly_income'],
            'credit_score' => $creditHistory['current_score'],
            'employment_years' => $employmentHistory['total_years'],
            'debt_to_income' => $applicantData['monthly_debt'] / $applicantData['monthly_income']
        ];
        
        // 3. Execute business logic
        $config = $this->getLoanApprovalRules();
        $decision = $this->ruleFlow->evaluate($config, $ruleInputs);
        
        // 4. Take action based on results
        if ($decision['loan_decision'] === 'approved') {
            $this->createLoanRecord($applicationId, $decision);
            $this->sendApprovalNotification($applicantData['customer_id'], $decision);
        } else {
            $this->updateApplicationStatus($applicationId, 'rejected');
            $this->sendRejectionNotification($applicantData['customer_id']);
        }
        
        return $decision;
    }
}
```

#### **Pattern 2: Logic → Query → Update**

**When to Use:**
- Real-time calculations
- Simple data requirements
- Performance-critical applications

**Implementation:**
```php
class DynamicPricingService 
{
    public function calculatePrice(int $productId, int $customerId): array
    {
        // 1. Execute logic with minimal data
        $basicData = [
            'base_price' => $this->getProductBasePrice($productId),
            'customer_tier' => $this->getCustomerTier($customerId),
            'current_time' => date('H'),
            'day_of_week' => date('N')
        ];
        
        $config = $this->getPricingRules();
        $pricing = $this->ruleFlow->evaluate($config, $basicData);
        
        // 2. Query additional data if needed
        if ($pricing['requires_inventory_check']) {
            $inventory = $this->getInventoryLevel($productId);
            $pricing['final_price'] = $this->adjustForInventory($pricing['calculated_price'], $inventory);
        }
        
        // 3. Update and cache result
        $this->cachePricing($productId, $customerId, $pricing);
        
        return $pricing;
    }
}
```

#### **Pattern 3: Hybrid Approach**

**When to Use:**
- Multi-step approval workflows
- Complex business scenarios
- Conditional data requirements

**Data Flow Visualization:**
```mermaid
graph LR
    A[Initial Data] --> B[Basic Rules]
    B --> C{Need More Data?}
    C -->|Yes| D[Additional Query]
    C -->|No| E[Final Result]
    D --> F[Advanced Rules]
    F --> E
    
    style B fill:#e1f5fe
    style F fill:#e1f5fe
    style E fill:#c8e6c9
```

#### **Data Flow Best Practices**

**Input Data Preparation:**
```php
class DataPreparationService 
{
    public function prepareRuleInputs(array $rawData): array
    {
        return [
            // Normalize data types
            'age' => (int) $rawData['age'],
            'income' => (float) $rawData['monthly_income'],
            'has_dependents' => (bool) ($rawData['dependents_count'] > 0),
            
            // Calculate derived fields
            'debt_to_income_ratio' => $rawData['monthly_debt'] / $rawData['monthly_income'],
            'years_employed' => $this->calculateEmploymentYears($rawData['employment_start_date']),
            
            // Handle missing data
            'credit_score' => $rawData['credit_score'] ?? $this->getDefaultCreditScore(),
            
            // Validate ranges
            'loan_amount' => max(10000, min(5000000, $rawData['requested_amount']))
        ];
    }
}
```

**Architecture Guidelines:**

| Scenario | Recommended Pattern | Data Complexity | Performance |
|----------|-------------------|-----------------|-------------|
| **Real-time pricing** | Logic → Query → Update | Low | High |
| **Loan approval** | Query → Logic → Action | High | Medium |
| **Risk assessment** | Hybrid | Medium | Medium |
| **Simple calculations** | Logic → Update | Very Low | Very High |

### 5.4 Testing & Deployment

#### **Unit Testing Strategies**

```php
class RuleFlowProductionTest extends PHPUnit\Framework\TestCase 
{
    private RuleFlow $ruleFlow;
    private array $testConfig;
    
    protected function setUp(): void 
    {
        $this->ruleFlow = new RuleFlow();
        $this->testConfig = $this->loadTestConfiguration();
    }
    
    public function testConfigurationValidity(): void 
    {
        $validation = $this->ruleFlow->validateConfig($this->testConfig);
        $this->assertTrue($validation['valid'], 'Configuration must be valid');
        $this->assertEmpty($validation['errors'], 'No configuration errors allowed');
    }
    
    public function testBusinessRuleAccuracy(): void 
    {
        $testCases = $this->loadTestCases();
        
        foreach ($testCases as $testCase) {
            $result = $this->ruleFlow->evaluate($this->testConfig, $testCase['inputs']);
            
            $this->assertEquals(
                $testCase['expected']['loan_decision'],
                $result['loan_decision'],
                "Test case: {$testCase['description']}"
            );
        }
    }
    
    public function testPerformanceBenchmark(): void 
    {
        $iterations = 1000;
        $testInputs = $this->getPerformanceTestInputs();
        
        $startTime = microtime(true);
        for ($i = 0; $i < $iterations; $i++) {
            $this->ruleFlow->evaluate($this->testConfig, $testInputs);
        }
        $duration = microtime(true) - $startTime;
        
        $avgTime = ($duration / $iterations) * 1000; // milliseconds
        $this->assertLessThan(5.0, $avgTime, 'Average evaluation time must be under 5ms');
    }
}
```

#### **Staging Environment Setup**

```php
class StagingEnvironment 
{
    public function setupRuleFlowTesting(): void 
    {
        // Load test configurations
        $testConfigs = $this->loadAllTestConfigurations();
        
        // Validate all configurations
        foreach ($testConfigs as $name => $config) {
            $validation = $this->ruleFlow->validateConfig($config);
            if (!$validation['valid']) {
                throw new Exception("Invalid config: $name");
            }
        }
        
        // Pre-generate functions for performance testing
        foreach ($testConfigs as $name => $config) {
            $generatedFunction = $this->ruleFlow->generateFunction($config);
            $this->cacheStagingFunction($name, $generatedFunction);
        }
        
        // Setup monitoring
        $this->setupPerformanceMonitoring();
        $this->setupErrorTracking();
    }
}
```

#### **Production Monitoring**

```php
class ProductionMonitoring 
{
    private array $metrics = [];
    
    public function monitorRuleExecution(string $ruleName, callable $execution): mixed 
    {
        $startTime = microtime(true);
        $startMemory = memory_get_usage();
        
        try {
            $result = $execution();
            
            $this->recordMetrics($ruleName, [
                'execution_time' => microtime(true) - $startTime,
                'memory_usage' => memory_get_usage() - $startMemory,
                'status' => 'success'
            ]);
            
            return $result;
            
        } catch (Exception $e) {
            $this->recordMetrics($ruleName, [
                'execution_time' => microtime(true) - $startTime,
                'memory_usage' => memory_get_usage() - $startMemory,
                'status' => 'error',
                'error_message' => $e->getMessage()
            ]);
            
            throw $e;
        }
    }
    
    public function generatePerformanceReport(): array 
    {
        $report = [];
        
        foreach ($this->metrics as $ruleName => $executions) {
            $avgTime = array_sum(array_column($executions, 'execution_time')) / count($executions);
            $avgMemory = array_sum(array_column($executions, 'memory_usage')) / count($executions);
            $errorRate = count(array_filter($executions, fn($e) => $e['status'] === 'error')) / count($executions);
            
            $report[$ruleName] = [
                'average_execution_time' => round($avgTime * 1000, 2) . 'ms',
                'average_memory_usage' => round($avgMemory / 1024, 2) . 'KB',
                'error_rate' => round($errorRate * 100, 2) . '%',
                'total_executions' => count($executions)
            ];
        }
        
        return $report;
    }
}
```

#### **Deployment Checklist**

**Pre-Deployment Validation:**
```php
class DeploymentValidator 
{
    public function validateForProduction(array $configs): array 
    {
        $results = [];
        
        foreach ($configs as $name => $config) {
            $validation = [
                'configuration_valid' => $this->validateConfiguration($config),
                'performance_acceptable' => $this->validatePerformance($config),
                'test_coverage_complete' => $this->validateTestCoverage($name),
                'error_handling_robust' => $this->validateErrorHandling($config),
                'documentation_complete' => $this->validateDocumentation($name)
            ];
            
            $results[$name] = $validation;
        }
        
        return $results;
    }
    
    private function validatePerformance(array $config): bool 
    {
        $testInputs = $this->getStandardTestInputs();
        $iterations = 100;
        
        $startTime = microtime(true);
        for ($i = 0; $i < $iterations; $i++) {
            $this->ruleFlow->evaluate($config, $testInputs);
        }
        $avgTime = (microtime(true) - $startTime) / $iterations;
        
        return $avgTime < 0.01; // Must execute in under 10ms
    }
}
```

**Deployment Steps:**
```mermaid
graph TD
    A[Development] --> B[Configuration Validation]
    B --> C[Unit Testing]
    C --> D[Performance Testing]
    D --> E[Staging Deployment]
    E --> F[Integration Testing]
    F --> G[Production Deployment]
    G --> H[Health Checks]
    H --> I[Monitoring Setup]
    
    style G fill:#c8e6c9
    style H fill:#e1f5fe
```

**Production Deployment:**
```php
class ProductionDeployment 
{
    public function deployRuleConfigurations(): void 
    {
        // 1. Backup existing configurations
        $this->backupCurrentConfigurations();
        
        // 2. Deploy new configurations
        $this->deployConfigurations();
        
        // 3. Generate optimized functions
        $this->generateProductionFunctions();
        
        // 4. Update configuration cache
        $this->updateConfigurationCache();
        
        // 5. Run smoke tests
        $this->runSmokeTests();
        
        // 6. Enable monitoring
        $this->enableProductionMonitoring();
    }
    
    private function generateProductionFunctions(): void 
    {
        $configs = $this->loadProductionConfigurations();
        
        foreach ($configs as $name => $config) {
            $functionCode = $this->ruleFlow->generateFunctionAsString($config);
            
            // Add production optimizations
            $optimizedCode = $this->addProductionOptimizations($functionCode);
            
            // Save to production directory
            file_put_contents("production/functions/{$name}.php", $optimizedCode);
            
            // Create backup
            file_put_contents("production/backups/{$name}_" . date('Y-m-d_H-i-s') . ".php", $optimizedCode);
        }
    }
}
```

**Health Checks & Monitoring:**

| Metric | Threshold | Action |
|--------|-----------|--------|
| **Average Response Time** | <10ms | Alert if exceeded |
| **Error Rate** | <1% | Investigation required |
| **Memory Usage** | <512KB per execution | Optimization needed |
| **Cache Hit Rate** | >90% | Review caching strategy |
| **Configuration Validity** | 100% | Block deployment if invalid |

