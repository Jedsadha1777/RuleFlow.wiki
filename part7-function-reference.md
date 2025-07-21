# Part 7: Function Reference & Extensions

## Built-in Functions Reference

RuleFlow includes a comprehensive set of built-in functions organized into categories. These functions are automatically available without any additional setup and cover common mathematical, statistical, business, and utility operations.

### Math Functions

Mathematical operations and calculations.

#### Basic Math Operations

**`abs(x)`**
- **Description**: Returns the absolute value of a number
- **Parameters**: `x` (number) - Input value
- **Returns**: Absolute value
- **Example**: `abs(-5)` → `5`

**`min(...values)`**
- **Description**: Returns the smallest value from multiple numbers
- **Parameters**: `...values` (numbers) - Variable number of values
- **Returns**: Minimum value
- **Example**: `min(3, 7, 1, 9)` → `1`

**`max(...values)`**
- **Description**: Returns the largest value from multiple numbers
- **Parameters**: `...values` (numbers) - Variable number of values
- **Returns**: Maximum value
- **Example**: `max(3, 7, 1, 9)` → `9`

**`sqrt(x)`**
- **Description**: Returns the square root of a number
- **Parameters**: `x` (number) - Input value (must be non-negative)
- **Returns**: Square root value
- **Example**: `sqrt(16)` → `4`
- **Error**: Throws exception for negative numbers

#### Rounding Functions

**`round(x, precision?)`**
- **Description**: Rounds a number to specified decimal places
- **Parameters**: 
  - `x` (number) - Value to round
  - `precision` (integer, optional) - Decimal places (default: 0)
- **Returns**: Rounded value
- **Example**: `round(3.14159, 2)` → `3.14`

**`ceil(x)`**
- **Description**: Rounds a number up to the nearest integer
- **Parameters**: `x` (number) - Input value
- **Returns**: Ceiling value
- **Example**: `ceil(3.1)` → `4`

**`floor(x)`**
- **Description**: Rounds a number down to the nearest integer
- **Parameters**: `x` (number) - Input value
- **Returns**: Floor value
- **Example**: `floor(3.9)` → `3`

#### Advanced Math

**`pow(base, exponent)`**
- **Description**: Raises a number to a power
- **Parameters**: 
  - `base` (number) - Base value
  - `exponent` (number) - Power to raise to
- **Returns**: Result of base^exponent
- **Example**: `pow(2, 3)` → `8`

**`log(x, base?)`**
- **Description**: Returns the logarithm of a number
- **Parameters**: 
  - `x` (number) - Input value (must be positive)
  - `base` (number, optional) - Logarithm base (default: e)
- **Returns**: Logarithm value
- **Example**: `log(10, 10)` → `1`
- **Error**: Throws exception for non-positive numbers

**`exp(x)`**
- **Description**: Returns e raised to the power of x
- **Parameters**: `x` (number) - Exponent value
- **Returns**: e^x
- **Example**: `exp(1)` → `2.718...`

#### Trigonometric Functions

**`sin(x)`, `cos(x)`, `tan(x)`**
- **Description**: Standard trigonometric functions
- **Parameters**: `x` (number) - Angle in radians
- **Returns**: Trigonometric value
- **Example**: `sin(1.5708)` → `1` (π/2 radians = 90°)

### Statistics Functions

Functions for statistical calculations and data analysis.

**`sum(...values)`**
- **Description**: Calculates the sum of all values
- **Parameters**: `...values` (numbers) - Variable number of values
- **Returns**: Total sum
- **Example**: `sum(1, 2, 3, 4)` → `10`

**`avg(...values)`**
- **Description**: Calculates the arithmetic mean
- **Parameters**: `...values` (numbers) - Variable number of values
- **Returns**: Average value
- **Example**: `avg(2, 4, 6)` → `4`
- **Error**: Throws exception for empty set

**`count(...values)`**
- **Description**: Counts the number of values
- **Parameters**: `...values` (any) - Variable number of values
- **Returns**: Count of values
- **Example**: `count(1, 2, 3)` → `3`

**`median(...values)`**
- **Description**: Calculates the median (middle value)
- **Parameters**: `...values` (numbers) - Variable number of values
- **Returns**: Median value
- **Example**: `median(1, 3, 5)` → `3`
- **Note**: For even count, returns average of two middle values

**`variance(...values)`**
- **Description**: Calculates the population variance
- **Parameters**: `...values` (numbers) - Variable number of values (minimum 2)
- **Returns**: Variance value
- **Example**: `variance(1, 2, 3, 4, 5)` → `2`
- **Error**: Requires at least 2 values

**`stddev(...values)`**
- **Description**: Calculates the standard deviation
- **Parameters**: `...values` (numbers) - Variable number of values (minimum 2)
- **Returns**: Standard deviation
- **Example**: `stddev(1, 2, 3, 4, 5)` → `1.414...`

### Business Functions

Financial and business calculation functions.

**`percentage(part, whole)`**
- **Description**: Calculates what percentage one value is of another
- **Parameters**: 
  - `part` (number) - Numerator value
  - `whole` (number) - Denominator value (cannot be zero)
- **Returns**: Percentage value
- **Example**: `percentage(25, 100)` → `25` (25%)

**`compound_interest(principal, rate, time, compounds_per_year?)`**
- **Description**: Calculates compound interest
- **Parameters**: 
  - `principal` (number) - Initial amount
  - `rate` (number) - Interest rate (as decimal, e.g., 0.05 for 5%)
  - `time` (number) - Time period
  - `compounds_per_year` (number, optional) - Compounding frequency (default: 1)
- **Returns**: Final amount after compound interest
- **Example**: `compound_interest(1000, 0.05, 2)` → `1102.5`

**`simple_interest(principal, rate, time)`**
- **Description**: Calculates simple interest
- **Parameters**: 
  - `principal` (number) - Initial amount
  - `rate` (number) - Interest rate (as decimal)
  - `time` (number) - Time period
- **Returns**: Final amount after simple interest
- **Example**: `simple_interest(1000, 0.05, 2)` → `1100`

**`discount(original_price, discount_percent)`**
- **Description**: Calculates price after discount
- **Parameters**: 
  - `original_price` (number) - Original price
  - `discount_percent` (number) - Discount percentage (0-100)
- **Returns**: Discounted price
- **Example**: `discount(100, 20)` → `80` (20% off)

**`markup(cost, markup_percent)`**
- **Description**: Calculates price after markup
- **Parameters**: 
  - `cost` (number) - Original cost
  - `markup_percent` (number) - Markup percentage (non-negative)
- **Returns**: Price after markup
- **Example**: `markup(100, 25)` → `125` (25% markup)

**`pmt(principal, rate, periods)`**
- **Description**: Calculates loan payment amount
- **Parameters**: 
  - `principal` (number) - Loan amount
  - `rate` (number) - Interest rate per period
  - `periods` (number) - Number of payment periods
- **Returns**: Payment amount per period
- **Example**: `pmt(10000, 0.01, 12)` → `888.49` (monthly payment)

### Utility Functions

General-purpose utility functions for data manipulation and validation.

**`clamp(value, min, max)`**
- **Description**: Constrains a value within a range
- **Parameters**: 
  - `value` (number) - Input value
  - `min` (number) - Minimum allowed value
  - `max` (number) - Maximum allowed value
- **Returns**: Clamped value
- **Example**: `clamp(15, 10, 20)` → `15`, `clamp(5, 10, 20)` → `10`
- **Error**: Min cannot be greater than max

**`normalize(value, min, max)`**
- **Description**: Normalizes a value to 0-1 range
- **Parameters**: 
  - `value` (number) - Input value
  - `min` (number) - Minimum of range
  - `max` (number) - Maximum of range
- **Returns**: Normalized value (0-1)
- **Example**: `normalize(75, 0, 100)` → `0.75`
- **Error**: Min cannot equal max

**`coalesce(...values)`**
- **Description**: Returns the first non-null, non-empty, non-NaN value
- **Parameters**: `...values` (any) - Variable number of values
- **Returns**: First valid value or 0 if none found
- **Example**: `coalesce(null, "", 42, 99)` → `42`

**`if_null(value, default?)`**
- **Description**: Returns default value if input is null/empty/NaN
- **Parameters**: 
  - `value` (any) - Value to check
  - `default` (any, optional) - Default value (default: 0)
- **Returns**: Original value or default
- **Example**: `if_null(null, 100)` → `100`

#### Specialized Utility Functions

**`age_from_year(birth_year, current_year?)`**
- **Description**: Calculates age from birth year
- **Parameters**: 
  - `birth_year` (number) - Year of birth
  - `current_year` (number, optional) - Current year (default: current year)
- **Returns**: Age in years
- **Example**: `age_from_year(1990, 2024)` → `34`

**`bmi(weight_kg, height_m)`**
- **Description**: Calculates Body Mass Index
- **Parameters**: 
  - `weight_kg` (number) - Weight in kilograms (positive)
  - `height_m` (number) - Height in meters (positive)
- **Returns**: BMI value
- **Example**: `bmi(70, 1.75)` → `22.86`

**`gpa(total_points, total_credits)`**
- **Description**: Calculates Grade Point Average
- **Parameters**: 
  - `total_points` (number) - Total grade points earned
  - `total_credits` (number) - Total credit hours (positive)
- **Returns**: GPA value
- **Example**: `gpa(120, 30)` → `4.0`

**`percentile(value, min, max)`**
- **Description**: Calculates percentile rank of a value
- **Parameters**: 
  - `value` (number) - Input value
  - `min` (number) - Minimum of range
  - `max` (number) - Maximum of range
- **Returns**: Percentile (0-100)
- **Example**: `percentile(75, 0, 100)` → `75` (75th percentile)

---

## Custom Function Extensions

Beyond the built-in functions, RuleFlow supports custom function extensions through the `RuleFlowFunctionProvider` interface. These allow you to add domain-specific functions.

### Business Function Extensions

Located in `src/Functions/BusinessFunctions.php`, these provide additional business logic:

- **`is_weekend(date)`** - Check if date falls on weekend
- **`weekend_pricing(price, date, multiplier)`** - Apply weekend pricing
- **`seasonal_multiplier(date)`** - Get seasonal pricing multiplier
- **`tier_discount(tier, amount)`** - Calculate tier-based discounts
- **`business_days_between(start, end)`** - Count business days
- **`bulk_discount(quantity, unit_price)`** - Calculate bulk discounts
- **`working_hours_multiplier(datetime)`** - Apply time-based multipliers

### Math Extensions

Located in `src/Functions/MathExtensions.php`, these provide extended financial calculations:

- **`percentage_of(percent, amount)`** - Calculate percentage of amount
- **`margin(selling_price, cost)`** - Calculate profit margin
- **`tax_inclusive/exclusive(amount, rate)`** - Handle tax calculations
- **`depreciation(cost, salvage, life, years)`** - Calculate depreciation
- **`present_value/future_value(...)`** - Time value of money calculations

### Thai Locale Functions

Located in `src/Functions/ThaiLocaleFunctions.php`, these provide Thailand-specific calculations:

- **`thai_vat(amount, rate?)`** - Calculate Thai VAT (7% default)
- **`thai_withholding(amount, rate?)`** - Calculate withholding tax
- **`thai_social_security(salary, max_base?, rate?)`** - Social security calculation
- **`thai_income_tax(annual_income)`** - Progressive income tax calculation
- **`thai_business_days(start, end)`** - Business days excluding Thai holidays

### Usage in Rules

Custom functions are used the same way as built-in functions:

```json
{
  "id": "weekend_pricing_rule",
  "if": {"function": "is_weekend", "args": ["$booking_date"]},
  "then": {
    "formula": "weekend_pricing($base_price, $booking_date, 1.5)"
  },
  "else": {
    "formula": "$base_price"
  }
}
```

### Function Discovery

RuleFlow automatically discovers functions that implement `RuleFlowFunctionProvider`:

```php
// Custom functions are automatically registered
$registry = new FunctionRegistry();
$available = $registry->getAvailableFunctions();
// Returns: ['abs', 'min', ..., 'is_weekend', 'thai_vat', ...]
```

### Error Handling

All functions include comprehensive error handling:

- **Input validation** - Check parameter types and ranges
- **Domain errors** - Mathematical impossibilities (√-1, log(0), etc.)
- **Business logic errors** - Invalid percentages, negative values where inappropriate
- **Descriptive messages** - Clear error descriptions with context

Functions throw `RuleFlowException` with detailed error information for debugging.
