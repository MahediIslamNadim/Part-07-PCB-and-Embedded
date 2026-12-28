# Lesson 14: Embedded Unit Testing, HIL (Hardware-in-the-Loop), Fault Injection ও Field Reliability — ফিল্ডে পাঠানোর আগেই ESP ফার্মওয়্যারকে ১০০% ক্র্যাশ-প্রুফ করার বিজ্ঞান

> **এক লাইনের মূল কথা:** "আমার টেবিলে তো ঠিকই চলেছিল!"—এই অভিশাপ থেকে মুক্ত হয়ে **Host-Based Unit Testing**, **Hardware-in-the-Loop (HIL)**, **Fault Injection** এবং **Self-Healing Firmware** দিয়ে বছরের পর বছর না থেমে চলার মতো ইন্ডাস্ট্রিয়াল-গ্রেড `ESP` ডিভাইস তৈরির বাস্তব দক্ষতা অর্জন করবে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-07-PCB-and-Embedded` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 05: Deep Sleep, Watchdog ও OTA](../06-low-power-and-ota/lesson-05-esp-deep-sleep-watchdog-and-ota-updates.md), [Lesson 07: Logic Analyzer ও Debugging](../08-debugging-and-hardware-testing/lesson-07-logic-analyzer-oscilloscope-serial-debugging-on-esp.md), [Lesson 13: BLE, Matter ও Provisioning](../14-ble-matter-thread-and-iot-provisioning/lesson-13-ble-gatt-matter-thread-and-esp-iot-provisioning.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-06-Electronics-Fundamentals`, `Part-11-Drones-and-Aerodynamics`, `Part-12-Programming-and-Algorithms`, `Part-19-Capstone-Inventions` |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain Text)](lesson-14-audio-script.txt) |

---

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তুমি দারুণ একটি `ESP`-ভিত্তিক স্মার্ট সেচ পাম্প কন্ট্রোলার বানালে। তোমার ঘরের টেবিলে বসে ৭ দিন টানা একদম নিখুঁতভাবে চলল! খুশি হয়ে গ্রামের ক্ষেতে বসিয়ে দিয়ে এলে। কিন্তু মাত্র ৩ দিন পর কৃষক ফোন করে বলল—"ভাই, মেশিনটা হ্যাং হয়ে পাম্প সারা রাত চালিয়ে জমি ডুবিয়ে দিয়েছে!" গিয়ে দেখলে: বৃষ্টিতে মাটির সেন্সরের তার সামান্য লুজ হয়ে `I2C` বাস আটকে দিয়েছিল, আর তোমার কোড `while` লুপে চিরকালের জন্য অপেক্ষা করতে গিয়ে `MOSFET` পিনটিকে `HIGH` অবস্থায় লক করে রেখেছিল! প্রশ্ন হলো: ফিল্ডে পাঠানোর আগেই টেবিলে বসে কীভাবে আমরা এই ভয়ংকর বিপর্যয়গুলো আগেই ধরে ফেলব?
* **প্রচলিত ভুল ধারণা (Common Myth):** বেশিরভাগ শখের নির্মাতা মনে করে, "কোড কম্পাইল হয়েছে আর ১ ঘণ্টা চালু রেখে কোনো এরর আসেনি মানেই প্রোডাক্ট রেডি!" বাস্তবে ফিল্ড হলো একটি শত্রুভাবাপন্ন জগত—যেখানে ভোল্টেজ ওঠানামা (Brownout), সেন্সর খোলা পড়া, Wi-Fi ড্রপ হওয়া, Flash মেমোরি ক্ষয়ে যাওয়া এবং `millis()` ওভারফ্লো (৪৯.৭ দিন পর!)—এসবই ঘটবেই!

---

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** মনে করো তুমি একটি খেলনা নৌকা বানিয়েছ এবং ঘরের বালতির স্থির পানিতে ভাসিয়ে দেখেছ—খুব সুন্দর ভাসছে! কিন্তু সমুদ্রের ঢেউয়ে ছাড়ার আগে একজন বুদ্ধিমান জাহাজ নির্মাতা কী করে? সে নৌকাটিকে আগে একটি বড় ঢেউয়ের ট্যাংকে ছেড়ে ইচ্ছাকৃতভাবে জোরে ঢেউ তোলে, ঝড়ের বাতাস দেয়, একপাশে ভারী পাথর চাপায়—যাতে নৌকাটি ডুবলে ঘরের ভেতরেই ডোবে এবং সে তা মেরামত করে মজবুত করতে পারে! এমবেডেড ইঞ্জিনিয়ারিংয়ে ইচ্ছাকৃতভাবে সেন্সরের তার খুলে, পাওয়ার কমিয়ে ও ভুল ডেটা পাঠিয়ে `ESP`-কে পরীক্ষা করার এই পদ্ধতিকেই বলে **Fault Injection** ও **Hardware-in-the-Loop (HIL) Testing**।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, বিমান আকাশে ওড়ানোর আগে পাইলটরা কেন সিমুলেটরে ইচ্ছাকৃতভাবে ইঞ্জিন বন্ধ করে প্র্যাকটিস করেন? তোমার কী মনে হয়, আমাদের বানানো কোনো রোবট বা `ESP` যন্ত্রকে বাইরে পাঠানোর আগে যদি আমরা ইচ্ছাকৃতভাবে তার সেন্সর খুলে দিই, তবে যন্ত্রটির কী করা উচিত—হ্যাং হয়ে যাওয়া, নাকি নিরাপদে বন্ধ হয়ে সতর্কবার্তা দেওয়া?"

---

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (HAL + Host-Based Unit Testing):** যদি তোমার `ESP` কোডের লজিক সরাসরি `digitalWrite()` বা `analogRead()`-এর সাথে জড়িয়ে থাকে, তবে হার্ডওয়্যার ছাড়া তা টেস্ট করা যায় না। কিন্তু তুমি যদি হার্ডওয়্যারকে একটি **HAL (Hardware Abstraction Layer)** দিয়ে আলাদা করো, তবে তোমার পিসিতেই ১ সেকেন্ডে ১০,০০০টি কাল্পনিক সেন্সর মান (যেমন `-999°C`, `NaN`, বা শর্ট-সার্কিট ভোল্টেজ) দিয়ে ফার্মওয়্যার লজিক পরীক্ষা (**Unit Testing**) করতে পারবে!
2. **মৌলিক নিয়ম ২ (HIL — Hardware-in-the-Loop):** Unit Test লজিক যাচাই করে, কিন্তু আসল চিপের টাইমিং, র‍্যাম ও `GPIO` যাচাই করতে লাগে **HIL Rig**। এখানে একটি পিসি (Python স্ক্রিপ্ট) বা দ্বিতীয় একটি `ESP` স্বয়ংক্রিয়ভাবে তোমার মূল `ESP` বোর্ডের পিনে ভোল্টেজ দেয়, সেন্সর সিমুলেট করে, হঠাৎ পাওয়ার কেটে দেয় (Power Cycling) এবং Serial লগ পড়ে যাচাই করে বোর্ডটি ঠিকমতো রিকভার করল কি না!
3. **কারণ ও ফলাফল (Fail-Safe Default ও Self-Healing):** ইন্ডাস্ট্রিয়াল ফার্মওয়্যারের প্রথম আইন হলো **Fail-Safe Default**—সেন্সর নষ্ট হলে, মেমোরি ভরলে বা `Watchdog` রিসেট হলে পাম্প, হিটার বা ড্রোন মোটর যেন স্বয়ংক্রিয়ভাবে **OFF (Safe State)** হয়ে যায়, কখনোই ON অবস্থায় আটকে না থাকে।

```mermaid
flowchart LR
    A["Firmware Code (HAL + Logic)"] --> B["Host Unit Tests (PC-তে ১০,০০০+ Edge Case)"]
    B --> C["HIL Test Rig (Python + Relay + Fault Injection)"]
    C --> D{"সব Fault থেকে Safe Recovery?"}
    D -- "না (Hang বা Wrong Pin)" --> E["Bug Fix ও Regression Test যোগ"]
    E --> A
    D -- "হ্যাঁ (100% Pass)" --> F["Field Deployment (OTA + Watchdog + Safe State)"]
```

---

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**

  ১. **Reliability Function ও MTBF (Mean Time Between Failures):**
  যদি একটি ডিভাইসের কনস্ট্যান্ট ফেইলিওর রেট $\lambda$ হয়, তবে সময় $t$ পর্যন্ত ডিভাইসটি না নষ্ট হয়ে টিকে থাকার সম্ভাবনা:
  $$R(t) = e^{-\lambda t} = e^{-\frac{t}{\text{MTBF}}}$$
  **বাস্তব হিসাব:** একটি ডিভাইসের $\text{MTBF} = 10,000\text{ ঘণ্টা}$ ($\approx 1.14\text{ বছর}$) হলে, ১ বছর ($8,760\text{ ঘণ্টা}$) পর সেটি অক্ষত থাকার সম্ভাবনা মাত্র $e^{-0.876} \approx 41.6\%$! তাই ৯৫% নির্ভরযোগ্যতা পেতে হলে MTBF-কে প্রত্যাশিত আয়ুর চেয়ে প্রায় ২০ গুণ বড় হতে হয়।

  ২. **Flash Wear-Out Calculation (NVS / EEPROM আয়ু):**
  সাধারণ NOR Flash-এর আয়ু প্রায় $100,000$ Erase/Write সাইকেল। তুমি যদি প্রতি ১ সেকেন্ডে সেন্সর ডেটা Flash-এ সেভ করো:
  $$T_{\text{dead}} = \frac{100,000\text{ sec}}{3600} \approx 27.8\text{ ঘণ্টা!}$$
  অর্থাৎ মাত্র ১ দিনেই তোমার `ESP`-এর Flash চিপ চিরতরে নষ্ট হয়ে যাবে! সমাধান: RAM-এ বাফার করে প্রতি ১০ মিনিটে বা কেবল মান বদলালে Wear-Leveling সহ লেখা।

* **তুলনামূলক সারণি (Embedded Testing-এর ৪ স্তর):**

| পরীক্ষার স্তর | কোথায় চলে? | কী ধরে ফেলে? | গতি | খরচ |
| :--- | :--- | :--- | :--- | :--- |
| **1. Host Unit Test** | PC (C/C++ / PlatformIO) | লজিক বাগ, `NaN`, ওভারফ্লো, স্টেট মেশিন | মিলিসেকেন্ড | ৳০ |
| **2. Fault Injection** | টেবিলে আসল `ESP` | তার খোলা, I2C লকআপ, Brownout রিসেট | কয়েক মিনিট | ৳০ |
| **3. HIL Automation** | PC + Relay + ২য় `ESP` | রিগ্রেশন বাগ, রাতভর পাওয়ার-সাইকেল স্ট্রেস | ঘণ্টাব্যাপী (অটো) | কম |
| **4. Burn-In / Soak Test** | গরম/আর্দ্র বক্সে ৭২ ঘণ্টা | মেমোরি লিক (Heap Fragmentation), থার্মাল ড্রাইফট | ৩–৭ দিন | কম |

* **কোড / সিস্টেম ডিজাইন (C++ — Mockable HAL, Fail-Safe Pump Controller ও Unit Test):**

```cpp
#include <iostream>
#include <cmath>
#include <cassert>

// ১. Hardware Abstraction Layer (HAL) — আসল ESP ও PC টেস্ট দুটোতেই চলবে
struct PumpDecision {
    bool pump_on;
    const char* reason;
};

// বিশুদ্ধ লজিক ফাংশন (Pure Function — কোনো হার্ডওয়্যার ডিপেন্ডেন্সি নেই)
PumpDecision evaluate_pump(float moisture_pct, bool sensor_ok, uint32_t run_seconds, uint32_t max_run_sec = 600) {
    // Fail-Safe 1: সেন্সর নষ্ট, NaN, বা অবাস্তব মান হলে পাম্প নিশ্চিত OFF
    if (!sensor_ok || std::isnan(moisture_pct) || moisture_pct < 0.0f || moisture_pct > 100.0f) {
        return {false, "FAILSAFE_SENSOR_FAULT"};
    }
    // Fail-Safe 2: সর্বোচ্চ অনুমোদিত সময়ের বেশি চললে জোরপূর্বক OFF (পানির ট্যাংক/জমি রক্ষা)
    if (run_seconds >= max_run_sec) {
        return {false, "FAILSAFE_MAX_RUNTIME_EXCEEDED"};
    }
    // স্বাভাবিক Hysteresis কন্ট্রোল
    if (moisture_pct < 30.0f) {
        return {true, "SOIL_DRY_PUMP_ON"};
    }
    return {false, "SOIL_OK_PUMP_OFF"};
}

// ২. Host-Based Unit Tests (ফ্ল্যাশ করার আগেই PC-তে চালিয়ে প্রমাণ করো)
int main() {
    assert(evaluate_pump(20.0f, true, 10).pump_on == true);        // শুকনো মাটি -> ON
    assert(evaluate_pump(20.0f, false, 10).pump_on == false);      // সেন্সর খোলা -> FAILSAFE OFF!
    assert(evaluate_pump(NAN, true, 10).pump_on == false);         // NaN ডেটা -> FAILSAFE OFF!
    assert(evaluate_pump(-5.0f, true, 10).pump_on == false);       // শর্ট-সার্কিট মান -> FAILSAFE OFF!
    assert(evaluate_pump(15.0f, true, 650).pump_on == false);      // ৬০০ সেকেন্ড পার -> FAILSAFE OFF!
    std::cout << "All 5 Fail-Safe Unit Tests PASSED!" << std::endl;
    return 0;
}
```

* **Edge Cases ও Failure Modes:**
  1. **I2C Bus Lockup (SDA Stuck Low):** `ESP` যদি I2C সেন্সর পড়ার মাঝখানে রিসেট হয়, তবে সেন্সরটি `SDA` লাইনকে `LOW` করে আটকে রাখতে পারে এবং এরপর `ESP` রিবুট হয়েও আর সেন্সর পড়তে পারে না। সমাধান: বুট করার সময় `SCL` পিনে **৯টি ম্যানুয়াল ক্লক পালস** দিয়ে বাস আনলক করা!
  2. **Heap Fragmentation (Arduino `String` ফাঁদ):** `ESP`-এ লুপের ভেতর বারবার `String` কনক্যাটেনেশন করলে র‍্যাম টুকরো টুকরো হয়ে যায় এবং ঠিক ৫ দিন পর বোর্ড হঠাৎ ক্র্যাশ করে। ইন্ডাস্ট্রিয়াল কোডে সবসময় ফিক্সড-সাইজ `char buf[64]` ও `snprintf()` ব্যবহার করতে হয়।
  3. **`millis()` 49.7-Day Rollover:** `if (millis() > next_time)` লিখলে ৪৯.৭ দিন পর কোড চিরতরে হ্যাং হয়ে যায়! সবসময় `if ((uint32_t)(millis() - last_time) >= interval)` লিখতে হয়—এতে ওভারফ্লো হলেও বিয়োগফল শতভাগ সঠিক থাকে।

---

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | হার্ডওয়্যার স্টার্টআপ, ইঞ্জিনিয়ার এবং গ্রাহক। ডেডলাইনের চাপে অনেকেই টেস্টিং বাদ দিয়ে দ্রুত ডিভাইস শিপ করে দেয়। |
| **Dominant Strategy** | ফিল্ডে একটি বাগ ঠিক করতে (Truck Roll / Recall) যে খরচ হয়, তা টেবিলে বসে Unit Test ও HIL চালানোর খরচের চেয়ে **১০০ গুণ বেশি**। তাই শুরুতেই Automated Testing ও Fail-Safe বানানোই সবচেয়ে লাভজনক। |
| **Red-Ocean / Exploitation Trap** | সস্তা IoT ডিভাইসগুলো টেস্টিং ছাড়া বাজারে ছেড়ে দেওয়া হয়; ৬ মাস পর সেগুলো হ্যাং হয়, ব্যাটারি ফোলায় বা হ্যাক হয়—যার ফলে পুরো ব্র্যান্ডের আস্থা চিরতরে ধ্বংস হয়। |
| **Second-Order Effects** | যখন তুমি একটি রিপেয়ার-প্রুফ, ক্র্যাশ-প্রুফ ও স্বয়ংক্রিয়ভাবে রিকভার করা `ESP` প্রোডাক্ট বানাও, তখন গ্রাহকরা রাতে নিশ্চিন্তে ঘুমাতে পারে এবং মুখে মুখে তোমার সুনাম ছড়িয়ে পড়ে। |

---

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** একজন প্রকৃত ইঞ্জিনিয়ার কখনো ভাবে না "আমার কোডে কোনো ভুল নেই"—বরং সে বিনয়ের সাথে ধরে নেয় "বাস্তব দুনিয়ায় কোনো না কোনো দিন সবকিছুই ব্যর্থ হতে পারে, তাই আমার সিস্টেমকে নিরাপদে ব্যর্থ (Fail Safely) হতে শিখতে হবে।"
* **নৈতিক সীমারেখা (Red Lines):** কৃষি পাম্প, বন্যা সতর্কতা, গ্যাস লিক অ্যালার্ম বা মেডিকেল ডিভাইসের মতো নিরাপত্তা-সংশ্লিষ্ট (Safety-Critical) হার্ডওয়্যারে টেস্টিং ছাড়া বা Fail-Safe ছাড়া ফার্মওয়্যার ছেড়ে দেওয়া মানুষের জীবন ও সম্পদের প্রতি চরম অবহেলা ও আমানতের খেয়ানত।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যে হার্ডওয়্যার বা সফটওয়্যারটি অন্যের হাতে তুলে দিচ্ছি, সেটি যদি আমার নিজের পরিবার বা মা-বাবার নিরাপত্তার কাজে লাগত, তবে কি আমি এই পরিমাণ টেস্টিং নিয়ে নিশ্চিন্ত থাকতে পারতাম?

---

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:**
  * **Cloud Computing — Netflix Chaos Monkey (Part 12 & 13):** Netflix যেমন প্রোডাকশনে ইচ্ছাকৃতভাবে নিজেদের সার্ভার বন্ধ করে পরীক্ষা করে সাইট চালু থাকে কি না, এমবেডেড ইঞ্জিনিয়ারিংয়ে **Fault Injection** হলো হার্ডওয়্যারের সেই "Chaos Monkey"!
  * **Biology & Immune System (Part 01):** মানুষের শরীরের ভ্যাকসিনও আসলে একটি নিয়ন্ত্রিত **Fault Injection**—ছোট ও নিরাপদ বিপদের সাথে পরিচয় করিয়ে শরীরকে বড় বিপদের জন্য প্রস্তুত করা!
  * **Aviation Safety (Part 11):** উড়োজাহাজের ফ্লাইট সফটওয়্যার (DO-178C) শতভাগ ব্রাঞ্চ কভারেজ ও HIL সিমুলেশন ছাড়া আকাশে ওড়ার অনুমতি পায় না।
* **"What If?" চ্যালেঞ্জ:** তুমি যদি দুটি সস্তা `ESP` বোর্ড দিয়ে একটি **৳১,০০০ মিনি HIL টেস্ট ল্যাব** বানাও—যেখানে "Tester ESP" প্রতি ৫ মিনিটে একটি রিলে দিয়ে "Target ESP"-এর পাওয়ার কাটবে, ইচ্ছাকৃতভাবে সেন্সর লাইন ডিসকানেক্ট করবে এবং UART লগ পড়ে টেলিগ্রামে পাস/ফেইল রিপোর্ট পাঠাবে—তাহলে এর ওয়্যারিং ডায়াগ্রাম কেমন হবে?

---

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট — "Chaos Monkey" পেপার ও টেবিল অডিট):**
   * তোমার বানানো যেকোনো একটি `ESP` বা ইলেকট্রনিক্স প্রজেক্ট (বা একটি কাল্পনিক স্মার্ট ফ্যান/পাম্প) নাও এবং নিচের ৫টি "হামলা" চালিয়ে খাতায় লেখো কী ঘটে:
     1. চলন্ত অবস্থায় সেন্সরের তার খুলে ফেলো।
     2. Wi-Fi রাউটার বন্ধ করে দাও।
     3. ২ সেকেন্ডের জন্য পাওয়ার কেটে আবার দাও।
     4. সেন্সরে অস্বাভাবিক মান (যেমন হাত দিয়ে গরম বা শর্ট) দাও।
     5. বাটন টানা ১০ সেকেন্ড চেপে ধরে রাখো।
   * প্রতিটি ক্ষেত্রে তোমার সিস্টেম নিরাপদ অবস্থায় (Safe State) রিকভার করে কি না, তা নোট করো!
2. **Level 2–3 (Builder / Engineer):**
   * উপরের C++ `evaluate_pump()` কোডটি কম্পাইল করে চালাও (`g++ test.cpp -o test && ./test`), তারপর এতে **Hysteresis** (যেমন: আর্দ্রতা `< 30%` হলে ON এবং `> 50%` হলে OFF, যাতে পাম্প বারবার অন-অফ না হয়) যোগ করে আরও ৩টি নতুন Unit Test লেখো।
3. **PhD+ (Research & Invention):**
   * **Hardware Watchdog (External TPL5010 / MAX706)** বনাম `ESP`-এর **Internal Task Watchdog (TWDT)**-এর সীমাবদ্ধতা তুলনা করো এবং দেখাও কেন একটি সম্পূর্ণ ফ্রিজ হয়ে যাওয়া ক্লক অসিলেটর থেকে কেবল এক্সটার্নাল হার্ডওয়্যার ওয়াচডগই সিস্টেমকে বাঁচাতে পারে।

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. `ESP`-এর Flash মেমোরিতে প্রতি ১ সেকেন্ডে ডেটা সেভ করলে কয়েক দিনের মধ্যেই বোর্ড নষ্ট হয়ে যায় কেন?
2. `millis()` ওভারফ্লো (৪৯.৭ দিন পর) থেকে বাঁচতে টাইমার চেক করার সঠিক গাণিতিক নিয়ম কোনটি?
3. **Host-Based Unit Testing** এবং **Hardware-in-the-Loop (HIL)** টেস্টিংয়ের মধ্যে মূল পার্থক্য কী?

---

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (সমুদ্রের ঢেউয়ের ট্যাংকে নৌকা পরীক্ষার গল্প দিয়ে শিশুকে HIL ও Fault Injection বোঝাতে পারি)।
- [ ] `HAL`, `Fail-Safe Default`, `Flash Wear-Out` ও `millis() Rollover` বুঝেছি।
- [ ] `Game Theory` (Recall Cost বনাম Upfront Testing) এবং Safety-Critical নৈতিক সীমারেখা বিশ্লেষণ করেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ Chaos Monkey অডিট বা C++ Unit Test) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 13: BLE (GATT), Matter, Thread ও Provisioning](../14-ble-matter-thread-and-iot-provisioning/lesson-13-ble-gatt-matter-thread-and-esp-iot-provisioning.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 15 (আসছে)` |
