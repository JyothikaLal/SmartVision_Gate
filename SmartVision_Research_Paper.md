# SmartVision: A Vision-Assisted Vehicle Registration and Access-Control System with Mask-Guided Plate Validation and Multi-Modal Vehicle Verification

## Introduction
Accurate vehicle registration is a foundational requirement for security, compliance, and operational management in campuses, gated communities, industrial sites, and fleet environments. In many deployments, registration still depends on manual entry of license plate numbers and loosely verified photo uploads. This creates two recurring failure modes: (i) unintentional errors (typos, incomplete plates, low-quality images), and (ii) intentional manipulation (registering a different plate than the one present in the uploaded image).

SmartVision is designed for **restricted-area access and parking control**, where the goal is not only to store records, but to prevent unauthorized entry attempts such as:
- entering a restricted parking lot using someone else’s RFID tag/credential,
- attempting access with a copied/forged plate number,
- registering a vehicle with a correct-looking form entry but an inconsistent image.

To address this, SmartVision integrates a mobile-first registration interface with a server-side vision pipeline that **detects and validates the license plate from the uploaded vehicle image before any record is committed**. The system further extends beyond static registration by supporting a mask-centric vehicle verification engine for video streams, enabling “VALID/FRAUD” classification by comparing observed vehicles against a stored reference representation. Finally, SmartVision adds face-based operator access control to reduce misuse of the registration system itself.

In short, SmartVision is built around one central principle: **trust the image, not the typed text**, and enforce this principle at the server boundary.

## Methodology
### 1) System architecture
SmartVision consists of four cooperating components:

1. **Mobile client**
   - Captures images (vehicle image for registration and selfie for operator access control).
   - Collects vehicle/owner details.
   - Displays registration history and search.

2. **Backend service**
   - Receives uploads and form data.
   - Executes validation and decision logic.
   - Persists records and returns structured results to the client.

3. **Vision and similarity engine**
   - Vehicle body isolation (mask extraction) to suppress background noise.
   - License plate localization and text extraction.
   - Similarity-based vehicle verification for video streams using multiple complementary signals.
   - Face-based operator verification against an authorized face database.

4. **Local persistence (database + file storage)**
   - Stores vehicle records, associated images, and authorized face entries.
   - Stores a per-vehicle reference representation (mask/image) used for later verification.

This division ensures the mobile client remains lightweight while the server performs heavy inference and enforces registration integrity.

### 2) Registration and plate-validation pipeline (backend enforced)
The registration service implements a strict, server-side validation sequence:

1. **Input acquisition**
   - The client submits a vehicle image, a typed license plate, and optional owner details.

2. **Temporary persistence and decoding**
   - The server stores the uploaded image temporarily and decodes it for processing.

3. **Vehicle body isolation and mask extraction**
   - A segmentation-based detector extracts a vehicle mask.
   - The highest-confidence vehicle instance is selected.
   - The mask is resized to match the original image and applied to suppress background pixels.

4. **License plate localization within the masked vehicle region**
   - A plate localizer predicts the license plate bounding box.
   - The system retains the highest-confidence plate candidate.

5. **Text extraction with robust preprocessing**
   - The plate crop is converted to grayscale and binarized.
   - `read_license_plate()` further applies multiple preprocessing variants (resize, denoise, CLAHE contrast enhancement, Otsu/adaptive thresholding, morphology, sharpening, inversion) and runs OCR on each variant.
   - The text extractor restricts recognition to alphanumeric characters and selects the highest-confidence plausible string.

6. **Hard validation gates**
   - Gate A (Detection): If no plate text is detected, registration is rejected.
   - Gate B (Consistency): If detected plate text does not match the typed plate, registration is rejected and the user is prompted to correct the mismatch.

7. **Commit and storage**
   - Only after passing both gates, the backend inserts the record into SQLite and renames the stored image to include the final database record ID.

This methodology makes the backend the “source of truth” for plate identity and ensures that the stored `license_plate` field is consistent with the actual uploaded evidence.

### 3) Face verification for access control
SmartVision uses face verification to control access to the mobile application.

1. **Enrollment assumption**
   - Authorized identities are stored as images under `database/faces/<person_name>/...`.

2. **Verification flow**
   - The mobile app captures a front-camera selfie and sends it to the server.
   - The server detects the face, computes a facial embedding, and searches the authorized face database for the best match.

3. **Decision rule**
   - The system retrieves the best match for the detected face.
   - Authorization is granted if the best match is not “unknown” and its distance is $\le$ a configurable threshold.

This design keeps sensitive matching logic on the server and allows threshold tuning without changing the mobile application logic.

### 4) Multi-modal vehicle verification in video streams (research extension)
Beyond registration, SmartVision includes a research-oriented *Multi-Modal Vehicle Verification System (MMVS)* for validating whether a vehicle observed in a video stream corresponds to a previously registered reference.

1. **Reference representation**
   - A reference vehicle mask/image is stored per registered license plate.

2. **Per-frame verification**
   - For sampled frames (approximately one frame per second), the system:
     - segments the vehicle body (mask)
     - uses the stored reference for the detected plate
     - computes multiple similarity metrics between current observation and reference

3. **Fused similarity scoring**
   - MMVS computes:
     - **SSIM** on masks for structural similarity
     - **HSV histogram similarity** for color distribution consistency
     - **Hu-moment shape similarity** for transformation-invariant contour comparison
   - **Perceptual hashing similarity** for content-based matching
   - A weighted composite score is produced and compared to a threshold (default 0.70) to label frames as **VALID** or **FRAUD**.

This module is intentionally modular and weight-configurable to support experimentation under lighting variation, viewpoint changes, and partial occlusion.

## Novelty
SmartVision’s novelty is not simply applying vision on images, but **how the system enforces identity and integrity at the point of registration** and how it extends registration into continuous similarity-based verification.

1. **Mask-guided plate localization (background-suppressed OCR)**
   - Instead of running plate detection and OCR on the raw full image, SmartVision first isolates the vehicle body with instance segmentation and applies the mask to suppress background clutter. This reduces false positives from non-vehicle text and improves robustness when the scene contains signage, other vehicles, or complex backgrounds.

2. **Backend-enforced plate integrity (anti-mismatch registration)**
   - A key design contribution is the strict server-side validation policy:
     - “No plate detected” is a hard failure.
     - “Detected plate differs from entered plate” is a hard failure.
   - This converts registration from a best-effort data capture workflow into an integrity-checked workflow that discourages both human error and intentional fraud.

3. **Multi-preprocessing OCR selection strategy**
   - Rather than relying on a single preprocessing pipeline, SmartVision generates multiple enhanced representations of the plate crop (CLAHE, Otsu/adaptive thresholds, morphology, sharpening, inversion) and runs OCR across them, selecting the best-scoring plausible candidate. This is a practical novelty for real-world plates where lighting and contrast vary substantially.

4. **Unified system that spans: enrollment → access control → registration → verification**
   - The project integrates three often separate capabilities into a single coherent pipeline:
     - face-gated app access (operator authorization)
     - evidence-backed vehicle registration (plate validation)
     - video-based re-identification (mask-centric multi-metric verification)
   - The tight integration reduces operational gaps where unauthorized users can register records or where mismatched data can enter the database.

5. **Research-ready verification via complementary metrics and score fusion**
   - MMVS combines structural, color, shape, and perceptual hashing signals. The fusion provides a tunable and interpretable verification decision, making the system suitable for experimentation and deployment-specific calibration.

6. **Security-driven workflow for restricted parking and access**
   - The system is designed to reduce real-world bypass attempts seen in restricted areas, where a person may try to enter using someone else’s RFID credential or by presenting a copied plate number.
   - SmartVision mitigates this by forcing consistency between the uploaded evidence (vehicle image) and the claimed identity (typed plate), and by enabling similarity-based verification later from live video.

7. **Similarity-based vehicle verification (highlighted contribution)**
   - Unlike approaches that rely on a single cue, MMVS fuses **multiple complementary similarity signals**:
     - *structure* (mask-to-mask similarity),
     - *shape* (invariant contour descriptors),
     - *appearance* (color distribution consistency),
     - *content fingerprinting* (perceptual hashing).
   - Each metric captures different failure modes. For example, color distributions help detect vehicle swaps or repainting; shape descriptors help under scale/rotation changes; structural similarity is sensitive to major geometric differences; perceptual hashing provides a fast guardrail against near-duplicates.
   - The weighted fusion produces an interpretable composite score that can be thresholded for operational decisions (**VALID/FRAUD**) and tuned to local conditions (camera angle, lighting, traffic density).

## Conclusion
SmartVision delivers an end-to-end vehicle registration and verification platform that prioritizes data integrity, operational usability, and extensibility. Its core contribution is a backend-enforced registration pipeline that derives the license plate identity from the uploaded image and rejects registrations that fail detection or mismatch typed input—thereby preventing incorrect or fraudulent entries from reaching the database. The system couples this with face-based access control for operators and extends registration into video-based verification using a configurable multi-metric fusion engine.

As implemented, SmartVision provides a practical foundation for real deployments where trustworthiness of records matters as much as convenience. Future integrations can add an **AI analytics dashboard** for operational monitoring, such as entry/denial trends over time, repeated mismatch attempts and suspicious behavior summaries, occupancy and peak-hour patterns for restricted parking, and alerting/auditing for potential credential sharing or plate misuse.

These extensions can be layered on top of the same integrity-first pipeline while preserving the system’s central principle: enforce identity consistency at the server boundary.
