# Project Overview: Embedded Linux Audio Playback Processor

## 1. Project Goals and Motivation
To build an embedded Linux audio application using a Raspberry Pi. The system reads local WAV files and performs low-latency digital signal processing (DSP) during playback, allowing musicians to alter pitch, tempo, and loop points in real-time.



## 2. Target Build System
* **Buildroot:** Generates the custom OS image, cross-compiles applications, and packages audio subsystems.

### System Architecture Diagram
<img width="879" height="390" alt="aesd_final_img1" src="https://github.com/user-attachments/assets/07325821-aa1c-4d8b-9981-048ea3fdf6f2" />

## 3. Hardware Platform Selected
* Raspberry Pi 4B x 1
* USB to Audio adapter x 1
* External speakers or headphones x 1
* Cat 6 Ethernet x 1
* 128 evo plus Samsung A2 V30 SD card
* Host Laptop with at least 200GB space available for development with Buildroot framework 

## 4. Open Source Projects Intended for Use
* **ALSA (`alsa-lib`):** The core Linux subsystem for hardware audio playback. Reference: [ALSA Project](https://www.alsa-project.org/)
* **`libsndfile`:** C library for safely parsing and extracting raw PCM data from `.wav` files. Reference: [libsndfile GitHub](https://github.com/libsndfile/libsndfile)
* **`SoundTouch`:** C++ library for processing tempo and pitch independently in real-time. Reference: [SoundTouch Codeberg](https://codeberg.org/soundtouch/soundtouch)

## 6. Previously Discussed Course Content Covered
* **POSIX Threads & Mutexes:** Safe multi-threading to prevent audio playback stuttering.
* **Socket Programming:** Receiving remote control commands over the network.
* **Buildroot `external-tree`:** Packaging the custom software into the final image.

## 7. Content Not Yet Discussed / New Concepts
* **ALSA PCM API:** Managing hardware audio ring buffers and sample rates in user-space.
* **Real-Time Audio DSP:** Executing mathematical audio transformations under strict latency deadlines.

## 8. Integration with Other Courses
* N/A. No portions of this project are leveraged from other coursework or previous semesters.

