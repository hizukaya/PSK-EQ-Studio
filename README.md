# PSK EQ Studio v1.0 — System-Wide Audio DSP & Wireless Studio Console

**PSK EQ Studio v1.0** เป็นซอฟต์แวร์ปรับแต่งและประมวลผลเสียงระดับสตูดิโอแบบ **System-Wide Audio DSP** สำหรับ **Windows** (`PSK EQ Studio.exe`) และ **Android** (`PSK-EQ-v1.0.apk`) พัฒนาบนแกน DSP กลางภาษา Rust (`crates/psk-dsp`) ร่วมกับ **Rust WASM SIMD AudioWorklet (`psk_dsp.wasm`)**, Lock-Free SPSC Pipe, Binary Wire Frame, **Calm Header Telemetry**, **Equalizer Visualizer 5–6 รูปแบบ (Bars/Neon Wave/Mirror Pulse/Plasma Orbs/Calm Curve/Spectrogram Waterfall)** และ **24 ธีมสำเร็จรูป (รวม Daylight Studio Light Mode)**

## คุณสมบัติเด่นในรุ่น v1.0.0
- **Shared Pure-Rust DSP + WebAssembly Engine (`crates/psk-dsp`):** Biquad `f64`, BW/LR/Bessel Crossover (`6–48 dB/Oct`), 2x Oversampled Tube/Tape Saturation, Harmonic Exciter, Bass Enhancer, **Broadcast Ad-Guard Leveler AGC**, 4-Band Multi-Band Compressor, Dynamic EQ, Look-Ahead Limiter (`-0.1 dBFS`), Goertzel 1/3-Octave Room Calibration Solver, **L/R Acoustic Delay Alignment**, **Cross-Headphone Sound Cloning**, LTAS EQ Matcher, NIOSH Safe Hearing Dose Tracker และ C-ABI/JNI FFI (`v100`) / WASM (`psk_dsp.wasm`)
- **Wi-Fi PC Remote Control & Wireless Room Calibration (`:47832` / UDP `:47833`):** แอป Android ค้นหา PC ในวง Wi-Fi เดียวกันอัตโนมัติ, ยืนยัน Pair 1 คลิก, ควบคุม EQ/Presets/AI/Volume ของ PC สด ๆ และใช้ไมค์มือถือวัดเสียงห้องพร้อมตั้งระยะหน่วง L/R (`ms`) ให้ลำโพง PC แบบไร้สาย
- **Auto-App & Now Playing Track Memory (`SMTC / Window + Android MediaTrackListener`):** จับแอปและชื่อเพลงที่กำลังเล่นอยู่ทั้ง Windows และ Android พร้อมปุ่ม `🎵 ผูกเพลง` จำค่า EQ แยกรายเพลงอัตโนมัติ
- **Studio Productivity Tools:** จำลองเสียงหูฟังรุ่นอื่น (**Cross-Headphone Cloning**), สร้างการ์ดพรีเซ็ต PNG พร้อม **QR Code** สแกนได้จริง, โหมดทดสอบปิดตา **Blind ABX Ear-Test (LUFS-Matched)**, **Stream Safe Split**, Android **Hi-Res 32-bit Float / USB-DAC Player (`HiResEngine`)**, AI Mic De-Echo และ **Game Telemetry / Stream Deck Webhook** (`/api/integrations/webhook`, `/api/integrations/streamdeck`)
- **24 Themes + 9 Workspaces + Easy Mode (`frontend/`):** ธีมสี 4 หมวด (Studio Reference, Analog Hardware, Cyber Neon, Nature & Light)

## โครงสร้างโปรเจกต์
```text
PSK_EQ/
├── Cargo.toml                     # Workspace root (psk-eq v1.0.0 + crates/psk-dsp)
├── build.rs                       # Windows application icon & version metadata
├── crates/psk-dsp/                # Pure-Rust DSP Core + Calibration + Hearing Guard + C-ABI/JNI FFI
├── src/                           # Windows Native Backend (tao + wry WebView2 + axum + WASAPI + APO)
├── frontend/                      # Shared HTML5/CSS3/Vanilla JS Studio UI (24 Themes + QR Card + ABX + Clone)
├── android/                       # Kotlin/Gradle Project (DynamicsProcessing + HiResEngine 32f + MediaTrackListener)
├── installer/                     # Inno Setup (PSK_EQ_Setup.iss) & Portable Packager (.ps1)
├── dist/                          # Generated v1.0 Setup Installer & Portable Release ZIP
├── PSK_EQ_User_Manual.md          # คู่มือการใช้งานฉบับสมบูรณ์ (Markdown)
└── PSK_EQ_User_Manual.html        # คู่มือการใช้งานแบบเว็บพร้อมค้นหา (Offline HTML)
```

## การทดสอบและ Build
### 1. ทดสอบและ Build ฝั่ง Windows (Rust)
```powershell
cargo test --workspace
cargo build --release
Copy-Item target\release\psk_eq.exe "PSK EQ Studio.exe" -Force
```

### 2. สร้างตัวติดตั้ง Portable ZIP และ Setup EXE
```powershell
# Portable ZIP -> dist\PSK_EQ_Studio_v1.0_Release.zip
.\installer\Create_Portable_Release.ps1

# Setup Installer -> dist\PSK_EQ_Setup_v1.0.exe (ใช้ Inno Setup 6 ISCC.exe)
ISCC.exe installer\PSK_EQ_Setup.iss
```

### 3. ซิงค์ UI และ Build ฝั่ง Android (Gradle 8.7 + JDK 17)
```powershell
Copy-Item frontend\* android\app\src\main\assets\ -Force
cd android
gradle assembleRelease --no-daemon
# Output: android\app\build\outputs\apk\release\app-release.apk -> PSK-EQ-v1.0.apk
```
