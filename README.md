# LUNARIS-X 🌕
### Intelligent Multi-Modal Lunar Image Correspondence & Sub-Pixel Registration Platform

**Developed for Smart India Hackathon (SIH 2026)**

**Organization:** Indian Space Research Organisation (ISRO)  
**Problem Statement ID:** SIH26166  
**Theme:** Space Technology  
**Category:** Software

## 🚀 Overview

LUNARIS-X is an intelligent, full-stack lunar image registration platform designed to identify and align corresponding features across Chandrayaan-2 optical images captured by different sensors, including OHRC, TMC-2, and IIRS.

The platform addresses key challenges in lunar image analysis, such as varying illumination conditions, different viewing angles, significant scale variations, and multi-modal image characteristics.

It aims to achieve accurate image correspondence and sub-pixel geometric alignment through advanced computer vision techniques and scientific validation.

## 🎯 Key Features

- **Multi-Modal Image Registration:** Aligns lunar images captured by different optical sensors.
- **Illumination-Invariant Matching:** Handles variations in sunlight and crater shadow patterns.
- **Scale-Invariant Feature Matching:** Supports images with significant resolution differences.
- **Automatic Overlap Detection:** Identifies geographically overlapping lunar observations.
- **Advanced Feature Detection:** Implements SIFT, RIFT, and the proposed AMSR method.
- **Geometric Verification:** Uses MAGSAC++ and RANSAC for reliable correspondence validation.
- **Sub-Pixel Refinement:** Improves image alignment accuracy.
- **Spatial Distribution Analysis:** Evaluates the uniform distribution of matched points.
- **Interactive Visualization:** Provides image comparison and registration results.

## 🛠️ Technology Stack

- **Frontend:** React.js, TypeScript, Vite, CSS
- **Backend:** Python, FastAPI, Java, Spring Boot
- **Computer Vision:** OpenCV, SIFT, RIFT, MAGSAC++
- **Testing:** Pytest, JUnit / Maven, React Testing

## 🛰️ Supported Chandrayaan-2 Sensors

- OHRC – Orbiter High Resolution Camera
- TMC-2 – Terrain Mapping Camera-2
- IIRS – Imaging Infra-Red Spectrometer

## ⚙️ System Architecture

LUNARIS-X follows a distributed architecture consisting of:

1. React-based interactive frontend.
2. Java Spring Boot backend for application services.
3. Python FastAPI engine for image processing and registration.
4. Local lunar image catalog and processing pipeline.

## 📊 Evaluation Metrics

- Root Mean Square Error (RMSE)
- Inlier Match Count
- Inlier Ratio
- Reprojection Residuals
- Spatial Distribution Quality

## 🌍 Real-World Impact

LUNARIS-X supports lunar surface image analysis by improving the alignment and correspondence of observations from different Chandrayaan-2 imaging instruments. It can contribute to more accurate lunar mapping, comparative surface analysis, and space research.

## 🏆 Hackathon

**Smart India Hackathon 2026**

Developed as a solution to ISRO's problem statement SIH26166 under the Space Technology theme.

---

**LUNARIS-X – Advancing Lunar Exploration Through Intelligent Image Registration.**
