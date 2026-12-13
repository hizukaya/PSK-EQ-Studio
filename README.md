# PSK EQ Studio v3.0 — System-Wide Audio DSP & Studio Console

**PSK EQ Studio v3.0** เป็นซอฟต์แวร์ปรับแต่งและประมวลผลเสียงระดับสตูดิโอแบบ **System-Wide Audio DSP** สำหรับ **Windows** (`PSK EQ Studio.exe`) และ **Android** (`PSK-EQ-v3.0.apk`) พัฒนาบนแกน DSP กลางภาษา Rust (`crates/psk-dsp`) ร่วมกับส่วนควบคุม Studio 9 หน้าจอ + Easy Mode

## คุณสมบัติเด่นในรุ่น v3.0.0
- **Shared Pure-Rust DSP Engine (`crates/psk-dsp`):** รวมโครงสร้าง Biquad `f64`, BW/LR Crossover (`12–48 dB/Oct`), 2x Oversampled Tube/Tape Saturation, Harmonic Exciter, Bass Enhancer, 4-Band Multi-Band Compressor, Dynamic EQ, Look-Ahead Limiter (`-0.1 dBFS`), Goertzel 1/3-Octave Room Calibration Solver, LTAS EQ Matcher, NIOSH Safe Hearing Dose Tracker และ C-ABI/JNI FFI
- **9 Studio Workspaces + Easy Mode (`frontend/`):** Graphic EQ 5/10/15/30/60 แบนด์ (ราง Bi-Polar Console พร้อมสเปกตรัม `.mglow` และลากวาดโค้งบน Master Scope), 10-Band Interactive Parametric + คลัง AutoEQ ~69 รุ่นในตัว, 2-Way Crossover Visualizer (`#xoCv`), Spatial/HRTF/8D, 4-Stem Separator + WASAPI Multi-Bus Mixer, 32-bit Float WAV Recorder, OBS/MIDI/OSC และ Health Inspector
- **Active Audio-Session & Hardware Auto-Switch:** จับแอปที่ปล่อยเสียงออกจริงบน WASAPI (`bus_mixer.rs` + `audio_intel.rs`) สลับพรีเซ็ตอัตโนมัติพร้อมผูกอุปกรณ์เสียงแยกตาม DAC/หูฟังทั้ง Windows และ Android (`AudioDeviceCallback`)
- **System Full-DSP Audio Pipe (`dsp_pipe.rs`):** ส่งเสียงทั้งเครื่องผ่าน Virtual Cable เข้า Rust `PskDspEngine` โดยอัปเดตสถานะ APO ไม่ให้ซ้อนกัน
- **LAN Zero-Cloud Sync (`:47832`) & Android Quick Tile (`EqTileService`):** จับคู่ Token ซิงค์คลังพรีเซ็ต/Auto-Switch ข้าม Windows ↔ Android ในวง Wi-Fi เดียวกัน พร้อมปุ่ม Quick Settings Tile บน Android 12–14 และ Notification Bypass ที่ซิงค์กับแอปจริง

## โครงสร้างโปรเจกต์
```text
PSK_EQ/
├── Cargo.toml                     # Workspace root (psk-eq v3.0.0 + crates/psk-dsp)
├── build.rs                       # Windows application icon & version metadata
├── crates/psk-dsp/                # Pure-Rust DSP Core + Calibration + Hearing Guard + JNI FFI
├── src/                           # Windows Native Backend (tao + wry WebView2 + axum + WASAPI + APO)
├── frontend/                      # Shared HTML5/CSS3/Vanilla JS Studio UI + AutoEQ DB + AudioWorklet
├── android/                       # Kotlin/Gradle Project (DynamicsProcessing + Foreground + Quick Tile)
├── installer/                     # Inno Setup (PSK_EQ_Setup.iss) & Portable Packager (.ps1)
├── dist/                          # Generated v3.0 Setup Installer & Portable Release ZIP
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
# Portable ZIP -> dist\PSK_EQ_Studio_v3.0_Release.zip
.\installer\Create_Portable_Release.ps1

# Setup Installer -> dist\PSK_EQ_Setup_v3.0.exe (ใช้ Inno Setup 6 ISCC.exe)
ISCC.exe installer\PSK_EQ_Setup.iss
```

### 3. ซิงค์ UI และ Build ฝั่ง Android (Gradle 8.7 + JDK 17)
```powershell
Copy-Item frontend\* android\app\src\main\assets\ -Force
cd android
gradle assembleRelease --no-daemon
# Output: android\app\build\outputs\apk\release\app-release.apk -> PSK-EQ-v3.0.apk
```
