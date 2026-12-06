# AI Hull Inspection

**Edge AI prototype for autonomous spacecraft hull damage detection**

Orbital debris is one of the fastest-growing threats to active satellites and space infrastructure. Existing inspection methods rely on ground-based imaging, scheduled EVAs, or manual review — none of which scale to the volume of debris events projected over the next decade.

This project explores whether edge AI inference on low-power NPU hardware can form the foundation of an autonomous, on-board hull inspection system — detecting damage, generating alerts, and flagging areas for closer inspection by a robotic arm or secondary imaging system.

---

## 🎯 Concept

A spacecraft-mounted vision pipeline that:
- Continuously monitors hull surfaces using onboard camera feeds
- Runs real-time object detection to identify impact craters, surface anomalies, or structural damage
- Generates alerts and annotated outputs without requiring ground uplink latency
- Flags damage regions for robotic arm or secondary sensor follow-up

The core design constraint is **edge-first inference** — processing must happen onboard, at low power, without relying on ground station communication for detection decisions.

---

## ⚙️ Current Implementation

Built and validated on **Raspberry Pi 5 (8GB) with Hailo-8L AI HAT** as a terrestrial analog for a resource-constrained embedded compute environment.

| Component | Detail |
|---|---|
| Hardware | Raspberry Pi 5 + Hailo-8L NPU (26 TOPS) |
| Model | YOLOv8s compiled to `.hef` for Hailo runtime |
| Firmware | Hailo SDK v4.20.0, validated via `hailortcli` |
| Language | Python 3.11 |
| Pipeline | CLI-based inference engine with bounding box postprocessing |

---

## 📁 Project Structure

```
ai_hull_inspection/
├── data/
│   ├── test_images/         # Input images for testing
│   ├── outputs/             # Annotated inference results
│   └── stitched/            # Composite/stitched image outputs
├── hull_inspection_ai/
│   ├── camera/              # Image capture interface
│   ├── cli.py               # CLI entry point
│   ├── config.py            # Paths and runtime parameters
│   ├── domains/             # Domain-specific detection logic
│   ├── models/              # .hef model loading and configuration
│   ├── postprocess/         # Bounding box parsing and filtering
│   ├── stitching/           # Multi-image stitching logic
│   ├── utils/               # Logging and utility helpers
│   └── visual/              # Core inference engine
├── devlog.md                # Development log
├── notebooks/               # Analysis and design notes
└── requirements.txt
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/justbuild-ai/ai_hull_inspection.git
cd ai_hull_inspection
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python hull_inspection_ai/cli.py --image data/test_images/sample1.jpg
```

The sample image is a NASA photograph of damaged Space Shuttle thermal protection tiles (public domain, courtesy of NASA).

---

## 🔬 Development Status

This is an active proof-of-concept. Current validated state:

- ✅ Hailo-8L hardware confirmed functional (`hailortcli fw-control identify`, firmware 4.20.0)
- ✅ YOLOv8s `.hef` model loading validated
- ✅ CLI inference pipeline operational with bounding box output
- ✅ Image stitching module scaffolded
- ⚠️ Python `hailort` bindings unavailable in SDK 4.20 — inference currently uses mocked Hef interface pending upstream resolution from Hailo
- 🔲 Bounding box calibration and postprocessing refinement in progress
- 🔲 Alert/notification layer (next milestone)
- 🔲 Robotic arm interface (concept stage)

See `devlog.md` for full technical progress notes.

---

## 🌐 Market Context

The on-orbit servicing, assembly, and manufacturing (OSAM) market is projected to exceed $4B by 2030. Autonomous inspection capability is a critical gap — this project explores one possible edge AI approach to filling it.

---

## 🛠️ Built With

- [Hailo-8L AI HAT](https://hailo.ai) — edge NPU inference
- [YOLOv8](https://github.com/ultralytics/ultralytics) — object detection backbone
- Python 3.11 / Raspberry Pi 5

---

*Developed as a personal R&D exploration into edge AI applications for space infrastructure.*
