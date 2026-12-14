# คู่มือการใช้งานฉบับสมบูรณ์ที่สุด (Complete Reference Manual)
# **PSK EQ Studio v1.0** (`Windows` & `Android`)

> **เวอร์ชันซอฟต์แวร์:** `v1.0` (`1.0.0.0` Windows / Android `versionCode = 1`, `versionName = "1.0"`)  
> **รองรับระบบปฏิบัติการ:** Windows 10 / 11 (x64) และ Android 9.0 (API 28) ขึ้นไปจนถึง Android 14+

**PSK EQ Studio v1.0** คือระบบปรับแต่งและประมวลผลเสียงระดับสตูดิโอแบบ **System-Wide Audio DSP** ทั้งเครื่องสำหรับ **Windows** (`PSK EQ Studio.exe`) และ **Android** (`PSK-EQ-v1.0.apk`) ใช้แกนคณิตศาสตร์ DSP กลางภาษา Rust (`crates/psk-dsp` + WebAssembly `psk_dsp.wasm`) ครอบคลุมตั้งแต่ **60-Band Graphic EQ**, **10-Band Parametric EQ + AutoEQ 69 รุ่น + Cross-Headphone Sound Cloning**, **Crossover 6–48 dB/Oct**, **10-Band Multi-Band Compressor**, **4-Stem Separator**, **3D HRTF / 8D Spatial**, **Wi-Fi ควบคุมเครื่อง PC จากมือถือ**, **วัดห้องไร้สาย**, ไปจนถึงระบบ **NIOSH Safe Hearing Guard** และ **Look-Ahead Brickwall Limiter (`-0.1 dBFS`)**

---

## สารบัญ

1. [บทที่ 1: สถาปัตยกรรมระบบและลำดับสายสัญญาณ (Signal Chain)](#บทที่-1-สถาปัตยกรรมระบบและลำดับสายสัญญาณ)
2. [บทที่ 2: การติดตั้งและเตรียมระบบ (Windows, Equalizer APO, Virtual Cable และ Android)](#บทที่-2-การติดตั้งและเตรียมระบบ)
3. [บทที่ 3: หน้าจอหลัก, แถบหัวอัจฉริยะ, AI Smart Tune, Easy Mode และ 24 ธีม](#บทที่-3-หน้าจอหลัก-แถบหัวอัจฉริยะ-ai-smart-tune-easy-mode-และ-24-ธีม)
4. [บทที่ 4: คู่มือเจาะลึกครบทั้ง 9 Studio Workspaces](#บทที่-4-คู่มือเจาะลึกครบทั้ง-9-studio-workspaces)
   - [4.1 Graphic EQ & Equalizer Visualizers](#41-graphic-eq--equalizer-visualizers)
   - [4.2 Parametric & Room (~69 AutoEQ, Room Sweep & Headphone Cloning)](#42-parametric--room)
   - [4.3 Dynamics & Xover (Crossover Graph, 10-Band MBC, FPS Shield & Broadcast Ad-Guard)](#43-dynamics--xover)
   - [4.4 FX & Spatial (Reverb, BPM Delay, 8D, HRTF, Vectorscope & Saturation)](#44-fx--spatial)
   - [4.5 Mixer & Monitor (Control Room, Linear-Phase FIR, 4-Stem, Scene Pads & WASAPI Multi-Bus)](#45-mixer--monitor)
   - [4.6 Studio I/O & Live (Mic Lab, VST, 32-bit WAV, OBS, MIDI, Wi-Fi Remote, Webhook & Audio Pipe)](#46-studio-io--live)
   - [4.7 Analyzer & R128 (RTA 6 รูปแบบ, EBU R128 Radar & Dual-FFT)](#47-analyzer--r128)
   - [4.8 Presets & Import (24 Factory Presets, Reference EQ Match, QR Card & LAN Sync)](#48-presets--import)
   - [4.9 Health & Guide (Gain Audit, NIOSH Hearing Guard, Watchdog & Blind ABX)](#49-health--guide)
5. [บทที่ 5: คู่มือการใช้งาน Android (`PSK-EQ-v1.0.apk`) อย่างละเอียด](#บทที่-5-คู่มือการใช้งาน-android-psk-eq-v10apk)
6. [บทที่ 6: ตารางอ้างอิงสำหรับผู้ใช้ขั้นสูง (คีย์ลัด, OSC, API, Webhook และตำแหน่งไฟล์ระบบ)](#บทที่-6-ตารางอ้างอิงสำหรับผู้ใช้ขั้นสูง)
7. [บทที่ 7: การแก้ไขปัญหาที่พบบ่อย (Troubleshooting Matrix)](#บทที่-7-การแก้ไขปัญหาที่พบบ่อย)

---

## บทที่ 1: สถาปัตยกรรมระบบและลำดับสายสัญญาณ

### 1.1 โหมดประมวลผลเสียงบน Windows (เลือกได้ 2 เส้นทาง)
1. **โหมด Equalizer APO (`APO Active` — ค่าเริ่มต้นแนะนำสำหรับทุกคน):**
   - `PSK EQ Studio.exe` รัน WebView2 คู่กับ Local HTTP/WebSocket Server บนพอร์ต `127.0.0.1:47831`
   - ทุกครั้งที่ปรับค่า EQ, Preamp, Phase, Crossover, Linear-Phase FIR, Delay หรือ M/S Matrix ตัว Backend (`src/apo.rs`) จะเขียนไฟล์ `pskeq.txt` เข้าโฟลเดอร์ Equalizer APO แบบ **Atomic Write + Retry** พร้อมระบบ **Watchdog** (`src/watchdog.rs`) ตรวจยืนยันความถูกต้องทุก ๆ 3 วินาที และบันทึก Snapshot ปลอดภัยล่าสุดไว้ที่ `pskeq-last-good.txt`
   - **การป้องกันเสียงเบิ้ลเมื่อเปิดเพลงทดสอบในโปรแกรม:** ขณะที่ Equalizer APO ทำงานอยู่ (`APO Active`) ตัว `AudioWorkletProcessor` ใน `dsp-worklet.js` จะรับธง `apoActive = true` เพื่อ **ข้ามขั้นตอนซ้ำซ้อน** (GEQ / PEQ / Crossover / Master Preamp) ไม่ให้เสียงโดน EQ สองชั้น แต่ยังคงรันเอฟเฟกต์เสริมที่ APO ทำไม่ได้ (เช่น Tube/Tape Saturation, 4/10-Band MBC, 8D Auto-Pan, Band Solo, Brickwall Limiter) ให้ได้ยินอย่างถูกต้อง
2. **โหมด Rust Full-DSP Audio Pipe (ทางเลือกระดับโปรผ่าน Virtual Cable):**
   - เปิดใช้งานในแท็บ **`Studio I/O & Live` → `SYSTEM FULL-DSP AUDIO PIPE`**
   - ใช้เอนจิน `crates/psk-dsp` (`src/dsp_pipe.rs`) ประมวลผลเสียง Windows ทั้งระบบผ่าน Virtual Audio Cable (`VB-Audio Virtual Cable` ฯลฯ) แล้วส่งออกไปยังลำโพง/หูฟังจริง
   - ทำให้เอฟเฟกต์ที่ Equalizer APO ปกติทำไม่ได้ (เช่น Tube/Tape Saturation, Harmonic Exciter, Bass Enhancer, 4-Band MBC, Dynamic EQ, 8D Auto-Pan, FPS Gaming Shield, Broadcast Ad-Guard AGC) **มีผลกับ YouTube, Spotify, เกม และทุกโปรแกรมบน Windows** พร้อมสั่งปิด EQ ฝั่ง Equalizer APO อัตโนมัติไม่ให้ซ้อนกัน

### 1.2 เส้นทางประมวลผลเสียงบน Android
- แอป `PSK-EQ-v1.0.apk` ทำงานผ่าน Foreground Service (`EqService`) บน **Audio Session `0` (Global Mix)** และ Session ย่อยของแต่ละแอปเพลง เพื่อขับเคลื่อน **Android `DynamicsProcessing`** (PreEQ สูงสุด 64 แบนด์ + MBC 10 แบนด์ + Brickwall Limiter `-0.1 dBFS`) ร่วมกับ `LoudnessEnhancer`, `Virtualizer` และ `AudioDeviceCallback`
- หากต้องการฟังไฟล์ความละเอียดสูงโดยตรงหรือต่อ USB DAC มี **`HiResEngine`** เล่นเสียงแบบ `AudioTrack 32-bit Float` พร้อม Bypass เส้นทางผสมเสียงปกติได้

### 1.3 ลำดับการไหลของสัญญาณ (7-Stage Signal Chain)
1. **Input / Preamp & Polarity:** Master Volume L/R (`-24` ถึง `+12 dB`), Auto-Preamp Compensation, Night Mode Offset (`-3.5 dB` พร้อมลดซับ-ย่านแหลมตอนดึก), Invert Phase L/R (`0° / 180°`)
2. **Graphic EQ & Linear-Phase FIR:** 5 / 10 / 15 / 30 / 60-Band ISO หรือ Convolution Impulse Response แบบ Linear-Phase FIR (`1024 / 2048 / 4096 taps`)
3. **Parametric EQ (10-Band):** Peak/Bell, Low Shelf, High Shelf, High Pass, Low Pass, Notch, All-Pass (พร้อมปุ่ม `🎧 Solo` ฟังเฉพาะย่าน)
4. **Dynamic Contour & Crossover:** Dynamic EQ (`3.2 kHz`), Subsonic High-Pass, Bass Enhancer, De-Esser (`7 kHz`), และ 2-Way Crossover (`6–48 dB/Oct` Linkwitz-Riley / Butterworth / Bessel + Sub-Out 2.1)
5. **Saturation, Enhancers & Dynamics:** 2x/4x Oversampled Saturation (`Tube` / `Tape`), Harmonic Exciter, **Broadcast Ad-Guard Leveler AGC**, Broad-band Compressor, **4/10-Band MBC**, **🎯 FPS Gaming Transient Shield**
6. **Time & Spatial FX:** Stereo Chorus, BPM-Sync Delay (`ms` + Feedback), Digital Reverb (`Hall` / `Room` / `Plate`), Mid/Side Bus, Bass Mono-Maker, Stereo Widener, Speaker Distance Delay (`ms`), **8D Auto-Pan**, **3D HRTF Binaural** (รองรับ Gyro/Yaw), **4-Stem Separator** (`Vocal / Drums / Bass / Other`)
7. **Safety Protection Layer:** **NIOSH Safe Hearing Auto-Fatigue Taper** + **Mandatory Look-Ahead Brickwall Limiter (`-0.1 dBFS`)** + Panic Hook ที่คืนค่า Bypass ให้ APO ทันทีหากเกิดเหตุขัดข้อง

---

## บทที่ 2: การติดตั้งและเตรียมระบบ

### 2.1 รายชื่อไฟล์ในโฟลเดอร์ชุดติดตั้ง (Installer Bundle)
เมื่อเปิดโฟลเดอร์รวมตัวติดตั้ง (`dist\PSK_EQ_v1.0_Installer_Bundle` หรือแตกจาก ZIP) จะพบไฟล์สำคัญดังนี้:
- **`PSK_EQ_Setup_v1.0.exe`**: ตัวติดตั้งอัตโนมัติสำหรับ Windows (สร้าง Shortcut, ลงโปรแกรม และช่วยติดตั้ง Equalizer APO พร้อมเปิดสิทธิ์โฟลเดอร์ `config` อัตโนมัติ)
- **`EqualizerAPO-x64-1.4.2.exe`**: ตัวติดตั้งเอ็นจินเสียงระดับระบบสำหรับ Windows x64
- **`PSK-EQ-v1.0.apk`**: ไฟล์ติดตั้งแอปพลิเคชันสำหรับ Android (Signed Release APK)
- **`PSK_EQ_Studio_v1.0_Release.zip`**: ชุด Portable สำหรับแตกไฟล์ใช้งานบน Windows โดยไม่ต้องติดตั้งลง Program Files
- **`PSK_EQ_User_Manual.md`** และ **`PSK_EQ_User_Manual.html`**: คู่มือการใช้งานฉบับสมบูรณ์ (แบบ Markdown และหน้าเว็บออฟไลน์ค้นหาคำได้)
- **`INSTALL_GUIDE_TH.txt`**: สรุปลำดับการติดตั้งสั้น ๆ สำหรับเปิดอ่านทันที

### 2.2 ขั้นตอนติดตั้งบน Windows (แนะนำแบบละเอียด)
1. **รันตัวติดตั้ง `PSK_EQ_Setup_v1.0.exe`** (กด Yes เมื่อ Windows ถามสิทธิ์ Administrator)
2. ในหน้าจอ **Select Additional Tasks**:
   - ติ๊ก **`Install Equalizer APO 1.4.2 (Required for System-Wide Audio)`** หากเครื่องยังไม่เคยลง Equalizer APO มาก่อน
   - ติ๊ก **`Create a Desktop shortcut`** เพื่อสร้างไอคอนบนหน้าจอ
3. เมื่อ **Equalizer APO Configurator (Device Selector)** เด้งขึ้นมา:
   - ในแท็บ **Playback devices** ให้ติ๊กช่องหน้าลำโพง/หูฟังหลักที่คุณใช้งานจริง (เช่น `Speakers (Realtek Audio)`, `Headphones`, `USB Audio DAC`)
   - กด **OK** (หากโปรแกรมถามให้ **Reboot / Restart Windows** แนะนำให้รีสตาร์ตเครื่อง 1 ครั้งเพื่อให้ Audio Service ทำงานสมบูรณ์)
4. ตัวติดตั้งจะรันคำสั่ง `icacls "C:\Program Files\EqualizerAPO\config" /grant *S-1-5-32-545:(OI)(CI)M` เพื่ออนุญาตให้ `PSK EQ Studio.exe` เขียนไฟล์คอนฟิกได้โดยไม่ต้องกด Run as Administrator ทุกครั้ง

> **หมายเหตุสำหรับโหมด Full-DSP Audio Pipe (ทางเลือก):** หากต้องการใช้ Tube Saturation, 4-Band MBC, Harmonic Exciter หรือ 8D กับเสียงทั้งระบบ Windows ให้ติดตั้ง **VB-Audio Virtual Cable**, ตั้งค่า Playback เริ่มต้นของ Windows เป็น `CABLE Input`, แล้วไปเปิด **Full-DSP Pipe** ในแท็บ `Studio I/O & Live` โดยเลือก Input = `CABLE Output` และ Output = ลำโพง/หูฟังจริงของคุณ

### 2.3 ตัวช่วยเริ่มต้นใช้งานครั้งแรก (Onboarding Wizard)
เมื่อเปิด `PSK EQ Studio.exe` ครั้งแรก หน้าต่าง Onboarding 3 ขั้นตอนจะปรากฏขึ้น:
1. เลือกภาษาเริ่มต้น (**ไทย** หรือ **English**)
2. เลือกแนวการใช้งานที่ฟังบ่อยที่สุด (Music / Movies / Gaming / Podcast / Bass / Karaoke) เพื่อโหลดพรีเซ็ตตั้งต้นให้ทันที
3. ตรวจสอบสถานะ **Equalizer APO**: หากเชื่อมต่อแล้วจะขึ้นแถบสีเขียว พร้อมปุ่มเริ่มใช้งานทันที

### 2.4 ขั้นตอนติดตั้งบน Android (`PSK-EQ-v1.0.apk`)
1. คัดลอกไฟล์ `PSK-EQ-v1.0.apk` ลงมือถือ Android (รองรับ **Android 9.0 / API 28** ขึ้นไป) แล้วแตะไฟล์เพื่อติดตั้ง (เปิดสิทธิ์ *Install unknown apps* ให้ตัวจัดการไฟล์หากระบบถาม)
2. **สำคัญมากหากเคยลงเวอร์ชันเก่าก่อนหน้า (เช่น v4.0):** เนื่องจากรุ่นนี้รีเซ็ต `versionCode` กลับมาเริ่มที่ `1` (`versionName="1.0"`) Android OS จะไม่อนุญาตให้ติดตั้งทับตัวเลขที่สูงกว่า **กรุณาลบแอป PSK EQ เดิมออกก่อน** แล้วจึงติดตั้ง `PSK-EQ-v1.0.apk`
3. เมื่อเปิดแอปครั้งแรก แนะนำให้อนุญาตสิทธิ์ต่อไปนี้:
   - **Microphone (`RECORD_AUDIO`)**: ใช้สำหรับแถบสเปกตรัมสด, Mic Lab และฟีเจอร์วัดห้องไร้สาย Wireless Calibration
   - **Notifications (`POST_NOTIFICATIONS`)**: ใช้แสดงตัวควบคุมตลอดเวลาในแถบแจ้งเตือนเพื่อให้ Android ไม่ปิดการทำงาน DSP เบื้องหลัง
   - **Camera (`CAMERA`)**: ใช้เฉพาะตอนกดสแกน QR Code นำเข้าพรีเซ็ต

---

## บทที่ 3: หน้าจอหลัก, แถบหัวอัจฉริยะ, AI Smart Tune, Easy Mode และ 24 ธีม

### 3.1 แถบด้านบน (`Topbar`)
- **Brand & สถานะ (`#apoPill`):** แสดงเวอร์ชัน **`Studio v1.0`** และป้ายสถานะเอนจิน (`APO Active` สีเขียว / `Bypass` สีเหลือง / `APO Denied` / `No APO`) กดคลิกที่ป้ายเพื่อกระโดดไปหน้า `Health & Guide` ทันที
- **Smart Telemetry Pill (`#intelPill`) — โหมดแสดงผลนิ่งสบายตา:**
  - **Genre Badge:** แสดงแนวเสียงที่วิเคราะห์สดจาก WASAPI Loopback (หน่วงการสลับแนวเพลง `2600 ms` เพื่อไม่ให้กะพริบเปลี่ยนชื่อบ่อย)
  - **LUFS / Peak Badge:** ค่าความดังเฉลี่ยและ Peak (`font-variant-numeric: tabular-nums` ป้องกันตัวเลขสั่นซ้าย-ขวา และอัปเดต DOM ทุก `850 ms`)
  - **`👁 นิ่ง` / `▶ Live` (`#intelHoldBtn`):** กด 1 ครั้งเพื่อสลับเป็นโหมด **Calm Mode (`Display Paused`)** หยุดตัวเลขและแนวเพลงให้นิ่งสนิทไม่รบกวนสายตาขณะปรับแต่ง
  - **Device Badge + `📌 ผูกอุปกรณ์`:** แสดงชื่อลำโพง/หูฟังปัจจุบัน และบันทึกกฎให้สลับพรีเซ็ตอัตโนมัติทุกครั้งที่เสียบอุปกรณ์นี้
  - **App Badge + `🎯 ผูกแอป`:** แสดงชื่อโปรแกรมที่เล่นเสียง/เปิดอยู่ (เช่น `spotify.exe`, `chrome.exe`, `valorant.exe`) พร้อมผูกพรีเซ็ตเฉพาะแอปนั้น
  - **Track Badge + `🎵 ผูกเพลง`:** แสดงชื่อเพลงที่กำลังเล่น (ดึงจาก Windows SMTC / Android Notification) พร้อมผูกพรีเซ็ตจำเฉพาะเพลงนั้น
- **ปุ่มควบคุมฝั่งขวา:**
  - **`EQ เปิด` (`#ab`):** สลับเปิด/Bypass ระบบ EQ ทั้งหมดทันที
  - **`A/B` (`#abcmp`):** สลับเปรียบเทียบเสียงระหว่าง Slot A และ Slot B (กดเพื่อบันทึก/เทียบแบบชดเชยความดัง)
  - **`โหมดง่าย` / `โหมดสตูดิโอ` (`#modeBtn`):** สลับหน้าจอระหว่าง Easy Mode (5 สไลเดอร์ง่ายๆ) และ Studio Mode 9 แท็บ
  - **`🖥 PC Wi-Fi` (`#pcRemoteBtn`):** แสดงเฉพาะบน Android เพื่อสแกนและควบคุมเครื่อง PC ในวง Wi-Fi เดียวกัน
  - **ตัวเลือกธีม (`#themeSel`):** เลือกเปลี่ยนสีหน้าจอได้ **24 ธีม** ใน 4 หมวดหมู่
  - **สวิตช์ภาษา (`ไทย / EN`):** เปลี่ยนภาษาหน้าจอทั้งหมดทันทีโดยไม่รีเซ็ตเสียง

### 3.2 ตารางธีมทั้งหมด 24 แบบ
| หมวดหมู่ | รายชื่อธีม (6 แบบต่อหมวด) |
|---|---|
| **Studio Reference** | `Emerald Studio`, `Obsidian Mono`, `Cobalt Console`, `Studio Gold`, `Neve Copper`, `Graphite Teal` |
| **Analog & Vintage** | `Tube Warmth`, `McIntosh VU`, `80s Cassette`, `Dark Vinyl`, `Analog Olive`, `Desert Mastering` |
| **Cyber & Neon** | `Violet Synth`, `Cyberpunk 2077`, `Synthwave Outrun`, `Crimson Arena`, `Phosphor Matrix`, `Ultraviolet Club` |
| **Nature & Light** | `Arctic Frost`, `Sakura Night`, `Zen Matcha`, `Pacific Sunset`, `Abyssal Biolume`, **`Daylight Studio (Light)`** (ธีมสว่าง) |

### 3.3 แถบคำสั่งด่วนและ ✨ AI Smart Tune (`.cmd-strip`)
- **AI Smart Tune:** พิมพ์คำสั่งภาษาไทยหรืออังกฤษได้อิสระ เช่น `"ร้องชัด เบสนุ่ม ลด 200Hz"`, `"โหมดเกม ฝีเท้าชัด"`, `"ถนอมหู ไม่ล้า"`, `"คาราโอเกะ"` หรือกดปุ่ม Chip สำเร็จรูป 6 ปุ่ม (`ร้องชัด+กระชับ`, `เบสนุ่มสบายหู`, `ฟังในรถ`, `คาราโอเกะ`, `ดูหนัง 3D`, `Podcast`) ระบบ `ai_tone.rs` จะคำนวณ Headroom ก่อนปรับเพื่อป้องกันการบูสต์ซ้ำจนเสียงแตก
- **Quick Toggles 6 ปุ่ม:**
  1. **`🎤 ตัดเสียงร้อง` (`Vocal Cut`):** ลดเสียงร้องตรงกลางเพื่อร้องคาราโอเกะ
  2. **`🌙 กลางคืน` (`Night Mode`):** ลด Preamp `-3.5 dB` พร้อมคุมซับเบส/แหลมไม่ให้รบกวนคนรอบข้าง
  3. **`-14 LUFS`:** คุมความดังอัตโนมัติให้ใกล้เคียงมาตรฐานสตรีมมิง (`-14 LUFS`)
  4. **`Auto-Adapt`:** เปลี่ยนพรีเซ็ตอัตโนมัติตามแนวเพลงที่ระบบตรวจจับได้
  5. **`Auto-App`:** สลับพรีเซ็ตอัตโนมัติตามโปรแกรม/เกมที่กำลังเล่นเสียง
  6. **`SUPER DSP`:** เปิดชุดประมวลผลเต็มประสิทธิภาพ (4x Oversampled True-Peak Limiter & Full FX)

### 3.4 Easy Mode (โหมดง่าย)
ออกแบบสำหรับผู้ใช้ทั่วไป:
- **6 การ์ดบรรยากาศ (Scenes):** `ฟังเพลง`, `ดูหนัง`, `เล่นเกม`, `ประชุม/พอดแคสต์`, `เบสนุ่มลึก`, `คาราโอเกะ` (แตะ 1 ครั้งเปลี่ยนเสียงทันที)
- **5 สไลเดอร์ภาษาเข้าใจง่าย:** `เบส (Bass)`, `เสียงร้อง (Vocals)`, `ความใส (Clarity)`, `เวทีเสียง (Stage Width)`, `ความดัง (Volume)`
- ปุ่มลัด `🎤 ตัดเสียงร้อง`, `🌙 โหมดกลางคืน` และสวิตช์หลัก `EQ เปิดอยู่`

---

## บทที่ 4: คู่มือเจาะลึกครบทั้ง 9 Studio Workspaces

### 4.1 Graphic EQ
1. **เครื่องเล่นไฟล์เสียงภายในแอป:** ปุ่ม `▶ เล่น`, ช่องเลือกเพลง `#src`, ปุ่ม `+ เพิ่มเพลง MP3/WAV/FLAC`, แถบเลื่อนเวลา `#seek` (`⟲ 10` / `10 ⟳`) และปุ่ม **`🎧 Hi-Res 32f`** (บน Android สำหรับเล่นไฟล์ 32-bit Float / USB-DAC)
2. **กราฟ Master Response & Live Spectrum (`#masterScope`) — พร้อม Visualizer 5 รูปแบบ:**
   - **Drag-to-Sculpt:** คลิกหรือลากเมาส์วาดเส้นตรงบนกราฟเพื่อปรับ Gain ข้ามหลายแบนด์พร้อมกันแบบต่อเนื่อง
   - **ดับเบิลคลิกบนกราฟ:** คืนค่าแบนด์ที่ตำแหน่งความถี่นั้นกลับเป็น `0.0 dB`
   - **ตัวเลือก Visualizer (`#scopeStyleSel`):**
     - `Bars + Peaks`: แท่งสเปกตรัมพร้อมขีด Peak Hold
     - `Neon Wave`: คลื่นแสงนีออนเรืองแสงต่อเนื่อง
     - `Mirror Pulse`: สเปกตรัมสมมาตรสะท้อนบน-ล่างจากจุดกึ่งกลาง
     - `Plasma Orbs`: เม็ดแสงพลาสมาลอยตามระดับพลังงานความถี่
     - `Calm Curve`: **โหมดนิ่งสบายตา** ซ่อนการเต้นของแท่งสเปกตรัม แสดงเฉพาะเส้นโค้ง EQ ที่ปรับไว้
   - **`LED: Live`** (`#ledbtn`): เปิด/ปิดไฟเรืองแสง `.mglow` หลังรางสไลเดอร์ และดูค่า **`Headroom HUD`**
3. **แผงสไลเดอร์ Bi-Polar Studio Console:**
   - เลือกจำนวนแบนด์: **`5` / `10` / `15` / `30`** (เรียงครบทั้ง `25 Hz – 20k Hz` ในหน้าจอเดียวบน Desktop) หรือ **`60` แบนด์** (เพิ่มสเกล `1/6 Octave`)
   - สีแท่งสไลเดอร์: บวกเป็นสี**มิ้นต์** / ลบเป็นสี**เหลืองอำพัน** แยกจากเส้นอ้างอิง `0 dB`
   - ปุ่มบนบาร์: `LINK L/R` (เชื่อมหรือแยก L/R อิสระ), `Auto-Preamp` (ลด Gain ต้นทางกัน Clip อัตโนมัติ), `Phase L` / `Phase R` (กลับเฟส `180°`)
   - แถบปรับละเอียดด้านล่าง: ปุ่ม `−0.5` / `+0.5 dB`, ช่องกรอกความถี่อิสระ (`16 – 22000 Hz`), `ความถี่มาตรฐาน (ISO)`, `Flat`, และ `ย้อนกลับ (Undo)` ได้สูงสุด 60 ขั้น (ถือ `Shift + ลาก` หรือหมุน Scroll Wheel ปรับละเอียดทีละ `0.1 dB`)

---

### 4.2 Parametric & Room
1. **Parametric EQ Interactive Graph (สูงสุด 10 แบนด์):**
   - ชนิดฟิลเตอร์ 7 แบบ (`#ptype`): `PEAKING (BELL)`, `LOW SHELF`, `HIGH SHELF`, `HIGH PASS`, `LOW PASS`, `NOTCH`, `ALL-PASS`
   - **วิธีควบคุมบนกราฟ:** ลากจุดปรับ Freq/Gain · **หมุน Scroll Wheel บนจุดเพื่อปรับค่า Q** · **ดับเบิลคลิกพื้นที่ว่างเพื่อสร้างจุดใหม่** · กด **`🎧 Solo`** เพื่อฟังเสียงเฉพาะย่านความถี่ของจุดที่เลือก
   - ปุ่มจัดการจุด: `+ จุด`, `− จุด`, `เปิดจุดนี้`, `รีเซ็ต`, และช่องปรับละเอียดใน `Selected Band Inspector`
2. **Auto-Room Calibration (วัดห้อง 3.2 วินาที):**
   - เลือก Target Curve (`Studio Flat`, `Harman Curve`, `Warm Hi-Fi`, `Car Bass`)
   - กด **`วัดห้องด้วย Sweep + ไมค์`** เพื่อปล่อยสัญญาณ Sweep วัดผลจากไมค์ USB/โน้ตบุ๊ก หรือกด **`📡 วัดห้องไร้สาย + L/R Delay`** เมื่อจับคู่มือถือ Android ใน Wi-Fi เดียวกันเพื่อวัดจากจุดนั่งฟังจริง พร้อมคำนวณชดเชยระยะหน่วง L/R (`ms`) อัตโนมัติ
3. **คลัง AutoEQ ในตัว 69 รุ่น + Target Blend + Import `.txt`:**
   - พิมพ์ค้นหาชื่อหูฟัง / IEM / Gaming / Monitor ในช่อง `#hpSearch` (เช่น `HD 600`, `Sony WH-1000XM5`, `AirPods Pro 2`, `Moondrop Blessing 3`, `HyperX Cloud II`, `DT 770 Pro`)
   - เลือกโปรไฟล์ผสมเสียง (`Neutral Target`, `Harman Bass (+2.5 dB)`, `Warm Studio (+2 / -1.5 dB)`, `Airy Detail (+1 / +2 dB)`) หรือกด `+ AutoEQ .txt` เพื่อนำเข้าไฟล์ Parametric `.txt` จากภายนอก
4. **🎭 Cross-Headphone Sound Cloning:**
   - เลือกหูฟังที่คุณใช้อยู่จริงทางซ้าย (`#cloneMineSel`) → เลือกรุ่นเรือธงที่อยากจำลองบุคลิกเสียงทางขวา (`#cloneGoalSel`, เช่น `Sennheiser HD 800 S` หรือ `Focal Clear MG`) → ปรับเปอร์เซ็นต์ความเหมือน (`25–100%`) แล้วกด **`🎭 Clone`**

---

### 4.3 Dynamics & Xover
1. **XOVER (ครอสโอเวอร์แยกย่านลำโพง + กราฟตอบสนอง `#xoCv`):**
   - แสดงเส้น Low-Pass (มิ้นต์), High-Pass (ฟ้า) และ Combined Vector Sum (ขาว) แบบเรียลไทม์ เห็นผลของ Phase ที่จุดตัดทันที
   - ตั้งค่า: `POWER`, `L / R LINK`, Slope (`6 / 12 / 18 / 24 / 48 dB/Oct`), ชนิดฟิลเตอร์ (`Linkwitz-Riley`, `Butterworth`, `Bessel`), ปุ่ม `Mute Low`, `Invert Low`, `Mute High`, `Invert High` และ **`Sub-Out 2.1 (APO)`** สำหรับส่งสัญญาณซับแยกช่องบน Equalizer APO
2. **DYNAMICS (Broad-Band Compressor, 10-Band MBC, Limiter):**
   - เปิด/ปิด `COMPRESSOR`, **`MBC (10-Band)`** แยกย่าน `SUB / BASS / LO B / LO M / MID / UP M / PRES / MID H / HIGH / AIR`, ปุ่ม `ทุกย่านพร้อมกัน` (`Link All Bands`) และดูมาตร **`Gain Reduction`** แบบสด
   - พรีเซ็ต DRC สำเร็จรูป: `DRC OFF`, `Light`, `Medium`, `Heavy (Car)`
   - **`🎯 FPS Transient Shield`:** ลดความดังฉับพลันของเสียงปืน/ระเบิด พร้อมยกย่าน `2–6 kHz` ให้เสียงฝีเท้าเด่นชัด
   - **`🎙 Broadcast Ad-Guard`:** ระบบ AGC คุมระดับความดังไม่ให้โฆษณาหรือเสียงเอฟเฟกต์พุ่งดังเกินไป และยกเสียงพูดให้ฟังง่ายตอนกลางคืน
   - **`LIMITER (-0.1 dBFS)`:** Brickwall Safety Limiter ป้องกันสัญญาณ Digital Clipping ระดับ `0 dBFS`

---

### 4.4 FX & Spatial
1. **FX Rack:** เปิด/ปิดเอฟเฟกต์รวม (`FX RACK`) และแยกโมดูล `REVERB` (`None / Hall / Room / Plate`), `DELAY` (รองรับกรอกค่า `BPM` + ตัวหาร `1/4, 1/8, 1/8d, 1/16` + ปุ่ม **`Sync Delay`**), และ `CHORUS` รวมถึง Subsonic Filter / Bass Boost / De-Esser
2. **Spatial, 8D Auto-Pan, HRTF Binaural & Vectorscope Goniometer:**
   - **`8D AUTO-PAN`:** หมุนตำแหน่งเสียงรอบศีรษะอัตโนมัติ
   - **`HRTF Room`:** จำลองห้องอะคูสติกแบบ 3 มิติ 5 โหมด (`OFF`, `Nearfield Studio ±30°`, `5.1 Cinema Surround`, `7.1.4 Atmos Dome`, `Live Concert Hall`)
   - **`🧭 Gyro Track` & `Yaw (-90°..+90°)`:** หมุนมุมหันศีรษะจำลองแบบสด หรือลิงก์กับเซ็นเซอร์ไจโรบนมือถือ
   - **Goniometer (`L/R Vector`) & Phase Correlation:** เช็กสมดุลซ้าย-ขวาและค่า Correlation (`-1` เฟสกลับจนเสียงหักล้าง ถึง `+1` สเตอริโอ/โมโนปลอดภัย)
3. **Advanced Tone:** Dynamic EQ (`3.2 kHz`), Smart Loudness, **Saturation** เลือกได้ทั้ง `Tube Saturation (2x OS)` และ `Tape Saturation (4x OS)`, และ **Voice Ducking (`ลดเพลงเมื่อพูด`)** พร้อมมาตรวัดระดับไมค์ (`mIn`) และ Gain Reduction (`mGr`)

---

### 4.5 Mixer & Monitor
1. **Control Room & FOH Monitor Matrix:**
   - สลับโหมดมอนิเตอร์: `Stereo`, `Mono`, `Side L-R`, `Swap L/R`, `Mute L`, `Mute R`
   - ปุ่มฮาร์ดแวร์สตูดิโอ: `MONO`, `DIM −20 dB`, `MUTE`, `SIDE`, `PHASE L`, `PHASE R` พร้อมมาตร L/R Peak Meter และจอตัวเลข `LUFS`, `TRUE PEAK`, `HEADROOM`
2. **Mastering Bus, Linear-Phase FIR & Alignment:**
   - **`Linear-Phase FIR`** เลือกความละเอียด `1024 / 2048 / 4096 taps` สำหรับปรับแต่ง EQ โดยไม่เกิด Phase Shift
   - **Mid/Side Bus** (แยกความดังตรงกลาง `Mid` และด้านข้าง `Side`), **Bass Mono-Maker** (รวมย่านต่ำให้เป็น Mono ตั้งแต่ความถี่ที่ตั้งเพื่อกันเบสพร่า/เฟสหักล้าง) และ **Speaker Distance Delay L/R (`ms`)**
   - ปุ่มลัดซิงค์: `🎤 ตัดเสียงร้อง`, `🌙 กลางคืน`
3. **Real-Time 4-Stem Separator Console:**
   - แยกปรับ Volume / `M` (Mute) / `S` (Solo) แบบเรียลไทม์สำหรับ **`VOCAL`**, **`DRUMS`**, **`BASS`**, **`OTHER`** และช่อง **`MASTER`**
   - ปุ่มลัดสำเร็จรูป: `Reset 100%`, **`🎤 Karaoke`** (ตัดเสียงร้องเก็บดนตรี), **`🗣 Acapella`** (เก็บเฉพาะเสียงร้อง), **`🥁 Drums+Bass`**
4. **Live Scene Recall Pads (1–8):** กด `💾 บันทึกลง Pad` แล้วเลือก Pad 1–8 เพื่อจำสถานะทุกอย่างไว้เรียกใช้สลับทันทีขณะไลฟ์หรือฟังเทียบ
5. **WASAPI Multi-Bus App Mixer:** แสดงรายชื่อโปรแกรมที่เล่นเสียงอยู่บน Windows จัดกลุ่มคุมระดับเสียงแยก 3 บัสอิสระคือ **`🎵 MUSIC`**, **`🎮 GAME`**, และ **`🎙 VOICE`** พร้อมปุ่ม `🔄 Refresh Apps`

---

### 4.6 Studio I/O & Live
1. **Signal Path & Generator:**
   - ดูสถานะสายสัญญาณจริง 3 ช่อง: แหล่งเสียง, เครื่องยนต์ DSP, และอุปกรณ์ขาออก & สถานะ Equalizer APO
   - ตัวสร้างสัญญาณทดสอบในตัว: `Test Beat (128 BPM)`, `Pink Noise`, `White Noise`, `Sine Sweep 20Hz-20kHz`, `Phase Check L/R`, และ `หยุดสัญญาณทดสอบ`
2. **Mic Lab & Feedback Destroyer:** เปิดไมค์ทดสอบ (`เปิด MIC LAB`), ปิดเสียง (`Mute`), เปิด **`SFD Auto-Notch`** ค้นหาและกดความถี่ไมค์หอนอัตโนมัติ รวมถึง Gain, Echo/AI De-Echo, Gate, De-Esser, Vocal Boost
3. **VST2 / VST3 / CLAP Insert Rack:** กำหนดโฟลเดอร์ปลั๊กอินแล้วกด `🔍 Scan` (ปลั๊กอิน VST2 `.dll` สามารถแทรกเข้า Equalizer APO System-Wide ได้โดยตรง ส่วน `.vst3`/`.clap` จะแสดงรายการที่พบในเครื่อง)
4. **32-bit WAV Recorder, Stream Safe Split & OBS Sync:**
   - **`⏺ Start 32-bit WAV Rec`**: บันทึกเสียงจาก Loopback ของระบบเป็นไฟล์ **Lossless 32-bit IEEE Float WAV** ลงโฟลเดอร์ `%USERPROFILE%\Documents\PSK_EQ_Recordings\` (กด `📂 Folder` เพื่อเปิดโฟลเดอร์ทันที)
   - **`🌊 Stream Safe Split`**: ให้คุณฟังเสียงที่ผ่าน EQ บนหูฟัง ขณะส่งเสียง Clean ที่ยังไม่แต่ง EQ ไปยังสายสตรีม OBS / Discord
   - **OBS WebSocket Sync**: ใส่ URL (`ws://127.0.0.1:4455`), กด `Connect OBS` และ `Bind Scene` เพื่อสลับพรีเซ็ต EQ ตามซีนที่สลับใน OBS
5. **MIDI, OSC, Wi-Fi Remote & Game/Stream Deck Webhook:**
   - **USB MIDI Learn**: กด `🎹 Connect MIDI` → เลือกเป้าหมาย (`Master Volume`, `EQ Bypass`, `Vocal Cut`, `Night Mode`, `Scene Pad 1/2`) → กด `MIDI Learn` แล้วหมุนปุ่มบน MIDI Controller
   - **Wi-Fi Remote (`:47832`)**: กด **`📱 Enable Wi-Fi Remote (:47832)`** เพื่อเปิดเซิร์ฟเวอร์ในวง LAN และแสดงปุ่ม `📋 Copy Sync URI` (`pskeq-sync://IP:47832/TOKEN`) กับ `🔄 New Token`
   - **Game Telemetry & Stream Deck Webhook**: รองรับ CS2 / Valorant Game State Integration (GSI) และ Elgato Stream Deck ผ่าน URL `http://127.0.0.1:47831/api/integrations/webhook` และ `/api/integrations/streamdeck?action=toggle_eq` (กด `⚡ Test Trigger` เพื่อทดลองได้ทันที)
6. **System Full-DSP Audio Pipe (`psk-dsp`):** เลือก Virtual Input และ Physical Output แล้วเปิดสวิตช์เพื่อให้เอฟเฟกต์ DSP ทั้งชุดทำงาน System-Wide ทั้ง Windows

---

### 4.7 Analyzer & R128
1. **RTA · Real-Time Spectrum Analyzer (6 รูปแบบ Visualizer):**
   - เลือกขนาด FFT: `2048` (ตอบสนองไว), `4096` (สมดุล), `8192`, `16384` (ละเอียดสุดสำหรับย่านต่ำ)
   - เลือกรูปแบบแสดงผล (`#rtaMode` ทำงานบน `OffscreenCanvas` ใน `scope-worker.js` เพื่อไม่หน่วงหน้าจอหลัก):
     - `LED Bars`: แท่ง LED พร้อมแถบ Peak Hold
     - `Smooth Wave`: เส้นกราฟคลื่นความถี่แบบเนียนเรียบ
     - `Mirror Symmetry`: สเปกตรัมสมมาตรขึ้น-ลงจากแกนกลาง
     - `Glow Orbs`: วงกลมพลังงานเรืองแสงตามย่านความถี่
     - `Thermal Bars`: กราฟความร้อนสีเหลือง-ส้ม-แดง
     - `Spectrogram Waterfall`: **Waterfall ไหลต่อเนื่องตามเวลา** แสดงประวัติความถี่จากขวาไปซ้ายพร้อมแถบความถี่ Peak ด้านบน
   - ปรับความเร็ว Decay และกด `ล้างค่าค้าง` (`Peak Hold`)
2. **EBU R128 Loudness Radar:**
   - เลือก Target Loudness (`-14 LUFS Spotify/YouTube`, `-16 LUFS Apple/Podcast`, `-23 LUFS EBU R128`)
   - แสดงค่า `M (Momentary)`, `S (Short-Term)`, `I (Integrated)`, `LRA (Loudness Range)` และ **`TRUE PEAK (dBTP)`** แบบ 4x Oversampling พร้อมกราฟวงกลม Radar
3. **Dual-FFT Transfer Function:** กด `▶ Measure` เพื่อวัด Magnitude, Phase Trace, Coherence และคำนวณ Acoustic Delay (`ms`) แล้วกด `⏱ Apply Delay` เพื่อชดเชยเวลาหน่วงให้ลำโพงอัตโนมัติ

---

### 4.8 Presets & Import
1. **บันทึก / ส่งออก / การ์ด QR / Backup:**
   - กรอกชื่อพรีเซ็ต → กด `บันทึก`
   - **`🖼 Preset Card PNG+QR`**: สร้างภาพการ์ดพรีเซ็ตพร้อมคิวอาร์โค้ดสำหรับแชร์ให้เพื่อนหรือสแกนเข้าแอป Android ทันที
   - **`ส่งออก APO .txt`**, **`ส่งออก JSON`**, **`สำรองข้อมูลทั้งหมด (Backup All)`** และ **`กู้คืน Backup`**
2. **Auto-Switch Rules:** จัดการกฎ **`Device Auto-Switch`**, **`App Auto-Switch`** (สลับโหมด `Audio-First` จับแอปที่ปล่อยเสียงจริงใน WASAPI หรือ `Window Focus`), และ **`Now Playing Track Auto-EQ`** รวมถึงปุ่ม `🔓 เปิดสิทธิ์อ่านแอป/เพลง` บน Android
3. **🎯 Reference Track EQ Matcher:** เลือกไฟล์เพลงต้นฉบับที่ชอบ (`MP3 / WAV / FLAC`) → ตั้งค่า `Strength (10–100%)` → กด **`Apply Match`** เพื่อให้ `match_ltas_eq` ปรับสมดุล 30-Band ของระบบให้ใกล้เคียงเพลงอ้างอิงโดยอัตโนมัติ
4. **📡 LAN Zero-Cloud Sync & Wi-Fi PC Remote:**
   - กด `🔍 ค้นหา PC` (สแกนผ่าน UDP `:47833`), กรอก/ตรวจ IP และ Pairing Token (`PSK...`) แล้วกด **`⬇ Pull`** (ดึงพรีเซ็ต/Binding จาก PC เข้าเครื่องนี้) หรือ **`⬆ Push`** (ส่งพรีเซ็ตแบบไม่ทับของเดิมจากเครื่องนี้ไปรวมกับ PC) หรือกด **`🖥 ควบคุม PC`**
5. **Pro Engineer Packs & Import:**
   - โหลดชุดพรีเซ็ตสายอาชีพ 4 แพ็ก (+3 โปรไฟล์ต่อแพ็ก): `Mastering`, `FOH PA`, `Esports`, `Audiophile` หรือ Export/Import เป็นไฟล์ `.pskpack.json`
   - นำเข้าจากกล้อง (`สแกน QR ด้วยกล้อง`), เลือกรูป QR, ไฟล์ `.json/.txt` หรือวางโค้ดข้อความ (`PSKEQ1`, `KJEQ2`, `KJEQ1`, `TGEQ9`, `SUKSAN-SET`, `GraphicEQ`)
6. **คลังพรีเซ็ตระดับมืออาชีพ 24 โปรไฟล์ (Factory Presets):**

| หมวดหมู่ | รายชื่อพรีเซ็ตทั้งหมด 24 โปรไฟล์ |
|---|---|
| **Studio / Mastering (6)** | `Flat`, `Mastering Reference`, `Warm Analog Tape`, `Acoustic Studio`, `Broadcast Clarity`, `Live FOH Concert PA` |
| **Music / Hi-Fi (7)** | `ฟังเพลง (Hi-Fi)`, `Jazz & Classical`, `Rock & Metal Punch`, `Pop & Dance`, `EDM / Club`, `Lo-Fi Chill`, `Mastering Mid/Side Air` |
| **Bass / Car (5)** | `เบสหนัก`, `เบสหนัก กลางชัด แหลมใส`, `เบสหนักนิ่มหู`, `Car Audio SPL`, `Sub-Bass Deep 808` |
| **Vocal / Karaoke (3)** | `เสียงร้องเด่น`, `คาราโอเกะ`, `Podcast & Voice` |
| **Cinema / Gaming (3)** | `ภาพยนตร์`, `Gaming Footsteps FPS`, `ดูหนังตอนดึก (Night)` |

---

### 4.9 Health & Guide
1. **Gain Staging & Headroom Audit:** คำนวณ **Safety Score (`0–100/100`)**, ค่า Boost สูงสุด, Preamp สุทธิ, Headroom และปุ่ม **`แก้ไขอัตโนมัติ (Auto-Fix)`** เพื่อลด Preamp ป้องกันเสียงแตก
2. **DSP Governor & NIOSH Safe Hearing Guard:**
   - ตรวจสอบ CPU Load ของ AudioWorklet และสวิตช์ **`เปิดพร้อม Windows` (`Autostart`)**
   - **`NIOSH Dose (%)`**: คำนวณปริมาณการรับเสียงสะสมรายวันตามมาตรฐาน NIOSH (เกณฑ์ `85 dB` ที่ `8 ชั่วโมง`, อัตราแลกเปลี่ยน `3 dB` ทุกๆ ความดังเพิ่ม 3 dB ระยะเวลาปลอดภัยลดลงครึ่งหนึ่ง)
   - **`🛡 Ear-Fatigue Taper`**: ลดระดับ Gain ลงอย่างนุ่มนวลอัตโนมัติเมื่อสะสมปริมาณเสียงใกล้ขีดจำกัด · กด **`Reset Dose`** เพื่อล้างค่าสะสมรายวัน
   - **`RESET / PANIC`**: ปุ่มฉุกเฉินคืนค่า Bypass ทั้งระบบทันที
3. **Equalizer APO & Watchdog Health + Live Inspector:** ดูสถานะการตรวจพบอุปกรณ์ของ APO, Log การทำงานของ Watchdog (`pskeq.txt`) และเนื้อหาจริงในไฟล์ `C:\Program Files\EqualizerAPO\config\pskeq.txt`
4. **👂 Blind ABX Ear-Test Trainer:**
   - ตั้งค่าเสียงที่ Slot A และ Slot B (กดปุ่ม `A/B` ด้านบนเพื่อบันทึกค่าเปรียบเทียบ)
   - กด **`▶ เริ่มทดสอบ Blind ABX (5 รอบ)`** → กดฟัง `A`, `B`, `X (สุ่มลับ)` แบบชดเชยความดัง LUFS-Matched → ทายว่า `X = A` หรือ `X = B` เพื่อฝึกแยกความต่างของเสียงอย่างปราศจากอคติ

---

## บทที่ 5: คู่มือการใช้งาน Android (`PSK-EQ-v1.0.apk`)

1. **System-Wide Equalizer (`EqService` + `EqEngine`):**
   - ทำงานเป็น Foreground Service ต่อเนื่องแม้พับแอปหรือปิดหน้าจอ ประมวลผลเสียงจาก YouTube, Spotify, TikTok, JOOX และเกมต่าง ๆ ผ่าน Android `DynamicsProcessing` (PreEQ 64-Band + MBC 10-Band + Brickwall Limiter `-0.1 dBFS`)
   - มี **Quick Settings Tile (`PSK EQ Studio`)** ให้ลากปุ่มลงมาไว้บนแถบควบคุมด่วนของมือถือเพื่อกดเปิด/ปิด Bypass EQ ได้ทันที
2. **ควบคุม PC ในวง Wi-Fi เดียวกัน (`🖥 PC Wi-Fi`):**
   - เปิด PC รัน `PSK EQ Studio.exe` และเปิด `Wi-Fi Remote (:47832)` ในแท็บ *Studio I/O & Live* (หรือดูป้ายเชื่อมต่อ)
   - บนมือถือ Android (ต่อ Wi-Fi เดียวกับ PC) แตะปุ่ม **`🖥 PC Wi-Fi`** ที่มุมบนขวา → กดค้นหาอัตโนมัติ → แตะเครื่อง PC → กดขออนุญาตจับคู่ (`Pair`) บน PC จะเด้งป๊อปอัป **ยืนยัน 1 คลิก**
   - หลังอนุมัติ หน้าจอ Android จะมีแบนเนอร์สีฟ้าด้านบนระบุว่ากำลังควบคุม PC และปรับ EQ, Volume, Presets, AI Smart Tune บนคอมพิวเตอร์ได้แบบเรียลไทม์ (กด `✕ กลับคุมมือถือ` เมื่อต้องการกลับมาคุมเสียงบนมือถือ)
3. **วัดห้องไร้สายด้วยไมค์มือถือ (`📡 วัดห้องไร้สาย + L/R Delay`):**
   - ขณะเชื่อม PC Wi-Fi อยู่ เปิดแท็บ *Parametric & Room* แล้วกด `📡 วัดห้องไร้สาย + L/R Delay` → ถือมือถือวางที่จุดนั่งฟังจริง → ระบบจะปล่อย Sweep จากลำโพง PC เข้าไมค์มือถือ แล้วคำนวณ Parametric EQ ชดเชยเสียงสะท้อนห้องพร้อมค่าหน่วงระยะลำโพงซ้าย/ขวา (`ms`) ส่งกลับเข้า Equalizer APO ของ PC ทันที
4. **🎧 Hi-Res 32-bit Float / USB-DAC Player (`HiResEngine`):**
   - แตะปุ่ม **`🎧 Hi-Res 32f`** ข้างช่องเลือกเพลงเพื่อเปิดไฟล์เสียงด้วย `AudioTrack` แบบ **32-bit Floating Point** และกำหนดเส้นทางไปยัง USB DAC อัตโนมัติเมื่อเสียบ DAC ภายนอก
5. **Auto-App, Track Auto-EQ & Hardware Auto-Switch:**
   - ในหน้า *Presets & Import* กดปุ่ม **`🔓 เปิดสิทธิ์อ่านแอป/เพลง`** (`NotificationListenerService` ของ `MediaTrackListener`) เพื่ออนุญาตให้แอปทราบชื่อแอปและเพลงที่กำลังเล่น แล้วใช้ปุ่ม `🎯 ผูกแอป` / `🎵 ผูกเพลง` สลับพรีเซ็ตให้อัตโนมัติ
   - ระบบ `AudioDeviceCallback` จะสลับพรีเซ็ตให้อัตโนมัติเมื่อคุณเสียบหูฟังมีสาย, ต่อ Bluetooth, หรือเสียบ USB DAC

---

## บทที่ 6: ตารางอ้างอิงสำหรับผู้ใช้ขั้นสูง

### 6.1 คีย์ลัดและ System Tray
| คีย์ลัด / ช่องทาง | การทำงาน |
|---|---|
| `Ctrl + Alt + E` | **Global Hotkey:** สลับเปิด / Bypass EQ (ทำงานแม้พับหน้าต่างลง System Tray) |
| `Ctrl + Alt + 1` | **Global Hotkey:** โหลดพรีเซ็ต **`Flat`** ทันที |
| `Ctrl + Alt + 2` | **Global Hotkey:** โหลดพรีเซ็ต **`ฟังเพลง (Hi-Fi)`** ทันที |
| `Ctrl + Alt + 3` | **Global Hotkey:** โหลดพรีเซ็ต **`เบสหนัก`** ทันที |
| `ArrowLeft` / `ArrowRight` | เลือกแบนด์ Graphic EQ ถัดไป / ก่อนหน้า |
| `ArrowUp` / `ArrowDown` | เพิ่ม / ลด Gain แบนด์ที่เลือกทีละ `0.5 dB` |
| `Shift + ลาก` / `Shift + ↑/↓` / Scroll | ปรับ Gain ละเอียดทีละ `0.1 dB` (หรือปรับ Q บน Parametric Node) |
| ดับเบิลคลิก (สไลเดอร์ / กราฟ Scope) | คืนค่าแบนด์นั้นเป็น `0.0 dB` (ดับเบิลคลิกที่ว่างบนกราฟ Parametric = เพิ่มจุดใหม่) |
| `Space` / `B` / `C` / `Ctrl + Z` | เล่น-หยุดเพลงในแอป / Bypass EQ / เทียบเสียง A-B / Undo (60 ขั้น) |

### 6.2 พอร์ตเครือข่าย, OSC, REST API และ Webhooks
- **Local App HTTP/WS Port:** `127.0.0.1:47831` (สำรองอัตโนมัติ `47831–47840`, WebSocket `/ws`)
- **Wi-Fi Remote Server Port:** `0.0.0.0:47832` (`/remote` เว็บคุมระยะไกลสำหรับมือถือทุกรุ่น + `/remote-ws`)
- **UDP LAN Auto-Discovery Port:** `47833` (รับข้อความ `PSK_DISCOVER`)
- **OSC UDP Receiver (`0.0.0.0:9000`) & `/remote-ws`:**
  - `/pskeq/bypass`, `/pskeq/mute`, `/pskeq/vocalcut`, `/pskeq/night`, `/pskeq/master/all`, `/pskeq/master/l`, `/pskeq/master/r`, `/pskeq/scene/1` ถึง `/pskeq/scene/8`
- **REST APIs (LAN endpoints ใช้ Header `X-PSK-Token` หรือ Query `?token=...`):**
  - `GET /api/diagnostics/flight-log` — ดูสถานะ Watchdog และบันทึกเหตุการณ์ล่าสุด
  - `GET /api/remote/info`, `POST /api/remote/pair`, `GET /api/remote/pair_status`
  - `GET /api/remote/state`, `POST /api/remote/action` (`set_eq`, `toggle_eq`, `panic`, `wireless_calib_submit`)
  - `GET /api/sync/export`, `POST /api/sync/import` — ซิงค์คลัง Presets & Bindings แบบไม่ทับข้อมูลเดิม
  - `POST /api/integrations/webhook` — รับ Event จากเกม (CS2 / Valorant GSI) หรือระบบภายนอก
  - `GET /api/integrations/streamdeck?action=...&preset=...` — สั่งงานจาก Elgato Stream Deck

### 6.3 ตำแหน่งไฟล์ข้อมูลสำคัญบน Windows
| ประเภทข้อมูล | ตำแหน่งโฟลเดอร์ / ไฟล์ |
|---|---|
| ไฟล์ตั้งค่า EQ สำหรับ Equalizer APO | `C:\Program Files\EqualizerAPO\config\pskeq.txt` (และ `config.txt`) |
| ฐานข้อมูลพรีเซ็ต, กฎผูกแอป/อุปกรณ์ และพอร์ต | `%LOCALAPPDATA%\PSKEQ\` (`server.port` และ KV WAL Journal) |
| Watchdog Snapshot และ Flight Log | `%APPDATA%\PSK_EQ\` (`pskeq-last-good.txt`, `watchdog.log`, `session_flight.log`) |
| ไฟล์บันทึกเสียง 32-bit Float WAV | `%USERPROFILE%\Documents\PSK_EQ_Recordings\` |

---

## บทที่ 7: การแก้ไขปัญหาที่พบบ่อย

| อาการที่พบ | สาเหตุที่เป็นไปได้ | วิธีแก้ไขทีละขั้นตอน |
|---|---|---|
| **เปิด Windows แล้ว YouTube / Spotify เสียงไม่เปลี่ยน** | Equalizer APO ยังไม่ได้ติดตั้งลงอุปกรณ์ขาออก หรือขาดสิทธิ์เขียนไฟล์ | 1. ตรวจป้ายมุมซ้ายบนให้เป็นสีเขียว **`APO Active`**<br>2. หากขึ้น **`APO Denied`** ให้คลิกขวา `PSK EQ Studio.exe` → เลือก **Run as administrator** เพียง 1 ครั้ง แล้วเปิดใช้งานปกติ<br>3. หากขึ้น **`No APO`** ให้เปิด **Equalizer APO Configurator** ติ๊กเลือกลำโพง/หูฟังที่ใช้อยู่ แล้วรีสตาร์ต Windows 1 ครั้ง<br>4. หากใช้อุปกรณ์ Windows 11 ที่มีปัญหา SFX/EFX ให้เปิดเมนู Troubleshoot ใน Equalizer APO Configurator ของอุปกรณ์นั้นแล้วสลับเป็นโหมด *SFX/EFX* |
| **Tube Saturation / 4-Band MBC / 8D ไม่มีผลกับเบราว์เซอร์** | Equalizer APO ปกติรองรับเฉพาะ IIR Filter, GraphicEQ, Delay และ Convolution | ติดตั้ง **VB-Audio Virtual Cable** ตั้งเป็นอุปกรณ์เริ่มต้นของ Windows แล้วเปิด **`SYSTEM FULL-DSP AUDIO PIPE`** ในแท็บ **`Studio I/O & Live`** |
| **ตัวเลข LUFS / แนวเพลงด้านบนกระพริบเปลี่ยนไปมาจนตาลาย** | โหมดแสดงผลสดอัปเดตต่อเนื่องขณะเปิดเพลงหลากหลาย | กดปุ่ม **`👁 นิ่ง`** บนแถบ Smart Telemetry Pill ด้านบน เพื่อสลับเป็น **`Calm Mode`** หรือเลือก Visualizer แบบ **`Calm Curve`** บน Graphic EQ Scope |
| **ติดตั้ง `PSK-EQ-v1.0.apk` บน Android ไม่ผ่าน (App not installed)** | เครื่องมีแอป PSK EQ รุ่นเดิมที่มีเลข `versionCode` สูงกว่า (เช่น v4.0) ค้างอยู่ | ลบแอป PSK EQ เวอร์ชันเดิมออกจากเครื่อง Android ก่อน แล้วจึงติดตั้ง `PSK-EQ-v1.0.apk` ใหม่ |
| **ใน Android Live Spectrum ไม่ขยับ** | ยังไม่ได้ให้สิทธิ์ Microphone สำหรับอ่าน FFT Visualizer | เข้า Settings → Apps → **PSK EQ Studio** → Permissions → อนุญาต **Microphone (`RECORD_AUDIO`)** แล้วปิด-เปิดแอปใหม่ |
| **Android กด `🖥 PC Wi-Fi` แล้วหาเครื่อง PC ไม่เจอ** | PC กับมือถืออยู่คนละวง Wi-Fi / Firewall บล็อก หรือยังไม่ได้เปิด Remote บน PC | 1. ตรวจให้ PC และมือถือเชื่อม Wi-Fi Router / Subnet เดียวกัน (ไม่ใช้ VPN หรือ Guest Isolation)<br>2. เปิด `Wi-Fi Remote (:47832)` ในแท็บ *Studio I/O & Live* บน PC<br>3. อนุญาตพอร์ต TCP `47832` และ UDP `47833` ใน Windows Defender Firewall หรือกรอก IP ของ PC ด้วยตนเอง |
| **เสียงพร่าหรือแตก (Clip) เมื่อบูสต์เบสเยอะ** | Net Boost เกิน Headroom 0 dBFS | เปิดสวิตช์ **`Auto-Preamp`** บนแถบ Graphic EQ หรือไปที่แท็บ *Health & Guide* แล้วกดปุ่ม **`แก้ไขอัตโนมัติ (Auto-Fix)`** |
