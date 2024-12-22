![easykeysuite](https://github.com/user-attachments/assets/72c168b6-a838-46bc-bccd-e5c77b205ba5)
***
# Overview and Technical Specifications
Jump to [1. Applications and Features](https://github.com/Real-Projects-Digitalization/SCE-Team-2/wiki/Technical-requirements#1-applications-and-features)
[2. Technical Requirements](https://github.com/Real-Projects-Digitalization/SCE-Team-2/wiki/Technical-requirements#2-technical-requirements)
[3. Development and Testing Tools](https://github.com/Real-Projects-Digitalization/SCE-Team-2/wiki/Technical-requirements#3-development-and-testing-tools)
[4. Deployment and Maintenance](https://github.com/Real-Projects-Digitalization/SCE-Team-2/wiki/Technical-requirements#4-deployment-and-maintenance)
[5. Special Considerations](https://github.com/Real-Projects-Digitalization/SCE-Team-2/wiki/Technical-requirements#5-special-considerations)
***
## 1. Applications and Features

### 1.1. Password Management ("PasswordVault")
- **Core Features**:
  - Android user app that encrypts data using Android Keystore (with fallback implementation).
  - **AutoFill Services API**: Automatically fills passwords in apps and browsers.
  - **Clipboard Monitoring**: Clears sensitive data from the clipboard after a timeout.
  - **Memory Obfuscation**: Protects sensitive data in memory from access or reverse engineering.
- **Web Implementation**: Available as a web service for platform independence.

### 1.2. Workflow Creation ("Workflow Manager")
- **Capabilities**:
  - Create and manage customizable workflows.
  - Schedule workflows via Android WorkManager or execute them on demand.
  - **Prebuilt Templates**: Guided wizards for common tasks.
  - Modular integration with OS and third-party APIs, or manual workflow setups.

### 1.3. IT Task Assistance ("EasyKey Executor")
- **Capabilities**:
  - Executes and manages predefined workflows.
  - Interacts with third-party APIs of supported apps (e.g., online banking apps).
  - Manual fallback execution for unsupported apps or APIs.
  - **Screen Overlay Permissions**: Provides in-app guidance (e.g., tooltips or visual manuals).

### 1.4. Backend Infrastructure ("Backend")
- **Key Features**:
  - Multi-tenant backend for all Android apps.
  - Stores customer and configuration data.
  - Supports "PasswordVault" as a web application.
- **Future Potential**: Extend functionality to additional domains.

---

## 2. Technical Requirements

### 2.1. Development Platforms and Languages
- **Programming Language**: Kotlin, preferred for modern Android development.
- **Paradigms**:
  - MVVM (Model-View-ViewModel) for better separation of concerns and testability.
  - Reactive programming using Kotlin coroutines for responsiveness and asynchronous tasks.

### 2.2. Security
- **Encryption**:
  - Android Keystore, FIPS 140-3, or ISO/IEC 19790:2012 standards.
  - End-to-end encryption and zero-knowledge architecture.
- **Authentication**:
  - Two-factor authentication (2FA).
  - Android StrongBox or Biometric API as a fallback.
- **Tamper Detection**:
  - SafetyNet API to detect if the app is running on a compromised device.

### 2.3. Usability
- **Accessibility**:
  - Customizable text sizes and high-contrast modes.
  - Voice commands using Android’s Speech-to-Text API.
- **Navigation**:
  - Simplified navigation with large buttons and bottom navigation bars.
- **Onboarding**:
  - Guided onboarding flows to introduce features step by step.

### 2.4. Data Handling
- Ensures data integrity and security:
  - Data storage and synchronization via end-to-end encryption.
  - Compliance with GDPR and CCPA for user privacy.

---

## 3. Development and Testing Tools
- **Development Tools**: Android Studio, Jetpack Libraries.
- **Security Testing**:
  - OWASP Mobile Security Testing Guide.
  - Burp Suite for penetration testing.
- **Usability Testing**: Espresso (UI testing), JUnit (unit testing).

---

## 4. Deployment and Maintenance

### 4.1. Distribution
- Google Play Store with secure APK signing.
- In-app updates for version management.

### 4.2. Maintenance
- Regular updates following SDK changes and user feedback.
- Quick responses to identified vulnerabilities.

### 4.3. Documentation
- In-app user-friendly guides and video tutorials.

---

## 5. Special Considerations

### For Older Adults
- Step-by-step guided onboarding.
- Offline mode for limited internet access.
- Persistent notifications or widgets for quick task access.

### For Privileged Mode
- Partner with OEMs to use extended device APIs.
- Ensure compatibility with screen readers and accessibility features.

### Compliance
- Regular audits to meet OWASP Mobile App Security standards.


***

Jump to the [Financials](https://github.com/Real-Projects-Digitalization/SCE-Team-2/wiki/Financials)
