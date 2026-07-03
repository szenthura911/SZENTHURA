# SZENTHURA - Africa's Trusted Mobility Super-App

**SZENTHURA** is a premium, AI-powered mobility ecosystem designed for the African market, focusing on luxury, safety, and a comprehensive suite of services for passengers, drivers, owners, and couriers.

## 🚀 Vision
To provide a secure, high-end mobility infrastructure leveraging AI (Google Gemini & ML Kit) to ensure trust and efficiency across all participants.

## 🛠 Project Architecture
The project follows a modern Clean Architecture approach with Kotlin Multiplatform (KMP) support for future iOS integration.

- **`:app`**: Android Client (Jetpack Compose, Hilt, Room, Retrofit, Gemini, Maps).
- **`:domain`**: Shared Business Logic (KMP).
- **`:data`**: Data Layer with Room and Network implementation (KMP).
- **`:core`**: Core utilities and security (Android).
- **`:common-ui`**: Shared UI components and theme.
- **`:feature-*`**: Feature-specific modules (Passenger, Driver, Owner, Courier).
- **`:backend`**: Ktor REST API and PostgreSQL (Placeholder).

## ✨ Key Features
- **Elite Experience:** Gold & Black visual identity with a focus on luxury.
- **AI-Powered KYC:** Multi-step verification with face scanning and document security.
- **Super-App Ecosystem:** Five modes (Passenger, Driver, Owner, Courier, Student/Family).
- **Secure Wallet:** Biometric-protected financial management with PayShap integration.
- **AI Suite:** Smart route optimization, demand heatmaps, and personalized financial insights via Gemini.
- **Admin Dashboard:** Real-time monitoring for system administrators.

## 🛠 Technical Setup & Fixes
- **Gradle & Versions:** Migrated to stable versions (Gradle 8.11, AGP 8.13, Kotlin 2.0.21).
- **Dependency Management:** Consolidated all libraries in `libs.versions.toml`.
- **Model Unification:** Shared `User`, `Ride`, and `Finance` models across modules.
- **Database & DI:** Unified Room Database in `:data` with Hilt injection.
- **iOS Support:** Prepared `:domain` and `:data` modules for KMP (iOS targets included).

## 📄 Documentation
Comprehensive documentation is available in `SZENTHURA_APP_DOCUMENTATION.md`.

---
*Developed by The Elite Crew (Pty) Ltd*
