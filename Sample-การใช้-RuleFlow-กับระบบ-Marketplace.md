# การใช้ RuleFlow กับระบบ Marketplace 

## Flow ของ Marketplace

```mermaid
graph TD
    A[🛒 ลูกค้าสั่งซื้อ] --> B[📋 เช็คข้อมูลสินค้า]
    B --> C[💰 คำนวณราคา<br/>RuleFlow #1]
    C --> D[🚚 คำนวณค่าส่ง<br/>RuleFlow #2]
    D --> E[⭐ คำนวณคะแนน<br/>RuleFlow #3]
    E --> F[📊 อัพเดทอันดับ<br/>RuleFlow #4]
    F --> G[✅ บันทึกคำสั่งซื้อ]
    G --> H[📧 ส่งการแจ้งเตือน]
    

```

## จุดที่ต้องเอา RuleFlow ไปใช้

| จุดการใช้งาน | เหตุผลที่ใช้ RuleFlow | ความซับซ้อน |
|-------------|----------------------|-------------|
| **คำนวณราคาพิเศษ** | เงื่อนไขลูกค้าหลายประเภท | ⭐⭐⭐ |
| **คำนวณค่าส่ง** | ตามน้ำหนัก, ระยะทาง, ประเภทสินค้า | ⭐⭐ |
| **สะสมคะแนน** | เงื่อนไขการให้คะแนนแตกต่างกัน | ⭐⭐ |
| **ตรวจสอบ Seller** | เงื่อนไขการอนุมัติผู้ขายใหม่ | ⭐⭐⭐⭐ |
| **จัดอันดับสินค้า** | หลายปัจจัยในการจัดลำดับ | ⭐⭐⭐⭐ |

## ตัวอย่างการใช้งาน

### 1. คำนวณราคาพิเศษ

```mermaid
graph TD
    A[ลูกค้าสั่งซื้อ] --> B{ประเภทลูกค้า?}
    B -->|VIP| C[ลด 15%]
    B -->|Premium| D[ลด 8%]
    B -->|Regular| E[ไม่ลด]
    
    C --> F{สินค้าใหม่?}
    D --> F
    E --> F
    
    F -->|ใช่| G[ไม่มีส่วนลด]
    F -->|ไม่| H[ใช้ส่วนลดปกติ]
    
    G --> I[แสดงราคาสุดท้าย]
    H --> I
    

```

```php
<?php
// ตัวอย่างการใช้ RuleFlow สำหรับคำนวณราคาพิเศษใน Marketplace

require_once 'src/RuleFlow.php';

// 1. กำหนดกฎการให้ส่วนลด (แก้ไข syntax)
$pricingConfig = [
    'formulas' => [
        // คำนวณราคาเดิม
        [
            'id' => 'original_price',
            'formula' => 'product_price * quantity',
            'inputs' => ['product_price', 'quantity']
        ],
        
        // ตรวจสอบประเภทลูกค้าและให้ส่วนลด 
        [
            'id' => 'base_discount',
            'switch' => 'customer_tier',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'vip'], 'result' => 0.15],      // VIP ลด 15%
                ['if' => ['op' => '==', 'value' => 'premium'], 'result' => 0.08], // Premium ลด 8%
                ['if' => ['op' => '==', 'value' => 'regular'], 'result' => 0.00]  // Regular ไม่ลด
            ],
            'default' => 0.00
        ],
        
        // ปรับส่วนลดตามจำนวนครั้งที่ซื้อ 
        [
            'id' => 'loyalty_bonus',
            'rules' => [
                [
                    'var' => 'order_count',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 20], 'result' => 0.05], // ซื้อ 20+ ครั้ง +5%
                        ['if' => ['op' => '>=', 'value' => 10], 'result' => 0.03], // ซื้อ 10+ ครั้ง +3%
                        ['if' => ['op' => '>=', 'value' => 5], 'result' => 0.02],  // ซื้อ 5+ ครั้ง +2%
                        ['if' => ['op' => '>=', 'value' => 1], 'result' => 0.00]   // อื่นๆ ไม่ได้โบนัส
                    ]
                ]
            ]
        ],
        
        // รวมส่วนลดทั้งหมด
        [
            'id' => 'total_discount',
            'formula' => 'base_discount + loyalty_bonus',
            'inputs' => ['base_discount', 'loyalty_bonus']
        ],
        
        // เช็คสินค้าใหม่ (ไม่ลด)
        [
            'id' => 'final_discount',
            'switch' => 'is_new_product',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 0] // สินค้าใหม่ไม่ลด
            ],
            'default' => '$total_discount' // ใช้ส่วนลดปกติ
        ],
        
        // คำนวณยอดหลังหักส่วนลด
        [
            'id' => 'discounted_price',
            'formula' => 'original_price * (1 - final_discount)',
            'inputs' => ['original_price', 'final_discount']
        ],
        
        // คำนวณจำนวนเงินที่ประหยัด
        [
            'id' => 'savings',
            'formula' => 'original_price - discounted_price',
            'inputs' => ['original_price', 'discounted_price']
        ]
    ]
];

// 2. ข้อมูลลูกค้าและการสั่งซื้อ
$orders = [
    [
        'customer_name' => 'นายโอม (VIP)',
        'customer_tier' => 'vip',
        'order_count' => 12,
        'product_price' => 1000,
        'quantity' => 2,
        'is_new_product' => false
    ],
    [
        'customer_name' => 'นางดาว (Premium)',
        'customer_tier' => 'premium',
        'order_count' => 8,
        'product_price' => 500,
        'quantity' => 3,
        'is_new_product' => false
    ],
    [
        'customer_name' => 'นายใหม่ (Regular)',
        'customer_tier' => 'regular',
        'order_count' => 25,
        'product_price' => 800,
        'quantity' => 1,
        'is_new_product' => true // สินค้าใหม่ไม่ลด
    ]
];

// 3. ประมวลผลและแสดงผล
$ruleFlow = new RuleFlow();

echo "=== ระบบคำนวณราคาพิเศษ Marketplace ===\n\n";

foreach ($orders as $order) {
    $result = $ruleFlow->evaluate($pricingConfig, $order);
    
    echo "ลูกค้า: {$order['customer_name']}\n";
    echo "ประเภท: {$order['customer_tier']} (ซื้อแล้ว {$order['order_count']} ครั้ง)\n";
    echo "สินค้า: {$order['product_price']} บาท x {$order['quantity']} ชิ้น\n";
    echo "ราคาเดิม: " . number_format($result['original_price']) . " บาท\n";
    echo "ส่วนลดพื้นฐาน: " . ($result['base_discount'] * 100) . "%\n";
    echo "โบนัสลูกค้าเก่า: " . ($result['loyalty_bonus'] * 100) . "%\n";
    echo "ส่วนลดรวม: " . ($result['final_discount'] * 100) . "%\n";
    echo "ราคาหลังลด: " . number_format($result['discounted_price']) . " บาท\n";
    echo "ประหยัด: " . number_format($result['savings']) . " บาท\n";
    
    if ($order['is_new_product']) {
        echo "⚠️ สินค้าใหม่ - ไม่มีส่วนลด\n";
    }
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

### 2. ระบบค่าส่งอัจฉริยะ

```mermaid
graph TD
    A[คำนวณค่าส่ง] --> B[เช็คน้ำหนัก]
    B --> C[คำนวณค่าส่งพื้นฐาน<br/>30-200 บาท]
    
    C --> D[เช็คระยะทาง]
    D --> E[คูณด้วยตัวคูณ<br/>1.0-2.5x]
    
    E --> F{สินค้าพิเศษ?}
    F -->|เปราะ| G[+50 บาท]
    F -->|อันตราย| H[+80 บาท]
    F -->|ปกติ| I[ไม่บวกเพิ่ม]
    
    G --> J{เงื่อนไขส่งฟรี?}
    H --> J
    I --> J
    
    J -->|ซื้อ≥1000 หรือ VIP| K[ส่งฟรี 0 บาท]
    J -->|ไม่เข้าเงื่อนไข| L[จ่ายค่าส่งตามคำนวณ]
    

```

```php
<?php
// ระบบคำนวณค่าส่งที่ซับซ้อนสำหรับ Marketplace

require_once 'src/RuleFlow.php';

$shippingConfig = [
    'formulas' => [
        // คำนวณค่าส่งพื้นฐานตามน้ำหนัก
        [
            'id' => 'base_shipping',
            'switch' => 'weight',
            'when' => [
                ['if' => ['op' => '<=', 'value' => 0.5], 'result' => 30],  // น้ำหนัก <= 0.5 กก.
                ['if' => ['op' => '<=', 'value' => 1.0], 'result' => 50],  // น้ำหนัก <= 1 กก.
                ['if' => ['op' => '<=', 'value' => 3.0], 'result' => 80],  // น้ำหนัก <= 3 กก.
                ['if' => ['op' => '<=', 'value' => 5.0], 'result' => 120], // น้ำหนัก <= 5 กก.
                ['if' => ['op' => '>', 'value' => 5.0], 'result' => 200]   // น้ำหนัก > 5 กก.
            ]
        ],
        
        // ปรับค่าส่งตามระยะทาง
        [
            'id' => 'distance_multiplier',
            'switch' => 'province_zone',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'bangkok'], 'result' => 1.0],     // กรุงเทพฯ
                ['if' => ['op' => '==', 'value' => 'central'], 'result' => 1.2],     // ภาคกลาง
                ['if' => ['op' => '==', 'value' => 'north'], 'result' => 1.5],       // ภาคเหนือ
                ['if' => ['op' => '==', 'value' => 'northeast'], 'result' => 1.6],   // ภาคอีสาน
                ['if' => ['op' => '==', 'value' => 'south'], 'result' => 1.8],       // ภาคใต้
                ['if' => ['op' => '==', 'value' => 'remote'], 'result' => 2.5]       // ห่างไกล
            ],
            'default' => 1.3
        ],
        
        // ตรวจสอบสินค้าพิเศษ (แก้ไข: ใช้ rules แทน scoring)
        [
            'id' => 'special_handling',
            'rules' => [
                [
                    'var' => 'is_fragile',
                    'ranges' => [
                        ['if' => ['op' => '==', 'value' => true], 'result' => 50], // เปราะ +50
                        ['if' => ['op' => '==', 'value' => false], 'result' => 0]  // ไม่เปราะ
                    ]
                ]
            ]
        ],
        
        // ค่าจัดการสินค้าอันตราย
        [
            'id' => 'hazardous_fee',
            'switch' => 'is_hazardous',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 80] // อันตราย +80
            ],
            'default' => 0
        ],
        
        // คำนวณค่าส่งก่อนโปรโมชั่น
        [
            'id' => 'shipping_before_promo',
            'formula' => '(base_shipping * distance_multiplier) + special_handling + hazardous_fee',
            'inputs' => ['base_shipping', 'distance_multiplier', 'special_handling', 'hazardous_fee']
        ],
        
        // เช็คเงื่อนไขส่งฟรี (แก้ไข: ใช้ switch แทน if/then/else)
        [
            'id' => 'free_shipping_eligible',
            'switch' => 'trigger',
            'when' => [
                [
                    'if' => [
                        'or' => [
                            ['op' => '>=', 'var' => 'order_total', 'value' => 1000], // ซื้อ >= 1000 บาท
                            ['op' => '==', 'var' => 'customer_tier', 'value' => 'vip'], // ลูกค้า VIP
                            ['op' => '==', 'var' => 'promo_code', 'value' => 'FREESHIP'] // รหัสส่งฟรี
                        ]
                    ],
                    'result' => true
                ]
            ],
            'default' => false
        ],
        
        // คำนวณค่าส่งสุดท้าย
        [
            'id' => 'final_shipping_cost',
            'switch' => 'free_shipping_eligible',
            'when' => [
                ['if' => ['op' => '==', 'value' => true], 'result' => 0]
            ],
            'default' => '$shipping_before_promo'
        ]
    ]
];

// ข้อมูลการสั่งซื้อต่างๆ
$orders = [
    [
        'order_id' => 'ORD001',
        'weight' => 0.3,
        'province_zone' => 'bangkok',
        'is_fragile' => false,
        'is_hazardous' => false,
        'order_total' => 800,
        'customer_tier' => 'regular',
        'promo_code' => null,
        'trigger' => 'calculate' 
    ],
    [
        'order_id' => 'ORD002',
        'weight' => 2.5,
        'province_zone' => 'north',
        'is_fragile' => true,
        'is_hazardous' => false,
        'order_total' => 1200,
        'customer_tier' => 'premium',
        'promo_code' => null,
        'trigger' => 'calculate'
    ],
    [
        'order_id' => 'ORD003',
        'weight' => 1.2,
        'province_zone' => 'south',
        'is_fragile' => false,
        'is_hazardous' => true,
        'order_total' => 600,
        'customer_tier' => 'vip',
        'promo_code' => null,
        'trigger' => 'calculate'
    ],
    [
        'order_id' => 'ORD004',
        'weight' => 0.8,
        'province_zone' => 'central',
        'is_fragile' => false,
        'is_hazardous' => false,
        'order_total' => 400,
        'customer_tier' => 'regular',
        'promo_code' => 'FREESHIP',
        'trigger' => 'calculate'
    ]
];

$ruleFlow = new RuleFlow();

echo "=== ระบบคำนวณค่าส่งอัจฉริยะ ===\n\n";

foreach ($orders as $order) {
    $result = $ruleFlow->evaluate($shippingConfig, $order);
    
    echo "คำสั่งซื้อ: {$order['order_id']}\n";
    echo "น้ำหนัก: {$order['weight']} กก.\n";
    echo "ปลายทาง: {$order['province_zone']}\n";
    echo "ยอดสั่งซื้อ: " . number_format($order['order_total']) . " บาท\n";
    echo "ลูกค้า: {$order['customer_tier']}\n";
    
    if ($order['is_fragile']) echo "สินค้าเปราะ\n";
    if ($order['is_hazardous']) echo "สินค้าอันตราย\n";
    if ($order['promo_code']) echo "รหัส: {$order['promo_code']}\n";
    
    echo "ค่าส่งพื้นฐาน: " . $result['base_shipping'] . " บาท\n";
    echo "ตัวคูณระยะทาง: x" . $result['distance_multiplier'] . "\n";
    echo "ค่าจัดการเปราะ: +" . $result['special_handling'] . " บาท\n";
    echo "ค่าจัดการอันตราย: +" . $result['hazardous_fee'] . " บาท\n";
    echo "ค่าส่งก่อนโปรโมชั่น: " . $result['shipping_before_promo'] . " บาท\n";
    echo "ส่งฟรี?: " . ($result['free_shipping_eligible'] ? 'ใช่' : 'ไม่') . "\n";
    
    if ($result['final_shipping_cost'] == 0) {
        echo "ส่งฟรี!\n";
    } else {
        echo "ค่าส่งสุดท้าย: " . $result['final_shipping_cost'] . " บาท\n";
    }
    
    echo "\n" . str_repeat("-", 50) . "\n\n";
}
?>
```

### 3. ระบบจัดอันดับสินค้า

```mermaid
graph TD
    A[จัดอันดับสินค้า] --> B[รวบรวมข้อมูล]
    B --> C[คะแนนยอดขาย<br/>30%]
    B --> D[คะแนนรีวิว<br/>25%]
    B --> E[คะแนนร้านค้า<br/>20%]
    B --> F[คะแนนสต็อก<br/>15%]
    B --> G[คะแนนความใหม่<br/>10%]
    
    C --> H[คำนวณคะแนนรวม]
    D --> H
    E --> H
    F --> H
    G --> H
    
    H --> I{คะแนนรวม}
    I -->|≥90| J[เกรด S+]
    I -->|80-89| K[เกรด S]
    I -->|70-79| L[เกรด A]
    I -->|60-69| M[เกรด B]
    I -->|50-59| N[เกรด C]
    I -->|<50| O[เกรด D]
    
    J --> P[แสดงผลการจัดอันดับ]
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P
    

```

```php
<?php
// ระบบจัดอันดับสินค้าแบบซับซ้อนสำหรับ Marketplace (แก้ไขแล้ว)

require_once 'src/RuleFlow.php';

$rankingConfig = [
    'formulas' => [
        // คะแนนจากยอดขาย (30%) - แก้ไข: ใช้ rules แทน scoring
        [
            'id' => 'sales_score',
            'rules' => [
                [
                    'var' => 'monthly_sales',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 5000], 'result' => 100], // ขายดีมาก
                        ['if' => ['op' => '>=', 'value' => 3000], 'result' => 85],  // ขายดี
                        ['if' => ['op' => '>=', 'value' => 1000], 'result' => 70],  // ขายปานกลาง
                        ['if' => ['op' => '>=', 'value' => 500], 'result' => 50],   // ขายน้อย
                        ['if' => ['op' => '>=', 'value' => 100], 'result' => 30],   // ขายน้อยมาก
                        ['if' => ['op' => '<', 'value' => 100], 'result' => 10]     // ขายไม่ดี
                    ]
                ]
            ]
        ],
        
        // คะแนนจากรีวิว (25%) - แก้ไข: แยกเป็น 2 ส่วน
        [
            'id' => 'rating_score',
            'rules' => [
                [
                    'var' => 'avg_rating',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 4.5], 'result' => 100], // เรทติ้งสูง
                        ['if' => ['op' => '>=', 'value' => 4.0], 'result' => 75],  // เรทติ้งดี
                        ['if' => ['op' => '>=', 'value' => 3.5], 'result' => 50],  // เรทติ้งปานกลาง
                        ['if' => ['op' => '<', 'value' => 3.5], 'result' => 25]    // เรทติ้งต่ำ
                    ]
                ]
            ]
        ],
        
        [
            'id' => 'review_count_score',
            'rules' => [
                [
                    'var' => 'review_count',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 100], 'result' => 100], // รีวิวเยอะ
                        ['if' => ['op' => '>=', 'value' => 50], 'result' => 75],   // รีวิวปานกลาง
                        ['if' => ['op' => '>=', 'value' => 20], 'result' => 50],   // รีวิวน้อย
                        ['if' => ['op' => '<', 'value' => 20], 'result' => 25]     // รีวิวน้อยมาก
                    ]
                ]
            ]
        ],
        
        // รวมคะแนนรีวิว
        [
            'id' => 'review_score',
            'formula' => '(rating_score + review_count_score) / 2',
            'inputs' => ['rating_score', 'review_count_score']
        ],
        
        // คะแนนจากความน่าเชื่อถือของร้าน (20%)
        [
            'id' => 'seller_rating_score',
            'rules' => [
                [
                    'var' => 'seller_rating',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 4.8], 'result' => 100], // ร้านดีมาก
                        ['if' => ['op' => '>=', 'value' => 4.5], 'result' => 80],  // ร้านดี
                        ['if' => ['op' => '>=', 'value' => 4.0], 'result' => 60],  // ร้านปานกลาง
                        ['if' => ['op' => '<', 'value' => 4.0], 'result' => 30]    // ร้านต้องปรับปรุง
                    ]
                ]
            ]
        ],
        
        [
            'id' => 'experience_score',
            'rules' => [
                [
                    'var' => 'years_active',
                    'ranges' => [
                        ['if' => ['op' => '>=', 'value' => 5], 'result' => 100],   // เก่าแก่
                        ['if' => ['op' => '>=', 'value' => 3], 'result' => 75],    // ประสบการณ์ดี
                        ['if' => ['op' => '>=', 'value' => 1], 'result' => 50],    // ประสบการณ์ปานกลาง
                        ['if' => ['op' => '<', 'value' => 1], 'result' => 25]      // ใหม่
                    ]
                ]
            ]
        ],
        
        // รวมคะแนนร้านค้า
        [
            'id' => 'seller_score',
            'formula' => '(seller_rating_score + experience_score) / 2',
            'inputs' => ['seller_rating_score', 'experience_score']
        ],
        
        // คะแนนจากสต็อกและความพร้อม (15%)
        [
            'id' => 'availability_score',
            'switch' => 'stock_status',
            'when' => [
                ['if' => ['op' => '==', 'value' => 'in_stock'], 'result' => 100],      // มีสินค้า
                ['if' => ['op' => '==', 'value' => 'low_stock'], 'result' => 70],      // สินค้าน้อย
                ['if' => ['op' => '==', 'value' => 'pre_order'], 'result' => 50],      // พรีออเดอร์
                ['if' => ['op' => '==', 'value' => 'out_of_stock'], 'result' => 0]     // หมดสต็อก
            ]
        ],
        
        // คะแนนจากความใหม่ของสินค้า (10%)
        [
            'id' => 'freshness_score',
            'switch' => 'days_since_launch',
            'when' => [
                ['if' => ['op' => '<=', 'value' => 7], 'result' => 100],    // สินค้าใหม่มาก (1 สัปดาห์)
                ['if' => ['op' => '<=', 'value' => 30], 'result' => 80],    // สินค้าใหม่ (1 เดือน)
                ['if' => ['op' => '<=', 'value' => 90], 'result' => 60],    // สินค้าค่อนข้างใหม่ (3 เดือน)
                ['if' => ['op' => '<=', 'value' => 365], 'result' => 40],   // สินค้าเก่า (1 ปี)
                ['if' => ['op' => '>', 'value' => 365], 'result' => 20]     // สินค้าเก่ามาก
            ]
        ],
        
        // คำนวณคะแนนรวมแบบถ่วงน้ำหนัก
        [
            'id' => 'total_score',
            'formula' => '(sales_score * 0.3) + (review_score * 0.25) + (seller_score * 0.2) + (availability_score * 0.15) + (freshness_score * 0.1)',
            'inputs' => ['sales_score', 'review_score', 'seller_score', 'availability_score', 'freshness_score']
        ],
        
        // จัดอันดับตามคะแนน
        [
            'id' => 'ranking_tier',
            'switch' => 'total_score',
            'when' => [
                ['if' => ['op' => '>=', 'value' => 90], 'result' => 'S+'],  // สินค้าดีเด่น
                ['if' => ['op' => '>=', 'value' => 80], 'result' => 'S'],   // สินค้าดีมาก
                ['if' => ['op' => '>=', 'value' => 70], 'result' => 'A'],   // สินค้าดี
                ['if' => ['op' => '>=', 'value' => 60], 'result' => 'B'],   // สินค้าปานกลาง
                ['if' => ['op' => '>=', 'value' => 50], 'result' => 'C'],   // สินค้าพอใช้
                ['if' => ['op' => '<', 'value' => 50], 'result' => 'D']     // สินค้าต้องปรับปรุง
            ]
        ]
    ]
];

// ข้อมูลสินค้าตัวอย่าง
$products = [
    [
        'product_name' => 'iPhone 15 Pro',
        'monthly_sales' => 3500,
        'avg_rating' => 4.7,
        'review_count' => 250,
        'seller_rating' => 4.9,
        'years_active' => 8,
        'stock_status' => 'in_stock',
        'days_since_launch' => 45
    ],
    [
        'product_name' => 'Samsung Galaxy S24',
        'monthly_sales' => 2800,
        'avg_rating' => 4.5,
        'review_count' => 180,
        'seller_rating' => 4.6,
        'years_active' => 5,
        'stock_status' => 'low_stock',
        'days_since_launch' => 30
    ],
    [
        'product_name' => 'Xiaomi Redmi Note 13',
        'monthly_sales' => 1200,
        'avg_rating' => 4.2,
        'review_count' => 120,
        'seller_rating' => 4.3,
        'years_active' => 3,
        'stock_status' => 'in_stock',
        'days_since_launch' => 15
    ],
    [
        'product_name' => 'OPPO Find X6',
        'monthly_sales' => 800,
        'avg_rating' => 4.0,
        'review_count' => 45,
        'seller_rating' => 4.1,
        'years_active' => 2,
        'stock_status' => 'pre_order',
        'days_since_launch' => 7
    ],
    [
        'product_name' => 'Huawei P60',
        'monthly_sales' => 350,
        'avg_rating' => 3.8,
        'review_count' => 20,
        'seller_rating' => 3.9,
        'years_active' => 1,
        'stock_status' => 'out_of_stock',
        'days_since_launch' => 120
    ]
];

$ruleFlow = new RuleFlow();

echo "=== ระบบจัดอันดับสินค้าแบบอัจฉริยะ ===\n\n";

// ประมวลผลและเก็บผลลัพธ์
$results = [];
foreach ($products as $product) {
    $result = $ruleFlow->evaluate($rankingConfig, $product);
    $results[] = array_merge($product, $result);
}

// เรียงลำดับตามคะแนนรวม
usort($results, function($a, $b) {
    return $b['total_score'] <=> $a['total_score'];
});

// แสดงผลแบบตาราง
echo sprintf("%-3s %-20s %-8s %-6s %-6s %-6s %-6s %-6s %-8s %-4s\n",
    "#", "สินค้า", "คะแนนรวม", "ขาย", "รีวิว", "ร้าน", "สต็อก", "ใหม่", "สถานะ", "เกรด");
echo str_repeat("-", 100) . "\n";

foreach ($results as $index => $result) {
    echo sprintf("%-3d %-20s %-8.1f %-6.0f %-6.0f %-6.0f %-6.0f %-6.0f %-8s %-4s\n",
        $index + 1,
        substr($result['product_name'], 0, 20),
        $result['total_score'],
        $result['sales_score'],
        $result['review_score'],
        $result['seller_score'],
        $result['availability_score'],
        $result['freshness_score'],
        $result['stock_status'],
        $result['ranking_tier']
    );
}

echo "\n" . str_repeat("=", 100) . "\n\n";

// แสดงรายละเอียดสินค้าอันดับ 1
$topProduct = $results[0];
echo "🏆 สินค้าอันดับ 1: {$topProduct['product_name']}\n";
echo "📊 คะแนนรวม: {$topProduct['total_score']}/100 (เกรด {$topProduct['ranking_tier']})\n\n";

echo "รายละเอียดคะแนน:\n";
echo "• ยอดขาย (30%): {$topProduct['sales_score']}/100 ({$topProduct['monthly_sales']} ชิ้น/เดือน)\n";
echo "• รีวิว (25%): {$topProduct['review_score']}/100 ({$topProduct['avg_rating']}⭐ จาก {$topProduct['review_count']} รีวิว)\n";
echo "• ร้านค้า (20%): {$topProduct['seller_score']}/100 ({$topProduct['seller_rating']}⭐ เปิด {$topProduct['years_active']} ปี)\n";
echo "• สต็อก (15%): {$topProduct['availability_score']}/100 (สถานะ: {$topProduct['stock_status']})\n";
echo "• ความใหม่ (10%): {$topProduct['freshness_score']}/100 (เปิดตัว {$topProduct['days_since_launch']} วันที่แล้ว)\n";

echo "\n" . str_repeat("=", 100) . "\n";
?>
```

## สรุปข้อดีของการใช้ RuleFlow กับ Marketplace

### ✅ **ข้อดีหลัก**

| ด้าน | ข้อดี | ตัวอย่าง |
|------|------|----------|
| **ความยืดหยุ่น** | เปลี่ยนกฎได้ไม่ต้องแก้โค้ด | ปรับเกณฑ์ส่วนลดตามเทศกาล |
| **ความแม่นยำ** | คำนวณซับซ้อนได้อย่างถูกต้อง | ค่าส่งที่คำนึงหลายปัจจัย |
| **ความโปร่งใส** | เห็นเหตุผลของการตัดสินใจ | ทำไมสินค้านี้อันดับ 1 |
| **การบำรุงรักษา** | แยกธุรกิจจากโค้ด | Business user แก้กฎเองได้ |
| **การทดสอบ** | ทดสอบกฎแยกจากระบบ | ทดสอบสูตรก่อนใช้จริง |

### 🎯 **จุดเด่นสำหรับ Marketplace**

- **Dynamic Pricing** - ปรับราคาตามสถานการณ์แบบ Real-time
- **Smart Shipping** - คำนวณค่าส่งที่ยุติธรรมและแม่นยำ  
- **Product Ranking** - จัดอันดับสินค้าอย่างเป็นระบบ
- **Customer Segmentation** - แบ่งกลุ่มลูกค้าอัตโนมัติ
- **Promotion Rules** - จัดการโปรโมชั่นได้หลากหลาย

### 🚀 **การขยายผลต่อไป**

RuleFlow สามารถนำไปใช้กับส่วนอื่นๆ ของ Marketplace ได้:

- **ระบบอนุมัติผู้ขาย** - ตรวจสอบความน่าเชื่อถือ
- **ระบบแนะนำสินค้า** - แนะนำตามพฤติกรรม  
- **ระบบจัดการคลังสินค้า** - สั่งซื้อสต็อกอัตโนมัติ
- **ระบบรีวาร์ด** - คำนวณคะแนนสะสม
- **ระบบป้องกันการฉ้อโกง** - ตรวจจับพฤติกรรมผิดปกติ

