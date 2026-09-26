# Minor_proj
# 👁️ VisionAid — Giving AI a Voice

What if a camera could see the world—and speak it aloud?

**VisionAid** is an AI-powered assistive device designed to help visually impaired users understand their surroundings through **real-time audio feedback**. Built around a **Raspberry Pi 5**, the system combines computer vision, OCR, AI-based scene understanding, and text-to-speech into one compact platform. 

## 🚀 What Can VisionAid Do?

VisionAid provides three intelligent modes:

* 🔍 **Object Detection** — Uses **YOLOv8n** to identify objects in real time.
* 🌍 **Scene Description** — Uses **LLaVA + Groq API** to describe the surrounding environment.
* 📖 **Text Reading** — Uses **Tesseract OCR** to extract text and **Piper TTS** to read it aloud. 

### ⚡ How It Works

```text
📷 Camera
    ↓
🧠 Raspberry Pi 5
    ↓
┌─────────────────────────┐
│ Scene │ Objects │ Text  │
└─────────────────────────┘
    ↓
🔊 AI-generated Audio
```

The system captures visual information, processes it using the selected AI pipeline, and converts the result into spoken feedback. 

## 🛠️ Tech Stack

| Component           | Technology       |
| ------------------- | ---------------- |
| Hardware            | Raspberry Pi 5   |
| Object Detection    | YOLOv8n          |
| Scene Understanding | LLaVA + Groq API |
| OCR                 | Tesseract        |
| Text-to-Speech      | Piper TTS        |
| Computer Vision     | OpenCV           |
| Programming         | Python           |
| OS                  | Raspberry Pi OS  |

## 📊 Prototype Results

* **15–17 FPS** object detection
* **80–85%** object detection accuracy
* **90%** scene-description accuracy
* **75%** OCR accuracy
* Core object detection and text reading support **offline operation**.  

## 🧩 Challenges We Tackled

Building AI on edge hardware wasn't plug-and-play. We addressed:

* 🌡️ Raspberry Pi overheating
* ⚡ Limited processing power
* 🐢 Slow inference and speech response
* 🌐 Internet dependency for scene description
* 💾 Limited storage and power constraints

Active cooling, **YOLOv8 Nano, INT8 quantization, multithreading, reduced resolution, and Piper TTS** helped improve system performance. 

## 🔮 What's Next?

The roadmap includes a **wearable form factor**, offline scene understanding, voice commands, haptic feedback, navigation assistance, hazard detection, currency recognition, and improved battery life. 

---

### 💡 The Idea in One Line

**VisionAid turns vision into sound—using AI to make everyday environments more understandable and accessible.**

**Built with:** `Python` • `YOLOv8` • `LLaVA` • `Groq` • `Tesseract` • `Piper TTS` • `OpenCV` • `Raspberry Pi 5`
