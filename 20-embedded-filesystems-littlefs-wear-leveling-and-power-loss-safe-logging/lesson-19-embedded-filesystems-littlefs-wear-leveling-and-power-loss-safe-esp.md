# Lesson 19: Embedded Filesystems (LittleFS / NVS), Flash Wear Leveling ও Power-Loss-Safe Logging — হঠাৎ বিদ্যুৎ চলে গেলেও ESP-এর Flash Memory নষ্ট হয় না কেন?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কেন `ESP`-এর `NOR Flash` মেমোরিতে একই জায়গায় বারবার ডেটা লিখলে কয়েক ঘণ্টার মধ্যেই চিপ নষ্ট হয়ে যেতে পারে, এবং কীভাবে `Wear Leveling`, `Copy-on-Write (CoW)` ও `LittleFS / NVS` ব্যবহার করে ১০+ বছর টিকসই ও ১০০% বিদ্যুৎ-বিভ্রাট-নিরাপদ (`Power-Loss-Safe`) ফার্মওয়্যার তৈরি করতে হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-07-PCB-and-Embedded` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৬০ মিনিট Embedded Storage Lab` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 10: ESP Memory Map ও Bootloader](../11-bootloader-flash-and-secure-firmware/lesson-10-esp-memory-map-bootloader-secure-boot-and-power-budgeting.md), [Lesson 14: Embedded Testing ও Field Reliability](../15-embedded-testing-hil-fault-injection-and-field-reliability/lesson-14-embedded-unit-testing-hil-fault-injection-and-field-reliability.md), [Lesson 18: Flex PCB ও Thermal Vias](../19-flex-pcb-rigid-flex-and-thermal-via-design/lesson-18-flex-pcb-rigid-flex-and-thermal-via-design.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-13-Operating-Systems`, `Part-12-Programming-and-Algorithms`, `Part-19-Capstone-Inventions` |
| **Audio / Visual লিংক** | [Lesson 19 অডিও স্ক্রিপ্ট (Plain-Text বাংলা)](lesson-19-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তুমি কৃষকদের জন্য একটি `ESP` স্মার্ট ওয়েদার স্টেশন বানিয়েছ যা প্রতি ১ সেকেন্ড পরপর তাপমাত্রা ও আর্দ্রতা বোর্ডের `Flash Memory`-তে সেভ করে। ল্যাবে ২ ঘণ্টা দারুণ চলল! কিন্তু মাঠে বসানোর মাত্র **২ দিন পরেই** `ESP` আর নতুন ডেটা সেভ করতে পারছে না, এবং একদিন হঠাৎ লোডশেডিং হওয়ার পর পুরো কনফিগারেশন ফাইল করাপ্ট (`Corrupted`) হয়ে ডিভাইস আর বুট হচ্ছে না! কেন মাত্র ৪৮ ঘণ্টায় মেমোরি চিপ মরে গেল?
* **প্রচলিত ভুল ধারণা (Common Myth):** নতুনরা ভাবেন, "কম্পিউটারের `RAM`-এর মতো `Flash Memory`-তেও যত খুশি বার লেখা ও মোছা যায়, আর ফাইল সেভ করার সময় কারেন্ট গেলে বড়জোর শেষ লাইনটা বাদ যাবে।" এটি ভয়ানক ভুল! `NOR Flash`-এর প্রতিটি সেক্টর মাত্র `~100,000` বার মোছা যায় (`P/E Cycle Limit`), আর সেক্টর মোছার মাঝপথে বিদ্যুৎ চলে গেলে পুরো `4 KB` সেক্টরের পুরনো ও নতুন দুই ডেটাই চিরতরে নষ্ট হয়ে যেতে পারে!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো, তোমার কাছে ৬৪ পাতার একটি খাতা আছে, আর তুমি পেন্সিল দিয়ে লিখে রাবার দিয়ে মুছে আবার লেখো। তুমি যদি ৬৩ পাতা খালি রেখে **শুধু ১ নম্বর পাতার একই লাইনে** প্রতিদিন হাজার বার লেখো আর রাবার দিয়ে ঘষে মোছো, তাহলে ২ দিনেই ওই জায়গার কাগজ ফুটো হয়ে ছিঁড়ে যাবে! কিন্তু তুমি যদি ১ নম্বর পাতায় লেখার পর ২ নম্বর, তারপর ৩ নম্বর — এভাবে ৬৪ পাতা ঘুরে ঘুরে লেখো, তবে খাতাটা বছরের পর বছর টিকবে! এটাই হলো **Wear Leveling**। আর **Copy-on-Write** মানে হলো: পুরনো পাতা ছেঁড়ার আগেই নতুন পাতায় পরিষ্কার করে লিখে তার নিচে সই (`CRC`) করে নেওয়া — যাতে লেখার মাঝখানে হঠাৎ আলো নিভে গেলেও পুরনো পাতাটা একদম অক্ষত থাকে!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি যদি কোনো গুরুত্বপূর্ণ ছবি আঁকতে গিয়ে পুরনো ভালো ছবিটা আগে ছিঁড়ে ফেলো, আর নতুন ছবি অর্ধেক আঁকার পরই কারেন্ট চলে যায়, তাহলে তোমার হাতে আর কোনো ছবিই থাকবে না! বুদ্ধিমানের কাজ হলো নতুন কাগজে ছবিটা পুরো শেষ করে তবেই পুরনোটা সরানো। ইলেকট্রনিক চিপগুলোও ঠিক এভাবেই নিজেদের ডেটা বাঁচায়!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (NOR Flash-এর পদার্থবিজ্ঞান — Write 1->0, Erase 0->1):** `Flash Memory` তৈরি হয় `Floating-Gate MOSFET` দিয়ে। এখানে ইলেকট্রন ঢুকিয়ে কোনো বিটকে `1` থেকে `0` করা সহজ, কিন্তু `0`-কে আবার `1` করতে হলে উচ্চ ভোল্টেজ দিয়ে পুরো একটি **`4 KB` সেক্টর একসাথে মুছতে (`Erase`)** হয়। প্রতিটি ইরেজ সাইকেলে ইনসুলেটর অক্সাইড স্তর একটু একটু করে ক্ষয় হয় (`~100,000` সাইকেল পর নষ্ট হয়ে যায়)।
2. **মৌলিক নিয়ম ২ (Wear Leveling + Log-Structured Batching):** প্রতিবার ১টি সংখ্যা সেভ করতে পুরো `4 KB` সেক্টর ইরেজ না করে, প্রথমে `RAM`-এ ডেটা জমিয়ে বা একই সেক্টরের ফাঁকা জায়গায় পরপর অ্যাপেন্ড (`Append`) করতে হয়। পুরো সেক্টর ভরলে পরের খালি সেক্টরে যেতে হয় — যাতে সব সেক্টর সমানভাবে ব্যবহৃত হয় (`Wear Leveling`)।
3. **মৌলিক নিয়ম ৩ (Power-Loss-Safe Atomic Commit — LittleFS ও NVS):** কখনোই পুরনো কনফিগারেশন ফাইল মুছে সেই একই জায়গায় নতুন ফাইল লেখা যাবে না! `LittleFS` ও `ESP NVS` প্রথমে একটি **নতুন ব্লকে** ডেটা লিখে তার `CRC32` চেকসাম যাচাই করে, এবং সবার শেষে একটি সিঙ্গেল অ্যাটমিক পয়েন্টার আপডেট করে। ফলে যেকোনো মিলিসেকেন্ডে ব্যাটারি খুলে নিলেও সিস্টেম আগের বৈধ অবস্থায় ফিরে আসে।

```mermaid
flowchart LR
    A["নতুন সেন্সর ডেটা (ESP RAM)"] --> B["নতুন খালি Flash ব্লক নির্বাচন (Wear Leveling)"]
    B --> C["ডেটা লেখা + CRC চেকসাম যোগ (Copy-on-Write)"]
    C -->|"মাঝপথে বিদ্যুৎ গেল"| D["অসম্পূর্ণ ব্লক বাতিল -> পুরনো বৈধ ব্লক অক্ষত"]
    C -->|"লেখা সম্পন্ন"| E["Atomic Commit -> নতুন ব্লক সক্রিয়"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র (Flash আয়ুষ্কাল ও Write Amplification):**
  $$\text{Lifespan (seconds)} = \frac{N_{\text{sectors}} \times C_{\text{endurance}} \times K_{\text{records/sector}}}{W_{\text{rate}} \times \text{WAF}}$$
  এখানে $N_{\text{sectors}}$ হলো ব্যবহৃত সেক্টর সংখ্যা, $C_{\text{endurance}} \approx 100{,}000$, $K_{\text{records/sector}}$ হলো প্রতি সেক্টর ইরেজের আগে কতগুলো রেকর্ড লেখা যায়, $W_{\text{rate}}$ হলো প্রতি সেকেন্ডে লেখার হার, এবং $\text{WAF}$ হলো `Write Amplification Factor`।

* **ESP-এর ৩টি জনপ্রিয় স্টোরেজ সিস্টেমের তুলনা:**

| ফাইলসিস্টেম / স্টোরেজ | Wear Leveling | Power-Loss Safety | সেরা ব্যবহার |
| :--- | :--- | :--- | :--- |
| **EEPROM Emulation (পুরনো)** | নেই (খুব দ্রুত নষ্ট হয়) | নেই | ব্যবহার করা উচিত নয় |
| **SPIFFS (পুরনো)** | সীমিত | দুর্বল (বিদ্যুৎ গেলে ফাইল নষ্ট হয়) | শুধু Read-Only ওয়েব ফাইল |
| **LittleFS (আধুনিক)** | ডাইনামিক `Wear Leveling` | **১০০% Power-Loss-Safe (`CoW`)** | ডেটা লগিং, ফাইল, কনফিগ JSON |
| **NVS (Non-Volatile Storage)** | পেজ-ভিত্তিক `Wear Leveling` | **১০০% Atomic + CRC32** | Wi-Fi পাসওয়ার্ড, `PID` গেইন, কাউন্টার |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Python সিমুলেশন):**

```python
# Flash Wear Leveling & Power-Loss-Safe Logging Simulation (NOR Flash)
# Typical ESP NOR Flash sector endurance = 100,000 Erase/Program cycles

endurance_cycles = 100_000
writes_per_hour = 3600  # Logging sensor reading every 1 second

# 1) Naive approach: erasing & rewriting the SAME sector every second
naive_hours = endurance_cycles / writes_per_hour
naive_days = naive_hours / 24.0

# 2) Wear-Leveling + Log-Structured Batching (64 sectors, 16 records per 4KB sector before erase)
sectors = 64
records_per_sector = 16
effective_writes = endurance_cycles * sectors * records_per_sector
leveled_years = (effective_writes / writes_per_hour) / (24.0 * 365.0)

print("=== 1. NOR Flash Lifespan Comparison (1 write/sec, 100k P/E Limit) ===")
print(f"Naive Single-Sector Overwrite : {naive_hours:6.1f} hours ({naive_days:.2f} days) -> DEAD!")
print(f"64-Sector Wear-Leveled + Batch: {leveled_years:6.2f} years -> FIELD-SAFE!")

# 2) Power-Loss-Safe Atomic Commit (CRC-checked Copy-on-Write)
def crc8(text):
    c = 0
    for ch in text.encode("utf-8"):
        c = (c * 31 + ch) & 0xFF
    return c

flash_slots = [
    {"seq": 10, "data": "temp=28.4,hum=72", "crc": crc8("temp=28.4,hum=72")},
    {"seq": 11, "data": "temp=28.9,h",      "crc": 0xAA},  # Corrupted mid-write power loss!
]

valid = [s for s in flash_slots if crc8(s["data"]) == s["crc"]]
recovered = max(valid, key=lambda s: s["seq"])
print("\n=== 2. Power-Loss Recovery (Copy-on-Write + CRC) ===")
print(f"Slot 11 Status : CORRUPTED (Power lost mid-write -> safely ignored)")
print(f"Recovered State: seq={recovered['seq']} | data='{recovered['data']}' (0% Data Corruption)")
```

* **যাচাইকৃত আউটপুট (`Verified Output`):**

```text
=== 1. NOR Flash Lifespan Comparison (1 write/sec, 100k P/E Limit) ===
Naive Single-Sector Overwrite :   27.8 hours (1.16 days) -> DEAD!
64-Sector Wear-Leveled + Batch:   3.25 years -> FIELD-SAFE!

=== 2. Power-Loss Recovery (Copy-on-Write + CRC) ===
Slot 11 Status : CORRUPTED (Power lost mid-write -> safely ignored)
Recovered State: seq=10 | data='temp=28.4,hum=72' (0% Data Corruption)
```

* **ফলাফল বিশ্লেষণ:** দেখো, প্রতি সেকেন্ডে একই সেক্টরে ওভাররাইট করলে মাত্র **`27.8` ঘণ্টায় (`1.16` দিনে)** তোমার `ESP` চিপের ফ্ল্যাশ মরে যাবে! অথচ `64`টি সেক্টরে `Wear Leveling` ও প্রতি সেক্টরে `16`টি রেকর্ড ব্যাচিং করলে সেই একই চিপ টানা **`3.25` বছর** চলবে (আর প্রতি ১০ সেকেন্ডে লগ করলে **৩২.৫ বছর**)! পাশাপাশি `Slot 11`-এ বিদ্যুৎ গিয়ে ডেটা ভাঙলেও `CRC` যাচাই করে সিস্টেম নিখুঁতভাবে `seq=10` রিকভার করেছে।

* **Edge Cases ও Failure Modes:**
  1. **Directory Exhaustion ও Full Flash:** `LittleFS`-এ যদি `95%+` জায়গা ভর্তি করে ফেলা হয়, তবে নতুন `Copy-on-Write` ব্লক রাখার জায়গা থাকে না এবং `Wear Leveling` থেমে গিয়ে বাকি কয়েকটি ব্লক দ্রুত নষ্ট হয়। তাই সবসময় অন্তত `15–20%` ফ্ল্যাশ খালি (`Over-Provisioning`) রাখতে হয়।
  2. **Brownout Corruption:** `Flash Erase/Write` চলাকালে ভোল্টেজ `2.7V`-এর নিচে নামলে ফ্ল্যাশ কন্ট্রোলার ভুল অ্যাড্রেসে ডেটা লিখে দিতে পারে; তাই `Hardware Brownout Detector` কখনোই বন্ধ করা যাবে না।
  3. **Bad Block ও Bit Flip:** চরম গরমে (`>85°C`) ফ্ল্যাশে চার্জ লিক হয়ে `Bit Flip` হতে পারে — গুরুত্বপূর্ণ ডেটার জন্য সবসময় `CRC32` রাখা বাধ্যতামূলক।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ইঞ্জিনিয়ার দ্রুত প্রোটোটাইপ ডেলিভারি দিতে গিয়ে `SPIFFS` বা ডিরেক্ট ফ্ল্যাশ রাইট ব্যবহার করে, কিন্তু মাঠে লোডশেডিংয়ের দেশে প্রোডাক্ট ব্যর্থ হয়ে কোম্পানির সুনাম নষ্ট হয়। |
| **Dominant Strategy** | প্রথম দিন থেকেই `NVS` (কনফিগের জন্য) ও `LittleFS` (লগিংয়ের জন্য) ব্যবহার করা এবং ল্যাবে ইচ্ছাকৃতভাবে ১০০ বার পাওয়ার প্লাগ টেনে খুলে (`Power-Cut Stress Test`) পরীক্ষা করা। |
| **Red-Ocean / Exploitation Trap** | "গ্রাহকের ওখানে তো ভালো ইউপিএস থাকবে!" — এই মিথ্যা আশায় `Power-Loss Safety` বাদ দেওয়া। বাংলাদেশের গ্রামাঞ্চলে দিনে বহুবার ভোল্টেজ ফ্লাকচুয়েশন হয়। |
| **Second-Order Effects** | `Power-Loss-Safe` ফার্মওয়্যার মানে জিরো ফিল্ড-ভিজিট ও জিরো ওয়ারেন্টি রিটার্ন — যা ছোট হার্ডওয়্যার স্টার্টআপকে লাভজনক করে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** `Wear Leveling` আমাদের জীবনের একটি গভীর ভারসাম্য শেখায় — একই মানুষ বা শরীরের একই অঙ্গের ওপর সব চাপ চাপালে তা দ্রুত ভেঙে পড়ে; কাজ ও দায়িত্ব সুন্দরভাবে বণ্টন করে নেওয়াই দীর্ঘস্থায়িত্বের রহস্য।
* **নৈতিক সীমারেখা (Red Lines):** কোনো ইঞ্জিনিয়ারের উচিত নয় জেনেশুনে এমন দুর্বল মেমোরি ডিজাইন (`Planned Obsolescence`) বাজারে ছাড়া যা ১–২ বছর পর নষ্ট হয়ে ক্রেতাকে নতুন ডিভাইস কিনতে বাধ্য করে।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যে সফটওয়্যার বা ডিভাইস বানাচ্ছি, তা কি শুধু আমার টেবিলের আরামদায়ক পরিবেশে চলে, নাকি সবচেয়ে কঠিন বাস্তব পরিস্থিতিতেও (`Power Cut`) মানুষের আমানত (ডেটা) রক্ষা করতে পারবে?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ (`ESP` + Supercapacitor "Last-Gasp" Save):** তুমি যদি `ESP`-এর পাওয়ার লাইনে একটি ছোট `0.47 F Supercapacitor` ও একটি ভোল্টেজ ডিটেক্টর পিন (`GPIO Interrupt`) যুক্ত করো, তবে মেইন বিদ্যুৎ চলে যাওয়ার সাথে সাথে `ESP` তা টের পেয়ে যাবে এবং সুপারক্যাপাসিটরের `200 ms` ব্যাকআপ শক্তিতে `RAM`-এর শেষ গুরুত্বপূর্ণ ডেটা `LittleFS`-এ নিরাপদে সেভ করে শান্তভাবে শাটডাউন হবে!
* **"What If?" চ্যালেঞ্জ:** একটি `ESP` ডিভাইসকে যদি ২০ বছর ধরে প্রতি মিনিটে একটি করে ডেটা সেভ করতে হয়, কিন্তু তোমার কাছে মাত্র `1 MB` ফ্ল্যাশ থাকে — তবে `RAM Buffering`, `Delta Compression` ও `Wear Leveling` মিলিয়ে তুমি কীভাবে এটি সম্ভব করবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ হোম এক্সপেরিমেন্ট ও Feynman Test):**
   - **কাগজ-পেন্সিল Wear Leveling পরীক্ষা:** একটি সাধারণ কাগজে `A` ও `B` দুটি অংশ নাও। `A` অংশের ঠিক একই বক্সে পেন্সিল দিয়ে সংখ্যা লিখে রাবার দিয়ে ঘষে মুছতে থাকো — দেখবে ১৫–২০ বারের মধ্যেই কাগজ পাতলা হয়ে ছিঁড়ে যাচ্ছে! এবার `B` অংশে ১০টি বক্স এঁকে পালাক্রমে লেখো — কাগজ ১০ গুণ বেশি টিকবে। এটাই `Flash Wear Leveling`!
   - **Feynman Test:** একজন নন-টেক বন্ধুকে "পুরনো ছবি ছেঁড়ার আগে নতুন ছবি আঁকা" গল্পটি দিয়ে `Copy-on-Write` বোঝাও।
2. **Level 2–3 (Builder / Engineer):** ওপরের Python কোডটি নিয়ে `write_interval` পরিবর্তন করো (`1s`, `10s`, `60s`) এবং `16` থেকে `64` সেক্টরের জন্য ফ্ল্যাশ আয়ুষ্কালের একটি টেবিল প্রিন্ট করো।
3. **PhD+ (Research & Invention):** `ESP-IDF` বা `Arduino`-তে `LittleFS` বনাম `FATFS` বনাম `NVS`-এর ওপর একটি স্বয়ংক্রিয় `Power-Cut Fuzz Tester` (আরেকটি `ESP` + `MOSFET` দিয়ে র‍্যান্ডম সময়ে পাওয়ার কেটে দেওয়া) ডিজাইন করো।

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

1. **`NOR Flash`-এ একটি মাত্র বাইট বদলাতে গেলে কেন পুরো `4 KB` সেক্টর মুছতে হয়?**
   <details>
   <summary>উত্তর দেখো</summary>
   কারণ NOR Flash-এ বিটকে 1 থেকে 0 করা গেলেও 0 থেকে 1-এ ফেরত নিতে হলে পুরো 4 KB সেক্টরে একসাথে ইরেজ ভোল্টেজ প্রয়োগ করতে হয়।
   </details>
2. **`LittleFS` বা `NVS` হঠাৎ বিদ্যুৎ চলে গেলেও ডেটা করাপ্ট হতে দেয় না কীভাবে?**
   <details>
   <summary>উত্তর দেখো</summary>
   তারা পুরনো ডেটা মুছে সেই জায়গায় না লিখে Copy-on-Write পদ্ধতিতে নতুন খালি ব্লকে ডেটা ও CRC চেকসাম লেখে এবং লেখা সম্পূর্ণ হলে তবেই অ্যাটমিকভাবে নতুন ব্লক সক্রিয় করে। মাঝপথে বিদ্যুৎ গেলে অসম্পূর্ণ ব্লক বাতিল হয় ও পুরনো বৈধ ডেটা অক্ষত থাকে।
   </details>
3. **ফ্ল্যাশ ফাইলসিস্টেম `100%` ভর্তি করে ফেলা বিপজ্জনক কেন?**
   <details>
   <summary>উত্তর দেখো</summary>
   খালি ব্লক না থাকলে Copy-on-Write এবং Wear Leveling ঠিকমতো কাজ করতে পারে না, ফলে বাকি অল্প কয়েকটি ব্লক দ্রুত ইরেজ হতে হতে নষ্ট হয়ে যায়।
   </details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (`Wear Leveling` ও `Copy-on-Write` সহজ ভাষায় বোঝাতে পারি)।
- [ ] `NOR Flash` P/E সাইকেল সীমা ও Python আয়ুষ্কাল + `CRC` রিকভারি সিমুলেশন যাচাই করেছি।
- [ ] `LittleFS`, `NVS` ও `Over-Provisioning`-এর গুরুত্ব বুঝেছি।
- [ ] **৳০ কাগজ-পেন্সিল Wear Leveling পরীক্ষা** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 18: Flex PCB, Rigid-Flex ও Thermal Vias](../19-flex-pcb-rigid-flex-and-thermal-via-design/lesson-18-flex-pcb-rigid-flex-and-thermal-via-design.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 20 (আসছে)` |
