# Lesson 11: 4-Layer PCB Design, High-Speed Differential Pairs (USB/SPI) ও Impedance Matching — ইন্ডাস্ট্রিয়াল-গ্রেড ESP ও হাই-স্পিড মাদারবোর্ড ডিজাইনের বিজ্ঞান

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি বুঝবেন কেন ২-লেয়ার বোর্ডের বদলে `4-Layer PCB` ব্যবহার করলে `EMI` নয়েজ ১০ গুণ কমে যায়, কীভাবে `USB`, `Ethernet` ও `CAN`-এর জন্য `Differential Pairs (90 Ω / 100 Ω)` এবং `RF Antenna (50 Ω)`-এর `Impedance Matching` করা হয়, এবং কীভাবে ফ্যাক্টরি-রেডি হাই-স্পিড `ESP` বোর্ড ডিজাইন করতে হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-07-PCB-and-Embedded` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer → PhD+` |
| **আনুমানিক সময়** | `৭৫ মিনিট পড়া + ১২০ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 03: PCB ডিজাইন ও KiCad বেসিক](../04-pcb-design-fundamentals/lesson-03-pcb-design-traces-ground-plane-and-kicad.md), [Lesson 08: Gerber, DFM ও ESP Antenna](../09-pcb-manufacturing-and-emc/lesson-08-pcb-gerber-files-dfm-emi-emc-and-esp-antenna-design.md), [Lesson 10: ESP Memory Map ও Power Budget](../11-bootloader-flash-and-secure-firmware/lesson-10-esp-memory-map-bootloader-secure-boot-and-power-budgeting.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science`, `Part-06-Electronics-Fundamentals`, `Part-14-Networking-and-Security`, `Part-17-CAD-and-Product-Design` |
| **Audio / Visual লিংক** | [পূর্ণাঙ্গ অডিও স্ক্রিপ্ট (Plain Text)](lesson-11-audio-script.txt) |

---

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** আপনি `KiCad`-এ একটি দারুণ `ESP` বোর্ড বানালেন—সব কানেকশন (`Schematic`) শতভাগ ঠিক আছে, মাল্টিমিটারে `Continuity` বি-প করছে, কোনো শর্ট-সার্কিট নেই! কিন্তু যখনই `USB` ক্যাবল লাগালেন, কম্পিউটার বলছে `"USB Device Not Recognized"`, আর `Wi-Fi` চালু করলেই বোর্ড রিস্টার্ট নিচ্ছে বা `SPI` ক্যামেরার ছবিতে ঝিরঝিরে দাগ আসছে! তার তো এক প্রান্ত থেকে অন্য প্রান্তে ঠিকই জোড়া লাগানো আছে, তাহলে হাই-স্পিড সিগন্যাল যাচ্ছে না কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** নতুন `PCB` ডিজাইনাররা ভাবেন, "তামার ট্রেস মানে শুধু একটি সাধারণ তার—এঁকেবেঁকে যেকোনো দিক দিয়ে জোড়া লাগিয়ে দিলেই বিদ্যুৎ চলে যাবে!" লো-স্পিড LED জ্বালানোর জন্য এটি সত্য, কিন্তু `USB (480 Mbps)`, `SPI (40–80 MHz)` বা `2.4 GHz ESP Wi-Fi`-এর ক্ষেত্রে প্রতিটি তামার ট্রেস আসলে একটি **Transmission Line** (অনেকটা আলোর পাইপ বা পানির ঢেউয়ের নলের মতো!)—যার প্রস্থ, দৈর্ঘ্য এবং নিচের `Ground Plane` ঠিক না থাকলে সিগন্যাল শেষ মাথায় ধাক্কা খেয়ে **প্রতিধ্বনি (`Signal Reflection`)** হয়ে ফিরে আসে এবং ডেটা পুরোপুরি নষ্ট হয়ে যায়!

---

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** তিনটি মজার উপমা দিয়ে হাই-স্পিড `PCB` ডিজাইনের রহস্য বুঝে নিই:
  1. **4-Layer PCB Stackup (৪-তলা আধুনিক ফ্লাইওভার):** একটি ২-তলা শহরের রাস্তায় যদি গাড়ি (`Signal`), পানির পাইপ (`Power`) আর রিটার্ন রাস্তা (`Ground`) সব এক জায়গায় গাদাগাদি করে চলে, তবে সবসময় জ্যাম ও ধাক্কাধাক্কি (`EMI/Crosstalk`) হবে। কিন্তু ৪-তলা ফ্লাইওভারে যদি **১ম তলা ও ৪র্থ তলায় শুধু গাড়ি (`Signal`)** চলে, আর ঠিক তার নিচে **২য় ও ৩য় তলায় বিশাল নিরবচ্ছিন্ন রিটার্ন হাইওয়ে (`Solid Ground Plane`)** থাকে—তবে প্রতিটি গাড়ি শান্তিতে, বিনা ধাক্কায় সুপার-ফাস্ট চলতে পারবে!
  2. **Differential Pairs (`D+` ও `D-` — দুই যমজ ভাইয়ের গোপন ভাষা):** ধরুন দুটি যমজ ভাই (`D+` ও `D-`) হাত ধরাধরি করে পাশাপাশি হাঁটছে। একজন বলে `+1` হলে অন্যজন বলে `-1` (দুজন ঠিক উল্টো)। রাস্তা দিয়ে যাওয়ার সময় হঠাৎ দুজনের গায়েই সমান কাদা (`External Noise`, যেমন `+0.5`) ছিটে পড়ল! গন্তব্যে পৌঁছে রিসিভার শুধু দুজনের **পার্থক্য (`(D+) - (D-)`)** মাপে: `(+1 + 0.5) - (-1 + 0.5) = +2`—কাদাটা (`Noise`) জাদুর মতো শূন্য হয়ে কেটে গেল! এটাই `Common-Mode Noise Rejection`!
  3. **Impedance Matching (সমান মাপের পানির পাইপ):** একটি মোটা পাইপের সাথে হঠাৎ খুব সরু পাইপ জোড়া লাগালে পানির ঢেউ জোড়ার মুখে ধাক্কা খেয়ে উল্টো দিকে ফিরে আসে (`Reflection`)। `USB`-তে `90 Ω` এবং `Wi-Fi` অ্যান্টেনায় `50 Ω` `Impedance Matching` মানে হলো পুরো রাস্তা জুড়ে পাইপের মাপ একদম সমান রাখা যাতে এক ফোঁটা সিগন্যালও ফিরে না আসে!

* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো বড় ফাঁকা হলরুমে চিৎকার করে নিজের কথার প্রতিধ্বনি (Echo) শুনেছ? খুব বেশি প্রতিধ্বনি হলে বন্ধুর আসল কথা আর বোঝা যায় না! কম্পিউটারের ভেতরে যখন সেকেন্ডে কোটি কোটি বার ডেটা ছোটে, তখন তামার লাইনের মাপ ঠিক না থাকলে ঠিক তেমনই বিদ্যুতের প্রতিধ্বনি তৈরি হয়। তাই ইঞ্জিনিয়াররা লাইনের প্রস্থ আর নিচের গ্রাউন্ড লেয়ার একদম মেপে বানান, যাতে কোনো প্রতিধ্বনি না হয়!"

---

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ — Return Current সবসময় সবচেয়ে কম Impedance-এর পথ খোঁজে:** লো-ফ্রিকোয়েন্সি DC কারেন্ট সবচেয়ে ছোট রেজিস্ট্যান্সের পথ খোঁজে, কিন্তু হাই-স্পিড সিগন্যালের রিটার্ন কারেন্ট (`Return Path`) চুম্বকীয় ক্ষেত্রের (`Inductance`) কারণে সবসময় সিগন্যাল ট্রেসের **ঠিক নিচের `Ground Plane` বরাবর** ফিরে আসতে চায়! নিচের `Ground Plane`-এ যদি কোনো কাটা (`Slot/Split`) থাকে, তবে রিটার্ন কারেন্টকে ঘুরে যেতে হয়—যার ফলে বিশাল লুপ অ্যান্টেনা তৈরি হয়ে `EMI` ছড়ায়।
2. **মৌলিক নিয়ম ২ — আধুনিক সেরা 4-Layer Stackup (`SIG / GND / GND / SIG+PWR`):**
   - **Layer 1 (Top):** High-Speed Signals (`ESP`, `USB`, `SPI`, `RF Antenna`) + Components
   - **Layer 2 (Inner 1):** **Solid Unbroken Ground Plane (`GND`)** — Layer 1-এর একদম কাছে (`~0.1–0.2 mm` ডাই-ইলেকট্রিক)
   - **Layer 3 (Inner 2):** **Solid Ground Plane (`GND`)** (অথবা `Power Plane` + পর্যাপ্ত `Stitching Vias`)
   - **Layer 4 (Bottom):** Secondary Signals + Power Routing
   *(আগের `SIG/GND/PWR/SIG` স্ট্যাকআপের চেয়ে `SIG/GND/GND/SIG+PWR` আধুনিক ফ্যাক্টরিতে অনেক ভালো `EMI` পারফরম্যান্স দেয়!)*
3. **মৌলিক নিয়ম ৩ — Length Matching ও Skew Control:** `Differential Pair`-এর দুটি তার (`D+` এবং `D-`) যদি একটার চেয়ে আরেকটা বেশি লম্বা হয়, তবে দুটি সিগন্যাল একই সময়ে গন্তব্যে পৌঁছাবে না (`Skew`)। তাই ছোট তারটিকে সাপের মতো সামান্য ঢেউ (`Serpentine / Meander Tuning`) দিয়ে উভয়ের দৈর্ঘ্য সমান করা হয় (`USB 2.0`-এর জন্য পার্থক্য `< 1–2 mm`)।
4. **মৌলিক নিয়ম ৪ — Via Stitching ও 3W Rule:** একটি সিগন্যাল ট্রেস যখন `Via` দিয়ে Layer 1 থেকে Layer 4-এ যায়, তখন তার ঠিক পাশেই একটি **Ground Stitching Via** বসানো জরুরি যাতে রিটার্ন কারেন্ট সহজেই Layer 2 থেকে Layer 3-এ লাফ দিতে পারে। আর পাশাপাশি দুটি হাই-স্পিড ট্রেসের মধ্যে `Crosstalk` কমাতে সেন্টার-টু-সেন্টার দূরত্ব অন্তত **ট্রেস প্রস্থের ৩ গুণ (`3W Rule`)** রাখা হয়।

```mermaid
flowchart LR
    A["Layer 1: High-Speed Signal (USB 90 Ohm / RF 50 Ohm)"] --> B["Prepreg Dielectric (0.11 - 0.20 mm)"]
    B --> C["Layer 2: Solid Unbroken GND Plane (Tight Return Path)"]
    C --> D["Core FR4 (~1.0 mm)"]
    D --> E["Layer 3: Solid GND / Power Plane"]
    E --> F["Layer 4: Low-Speed Signals + Power Traces"]
```

---

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

### ৪.১ মূল সমীকরণ ও গাণিতিক বিশ্লেষণ

**১. Microstrip Characteristic Impedance ($Z_0$ — Hammerstad-Jensen সন্নিকট সূত্র):**
$$Z_0 \approx \frac{87}{\sqrt{\varepsilon_r + 1.41}} \ln\left(\frac{5.98\, H}{0.8\, W + T}\right)$$
এখানে:
- $\varepsilon_r$ = `FR4` বোর্ডের ডাই-ইলেকট্রিক কনস্ট্যান্ট (`~4.2–4.5`)
- $H$ = সিগন্যাল লেয়ার থেকে নিচের `GND` প্লেনের দূরত্ব (`mm`)
- $W$ = তামার ট্রেসের প্রস্থ (`mm`)
- $T$ = তামার পুরুত্ব (`1 oz copper = 0.035 mm`)

**বাস্তব হিসাব (`2-Layer` বনাম `4-Layer`-এ `50 Ω` ট্রেস প্রস্থ):**
- একটি সাধারণ `2-Layer` `1.6 mm` বোর্ডে $H = 1.6\text{ mm}$। এতে `50 Ω` অ্যান্টেনা ট্রেস বানাতে হলে প্রস্থ $W$ হতে হয় প্রায় **`2.9 mm`** (যা `ESP` চিপের পিনের চেয়েও ৬ গুণ মোটা—অবাস্তব!)।
- কিন্তু একটি স্ট্যান্ডার্ড `4-Layer` বোর্ডে (`JLC04161H-7628` স্ট্যাকআপ) $H \approx 0.21\text{ mm}$। এতে `50 Ω` ট্রেস প্রস্থ হয় মাত্র **`0.35 mm` (`~14 mil`)**—একদম চমৎকার, নিখুঁত এবং সহজেই `ESP` পিনে বসে যায়!

**২. Reflection Coefficient ($\Gamma$ — Impedance না মিললে কতটুকু সিগন্যাল ফিরে আসে):**
$$\Gamma = \frac{Z_L - Z_0}{Z_L + Z_0}$$
যদি `50 Ω` সোর্সের সাথে `50 Ω` লোড (`Z_L = Z_0`) মিলে যায়, তবে $\Gamma = 0$ (শূন্য প্রতিধ্বনি, ১০০% পাওয়ার ডেলিভারি!)। যদি না মিলে `100 Ω` হয়ে যায়, তবে $\Gamma = \frac{100 - 50}{150} = 0.333$ (এক-তৃতীয়াংশ সিগন্যাল ভোল্টেজ প্রতিধ্বনি হয়ে ফিরে এসে ডেটা বিকৃত করবে!)।

### ৪.২ তুলনামূলক ইঞ্জিনিয়ারিং টেবিল (স্ট্যান্ডার্ড হাই-স্পিড Impedance মান)

| ইন্টারফেস / প্রোটোকল | ধরন | স্ট্যান্ডার্ড Impedance | সর্বোচ্চ অনুমোদিত Length Mismatch |
| :--- | :--- | :--- | :--- |
| **ESP Wi-Fi / BLE / LoRa RF** | `Single-Ended` | **`50 Ω`** | প্রযোজ্য নয় (যত ছোট ও সোজা সম্ভব) |
| **USB 2.0 (`D+`, `D-`)** | `Differential Pair` | **`90 Ω`** | `< 1.5 mm` |
| **Ethernet / HDMI / PCIe** | `Differential Pair` | **`100 Ω`** | `< 0.5 mm` (অতি সূক্ষ্ম) |
| **CAN Bus / RS-485** | `Differential Pair` | **`120 Ω`** | বোর্ডের ভেতরে `< 5 mm` + দুই প্রান্তে `120 Ω` রেজিস্টর |

### ৪.৩ Python ক্যালকুলেটর: Microstrip Impedance ($Z_0$) ও Signal Reflection ($\Gamma$)

```python
import math

def microstrip_impedance_ohm(w_mm, h_mm, t_mm=0.035, er=4.4):
    """একটি 4-Layer/2-Layer FR4 বোর্ডে Microstrip ট্রেসের Characteristic Impedance (Ohm) হিসাব।"""
    z0 = (87.0 / math.sqrt(er + 1.41)) * math.log((5.98 * h_mm) / (0.8 * w_mm + t_mm))
    return round(z0, 2)

def reflection_coefficient(z_source, z_load):
    gamma = (z_load - z_source) / (z_load + z_source)
    reflected_power_pct = (gamma ** 2) * 100
    return round(gamma, 3), round(reflected_power_pct, 2)

if __name__ == "__main__":
    # 4-Layer বোর্ড (H = 0.21 mm): 0.35 mm ট্রেসের Impedance
    z_4layer = microstrip_impedance_ohm(w_mm=0.35, h_mm=0.21)
    # 2-Layer বোর্ড (H = 1.60 mm): একই 0.35 mm ট্রেসের Impedance
    z_2layer = microstrip_impedance_ohm(w_mm=0.35, h_mm=1.60)
    print(f"4-Layer (H=0.21mm, W=0.35mm) Impedance: {z_4layer} Ω (50 Ω RF-এর খুব কাছাকাছি!)")
    print(f"2-Layer (H=1.60mm, W=0.35mm) Impedance: {z_2layer} Ω (অতিরিক্ত বেশি -> সিগন্যাল প্রতিফলন!)")

    g, p_loss = reflection_coefficient(50.0, z_2layer)
    print(f"50 Ω সোর্সে {z_2layer} Ω লাইন লাগালে Reflection: {g} | ফিরে আসা পাওয়ার: {p_loss}%")
```

### ৪.৪ Edge Cases ও Failure Modes (কখন হাই-স্পিড বোর্ড ফেল করে?)

1. **90° কোনা (Right-Angle Bends) ও Stubs:** খুব হাই-ফ্রিকোয়েন্সিতে (`GHz`) তীক্ষ্ণ ৯০° কোনা ট্রেসের প্রস্থ বাড়িয়ে `Impedance Discontinuity` তৈরি করে এবং অপ্রয়োজনীয় ঝুলন্ত শাখা (`Stub`) অ্যান্টেনার মতো কাজ করে। সমাধান: সবসময় **৪৫° কোনা** বা মসৃণ বাঁক (`Arc`) ব্যবহার করুন।
2. **Ground Plane-এ চেরা (`Split Ground`) অতিক্রম করা:** হাই-স্পিড `USB` বা `SPI` ট্রেস যদি নিচের `GND` প্লেনের কোনো ফাঁকা জায়গার ওপর দিয়ে যায়, তবে রিটার্ন কারেন্ট পথ হারিয়ে বিশাল `EMI` ছড়ায় এবং `FCC/CE` টেস্টে নিশ্চিত ফেল হয়।
3. **USB ESD প্রোটেকশন চিপ বাদ দেওয়া:** `USB` পোর্টে হাতের স্ট্যাটিক চার্জ (`ESD`) থেকে `ESP` বাঁচাতে `USBLC6-2SC6`-এর মতো অতি-কম ক্যাপাসিট্যান্সের (`< 1 pF`) `TVS` চিপ একদম কানেক্টরের গায়েই বসাতে হয়।

---

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | আগে `4-Layer PCB` অনেক দামি ছিল বলে শখের ইঞ্জিনিয়াররা ২-লেয়ারেই জটিল বোর্ড বানিয়ে মাসের পর মাস নয়েজ ডিবাগ করতেন। আজ ফ্যাক্টরিতে (`JLCPCB / PCBWay`) ৫ পিস `4-Layer` বোর্ডের দাম মাত্র `$7–$10`! |
| **Dominant Strategy** | `ESP` + `USB` + `Sensor/Motor` যুক্ত যেকোনো সিরিয়াস প্রজেক্টে শুরু থেকেই **4-Layer (`SIG/GND/GND/SIG+PWR`)** ব্যবহার করা—এতে ডিবাগিং সময় ৮০% বাঁচে এবং `EMC` পাস করা সহজ হয়। |
| **Red-Ocean / Exploitation Trap** | `$5` বাঁচাতে গিয়ে ২-লেয়ার বোর্ডে হাই-স্পিড `USB/RF` রুট করলে প্রথম ব্যাচ কাজ না করায় নতুন করে বোর্ড বানাতে ও শিপিংয়ে `$50+` এবং ৩ সপ্তাহ সময় নষ্ট হয়। |
| **Second-Order Effects** | `4-Layer High-Speed PCB` ডিজাইন জানলে আপনি সাধারণ `Arduino` হবিস্ট থেকে সরাসরি ইন্ডাস্ট্রিয়াল হার্ডওয়্যার, ড্রোন ফ্লাইট কন্ট্রোলার ও মেডিকেল ডিভাইস ডিজাইনারের কাতারে উঠে যাবেন। |

---

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইলেকট্রনের অদৃশ্য ইলেকট্রোম্যাগনেটিক ফিল্ড কীভাবে মাত্র `0.2 mm` পাতলা `FR4` গ্লাস-ফাইবারের ভেতর দিয়ে নিখুঁত শৃঙ্খলায় প্রবাহিত হয়, তা আমাদের শেখায় যে মহাবিশ্বে কোনো কিছুই এলোমেলো নয়—প্রতিটি স্তরে সুনির্দিষ্ট নিয়ম (`মিযান`) কাজ করে।
* **নৈতিক সীমারেখা (Red Lines):** একটি খারাপভাবে ডিজাইন করা হাই-স্পিড বোর্ড প্রচণ্ড রেডিও নয়েজ (`EMI`) ছড়িয়ে পাশের মেডিকেল যন্ত্র, জরুরি রেডিও বা অন্যের ডিভাইসে ব্যাঘাত ঘটাতে পারে। তাই সঠিকভাবে `Ground Plane` ও `Impedance` ডিজাইন করা শুধু কারিগরি দক্ষতা নয়, বরং অন্যের ক্ষতি না করার (`লা দারার`) নৈতিক দায়িত্ব।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি কি শুধু "বোর্ডটা কোনোমতে চালু হলো" এতেই সন্তুষ্ট থাকি, নাকি এমন পরিচ্ছন্ন ও নিখুঁত প্রকৌশল করি যাতে দীর্ঘমেয়াদে কোনো ইউজার সমস্যায় না পড়েন?

---

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** লক্ষ করুন **Part-01 (কানের প্রতিধ্বনি/Echo)**, **Part-03 (আলোর প্রতিফলন)**, এবং **Part-07 (PCB Signal Reflection)** আসলে পদার্থবিজ্ঞানের একই তরঙ্গ-প্রতিফলন সূত্র! মাধ্যমের বাধা (`Impedance`) হঠাৎ বদলালেই আলো, শব্দ কিংবা বিদ্যুৎ—সব তরঙ্গই প্রতিফলিত হয়ে ফিরে আসে!
* **"What If?" চ্যালেঞ্জ:** ধরুন আপনি নিজের জন্য একটি `4-Layer` কাস্টম `ESP` মিনি-ড্রোন ফ্লাইট কন্ট্রোলার (`30×30 mm`) ডিজাইন করছেন, যেখানে একই বোর্ডে আছে `2.4 GHz Wi-Fi`, `USB-C`, হাই-কারেন্ট `MOSFET`, এবং সংবেদনশীল `IMU` সেন্সর। কীভাবে আপনি `Layer 2` ও `Layer 3`-কে ঢাল (`Shield`) হিসেবে ব্যবহার করে হাই-কারেন্ট মোটরের নয়েজকে `IMU` ও `Wi-Fi` থেকে সম্পূর্ণ আলাদা রাখবেন?

---

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   - **দড়ির ঢেউ ও `Impedance Matching` পরীক্ষা:** একটি মোটা দড়ির সাথে একটি চিকন সুতা শক্ত করে বেঁধে দিন। এবার মোটা দড়ির মাথায় ঝাঁকুনি দিয়ে একটি ঢেউ পাঠান। দেখবেন ঢেউটি মোটা ও চিকন দড়ির জোড়ার মুখে গিয়ে ধাক্কা খেয়ে একটা অংশ উল্টো দিকে ফিরে আসছে (`Signal Reflection`)! এবার পুরোটা একই মাপের দড়ি নিয়ে ঢেউ পাঠান—দেখবেন কোনো প্রতিফলন ছাড়াই ঢেউ সোজা চলে যাচ্ছে (`Matched Impedance`)!
2. **Level 2–3 (Builder / Engineer):**
   - `KiCad` ওপেন করে `Board Setup → Physical Stackup`-এ গিয়ে একটি `4-Layer` বোর্ড কনফিগার করুন (`F.Cu = Signal`, `In1.Cu = GND`, `In2.Cu = GND`, `B.Cu = Signal/Power`)। এরপর একটি `USB-C` কানেক্টর থেকে `ESP`-এর `D+ / D-` পিনে `Route Differential Pair` টুল দিয়ে `90 Ω` ট্রেস টানুন এবং `Tune Differential Pair Skew` দিয়ে দৈর্ঘ্য সমান করুন।
3. **PhD+ (Research & Invention):**
   - Eric Bogatin-এর *"Signal and Power Integrity — Simplified"* বইয়ের মূল ১০টি নিয়ম পড়ে আপনার নিজের `4-Layer PCB Review Checklist` (Stackup, Via Stitching, 3W Rule, Decoupling Cap Loop Inductance, RF Keep-out) তৈরি করে আপনার গিটহাবে সংরক্ষণ করুন।

---

## নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. **প্রশ্ন ১:** `Differential Pair (D+ / D-)` কীভাবে বাইরের ইলেকট্রোম্যাগনেটিক নয়েজ (`EMI`) নিজে থেকেই বাতিল করে দেয়?
   - *উত্তর সংকেত:* দুটি তার খুব কাছাকাছি থাকায় উভয়ের ওপর সমান নয়েজ (`Common-Mode Noise`) পড়ে; রিসিভার যেহেতু দুটির পার্থক্য (`(D+) - (D-)`) মাপে, তাই সমান নয়েজ বিয়োগ হয়ে শূন্য হয়ে যায়।
2. **প্রশ্ন ২:** ২-লেয়ার বোর্ডের বদলে `4-Layer (SIG/GND/GND/SIG+PWR)` বোর্ডে `50 Ω` ট্রেস বানানো অনেক সহজ হয় কেন?
   - *উত্তর সংকেত:* `4-Layer` বোর্ডে সিগন্যাল লেয়ার থেকে নিচের `GND` প্লেনের দূরত্ব (`H ≈ 0.21 mm`) অনেক কম থাকায় মাত্র `0.35 mm` প্রস্থেই `50 Ω` পাওয়া যায় (যেখানে ২-লেয়ারে লাগত প্রায় `2.9 mm`)।
3. **প্রশ্ন ৩:** একটি হাই-স্পিড সিগন্যাল যখন `Via` দিয়ে ওপরের লেয়ার থেকে নিচের লেয়ারে যায়, তখন পাশে একটি `Ground Stitching Via` বসানো জরুরি কেন?
   - *উত্তর সংকেত:* যাতে রিটার্ন কারেন্ট সিগন্যালের ঠিক পাশ দিয়েই এক `GND` প্লেন থেকে অন্য `GND` প্লেনে যেতে পারে এবং বড় লুপ তৈরি হয়ে `EMI` না ছড়ায়।

---

## ৯. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (৫ বছরের শিশুকে ৪-তলা ফ্লাইওভার, যমজ ভাই ও দড়ির ঢেউয়ের গল্প দিয়ে `4-Layer PCB`, `Differential Pairs` ও `Impedance` বোঝাতে পারি)।
- [ ] `Microstrip Impedance`, `Reflection Coefficient` এবং `SIG/GND/GND/SIG+PWR` স্ট্যাকআপ বুঝেছি।
- [ ] `4-Layer PCB`-এর খরচ-বনাম-সময় কৌশল (`Game Theory`) এবং `EMI` নৈতিক দায়িত্ব বুঝেছি।
- [ ] **৳০ দড়ির ঢেউ পরীক্ষা** ও Python Impedance ক্যালকুলেটর সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 10: ESP Memory Map, Bootloader ও Power Budget](../11-bootloader-flash-and-secure-firmware/lesson-10-esp-memory-map-bootloader-secure-boot-and-power-budgeting.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 12 (আসছে)` |
