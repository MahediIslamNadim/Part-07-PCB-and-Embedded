# Lesson 17: USB-C Power Delivery (PD), CC-Pin Negotiation ও ESD Protection PCB — কীভাবে একটি সরু USB-C কেবল ৫V থেকে ২০V (১০০W) চার্জ দেয়?

> **এক লাইনে সারসংক্ষেপ:** USB-C কানেক্টরের `CC1/CC2` পিনের রহস্য, কেন দুটি `5.1 kΩ` রেজিস্টর না দিলে তোমার কাস্টম `ESP` PCB-তে USB-C চার্জার কাজ করে না, কীভাবে **USB-PD Protocol** ৫V থেকে ২০V/৪৮V পর্যন্ত নিরাপদে ভোল্টেজ দরকষাকষি করে, এবং `TVS Diode` দিয়ে USB ডেটা লাইনকে স্ট্যাটিক শক (ESD) থেকে বাঁচানোর PCB ডিজাইন।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **পার্ট** | Part 07: PCB & Embedded Systems (Zero to Mastery) |
| **লেসন নম্বর** | Lesson 17 (Expanded Long-Form Edition) |
| **পূর্বশর্ত (Prerequisites)** | Part 07 Lesson 03 (PCB KiCad Basics), Lesson 11 (4-Layer PCB & Differential Pairs), Part 06 Lesson 08 (TVS Protection) |
| **সময়সীমা** | ৪৫–৬০ মিনিট (পড়া + CC Resistor Math + Python PD State-Machine + ৳০ কেবল-ওরিয়েন্টেশন ও চার্জার রেটিং চেক) |
| **টার্গেট স্কিল** | USB-C CC1/CC2 Pull-Downs, USB-PD BMC Negotiation, VBUS Power Path Safety, USB D+/D- ESD Layout in KiCad |

---

## ১. The Hook: সস্তা USB-C বোর্ডে C-to-C চার্জার কাজ করে না কেন, অথচ USB-A-to-C কেবল ঠিকই কাজ করে?

যারা প্রথমবার নিজের কাস্টম `ESP` বা মাইক্রোকন্ট্রোলার PCB-তে একটি USB-C পোর্ট বসান, তাঁদের ৯০% একটা অদ্ভুত সমস্যায় পড়েন: পুরনো USB-A চার্জার থেকে লাগালে বোর্ড ঠিকই অন হয়, কিন্তু আধুনিক ল্যাপটপ বা ফোনের **USB-C to USB-C** চার্জার লাগালে বোর্ডে একদম ০ ভোল্ট—কোনো পাওয়ারই আসে না!

কারণ কী? পুরনো USB-A পোর্টে সবসময় ৫ ভোল্ট চালু থাকত ("Dumb Power")। কিন্তু আধুনিক **USB-C** হলো **"Smart Cold-Socket"**—কেবল লাগানোর পর চার্জার (`Source`) আগে `CC1/CC2` পিন মেপে দেখে অপর পাশে সত্যিই কোনো বৈধ ডিভাইস (`Sink`) আছে কি না! যদি তোমার PCB-তে `CC1` ও `CC2` পিন থেকে গ্রাউন্ডে আলাদা দুটি **`5.1 kΩ` রেজিস্টর ($R_d$)** না লাগানো থাকে, তবে চার্জার ধরে নেয় কিছু লাগানো নেই এবং নিরাপত্তার জন্য `VBUS` বন্ধই রাখে!

### প্রচলিত ভুল ধারণা বনাম বাস্তবতা (Common Myth vs. Reality)

| প্রচলিত ভুল ধারণা (Myth) | ইঞ্জিনিয়ারিং বাস্তবতা (Reality) |
| :--- | :--- |
| "একটি মাত্র `5.1 kΩ` রেজিস্টর দিয়ে `CC1` ও `CC2` একসাথে গ্রাউন্ড করলেই হবে।" | ভুল! কিছু অ্যাক্টিভ ই-মার্কার (e-Marker) কেবল অন্য CC পিনটি `VCONN` পাওয়ারের জন্য ব্যবহার করে। তাই **`CC1` এবং `CC2`-এর জন্য আলাদা দুটি `5.1 kΩ` (1%) রেজিস্টর** বাধ্যতামূলক! |
| "সব USB-C কেবলই ১০০ ওয়াট চার্জ দিতে পারে।" | সাধারণ USB-C কেবল সর্বোচ্চ ৩ অ্যাম্পিয়ার (৬০W @ 20V) দিতে পারে। ৫ অ্যাম্পিয়ার (১০০W বা ২৪০W EPR)-এর জন্য কেবলের প্লাগের ভেতরে একটি **e-Marker চিপ** থাকতে হয়। |
| "ভুল করে ২০V ল্যাপটপ চার্জার লাগালে ৫V `ESP` বোর্ড পুড়ে যাবে।" | সঠিক USB-C চার্জার কখনোই শুরুতে ২০V দেয় না! প্রথমে সে নিরাপদ **৫V** দেয়; কেবল ডিভাইসের `PD Sink IC` ডিজিটালভাবে "আমাকে ২০V দাও" অনুরোধ করলেই ভোল্টেজ বাড়ায়। |

---

## ২. ELI5 গল্প ও Mentor Read-Aloud Script

### সহজ গল্প: বুদ্ধিমান পানি সরবরাহকারী আর দুটি চাবি

ভাবো, একটা আধুনিক পানির ট্যাংক (USB-C চার্জার) আছে, যে ছোট্ট ফুলের টবে আলতো করে ফোঁটায় ফোঁটায় পানি (৫V) দিতে পারে, আবার বড় ফায়ার-ইঞ্জিনের মতো প্রবল বেগেও পানি (২০V, ১০০W) দিতে পারে।

তুমি যদি না বলেই ফুলের টবে ফায়ার-ইঞ্জিনের হোস চালিয়ে দাও, তবে টবটা চুরমার হয়ে যাবে! তাই ট্যাংকের মুখে একটা তালা দেওয়া আছে। যখনই তুমি পাইপ লাগাও, প্রথমে দুটি গোপন তার (**CC1 ও CC2**) দিয়ে কথা হয়:
1. ফুলের টব (আমাদের `ESP` বোর্ড) যদি তার দুটি তারে `5.1 kΩ` রেজিস্টর লাগিয়ে রাখে, তবে ট্যাংক বুঝতে পারে—"ওহ! সামনে একটা ৫ ভোল্টের ছোট্ট ডিভাইস আছে!" তখন সে শান্তভাবে ৫ ভোল্ট দেয়।
2. আর যদি সামনে একটা ল্যাপটপ বা বড় সোল্ডারিং আয়রন থাকে, তবে সে `CC` তারের মাধ্যমে ডিজিটাল ভাষায় (**BMC Signal**) বলে—"আমি ২০ ভোল্ট, ৩ অ্যাম্পিয়ার নিতে পারি!" ট্যাংক প্রথমে কেবলের ভেতরের চিপকে (e-Marker) জিজ্ঞেস করে—"তুমি কি এত লোড নিতে পারবে?" কেবল "হ্যাঁ" বললেই কেবল ২০ ভোল্ট চালু হয়!

### Mentor Read-Aloud Script (নিজে জোরে পড়ে অনুভব করো)

> "আজকের দিনে একটিমাত্র ইউএসবি সি পোর্ট দিয়ে আমরা ফোন চার্জ দিই, ল্যাপটপ চালাই, মনিটরে ফোর-কে ভিডিও পাঠাই, আবার ইএসপি বোর্ড প্রোগ্রাম করি। এতসব কাজ একটা ছোট্ট উল্টো-সিধে লাগানো যায় এমন কানেক্টর দিয়ে কীভাবে নিরাপদে হয়? এর পেছনের আসল নায়ক হলো সিসি-পিন হ্যান্ডশেক এবং ইউএসবি পাওয়ার ডেলিভারি প্রোটোকল। আজ আমরা পিসিবি ডিজাইনারের চোখ দিয়ে দেখব কীভাবে তোমার নিজের বোর্ডে নিখুঁত, নিরাপদ এবং ইএসডি-সুরক্ষিত ইউএসবি সি পোর্ট বানাতে হয়।"

---

## ৩. First Principles Breakdown: CC-Pin, PD Negotiation ও ESD PCB Layout

১. **২৪-পিন প্রতিসাম্য (Reversible Symmetry):**
   USB-C প্লাগ সোজা বা উল্টো যেভাবেই লাগাও কাজ করে, কারণ এর ওপরের ১২টি পিন ও নিচের ১২টি পিন ১৮০° ঘূর্ণন প্রতিসাম্যে (Rotational Symmetry—Part 02 Lesson 17!) সাজানো। কেবল `CC1` ও `CC2`-এর মধ্যে কোন পিনটিতে ভোল্টেজ পড়ল তা দেখেই চার্জার বুঝে নেয় প্লাগটি সোজা না উল্টো লাগানো হয়েছে!
২. **USB-C Basic 5V বনাম USB-PD (Power Delivery):**
   - **Basic 5V (3A পর্যন্ত = 15W):** কোনো PD চিপ লাগে না—শুধু `CC1` ও `CC2`-এ আলাদা দুটি `5.1 kΩ` রেজিস্টর বসালেই হয়!
   - **USB-PD (9V, 12V, 15V, 20V, 28V–48V):** একটি ছোট্ট PD Sink IC (যেমন `CH224K` বা `STUSB4500`) `CC` লাইনে 300 kbps **BMC (Biphase Mark Coding)** ডিজিটাল প্যাকেট পাঠিয়ে কাঙ্ক্ষিত PDO (Power Data Object) ভোল্টেজ চেয়ে নেয়।
3. **ESD (Electrostatic Discharge) Protection in KiCad:**
   মানুষের আঙুল USB পোর্টে ছুঁলে ৮,০০০–১৫,০০০ ভোল্টের স্ট্যাটিক স্পার্ক ঢুকে `ESP`-এর USB পিন পুড়িয়ে দিতে পারে। তাই USB-C কানেক্টরের একদম গায়ে লাগিয়ে একটি কম-ক্যাপাসিট্যান্স **TVS Diode Array** (যেমন `USBLC6-2SC6`, ক্যাপাসিট্যান্স $< 3\text{ pF}$) বসাতে হয়, যাতে স্ট্যাটিক শক সরাসরি `GND`-এ চলে যায়।

```mermaid
graph TD
    A["USB-C Plug Inserted (Cold Socket: VBUS = 0V)"] --> B{"Source Detects 5.1 kOhm Rd on CC1 or CC2?"}
    B -- "No (Missing Rd)" --> C["Stay OFF (0V Safe State)"]
    B -- "Yes (Valid Sink)" --> D["Enable Safe 5V on VBUS"]
    D --> E{"PD Sink IC Requests Higher PDO (e.g. 12V/20V)?"}
    E -- "No (Standard ESP Board)" --> F["Remain at 5V (Up to 3A)"]
    E -- "Yes (PD Contract)" --> G["Verify Cable e-Marker -> Ramp VBUS to 12V/20V"]
```

---

## ৪. Deep Engineering, Math & Python Simulation Layer

### ৪.১ চার্জার কত কারেন্ট দিতে পারবে তা CC ভোল্টেজ দেখে বোঝা

একটি USB-C চার্জার (`Source`) তার `CC` পিনে নির্দিষ্ট Pull-up রেজিস্টর ($R_p$) বা কারেন্ট সোর্স রাখে। তোমার বোর্ডের `5.1 kΩ` ($R_d$) রেজিস্টরের দুই প্রান্তে তৈরি হওয়া ভোল্টেজ $V_{CC}$ পড়েই `ESP`-এর `ADC` বুঝতে পারে চার্জারটি কত অ্যাম্পিয়ার দিতে সক্ষম:

| চার্জারের ক্ষমতা (5V) | Source Pull-Up ($R_p$ @ 5V) | তোমার বোর্ডে $V_{CC}$ ভোল্টেজ |
| :--- | :--- | :--- |
| **Default USB (500mA / 900mA)** | $56\text{ k}\Omega$ | $0.25\text{ V} - 0.61\text{ V}$ |
| **1.5 A Medium Power** | $22\text{ k}\Omega$ | $0.70\text{ V} - 1.16\text{ V}$ |
| **3.0 A High Power (15W)** | $10\text{ k}\Omega$ | $1.31\text{ V} - 2.04\text{ V}$ |

ভোল্টেজ ডিভাইডার যাচাই ($R_p = 10\text{ k}\Omega, R_d = 5.1\text{ k}\Omega$):
$$V_{CC} = 5\text{ V} \times \frac{5.1}{10 + 5.1} \approx 1.69\text{ V} \quad (\text{অর্থাৎ 3.0A পাওয়া যাবে!})$$

### ৪.২ Python সিমুলেশন: USB-PD Negotiation State Machine

```python
def negotiate_usb_pd(source_pdos, sink_req_v, sink_req_a, cable_max_a=3.0):
    """
    source_pdos: list of (voltage, max_current) offered by charger
    """
    effective_req_a = min(sink_req_a, cable_max_a)
    print(f"Sink Requests: {sink_req_v}V @ {sink_req_a}A (Cable Limit: {cable_max_a}A)")
    for v, max_a in source_pdos:
        if v == sink_req_v and max_a >= effective_req_a:
            power = v * effective_req_a
            print(f"-> CONTRACT ACCEPTED: {v}V @ {effective_req_a}A ({power:.1f}W) [GoodCRC + PS_RDY]")
            return (v, effective_req_a)
    print("-> REQUEST REJECTED: Falling back to Safe 5V @ 1.5A (7.5W)")
    return (5.0, 1.5)

charger_65w = [(5, 3.0), (9, 3.0), (15, 3.0), (20, 3.25)]
negotiate_usb_pd(charger_65w, 20, 3.0, cable_max_a=3.0)
negotiate_usb_pd(charger_65w, 20, 5.0, cable_max_a=3.0) # Standard cable caps at 3A!
negotiate_usb_pd(charger_65w, 12, 2.0, cable_max_a=3.0) # 12V missing in charger PDOs!
```

### ৪.৩ KiCad PCB ডিজাইন চেকলিস্ট (USB-C + ESD)

1. **আলাদা `5.1 kΩ` রেজিস্টর:** `CC1` -> `5.1k` -> `GND` এবং `CC2` -> `5.1k` -> `GND` (কখনো শর্ট করবে না)।
2. **TVS Diode প্লেসমেন্ট:** `USBLC6-2SC6` অবশ্যই USB-C কানেক্টর এবং `ESP` চিপের মাঝখানে (কানেক্টরের যত কাছে সম্ভব) বসাতে হবে, এবং এর `GND` পিন সরাসরি মোটা Via দিয়ে Ground Plane-এ নামাতে হবে।
3. **`D+` ও `D-` Differential Pair:** USB 2.0-এর `D+` ও `D-` ট্রেস দুটি সমান দৈর্ঘ্যে ($90\,\Omega$ ডিফারেনশিয়াল ইমপিড্যান্স) পাশাপাশি রাউট করো।
4. **VBUS Trace Width:** ৩ অ্যাম্পিয়ার কারেন্টের জন্য ১-আউন্স কপার PCB-তে `VBUS` ট্রেস অন্তত **1.2 mm – 1.5 mm** চওড়া রাখো।

### ৪.৪ Edge Cases ও Failure Modes

1. **VBUS-to-CC Short (পিন শর্ট):** USB-C কানেক্টরের পিনগুলো মাত্র `0.5 mm` দূরে থাকে! ২০V চার্জিং অবস্থায় প্লাগ বাঁকা করে টান দিলে `VBUS` (20V) পাশের `CC` পিনে শর্ট হয়ে ৫V-রেটেড চিপ পুড়িয়ে দিতে পারে। এজন্য ২০V PD বোর্ডে সবসময় **24V-tolerant CC Protection** ব্যবহার করতে হয়।
2. **মিসিং ১২V PDO:** অনেক আধুনিক ৬৫W ল্যাপটপ চার্জারে ৫V, ৯V, ১৫V, ২০V থাকলেও **১২V PDO** থাকে না! তাই ১২V প্রজেক্টে `CH224K` দিয়ে ১২V চাইলে চার্জার না-ও দিতে পারে—তখন ১৫V নিয়ে একটি Buck Converter দিয়ে ১২V বানানো সবচেয়ে নিরাপদ।

---

## ৫. Game Theory & World Lens (স্ট্যান্ডার্ডাইজেশনের অর্থনীতি)

| ধারণা | USB-C ও PD-তে প্রয়োগ |
| :--- | :--- |
| **Universal Standard vs. Vendor Lock-in** | আগে প্রতিটি ফোন ও ল্যাপটপের আলাদা চার্জার লাগত (ই-বর্জ্য ও ভোক্তার বাড়তি খরচ)। ইউরোপীয় ইউনিয়নের রেগুলেশন ও USB-C PD স্ট্যান্ডার্ডাইজেশন পুরো বিশ্বের কোটি কোটি টন ইলেকট্রনিক বর্জ্য কমিয়েছে। |
| **Fail-Safe Handshake** | কোনো পক্ষ ভুল তথ্য দিলে সিস্টেম স্বয়ংক্রিয়ভাবে নিরাপদ **৫V Default**-এ ফিরে আসে—এটি হার্ডওয়্যার জগতে **Asymmetric Risk Protection**-এর সেরা উদাহরণ। |

---

## ৬. Ethical & Moral Anchor (ধার্মিকতা ও নৈতিকতা)

নিরাপদ হার্ডওয়্যার ডিজাইন করা মানে মানুষের বাড়িঘর ও জীবনকে অগ্নিকাণ্ড বা বৈদ্যুতিক শক থেকে রক্ষা করা। মাত্র ২ টাকার দুটি `5.1 kΩ` রেজিস্টর আর ৫ টাকার একটি `TVS Diode` বাঁচাতে গিয়ে কখনোই নিম্নমানের বা অনিরাপদ USB-C সার্কিট বাজারে ছাড়া উচিত নয়। তাছাড়া ইউনিভার্সাল USB-C ব্যবহার করে ই-বর্জ্য (E-Waste) কমানো পৃথিবীর আমানত রক্ষারও অংশ।

---

## ৭. Ultra-Creativity & Cross-Domain Synthesis

- **USB-PD দিয়ে পোর্টেবল ইলেকট্রনিক্স ল্যাব:** একটি মাত্র ২০,০০০ mAh PD পাওয়ার ব্যাংক + একটি সস্তা `USB-PD Trigger` (`CH224K`) দিয়েই তুমি ক্ষেতের মাঠে বসেই তোমার `TS100/Pinecil` সোল্ডারিং আয়রন (২০V), `ESP` ওয়ার্কবেঞ্চ (৫V) এবং ড্রোনের LiPo চার্জার (১৫V/২০V) চালাতে পারবে—কোনো ভারী AC ট্রান্সফরমার ছাড়াই!

---

## ৮. Build-from-Scratch Challenge ও ৳০ হোম এক্সপেরিমেন্ট

### ৳০ হোম এক্সপেরিমেন্ট: তোমার ঘরের চার্জারের PDO প্রোফাইল অডিট

১. তোমার বাসার মোবাইল ফাস্ট চার্জার বা ল্যাপটপ USB-C চার্জারের গায়ে খুব ছোট অক্ষরে লেখা **Output Ratings** পড়ো।
২. খাতায় লেখো ওখানে কোন কোন **PDO (Voltage × Current)** দেওয়া আছে (যেমন: `5V=3A, 9V=3A, 15V=3A, 20V=3.25A`)।
৩. লক্ষ করো ওখানে **12V** আছে কি না, আর **PPS (Programmable Power Supply)** লেখা আছে কি না।
৪. তোমার কোনো USB-C ডেভেলপমেন্ট বোর্ড (যেমন `ESP` বোর্ড) থাকলে ম্যাগনিফাইং গ্লাস বা ফোনের ম্যাক্রো ক্যামেরা দিয়ে USB-C পোর্টের ঠিক পেছনে দুটি ক্ষুদ্র `512` (`5.1 kΩ`) SMD রেজিস্টর খুঁজে বের করো!
৫. **Feynman Test:** তোমার বন্ধুকে ১ মিনিটে বোঝাও—কেন ল্যাপটপের ৬৫ ওয়াট USB-C চার্জার দিয়ে ছোট স্মার্টওয়াচ বা `ESP` বোর্ড চার্জ দিলেও বোর্ডটি পুড়ে যায় না।

---

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

১. **তোমার কাস্টম `ESP` PCB-তে USB-C চার্জার থেকে ৫V পাওয়ার নিতে `CC1` ও `CC2` পিনে কী লাগাতে হবে?**
<details>
<summary>উত্তর দেখো</summary>
`CC1` পিন থেকে `GND`-এ একটি `5.1 kΩ` রেজিস্টর এবং `CC2` পিন থেকে `GND`-এ আলাদা আরেকটি `5.1 kΩ` রেজিস্টর লাগাতে হবে।
</details>

২. **একটি সাধারণ নন-e-Marker USB-C কেবল দিয়ে ২০V-এ সর্বোচ্চ কত ওয়াট পাওয়ার নিরাপদে নেওয়া যাবে?**
<details>
<summary>উত্তর দেখো</summary>
সর্বোচ্চ ৩ অ্যাম্পিয়ার $\times$ ২০ ভোল্ট = **৬০ ওয়াট**। ১০০W (৫A) বা ২৪০W-এর জন্য কেবলের ভেতরে **e-Marker চিপ** থাকা বাধ্যতামূলক।
</details>

৩. **PCB-তে USB `D+` ও `D-` লাইনের সুরক্ষার জন্য TVS Diode (`USBLC6-2SC6`) কোথায় বসানো উচিত?**
<details>
<summary>উত্তর দেখো</summary>
USB-C কানেক্টরের একদম কাছে, কানেক্টর ও `ESP` চিপের মাঝখানে (যাতে ESD স্পার্ক চিপে পৌঁছানোর আগেই TVS হয়ে `GND`-এ চলে যায়)।
</details>

---

## ১০. Mastery Checklist ও Navigation

- [ ] USB-C "Cold Socket" এবং `CC1/CC2`-এ আলাদা দুটি `5.1 kΩ` রেজিস্টরের গুরুত্ব বুঝেছি।
- [ ] $V_{CC}$ ভোল্টেজ ডিভাইডার থেকে চার্জারের কারেন্ট ক্ষমতা (0.5A / 1.5A / 3A) হিসাব করতে পারি।
- [ ] USB-PD Negotiation Python সিমুলেশন চালিয়ে PDO ও e-Marker সীমা যাচাই করেছি।
- [ ] KiCad-এ USB-C ESD (`TVS`) ও $90\,\Omega$ Differential Pair লেআউটের নিয়ম জেনেছি।

| নেভিগেশন | লিংক |
| :--- | :--- |
| **আগের লেসন (Lesson 16)** | [Energy Harvesting, Supercapacitors ও Battery-Less ESP](../17-energy-harvesting-ultra-low-power-esp-and-supercapacitors/lesson-16-energy-harvesting-supercapacitors-and-battery-less-esp.md) |
| **অডিও স্ক্রিপ্ট** | [Lesson 17 Audio Script](lesson-17-audio-script.txt) |
| **পার্ট ইনডেক্স** | [Part 07 README](../README.md) |
| **মাস্টার ইনডেক্স** | [Part 00 Master Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) |
