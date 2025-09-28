# Hotel Booking System with RuleFlow

## Hotel Booking Flow

```mermaid
graph TD
    A[🏨 Start Hotel Booking] --> B[📅 Check In-Out Dates]
    B --> C[🛏️ Select Room Type]
    C --> D[👥 Specify Number of Guests]
    
    D --> E[🔍 Check Room Availability<br/>RuleFlow #1]
    E --> F{Room Available?}
    F -->|No| G[❌ No Rooms Available]
    F -->|Yes| H[💰 Calculate Price<br/>RuleFlow #2]
    
    H --> I[🎫 Check Promotions<br/>RuleFlow #3]
    I --> J[⭐ Calculate Loyalty Points<br/>RuleFlow #4]
    J --> K[🚫 Check Cancellation Policy<br/>RuleFlow #5]
    
    K --> L[📝 Booking Summary]
    L --> M[💳 Payment]
    M --> N[✅ Booking Confirmation]
    

```

## RuleFlow Usage Points in Hotel Booking System

| Usage Point | Reason for Using RuleFlow | Complexity |
|-------------|----------------------|-------------|
| **Room Availability Check** | Booking conditions based on dates and room types | ⭐⭐ |
| **Room Price Calculation** | Price varies by season/special dates | ⭐⭐⭐ |
| **Promotion System** | Multiple discount condition types | ⭐⭐⭐⭐ |
| **Loyalty Points** | Calculate points based on membership level | ⭐⭐ |
| **Cancellation Policy** | Cancellation conditions by room type | ⭐⭐⭐ |

## Custom Functions ที่ต้องสร้าง

```php
// src/Functions/HotelFunctions.php
// Custom functions สำหรับระบบโรงแรม

class HotelFunctions implements RuleFlowFunctionProvider
{
    public static function getFunctions(): array
    {
        return [
            'is_weekend' => [self::class, 'isWeekend'],
            'is_festival_date' => [self::class, 'isFestivalDate'],
            'get_season' => [self::class, 'getSeason'],
            'date_to_number' => [self::class, 'dateToNumber'],
            'days_between' => [self::class, 'daysBetween'],
            'is_business_day' => [self::class, 'isBusinessDay']
        ];
    }
    
    public static function getInfo(): array
    {
        return [
            'name' => 'Hotel Functions',
            'version' => '1.0.0',
            'description' => 'Date and business logic functions for hotel booking system'
        ];
    }
    
    // เช็ควันหยุดสุดสัปดาห์
    public static function isWeekend($date): bool
    {
        $timestamp = strtotime($date);
        $dayOfWeek = date('N', $timestamp); // 1=Monday, 7=Sunday
        return $dayOfWeek >= 6; // Saturday or Sunday
    }
    
    // เช็คช่วงเทศกาล
    public static function isFestivalDate($date): string
    {
        $festivals = [
            ['2024-12-20', '2024-12-31', 'new_year'],
            ['2024-04-10', '2024-04-15', 'songkran'],
            ['2024-02-08', '2024-02-14', 'valentine'],
            ['2024-05-01', '2024-05-15', 'may_holidays'],
            ['2024-10-01', '2024-10-07', 'october_holidays']
        ];
        
        $checkDate = strtotime($date);
        foreach ($festivals as [$start, $end, $name]) {
            if ($checkDate >= strtotime($start) && $checkDate <= strtotime($end)) {
                return $name;
            }
        }
        return 'normal';
    }
    
    // Determine season
    public static function getSeason($month): string
    {
        return match(true) {
            in_array($month, [12, 1, 2]) => 'peak',      // New Year period
            in_array($month, [11, 3, 4]) => 'high',      // Cool/Hot season
            in_array($month, [5, 6, 7, 8]) => 'low',     // Rainy season
            in_array($month, [9, 10]) => 'normal',       // Normal period
            default => 'normal'
        };
    }
    
    // Convert date to number YYYYMMDD
    public static function dateToNumber($date): int
    {
        return (int)date('Ymd', strtotime($date));
    }
    
    // Calculate days between dates
    public static function daysBetween($date1, $date2): int
    {
        $d1 = new DateTime($date1);
        $d2 = new DateTime($date2);
        return abs($d2->diff($d1)->days);
    }
    
    // Check business days (Monday-Friday)
    public static function isBusinessDay($date): bool
    {
        $dayOfWeek = date('N', strtotime($date));
        return $dayOfWeek >= 1 && $dayOfWeek <= 5;
    }
}
```

## Usage Examples

### 1. Room Availability Check System

```mermaid
graph TD
    A[Check Room Availability] --> B{Room Type?}
    B -->|Standard| C[Check Standard Rooms]
    B -->|Deluxe| D[Check Deluxe Rooms]
    B -->|Suite| E[Check Suite Rooms]
    
    C --> F{Check-in Day?}
    D --> F
    E --> F
    
    F -->|Weekday| G[80% Occupancy]
    F -->|Weekend| H[20% Available]
    F -->|Festival| I[5% Available]
    
    G --> J[Show Available Rooms]
    H --> J
    I --> J
    

```

```php
// Hotel Room Availability Check System 

require_once 'src/RuleFlow.php';

$availabilityConfig = [
    'formulas' => [
        // Check weekend days - using custom function
        [
            'id' => 'is_weekend_day',
            'formula' => 'is_weekend(check_in_date)', // Custom function
            'inputs' => ['check_in_date']
        ],
        
        // Check special festivals - using custom function
        [
            'id' => 'festival_period',
            'formula' => 'is_festival_date(check_in_date)', // Custom function
            'inputs' => ['check_in_date']
        ],
        
        // Calculate base occupancy by room type
        [
            'id' => 'base_occupancy',
            'rules' => [
                [
                    'var' => 'room_type',
                    'ranges' => [
                        ['if' => ['op' => '==', 'value' => 'standard'], 'result' => 85], // Standard ติดเร็วที่สุด
                        ['if' => ['op' => '==', 'value' => 'deluxe'], 'result' => 70],   // Deluxe ปานกลาง
                        ['if' => ['op' => '==', 'value' => 'suite'], 'result' => 50]     // Suite ติดช้าที่สุด
                    ]
                ]
            ]
        ],
        
        // Adjust occupancy by day - using built-in function
        [
            "id": "day_adjustment",
            "switch": "is_weekend_day",
            "when": [
                ["if": {"op": "==", "value": true}, "result": 1.3] // Weekend +30%
            ],
            "default": 1.0
        ]
        
        // Check if festival period
        [
            'id' => 'is_festival',
            'switch' => 'festival_period',
            'when' => [
                ['if' => ['op' => '!=', 'value' => 'normal'], 'result' => true]
            ],
            'default' => false
        ],
        
        // Festival adjustment
        [
            'id' => 'festival_adjustment',
            'formula' => 'is_festival ? 1.5 : 1.0', // เทศกาล +50%
            'inputs' => ['is_festival']
        ],
        
        // Calculate final occupancy - using built-in function min
        [
            'id' => 'final_occupancy',
            'formula' => 'min(100, base_occupancy * day_adjustment * festival_adjustment)', // Built-in: min
            'inputs' => ['base_occupancy', 'day_adjustment', 'festival_adjustment']
        ],
        
        // Calculate available rooms - using built-in functions max, round
        [
            'id' => 'available_rooms',
            'formula' => 'max(0, total_rooms - round(total_rooms * final_occupancy / 100))', // Built-in: max, round
            'inputs' => ['total_rooms', 'final_occupancy']
        ],
        
        // Availability status
        [
            'id' => 'availability_status',
            'switch' => 'available_rooms',
            'when' => [
                ['if' => ['op' => '>', 'value' => 10], 'result' => 'plenty'],     // Many available
                ['if' => ['op' => '>', 'value' => 5], 'result' => 'available'],   // Some available
                ['if' => ['op' => '>', 'value' => 0], 'result' => 'limited'],     // Few remaining
                ['if' => ['op' => '==', 'value' => 0], 'result' => 'full']        // Fully booked
            ]
        ]
    ]
];

// Built-in Functions ที่ใช้: min(), max(), round()
// Custom Functions ที่ใช้: is_weekend(), is_festival_date()

$ruleFlow = new RuleFlow();

echo "=== ระบบตรวจสอบห้องว่างโรงแรม ===\n\n";


foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($availabilityConfig, $booking);
    
    echo "Booking: {$booking['booking_id']}\n";
    echo "Room Type: {$booking['room_type']}\n";
    echo "Check-in Date: {$booking['check_in_date']}\n";

    echo "Weekend: " . ($result['is_weekend_day'] ? 'Yes' : 'No') . "\n";
    echo "Festival Period: {$result['festival_period']}\n";
    echo "Is Festival: " . ($result['is_festival'] ? 'Yes' : 'No') . "\n";
    
    echo "Base Occupancy: {$result['base_occupancy']}%\n";
    echo "Day Adjustment: x" . $result['day_adjustment'] . "\n";
    echo "Festival Adjustment: x" . $result['festival_adjustment'] . "\n";
    
    echo "Final Occupancy: " . round($result['final_occupancy'], 1) . "%\n";
    echo "Total Rooms: {$booking['total_rooms']} rooms\n";
    
    echo "Available Rooms: " . $result['available_rooms'] . " rooms\n";
    
    $status = match($result['availability_status']) {
        'plenty' => '✅ Many rooms available',
        'available' => '⚠️ Some rooms available', 
        'limited' => '🔶 Few remaining',
        'full' => '❌ Fully booked'
    };
    echo "Status: {$status}\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
```

### 2. Room Price Calculation System

```mermaid
graph TD
    A[Calculate Room Price] --> B[Base Price]
    B --> C{Room Type?}
    C -->|Standard| D[1,500 THB]
    C -->|Deluxe| E[3,000 THB]
    C -->|Suite| F[8,000 THB]
    
    D --> G{Season?}
    E --> G
    F --> G
    
    G -->|High Season| H[+50%]
    G -->|Low Season| I[-20%]
    G -->|Peak Season| J[+100%]
    
    H --> K[Calculate Total Price]
    I --> K
    J --> K
    

```

```php
<?php
// Hotel Room Pricing System


require_once 'src/RuleFlow.php';

$pricingConfig = [
    'formulas' => [
        // Base price by room type
        [
            'id' => 'base_price',
            'switch' => 'room_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'standard'], 'result' => 1500],
                ['if' => ['op' => '==', 'value' => 'deluxe'], 'result' => 3000],
                ['if' => ['op' => '==', 'value' => 'suite'], 'result' => 8000],
                ['if' => ['op' => '==', 'value' => 'presidential'], 'result' => 15000]
            ],
            'default' => 1500
        ],
        
        // Check season - using custom function
        [
            'id' => 'season_type',
            'formula' => 'get_season(check_in_month)', // Custom function
            'inputs' => ['check_in_month']
        ],
        
        // Calculate season multiplier
        [
            'id' => 'season_multiplier',
            'switch' => 'season_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'peak'], 'result' => 2.0],     // Peak +100%
                ['if' => ['op' => '==', 'value' => 'high'], 'result' => 1.5],     // High +50%
                ['if' => ['op' => '==', 'value' => 'normal'], 'result' => 1.0],   // Normal
                ['if' => ['op' => '==', 'value' => 'low'], 'result' => 0.8]       // Low -20%
            ]
        ],
        
        // Check weekend - using custom function
        [
            'id' => 'is_weekend_checkin',
            'formula' => 'is_weekend(check_in_date)', // Custom function
            'inputs' => ['check_in_date']
        ],
        
        // Adjust price by day of week
        [
            'id' => 'weekday_multiplier',
            'formula' => 'is_weekend_checkin ? 1.3 : 1.0', // Weekend +30%
            'inputs' => ['is_weekend_checkin']
        ],
        
        // Early booking discount
        [
            'id' => 'advance_booking_discount',
            'rules' => [
                [
                    'var' => 'days_in_advance',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 60], 'result' => 0.15], // จอง 60+ วัน ลด 15%
                        ['if' => ['op' => '>=', 'value' => 30], 'result' => 0.10], // จอง 30+ วัน ลด 10%
                        ['if' => ['op' => '>=', 'value' => 14], 'result' => 0.05], // จอง 14+ วัน ลด 5%
                        ['if' => ['op' => '<', 'value' => 14], 'result' => 0.00]   // จองใกล้ๆ ไม่ลด
                    ]
                ]
            ]
        ],
        
        // Calculate price after seasonal adjustment
        [
            'id' => 'seasonal_price',
            'formula' => 'base_price * season_multiplier * weekday_multiplier',
            'inputs' => ['base_price', 'season_multiplier', 'weekday_multiplier']
        ],
        
        // Calculate total discount - using built-in function min
        [
            'id' => 'total_discount',
            'formula' => 'min(0.40, advance_booking_discount + member_discount)', // Built-in: min (จำกัดไม่เกิน 40%)
            'inputs' => ['advance_booking_discount', 'member_discount']
        ],
        
        // Final price per night
        [
            'id' => 'final_price_per_night',
            'formula' => 'seasonal_price * (1 - total_discount)',
            'inputs' => ['seasonal_price', 'total_discount']
        ]
    ]
];

// Built-in Functions ที่ใช้: min()
// Custom Functions ที่ใช้: get_season(), is_weekend()

// Sample booking data
$bookings = [
    [
        'booking_id' => 'BK001',
        'room_type' => 'deluxe',
        'check_in_month' => 12, // December (Peak)
        'check_in_date' => '2024-12-28', // Saturday
        'days_in_advance' => 45,
        'member_level' => 'gold',
        'nights' => 3,
        'rooms' => 2
    ],
    [
        'booking_id' => 'BK002',
        'room_type' => 'standard',
        'check_in_month' => 6, // June (Low)
        'check_in_date' => '2024-06-18', // Tuesday
        'days_in_advance' => 7,
        'member_level' => null,
        'nights' => 2,
        'rooms' => 1
    ],
    [
        'booking_id' => 'BK003',
        'room_type' => 'suite',
        'check_in_month' => 11, // November (High)
        'check_in_date' => '2024-11-16', // Saturday
        'days_in_advance' => 90,
        'member_level' => 'platinum',
        'nights' => 5,
        'rooms' => 1
    ]
];

$ruleFlow = new RuleFlow();

echo "=== Hotel Room Pricing System ===\n\n";

foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($pricingConfig, $booking);
    
    echo "Booking: {$booking['booking_id']}\n";
    echo "Room Type: {$booking['room_type']}\n";
    echo "Check-in Date: {$booking['check_in_date']}\n";
    echo "Base Price: " . number_format($result['base_price']) . " THB/night\n";
    
    // Comment: using custom function 'get_season'
    echo "Season: {$result['season_type']} (x{$result['season_multiplier']})\n";
    
    // Comment: using custom function 'is_weekend'
    echo "Weekend: " . ($result['is_weekend_checkin'] ? 'Yes' : 'No') . " (x{$result['weekday_multiplier']})\n";
    
    echo "Seasonal Price: " . number_format($result['seasonal_price']) . " THB/night\n";
    echo "Early Booking Discount: " . ($result['advance_booking_discount'] * 100) . "% ({$booking['days_in_advance']} days)\n";
    echo "Member Discount: " . ($result['member_discount'] * 100) . "% (" . ($booking['member_level'] ?? 'Non-member') . ")\n";
    
    // Comment: using built-in function 'min'
    echo "Total Discount: " . ($result['total_discount'] * 100) . "% (max 40%)\n";
    
    echo "Final Price/night: " . number_format($result['final_price_per_night']) . " THB\n";
    echo "Duration: {$booking['nights']} nights x {$booking['rooms']} rooms\n";
    echo "💰 Total Price: " . number_format($result['total_price']) . " THB\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}

```

### 3. Special Promotion System

```mermaid
graph TD
    A[Check Promotions] --> B{Customer Type?}
    B -->|New Member| C[Welcome 30%]
    B -->|Returning| D[Loyalty 15%]
    B -->|Corporate| E[Business 25%]
    
    C --> F{Number of Nights?}
    D --> F  
    E --> F
    
    F -->|≥7 nights| G[Long Stay +10%]
    F -->|3-6 nights| H[Weekend +5%]
    F -->|<3 nights| I[No Bonus]
    
    G --> J[Combine Promotions]
    H --> J
    I --> J
    

```

```php
<?php
// Hotel Promotion System

require_once 'src/RuleFlow.php';

$promotionConfig = [
    'formulas' => [
        // Customer type promotions
        [
            'id' => 'customer_promo',
            'switch' => 'customer_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'new_member'], 'result' => 0.30],     // New member 30%
                ['if' => ['op' => '==', 'value' => 'returning'], 'result' => 0.15],      // Returning 15%
                ['if' => ['op' => '==', 'value' => 'corporate'], 'result' => 0.25],      // Corporate 25%
                ['if' => ['op' => '==', 'value' => 'vip'], 'result' => 0.35]             // VIP 35%
            ],
            'default' => 0.00
        ],
        
        // Stay duration bonus
        [
            'id' => 'stay_duration_bonus',
            'rules' => [
                [
                    'var' => 'nights',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 14], 'result' => 0.20], // Stay 14+ nights +20%
                        ['if' => ['op' => '>=', 'value' => 7], 'result' => 0.10],  // Stay 7+ nights +10%
                        ['if' => ['op' => '>=', 'value' => 3], 'result' => 0.05],  // Stay 3+ nights +5%
                        ['if' => ['op' => '<', 'value' => 3], 'result' => 0.00]    // Short stay no bonus
                    ]
                ]
            ]
        ],
        
        // Calculate best customer promotion (choose the best) - using built-in function max
        [
            'id' => 'best_customer_promo',
            'formula' => 'max(customer_promo, birthday_promo)', // Built-in: max
            'inputs' => ['customer_promo', 'birthday_promo']
        ],
        
        // Combine all promotions (max 50%) - using built-in function min
        [
            'id' => 'total_promotion',
            'formula' => 'min(0.50, best_customer_promo + stay_duration_bonus + best_seasonal_promo)', // Built-in: min
            'inputs' => ['best_customer_promo', 'stay_duration_bonus', 'best_seasonal_promo']
        ],
        
        // Final price after promotions
        [
            'id' => 'final_price',
            'formula' => 'original_price - discount_amount',
            'inputs' => ['original_price', 'discount_amount']
        ]
    ]
];

// Sample booking data
$bookings = [
    [
        'booking_id' => 'BK001',
        'customer_type' => 'new_member',
        'nights' => 5,
        'is_birthday_month' => false,
        'festival_period' => 'valentine',
        'check_in_month' => 2,
        'original_price' => 15000
    ],
    [
        'booking_id' => 'BK002',
        'customer_type' => 'returning',
        'nights' => 10,
        'is_birthday_month' => true,
        'festival_period' => null,
        'check_in_month' => 6,
        'original_price' => 24000
    ],
    [
        'booking_id' => 'BK003',
        'customer_type' => 'corporate',
        'nights' => 2,
        'is_birthday_month' => false,
        'festival_period' => 'anniversary',
        'check_in_month' => 11,
        'original_price' => 8000
    ]
];

$ruleFlow = new RuleFlow();

echo "=== Hotel Room Pricing System ===\n\n";

foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($pricingConfig, $booking);
    
    echo "Booking: {$booking['booking_id']}\n";
    echo "Room Type: {$booking['room_type']}\n";
    echo "Check-in Date: {$booking['check_in_date']}\n";
    echo "Base Price: " . number_format($result['base_price']) . " THB/night\n";
    
    // Comment: using custom function 'get_season'
    echo "Season: {$result['season_type']} (x{$result['season_multiplier']})\n";
    
    // Comment: using custom function 'is_weekend'
    echo "Weekend: " . ($result['is_weekend_checkin'] ? 'Yes' : 'No') . " (x{$result['weekday_multiplier']})\n";
    
    echo "Seasonal Price: " . number_format($result['seasonal_price']) . " THB/night\n";
    echo "Early Booking Discount: " . ($result['advance_booking_discount'] * 100) . "% ({$booking['days_in_advance']} days)\n";
    echo "Member Discount: " . ($result['member_discount'] * 100) . "% (" . ($booking['member_level'] ?? 'Non-member') . ")\n";
    
    // Comment: using built-in function 'min'
    echo "Total Discount: " . ($result['total_discount'] * 100) . "% (max 40%)\n";
    
    echo "Final Price/night: " . number_format($result['final_price_per_night']) . " THB\n";
    echo "Duration: {$booking['nights']} nights x {$booking['rooms']} rooms\n";
    echo "💰 Total Price: " . number_format($result['total_price']) . " THB\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

### 4. Loyalty Points System

```mermaid
graph TD
    A[Calculate Points] --> B{Membership Level?}
    B -->|Bronze| C[1x Points]
    B -->|Silver| D[1.5x Points]
    B -->|Gold| E[2x Points]
    B -->|Platinum| F[3x Points]
    
    C --> G[Base Points<br/>1 THB = 1 Point]
    D --> G
    E --> G
    F --> G
    
    G --> H{Room Type?}
    H -->|Suite| I[Bonus 50%]
    H -->|Deluxe| J[Bonus 25%]
    H -->|Standard| K[No Bonus]
    
    I --> L[Final Points]
    J --> L
    K --> L
    

```

```php

require_once 'src/RuleFlow.php';

$pointsConfig = [
    'formulas' => [
        // Base points (1 THB = 1 point)
        [
            'id' => 'base_points',
            'formula' => 'total_spent',
            'inputs' => ['total_spent']
        ],
        
        // Membership level multiplier
        [
            'id' => 'member_multiplier',
            'switch' => 'member_level',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'platinum'], 'result' => 3.0],  // Platinum 3x
                ['if' => ['op' => '==', 'value' => 'gold'], 'result' => 2.0],      // Gold 2x
                ['if' => ['op' => '==', 'value' => 'silver'], 'result' => 1.5],    // Silver 1.5x
                ['if' => ['op' => '==', 'value' => 'bronze'], 'result' => 1.0]     // Bronze 1x
            ],
            'default' => 1.0
        ],
        
        // Room type bonus
        [
            'id' => 'room_bonus',
            'switch' => 'room_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'presidential'], 'result' => 2.0], // Presidential +100%
                ['if' => ['op' => '==', 'value' => 'suite'], 'result' => 1.5],        // Suite +50%
                ['if' => ['op' => '==', 'value' => 'deluxe'], 'result' => 1.25],      // Deluxe +25%
                ['if' => ['op' => '==', 'value' => 'standard'], 'result' => 1.0]      // Standard normal
            ]
        ],
        
        // Calculate bonus points
        [
            'id' => 'bonus_points',
            'formula' => 'multiplied_points * room_bonus * stay_bonus * festival_bonus',
            'inputs' => ['multiplied_points', 'room_bonus', 'stay_bonus', 'festival_bonus']
        ],
        
        // Final points (rounded down) - using built-in function floor
        [
            'id' => 'final_points',
            'formula' => 'floor(bonus_points)', // Built-in: floor
            'inputs' => ['bonus_points']
        ]
    ]
];

// Built-in Functions used: floor()
// Round down to whole number

// Sample booking data
$bookings = [
    [
        'booking_id' => 'BK001',
        'member_level' => 'gold',
        'room_type' => 'suite',
        'nights' => 8,
        'total_spent' => 45000,
        'is_festival' => true
    ],
    [
        'booking_id' => 'BK002',
        'member_level' => 'silver',
        'room_type' => 'standard',
        'nights' => 3,
        'total_spent' => 12000,
        'is_festival' => false
    ],
    [
        'booking_id' => 'BK003',
        'member_level' => 'platinum',
        'room_type' => 'presidential',
        'nights' => 15,
        'total_spent' => 180000,
        'is_festival' => false
    ]
];

$ruleFlow = new RuleFlow();

echo "=== Hotel Loyalty Points System ===\n\n";

foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($pointsConfig, $booking);
    
    echo "การจอง: {$booking['booking_id']}\n";
    echo "ระดับสมาชิก: {$booking['member_level']}\n";
    echo "ประเภทห้อง: {$booking['room_type']}\n";
    echo "จำนวนคืน: {$booking['nights']} คืน\n";
    echo "ยอดใช้จ่าย: " . number_format($booking['total_spent']) . " บาท\n\n";
    
    echo "การคำนวณคะแนน:\n";
    echo "• คะแนนพื้นฐาน: " . number_format($result['base_points']) . " คะแนน\n";
    echo "• ตัวคูณสมาชิก: x{$result['member_multiplier']}\n";
    echo "• โบนัสห้อง: x{$result['room_bonus']}\n";
    echo "• โบนัสระยะพัก: x{$result['stay_bonus']}\n";
    echo "• โบนัสเทศกาล: x{$result['festival_bonus']}\n";
    
    // Comment: using built-in function 'floor'
    echo "🎉 Points Earned: " . number_format($result['final_points']) . " คะแนน (ปัดเศษลง)\n";
    
    if ($result['points_expiry'] > 0) {
        echo "⏰ Points expire in: {$result['points_expiry']} เดือน\n";
    } else {
        echo "♾️ Points never expire\n";
    }
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}

?>
```

### 5. Cancellation Policy System

```mermaid
graph TD
    A[Cancellation Policy] --> B{Room Type?}
    B -->|Standard/Deluxe| C[Cancel within 24hrs]
    B -->|Suite| D[Cancel within 48hrs]
    B -->|Presidential| E[Cancel within 72hrs]
    
    C --> F{Time before check-in?}
    D --> F
    E --> F
    
    F -->|Past deadline| G[No refund]
    F -->|Within deadline| H[100% refund]
    F -->|7+ days advance| I[100% refund]
    
    G --> J[Show Policy]
    H --> J
    I --> J
    

```

```php
require_once 'src/RuleFlow.php';

$cancellationConfig = [
    'formulas' => [
        // Free cancellation hours by room type
        [
            'id' => 'free_cancellation_hours',
            'switch' => 'room_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'standard'], 'result' => 24],        // Standard 24 ชม.
                ['if' => ['op' => '==', 'value' => 'deluxe'], 'result' => 24],          // Deluxe 24 ชม.
                ['if' => ['op' => '==', 'value' => 'suite'], 'result' => 48],           // Suite 48 ชม.
                ['if' => ['op' => '==', 'value' => 'presidential'], 'result' => 72]     // Presidential 72 ชม.
            ],
            'default' => 24
        ],
        
        // Check if within free cancellation period 
        [
            'id' => 'is_free_cancellation',
            'switch' => 'trigger', // Requires switch variable
            'when' => [
                [
                    'if' => ['op' => '>=', 'var' => 'hours_before_checkin', 'value' => '$free_cancellation_hours'],
                    'result' => true
                ]
            ],
            'default' => false
        ],
        
        // Calculate refund percentage by time period
        [
            'id' => 'refund_percentage',
            'rules' => [
                [
                    'var' => 'hours_before_checkin',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 168], 'result' => 1.0],   // 7+ days 100% refund
                        ['if' => ['op' => '>=', 'value' => 72], 'result' => 0.8],    // 3-7 days 80% refund
                        ['if' => ['op' => '>=', 'value' => 48], 'result' => 0.6],    // 2-3 days 60% refund
                        ['if' => ['op' => '>=', 'value' => 24], 'result' => 0.4],    // 1-2 days 40% refund
                        ['if' => ['op' => '>=', 'value' => 12], 'result' => 0.2],    // 12-24 hrs 20% refund
                        ['if' => ['op' => '<', 'value' => 12], 'result' => 0.0]      // <12 hrs no refund
                    ]
                ]
            ]
        ],
        
        // Adjust percentage by membership level
        [
            'id' => 'member_refund_bonus',
            'switch' => 'member_level',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'platinum'], 'result' => 0.1],  // Platinum +10%
                ['if' => ['op' => '==', 'value' => 'gold'], 'result' => 0.05],     // Gold +5%
                ['if' => ['op' => '==', 'value' => 'silver'], 'result' => 0.02]    // Silver +2%
            ],
            'default' => 0.0
        ],
        
        // Final refund percentage - using built-in function min
        [
            'id' => 'final_refund_percentage',
            'formula' => 'min(1.0, refund_percentage + member_refund_bonus)', // Built-in: min
            'inputs' => ['refund_percentage', 'member_refund_bonus']
        ],
        
        // Refund amount
        [
            'id' => 'refund_amount',
            'formula' => 'booking_amount * final_refund_percentage',
            'inputs' => ['booking_amount', 'final_refund_percentage']
        ],
        
        // Cancellation fee  
        [
            'id' => 'cancellation_fee',
            'switch' => 'is_free_cancellation',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 0]  // ยกเลิกฟรี
            ],
            'default' => 500 // 500 THB fee
        ],
        
        // Net refund amount - using built-in function max
        [
            'id' => 'net_refund',
            'formula' => 'max(0, refund_amount - cancellation_fee)', // Built-in: max
            'inputs' => ['refund_amount', 'cancellation_fee']
        ],
        
        // Cancellation status
        [
            'id' => 'cancellation_status',
            'switch' => 'final_refund_percentage',
            'when' => [
                ['if' => ['op' => '>=', 'value' => 1.0], 'result' => 'full_refund'],      // Full refund
                ['if' => ['op' => '>', 'value' => 0.5], 'result' => 'partial_refund'],    // Partial refund
                ['if' => ['op' => '>', 'value' => 0.0], 'result' => 'minimal_refund'],    // Minimal refund
                ['if' => ['op' => '==', 'value' => 0.0], 'result' => 'no_refund']         // No refund
            ]
        ]
    ]
];

// Sample cancellation data - added trigger field
$cancellations = [
    [
        'booking_id' => 'BK001',
        'room_type' => 'suite',
        'hours_before_checkin' => 36, // 36 hrs before check-in
        'member_level' => 'gold',
        'booking_amount' => 25000,
        'trigger' => 'check' // Added trigger for switch
    ],
    [
        'booking_id' => 'BK002',
        'room_type' => 'standard',
        'hours_before_checkin' => 200, // 200 hrs (8+ days)
        'member_level' => 'silver',
        'booking_amount' => 8000,
        'trigger' => 'check'
    ],
    [
        'booking_id' => 'BK003',
        'room_type' => 'presidential',
        'hours_before_checkin' => 10, // 10 hrs before check-in
        'member_level' => 'platinum',
        'booking_amount' => 50000,
        'trigger' => 'check'
    ]
];

$ruleFlow = new RuleFlow();

echo "=== Hotel Cancellation Policy System ===\n\n";

foreach ($cancellations as $cancellation) {
    $result = $ruleFlow->evaluate($cancellationConfig, $cancellation);
    
    echo "Cancellation: {$cancellation['booking_id']}\n";
    echo "Room Type: {$cancellation['room_type']}\n";
    echo "Hours before check-in: {$cancellation['hours_before_checkin']} hours\n";
    echo "Membership Level: {$cancellation['member_level']}\n";
    echo "Booking Amount: " . number_format($cancellation['booking_amount']) . " THB\n\n";
    
    echo "Cancellation Policy:\n";
    echo "• Free cancellation within: {$result['free_cancellation_hours']} hours\n";
    echo "• Within free period: " . ($result['is_free_cancellation'] ? 'Yes' : 'No') . "\n";
    echo "• Base refund percentage: " . ($result['refund_percentage'] * 100) . "%\n";
    echo "• Member bonus: +" . ($result['member_refund_bonus'] * 100) . "%\n";
    
    // Comment: using built-in function 'min'
    echo "• Final refund percentage: " . ($result['final_refund_percentage'] * 100) . "% (max 100%)\n";
    
    echo "• Cancellation fee: " . number_format($result['cancellation_fee']) . " THB\n";
    
    $status = match($result['cancellation_status']) {
        'full_refund' => '✅ Full refund',
        'partial_refund' => '⚠️ Partial refund',
        'minimal_refund' => '🔶 Minimal refund',
        'no_refund' => '❌ No refund'
    };
    echo "Status: {$status}\n";
    
    // Comment: using built-in function 'max'
    echo "💰 Net refund amount: " . number_format($result['net_refund']) . " THB (prevents negative values)\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}

// Built-in Functions used: min(), max()
// min() - limits refund percentage to max 100%
// max() - prevents negative refund amounts
?>
```

## Edge Cases & Additional Scenarios

### **Essential Additions for Production**

These scenarios occur frequently in real hotel operations and should be implemented to make the system production-ready.

#### 1. Guest Count Validation & Extra Bed Charges

**Problem:** Room types have standard guest limits, but customers often exceed capacity requiring extra bed fees.

```mermaid
graph TD
    A[Guest Count Check] --> B{Guests > Room Capacity?}
    B -->|No| C[Normal Price]
    B -->|Yes| D[Calculate Extra Bed Fee]
    D --> E[800 THB per extra guest/night]
    C --> F[Add to Total Price]
    E --> F
```

```php
// Add to Room Pricing System (RuleFlow #2)

[
    'id' => 'max_guests_per_room',
    'switch' => 'room_type',
    'when' => [
        ['if' => ['op' => '==', 'value' => 'standard'], 'result' => 2],     // Standard: 2 guests
        ['if' => ['op' => '==', 'value' => 'deluxe'], 'result' => 3],       // Deluxe: 3 guests  
        ['if' => ['op' => '==', 'value' => 'suite'], 'result' => 4],        // Suite: 4 guests
        ['if' => ['op' => '==', 'value' => 'presidential'], 'result' => 6]  // Presidential: 6 guests
    ],
    'default' => 2
],

[
    'id' => 'extra_guests_count',
    'formula' => 'max(0, guest_count - max_guests_per_room)', // Built-in: max
    'inputs' => ['guest_count', 'max_guests_per_room']
],

[
    'id' => 'total_extra_bed_fee',
    'formula' => 'extra_guests_count * 800 * nights', // 800 THB per extra guest per night
    'inputs' => ['extra_guests_count', 'nights']
]

// Built-in Functions used: max()
```

#### 2. Tax & Service Charge Calculations

**Problem:** All hotel bookings must include mandatory taxes and service charges by law.

```mermaid
graph TD
    A[Room Price + Extra Fees] --> B[Subtotal]
    B --> C[+ Service Charge 10%]
    C --> D[+ VAT 7%]
    D --> E[Grand Total]
```

```php
// Add to Room Pricing System (RuleFlow #2) - Final calculations

[
    'id' => 'subtotal_before_tax',
    'formula' => '(final_price_per_night * nights * rooms) + total_extra_bed_fee',
    'inputs' => ['final_price_per_night', 'nights', 'rooms', 'total_extra_bed_fee']
],

[
    'id' => 'service_charge',
    'formula' => 'subtotal_before_tax * 0.10', // 10% service charge
    'inputs' => ['subtotal_before_tax']
],

[
    'id' => 'subtotal_with_service',
    'formula' => 'subtotal_before_tax + service_charge',
    'inputs' => ['subtotal_before_tax', 'service_charge']
],

[
    'id' => 'vat_amount',
    'formula' => 'subtotal_with_service * 0.07', // 7% VAT
    'inputs' => ['subtotal_with_service']
],

[
    'id' => 'grand_total',
    'formula' => 'subtotal_with_service + vat_amount',
    'inputs' => ['subtotal_with_service', 'vat_amount']
]
```

### **Optional Enhancements**

#### 3. Early Check-in & Late Check-out Fees

```php
[
    'id' => 'early_checkin_fee',
    'switch' => 'is_early_checkin',
    'when' => [
        ['if' => ['op' => '==', 'value' => true], 'result' => '$base_price * 0.5'] // 50% of room rate
    ],
    'default' => 0
],

[
    'id' => 'late_checkout_fee',
    'switch' => 'is_late_checkout', 
    'when' => [
        ['if' => ['op' => '==', 'value' => true], 'result' => '$base_price * 0.3'] // 30% of room rate
    ],
    'default' => 0
]
```

#### 4. Channel-based Pricing

```php
[
    'id' => 'channel_multiplier',
    'switch' => 'booking_channel',
    'when' => [
        ['if' => ['op' => '==', 'value' => 'direct_website'], 'result' => 0.95],    // 5% discount
        ['if' => ['op' => '==', 'value' => 'booking_com'], 'result' => 1.15],      // 15% markup
        ['if' => ['op' => '==', 'value' => 'corporate'], 'result' => 0.85]         // 15% discount
    ],
    'default' => 1.0
]
```

### **Enhanced Complete Example**

```php
// Enhanced booking with edge cases
$complexBooking = [
    'booking_id' => 'BK004',
    'room_type' => 'deluxe',
    'guest_count' => 4, // Exceeds deluxe capacity of 3
    'nights' => 3,
    'rooms' => 2,
    'check_in_date' => '2024-12-25',
    'member_level' => 'gold'
];

echo "=== Enhanced Hotel Pricing with Edge Cases ===\n";
$result = $ruleFlow->evaluate($enhancedPricingConfig, $complexBooking);

echo "Guest Count: {$complexBooking['guest_count']} (Max: {$result['max_guests_per_room']})\n";
echo "Extra Bed Charges: " . number_format($result['total_extra_bed_fee']) . " THB\n";
echo "Subtotal: " . number_format($result['subtotal_before_tax']) . " THB\n";
echo "Service Charge (10%): " . number_format($result['service_charge']) . " THB\n";  
echo "VAT (7%): " . number_format($result['vat_amount']) . " THB\n";
echo "💰 Grand Total: " . number_format($result['grand_total']) . " THB\n";
```

## Summary of RuleFlow Benefits for Hotel Booking System

### **Key Advantages**

| Aspect | Benefit | Example |
|------|------|----------|
| **Complexity** | Handles complex rules easily | Price varies by multiple factors |
| **Flexibility** | Change policies instantly | Adjust promotions by season |
| **Transparency** | See every calculation step | Customer understands discount reasons |
| **Management** | Business users can modify | Revenue Manager adjusts prices |
| **Accuracy** | Calculates correctly every time | No calculation errors |

### **Real-world Applications**

- **Revenue Management** - Adjust pricing based on demand and supply
- **Customer Segmentation** - Group customers and provide special benefits
- **Inventory Control** - Manage room availability dynamically
- **Loyalty Program** - Calculate points and benefits
- **Risk Management** - Fair cancellation policies

### **Future Extensions**

- **Personalized Offers** - Individual customer offers
- **Group Booking** - Special rules for group bookings
- **Channel Management** - Different prices by booking channel
- **Dynamic Packages** - Packages that change based on demand

RuleFlow makes hotel booking systems flexible, able to respond quickly to market changes, and creates great customer experiences! 🌟