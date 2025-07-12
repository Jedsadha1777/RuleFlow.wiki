# ระบบจองโรงแรมด้วย RuleFlow (แก้ไขแล้ว)

## Flow การจองโรงแรม

```mermaid
graph TD
    A[🏨 เริ่มจองโรงแรม] --> B[📅 เช็ควันที่เข้า-ออก]
    B --> C[🛏️ เลือกประเภทห้อง]
    C --> D[👥 ระบุจำนวนผู้เข้าพัก]
    
    D --> E[🔍 ตรวจสอบห้องว่าง<br/>RuleFlow #1]
    E --> F{มีห้องว่าง?}
    F -->|ไม่มี| G[❌ แจ้งไม่มีห้อง]
    F -->|มี| H[💰 คำนวณราคา<br/>RuleFlow #2]
    
    H --> I[🎫 เช็คโปรโมชั่น<br/>RuleFlow #3]
    I --> J[⭐ คำนวณคะแนนสะสม<br/>RuleFlow #4]
    J --> K[🚫 ตรวจสอบนโยบายยกเลิก<br/>RuleFlow #5]
    
    K --> L[📝 สรุปการจอง]
    L --> M[💳 ชำระเงิน]
    M --> N[✅ ยืนยันการจอง]
    
    style E fill:#e1f5fe
    style H fill:#e8f5e8
    style I fill:#fff3e0
    style J fill:#fce4ec
    style K fill:#f3e5f5
```

## จุดที่ใช้ RuleFlow ในระบบจองโรงแรม

| จุดการใช้งาน | เหตุผลที่ใช้ RuleFlow | ความซับซ้อน |
|-------------|----------------------|-------------|
| **ตรวจสอบห้องว่าง** | เงื่อนไขการจองตามวันและประเภทห้อง | ⭐⭐ |
| **คำนวณราคาห้อง** | ราคาแปรผันตามฤดูกาล/วันพิเศษ | ⭐⭐⭐ |
| **ระบบโปรโมชั่น** | เงื่อนไขส่วนลดหลายแบบ | ⭐⭐⭐⭐ |
| **คะแนนสะสม** | คำนวณคะแนนตามระดับสมาชิก | ⭐⭐ |
| **นโยบายยกเลิก** | เงื่อนไขยกเลิกตามประเภทห้อง | ⭐⭐⭐ |

## 🔧 Custom Functions ที่ต้องสร้าง

```php
<?php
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
    
    // ระบุฤดูกาล
    public static function getSeason($month): string
    {
        return match(true) {
            in_array($month, [12, 1, 2]) => 'peak',      // ช่วงปีใหม่
            in_array($month, [11, 3, 4]) => 'high',      // ช่วงหนาว/ร้อน
            in_array($month, [5, 6, 7, 8]) => 'low',     // ช่วงฝน
            in_array($month, [9, 10]) => 'normal',       // ช่วงปกติ
            default => 'normal'
        };
    }
    
    // แปลงวันที่เป็นตัวเลข YYYYMMDD
    public static function dateToNumber($date): int
    {
        return (int)date('Ymd', strtotime($date));
    }
    
    // คำนวณจำนวนวันระหว่างวันที่
    public static function daysBetween($date1, $date2): int
    {
        $d1 = new DateTime($date1);
        $d2 = new DateTime($date2);
        return abs($d2->diff($d1)->days);
    }
    
    // เช็ควันทำการ (จันทร์-ศุกร์)
    public static function isBusinessDay($date): bool
    {
        $dayOfWeek = date('N', strtotime($date));
        return $dayOfWeek >= 1 && $dayOfWeek <= 5;
    }
}
?>
```

## ตัวอย่างการใช้งาน

### 1. ระบบตรวจสอบห้องว่าง (แก้ไขแล้ว)

```php
<?php
// ระบบตรวจสอบห้องว่างโรงแรม 

require_once 'src/RuleFlow.php';

$availabilityConfig = [
    'formulas' => [
        // เช็ควันหยุดสุดสัปดาห์ - ใช้ custom function
        [
            'id' => 'is_weekend_day',
            'formula' => 'is_weekend(check_in_date)', // Custom function
            'inputs' => ['check_in_date']
        ],
        
        // เช็คเทศกาลพิเศษ - ใช้ custom function
        [
            'id' => 'festival_period',
            'formula' => 'is_festival_date(check_in_date)', // Custom function
            'inputs' => ['check_in_date']
        ],
        
        // คำนวณ occupancy rate ตามประเภทห้อง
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
        
        // ปรับ occupancy ตามวัน - ใช้ built-in function
        [
            'id' => 'day_adjustment',
            'formula' => 'is_weekend_day ? 1.3 : 1.0', // Weekend +30%
            'inputs' => ['is_weekend_day']
        ],
        
        // เช็คว่าเป็นเทศกาลไหม
        [
            'id' => 'is_festival',
            'switch' => 'festival_period',
            'when' => [
                ['if' => ['op' => '!=', 'value' => 'normal'], 'result' => true]
            ],
            'default' => false
        ],
        
        // ปรับตามเทศกาล
        [
            'id' => 'festival_adjustment',
            'formula' => 'is_festival ? 1.5 : 1.0', // เทศกาล +50%
            'inputs' => ['is_festival']
        ],
        
        // คำนวณ occupancy สุดท้าย - ใช้ built-in function min
        [
            'id' => 'final_occupancy',
            'formula' => 'min(100, base_occupancy * day_adjustment * festival_adjustment)', // Built-in: min
            'inputs' => ['base_occupancy', 'day_adjustment', 'festival_adjustment']
        ],
        
        // คำนวณห้องว่าง - ใช้ built-in functions max, round
        [
            'id' => 'available_rooms',
            'formula' => 'max(0, total_rooms - round(total_rooms * final_occupancy / 100))', // Built-in: max, round
            'inputs' => ['total_rooms', 'final_occupancy']
        ],
        
        // สถานะห้องว่าง
        [
            'id' => 'availability_status',
            'switch' => 'available_rooms',
            'when' => [
                ['if' => ['op' => '>', 'value' => 10], 'result' => 'plenty'],     // มีเยอะ
                ['if' => ['op' => '>', 'value' => 5], 'result' => 'available'],   // มีบ้าง
                ['if' => ['op' => '>', 'value' => 0], 'result' => 'limited'],     // เหลือน้อย
                ['if' => ['op' => '==', 'value' => 0], 'result' => 'full']        // เต็ม
            ]
        ]
    ]
];

// Built-in Functions ที่ใช้: min(), max(), round()
// Custom Functions ที่ใช้: is_weekend(), is_festival_date()

$ruleFlow = new RuleFlow();

echo "=== ระบบตรวจสอบห้องว่างโรงแรม (แก้ไขแล้ว) ===\n\n";

foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($availabilityConfig, $booking);
    
    echo "การจอง: {$booking['booking_id']}\n";
    echo "ประเภทห้อง: {$booking['room_type']}\n";
    echo "วันเข้าพัก: {$booking['check_in_date']}\n";

    echo "วันหยุดสุดสัปดาห์: " . ($result['is_weekend_day'] ? 'ใช่' : 'ไม่') . "\n";
    echo "ช่วงเทศกาล: {$result['festival_period']}\n";
    echo "เป็นเทศกาล: " . ($result['is_festival'] ? 'ใช่' : 'ไม่') . "\n";
    
    echo "Occupancy พื้นฐาน: {$result['base_occupancy']}%\n";
    echo "ปรับตามวัน: x" . $result['day_adjustment'] . "\n";
    echo "ปรับตามเทศกาล: x" . $result['festival_adjustment'] . "\n";
    
    echo "Occupancy สุดท้าย: " . round($result['final_occupancy'], 1) . "%\n";
    echo "ห้องทั้งหมด: {$booking['total_rooms']} ห้อง\n";
    
    echo "ห้องว่าง: " . $result['available_rooms'] . " ห้อง\n";
    
    $status = match($result['availability_status']) {
        'plenty' => '✅ มีห้องเยอะ',
        'available' => '⚠️ มีห้องบ้าง', 
        'limited' => '🔶 เหลือน้อย',
        'full' => '❌ เต็มแล้ว'
    };
    echo "สถานะ: {$status}\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

### 2. ระบบคำนวณราคาห้อง (แก้ไขแล้ว)

```php
<?php
// ระบบคำนวณราคาห้องโรงแรม (แก้ไขแล้ว)

require_once 'src/RuleFlow.php';

$pricingConfig = [
    'formulas' => [
        // ราคาพื้นฐานตามประเภทห้อง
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
        
        // ตรวจสอบฤดูกาล - ใช้ custom function
        [
            'id' => 'season_type',
            'formula' => 'get_season(check_in_month)', // Custom function
            'inputs' => ['check_in_month']
        ],
        
        // คำนวณ multiplier ตามฤดูกาล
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
        
        // เช็ควันหยุดสุดสัปดาห์ - ใช้ custom function
        [
            'id' => 'is_weekend_checkin',
            'formula' => 'is_weekend(check_in_date)', // Custom function
            'inputs' => ['check_in_date']
        ],
        
        // ปรับราคาตามวันในสัปดาห์
        [
            'id' => 'weekday_multiplier',
            'formula' => 'is_weekend_checkin ? 1.3 : 1.0', // Weekend +30%
            'inputs' => ['is_weekend_checkin']
        ],
        
        // ส่วนลดการจองล่วงหน้า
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
        
        // คำนวณราคาหลังปรับฤดูกาล
        [
            'id' => 'seasonal_price',
            'formula' => 'base_price * season_multiplier * weekday_multiplier',
            'inputs' => ['base_price', 'season_multiplier', 'weekday_multiplier']
        ],
        
        // คำนวณส่วนลดรวม - ใช้ built-in function min
        [
            'id' => 'total_discount',
            'formula' => 'min(0.40, advance_booking_discount + member_discount)', // Built-in: min (จำกัดไม่เกิน 40%)
            'inputs' => ['advance_booking_discount', 'member_discount']
        ],
        
        // ราคาสุดท้ายต่อคืน
        [
            'id' => 'final_price_per_night',
            'formula' => 'seasonal_price * (1 - total_discount)',
            'inputs' => ['seasonal_price', 'total_discount']
        ]
    ]
];

// Built-in Functions ที่ใช้: min()
// Custom Functions ที่ใช้: get_season(), is_weekend()

?>
```

### 3. ระบบโปรโมชั่นพิเศษ (แก้ไขแล้ว)

```php
<?php
// ระบบโปรโมชั่นโรงแรม (แก้ไขแล้ว)

require_once 'src/RuleFlow.php';

$promotionConfig = [
    'formulas' => [
        // โปรโมชั่นตามประเภทลูกค้า
        [
            'id' => 'customer_promo',
            'switch' => 'customer_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'new_member'], 'result' => 0.30],     // สมาชิกใหม่ 30%
                ['if' => ['op' => '==', 'value' => 'returning'], 'result' => 0.15],      // สมาชิกเก่า 15%
                ['if' => ['op' => '==', 'value' => 'corporate'], 'result' => 0.25],      // บริษัท 25%
                ['if' => ['op' => '==', 'value' => 'vip'], 'result' => 0.35]             // VIP 35%
            ],
            'default' => 0.00
        ],
        
        // โบนัสตามระยะเวลาพัก
        [
            'id' => 'stay_duration_bonus',
            'rules' => [
                [
                    'var' => 'nights',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 14], 'result' => 0.20], // พัก 14+ คืน +20%
                        ['if' => ['op' => '>=', 'value' => 7], 'result' => 0.10],  // พัก 7+ คืน +10%
                        ['if' => ['op' => '>=', 'value' => 3], 'result' => 0.05],  // พัก 3+ คืน +5%
                        ['if' => ['op' => '<', 'value' => 3], 'result' => 0.00]    // พักสั้น ไม่มีโบนัส
                    ]
                ]
            ]
        ],
        
        // คำนวณโปรโมชั่นรวม (เลือกที่ดีที่สุด) - ใช้ built-in function max
        [
            'id' => 'best_customer_promo',
            'formula' => 'max(customer_promo, birthday_promo)', // Built-in: max
            'inputs' => ['customer_promo', 'birthday_promo']
        ],
        
        // รวมโปรโมชั่นทั้งหมด (แต่ไม่เกิน 50%) - ใช้ built-in function min
        [
            'id' => 'total_promotion',
            'formula' => 'min(0.50, best_customer_promo + stay_duration_bonus + best_seasonal_promo)', // Built-in: min
            'inputs' => ['best_customer_promo', 'stay_duration_bonus', 'best_seasonal_promo']
        ],
        
        // ราคาสุดท้ายหลังโปรโมชั่น
        [
            'id' => 'final_price',
            'formula' => 'original_price - discount_amount',
            'inputs' => ['original_price', 'discount_amount']
        ]
    ]
];

// Built-in Functions ที่ใช้: max(), min()
// เลือกโปรโมชั่นที่ดีที่สุด และจำกัดส่วนลดไม่เกิน 50%

?>
```

### 4. ระบบคะแนนสะสม (แก้ไขแล้ว)

```php
<?php
// ระบบคะแนนสะสมโรงแรม (แก้ไขแล้ว)

require_once 'src/RuleFlow.php';

$pointsConfig = [
    'formulas' => [
        // คะแนนพื้นฐาน (1 บาท = 1 คะแนน)
        [
            'id' => 'base_points',
            'formula' => 'total_spent',
            'inputs' => ['total_spent']
        ],
        
        // ตัวคูณตามระดับสมาชิก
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
        
        // โบนัสตามประเภทห้อง
        [
            'id' => 'room_bonus',
            'switch' => 'room_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'presidential'], 'result' => 2.0], // Presidential +100%
                ['if' => ['op' => '==', 'value' => 'suite'], 'result' => 1.5],        // Suite +50%
                ['if' => ['op' => '==', 'value' => 'deluxe'], 'result' => 1.25],      // Deluxe +25%
                ['if' => ['op' => '==', 'value' => 'standard'], 'result' => 1.0]      // Standard ปกติ
            ]
        ],
        
        // คำนวณคะแนนหลังโบนัส
        [
            'id' => 'bonus_points',
            'formula' => 'multiplied_points * room_bonus * stay_bonus * festival_bonus',
            'inputs' => ['multiplied_points', 'room_bonus', 'stay_bonus', 'festival_bonus']
        ],
        
        // คะแนนสุดท้าย (ปัดเศษลง) - ใช้ built-in function floor
        [
            'id' => 'final_points',
            'formula' => 'floor(bonus_points)', // Built-in: floor
            'inputs' => ['bonus_points']
        ]
    ]
];

// Built-in Functions ที่ใช้: floor()
// ปัดเศษลงเป็นจำนวนเต็ม

?>
```

### 5. ระบบนโยบายยกเลิก (แก้ไขแล้ว)

```php
<?php
// ระบบนโยบายยกเลิกโรงแรม (แก้ไขแล้ว)

require_once 'src/RuleFlow.php';

$cancellationConfig = [
    'formulas' => [
        // กำหนดเวลายกเลิกฟรีตามประเภทห้อง (ชั่วโมง)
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
        
        // ตรวจสอบว่าอยู่ในช่วงยกเลิกฟรีไหม
        [
            'id' => 'is_free_cancellation',
            'formula' => 'hours_before_checkin >= free_cancellation_hours ? 1 : 0',
            'inputs' => ['hours_before_checkin', 'free_cancellation_hours']
        ],
        
        // เปอร์เซ็นต์คืนเงินสุดท้าย - ใช้ built-in function min
        [
            'id' => 'final_refund_percentage',
            'formula' => 'min(1.0, refund_percentage + member_refund_bonus)', // Built-in: min
            'inputs' => ['refund_percentage', 'member_refund_bonus']
        ],
        
        // ค่าธรรมเนียมยกเลิก
        [
            'id' => 'cancellation_fee',
            'formula' => 'is_free_cancellation ? 0 : 500', // ยกเลิกฟรี หรือ 500 บาท
            'inputs' => ['is_free_cancellation']
        ],
        
        // เงินที่ได้รับคืนจริง - ใช้ built-in function max
        [
            'id' => 'net_refund',
            'formula' => 'max(0, refund_amount - cancellation_fee)', // Built-in: max
            'inputs' => ['refund_amount', 'cancellation_fee']
        ]
    ]
];

// Built-in Functions ที่ใช้: min(), max()
// จำกัดเปอร์เซ็นต์คืนเงินไม่เกิน 100% และป้องกันเงินคืนเป็นค่าติดลบ

?>
```

## 📋 สรุปการแก้ไข

### ❌ **ปัญหาที่แก้ไข:**

| ปัญหา | วิธีแก้ไข | Functions ที่ใช้ |
|-------|----------|------------------|
| **Date Comparison** | สร้าง Custom Functions | `is_weekend()`, `is_festival_date()`, `get_season()` |
| **Missing Built-ins** | ใช้ Built-in Functions ที่มีอยู่ | `min()`, `max()`, `floor()`, `round()` |
| **Complex Logic** | แยกเป็นขั้นตอนเล็กๆ | เงื่อนไข if-else และ arithmetic |

### ✅ **Custom Functions ที่สร้าง:**

```php
// HotelFunctions.php - รวม 6 functions
'is_weekend' => [self::class, 'isWeekend'],           // เช็ควันหยุดสุดสัปดาห์
'is_festival_date' => [self::class, 'isFestivalDate'], // เช็คช่วงเทศกาล
'get_season' => [self::class, 'getSeason'],           // ระบุฤดูกาล
'date_to_number' => [self::class, 'dateToNumber'],    // แปลงวันที่เป็นตัวเลข
'days_between' => [self::class, 'daysBetween'],       // คำนวณจำนวนวัน
'is_business_day' => [self::class, 'isBusinessDay']   // เช็ควันทำการ
```

### 🔧 **Built-in Functions ที่ใช้:**

| Function | การใช้งาน | ตัวอย่าง |
|----------|-----------|---------|
| **min()** | จำกัดค่าสูงสุด | `min(100, occupancy)`, `min(0.50, total_discount)` |
| **max()** | ป้องกันค่าติดลบ | `max(0, available_rooms)`, `max(0, net_refund)` |
| **floor()** | ปัดเศษลง | `floor(bonus_points)` |
| **round()** | ปัดเศษทศนิยม | `round(total_rooms * occupancy / 100)` |

## สรุปข้อดีของ RuleFlow กับระบบจองโรงแรม

### **ข้อดีหลัก**

| ด้าน | ข้อดี | ตัวอย่าง |
|------|------|----------|
| **ความซับซ้อน** | จัดการกฎที่ซับซ้อนได้ง่าย | ราคาแปรผันตามหลายปัจจัย |
| **ความยืดหยุ่น** | เปลี่ยนนโยบายได้ทันที | ปรับโปรโมชั่นตามฤดูกาล |
| **ความโปร่งใส** | เห็นการคำนวณทุกขั้นตอน | ลูกค้าเข