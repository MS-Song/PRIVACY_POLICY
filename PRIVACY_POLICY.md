# 개인정보처리방침 (Privacy Policy) — 밤빛 탁상시계 (GlowStand)

**시행일 (Effective Date):** 2026-12-29  
**앱 이름 (App Name):** 밤빛 탁상시계 (GlowStand)  
**패키지명 (Package ID):** `com.aistudio.bambitstand.kqxwrm`  
**문의 이메일 (Contact):** `song7749@gmail.com`

---

## 한국어

밤빛 탁상시계(GlowStand, 이하 "앱")는 사용자의 개인정보를 소중히 여기며, 회원가입·광고·행동 추적 없이 최소한의 권한으로 동작합니다.

### 1. 수집 및 저장하는 정보
- 앱은 별도의 개발자 서버를 운영하지 않으며 이름, 이메일, 전화번호, 계정 정보, 결제 정보, 광고 식별자 등을 **수집·저장·공유·판매하지 않습니다**.
- 시계 디자인, 야간 모드, 정각 알람 시간, D-Day 제목 및 날짜, 선택한 도시, 수동 밝기, 갤러리 롤링 사진 목록 및 전환 간격 등의 설정 값은 **사용자 기기 내부(`DataStore`)에만 저장**되며 앱을 삭제하면 함께 삭제됩니다.

### 2. 앱 권한 및 기기 데이터 이용 목적
- **인터넷 및 네트워크 상태 (`INTERNET`, `ACCESS_NETWORK_STATE`)**: 실시간 날씨, 대기질(PM2.5/PM10), 도시 검색 결과를 불러오기 위해 Open-Meteo API와 HTTPS로 통신합니다.
- **캘린더 읽기 (`READ_CALENDAR`, 선택 권한)**: 기기에 저장된 다가오는 일정을 화면에 표시하기 위해 읽기 전용으로만 접근합니다. 일정 정보는 외부로 전송되지 않습니다.
- **대략적 위치 (`ACCESS_COARSE_LOCATION`, 선택 권한)**: 현재 위치의 날씨 및 대기질을 조회하기 위한 용도로만 사용되며, 위치 좌표는 개발자 서버에 저장되지 않습니다. 위치 권한을 거부하거나 설정에서 GPS 사용을 꺼도 도시 검색으로 모든 기능을 이용할 수 있습니다.
- **사진 선택 (Android 사진 선택기 / Photo Picker, 별도 저장공간 권한 없음)**: 사용자가 전체 화면 갤러리 롤링 배경으로 직접 선택한 사진에 대해서만 기기 내부에서 읽기 전용으로 표시합니다. 사진 파일은 외부 서버로 업로드되거나 공유되지 않습니다.

### 3. 제3자 서비스 통신 및 데이터 공유
앱은 광고 SDK, 분석 SDK, 푸시 알림 SDK를 사용하지 않으며 개인정보를 제3자에게 판매하거나 공유하지 않습니다. 날씨 및 도시 검색 요청 시에만 아래 공개 API 서비스와 HTTPS로 통신합니다.
- Open-Meteo Forecast API (`https://api.open-meteo.com/`)
- Open-Meteo Air Quality API (`https://air-quality-api.open-meteo.com/`)
- Open-Meteo Geocoding API (`https://geocoding-api.open-meteo.com/`)

### 4. 데이터 보관 및 삭제
모든 사용자 설정은 기기 내부에만 저장되므로, 앱의 저장공간 데이터를 삭제하거나 앱을 제거하면 즉시 완전히 삭제됩니다.

### 5. 아동의 개인정보 보호
앱은 별도의 회원가입이나 개인정보 수집 기능이 없으며 만 13세 미만 아동의 개인정보를 의도적으로 수집하지 않습니다.

### 6. 개인정보처리방침 변경
본 방침이 변경되는 경우 이 페이지를 통해 변경 내용과 시행일을 안내합니다.

### 7. 문의처
개인정보 보호와 관련된 문의 사항은 `song7749@gmail.com`으로 연락해 주세요.

---

## English

GlowStand ("밤빛 탁상시계", "the App") respects your privacy and works without user accounts, advertising, or tracking SDKs.

### 1. Information We Collect and Store
- We do **not** operate developer-owned backend servers and do **not** collect, store, share, or sell personal information such as your name, email, phone number, account credentials, payment details, or advertising IDs.
- App preferences (clock face, night mode rules, hourly chime hours, D-Day title and date, selected city, manual brightness, and selected gallery photo URIs/interval) are stored **exclusively on your device** using Android Jetpack DataStore and are deleted when you uninstall the App.

### 2. Permissions and On-Device Data Usage
- **Internet & Network State (`INTERNET`, `ACCESS_NETWORK_STATE`)**: Used over HTTPS solely to fetch live weather, air quality (PM2.5/PM10), and city search results.
- **Calendar (`READ_CALENDAR`, optional)**: Read-only on-device access to display upcoming events. Calendar data never leaves your device.
- **Approximate Location (`ACCESS_COARSE_LOCATION`, optional)**: Used solely to look up weather and air quality for your area. Coordinates are sent only in the weather API query and are not stored by the developer. You may deny location permission or disable GPS in Settings and select a city manually instead.
- **Photos (Android Photo Picker — no storage permission required)**: When you choose photos for full-screen Gallery Rolling, the App reads only the specific photos you pick via the system Photo Picker solely to render them on your screen. Photos are never uploaded or shared externally.

### 3. Third-Party Services & Data Sharing
The App contains no ad networks, analytics trackers, or crash-tracking SDKs and does not sell or share personal data with third parties. Weather and city search requests are sent over HTTPS directly to:
- Open-Meteo Forecast API (`https://api.open-meteo.com/`)
- Open-Meteo Air Quality API (`https://air-quality-api.open-meteo.com/`)
- Open-Meteo Geocoding API (`https://geocoding-api.open-meteo.com/`)

### 4. Data Retention and Deletion
Because all preferences remain strictly on your device, clearing the App's storage or uninstalling the App removes all stored data immediately.

### 5. Children's Privacy
The App does not include account creation and does not knowingly collect personal information from children under 13.

### 6. Changes to This Policy
Any updates to this Privacy Policy will be posted on this page with an updated effective date.

### 7. Contact
If you have questions about this Privacy Policy, please contact `song7749@gmail.com`.
