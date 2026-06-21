 Automatic Number Plate Recognition (ANPR) for Smart Societies

This repository contains a high-performance, lightweight Computer Vision solution designed to automate vehicle entry and security management in smart residential ecosystems and modern community complexes.

 🚀 Overview
The system processes incoming vehicle images, optimizes the visual data through advanced filtering, detects structural contours to isolate the vehicle license plate, and prepares the region of interest for Optical Character Recognition (OCR). This directly aligns with automated boom-barrier operations and digital visitor tracking systems.

 🛠️ Tech Stack & Architecture
- **Language:** Python 3.x
- **Core Engine:** OpenCV (Open Source Computer Vision Library)
- **Image Processing Algorithms:**
  - Grayscale Conversion
  - Bilateral Filtering (Noise reduction while preserving sharp structural edges)
  - Canny Edge Detection (Isolating high-contrast boundaries)
  - Contour Analysis & Polygonal Approximation (Identifying the 4-corner coordinate matrix of the license plate)

 ✨ Core Features
- **Adaptive Image Resizing:** Processes variable input resolutions smoothly.
- **Robust Localization:** High accuracy in capturing rectangular plates under fluctuating ambient light.
- **Production Ready Layout:** Clean, modular structure easily integrated with database logging or cloud webhooks.
