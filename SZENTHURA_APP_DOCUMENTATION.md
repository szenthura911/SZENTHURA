# SZENTHURA App Documentation
**Developed and Owned by: The Elite Crew (Pty) Ltd**

## 1. Overview
**SZENTHURA** is a premium, AI-powered mobility ecosystem designed for the African market by **The Elite Crew (Pty) Ltd**. It positions itself as "Africa's Trusted Mobility," focusing on luxury, safety, and a comprehensive suite of services for passengers, drivers, owners, and couriers.

### Vision
To provide a secure, high-end mobility infrastructure leveraging AI to ensure trust and efficiency across all participants in the ecosystem.

---

## 2. Visual Identity
*   **Primary Palette:** 
    *   **Gold (#D4AF37):** Symbolizing luxury and quality.
    *   **Deep Black (#0A0A0A):** Providing a sleek, premium background.
    *   **Dark Charcoal (#121212):** Used for depth and contrast in cards and surfaces.
    *   **Platinum (#E5E4E2):** Used for subtle accents.
*   **Iconography:** Modern, clean icons representing various modes and security features.
*   **App Icons:** 
    *   Located at: `app/src/main/res/mipmap-*`
    *   Foreground: `ic_launcher_foreground.xml` (Golden branding)
    *   Background: `ic_launcher_background.xml` (Deep Black background)

---

## 2.1 Brand & Social Media Assets
For social media profiles (LinkedIn, Twitter, Instagram) and external documentation, use the following brand specifications:

### Color Palette (Hex Codes)
*   **Gold (Primary):** `#D4AF37`
*   **Deep Black (Background):** `#0A0A0A`
*   **Platinum (Accents):** `#E5E4E2`
*   **Dark Charcoal (Surfaces):** `#121212`

### Exporting Icon as PNG
To get the icon as a PNG for social media:
1.  In Android Studio, navigate to `app/src/main/res/drawable/ic_launcher_foreground.xml`.
2.  Right-click the file and select **"Create Image Asset"**.
3.  Alternatively, use the **Resource Manager** (View > Tool Windows > Resource Manager).
4.  Select the icon, click the **Export** tab, choose **PNG** as the format, and select the desired resolution (e.g., 512x512).
5.  Click **Export to...** to save the file to your computer.

---

## 3. Core Ecosystem Modes

### 🚗 Passenger Mode
Designed for a premium ride-hailing experience.
*   **Services:** Live rides, shared rides, scheduled trips, and multiple-stop routes.
*   **Smart Options:** "Quiet Ride" mode and "Wait & Save" affordability options.
*   **Safety Infrastructure:** SOS Emergency button, Ride PIN verification, AI Live Safety Monitoring, and Family Ride Tracking.

### 🏁 Driver Mode
Empowering drivers with intelligent tools.
*   **Earnings:** Real-time net earnings tracking.
*   **AI Driver Suite:** Heatmaps for high-demand areas, AI route optimization, and smart bonuses.
*   **Compliance:** Digital Operating Disk (SZ-DRV) for verified status and licensing information.

### 🏢 Vehicle Owner (Fleet Management)
A professional dashboard for vehicle owners.
*   **Fleet Overview:** Manage multiple registered vehicles.
*   **Management:** Hire and assign drivers, live GPS tracking, fuel monitoring, and theft alerts.
*   **Subscription:** Premium "AI Fleet Suite" for advanced monitoring.

### 📦 Courier Mode
Reliable logistics for Africa.
*   **Categories:** Bike, Sedan, Bakkie, and Van deliveries.
*   **Future Scope:** Food, grocery, and pharmacy delivery integration.

### 🎓 Student & Family Mode
Specialized safety for vulnerable passengers.
*   **Trust:** Book verified learner drivers with criminal background checks.
*   **Monitoring:** Live child tracking via GPS and real-time arrival notifications.

---

## 4. Financial Infrastructure (SZENTHURA Wallet)
A secure digital wallet integrated into the ecosystem.
*   **Core Actions:** Top-up, Withdrawal, and PayShap integration.
*   **Rewards:** Automated cashback system.
*   **Advanced Features:** 
    *   Automatic Change Calculator.
    *   Split Payments for shared rides.
    *   Scheduled Payouts for drivers and owners.

---

## 5. Security & Trust (KYC Suite)
Safety is the foundation of SZENTHURA, managed through an AI-powered KYC (Know Your Customer) process.
*   **Face Verification:** AI-driven scanning with deepfake detection.
*   **Document Security:** Automated criminal background checks via ID/License scanning.
*   **Device Integrity:** Fingerprinting and anti-fake GPS detection.
*   **Secure Entry:** Biometric (Fingerprint) authentication for all users.

---

## 6. Technical Architecture
*   **Platform:** Android (Min SDK 24, Target SDK 35).
*   **Language:** Kotlin.
*   **UI Framework:** Jetpack Compose (Material 3).
*   **Dependency Injection:** Hilt.
*   **Database:** Room (Entities: UserProfile, Vehicle, RideBooking).
*   **Networking:** Retrofit & OkHttp with automated Token Authenticator for secure session management.
*   **Data Handling:** Kotlinx Serialization.
*   **Logging:** Timber.

---

## 7. Project Structure Highlights
*   `MainActivity.kt`: Entry point with edge-to-edge support and Hilt integration.
*   `MainScreen.kt`: Central navigation hub for all app modes.
*   `KYCScreen.kt`: Multi-step AI verification flow.
*   `Repository.kt`: Unified data source managing API and Local Room database.
*   `DataModels.kt`: Domain models for Profiles, Vehicles, and Bookings.
*   `Modules.kt`: Dependency Injection definitions for Network and Database.

---
*Generated by SZENTHURA AI System*
