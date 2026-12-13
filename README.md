# PSK EQ Studio v3.0 — System-Wide Audio DSP & Studio Console

**PSK EQ Studio v3.0** เป็นซอฟต์แวร์ปรับแต่งและประมวลผลเสียงระดับสตูดิโอแบบ **System-Wide Audio DSP** สำหรับ **Windows** (`PSK EQ Studio.exe`) และ **Android** (`PSK-EQ-v3.0.apk`) พัฒนาบนแกน DSP กลางภาษา Rust (`crates/psk-dsp`) ร่วมกับส่วนควบคุม Studio 9 หน้าจอ + Easy Mode

## คุณสมบัติเด่นในรุ่น v3.0.0
- **Shared Pure-Rust DSP Engine (`crates/psk-dsp`):** รวมโครงสร้าง Biquad `f64`, BW/LR Crossover (`12–48 dB/Oct`), 2x Oversampled Tube/Tape Saturation, Harmonic Exciter, Bass Enhancer, 4-Band Multi-Band Compressor, Dynamic EQ, Look-Ahead Limiter (`-0.1 dBFS`), Goertzel 1/3-Octave Room Calibration Solver, LTAS EQ Matcher, NIOSH Safe Hearing Dose Tracker และ C-ABI/JNI FFI
- **9 Studio Workspaces + Easy Mode (`frontend/`):** Graphic EQ 5/10/15/30/60 แบนด์ (ราง Bi-Polar Console พร้อมสเปกตรัม `.mglow` และลากวาดโค้งบน Master Scope), 10-Band Interactive Parametric + คลัง AutoEQ ~69 รุ่นในตัว, 2-Way Crossover Visualizer (`#xoCv`), Spatial/HRTF/8D, 4-Stem Separator + WASAPI Multi-Bus Mixer, 32-bit Float WAV Recorder, OBS/MIDI/OSC และ Health Inspector
- **Active Audio-Session & Hardware Auto-Switch:** จับแอปที่ปล่อยเสียงออกจริงบน WASAPI (`bus_mixer.rs` + `audio_intel.rs`) สลับพรีเซ็ตอัตโนมัติพร้อมผูกอุปกรณ์เสียงแยกตาม DAC/หูฟังทั้ง Windows และ Android (`AudioDeviceCallback`)
- **System Full-DSP Audio Pipe (`dsp_pipe.rs`):** ส่งเสียงทั้งเครื่องผ่าน Virtual Cable เข้า Rust `PskDspEngine` โดยอัปเดตสถานะ APO ไม่ให้ซ้อนกัน
- **LAN Zero-Cloud Sync (`:47832`) & Android Quick Tile (`EqTileService`):** จับคู่ Token ซิงค์คลังพรีเซ็ต/Auto-Switch ข้าม Windows ↔ Android ในวง Wi-Fi เดียวกัน พร้อมปุ่ม Quick Settings Tile บน Android 12–14 และ Notification Bypass ที่ซิงค์กับแอปจริง


