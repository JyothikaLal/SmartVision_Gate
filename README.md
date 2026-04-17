# SmartVision - End-to-End Vehicle Registration + Video Entry Decision System

**Linux Systems**

## Table of Contents

- [Project Overview (End-to-End)](#project-overview-end-to-end)
- [Complete Workflow (Registration to Entry Decision)](#complete-workflow-registration-to-entry-decision)
- [System Requirements](#system-requirements)
- [Installation Guide](#installation-guide)
- [Backend Setup](#backend-setup)
- [Testing License Plate Detection](#testing-license-plate-detection-mainpy)
- [Video-Based Entry Decision Dashboard](#video-based-entry-decision-dashboard)
- [Backend Registration Validation](#backend-registration-validation-new-features)
- [Mobile App Build](#mobile-app-build)
- [APK Installation Methods](#apk-installation-methods)
- [How to Use](#how-to-use)
- [Face Verification (Access Control)](#face-verification-access-control)
- [Registration Flow](#registration-flow)
- [Database Management](#database-management)

---

## Project Overview (End-to-End)

SmartVision is a **complete local vehicle access system** with two connected parts:

1. **Registration pipeline** (mobile + backend)
  - User registers vehicle details and image.
  - Backend validates plate from image, prevents duplicates, and stores record.
  - System creates/stores reference assets used during verification.

2. **Video-based entry decision pipeline** (analyzer + dashboard)
  - System reads incoming vehicle video.
  - Detects vehicle + plate, checks registration, and compares against registered reference.
  - Produces a final decision (**VALID / NOT VALID**) and user-friendly reason.

Everything runs on your local machine/network: no cloud dependency required.

---

## Complete Workflow (Registration to Entry Decision)

### A) Registration Phase

1. User opens mobile app and passes face verification.
2. User enters vehicle details and uploads/captures vehicle image.
3. Backend (`app/app.py`) validates:
  - plate detected from image,
  - entered plate matches detected plate,
  - duplicate plate prevention.
4. Backend stores vehicle in SQLite (`database/vehicles.db`).
5. Backend stores original image in `vehicle_images/`.
6. Reference mask image is saved in `database/vehicle_mask/` (plate-based filename).

### B) Entry Verification Phase (Video)

1. Run analyzer (`src/main.py`) or dashboard runner (`run_main_with_dashboard.py`).
2. System detects vehicle body and reads license plate from video frames.
3. Registration check is done against `vehicles.db`.
4. If registered and reference mask exists, MMVS verifies with:
  - Structural similarity (SSIM)
  - Color similarity
  - Shape similarity
  - Perceptual appearance hash
5. Final output is generated:
  - Decision: `VALID` or `NOT VALID`
  - Registration status: `REGISTERED` / `NOT REGISTERED`
  - Human-friendly reason for invalid cases.

---

## System Requirements

### Computer (Backend Server)
- **OS:** Linux (Ubuntu/Debian/Fedora/etc.)
- **Python:** 3.8 or higher
- **Storage:** 500MB free space

### Android Phone (Mobile App)
- **OS:** Android 5.0 (Lollipop) or higher
- **Storage:** 100MB free space
- **Permissions:** Camera, Storage

### Network
- **Same WiFi network** for phone and computer

---

## Installation Guide

### Step 1: Install System Dependencies

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Python and pip
sudo apt install python3 python3-pip python3-venv -y

# Install SQLite command-line tool (OPTIONAL - only needed for manual database queries)
sudo apt install sqlite3 -y
```

**Note:** The `sqlite3` Python module is already included with Python (no pip install needed). The system `sqlite3` tool above is optional and only used if you want to manually query the database from terminal.

### Step 2: Install Flutter

```bash
# Install Flutter via snap
sudo snap install flutter --classic

# Verify installation
flutter doctor
```

**Note:** Flutter installation may take 5-10 minutes depending on your internet speed.

### Step 3: Setup Project

```bash
# Navigate to project directory
cd /home/hitech/Downloads/SmartVision

# Make setup script executable
chmod +x ./setup_and_run.sh
```

---

## Backend Setup

You have **2 options** to run the backend server:

### Option 1: Using Setup Script (Recommended)

```bash
# This will:
# - Create Python virtual environment
# - Install all dependencies
# - Create database directory
# - Create image storage directory
# - Start Flask server

./setup_and_run.sh
```

**Backend will start at:** `http://0.0.0.0:5000`

### Option 2: Manual Setup

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create directories
mkdir -p database vehicle_images

# Run backend manually
python3 app/app.py
```

**Backend will start at:** `http://localhost:5000`

**IMPORTANT:** Keep the terminal window open while using the mobile app.

---

## Video-Based Entry Decision Dashboard

Use this mode to see live video + final access decision in one UI.

### Run dashboard + analyzer together

```bash
cd /home/SmartVision
python3 run_main_with_dashboard.py
```

Open: `http://127.0.0.1:7860`

### What it shows

- Live vehicle video stream
- Final decision (`VALID` / `NOT VALID`)
- License plate
- Registration status
- Owner details (if registered)
- Reason (shown for invalid decisions)

### Input/Reference data used

- Registration DB: `database/vehicles.db`
- Reference masks: `database/vehicle_mask/<PLATE>.jpg`
- Analyzer logic: `src/main.py`

### Typical reasons for NOT VALID

- Vehicle not registered
- Vehicle structure mismatch
- Vehicle colour mismatch
- Overall appearance mismatch
- Missing reference mask for registered plate

---

## Testing License Plate Detection (main.py)

Before deploying to the mobile app, you can test the license plate detection using the standalone script.

### Running main.py

Run from the **project root directory** only:

```bash
cd /home/hitech/Downloads/SmartVision
python3 -m src.main
```

**This will:**
1. Load vehicle detection model (YOLO)
2. Load license plate detection model
3. Process test image at `data/test.jpg`
4. Extract and display detected license plate text
5. Show confidence score

**Example output:**
```
License Plate: MH20EE7602, Confidence: 0.95
```

**Important:** Do NOT run from `src` directory - always run from project root using `-m src.main`

---

## Backend Registration Validation (New Features)

The backend has been enhanced with automatic license plate detection and validation during vehicle registration.

### What Changed in `/api/register` Endpoint

#### Previous Behavior
- Accepted license plate from user input only
- No verification against actual image
- Could register incorrect plates

#### New Behavior (Current)
The backend now performs **3-step validation**:

**Step 1: Image Analysis**
- Detects vehicle body in uploaded image
- Extracts license plate region from vehicle
- Uses OCR (easyocr) to read plate text

**Step 2: Plate Detection Check**
- If no plate detected in image → Returns error
- Error code: `NO_PLATE_DETECTED`
- User message: "Please upload a clearer image with visible license plate"

**Step 3: Plate Matching Check**
- Compares detected plate with user-entered plate
- If they don't match → Returns error
- Error code: `PLATE_MISMATCH`
- Shows both entered and detected values
- User message: "License plate mismatch! You entered 'MH20EE7602' but detected 'MH20EE7603' in image"

### API Response Examples

**Success Response (All Validations Passed)**
```json
{
  "success": true,
  "message": "Vehicle registered successfully!",
  "id": 1,
  "license_plate": "MH20EE7602",
  "detected_confidence": 0.95,
  "image_filename": "mh20ee7602_owner_20260102_120530_1.jpg"
}
```

**Error: No Plate Detected**
```json
{
  "success": false,
  "message": "License plate not detected in image. Please upload a clearer image with visible license plate.",
  "error_code": "NO_PLATE_DETECTED"
}
```

**Error: Plate Mismatch**
```json
{
  "success": false,
  "message": "License plate mismatch! You entered 'MH20EE7602' but detected 'MH20EE7603' in the image. Please verify and try again.",
  "entered_plate": "MH20EE7602",
  "detected_plate": "MH20EE7603",
  "detected_confidence": 0.87,
  "error_code": "PLATE_MISMATCH"
}
```

### Mobile App Integration

The mobile app should handle these error codes:

| Error Code | User Action |
|-----------|------------|
| `NO_PLATE_DETECTED` | Retake photo - ensure license plate is clearly visible |
| `PLATE_MISMATCH` | Verify plate number entered matches the vehicle's actual plate |

### Technical Implementation

**New Function: `detect_plate_from_image(image)`**

Located in `app/app.py`, this function:
1. Takes vehicle image as input
2. Runs vehicle detection (YOLO)
3. Extracts vehicle mask/body region
4. Applies mask to get clean vehicle image
5. Detects license plate region
6. Runs OCR to extract plate text
7. Returns (plate_text, confidence_score)

**Models Used:**
- Vehicle Detection: `models/yolo11m-seg.pt` (YOLOv11 Medium Segmentation)
- License Plate Detection: `models/license_plate_detector.pt`
- OCR Engine: `easyocr` (Easy OCR with English)


## Finding Your Computer's IP Address

You need your computer's IP address to connect the mobile app to the backend.

### Method 1: Using ifconfig

```bash
ifconfig
```

Look for `inet` address under `wlo1` or `eth0` (usually looks like `192.168.x.x`)

**Example output:**
```
wlo1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.105  netmask 255.255.255.0  broadcast 192.168.1.255
```

Your IP address is `192.168.1.105` in this example.

### Method 2: Using hostname

```bash
hostname -I
```

Output example: `192.168.1.105`

### Method 3: Using ip command

```bash
ip addr show | grep "inet " | grep -v 127.0.0.1
```

**Write down this IP address - you will need it for the mobile app configuration.**

---

## Mobile App Build

### Step 1: Update API URL

Before building, you **MUST** update the backend URL in the mobile app.

```bash
# Open the API service file
nano mobile_app/lib/services/api_service.dart
```

**Find line 11 and replace with your computer's IP:**

```dart
// BEFORE
static const String baseUrl = 'http://localhost:5000';

// AFTER (replace BASE_URL with YOUR IP)
static const String baseUrl = 'BASE_URL:5000';
```

**Save:** Press `Ctrl+O`, then `Enter`, then `Ctrl+X`

### Step 2: Get Flutter Dependencies

```bash
cd mobile_app
flutter pub get
```

### Step 3: Build APK

```bash
# Build release APK (takes 2-5 minutes)
flutter build apk --release
```

**Output location:**
```
mobile_app/build/app/outputs/flutter-apk/app-release.apk
```

**File size:** Approximately 50MB

---

## APK Installation Methods

### Method 1: Direct USB Installation

```bash
# Connect phone via USB
# Enable USB debugging on phone
# Then run:
cd mobile_app
flutter install
```

### Method 2: Copy APK Manually

```bash
# Copy APK to Downloads folder
cp mobile_app/build/app/outputs/flutter-apk/app-release.apk ~/Downloads/

# Then:
# 1. Connect phone via USB
# 2. Open phone storage on computer
# 3. Copy app-release.apk to phone's Download folder
# 4. On phone: Open Files app > Downloads > Tap app-release.apk
# 5. Allow "Install from unknown sources" if prompted
# 6. Install the app
```

### Method 3: Send via WhatsApp

```bash
# WhatsApp cannot send APK files directly, so rename it:

# 1. Rename APK to ZIP
cp mobile_app/build/app/outputs/flutter-apk/app-release.apk ~/Downloads/SmartVision.zip

# 2. Send SmartVision.zip via WhatsApp Web
#    - Open WhatsApp Web on computer
#    - Send file to yourself or another contact
#    
# 3. On phone:
#    - Download SmartVision.zip from WhatsApp
#    - Rename SmartVision.zip back to SmartVision.apk
#    - Install the APK
```

**Alternative: Use Google Drive or Dropbox to share the APK file**

### Method 4: Local Web Server

```bash
# Serve APK over local network
cd mobile_app/build/app/outputs/flutter-apk
python3 -m http.server 8080

# On phone browser, visit:
# http://YOUR_COMPUTER_IP:8080/app-release.apk
# Download and install
```

---

## How to Use

### Step 1: Start Backend Server

**On your computer:**

```bash
cd /home/hitech/Downloads/SmartVision
./setup_and_run.sh
```

**Expected output:**
```
======================================================================
SmartVision - Vehicle Registration Backend
======================================================================
Database: database/vehicles.db
Image Storage: vehicle_images/
======================================================================
Ready to register vehicles!
======================================================================
 * Running on http://0.0.0.0:5000
```

**Keep this terminal window open while using the mobile app.**

### Step 2: Open Mobile App

1. Open SmartVision app on your Android phone
2. Grant permissions when asked (Camera, Storage)
3. Ensure both devices are on the same WiFi network

### Step 3: Face Verification (Login)

1. On app launch, you will see **Face Verification**
2. Tap **Scan Face** and capture a clear selfie (front camera)
3. If your face matches the authorized face database, you will enter the app
4. If not authorized, you will see: "You can't access the app. Please contact the administration team."

### Step 4: Register a Vehicle

1. Tap "Register Vehicle" tab
2. Fill in the details:
   - **License Plate** (Required) - Example: `MH20EE7602`
   - **Owner Name** (Optional) - Example: `Megha`
   - **Owner Phone** (Optional) - Example: `7856786789`
   - **Owner Email** (Optional) - Example: `megha234@gmail.com`
   - **Owner Address** (Optional) - Example: `Adore Home, Flat 506`
3. Tap "Pick Image" and take a photo or select from gallery
4. Tap "Register Vehicle"
5. Wait for success confirmation

### Step 5: View Registered Vehicles

1. Tap "Records" tab
2. View all registered vehicles
3. Tap on any vehicle to view full details

---

## Registration Flow

The following diagram illustrates the complete vehicle registration workflow:

```mermaid
sequenceDiagram
    participant User
    participant MobileApp as Mobile App<br/>(Flutter)
    participant Network as WiFi Network
    participant Backend as Backend API<br/>(Flask Server)
    participant Database as SQLite Database
    participant FileSystem as File System<br/>(vehicle_images/)

    User->>MobileApp: Enter vehicle details
    Note over MobileApp: License Plate: MH20EE7602<br/>Owner: Megha<br/>Phone: 7856786789<br/>Email: megha234@gmail.com<br/>Address: Adore Home, Flat 506
    
    User->>MobileApp: Select/capture vehicle photo
    User->>MobileApp: Click "Register" button
    
    MobileApp->>Network: HTTP POST /api/register
    Note over Network: multipart/form-data<br/>- Form fields<br/>- Image file
    
    Network->>Backend: Forward request
    
    Backend->>Backend: Validate data
    Note over Backend: Check license plate format<br/>Verify image exists<br/>Check for duplicates
    
    Backend->>Database: Check if vehicle exists
    Database-->>Backend: Return result
    
    alt Vehicle already exists
        Backend-->>MobileApp: Error: Already registered
        MobileApp-->>User: Show error message
    else Vehicle is new
        Backend->>Database: INSERT vehicle record
        Note over Database: Store: id, license_plate,<br/>owner_name, owner_phone,<br/>owner_email, owner_address,<br/>image_filename, created_at
        Database-->>Backend: Return vehicle ID
        
        Backend->>Backend: Generate unique filename
        Note over Backend: Pattern:<br/>PLATE_NAME_TIMESTAMP_ID.jpg<br/>Example:<br/>MH20EE7602_Megha_20251231_1.jpg
        
        Backend->>FileSystem: Save image file
        FileSystem-->>Backend: Confirm saved
        
        Backend->>Database: UPDATE with image filename
        Database-->>Backend: Confirm updated
        
        Backend-->>Network: Success response
        Note over Backend: JSON: {success: true,<br/>id: 1, license_plate,<br/>image_filename}
        
        Network-->>MobileApp: Forward response
        MobileApp-->>User: Show success message
    end

    User->>MobileApp: Navigate to "Records"
    MobileApp->>Network: HTTP GET /api/vehicles
    Network->>Backend: Forward request
    Backend->>Database: SELECT * FROM vehicles
    Database-->>Backend: Return all vehicles
    Backend->>Backend: Add image URLs
    Backend-->>Network: JSON response with vehicles
    Network-->>MobileApp: Forward response
    MobileApp-->>User: Display vehicle list with images
```

### Flow Summary

**Registration Process:**

1. **User Input**: User enters vehicle information and captures/selects an image
2. **Data Transmission**: Mobile app sends data via HTTP POST to backend server
3. **Validation**: Backend validates license plate, checks for duplicates, verifies image
4. **Database Storage**: Vehicle information is stored in SQLite database
5. **Image Storage**: Vehicle image is saved as a file with unique naming pattern: `{LICENSE_PLATE}_{OWNER_NAME}_{TIMESTAMP}_{ID}.jpg`
6. **Response**: Backend returns success/error message to mobile app

**Data Retrieval:**

1. **Request**: Mobile app requests list of vehicles via HTTP GET
2. **Database Query**: Backend fetches all records from database
3. **Image URLs**: Backend generates URLs for each vehicle image
4. **Display**: Mobile app shows vehicle list with thumbnails

**Key Features:**

- Images stored as files, not in database (better performance)
- Unique filename pattern prevents conflicts
- Full-quality images preserved
- Duplicate license plates rejected
- All data stays on local computer
- No internet connection required

---

## Database Management

### View Database Location

```bash
# View database file
ls -lh database/vehicles.db

# View image files
ls -lh vehicle_images/
```

### Query Database

```bash
# View all vehicles
sqlite3 database/vehicles.db "SELECT * FROM vehicles;"

# View specific vehicle
sqlite3 database/vehicles.db "SELECT * FROM vehicles WHERE license_plate='MH20EE7602';"

# Count total vehicles
sqlite3 database/vehicles.db "SELECT COUNT(*) FROM vehicles;"

# View latest 5 registrations
sqlite3 database/vehicles.db "SELECT license_plate, owner_name, created_at FROM vehicles ORDER BY created_at DESC LIMIT 5;"
```

### View Database Online

You can view your database using an online SQLite viewer:

1. Visit [https://sqliteviewer.app/](https://sqliteviewer.app/)
2. Upload your `database/vehicles.db` file
3. Browse tables and data in your browser
4. All processing happens client-side (data stays private)

**Note:** The online viewer is read-only and does not modify your database file.

---

## Project Structure

```
SmartVision/
│
├── app/
│   └── app.py                       # Flask backend server
│
├── src/
│   ├── main.py                      # Video analyzer + final verdict logic
│   ├── config/cfg.py                # Paths/configuration
│   └── modules/                     # Detection + verification modules
│       ├── vehicle_detection.py
│       ├── license_plate_detection.py
│       ├── vehicle_verification.py  # MMVS scoring (SSIM/color/shape/pHash)
│       └── facial_recognition.py
│
├── run_main_with_dashboard.py       # Analyzer + live dashboard runner
│
├── mobile_app/                      # Flutter mobile application
│   ├── lib/
│   │   ├── main.dart                # Application entry point
│   │   ├── screens/
│   │   │   ├── face_auth_screen.dart# Face verification gate (NEW)
│   │   │   ├── register_screen.dart # Registration form
│   │   │   └── records_screen.dart  # View registered vehicles
│   │   ├── services/
│   │   │   └── api_service.dart     # API communication layer
│   │   └── models/
│   │       └── vehicle.dart         # Vehicle data model
│   │
│   ├── android/                     # Android configuration
│   │   ├── app/build.gradle
│   │   ├── build.gradle
│   │   └── settings.gradle
│   │
│   └── pubspec.yaml                 # Flutter dependencies
│
├── database/
│   └── vehicles.db                  # SQLite database file
│   └── vehicle_mask/                # Registered reference vehicle masks
│       ├── KL08AM671.jpg
│       └── ...
│   └── faces/                        # Authorized face database (NEW)
│       └── <person_name>/
│           ├── img1.jpg
│           └── img2.jpg
│
├── vehicle_images/                  # Uploaded vehicle images
│   ├── MH20EE7602_Megha_20251231_090947_1.jpg
│   ├── DL09XY1234_John_20251231_100530_2.jpg
│   └── ...
│
├── data/
│   └── test.jpg                     # Test image
│
├── setup_and_run.sh                 # Backend setup and run script
├── requirements.txt                 # Python dependencies
└── README.md                        # This documentation
```

---

## Configuration Files

### Backend Dependencies

File: `requirements.txt`

Install using `pip install -r requirements.txt`.

Key packages used:
- `flask`, `flask-cors`
- `deepface` (face verification)
- `opencv-python`
- `ultralytics`, `easyocr` (vehicle + plate pipeline)

### Flutter Dependencies

File: `mobile_app/pubspec.yaml`

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.2.0
  image_picker: ^1.0.7
  provider: ^6.1.1
  intl: ^0.19.0
```

---

## Quick Commands Reference

### Backend Operations

```bash
# Start backend (automatic setup)
./setup_and_run.sh

# Start backend (manual)
python3 app/app.py

# Make script executable
chmod +x ./setup_and_run.sh

# Run video analyzer only (console logs)
python3 -m src.main

# Run analyzer + dashboard UI
python3 run_main_with_dashboard.py
```

### Mobile App Operations

```bash
# Navigate to mobile app directory
cd mobile_app

# Get dependencies
flutter pub get

# Build release APK
flutter build apk --release

# Install on connected device
flutter install

# Clean build cache
flutter clean
```

### Network Commands

```bash
# Find IP address (detailed)
ifconfig

# Find IP address (quick)
hostname -I

# Find IP address (alternative)
ip addr show
```

### Database Commands

```bash
# Open database shell
sqlite3 database/vehicles.db

# Query all vehicles
sqlite3 database/vehicles.db "SELECT * FROM vehicles;"

# Count vehicles
sqlite3 database/vehicles.db "SELECT COUNT(*) FROM vehicles;"
```

---

## API Endpoints

The backend provides the following REST API endpoints:

### Health Check

```
GET /health
```

Returns: `{"status": "ok", "message": "SmartVision API is running"}`

### Register Vehicle

```
POST /api/register
```

**Parameters:**
- `license_plate` (required) - Vehicle license plate number
- `owner_name` (optional) - Owner's name
- `owner_phone` (optional) - Owner's phone number
- `owner_email` (optional) - Owner's email address
- `owner_address` (optional) - Owner's address
- `image` (required) - Vehicle image file (multipart/form-data)

**Response:**
```json
{
  "success": true,
  "id": 1,
  "license_plate": "MH20EE7602",
  "image_filename": "MH20EE7602_Megha_20251231_090947_1.jpg"
}
```

### Get Vehicle by License Plate

```
GET /api/vehicle/<license_plate>
```

**Response:**
```json
{
  "success": true,
  "vehicle": {
    "id": 1,
    "license_plate": "MH20EE7602",
    "owner_name": "Megha",
    "owner_phone": "7856786789",
    "owner_email": "megha234@gmail.com",
    "owner_address": "Adore Home, Flat 506",
    "image_filename": "MH20EE7602_Megha_20251231_090947_1.jpg",
    "image_url": "http://192.168.1.105:5000/vehicle_images/MH20EE7602_Megha_20251231_090947_1.jpg",
    "created_at": "2025-12-31 09:09:47"
  }
}
```

### List All Vehicles

```
GET /api/vehicles
```

**Response:**
```json
{
  "success": true,
  "count": 2,
  "vehicles": [
    {
      "id": 1,
      "license_plate": "MH20EE7602",
      "owner_name": "Megha",
      "owner_phone": "7856786789",
      "owner_email": "megha234@gmail.com",
      "owner_address": "Adore Home, Flat 506",
      "image_filename": "MH20EE7602_Megha_20251231_090947_1.jpg",
      "created_at": "2025-12-31 09:09:47"
    }
  ]
}
```

### Face Verification (Access Control)

```
POST /api/face/verify
```

**Parameters:**
- `image` (required) - Selfie image file (multipart/form-data)

**Success: Authorized**
```json
{
  "success": true,
  "authorized": true,
  "message": "Access granted",
  "match": {
    "name": "chandana",
    "distance": 0.42,
    "identity": "/.../database/faces/chandana/img1.jpg"
  },
  "max_distance": 0.65
}
```

**Success: Not Authorized**
```json
{
  "success": true,
  "authorized": false,
  "message": "You can't access the app. Please contact the administration team.",
  "match": null,
  "max_distance": 0.65
}
```

---

## Face Verification (Access Control)

SmartVision now blocks app access until the user passes face verification.

### Add Authorized Users (Face Database)

Place 3–10 clear face photos for each allowed person under:

```
database/faces/<person_name>/
```

Example:

```
database/faces/chandana/
database/faces/admin/
```

### Adjust Match Strictness

Edit `src/config/cfg.py`:

- `FacialRecognition["max_distance"]` (lower = stricter, higher = more permissive)

Example:

```py
FacialRecognition = {
    "detector_backend": "retinaface",
    "database_path": ".../database/faces",
    "model_name": "ArcFace",
    "max_distance": 0.65,
}
```

### Get Vehicle Image

```
GET /vehicle_images/<filename>
```

Returns the vehicle image file.

---

## Technical Details

### Database Schema

**Table: vehicles**

| Column | Type | Constraints |
|--------|------|-------------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT |
| license_plate | TEXT | UNIQUE NOT NULL |
| owner_name | TEXT | - |
| owner_phone | TEXT | - |
| owner_email | TEXT | - |
| owner_address | TEXT | - |
| image_filename | TEXT | - |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

### Image Naming Pattern

Images are saved with the following naming convention:

```
{LICENSE_PLATE}_{OWNER_NAME}_{TIMESTAMP}_{ID}.jpg
```

**Example:**
```
MH20EE7602_Megha_20251231_090947_1.jpg
```

Where:
- `MH20EE7602` - License plate number (uppercase)
- `Megha` - Owner name (alphanumeric, spaces replaced with underscores)
- `20251231_090947` - Timestamp (YYYYMMDD_HHMMSS)
- `1` - Database record ID (unique identifier)
- `.jpg` - File extension

This ensures:
- Unique filenames (no conflicts)
- Easy identification of vehicle
- Chronological sorting
- Safe filename characters

---

## Additional Information

### System Architecture

```mermaid
flowchart LR
  U[User] --> M[Mobile App\nFlutter]
  M -->|POST /api/register\nvehicle details + image| B[Backend API\nFlask app/app.py]

  B -->|INSERT/SELECT| DB[(SQLite\ndatabase/vehicles.db)]
  B -->|save original image| VI[(vehicle_images/)]
  B -->|save reference mask| VM[(database/vehicle_mask/)]

  U -->|Run entry check| D[Dashboard Runner\nrun_main_with_dashboard.py]
  D -->|spawns| A[Analyzer\nsrc/main.py]
  D -->|video feed display| UI[Dashboard UI\nDecision + Reason]

  VS[(Input video/camera)] --> A
  DB --> A
  VM --> A

  A -->|plate detection + MMVS verification\nVALID / NOT VALID + reason| D
  D --> UI
```

**Frontend:** Flutter (Dart)
- Cross-platform mobile framework
- Material Design UI components
- Image picker and HTTP client libraries

**Backend:** Flask (Python)
- Lightweight web framework
- RESTful API design
- File upload handling

**Database:** SQLite
- Serverless database engine
- Single file storage
- ACID compliant

**Storage:** Local file system
- Images stored as individual files
- Organized in dedicated directory
- Full quality preservation

### Data Flow

1. Mobile app captures data and image
2. HTTP multipart request sent to backend
3. Backend validates and processes data
4. Database record created
5. Image saved to file system
6. Database updated with filename
7. Success response sent to mobile app

### Network Requirements

- Both devices must be on the same local network (WiFi)
- Backend server must be accessible on port 5000
- No internet connection required
- All communication stays within local network

---


---
