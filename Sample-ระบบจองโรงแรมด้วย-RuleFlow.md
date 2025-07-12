# ระบบจองโรงแรมด้วย RuleFlow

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

## ตัวอย่างการใช้งาน

### 1. ระบบตรวจสอบห้องว่าง

```mermaid
graph TD
    A[ตรวจสอบห้องว่าง] --> B{ประเภทห้อง?}
    B -->|Standard| C[เช็คห้อง Standard]
    B -->|Deluxe| D[เช็คห้อง Deluxe]
    B -->|Suite| E[เช็คห้อง Suite]
    
    C --> F{วันเข้าพัก?}
    D --> F
    E --> F
    
    F -->|วันธรรมดา| G[ห้องว่าง 80%]
    F -->|วันหยุด| H[ห้องว่าง 20%]
    F -->|เทศกาล| I[ห้องว่าง 5%]
    
    G --> J[แสดงผลห้องว่าง]
    H --> J
    I --> J
    
    style F fill:#ffeb3b
```

```php
<?php
// ระบบตรวจสอบห้องว่างโรงแรม

require_once 'src/RuleFlow.php';

$availabilityConfig = [
    'formulas' => [
        // ตรวจสอบประเภทวัน
        [
            'id' => 'day_type',
            'switch' => 'check_in_day',
            'when' => [
                ['if' => ['op' => 'in', 'value' => ['saturday', 'sunday']], 'result' => 'weekend'],
                ['if' => ['op' => 'in', 'value' => ['monday', 'tuesday', 'wednesday', 'thursday', 'friday']], 'result' => 'weekday']
            ],
            'default' => 'weekday'
        ],
        
        // เช็คเทศกาลพิเศษ
        [
            'id' => 'is_festival',
            'switch' => 'check_in_date',
            'when' => [
                ['if' => ['op' => 'between', 'value' => ['2024-12-20', '2024-12-31']], 'result' => true], // ปีใหม่
                ['if' => ['op' => 'between', 'value' => ['2024-04-10', '2024-04-15']], 'result' => true], // สงกรานต์
                ['if' => ['op' => 'between', 'value' => ['2024-02-08', '2024-02-14']], 'result' => true]  // วาเลนไทน์
            ],
            'default' => false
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
        
        // ปรับ occupancy ตามวัน
        [
            'id' => 'day_adjustment',
            'switch' => 'day_type',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'weekend'], 'result' => 1.3], // วันหยุดคนเยอะขึ้น 30%
                ['if' => ['op' => '==', 'value' => 'weekday'], 'result' => 1.0]  // วันธรรมดาปกติ
            ]
        ],
        
        // ปรับตามเทศกาล
        [
            'id' => 'festival_adjustment',
            'switch' => 'is_festival',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 1.5], // เทศกาลคนแน่นขึ้น 50%
                ['if' => ['op' => '==', 'value' => false], 'result' => 1.0]
            ]
        ],
        
        // คำนวณ occupancy สุดท้าย
        [
            'id' => 'final_occupancy',
            'formula' => 'base_occupancy * day_adjustment * festival_adjustment',
            'inputs' => ['base_occupancy', 'day_adjustment', 'festival_adjustment']
        ],
        
        // คำนวณห้องว่าง
        [
            'id' => 'available_rooms',
            'formula' => 'max(0, total_rooms - (total_rooms * final_occupancy / 100))',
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

// ข้อมูลการจองตัวอย่าง
$bookings = [
    [
        'booking_id' => 'BK001',
        'room_type' => 'standard',
        'check_in_day' => 'friday',
        'check_in_date' => '2024-03-15',
        'total_rooms' => 50
    ],
    [
        'booking_id' => 'BK002', 
        'room_type' => 'deluxe',
        'check_in_day' => 'saturday',
        'check_in_date' => '2024-12-25', // ใกล้ปีใหม่
        'total_rooms' => 30
    ],
    [
        'booking_id' => 'BK003',
        'room_type' => 'suite',
        'check_in_day' => 'monday',
        'check_in_date' => '2024-04-12', // สงกรานต์
        'total_rooms' => 15
    ]
];

$ruleFlow = new RuleFlow();

echo "=== ระบบตรวจสอบห้องว่างโรงแรม ===\n\n";

foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($availabilityConfig, $booking);
    
    echo "การจอง: {$booking['booking_id']}\n";
    echo "ประเภทห้อง: {$booking['room_type']}\n";
    echo "วันเข้าพัก: {$booking['check_in_day']} ({$booking['check_in_date']})\n";
    echo "ประเภทวัน: {$result['day_type']}\n";
    echo "เทศกาลพิเศษ: " . ($result['is_festival'] ? 'ใช่' : 'ไม่') . "\n";
    echo "Occupancy พื้นฐาน: {$result['base_occupancy']}%\n";
    echo "ปรับตามวัน: x{$result['day_adjustment']}\n";
    echo "ปรับตามเทศกาล: x{$result['festival_adjustment']}\n";
    echo "Occupancy สุดท้าย: " . round($result['final_occupancy'], 1) . "%\n";
    echo "ห้องทั้งหมด: {$booking['total_rooms']} ห้อง\n";
    echo "ห้องว่าง: " . round($result['available_rooms']) . " ห้อง\n";
    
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

### 2. ระบบคำนวณราคาห้อง

```mermaid
graph TD
    A[คำนวณราคาห้อง] --> B[ราคาพื้นฐาน]
    B --> C{ประเภทห้อง?}
    C -->|Standard| D[1,500 บาท]
    C -->|Deluxe| E[3,000 บาท]
    C -->|Suite| F[8,000 บาท]
    
    D --> G{ฤดูกาล?}
    E --> G
    F --> G
    
    G -->|High Season| H[+50%]
    G -->|Low Season| I[-20%]
    G -->|Peak Season| J[+100%]
    
    H --> K[คำนวณราคารวม]
    I --> K
    J --> K
    
    style G fill:#ffeb3b
```

```php
<?php
// ระบบคำนวณราคาห้องโรงแรม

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
        
        // ตรวจสอบฤดูกาล
        [
            'id' => 'season_type',
            'switch' => 'check_in_month',
            'when' => [
                ['if' => ['op' => 'in', 'value' => [12, 1, 2]], 'result' => 'peak'],      // ช่วงปีใหม่
                ['if' => ['op' => 'in', 'value' => [11, 3, 4]], 'result' => 'high'],      // ช่วงหนาว/ร้อน
                ['if' => ['op' => 'in', 'value' => [5, 6, 7, 8]], 'result' => 'low'],     // ช่วงฝน
                ['if' => ['op' => 'in', 'value' => [9, 10]], 'result' => 'normal']        // ช่วงปกติ
            ],
            'default' => 'normal'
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
        
        // ปรับราคาตามวันในสัปดาห์
        [
            'id' => 'weekday_multiplier',
            'switch' => 'check_in_day',
            'when' => [
                ['if' => ['op' => 'in', 'value' => ['friday', 'saturday']], 'result' => 1.3], // วันศุกร์-เสาร์ +30%
                ['if' => ['op' => '==', 'value' => 'sunday'], 'result' => 1.1],                // วันอาทิตย์ +10%
                ['if' => ['op' => 'in', 'value' => ['monday', 'tuesday', 'wednesday', 'thursday']], 'result' => 1.0]
            ]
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
        
        // ส่วนลดสมาชิก
        [
            'id' => 'member_discount',
            'switch' => 'member_level',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'platinum'], 'result' => 0.20], // Platinum 20%
                ['if' => ['op' => '==', 'value' => 'gold'], 'result' => 0.15],     // Gold 15%
                ['if' => ['op' => '==', 'value' => 'silver'], 'result' => 0.10],   // Silver 10%
                ['if' => ['op' => '==', 'value' => 'bronze'], 'result' => 0.05]    // Bronze 5%
            ],
            'default' => 0.00 // ไม่ใช่สมาชิก
        ],
        
        // คำนวณราคาหลังปรับฤดูกาล
        [
            'id' => 'seasonal_price',
            'formula' => 'base_price * season_multiplier * weekday_multiplier',
            'inputs' => ['base_price', 'season_multiplier', 'weekday_multiplier']
        ],
        
        // คำนวณส่วนลดรวม
        [
            'id' => 'total_discount',
            'formula' => 'advance_booking_discount + member_discount',
            'inputs' => ['advance_booking_discount', 'member_discount']
        ],
        
        // ราคาสุดท้ายต่อคืน
        [
            'id' => 'final_price_per_night',
            'formula' => 'seasonal_price * (1 - total_discount)',
            'inputs' => ['seasonal_price', 'total_discount']
        ],
        
        // ราคารวมทั้งหมด
        [
            'id' => 'total_price',
            'formula' => 'final_price_per_night * nights * rooms',
            'inputs' => ['final_price_per_night', 'nights', 'rooms']
        ]
    ]
];

// ข้อมูลการจองตัวอย่าง
$bookings = [
    [
        'booking_id' => 'BK001',
        'room_type' => 'deluxe',
        'check_in_month' => 12, // ธันวาคม (Peak)
        'check_in_day' => 'saturday',
        'days_in_advance' => 45,
        'member_level' => 'gold',
        'nights' => 3,
        'rooms' => 2
    ],
    [
        'booking_id' => 'BK002',
        'room_type' => 'standard',
        'check_in_month' => 6, // มิถุนายน (Low)
        'check_in_day' => 'tuesday',
        'days_in_advance' => 7,
        'member_level' => null,
        'nights' => 2,
        'rooms' => 1
    ],
    [
        'booking_id' => 'BK003',
        'room_type' => 'suite',
        'check_in_month' => 11, // พฤศจิกายน (High)
        'check_in_day' => 'friday',
        'days_in_advance' => 90,
        'member_level' => 'platinum',
        'nights' => 5,
        'rooms' => 1
    ]
];

$ruleFlow = new RuleFlow();

echo "=== ระบบคำนวณราคาห้องโรงแรม ===\n\n";

foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($pricingConfig, $booking);
    
    echo "การจอง: {$booking['booking_id']}\n";
    echo "ประเภทห้อง: {$booking['room_type']}\n";
    echo "ราคาพื้นฐาน: " . number_format($result['base_price']) . " บาท/คืน\n";
    echo "ฤดูกาล: {$result['season_type']} (x{$result['season_multiplier']})\n";
    echo "วัน: {$booking['check_in_day']} (x{$result['weekday_multiplier']})\n";
    echo "ราคาหลังปรับฤดู: " . number_format($result['seasonal_price']) . " บาท/คืน\n";
    echo "ส่วนลดจองล่วงหน้า: " . ($result['advance_booking_discount'] * 100) . "% ({$booking['days_in_advance']} วัน)\n";
    echo "ส่วนลดสมาชิก: " . ($result['member_discount'] * 100) . "% (" . ($booking['member_level'] ?? 'ไม่ใช่สมาชิก') . ")\n";
    echo "ส่วนลดรวม: " . ($result['total_discount'] * 100) . "%\n";
    echo "ราคาสุดท้าย/คืน: " . number_format($result['final_price_per_night']) . " บาท\n";
    echo "จำนวน: {$booking['nights']} คืน x {$booking['rooms']} ห้อง\n";
    echo "💰 ราคารวม: " . number_format($result['total_price']) . " บาท\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

### 3. ระบบโปรโมชั่นพิเศษ

```mermaid
graph TD
    A[เช็คโปรโมชั่น] --> B{ประเภทลูกค้า?}
    B -->|สมาชิกใหม่| C[Welcome 30%]
    B -->|สมาชิกเก่า| D[Loyalty 15%]
    B -->|Corporate| E[Business 25%]
    
    C --> F{จำนวนคืน?}
    D --> F  
    E --> F
    
    F -->|≥7 คืน| G[Long Stay +10%]
    F -->|3-6 คืน| H[Weekend +5%]
    F -->|<3 คืน| I[ไม่มีโบนัส]
    
    G --> J[รวมโปรโมชั่น]
    H --> J
    I --> J
    
    style B fill:#ffeb3b
    style F fill:#ff9800
```

```php
<?php
// ระบบโปรโมชั่นโรงแรม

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
        
        // โปรโมชั่นวันเกิด
        [
            'id' => 'birthday_promo',
            'switch' => 'is_birthday_month',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 0.20] // เดือนเกิด 20%
            ],
            'default' => 0.00
        ],
        
        // โปรโมชั่นช่วงเทศกาล
        [
            'id' => 'festival_promo',
            'switch' => 'festival_period',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'valentine'], 'result' => 0.25],      // วาเลนไทน์ 25%
                ['if' => ['op' => '==', 'value' => 'mothers_day'], 'result' => 0.20],    // วันแม่ 20%
                ['if' => ['op' => '==', 'value' => 'fathers_day'], 'result' => 0.20],    // วันพ่อ 20%
                ['if' => ['op' => '==', 'value' => 'anniversary'], 'result' => 0.30]     // ครบรอบโรงแรม 30%
            ],
            'default' => 0.00
        ],
        
        // เช็คโปรโมชั่นพิเศษรายเดือน
        [
            'id' => 'monthly_special',
            'switch' => 'check_in_month',
            'when' => [
                ['if' => ['op' => '==', 'value' => 6], 'result' => 0.15],  // มิถุนายน (ช่วงฝน) 15%
                ['if' => ['op' => '==', 'value' => 9], 'result' => 0.10],  // กันยายน 10%
                ['if' => ['op' => '==', 'value' => 5], 'result' => 0.12]   // พฤษภาคม 12%
            ],
            'default' => 0.00
        ],
        
        // คำนวณโปรโมชั่นรวม (เลือกที่ดีที่สุด)
        [
            'id' => 'best_customer_promo',
            'formula' => 'max(customer_promo, birthday_promo)',
            'inputs' => ['customer_promo', 'birthday_promo']
        ],
        
        [
            'id' => 'best_seasonal_promo',
            'formula' => 'max(festival_promo, monthly_special)',
            'inputs' => ['festival_promo', 'monthly_special']
        ],
        
        // รวมโปรโมชั่นทั้งหมด (แต่ไม่เกิน 50%)
        [
            'id' => 'total_promotion',
            'formula' => 'min(0.50, best_customer_promo + stay_duration_bonus + best_seasonal_promo)',
            'inputs' => ['best_customer_promo', 'stay_duration_bonus', 'best_seasonal_promo']
        ],
        
        // คำนวณจำนวนเงินลด
        [
            'id' => 'discount_amount',
            'formula' => 'original_price * total_promotion',
            'inputs' => ['original_price', 'total_promotion']
        ],
        
        // ราคาสุดท้ายหลังโปรโมชั่น
        [
            'id' => 'final_price',
            'formula' => 'original_price - discount_amount',
            'inputs' => ['original_price', 'discount_amount']
        ]
    ]
];

// ข้อมูลการจองตัวอย่าง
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

echo "=== ระบบโปรโมชั่นโรงแรม ===\n\n";

foreach ($bookings as $booking) {
    $result = $ruleFlow->evaluate($promotionConfig, $booking);
    
    echo "การจอง: {$booking['booking_id']}\n";
    echo "ประเภทลูกค้า: {$booking['customer_type']}\n";
    echo "จำนวนคืน: {$booking['nights']} คืน\n";
    echo "ราคาเดิม: " . number_format($booking['original_price']) . " บาท\n\n";
    
    echo "โปรโมชั่นที่ได้รับ:\n";
    echo "• ลูกค้า: " . ($result['customer_promo'] * 100) . "%\n";
    echo "• ระยะพัก: " . ($result['stay_duration_bonus'] * 100) . "%\n";
    echo "• วันเกิด: " . ($result['birthday_promo'] * 100) . "%\n";
    echo "• เทศกาล: " . ($result['festival_promo'] * 100) . "%\n";
    echo "• พิเศษรายเดือน: " . ($result['monthly_special'] * 100) . "%\n\n";
    
    echo "โปรโมชั่นที่คำนวณ:\n";
    echo "• ลูกค้าที่ดีที่สุด: " . ($result['best_customer_promo'] * 100) . "%\n";
    echo "• ตามฤดูกาลที่ดีที่สุด: " . ($result['best_seasonal_promo'] * 100) . "%\n";
    echo "• รวมทั้งหมด: " . ($result['total_promotion'] * 100) . "%\n";
    echo "💰 ส่วนลด: " . number_format($result['discount_amount']) . " บาท\n";
    echo "🎉 ราคาสุดท้าย: " . number_format($result['final_price']) . " บาท\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

### 4. ระบบคะแนนสะสม

```mermaid
graph TD
    A[คำนวณคะแนน] --> B{ระดับสมาชิก?}
    B -->|Bronze| C[1x คะแนน]
    B -->|Silver| D[1.5x คะแนน]
    B -->|Gold| E[2x คะแนน]
    B -->|Platinum| F[3x คะแนน]
    
    C --> G[คะแนนพื้นฐาน<br/>1 บาท = 1 คะแนน]
    D --> G
    E --> G
    F --> G
    
    G --> H{ประเภทห้อง?}
    H -->|Suite| I[โบนัส 50%]
    H -->|Deluxe| J[โบนัส 25%]
    H -->|Standard| K[ไม่มีโบนัส]
    
    I --> L[คะแนนสุดท้าย]
    J --> L
    K --> L
    
    style B fill:#ffeb3b
    style H fill:#ff9800
```

```php
<?php
// ระบบคะแนนสะสมโรงแรม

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
        
        // โบนัสตามระยะเวลาพัก
        [
            'id' => 'stay_bonus',
            'rules' => [
                [
                    'var' => 'nights',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 14], 'result' => 1.5], // พัก 14+ คืน +50%
                        ['if' => ['op' => '>=', 'value' => 7], 'result' => 1.3],  // พัก 7+ คืน +30%
                        ['if' => ['op' => '>=', 'value' => 3], 'result' => 1.1],  // พัก 3+ คืน +10%
                        ['if' => ['op' => '<', 'value' => 3], 'result' => 1.0]    // พักสั้น ปกติ
                    ]
                ]
            ]
        ],
        
        // โบนัสช่วงเทศกาล
        [
            'id' => 'festival_bonus',
            'switch' => 'is_festival',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 1.2] // เทศกาล +20%
            ],
            'default' => 1.0
        ],
        
        // คำนวณคะแนนหลังคูณ
        [
            'id' => 'multiplied_points',
            'formula' => 'base_points * member_multiplier',
            'inputs' => ['base_points', 'member_multiplier']
        ],
        
        // คำนวณคะแนนหลังโบนัส
        [
            'id' => 'bonus_points',
            'formula' => 'multiplied_points * room_bonus * stay_bonus * festival_bonus',
            'inputs' => ['multiplied_points', 'room_bonus', 'stay_bonus', 'festival_bonus']
        ],
        
        // คะแนนสุดท้าย (ปัดเศษลง)
        [
            'id' => 'final_points',
            'formula' => 'floor(bonus_points)',
            'inputs' => ['bonus_points']
        ],
        
        // คำนวณคะแนนที่จะหมดอายุ
        [
            'id' => 'points_expiry',
            'switch' => 'member_level',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'platinum'], 'result' => 0],     // Platinum ไม่หมดอายุ
                ['if' => ['op' => '==', 'value' => 'gold'], 'result' => 36],        // Gold 3 ปี
                ['if' => ['op' => '==', 'value' => 'silver'], 'result' => 24],      // Silver 2 ปี
                ['if' => ['op' => '==', 'value' => 'bronze'], 'result' => 12]       // Bronze 1 ปี
            ],
            'default' => 12
        ]
    ]
];

// ข้อมูลการจองตัวอย่าง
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

echo "=== ระบบคะแนนสะสมโรงแรม ===\n\n";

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
    echo "🎉 คะแนนที่ได้รับ: " . number_format($result['final_points']) . " คะแนน\n";
    
    if ($result['points_expiry'] > 0) {
        echo "⏰ คะแนนหมดอายุใน: {$result['points_expiry']} เดือน\n";
    } else {
        echo "♾️ คะแนนไม่หมดอายุ\n";
    }
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

### 5. ระบบนโยบายยกเลิก

```mermaid
graph TD
    A[นโยบายยกเลิก] --> B{ประเภทห้อง?}
    B -->|Standard/Deluxe| C[ยกเลิกได้ 24 ชม.]
    B -->|Suite| D[ยกเลิกได้ 48 ชม.]
    B -->|Presidential| E[ยกเลิกได้ 72 ชม.]
    
    C --> F{ระยะก่อนเข้าพัก?}
    D --> F
    E --> F
    
    F -->|ผ่านกำหนด| G[ไม่คืนเงิน]
    F -->|ในกำหนด| H[คืนเงิน 100%]
    F -->|ล่วงหน้า 7+ วัน| I[คืนเงิน 100%]
    
    G --> J[แสดงนโยบาย]
    H --> J
    I --> J
    
    style F fill:#ffeb3b
```

```php
<?php
// ระบบนโยบายยกเลิกโรงแรม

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
            'switch' => 'hours_before_checkin',
            'when' => [
                [
                    'if' => ['op' => '>=', 'var' => 'hours_before_checkin', 'value' => '$free_cancellation_hours'],
                    'result' => true
                ]
            ],
            'default' => false
        ],
        
        // คำนวณเปอร์เซ็นต์คืนเงินตามระยะเวลา
        [
            'id' => 'refund_percentage',
            'rules' => [
                [
                    'var' => 'hours_before_checkin',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 168], 'result' => 1.0],   // 7+ วัน คืน 100%
                        ['if' => ['op' => '>=', 'value' => 72], 'result' => 0.8],    // 3-7 วัน คืน 80%
                        ['if' => ['op' => '>=', 'value' => 48], 'result' => 0.6],    // 2-3 วัน คืน 60%
                        ['if' => ['op' => '>=', 'value' => 24], 'result' => 0.4],    // 1-2 วัน คืน 40%
                        ['if' => ['op' => '>=', 'value' => 12], 'result' => 0.2],    // 12-24 ชม. คืน 20%
                        ['if' => ['op' => '<', 'value' => 12], 'result' => 0.0]      // <12 ชม. ไม่คืน
                    ]
                ]
            ]
        ],
        
        // ปรับเปอร์เซ็นต์ตามระดับสมาชิก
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
        
        // เปอร์เซ็นต์คืนเงินสุดท้าย
        [
            'id' => 'final_refund_percentage',
            'formula' => 'min(1.0, refund_percentage + member_refund_bonus)',
            'inputs' => ['refund_percentage', 'member_refund_bonus']
        ],
        
        // จำนวนเงินที่คืน
        [
            'id' => 'refund_amount',
            'formula' => 'booking_amount * final_refund_percentage',
            'inputs' => ['booking_amount', 'final_refund_percentage']
        ],
        
        // ค่าธรรมเนียมยกเลิก
        [
            'id' => 'cancellation_fee',
            'switch' => 'is_free_cancellation',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 0]  // ยกเลิกฟรี
            ],
            'default' => 500 // ค่าธรรมเนียม 500 บาท
        ],
        
        // เงินที่ได้รับคืนจริง
        [
            'id' => 'net_refund',
            'formula' => 'max(0, refund_amount - cancellation_fee)',
            'inputs' => ['refund_amount', 'cancellation_fee']
        ],
        
        // สถานะการยกเลิก
        [
            'id' => 'cancellation_status',
            'switch' => 'final_refund_percentage',
            'when' => [
                ['if' => ['op' => '==', 'value' => 1.0], 'result' => 'full_refund'],      // คืนเต็ม
                ['if' => ['op' => '>', 'value' => 0.5], 'result' => 'partial_refund'],    // คืนบางส่วน
                ['if' => ['op' => '>', 'value' => 0.0], 'result' => 'minimal_refund'],    // คืนน้อย
                ['if' => ['op' => '==', 'value' => 0.0], 'result' => 'no_refund']         // ไม่คืน
            ]
        ]
    ]
];

// ข้อมูลการยกเลิกตัวอย่าง
$cancellations = [
    [
        'booking_id' => 'BK001',
        'room_type' => 'suite',
        'hours_before_checkin' => 36, // 36 ชม. ก่อนเข้าพัก
        'member_level' => 'gold',
        'booking_amount' => 25000
    ],
    [
        'booking_id' => 'BK002',
        'room_type' => 'standard',
        'hours_before_checkin' => 200, // 200 ชม. (8+ วัน)
        'member_level' => 'silver',
        'booking_amount' => 8000
    ],
    [
        'booking_id' => 'BK003',
        'room_type' => 'presidential',
        'hours_before_checkin' => 10, // 10 ชม. ก่อนเข้าพัก
        'member_level' => 'platinum',
        'booking_amount' => 50000
    ]
];

$ruleFlow = new RuleFlow();

echo "=== ระบบนโยบายยกเลิกโรงแรม ===\n\n";

foreach ($cancellations as $cancellation) {
    $result = $ruleFlow->evaluate($cancellationConfig, $cancellation);
    
    echo "การยกเลิก: {$cancellation['booking_id']}\n";
    echo "ประเภทห้อง: {$cancellation['room_type']}\n";
    echo "เวลาก่อนเข้าพัก: {$cancellation['hours_before_checkin']} ชั่วโมง\n";
    echo "ระดับสมาชิก: {$cancellation['member_level']}\n";
    echo "ยอดจอง: " . number_format($cancellation['booking_amount']) . " บาท\n\n";
    
    echo "นโยบายยกเลิก:\n";
    echo "• ยกเลิกฟรีภายใน: {$result['free_cancellation_hours']} ชั่วโมง\n";
    echo "• อยู่ในช่วงฟรี: " . ($result['is_free_cancellation'] ? 'ใช่' : 'ไม่') . "\n";
    echo "• เปอร์เซ็นต์คืนพื้นฐาน: " . ($result['refund_percentage'] * 100) . "%\n";
    echo "• โบนัสสมาชิก: +" . ($result['member_refund_bonus'] * 100) . "%\n";
    echo "• เปอร์เซ็นต์คืนสุดท้าย: " . ($result['final_refund_percentage'] * 100) . "%\n";
    echo "• ค่าธรรมเนียม: " . number_format($result['cancellation_fee']) . " บาท\n";
    
    $status = match($result['cancellation_status']) {
        'full_refund' => '✅ คืนเงินเต็มจำนวน',
        'partial_refund' => '⚠️ คืนเงินบางส่วน',
        'minimal_refund' => '🔶 คืนเงินเล็กน้อย',
        'no_refund' => '❌ ไม่คืนเงิน'
    };
    echo "สถานะ: {$status}\n";
    echo "💰 เงินที่ได้รับคืน: " . number_format($result['net_refund']) . " บาท\n";
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

## สรุปข้อดีของ RuleFlow กับระบบจองโรงแรม

### **ข้อดีหลัก**

| ด้าน | ข้อดี | ตัวอย่าง |
|------|------|----------|
| **ความซับซ้อน** | จัดการกฎที่ซับซ้อนได้ง่าย | ราคาแปรผันตามหลายปัจจัย |
| **ความยืดหยุ่น** | เปลี่ยนนโยบายได้ทันที | ปรับโปรโมชั่นตามฤดูกาล |
| **ความโปร่งใส** | เห็นการคำนวณทุกขั้นตอน | ลูกค้าเข้าใจว่าได้ส่วนลดทำไม |
| **การจัดการ** | Business user แก้ไขเองได้ | Revenue Manager ปรับราคาเอง |
| **ความแม่นยำ** | คำนวณถูกต้องทุกครั้ง | ไม่มีข้อผิดพลาดจากการคำนวณ |

### **การประยุกต์ใช้จริง**

- **Revenue Management** - ปรับราคาตาม demand และ supply
- **Customer Segmentation** - แบ่งกลุ่มลูกค้าและให้สิทธิพิเศษ
- **Inventory Control** - จัดการห้องว่างแบบ dynamic
- **Loyalty Program** - คำนวณคะแนนและสิทธิประโยชน์
- **Risk Management** - นโยบายยกเลิกที่ยุติธรรม

### **การขยายผลต่อไป**

- **AI-Powered Pricing** - รวม RuleFlow กับ Machine Learning
- **Personalized Offers** - ข้อเสนอเฉพาะบุคคล
- **Group Booking** - กฎพิเศษสำหรับการจองกลุ่ม
- **Channel Management** - ราคาต่างกันตาม booking channel
- **Dynamic Packages** - แพ็กเกจที่เปลี่ยนแปลงตามความต้องการ

RuleFlow ทำให้ระบบจองโรงแรมมีความยืดหยุ่น สามารถตอบสนองการเปลี่ยนแปลงของตลาดได้อย่างรวดเร็ว และสร้างประสบการณ์ที่ดีให้กับลูกค้า! 🌟