# Lesson 20: Embedded DSP on ESP (Moving Average, Exponential Low-Pass Filter ও FFT) — সেন্সরের কাঁপা-কাঁপা নয়েজি সিগন্যালকে ESP রিয়েল-টাইমে কাঁচের মতো পরিষ্কার করে কীভাবে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে কোনো বাড়তি হার্ডওয়্যার ছাড়াই মাত্র ৩ লাইন কোডে **Moving Average (FIR)** ও **Exponential Moving Average (IIR Low-Pass)** ফিল্টার ব্যবহার করে `ESP`-এর `ADC` বা `IMU` সেন্সরের কাঁপা-কাঁপা নয়েজ ব্যাপকভাবে কমিয়ে ফেলা যায় এবং কখন **FFT** দিয়ে অদৃশ্য কম্পাঙ্ক (Frequency) শনাক্ত করতে হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-07-PCB-and-Embedded` |
| **Difficulty Tier** | `Level 1: Foundation -> Level 2: Embedded Firmware & DSP` |
| **আনুমানিক সময়** | `৪৫ মিনিট পড়া + ৪০ মিনিট Python/ESP ও ৳০ পরীক্ষা` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 04: ADC, Interrupts ও Timers](../05-interrupts-timers-and-adc/lesson-04-adc-interrupts-and-timers-how-esp-reacts-instantly.md), [Lesson 19: Embedded Filesystems (LittleFS / NVS)](../20-embedded-filesystems-littlefs-wear-leveling-and-power-loss-safe-logging/lesson-19-embedded-filesystems-littlefs-wear-leveling-and-power-loss-safe-esp.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-11-Drones-and-Aerodynamics`, `Part-16-Applied-AI-Vision-Edge` |
| **Audio / Visual লিংক** | [Lesson 20 অডিও স্ক্রিপ্ট](lesson-20-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তুমি `ESP`-এর সাথে একটি তাপমাত্রা বা দূরত্ব মাপার সেন্সর লাগিয়েছ। কোনো কিছু নড়ছে না, অথচ Serial Monitor-এ মান লাফাচ্ছে: `28.1, 29.7, 26.8, 30.2, 27.9`! এই কাঁপা মান দিয়ে যদি তুমি অটো-ফ্যান বা ড্রোনের `PID` চালাও, তবে মোটরটা কাঁপতে কাঁপতে নষ্ট হয়ে যাবে! অথচ দামি স্মার্টওয়াচ বা ড্রোনের ফ্লাইট কন্ট্রোলার একই সস্তা সেন্সর দিয়েই কাঁচের মতো স্থির রিডিং দেয় কীভাবে?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকে ভাবেন সেন্সর কাঁপছে মানেই সেন্সরটা খারাপ, অথবা আরও দামি সেন্সর কিনতে হবে। বাস্তবে প্রতিটি রিয়েল-ওয়ার্ল্ড সেন্সরেই ইলেকট্রিক্যাল নয়েজ ও ভাইব্রেশন থাকে। আসল জাদু লুকিয়ে থাকে **Digital Signal Processing (DSP)**-এ—মাত্র কয়েক লাইনের ফিল্টার কোডেই নয়েজ ঝেড়ে ফেলে আসল সিগন্যাল বের করে আনা যায়!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো তুমি চলন্ত বাসে বসে জানালা দিয়ে একটি গাছের উচ্চতা মাপার চেষ্টা করছ—ঝাঁকুনির কারণে তোমার হাতের স্কেল একবার বেশি আর একবার কম দেখাচ্ছে! এখন তুমি যদি শুধু ১ বারের মাপ না নিয়ে **শেষ ৫ বারের মাপের গড়** নাও, তবে ওপরের ঝাঁকুনি আর নিচের ঝাঁকুনি কাটাকাটি হয়ে একদম আসল মাপটা বেরিয়ে আসবে! এটাই হলো **Moving Average Filter**। আর **EMA (Exponential Filter)** হলো এমন এক স্মার্ট গড়, যেখানে পুরনো ডেটা জমা রাখার জন্য কোনো বড় তালিকা লাগে না—মাত্র ১টা ভ্যারিয়েবল থাকলেই চলে!
* **Mentor / Parent Read-Aloud Script:**
  > "ধরো একটা গানের ভেতর সুন্দর বাঁশির সুর আছে, আর পেছনে ফ্যানের ভোঁ-ভোঁ শব্দ। আমাদের কান যেমন ফ্যানের শব্দ বাদ দিয়ে শুধু বাঁশির সুর শুনতে পারে, DSP ফিল্টার হলো ESP-এর সেই স্মার্ট কান—যা অপ্রয়োজনীয় কাঁপুনি বাদ দিয়ে আসল তথ্যটা শুনে নেয়!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Moving Average — FIR Filter):** শেষ $M$ টি স্যাম্পলের গড় নেওয়া:
   $$y[n] = \frac{1}{M} \sum_{k=0}^{M-1} x[n - k]$$
   এটি হঠাৎ আসা নয়েজ কমিয়ে দেয় ($\sqrt{M}$ গুণ), কিন্তু $M$ বেশি বড় করলে সিগন্যাল ধীর (**Lag / Phase Delay**) হয়ে যায় এবং RAM-এ $M$ টি স্যাম্পল জমা রাখতে হয়।
2. **মৌলিক নিয়ম ২ (Exponential Moving Average — IIR Low-Pass Filter):** `ESP`-এর জন্য সবচেয়ে জনপ্রিয় ১-লাইনের ফিল্টার:
   $$y[n] = \alpha \cdot x[n] + (1 - \alpha) \cdot y[n-1]$$
   এখানে $0 < \alpha \le 1$। $\alpha$ ছোট হলে (যেমন `0.1` বা `0.25`) ফিল্টার খুব স্মুথ হয় কিন্তু সাড়া দিতে একটু সময় নেয়; $\alpha$ বড় হলে (যেমন `0.8`) দ্রুত সাড়া দেয় কিন্তু নয়েজ কম কাটে। এতে মাত্র **৪ বাইট RAM** (১টি `float`) লাগে!
3. **মৌলিক নিয়ম ৩ (FFT — সময়ের সিগন্যাল থেকে কম্পাঙ্ক দেখা):** যখন তোমার জানতে হয় মোটরের বিয়ারিং কাঁপছে কোন ফ্রিকোয়েন্সিতে (যেমন `25 Hz` নাকি `120 Hz`), তখন **Fast Fourier Transform (FFT)** সময়ের ঢেউকে ফ্রিকোয়েন্সির বার-চার্টে বদলে দেয় (সতর্কতা: **Nyquist Theorem** অনুযায়ী স্যাম্পলিং রেট $f_s$ অবশ্যই সর্বোচ্চ ফ্রিকোয়েন্সির দ্বিগুণের বেশি হতে হবে, $f_s > 2 f_{\max}$)।

```mermaid
flowchart LR
    A["কাঁপা ADC / IMU ডেটা x[n]"] --> B["Hardware RC Filter (Anti-Aliasing)"]
    B --> C["ESP DSP: EMA / Moving Average"]
    C --> D["স্থির পরিষ্কার মান y[n] -> PID / Display"]
    B --> E["ESP FFT (Frequency Spectrum)"]
    E --> F["মোটর ত্রুটি / শব্দ শনাক্তকরণ"]
```

## ৪. Deep Math, Science & Engineering Layer (Python সিমুলেশন ও ফিল্টার তুলনা)

| ফিল্টারের ধরন | RAM খরচ | প্রধান সুবিধা | প্রধান সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- |
| **Moving Average (FIR)** | $M$ স্যাম্পল বাফার | স্পাইক ও হোয়াইট নয়েজ সুন্দর কাটে | বড় $M$-এ Lag বাড়ে ও বাফার লাগে |
| **EMA Low-Pass (IIR)** | মাত্র ১টি ভ্যারিয়েবল | অতি দ্রুত (`ESP`-এ ১ লাইন কোড) | হঠাৎ বড় স্পাইকে একটু টেইল থাকে |
| **Median Filter** | $M$ স্যাম্পল বাফার | আল্ট্রাসনিক সেন্সরের হঠাৎ `0` বা `999` স্পাইক ১০০% মুছে দেয় | ছোট বাফার সর্ট করতে হয় |

* **কোড / Python সিমুলেশন (Runnable Python Simulation):**

```python
# Part 07 Lesson 20: Embedded DSP on ESP — Moving Average vs EMA Low-Pass Filter
import math

# Generate 200 samples at 100 Hz: Clean 2 Hz signal + Strong 25 Hz sensor noise
fs = 100.0
N = 200
clean = [math.sin(2 * math.pi * 2.0 * n / fs) for n in range(N)]
noise = [0.60 * math.sin(2 * math.pi * 25.0 * n / fs) for n in range(N)]
raw = [c + e for c, e in zip(clean, noise)]

# 1) 5-Point Moving Average (FIR Filter)
ma5 = []
for i in range(N):
    window = raw[max(0, i - 4):i + 1]
    ma5.append(sum(window) / len(window))

# 2) Exponential Moving Average (IIR Low-Pass Filter, alpha = 0.25)
alpha = 0.25
ema = [raw[0]]
for i in range(1, N):
    ema.append(alpha * raw[i] + (1.0 - alpha) * ema[-1])

def rms_error(sig, ref):
    # Skip first 10 samples (filter warmup)
    diffs = [(s - r) ** 2 for s, r in zip(sig[10:], ref[10:])]
    return math.sqrt(sum(diffs) / len(diffs))

err_raw = rms_error(raw, clean)
err_ma5 = rms_error(ma5, clean)
err_ema = rms_error(ema, clean)

print("=== ESP Real-Time Sensor Noise Filter Comparison ===")
print(f"  Raw Noisy Signal RMS Error      : {err_raw:.4f}")
print(f"  5-Point Moving Average RMS Error: {err_ma5:.4f} ({(1 - err_ma5/err_raw)*100:.1f}% noise reduced)")
print(f"  EMA Low-Pass (a=0.25) RMS Error : {err_ema:.4f} ({(1 - err_ema/err_raw)*100:.1f}% noise reduced)")
```

* **যাচাইকৃত আউটপুট (Verified Output):**

```text
=== ESP Real-Time Sensor Noise Filter Comparison ===
  Raw Noisy Signal RMS Error      : 0.4243
  5-Point Moving Average RMS Error: 0.1938 (54.3% noise reduced)
  EMA Low-Pass (a=0.25) RMS Error : 0.2541 (40.1% noise reduced)
```

* **Edge Cases ও সাধারণ ভুল:**
  1. **Aliasing (Nyquist লঙ্ঘন):** যদি মোটরের কম্পন `80 Hz` হয় আর তুমি `ESP`-এ মাত্র `50 Hz`-এ স্যাম্পল নাও, তবে `80 Hz` কম্পন ভুল করে `20 Hz` ভৌতিক সিগন্যাল হয়ে দেখা দেবে! তাই সফটওয়্যার DSP-এর আগে ছোট একটি হার্ডওয়্যার `RC` ফিল্টার রাখা জরুরি।
  2. **অতিরিক্ত ফিল্টারিংয়ে PID অস্থির হওয়া:** ড্রোন বা রোবটে $\alpha$ খুব ছোট (যেমন `0.02`) করে ফেললে সেন্সর তো খুব মসৃণ হবে, কিন্তু এত দেরিতে (Phase Lag) খবর পৌঁছাবে যে ড্রোন দুলতে দুলতে উল্টে যাবে!

## ৫. Game Theory & World Lens (বাস্তব জীবনের কৌশল)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | প্রতিদিনের খবরে, সোশ্যাল মিডিয়ায় বা বাজারে ৯০% হলো ক্ষণস্থায়ী **হাই-ফ্রিকোয়েন্সি নয়েজ**, আর মাত্র ১০% হলো আসল **লো-ফ্রিকোয়েন্সি সিগন্যাল**। |
| **Dominant Strategy** | জীবনের প্রতিটি সিদ্ধান্তে মানসিক **Low-Pass Filter** চালানো—একদিনের ওঠানামায় আতঙ্কিত না হয়ে ৩০ দিনের গড় প্রবণতা (Trend) দেখে সিদ্ধান্ত নেওয়া। |
| **Red-Ocean / Exploitation Trap** | প্রতিটি ব্রেকিং নিউজ বা ক্ষণস্থায়ী হাইপে তাৎক্ষণিক রিঅ্যাক্ট করা (No Filter)—এতে শক্তি ও ফোকাস দুটোই নষ্ট হয়। |
| **Second-Order Effects** | সস্তা হার্ডওয়্যারে ভালো DSP ফার্মওয়্যার লিখে তুমি দামি সেন্সরের সমমানের নির্ভুলতা মাত্র ১/১০ দামে অর্জন করতে পারো—যা বড় প্রতিযোগিতামূলক সুবিধা (Moat)। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

চারপাশের কোলাহল, গুজব আর তাৎক্ষণিক উত্তেজনার (Noise) ভেতর থেকে শান্ত মনে সত্য (Signal) আলাদা করতে পারা একজন মুমিন ও প্রজ্ঞাবান মানুষের অন্যতম বড় গুণ। কুরআনেও কোনো সংবাদ পাওয়ার সাথে সাথে তা যাচাই (তাবাইয়ুন) করার নির্দেশ দেওয়া হয়েছে—যা আসলে মানবমনের সর্বশ্রেষ্ঠ নৈতিক ফিল্টার।

## ৭. Ultra-Creativity & Cross-Domain Synthesis (ESP ও নতুন উদ্ভাবন)

* **ESP রিয়েল-টাইম পাম্প/মোটর ভাইব্রেশন ডক্টর:** একটি সস্তা `MPU6050` অ্যাক্সেলেরোমিটার ও `ESP` দিয়ে তুমি পানির পাম্প বা ফ্যানের কম্পন মাপতে পারো। `EMA` দিয়ে স্বাভাবিক ঝাঁকুনি বাদ দিয়ে এবং `FFT` দিয়ে নির্দিষ্ট ফ্রিকোয়েন্সির পিক দেখে বিয়ারিং নষ্ট হওয়ার ১ মাস আগেই অ্যালার্ট পাওয়া সম্ভব!
* **ক্রস-ডোমেইন সংযোগ:** `Part-02`-এর Fourier Transform, `Part-07`-এর `ESP` EMA ফিল্টার এবং `Part-11`-এর ড্রোন IMU ভাইব্রেশন ফিল্টারিং—সবগুলোই এই একই DSP-এর সরাসরি প্রয়োগ।

## ৮. Build-from-Scratch Challenge (হাতে-কলমে চ্যালেঞ্জ ও ৳০ হোম এক্সপেরিমেন্ট)

* **৳০ হোম এক্সপেরিমেন্ট ("হাতের অনুমান বনাম ৫-পয়েন্ট Moving Average ল্যাব"):**
  ১. একটি বই বা টেবিলের দৈর্ঘ্য স্কেল ছাড়াই চোখ দিয়ে আন্দাজ করে ৫ বার আলাদা আলাদা কোণ থেকে কাগজে লেখো (ধরো: `24, 27, 25, 22, 26` সেমি)।
  ২. এবার স্কেল দিয়ে আসল দৈর্ঘ্য মাপো (ধরো `25.0` সেমি)।
  ৩. দেখো একক অনুমানগুলোর কোনোটি ২–৩ সেমি ভুল হলেও, ৫টির **গড় (Moving Average = 24.8 সেমি)** আসল মানের কতটা কাছাকাছি চলে এসেছে! ঠিক এভাবেই `ESP` বারবার গড় নিয়ে নয়েজ কমিয়ে দেয়।
* **Feynman Test:** একজন বন্ধুকে ১ মিনিটে বোঝাও—"অতিরিক্ত স্মুথ ফিল্টার লাগালে ড্রোন উল্টে যেতে পারে কেন?"

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

১. **আমাদের Python সিমুলেশনে `5-Point Moving Average` ও `EMA (alpha=0.25)` ফিল্টার নয়েজ কত শতাংশ কমিয়েছে?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
Raw RMS Error ছিল `0.4243`। `5-Point Moving Average` তা কমিয়ে `0.1938` (`54.3%` হ্রাস) করেছে, আর `EMA (alpha=0.25)` কমিয়ে `0.2541` (`40.1%` হ্রাস) করেছে—যেখানে EMA-তে মাত্র ১টি ভ্যারিয়েবল RAM লাগে!
</details>

২. **EMA ফর্মুলা $y[n] = \alpha x[n] + (1-\alpha) y[n-1]$-এ $\alpha$-এর মান কমিয়ে `0.05` করলে কী পরিবর্তন হবে?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
আউটপুট আরও বেশি স্মুথ হবে (নয়েজ আরও কমবে), কিন্তু সেন্সরের নতুন পরিবর্তনে সাড়া দিতে বেশি সময় লাগবে (Lag বাড়বে)।
</details>

৩. **১০০ Hz-এর কোনো কম্পন সঠিকভাবে মাপতে হলে Nyquist Theorem অনুযায়ী ন্যূনতম কত Hz-এ স্যাম্পল নিতে হবে?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
২০০ Hz-এর বেশি (বাস্তবে নিরাপদ ফলাফলের জন্য সাধারণত ৫ থেকে ১০ গুণ অর্থাৎ ৫০০–১,০০০ Hz নেওয়া হয়)।
</details>

## ১০. Mastery Checklist ও Navigation

- [ ] আমি Moving Average (FIR) ও EMA (IIR) ফিল্টারের পার্থক্য ও RAM খরচ বুঝেছি।
- [ ] আমি Python-এ সেন্সর নয়েজ ফিল্টারিং সিমুলেশন চালিয়ে RMS Error তুলনা করেছি।
- [ ] আমি ৳০ ৫-বার অনুমান বনাম গড় নেওয়ার পরীক্ষাটি করেছি।
- [ ] আমি জানি কীভাবে `ESP`-এ ১ লাইন EMA কোড লিখে সেন্সর স্থির করতে হয়।

| আগের অধ্যায় | মাস্টার সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 19: Embedded Filesystems (LittleFS / NVS)](../20-embedded-filesystems-littlefs-wear-leveling-and-power-loss-safe-logging/lesson-19-embedded-filesystems-littlefs-wear-leveling-and-power-loss-safe-esp.md) | [Part 07 README](../README.md) | আসছে (Lesson 21) |
