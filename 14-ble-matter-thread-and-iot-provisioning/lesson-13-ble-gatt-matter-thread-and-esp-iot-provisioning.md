# Lesson 13: BLE (GATT), Matter, Thread ও ESP Zero-Touch Provisioning — স্মার্টফোন কীভাবে কোড না বদলেই ESP ডিভাইসে Wi-Fi ও ডেটা সেট করে?

> **এক লাইনের মূল কথা:** হার্ডকোডেড Wi-Fi পাসওয়ার্ড বাদ দিয়ে কীভাবে Bluetooth Low Energy (`BLE GATT`), `SoftAP` Zero-Touch Provisioning এবং `Thread / Matter` স্ট্যান্ডার্ড ব্যবহার করে প্রোডাক্ট-গ্রেড, ব্যাটারি-সাশ্রয়ী ও যেকোনো বাড়িতে সহজে সেটআপযোগ্য `ESP` IoT ডিভাইস তৈরি করতে হয়, তা আয়ত্ত করা।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-07-PCB-and-Embedded` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৯০ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 12: DMA, Bare-Metal Registers ও Hardware Acceleration](../13-dma-bare-metal-registers-and-hardware-acceleration/lesson-12-dma-bare-metal-registers-and-esp-hardware-acceleration.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-14-Networking-and-Security`, `Part-17-CAD-and-Product-Design`, `Part-19-Capstone-Inventions` |
| **Audio / Visual লিংক** | [Lesson 13 অডিও স্ক্রিপ্ট](lesson-13-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরো, তুমি তোমার `ESP` দিয়ে চমৎকার একটি স্মার্ট বাল্ব বা ফার্ম সেন্সর বানিয়ে ১০০ জন ক্রেতার কাছে বিক্রি করলে। কিন্তু তুমি কোডের ভেতরে তোমার নিজের বাড়ির Wi-Fi নাম আর পাসওয়ার্ড (`"MyHomeWiFi"`) লিখে ফ্ল্যাশ করে দিয়েছ! এখন ক্রেতা বাসায় গিয়ে ডিভাইসটা চালু করলে তো তার বাসার Wi-Fi-তে কানেক্ট হবে না—আর সাধারণ ক্রেতা নিশ্চয়ই ল্যাপটপ আর USB কেবল লাগিয়ে C++ কোড এডিট করবে না! তাহলে বাজারের স্মার্ট বাল্ব, স্মার্টওয়াচ বা `ESP` ডিভাইসগুলো কেবল ফোনে একটা QR কোড স্ক্যান করলেই কীভাবে ১ মিনিটে নতুন Wi-Fi-তে যুক্ত হয়ে যায়?
* **প্রচলিত ভুল ধারণা (Common Myth):** নতুন শিক্ষার্থীরা মনে করে Bluetooth মানেই অনেক ব্যাটারি খায় এবং কেবল গান শোনার জন্য। বাস্তবে, **BLE (Bluetooth Low Energy)** সাধারণ Bluetooth Classic থেকে সম্পূর্ণ আলাদা—একটি ছোট্ট কয়েন ব্যাটারিতে একটি BLE সেন্সর টানা ১–২ বছর চলতে পারে!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** একটি শান্ত লাইব্রেরির কথা ভাবো। **BLE Advertising** হলো একজন লাইব্রেরিয়ানের হাতে থাকা ছোট্ট সাইনবোর্ড, যেখানে লেখা—"আমি এখানে আছি, আমার কাছে তাপমাত্রা আর লাইট সুইচের বই আছে!" আর **GATT (Generic Attribute Profile)** হলো লাইব্রেরির সুন্দর সাজানো আলমারি: প্রতিটি তাক হলো একটি **Service** (যেমন: তাপমাত্রা সার্ভিস), আর তাকের প্রতিটি বই হলো একটি **Characteristic** (যেমন: বর্তমান তাপমাত্রা পড়া `Read`, বাল্ব অন-অফ করা `Write`, বা তাপমাত্রা বদলালে নিজেই জানানো `Notify`)! ফোন এসে নির্দিষ্ট বইটি পড়ে বা লিখে চলে যায়—বাকি ৯৯.৯% সময় `ESP` ঘুমিয়ে থাকে!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, স্মার্টওয়াচ বা ফিটনেস ব্যান্ড সপ্তাহের পর সপ্তাহ চার্জ ছাড়াই চলে আর ফোনে ঠিকই সময় ও ধাপ পাঠিয়ে দেয়? তোমার কী মনে হয়, সে কি সারাক্ষণ ফোনের সাথে কথা বলতে থাকে, নাকি ঘুমিয়ে থেকে শুধু দরকারি ১ সেকেন্ডের জন্য জেগে খবর দিয়ে আবার ঘুমিয়ে পড়ে?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (BLE Advertising ও GATT Architecture):** BLE ডিভাইস (Peripheral / Server) নির্দিষ্ট সময় পরপর (যেমন প্রতি ১০০ ms থেকে ১ সেকেন্ড) মাত্র ১ মিলিসেকেন্ড জেগে ৩টি ডেডিকেটেড চ্যানেলে (37, 38, 39) ক্ষুদ্র Advertising প্যাকেট পাঠায়। স্মার্টফোন (Central / Client) কানেক্ট করলে GATT-এর মাধ্যমে **UUID** ধরে সুনির্দিষ্ট ডেটা Read, Write বা Notify করে।
2. **মৌলিক নিয়ম ২ (Zero-Touch Provisioning — NVS সংরক্ষণ):** প্রোডাক্ট-গ্রেড `ESP` ফার্মওয়্যার চালু হয়েই প্রথমে নিজের **NVS (Non-Volatile Storage)** ফ্ল্যাশ মেমরি চেক করে। সেখানে কোনো Wi-Fi ক্রেডেনশিয়াল না থাকলে এটি স্বয়ংক্রিয়ভাবে **Provisioning Mode** (BLE বা অস্থায়ী Wi-Fi Captive Portal) চালু করে। ক্রেতা ফোনে নিজের Wi-Fi নাম ও পাসওয়ার্ড দিলে `ESP` তা এনক্রিপ্টেড অবস্থায় NVS-এ সেভ করে রিবুট করে এবং এরপর আজীবন ওই Wi-Fi-তেই যুক্ত হয়!
3. **মৌলিক নিয়ম ৩ (Thread ও Matter — ভবিষ্যতের ইউনিভার্সাল ভাষা):** আগে Philips-এর বাল্বের জন্য এক অ্যাপ, Xiaomi-র জন্য আরেক অ্যাপ লাগত। **Matter** হলো একটি ওপেন-সোর্স ইউনিভার্সাল অ্যাপ্লিকেশন ভাষা (Apple, Google, Amazon ও `ESP` সবাই এটি সমর্থন করে), যা Wi-Fi এবং কম বিদ্যুতের **Thread** (IPv6-ভিত্তিক সেলফ-হিলিং মেশ নেটওয়ার্ক)-এর ওপর চলে—ফলে কোনো ক্লাউড সার্ভার ছাড়াই ঘরের ভেতরে সব ব্র্যান্ডের ডিভাইস একসাথে কাজ করে!

```mermaid
flowchart LR
    A["নতুন ESP ডিভাইস পাওয়ার অন"] --> B{"NVS ফ্ল্যাশে Wi-Fi সেভ আছে?"}
    B -- "না (প্রথম সেটআপ)" --> C["BLE / Captive Portal Provisioning চালু"]
    C --> D["ফোন অ্যাপ / QR কোড দিয়ে Wi-Fi ও Key পাঠানো"]
    D --> E["NVS-এ এনক্রিপ্টেড সেভ ও রিবুট"]
    E --> B
    B -- "হ্যাঁ" --> F["স্বাভাবিক অপারেশন (Wi-Fi / Matter / Thread / Deep Sleep)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **BLE কয়েন-ব্যাটারি লাইফ সমীকরণ:**
  একটি `CR2032` কয়েন ব্যাটারির ক্ষমতা $C = 220\text{ mAh}$। ধরা যাক একটি BLE সেন্সর প্রতি $T = 1000\text{ ms}$ (১ সেকেন্ড) পরপর $t_{\text{tx}} = 2\text{ ms}$ ধরে $I_{\text{tx}} = 10\text{ mA}$ কারেন্টে Advertising পাঠায় এবং বাকি $998\text{ ms}$ ঘুমায় ($I_{\text{sleep}} = 0.005\text{ mA} = 5\text{ }\mu\text{A}$)। তাহলে গড় কারেন্ট:
  $$I_{\text{avg}} = \frac{10 \times 2 + 0.005 \times 998}{1000} \approx 0.025\text{ mA} = 25\text{ }\mu\text{A}$$
  ব্যাটারি লাইফ (৮০% ব্যবহারযোগ্য ক্ষমতা ধরে):
  $$\text{Hours} = \frac{220 \times 0.80}{0.025} = 7040\text{ ঘণ্টা} \approx 293\text{ দিন (প্রায় ১০ মাস!)}$$
  যদি Advertising Interval ২ সেকেন্ড করা হয়, তবে এটি অনায়াসে **১.৫ বছরের বেশি** চলবে!

* **তুলনামূলক বিশ্লেষণ (Wi-Fi বনাম BLE বনাম Thread/Matter):**

| বৈশিষ্ট্য | Wi-Fi (802.11) | BLE (Bluetooth Low Energy) | Thread + Matter |
| :--- | :--- | :--- | :--- |
| **ডেটা রেট** | উচ্চ (১০–৫০০ Mbps) | কম (১–২ Mbps, ক্ষুদ্র প্যাকেট) | কম (২৫০ kbps, সেন্সর/সুইচ) |
| **বিদ্যুৎ খরচ** | বেশি (৮০–২৫০ mA) | অতি কম (কয়েন ব্যাটারিতে ১+ বছর) | অতি কম (মেশ + ব্যাটারি নোড) |
| **নেটওয়ার্ক ধরন** | Star (রাউটার নির্ভর) | Point-to-Point / Broadcast | Self-Healing IPv6 Mesh |
| **সেরা ব্যবহার** | ভিডিও স্ট্রিম, OTA, ক্লাউড API | ফোন সেটআপ (Provisioning), ওয়্যারেবল | স্মার্ট হোম, অফলাইন লোকাল অটোমেশন |

* **কোড / সিমুলেশন (Python-এ BLE GATT Server ও Zero-Touch Provisioning স্টেট মেশিন):**

```python
class ESPDeviceSim:
    """ESP-এর NVS + BLE GATT Provisioning স্টেট মেশিন সিমুলেশন।"""
    def __init__(self):
        self.nvs_storage = {}
        self.gatt_services = {
            "0x181A (Env Sensing)": {"0x2A6E (Temp)": 28.4},
            "0xFF01 (Provisioning)": {"SSID": "", "PASS": "", "PoP_Verified": False},
        }

    def boot(self):
        if "wifi_ssid" in self.nvs_storage:
            return f"[BOOT] NVS থেকে '{self.nvs_storage['wifi_ssid']}'-এ অটো-কানেক্ট সফল!"
        return "[BOOT] NVS খালি -> BLE Advertising চালু ('ESP_PROV_84A2')..."

    def ble_provision(self, pop_pin, ssid, password):
        # Proof of Possession (PoP) পিন যাচাই ছাড়া পাসওয়ার্ড নেবে না
        if pop_pin != "482910":
            return "[SECURITY] ভুল PoP পিন! Provisioning বাতিল।"
        self.nvs_storage["wifi_ssid"] = ssid
        self.nvs_storage["wifi_pass_enc"] = f"AES256({len(password)} chars)"
        return "[BLE GATT] ক্রেডেনশিয়াল NVS-এ এনক্রিপ্টেড সেভ হয়েছে। রিবুট হচ্ছে..."

dev = ESPDeviceSim()
print(dev.boot())
print(dev.ble_provision("000000", "HomeNet", "secret123"))
print(dev.ble_provision("482910", "HomeNet", "secret123"))
print(dev.boot())
```

* **Edge Cases ও Failure Modes:**
  1. **Unencrypted Provisioning Hijack:** BLE Provisioning-এ যদি **Proof of Possession (PoP)** (যেমন ডিভাইসের গায়ে থাকা QR কোড/পিন) না থাকে, তবে পাশের বাড়ির কেউ তোমার নতুন `ESP` ডিভাইসটি নিজের ফোনে পেয়ার করে দখল করে নিতে পারে!
  2. **Factory Reset না থাকা:** ক্রেতা যদি তার বাসার Wi-Fi রাউটার বা পাসওয়ার্ড বদলে ফেলে, তবে ডিভাইসে একটি ফিজিক্যাল বাটন (৫ সেকেন্ড চেপে রাখলে NVS মুছে আবার Provisioning মোডে যাওয়া) না থাকলে ডিভাইসটি চিরতরে অকেজো হয়ে পড়বে।
  3. **2.4 GHz Coexistence Interference:** `ESP`-তে Wi-Fi এবং BLE একই 2.4 GHz অ্যান্টেনা শেয়ার করে। Provisioning শেষ হওয়ার পর BLE স্ট্যাক সম্পূর্ণ বন্ধ (`esp_bt_controller_disable`) না করলে RAM (~৫০ KB) ও বিদ্যুৎ দুটোই নষ্ট হয়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | পুরোনো IoT কোম্পানিগুলো ক্রেতাকে নিজেদের ক্লোজড অ্যাপ ও ক্লাউডে আটকে রাখতে (Vendor Lock-in) চায়, কিন্তু ক্রেতারা চায় একটাই সাধারণ স্ট্যান্ডার্ড যাতে কোম্পানি বন্ধ হয়ে গেলেও ঘরের বাল্ব-সেন্সর কাজ করে। |
| **Dominant Strategy** | ওপেন স্ট্যান্ডার্ড (`BLE Provisioning`, `Matter`, `MQTT` লোকাল কন্ট্রোল) ব্যবহার করা—এতে ক্রেতার সেটআপ সহজ হয়, সাপোর্ট কল ৯০% কমে এবং প্রোডাক্টের আস্থা বাড়ে। |
| **Red-Ocean / Exploitation Trap** | এমন সস্তা স্মার্ট ডিভাইস কেনা যা কেবল কোম্পানির বিদেশি ক্লাউড সার্ভার ছাড়া কাজই করে না—কোম্পানি সার্ভার বন্ধ করলে ঘরের লাইটও আর অন হয় না! |
| **Second-Order Effects** | `Matter over Thread` ছড়িয়ে পড়ায় ইন্টারনেট না থাকলেও ঘরের ভেতরের সেন্সর ও সুইচ মিলিসেকেন্ড গতিতে অফলাইনে কাজ করতে পারছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** প্রযুক্তি তখনই সার্থক যখন একজন অপ্রযুক্তিবিদ মা-বাবা বা বয়স্ক মানুষও কোনো ভয় ছাড়াই সহজে তা ব্যবহার করতে পারেন। জটিল জিনিসকে সহজ করে দেওয়া (Zero-Touch UX) মানুষের প্রতি ভালোবাসা ও দায়িত্বশীলতার পরিচয়।
* **নৈতিক সীমারেখা (Red Lines):** BLE Advertising বা Wi-Fi MAC Address ব্যবহার করে গোপনে মানুষের গতিবিধি ট্র্যাক করা (Stalking / Unauthorized Tracking) বা ইউজারের Wi-Fi পাসওয়ার্ড প্লেইনটেক্সটে সার্ভারে পাঠানো ঘোরতর অনৈতিক ও আমানতের খেয়ানত।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যে `ESP` ডিভাইসটি বানাচ্ছি, তা কি ইন্টারনেট বন্ধ হলেও ক্রেতার ঘরে নিরাপদে চলবে, এবং পাসওয়ার্ড বদলালে সে কি ৫ সেকেন্ডে রিসেট করে নিতে পারবে?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** BLE-র `Advertising -> Connect -> GATT Read/Write -> Sleep` প্রক্রিয়াটি আসলে **Part-14 (HTTP REST API)**-এর অতি-সংক্ষিপ্ত, আল্ট্রা-লো-পাওয়ার হার্ডওয়্যার সংস্করণ! REST-এ যেমন URL থাকে, GATT-এ থাকে ১৬-বিট UUID।
* **"What If?" চ্যালেঞ্জ:** কী হবে যদি তুমি তোমার মোবাইল রিপেয়ার ওয়ার্কবেঞ্চ বা কৃষি স্টেশনের `ESP` ডিভাইসটিতে এমন একটি **BLE Diagnostic Beacon** যোগ করো, যাতে ডিসপ্লে না থাকলেও কেবল ফোন কাছে আনলেই (nRF Connect অ্যাপে) ব্যাটারি ভোল্টেজ, তাপমাত্রা ও শেষ এরর কোড ভেসে ওঠে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ হোম এক্সপেরিমেন্ট — ফোনে BLE জগৎ দেখা):**
   তোমার অ্যান্ড্রয়েড বা আইফোনে ফ্রি **nRF Connect for Mobile** অ্যাপটি ইনস্টল করো এবং Scan চাপো। দেখবে তোমার আশপাশের টিভি, স্মার্টওয়াচ, হেডফোন বা ল্যাপটপ কীভাবে প্রতি সেকেন্ডে অদৃশ্য BLE Advertising প্যাকেট এবং RSSI (সিগন্যাল শক্তি, dBm) পাঠাচ্ছে! ফোনটি ডিভাইস থেকে ১ মিটার ও ৩ মিটার দূরে সরিয়ে RSSI-এর পরিবর্তন লক্ষ করো।
2. **Level 2–3 (Builder / Engineer):**
   উপরের Python সিমুলেশনটি রান করো এবং একটি `ESP` বোর্ডে **WiFiManager / BLE Provisioning** লাইব্রেরি ফ্ল্যাশ করো। কোড না বদলেই ফোন থেকে Wi-Fi ক্রেডেনশিয়াল পাঠিয়ে NVS-এ সেভ করো, বোর্ড রিবুট করো এবং ৫-সেকেন্ড ফ্যাক্টরি রিসেট বাটন পরীক্ষা করো।
3. **PhD+ (Research & Invention):**
   `ESP` চিপে একটি মিনিমাল **Matter-over-Wi-Fi** অথবা **BLE GATT + AES-CCM এনক্রিপ্টেড** সেন্সর প্রোটোটাইপ তৈরি করে Advertising Interval (`100ms`, `500ms`, `2000ms`) অনুযায়ী পাওয়ার প্রোফাইল ও পেয়ারিং ল্যাটেন্সি বেঞ্চমার্ক করো।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. BLE GATT-এ **Service**, **Characteristic** এবং **Notify**-এর কাজ কী?
2. প্রোডাক্ট-গ্রেড `ESP` ফার্মওয়্যারে Wi-Fi পাসওয়ার্ড কোডে হার্ডকোড না করে **NVS + Provisioning** ব্যবহার করা হয় কেন?
3. Provisioning-এ **Proof of Possession (PoP)** এবং ফিজিক্যাল **Factory Reset** বাটন না থাকলে কী দুটি বড় সমস্যা হয়?

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (৫ বছরের শিশুকে লাইব্রেরির তাক ও বইয়ের গল্প দিয়ে BLE GATT বোঝাতে পারি)।
- [ ] `First Principles` (BLE Advertising, GATT UUID, NVS Provisioning, Thread/Matter) ও `Failure Mode` বুঝেছি।
- [ ] `Game Theory` (Vendor Lock-in বনাম Open Standards) ও নৈতিক সীমারেখা বিশ্লেষণ করেছি।
- [ ] **৳০ হোম এক্সপেরিমেন্ট** (nRF Connect স্ক্যান) বা Python/ESP প্রোটোটাইপ সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 12: DMA, Bare-Metal Registers ও Acceleration](../13-dma-bare-metal-registers-and-hardware-acceleration/lesson-12-dma-bare-metal-registers-and-esp-hardware-acceleration.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | Lesson 14 (আসছে) |
