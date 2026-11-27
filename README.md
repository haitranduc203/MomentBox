# MomentBox — Nhật ký Khoảnh khắc Đa phương tiện, Cộng đồng & Chat Realtime

![Platform](https://img.shields.io/badge/Platform-Android%20(API%2024%E2%80%9336)-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Kotlin-Android%20XML%20%2B%20ViewBinding-7F52FF?logo=kotlin&logoColor=white)
![AGP](https://img.shields.io/badge/AGP-9.2.0-02303A?logo=gradle&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVVM%20%2B%20Room%20FTS4%20%2B%20AIDL%20IPC-5B4BDB)
![Backend](https://img.shields.io/badge/Mock%20Server-Node.js%20%2B%20Socket.IO%204-339933?logo=nodedotjs&logoColor=white)

**MomentBox** (*"Lưu giữ mọi khoảnh khắc"*) là ứng dụng Android hoàn chỉnh gồm **23 màn hình chức năng + 3 trạng thái/biến thể** (S01 → S23), xây dựng theo chuẩn đào tạo Android thuần **Kotlin + XML View + ViewBinding + Material 3**, phủ đầy đủ **19 hạng mục kiến thức nền tảng đến hệ thống** của [Tài liệu BA](MomentBox_Tai-lieu-BA.docx): từ kiến trúc MVVM, Generic, Coroutines/Flow, OkHttp/Retrofit `TokenAuthenticator`, RecyclerView đa `viewType` + payload, Room `FTS4`, Custom View Canvas tối ưu `0` allocation, CameraX + Matrix Crop + Multi-touch/Drag & Drop Editor, Foreground Service ghi âm, cho đến Socket.IO realtime, **AIDL IPC chạy tiến trình riêng `:player`**, `AlarmManager` + Full-screen Reminder, Dark Mode, đa ngôn ngữ (`vi` / `en` / `ja`) và kiểm toán bảo mật bản Release.

<table>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m2_feed.png" width="195" alt="S04 Bảng tin"/><br/><sub><b>S04 · Bảng tin đa kiểu</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m3_journal_calendar.png" width="195" alt="S07 Nhật ký cảm xúc"/><br/><sub><b>S07 · Lịch cảm xúc (Room)</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m4_compose.png" width="195" alt="S15 Tạo bài viết"/><br/><sub><b>S15 · Tạo bài viết</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m5_settings_dark.png" width="195" alt="S22 Cài đặt Dark Mode"/><br/><sub><b>S22 · Cài đặt (Dark Mode)</b></sub></td>
  </tr>
</table>

> Toàn bộ ảnh chụp màn hình và 5 video demo bên dưới được ghi trực tiếp ngày **26–27/11/2026** từ ứng dụng thật chạy trên **Realme RMX3350** (Android 13, có camera & micro phần cứng), kết hợp **AVD Pixel 6a** (Android 14) cho luồng chat realtime 2 thiết bị và bố cục 2 cột `layout-sw600dp` (`960×660dp`, `sw660dp`).

---

## Mục lục

1. [Kiến trúc hệ thống](#1-kiến-trúc-hệ-thống)
2. [Công nghệ sử dụng](#2-công-nghệ-sử-dụng)
3. [Demo chi tiết 5 Milestone (Ảnh thật & Video YouTube)](#3-demo-chi-tiết-5-milestone-ảnh-thật--video-youtube)
4. [Kết quả nghiệm thu chi tiết theo Tài liệu BA](#4-kết-quả-nghiệm-thu-chi-tiết-theo-tài-liệu-ba)
5. [Cấu trúc Repository](#5-cấu-trúc-repository)
6. [Hướng dẫn Cài đặt & Chạy ứng dụng](#6-hướng-dẫn-cài-đặt--chạy-ứng-dụng)
7. [Kiểm thử & Bảng số liệu chất lượng](#7-kiểm-thử--bảng-số-liệu-chất-lượng)
8. [Điểm nhấn Bảo mật & Engineering](#8-điểm-nhấn-bảo-mật--engineering)
9. [Tài liệu liên quan](#9-tài-liệu-liên-quan)

---

## 1. Kiến trúc hệ thống

Ứng dụng áp dụng kiến trúc **MVVM một chiều** kết hợp **Manual Dependency Injection** tập trung tại [`MomentBoxApp`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/MomentBoxApp.kt), hỗ trợ chuyển đổi linh hoạt **3 nguồn dữ liệu** (`MB Server`, `DummyJSON`, `Offline`) và tách riêng tiến trình phát nhạc `:player` giao tiếp qua **AIDL IPC**.

```mermaid
flowchart LR
    subgraph MainProc["Process chính · com.ntq.training.momentbox (MVVM + Manual DI)"]
        UI["Activities & Fragments<br/>ViewBinding · CustomView · Material 3"] --> VM["ViewModels<br/>StateFlow · SharedFlow · SavedStateHandle"]
        VM --> Repo["Repositories & Coordinators<br/>LogoutCoordinator · ReminderScheduler · ChatRuntime"]
        Repo --> Local["Local Data<br/>Room (FTS4) · DataStore · MediaStore"]
        Repo --> Remote["Network & Realtime<br/>Retrofit + OkHttp (5 Interceptors + Authenticator) · Socket.IO"]
        Debug["src/debug/ only<br/>DevToolsActivity · LeakLabActivity · LeakCanary"] -.-> Remote
    end

    subgraph PlayerProc["Process riêng · :player"]
        PS["PlayerService (Foreground mediaPlayback)<br/>MediaPlayer · MediaSession · PlayerQueue · PlayerFocusPolicy"]
    end

    UI <-->|"AIDL IPC (IPlayerService · oneway IPlayerCallback · IAudioPeer)"| PS
    Remote <-->|"REST /v1 + Socket.IO"| Mock["MB Server (Mock / Production HTTPS)"]
    Remote -.->|"Public REST"| Dummy["DummyJSON (https://dummyjson.com)"]
```

---

## 2. Công nghệ sử dụng

| Lớp / Thành phần | Công nghệ & Phiên bản thực tế |
|---|---|
| **Nền tảng & Build** | Kotlin, Android Gradle Plugin `9.2.0`, KSP `2.3.12`, `compileSdk / targetSdk 36`, `minSdk 24`, Java `17` + Core Library Desugaring `2.1.4` |
| **Giao diện (UI)** | Android XML Views, ViewBinding, Material Components `1.12.0`, `ConstraintLayout 2.2.0`, `RecyclerView 1.4.0`, `ViewPager2 1.1.0`, `SwipeRefreshLayout 1.1.0`, `Core SplashScreen 1.0.1`, 7+ Custom Views vẽ bằng Canvas |
| **State & Bất đồng bộ** | `Lifecycle / ViewModel / ProcessLifecycle 2.8.7`, `Kotlin Coroutines & Flow 1.10.1`, `DataStore Preferences 1.1.2` |
| **Mạng & Realtime** | `Retrofit 2.11.0`, `OkHttp 4.12.0`, `Gson 2.11.0`, `Socket.IO Client 2.1.1` (tương thích Socket.IO Server 4.x) |
| **Lưu trữ cục bộ** | `Room 2.6.1` (7 bảng + tìm kiếm toàn văn `FTS4` + `@Transaction` + `exportSchema = true`), `MediaStore` / `ContentResolver` + `ContentObserver` |
| **Media & Chạy nền** | `CameraX 1.5.3` (`Preview`, `ImageCapture`, `VideoCapture`, `ImageAnalysis`), `Media3 ExoPlayer 1.5.1` (MP4 & HLS), `Glide 4.16.0`, `ExifInterface 1.4.2`, `MediaRecorder`, `AudioTrack` (`MODE_STATIC` & `MODE_STREAM`), `AIDL`, `AlarmManager`, `Notification` (5 channels) |
| **Kiểm thử & Debug** | `JUnit 4.13.2`, `kotlinx-coroutines-test 1.10.1`, `OkHttp MockWebServer 4.12.0`, `Espresso 3.6.1`, `LeakCanary 2.14` (`debugImplementation` only) |
| **Mock Backend** | Node.js `>= 18`, `Express 4.22.3`, `Socket.IO 4.8.4`, `Multer 2.4.0`, `CORS 2.8.6` |

---

## 3. Demo chi tiết 5 Milestone (Ảnh thật & Video YouTube)

> **Cách xem video demo:** Bấm nút **YouTube** ở từng Milestone để xem trực tuyến ngay trên trình duyệt (không cần tải về).

### Milestone 1 — Nền tảng & Xác thực (S01 → S03)

- **Phạm vi:** `SplashActivity` (SplashScreen API, đọc song song `config` + `DataStore`), `OnboardingActivity` (`ViewPager` + `PagerAdapter` tự viết, `PageIndicatorView` co giãn theo `positionOffset`, đổi ngôn ngữ giữ đúng trang), `AuthActivity` (validate inline, `KEY_PASSWORD_VISIBLE` + `saveEnabled="false"`, chạm ngoài ẩn bàn phím, đăng nhập Demo, `TokenAuthenticator` đồng bộ chống gọi refresh trùng).
- **Video demo chi tiết:** [![Xem video demo Milestone 1 trên YouTube](https://img.shields.io/badge/YouTube-Xem%20video%20demo%20Milestone%201-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=NQhp4vfBxmc)
  - *Nội dung trong video:* Khởi động sạch app (S01 Splash) → vuốt S02 Onboarding xem `PageIndicatorView` → đổi ngôn ngữ Tiếng Việt ↔ English ↔ Tiếng Việt giữ nguyên trang 2 → hoàn tất onboarding sang S03, mở lại app đi thẳng S03 → kiểm tra validate inline email/mật khẩu → bấm Tài khoản demo đăng nhập Nguyễn Minh Anh vào thẳng Bảng tin S04.

<table>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m1_onboarding.png" width="240" alt="S02 Onboarding"/><br/><sub><b>S02 · Onboarding (`ViewPager` + `PageIndicatorView`)</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m1_login.png" width="240" alt="S03 Đăng nhập"/><br/><sub><b>S03 · Đăng nhập (Validate + Chip nguồn API debug)</b></sub></td>
  </tr>
</table>

---

### Milestone 2 — Bảng tin, Bình luận & Video (S04, S04b, S05, S06)

- **Phạm vi:** `FeedFragment` (`RecyclerView` 7 `viewType`, `ListAdapter` + `DiffUtil` + payload cập nhật tim không nháy ảnh, `RecycledViewPool` dùng chung cho list ngang Story & Gợi ý, 1 `ExoPlayer` auto-play + 1 `MediaPlayer` voice), `PostDetailActivity` (so sánh Layout A `NestedScrollView` vs Layout B `ConcatAdapter`, phân trang bình luận + phản hồi, chống gửi trùng `clientId` khi retry, `mergeServerPage` chống race condition), `VideoPlayerActivity` (Media3 ExoPlayer MP4/HLS, `layout-land` riêng, Replay & bàn giao vị trí về Feed).
- **Video demo chi tiết:** [![Xem video demo Milestone 2 trên YouTube](https://img.shields.io/badge/YouTube-Xem%20video%20demo%20Milestone%202-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=aUk7dGmkJ0s)
  - *Nội dung trong video:* Lướt thanh Story, bấm Like/Bookmark trên Bảng tin S04 → chuyển tab Nhật ký rồi quay lại giữ nguyên trạng thái → mở S05 Chi tiết bài viết, đổi sắp xếp *Mới nhất*, gửi bình luận & phản hồi tiếng Anh (`Nice photo! Love it! #MB1250` và `@Nguyễn Minh Anh Epic vibe! Count me in!`) → mở S06 VideoPlayer (HLS `.m3u8`) chuyển toàn màn hình xoay ngang `layout-land`, chọn tốc độ & tua nhanh +10s rồi quay lại Feed → phát bài Thoại trên Feed và đổi tốc độ phát (`1x / 1.5x / 2x`).

<table>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m2_feed.png" width="220" alt="S04 Bảng tin"/><br/><sub><b>S04 · Bảng tin đa `viewType`</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m2_post_detail.png" width="220" alt="S05 Chi tiết bài viết"/><br/><sub><b>S05 · Chi tiết bài viết & Bình luận</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m2_video_landscape.png" width="420" alt="S06 Video Player ngang"/><br/><sub><b>S06 · Trình phát video (`layout-land`)</b></sub></td>
  </tr>
</table>

---

### Milestone 3 — Nhật ký cá nhân & Thống kê (S07, S07b, S08, S09)

- **Phạm vi:** Offline hoàn toàn trên Room (`journal_entries`, `journal_attachments`, `journal_tags`, `FTS4`), `MoodCalendarView` tự vẽ Canvas + `onSaveInstanceState`, `S07b` Lọc/Sắp xếp chạy SQL kèm đếm trước `SELECT COUNT(*)`, `S08` Soạn nhật ký (tự lưu nháp JSON vào DataStore + hộp thoại khôi phục nháp, `@Transaction`, âm thanh nền `AudioTrack MODE_STREAM`, đính kèm ghi âm thật), `S09` `JournalStatsCalculator` thuần Kotlin trên `Dispatchers.Default` + `DonutChartView` & `LineChartView` (`0` cấp phát trong `onDraw`).
- **Video demo chi tiết:** [![Xem video demo Milestone 3 trên YouTube](https://img.shields.io/badge/YouTube-Xem%20video%20demo%20Milestone%203-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=HpAapzusMYE)
  - *Nội dung trong video:* Mở S08 kiểm tra chặn lưu bài trống, viết nhật ký `Dalat Trip MB1250` (chọn cảm xúc *Tuyệt vời*, kiểm tra tự lưu nháp & khôi phục nháp, đính kèm ảnh từ `MomentBoxDemo`, ghi âm giọng nói thật 28 giây và phát lại xem thanh sóng tiến độ & bộ đếm giây trực tiếp, bật âm thanh nền *Tiếng mưa* `MODE_STREAM`, lưu) → về S07 thấy lịch cảm xúc 3 ngày liên tiếp (`24–26/11/2026`), thử ghim bài, vuốt xóa + Hoàn tác trong 5s, tìm kiếm `Dalat`, lọc S07b (`Có ảnh: 3`, `Có ảnh + Có ghi âm: 1`) → mở S09 Thống kê xem biểu đồ `DonutChartView` & `LineChartView`.

<table>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m3_journal_editor.png" width="230" alt="S08 Viết nhật ký"/><br/><sub><b>S08 · Viết nhật ký & Âm thanh nền `MODE_STREAM`</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m3_journal_calendar.png" width="230" alt="S07 Lịch cảm xúc"/><br/><sub><b>S07 · `MoodCalendarView` & Danh sách Room Flow</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m3_journal_stats.png" width="230" alt="S09 Thống kê nhật ký"/><br/><sub><b>S09 · Thống kê (`DonutChartView` & `LineChartView`)</b></sub></td>
  </tr>
</table>

---

### Milestone 4 — Media & Tạo bài viết (S10 → S15)

- **Phạm vi:** `CreateActivity` quản lý back stack Fragment + Fragment Result API: **S10** Gallery tự viết trên `MediaStore` + `ContentObserver` (`callbackFlow`), **S11** CameraX + bộ lọc realtime `ImageAnalysis` tái sử dụng Bitmap + `AudioTrack MODE_STATIC`, **S12** `CropOverlayView` dùng `Matrix` nghịch đảo & khóa tỷ lệ `1:1`/`4:5`/`16:9`/`3:4` khi kéo cạnh + giải mã `inSampleSize`, **S13** `StickerCanvasView` multi-touch (`pointerId`) + Drag & Drop framework + Undo/Redo đồng bộ SeekBar + lưu `MediaStore` (`IS_PENDING`), **S14** `RecordingService` Started + Bound Foreground Service (`microphone`) + `AudioDeviceCallback` nhận diện phần cứng `RMX3350`, **S15** Compose upload multipart `ProgressRequestBody` + chống đăng trùng `clientId` + đồng thời lưu vào Nhật ký.
- **Video demo chi tiết:** [![Xem video demo Milestone 4 trên YouTube](https://img.shields.io/badge/YouTube-Xem%20video%20demo%20Milestone%204-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=ZYFtP_t0qkY)
  - *Nội dung trong video:* Mở S11 CameraX đổi bộ lọc realtime (*Ấm*, *Đen trắng*) & chạm lấy nét trên camera thật RMX3350 → mở S10 Gallery chuyển album `MomentBoxDemo` chọn/bỏ chọn đổi thứ tự 2 ảnh (`Tiếp (2)`) → S12 Crop khóa tỷ lệ `1:1` + xoay 90° + lật ngang → S13 Editor vẽ nét, Undo/Redo, chỉnh Sáng/Tương phản/Bão hòa & lưu → S15 Compose viết `Calm light in Dalat! #DemoMB #MB1250` + chip quyền riêng tư *Công khai* + bật *Đồng thời lưu vào Nhật ký* → đăng lên đầu Bảng tin & đồng bộ sang Nhật ký → mở S14 Ghi âm bằng micro thật `RMX3350` thử tạm dừng/tiếp tục (`00:04.4 → 00:07.0`).

<table>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m4_camera_filter.png" width="220" alt="S11 CameraX"/><br/><sub><b>S11 · CameraX & Bộ lọc realtime</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m4_gallery.png" width="220" alt="S10 Gallery MediaStore"/><br/><sub><b>S10 · Thư viện `MediaStore`</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m4_crop_ratio.png" width="220" alt="S12 Cắt xoay ảnh"/><br/><sub><b>S12 · Crop `Matrix` khóa tỷ lệ `1:1`</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m4_editor_adjust.png" width="220" alt="S13 Chỉnh sửa ảnh"/><br/><sub><b>S13 · Sticker / Vẽ / Điều chỉnh / Undo</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m4_compose.png" width="220" alt="S15 Tạo bài viết"/><br/><sub><b>S15 · Tạo bài viết & Multipart Upload</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m4_recorder.png" width="220" alt="S14 Ghi âm"/><br/><sub><b>S14 · Ghi âm (`RMX3350` Foreground Service)</b></sub></td>
  </tr>
</table>

---

### Milestone 5 — Realtime Chat, AIDL `:player`, Reminder, Profile, Settings & DevTools (S16 → S23)

- **Phạm vi:** **S16–S17** Socket.IO (`RealtimeSocket`, `CloseAwareWebSocketFactory`, `generation` fence, Direct Reply fallback REST, thích ứng 2 cột `layout-sw600dp`), **S18** `PlayerService` chạy tiến trình riêng `android:process=":player"` giao tiếp AIDL (`oneway` callback, `RemoteCallbackList`, `enforceOwner()`, bắt tay AudioFocus bằng `nonce`), **S19–S20** 5 kênh thông báo & Daily Reminder (`ReminderScheduler` dùng `Mutex`, `EXACT`/`INEXACT` fallback, `ReminderRescheduleReceiver` dùng `goAsync()`, bảo toàn lịch khi đổi ngôn ngữ), **S21** Profile `ViewPager2` + `QuarterBlurTransformation`, **S22–S22b** Dark Mode, đa ngôn ngữ (`vi`/`en`/`ja`), Export JSON (`ExportInstantAdapter`), `LogoutCoordinator` cấp Application, **S23** `DevToolsActivity` & `LeakLabActivity` cách ly 100% trong `src/debug/`.
- **Video demo chi tiết:** [![Xem video demo Milestone 5 trên YouTube](https://img.shields.io/badge/YouTube-Xem%20video%20demo%20Milestone%205-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=TeUrmXBtDQI)
  - *Nội dung trong video:* S16–S17 Chat realtime 2 thiết bị (RMX3350 Minh Anh ↔ AVD Pixel 6a Hà Trang: badge chưa đọc `3 → 4`, trạng thái đã xem `✓✓`, bong bóng báo lỗi `#fail` kèm thử gửi lại) → mở S18 Player từ biểu tượng mic trên nhật ký `Dalat Trip MB1250` phát bản ghi âm qua process riêng `:player` (`AIDL bound · focus=GAIN`, 2 PID độc lập) → mở S21 Profile vuốt 3 tab `ViewPager2` (bài mới đăng M4 hiển thị đầu lưới) → vào S22 Settings bật **Dark Mode**, đổi ngôn ngữ **Tiếng Việt ↔ English ↔ Tiếng Việt**, xuất nhật ký JSON (`momentbox_journal_20261126.json`) → mở **S23 Developer tools** kích hoạt giả lập `401 → refresh → 200`, xem Network Log, trạng thái Socket.IO, Glide cache và Leak Lab.

<table>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m5_chat_list.png" width="220" alt="S16 Danh sách tin nhắn"/><br/><sub><b>S16 · Chat Realtime (Socket.IO)</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m5_chat_room.png" width="220" alt="S17 Phòng chat"/><br/><sub><b>S17 · Phòng chat 2 thiết bị &amp; lỗi `#fail`</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m5_player.png" width="220" alt="S18 Player AIDL"/><br/><sub><b>S18 · Player (`:player` · AIDL bound)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m5_reminder.png" width="220" alt="S20 Nhắc viết nhật ký"/><br/><sub><b>S20 · Nhắc viết nhật ký (Full-screen)</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m5_profile.png" width="220" alt="S21 Trang cá nhân"/><br/><sub><b>S21 · Profile (`ViewPager2` + Blur)</b></sub></td>
    <td align="center"><img src="docs/media/screenshots/m5_settings_dark.png" width="220" alt="S22 Settings Dark Mode"/><br/><sub><b>S22 · Cài đặt (Dark Mode)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/media/screenshots/m5_devtools.png" width="220" alt="S23 DevTools"/><br/><sub><b>S23 · Developer Tools (`src/debug/`)</b></sub></td>
    <td align="center" colspan="2"><img src="docs/media/screenshots/m5_chat_sw600dp.png" width="440" alt="S16+S17 sw600dp 2-pane"/><br/><sub><b>S16 + S17 · Bố cục 2 cột `layout-sw600dp` (Pixel 6a · `960×660dp`)</b></sub></td>
  </tr>
</table>

---

## 4. Kết quả nghiệm thu chi tiết theo Tài liệu BA

Đối chiếu trực tiếp toàn bộ tiêu chí trong [MomentBox_Tai-lieu-BA.docx](MomentBox_Tai-lieu-BA.docx) với mã nguồn hiện tại trên nhánh `main` (cập nhật kiểm chứng ngày **30/11/2026**, bản `v1.0.0 (versionCode 12)` sau commit `3d5ff78`).

### 4.1 Tổng hợp tiến độ 5 Milestone (S01 → S23)

| Milestone | Màn hình | Số tiêu chí BA | Kết quả | Bằng chứng kiểm chứng chính |
|---|---|---:|---|---|
| **M1 · Nền tảng & Xác thực** | S01, S02, S03 | 12 / 12 | ✅ **Đạt 100%** | `LoginViewModelRegressionTest` (6), `DebugLogPrivacyTest` (3), `MentorRotationAndEdgeCaseTest`, đo live `D01–D03`, `K01`, `K02`, `K21`, `K23` trên RMX3350 & Pixel 6a/7a |
| **M2 · Bảng tin & Media** | S04, S04b, S05, S06 | 15 / 15 | ✅ **Đạt 100%** | `FeedDummyJsonRegressionTest` (4), `FeedPostOrderTest` (1), `PostMediaSelectionTest` (2), `PostDetailViewModelTest` (18), `CommentLikeResponseTest` (3), `CommentCountRepositoryTest` (3), `FeedAdapterMediaTest`, `CommentsAdapterTest`, `PostDetailActivityPaginationTest`, `comment-retry.cjs` |
| **M3 · Nhật ký cá nhân** | S07, S07b, S08, S09 | 14 / 14 | ✅ **Đạt 100%** | `JournalRegressionTest` (15), `VoiceAttachmentPlaybackTest` (6), `JournalVoicePlaybackDeviceTest`, `M3JournalDeviceTest`, Lint `DrawAllocation = 0` |
| **M4 · Media & Tạo bài** | S10, S11, S12, S13, S14, S15 | 22 / 22 | ✅ **Đạt 100%** | `CreateMediaRegressionTest` (6), `RecordingServiceDurationTest` (1), `PostRetryTest` (1), `CreateControlsTest`, `ComposeMediaAdapterTest`, `RecordingServiceNotificationTest`, `post-retry.cjs` |
| **M5 · Realtime, IPC & Nền** | S16, S17, S18, S19, S20, S21, S22, S22b, S23 | 33 / 33 | ✅ **Đạt 100%** | `ChatPlayerReminderRegressionTest` (6), `PcmEnvelopeTest` (3), `PlayerFocusPolicyTest` (2), `PlayerQueueTest` (2), `ProfileAvatarUriPolicyTest` (3), `ProfileOfflineLogoutRegressionTest` (10), `ReminderSystemEventTest` (3), `JournalExportCodecTest` (1), `M5PlatformContractTest`, `HistoryLoadingTest`, Release DEX Audit (`0` debug symbol) |
| **Tổng cộng (Mục 6–12 BA)** | **26 màn hình / biến thể** | **96 / 96** | ✅ **100% Đạt** | **100/100 unit test (`2.19s`) · 52/52 mock-server test (`18` suite + `34` smoke) · 44 `@Test` thiết bị · 0 Lint errors · 0 Release debug symbols · 30/30 `D01–D30` live** |

---

### 4.2 Checklist nghiệm thu chi tiết từng màn hình (S01 → S23)

<details>
<summary><b>Milestone 1 — S01 Splash, S02 Onboarding, S03 Đăng nhập (12/12 Đạt · D01–D03, K01–K02, K21, K23)</b></summary>

#### S01 · Splash (`D01`, `K01`, `K23`)
- ✅ **Android 12+ không bị "splash kép"** (`D01`): Dùng `installSplashScreen()` trong [`SplashActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/splash/SplashActivity.kt) kết hợp [`values-v31/themes.xml`](MomentBox_App/app/src/main/res/values-v31/themes.xml) và `setKeepOnScreenCondition` (kiểm chứng trên Realme RMX3350 Android 13 & AVD Pixel 7a API 35).
- ✅ **Back từ màn tiếp theo không quay lại Splash** (`D01`): [`SplashActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/splash/SplashActivity.kt) gọi `finish()` ngay khi điều hướng sang S02 / S03 / S04; đồng thời chặn vào màn chính bằng hộp thoại *Yêu cầu cập nhật* khi `minSupportedVersionCode > versionCode` (`12`) (`K23`).
- ✅ **Đọc `config` và `prefs` song song** (`K01`): `async` + `await` đồng thời trong [`SplashViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/splash/SplashViewModel.kt), thời gian giữ Splash tối thiểu `minDurationMs = 800 ms` (spinner chỉ hiện nếu chờ quá `300 ms`). Số đo thực tế Logcat `MomentBoxSplash` trên Realme RMX3350: `prefs = 20 ms`, `config = 121 ms`, tổng thời gian thực `130 ms < 141 ms` tuần tự.
- ✅ **Mất mạng vẫn vào được app trong tối đa 3 giây** (`K01` lượt 2): Giới hạn `maxDurationMs = 3000 ms` cho `GET /v1/config` và fallback cache cục bộ trong [`ConfigRepository.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/repository/ConfigRepository.kt); khi gỡ `adb reverse` trên Realme, 2 nhánh hoàn tất sau `127 ms` / `162 ms` (tổng `164 ms < 289 ms` tuần tự) và vào thẳng màn đích `≤ 3 s`.

#### S02 · Onboarding (`D02`, `K02`)
- ✅ **Dùng `ViewPager` + `PagerAdapter` tự viết** (`D02`, đối chiếu với `ViewPager2` ở S21): Triển khai 3 trang tại [`OnboardingActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/onboarding/OnboardingActivity.kt) và [`OnboardingPagerAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/onboarding/OnboardingPagerAdapter.kt) ([ảnh `m1_onboarding.png`](docs/media/screenshots/m1_onboarding.png)).
- ✅ **Indicator chạy theo ngón tay (`positionOffset`)** (`D02`): Custom view [`PageIndicatorView.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/ui/PageIndicatorView.kt) tự vẽ Canvas, nội suy mượt bề rộng viên thuốc từ `8dp ↔ 24dp` theo từng khung `onPageScrolled`.
- ✅ **Đổi ngôn ngữ vẫn giữ trang đang xem** (`D02`): Dùng chung [`LanguageDialogFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/language/LanguageDialogFragment.kt) (`AppCompatDelegate.setApplicationLocales`), chuyển `Tiếng Việt → English → Tiếng Việt` tại trang 2 vẫn giữ nguyên trang 2 sau khi recreate Activity.
- ✅ **Bỏ qua hoặc hoàn tất đều không hiện lại S02 ở lần mở sau** (`D02`, `K02`): Lưu cờ `onboarding_done = true` vào [`SettingsDataStore.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/prefs/SettingsDataStore.kt); xác nhận bấm *Bỏ qua* ở trang 1 đi thẳng S03 và lần mở nguội kế tiếp đi thẳng `S01 → S03`.

#### S03 · Đăng nhập (`D03`, `K02`, `K21`)
- ✅ **Sai định dạng báo lỗi inline; sai mật khẩu hiện thông báo theo ngôn ngữ app** (`D03`, `K19`): Validate tại chỗ không phát sinh request khi mật khẩu `< 6` ký tự; [`LanguageInterceptor.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/network/LanguageInterceptor.kt) gắn `Accept-Language: vi|en|ja` và [`SafeApiCall.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/network/SafeApiCall.kt) parse `errorBody()` (`401 INVALID_CREDENTIALS`, kiểm chứng trong [`smoke.js`](mock-server/test/smoke.js)).
- ✅ **Bấm Đăng nhập liên tục (double-tap) chỉ gửi đúng 1 request** (`K02`): Chặn 2 lớp bằng `btnLogin.isEnabled = false` trong [`AuthActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/auth/AuthActivity.kt) và khóa `loginJob?.isActive` trong [`LoginViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/auth/LoginViewModel.kt) — xác minh trên AVD Pixel 7a chỉ phát sinh **1** socket `POST /v1/auth/login` ([ảnh `m1_login.png`](docs/media/screenshots/m1_login.png)).
- ✅ **Xoay màn hình giữ nguyên email đang gõ, trạng thái loading và không rò mật khẩu** (`K02`): Quản lý qua [`LoginViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/auth/LoginViewModel.kt) + `SavedStateHandle`, lưu `KEY_PASSWORD_VISIBLE` và đặt `android:saveEnabled="false"` trên ô mật khẩu ([`MentorRotationAndEdgeCaseTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/MentorRotationAndEdgeCaseTest.kt)).
- ✅ **Unit test `LoginViewModel` & đồng bộ `TokenAuthenticator`** (`K21`): **6/6 PASS** (`0.124s`) trong [`LoginViewModelRegressionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/auth/LoginViewModelRegressionTest.kt) (bao gồm MB Server & DummyJSON); [`TokenAuthenticator.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/network/TokenAuthenticator.kt) khóa đồng bộ để nhiều request `401` song song chỉ gọi `POST /v1/auth/refresh` đúng **1 lần**.

</details>

<details>
<summary><b>Milestone 2 — S04, S04b Bảng tin, S05 Chi tiết bài viết, S06 Video Player (15/15 Đạt · D04–D07, K03–K05, K26)</b></summary>

#### S04 · Bảng tin (`D04`, `K03`)
- ✅ **Cuộn danh sách dài mượt, tái sử dụng ViewHolder & xử lý chuẩn bài mixed-media** (`D04`, `K03`): [`FeedAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/feed/adapter/FeedAdapter.kt) dùng `ListAdapter` + `DiffUtil` với **7 `viewType`** (`STORY_BAR`, `POST_PHOTO`, `POST_VIDEO`, `POST_VOICE`, `POST_TEXT`, `SUGGESTIONS`, `LOADING_FOOTER`), `0` lệnh `notifyDataSetChanged()`, chọn đúng media hiển thị cho bài hỗn hợp ảnh + video/thoại ([`PostMediaSelectionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/feed/PostMediaSelectionTest.kt) **2/2 PASS**, [`FeedAdapterMediaTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/feature/feed/adapter/FeedAdapterMediaTest.kt), [`FeedPostOrderTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/feed/FeedPostOrderTest.kt) **1/1 PASS**, [`FeedDummyJsonRegressionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/feed/FeedDummyJsonRegressionTest.kt) **4/4 PASS**).
- ✅ **Thích bài chỉ cập nhật nút tim (payload), ảnh không nháy & tự hoàn tác khi lỗi mạng** (`D04`, `K03`): Ghi đè `getChangePayload()` và `onBindViewHolder(holder, position, payloads)` trong [`FeedAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/feed/adapter/FeedAdapter.kt); rollback trạng thái optimistic khi `POST /v1/posts/{id}/like` thất bại ([ảnh `m2_feed.png`](docs/media/screenshots/m2_feed.png)).
- ✅ **Giữ vị trí cuộn ngang của Story & Gợi ý khi cuộn dọc** (`D04`, `K03`): Lưu/khôi phục `LayoutManager.onSaveInstanceState()` theo từng hàng và chia sẻ chung `RecycledViewPool` cho [`StoriesAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/feed/adapter/StoriesAdapter.kt), [`SuggestionsAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/feed/adapter/SuggestionsAdapter.kt) và [`PhotoAlbumAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/feed/adapter/PhotoAlbumAdapter.kt).
- ✅ **Chuyển tab rồi quay lại giữ nguyên vị trí cuộn** (`D04`): [`MainActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/MainActivity.kt) điều phối 4 Fragment bằng `supportFragmentManager` (`add/show/hide`) và bảo toàn `KEY_ACTIVE_TAB_TAG` qua xoay màn hình.

#### S04b · Bảng tin — Media inline (`D05`, `K03`)
- ✅ **Cùng lúc tối đa 1 `ExoPlayer` và 1 `MediaPlayer`** (`D05`): Quản lý tập trung qua [`FeedVideoPlayerManager.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/media/FeedVideoPlayerManager.kt) và [`VoicePlayerManager.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/media/VoicePlayerManager.kt) (hỗ trợ tua waveform và đổi tốc độ `1x / 1.5x / 2x`).
- ✅ **Video cuộn khuất khỏi màn hình tự dừng; cuộn quay lại phát tiếp đúng mốc** (`D05`, `K03`): Đo tỉ lệ hiển thị thực trên viewport trong [`FeedFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/feed/FeedFragment.kt), lưu mốc phát theo `postId` và tôn trọng chế độ *Tự động phát video* (`Luôn phát / Chỉ Wi-Fi / Không bao giờ`).
- ✅ **Bật tiếng video khi bài thoại đang phát → bài thoại tự dừng** (`D05`): Điều phối AudioFocus thống nhất qua [`AndroidPlaybackAudio.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/media/AndroidPlaybackAudio.kt) và `handleAudioFocus = true`.
- ✅ **Thoát màn hình giải phóng sạch tài nguyên, không leak player**: Thu hồi player theo lifecycle của [`FeedFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/feed/FeedFragment.kt); kiểm chứng thực tế trên Realme RMX3350 đạt **`0 APPLICATION LEAKS`** trên LeakCanary.

#### S05 · Chi tiết bài viết & Bình luận (`D06`, `K04`, `K26`)
- ✅ **Thích/lưu ở S05 và thích bình luận gốc/phản hồi đồng bộ tức thì với S04** (`D06`): Chia sẻ reactive state trong [`FeedRepositoryImpl.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/repository/FeedRepositoryImpl.kt), hỗ trợ thả tim cả bình luận phản hồi và đồng bộ tổng số bình luận ([`CommentLikeResponseTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/CommentLikeResponseTest.kt) **3/3 PASS**, [`CommentCountRepositoryTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/CommentCountRepositoryTest.kt) **3/3 PASS**, [`CommentsAdapterTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/feature/postdetail/CommentsAdapterTest.kt), [`PostHeaderAdapterTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/feature/postdetail/PostHeaderAdapterTest.kt)).
- ✅ **Đủ 2 bố cục so sánh Layout A (`NestedScrollView`) vs Layout B (`ConcatAdapter`)** (`K04`): Chuyển đổi qua `EXTRA_LAYOUT_VERSION=A|B` trên deep link `momentbox://post/{id}` tại [`PostDetailActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/postdetail/PostDetailActivity.kt) ([`activity_post_detail_a.xml`](MomentBox_App/app/src/main/res/layout/activity_post_detail_a.xml) vs [`activity_post_detail_b.xml`](MomentBox_App/app/src/main/res/layout/activity_post_detail_b.xml)); bản mặc định B chỉ bind các bình luận nằm trong khung nhìn ([ảnh `m2_post_detail.png`](docs/media/screenshots/m2_post_detail.png)).
- ✅ **Phân trang `20` bình luận/trang, phản hồi theo nhánh, khóa bình luận & chống gửi trùng** (`D06`, `K04`, `K26`): Xử lý trong [`PostDetailViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/postdetail/PostDetailViewModel.kt) và [`CommentsAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/postdetail/CommentsAdapter.kt) (`mergeServerPage` chống race condition, tôn trọng `allowComments = false` ở `K26`, idempotent retry bằng `clientId` — kiểm thử bởi [`PostDetailViewModelTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/postdetail/PostDetailViewModelTest.kt) **18/18 PASS**, [`PostDetailActivityPaginationTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/feature/postdetail/PostDetailActivityPaginationTest.kt) và [`comment-retry.cjs`](mock-server/test/comment-retry.cjs)).

#### S06 · Trình phát video toàn màn hình (`D07`, `K05`)
- ✅ **Xoay màn hình giữ nguyên mốc phát & tốc độ (`1.5x`), bàn giao mượt về Feed** (`D07`): Bảo toàn `position`, `playWhenReady`, `speed` qua [`VideoPlaybackViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/videoplayer/VideoPlaybackViewModel.kt) + `SavedStateHandle`, hỗ trợ double-tap tua `±10 s`, khóa điều khiển, Replay khi `STATE_ENDED` và trả vị trí phát về S04 khi Back ([`VideoPlayerActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/videoplayer/VideoPlayerActivity.kt)).
- ✅ **Phát chuẩn cả MP4 và HLS (`.m3u8`) kèm phục hồi khi mất mạng** (`K05`): Tích hợp `media3-exoplayer` + `media3-exoplayer-hls` `1.5.1`.
- ✅ **Rút tai nghe hoặc có cuộc gọi tự động tạm dừng** (`K05`): Bật `handleAudioFocus = true` và `setHandleAudioBecomingNoisy(true)`.
- ✅ **Có `layout-land` riêng, không dùng `android:configChanges`** (`D07`): Bố cục ngang riêng tại [`layout-land/activity_video_player.xml`](MomentBox_App/app/src/main/res/layout-land/activity_video_player.xml) ([ảnh `m2_video_landscape.png`](docs/media/screenshots/m2_video_landscape.png)).

</details>

<details>
<summary><b>Milestone 3 — S07, S07b Nhật ký, S08 Viết nhật ký, S09 Thống kê (14/14 Đạt · D08–D12, K06–K08, K22, K24–K25)</b></summary>

#### S07 · Nhật ký cá nhân (`D08`, `D11`, `K06`, `K24`)
- ✅ **Lịch tính đúng thứ đầu tháng (`1/10/2026` là Thứ Năm), năm nhuận, ngày nhiều bài & chặn ngày tương lai** (`D08`, `K06`): [`MoodCalendarView.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/view/MoodCalendarView.kt) tự vẽ Canvas + `onSaveInstanceState`; ngày có ≥ 2 bài lấy màu cảm xúc theo bài mới nhất, chạm ngày trống quá khứ mở S08 đúng ngày đó ([`JournalRegressionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/journal/JournalRegressionTest.kt) **15/15 PASS**, [`M3JournalDeviceTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/M3JournalDeviceTest.kt), [ảnh `m3_journal_calendar.png`](docs/media/screenshots/m3_journal_calendar.png)).
- ✅ **Thêm/sửa/ghim/xóa cập nhật tức thì qua Room `Flow` hoàn toàn offline** (`D08`, `D11`, `K24`): [`JournalFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/tabs/JournalFragment.kt) và [`JournalViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/JournalViewModel.kt) quan sát reactive stream từ [`JournalDao.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/db/JournalDao.kt) (nhóm bài `is_pinned = 1` luôn ghim trên đầu).
- ✅ **Hoàn tác xóa trong đúng `5 giây` (`UNDO_MS = 5000L`)** (`D11`): Đánh dấu xóa mềm `deleted_at` + Snackbar *Hoàn tác*; [`JournalDeletionScheduler.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/repository/JournalDeletionScheduler.kt) chỉ xóa cứng bản ghi và tệp đính kèm sau khi hết hạn `5000 ms`.
- ✅ **Tìm kiếm toàn văn `FTS4` & lọc/sắp xếp bằng SQL** (`D08`, `K06`): Đối chiếu trực tiếp trên Database Inspector với bộ mẫu `BA-M3-demo` (**24 bài / 23 ngày / 5 cảm xúc / 2 ghim / 4 bài ảnh / 3 bài ghi âm / 1 bài có cả hai**).

#### S07b · Lọc & sắp xếp BottomSheet (`D09`, `K06`)
- ✅ **Xoay màn hình khi chưa bấm Áp dụng vẫn giữ nguyên lựa chọn** (`K06`): Bảo toàn trạng thái cảm xúc, khoảng ngày, tệp đính kèm và kiểu nhóm trong [`JournalFilterBottomSheetDialogFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/filter/JournalFilterBottomSheetDialogFragment.kt) ([`MentorRotationAndEdgeCaseTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/MentorRotationAndEdgeCaseTest.kt)).
- ✅ **Số đếm xem trước trên nút `Áp dụng · X kết quả` khớp tuyệt đối số bài thực tế** (`D09`, `K06`): Chạy `SELECT COUNT(*)` trực tiếp trong [`JournalDao.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/db/JournalDao.kt) và trả kết quả qua `Fragment Result API` (trên bộ mẫu 24 bài: *Có ảnh* = **4**, *Có ảnh + Có ghi âm* = **1**).
- ✅ **Toàn bộ lọc và sắp xếp thực thi trong SQLite/Room**: Không tải toàn bộ bảng lên RAM để lọc thủ công.

#### S08 · Viết & sửa nhật ký (`D10`, `D18`, `K07`, `K25`)
- ✅ **Tự lưu nháp sau `2 giây` dừng gõ & khôi phục sau Process Death** (`D10`, `K07`): Lưu JSON nháp vào [`JournalDataStore.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/prefs/JournalDataStore.kt); khi giết tiến trình (`am kill`) rồi mở lại [`JournalEditorActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/editor/JournalEditorActivity.kt), hộp thoại *Khôi phục bản nháp* trả lại đầy đủ tiêu đề, nội dung, cảm xúc, thẻ và đính kèm (chặn lưu khi bài trống hoặc chưa chọn cảm xúc).
- ✅ **Âm thanh nền lặp mượt bằng `AudioTrack MODE_STREAM` & phát thử ghi âm chuẩn tiến độ** (`D18`, `K25`): [`AmbientAudioController.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/editor/AmbientAudioController.kt) đọc WAV PCM 16-bit `22050 Hz` theo khối trên `Dispatchers.IO` (*Tiếng mưa* / *Tiếng biển*, tự tắt khi rời S08); phát đính kèm thoại kiểm chứng bởi [`VoiceAttachmentPlaybackTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/journal/VoiceAttachmentPlaybackTest.kt) (**6/6 PASS**) và [`JournalVoicePlaybackDeviceTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/JournalVoicePlaybackDeviceTest.kt) ([ảnh `m3_journal_editor.png`](docs/media/screenshots/m3_journal_editor.png)).
- ✅ **Lưu nguyên tử trong một `@Transaction`**: Ghi đồng bộ 3 bảng `journal_entries`, `journal_attachments`, `journal_tags` tại [`JournalRepositoryImpl.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/repository/JournalRepositoryImpl.kt).
- ✅ **Xóa ảnh gốc ngoài Gallery không làm mất ảnh trong Nhật ký** (`K07`): Sao chép tệp vào bộ nhớ riêng `filesDir/journal/` thay vì giữ `content://` URI tạm thời.

#### S09 · Thống kê nhật ký (`D12`, `K08`)
- ✅ **Tính chuẩn chuỗi ngày liên tiếp qua ngày trống, giao tháng & giao năm** (`D12`, `K08`): Thuần Kotlin trong [`JournalStatsCalculator.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/stats/JournalStatsCalculator.kt) (nhiều bài/ngày tính 1 ngày chuỗi; kiểm thử **15/15 PASS** trong `0.108s` tại [`JournalRegressionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/journal/JournalRegressionTest.kt)).
- ✅ **Hai biểu đồ tự vẽ bằng Canvas, đạt `0 DrawAllocation`** (`D12`): [`DonutChartView.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/view/DonutChartView.kt) (chạm từng cung xem số bài & %) và [`LineChartView.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/view/LineChartView.kt) — xác nhận **0** cảnh báo `DrawAllocation` trong báo cáo `:app:lintDebug` ([ảnh `m3_journal_stats.png`](docs/media/screenshots/m3_journal_stats.png)).
- ✅ **Đổi kỳ Tuần / Tháng / Năm phản hồi `< 300 ms` trên `Dispatchers.Default`** (`K08`): [`JournalStatsViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/journal/stats/JournalStatsViewModel.kt) dùng `getStatsSnapshot()` kết hợp `requestRevision` khử kết quả cũ khi chuyển tab liên tục.

</details>

<details>
<summary><b>Milestone 4 — S10 Gallery, S11 CameraX, S12 Crop, S13 Editor, S14 Ghi âm, S15 Đăng bài (22/22 Đạt · D13–D18, K09–K12, K26)</b></summary>

#### S10 · Chọn ảnh & video — `MediaStore` (`D13`, `K09`)
- ✅ **Phân nhánh quyền chuẩn theo API (≤ 32, 33, 34+ chọn một phần)** (`K09`): [`GalleryFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/gallery/GalleryFragment.kt) hiển thị thanh trạng thái quyền một phần + nút *Quản lý* khi chỉ cấp `READ_MEDIA_VISUAL_USER_SELECTED`.
- ✅ **Tự viết trên `ContentResolver` + `MediaStore`, giới hạn `10` mục & chặn video `> 60 giây`** (`D13`, `K09`): [`MediaSelection.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/create/MediaSelection.kt) đánh lại số thứ tự tức thì khi bỏ/chọn lại (`maxItems = 10`, video hợp lệ `1..60_000 ms`) ([ảnh `m4_gallery.png`](docs/media/screenshots/m4_gallery.png)).
- ✅ **Tự làm mới khi chụp thêm ảnh mới**: `ContentObserver` bọc trong `callbackFlow` + `awaitClose { unregisterContentObserver }` tại [`MediaStoreRepository.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/mediastore/MediaStoreRepository.kt).
- ✅ **Cuộn thư viện `1.000+` ảnh mượt, không OOM** (`K09`): Phân trang `60` mục/lần trong [`GalleryViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/gallery/GalleryViewModel.kt), nạp Glide thumbnail `override(240)` kèm `ObjectKey(DATE_MODIFIED)`.

#### S11 · Máy ảnh `CameraX` (`D14`, `K10`)
- ✅ **Bộ lọc thời gian thực tái sử dụng Bitmap (`≥ 15 fps`), giới hạn quay video `60 giây`** (`D14`, `K10`): [`RgbaAnalyzer.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/camera/RgbaAnalyzer.kt) (`STRATEGY_KEEP_ONLY_LATEST`, `RGBA_8888`, khung `1280×720` / `960×720`) + `ColorMatrix` trong [`PhotoFilters.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/camera/PhotoFilters.kt); quay video đặt `MAX_VIDEO_DURATION_MS = 60_000L` tại [`CameraFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/camera/CameraFragment.kt) ([ảnh `m4_camera_filter.png`](docs/media/screenshots/m4_camera_filter.png)).
- ✅ **Ảnh chụp giữ chuẩn hướng EXIF và đúng bộ lọc đã chọn** (`D14`): Giải mã hướng EXIF và áp cùng `ColorMatrix` lên ảnh chụp thực thay vì chụp màn hình preview.
- ✅ **Chạm lấy nét, chụm 2 ngón zoom, hẹn giờ chụp (`3s`/`10s`) & có `layout-land` riêng** (`D14`): `ScaleGestureDetector` + `FocusMeteringAction` + bố cục [`layout-land/fragment_camera.xml`](MomentBox_App/app/src/main/res/layout-land/fragment_camera.xml).
- ✅ **`AudioTrack MODE_STATIC` nạp 1 lần và `release()` khi rời màn**: [`StaticPcmSound.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/media/StaticPcmSound.kt) phát `sfx-shutter.wav` & `sfx-tick.wav` (kiểm chứng trên thiết bị qua [`MentorRotationAndEdgeCaseTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/MentorRotationAndEdgeCaseTest.kt)).

#### S12 · Cắt & xoay ảnh (`D15`, `K10`)
- ✅ **Cắt đúng vùng chọn kể cả xoay `90°` / lật ngang & khóa tỷ lệ (`1:1`, `4:5`, `16:9`, `3:4`)** (`D15`): Ánh xạ tọa độ bằng ma trận nghịch đảo (`Matrix.invert`) trong [`CropMath.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/crop/CropMath.kt) và [`CropFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/crop/CropFragment.kt), không sinh viền thừa ([ảnh `m4_crop_ratio.png`](docs/media/screenshots/m4_crop_ratio.png)).
- ✅ **Xử lý ảnh lớn `12 MP` không OOM** (`K10`): [`OwnedImageFiles.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/media/OwnedImageFiles.kt) đọc `inJustDecodeBounds` trước và tính `inSampleSize` giới hạn cạnh dài `MAX_DECODE_SIDE = 2048 px`.
- ✅ **`CropOverlayView` giữ nguyên khung cắt khi xoay màn hình** (`K10`): Lưu/khôi phục state trong [`CropOverlayView.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/crop/CropOverlayView.kt) kèm [`layout-land/fragment_crop.xml`](MomentBox_App/app/src/main/res/layout-land/fragment_crop.xml).

#### S13 · Chỉnh sửa ảnh (`D16`, `K10`)
- ✅ **Phóng to / xoay Sticker 2 ngón không bị nhảy khi nhấc 1 ngón** (`D16`, `K10`): [`StickerCanvasView.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/editor/StickerCanvasView.kt) bám theo `pointerId` trên `ACTION_POINTER_DOWN`/`UP` và tính góc bằng `atan2`.
- ✅ **Kéo thả Sticker từ khay bằng Android Drag & Drop framework** (`D16`): `View.startDragAndDrop()` + `OnDragListener` trong [`PhotoEditorFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/editor/PhotoEditorFragment.kt) ([`CreateControlsTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/CreateControlsTest.kt)).
- ✅ **Xuất JPEG vào album `Pictures/MomentBox` đúng vị trí mọi lớp** (`D16`): [`GalleryExporter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/mediastore/GalleryExporter.kt) dùng cờ `IS_PENDING` trên API 29+ và `MediaScannerConnection.scanFile` (`suspendCoroutine`) trên API ≤ 28 ([ảnh `m4_editor_adjust.png`](docs/media/screenshots/m4_editor_adjust.png)).
- ✅ **Undo / Redo tối đa `30` bước đồng bộ cả nét vẽ, chữ, sticker và thanh SeekBar** (`D16`): [`EditorHistory.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/editor/EditorHistory.kt) chỉ lưu command model gọn nhẹ — kiểm thử **6/6 PASS** trong [`CreateMediaRegressionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/create/CreateMediaRegressionTest.kt).

#### S14 · Ghi âm giọng nói (`D18`, `K11`)
- ✅ **Khóa màn hình vẫn ghi nền ổn định, thông báo đếm giờ mượt & tự dừng ở `05:00` (`300_000 ms`)** (`D18`, `K11`): [`RecordingService.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/recorder/RecordingService.kt) (`foregroundServiceType="microphone"`) + [`RecorderClock.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/recorder/RecorderClock.kt), chống giật thông báo khi cập nhật biên độ sóng âm ([`RecordingServiceDurationTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/recorder/RecordingServiceDurationTest.kt) **1/1 PASS**, [`RecordingServiceNotificationTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/feature/recorder/RecordingServiceNotificationTest.kt)).
- ✅ **Mất AudioFocus tự động tạm dừng** (`K11`): Yêu cầu `AUDIOFOCUS_GAIN_TRANSIENT_EXCLUSIVE` và chuyển sang `PAUSED` khi có cuộc gọi hoặc nguồn phát khác chiếm quyền.
- ✅ **Xoay màn hình hoặc đóng Activity không làm ngắt phiên ghi** (`K11`): Kết hợp Started + Bound Service giữa [`RecorderActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/recorder/RecorderActivity.kt) và [`RecordingRecoveryStore.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/recorder/RecordingRecoveryStore.kt).
- ✅ **Tương thích Android 14+ & hiển thị tên phần cứng micro thực tế**: Khai báo `FOREGROUND_SERVICE_MICROPHONE` và lắng nghe `AudioDeviceCallback` (nhận diện đúng `RMX3350` trong [ảnh `m4_recorder.png`](docs/media/screenshots/m4_recorder.png)).

#### S15 · Tạo bài viết (`D17`, `K12`, `K26`)
- ✅ **Tiến trình upload `%` byte thật, hủy giữa chừng sạch dữ liệu & khôi phục nháp** (`K12`): [`ProgressRequestBody.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/network/ProgressRequestBody.kt) + [`PostDraftStore.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/prefs/PostDraftStore.kt); chống nhân bản bài khi mạng chập chờn bằng UUID `clientId` ([`PostRetryTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/PostRetryTest.kt) **1/1 PASS**, [`post-retry.cjs`](mock-server/test/post-retry.cjs)).
- ✅ **Kéo thả đổi thứ tự ảnh khớp 100% thứ tự hiển thị trên Feed** (`D17`): [`ComposeMediaAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/compose/ComposeMediaAdapter.kt) dùng `DiffUtil` + `ItemTouchHelper` ([`ComposeMediaAdapterTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/feature/compose/ComposeMediaAdapterTest.kt), [ảnh `m4_compose.png`](docs/media/screenshots/m4_compose.png)).
- ✅ **Chèn ngay đầu Bảng tin, hỗ trợ tắt bình luận & đồng thời lưu vào Nhật ký** (`D17`, `K26`): Xử lý tại [`ComposeFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/compose/ComposeFragment.kt) và [`ComposeViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/compose/ComposeViewModel.kt).

</details>

<details>
<summary><b>Milestone 5 — S16–S23 Chat Realtime, Player :player AIDL, Reminder, Profile, Settings, DevTools (33/33 Đạt · D19–D30, K13–K22, K24–K25)</b></summary>

#### S16 · Danh sách tin nhắn (`D19`, `K13`, `K24`)
- ✅ **Offline-first trên Room**: Mở khi mất mạng vẫn đọc được hội thoại từ [`ChatDao.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/data/local/db/ChatDao.kt), tự đồng bộ lại khi [`SocketManager.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/realtime/SocketManager.kt) kết nối (`K24`).
- ✅ **Tin mới nhảy lên đầu, badge chưa đọc tăng/xóa chuẩn mà không reload cả list** (`D19`): Sắp xếp `updated_at DESC` + `DiffUtil` trong [`ChatAdapter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/ChatAdapter.kt) và [`ChatListViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/ChatListViewModel.kt) ([ảnh `m5_chat_list.png`](docs/media/screenshots/m5_chat_list.png)).
- ✅ **Cập nhật trạng thái Online / Offline thời gian thực (`< 2 giây`)** (`K13`): Xử lý `presence:update` trong [`ChatPresence.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/ChatPresence.kt), có peer cô lập [`m5-presence-host.cjs`](mock-server/test/m5-presence-host.cjs) để đo độ trễ.
- ✅ **Sự kiện Socket bọc `callbackFlow`, gỡ đúng listener & chặn rò rỉ phiên**: [`ChatRuntime.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/realtime/ChatRuntime.kt) gắn `generation` fence (`ScopedChatEvent`) đảm bảo gói tin trễ của tài khoản cũ không ghi nhầm vào Room.

#### S17 · Phòng chat hai chiều (`D20`, `D21`, `K13`, `K14`)
- ✅ **Timeout ACK `5 giây`, báo lỗi `#fail`, gửi lại idempotent cùng `clientId` & vẽ waveform PCM thật** (`D20`, `D21`, `K14`): Xử lý trong [`ChatRoomViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/ChatRoomViewModel.kt), trích xuất biên độ sóng âm `30` cột bằng [`PcmEnvelope.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/media/PcmEnvelope.kt) và chuẩn hóa URL media chéo host (`127.0.0.1` ↔ `10.0.2.2`) khi chat 2 máy ([`ChatPlayerReminderRegressionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/chat/ChatPlayerReminderRegressionTest.kt) **6/6 PASS**, [`PcmEnvelopeTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/core/media/PcmEnvelopeTest.kt) **3/3 PASS**, [`m5-send.cjs`](mock-server/test/m5-send.cjs), [ảnh `m5_chat_room.png`](docs/media/screenshots/m5_chat_room.png)).
- ✅ **Banner kết nối đếm số lần thử (`SocketTuning`: tối đa `5` lần, backoff `1–5 s`) & lấy bù tin bị lỡ** (`K14`): Đồng bộ qua [`SocketUi.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/SocketUi.kt) và bù lịch sử phân trang cursor không giật vị trí đọc ([`HistoryLoadingTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/HistoryLoadingTest.kt)).
- ✅ **Mở từ thông báo khi đang đứng sẵn trong phòng không tạo Activity mới**: [`ChatActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/ChatActivity.kt) đặt `launchMode="singleTop"` và nhận lại phòng qua `onNewIntent`.
- ✅ **Ra/vào phòng nhiều lần hoặc vuốt trái hủy ghi âm nhanh không sinh tin trùng**: Quản lý collector theo `viewLifecycleOwner` trong [`ChatRoomFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/ChatRoomFragment.kt) và [`QuickChatRecorder.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/chat/QuickChatRecorder.kt) (`D20`).
- ✅ **Giao diện 2 cột tự động trên màn hình rộng `sw600dp`** (`K13`): Triển khai tại [`layout-sw600dp/fragment_chat.xml`](MomentBox_App/app/src/main/res/layout-sw600dp/fragment_chat.xml) và [`layout-sw600dp/activity_chat.xml`](MomentBox_App/app/src/main/res/layout-sw600dp/activity_chat.xml) ([ảnh `m5_chat_sw600dp.png`](docs/media/screenshots/m5_chat_sw600dp.png) ở kích thước `960×660dp`).

#### S18 · Trình phát âm thanh nền `:player` + AIDL (`D22`, `K15`, `K25`)
- ✅ **Chạy tiến trình độc lập `android:process=":player"`, giết UI chính nhạc vẫn phát** (`D22`, `K15`): Khai báo **5 hợp đồng AIDL** ([`IPlayerService.aidl`](MomentBox_App/app/src/main/aidl/com/ntq/training/momentbox/feature/player/IPlayerService.aidl), [`IPlayerCallback.aidl`](MomentBox_App/app/src/main/aidl/com/ntq/training/momentbox/feature/player/IPlayerCallback.aidl)...), [`PlayerService.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/player/PlayerService.kt) kiểm tra UID bằng `enforceOwner()`, phát sự kiện qua `RemoteCallbackList` + `oneway` callback ([`M5PlatformContractTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/M5PlatformContractTest.kt), [ảnh `m5_player.png`](docs/media/screenshots/m5_player.png)).
- ✅ **Thoát rồi mở lại S18 đồng bộ tức thì hàng đợi, tốc độ & hẹn giờ tắt** (`D22`, `K15`): [`PlayerActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/player/PlayerActivity.kt) kết nối qua [`PlayerClient.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/player/PlayerClient.kt) lấy `getState()`, hỗ trợ sắp xếp [`PlayerQueue.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/player/PlayerQueue.kt) ([`PlayerQueueTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/player/PlayerQueueTest.kt) **2/2 PASS**) và [`layout-land/activity_player.xml`](MomentBox_App/app/src/main/res/layout-land/activity_player.xml).
- ✅ **Rút tai nghe / cuộc gọi đến tự dừng và khôi phục đúng chính sách AudioFocus** (`K15`, `K25`): `NoisyReceiver` (`RECEIVER_NOT_EXPORTED`) + [`PlayerFocusPolicy.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/player/PlayerFocusPolicy.kt) + bắt tay `nonce` liên tiến trình tại [`PlayerAudioBridge.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/player/PlayerAudioBridge.kt) ([`PlayerFocusPolicyTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/player/PlayerFocusPolicyTest.kt) **2/2 PASS**).
- ✅ **Tương thích Android 8 → 16 (API 26–36)**: `MediaSession`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` và đồng bộ ngôn ngữ sang tiến trình `:player`.

#### S19 · Thông báo hệ thống (`D23`, `K16`)
- ✅ **Đủ 5 kênh thông báo & xử lý chuẩn quyền `POST_NOTIFICATIONS` trên Android 13+** (`K16`): Khởi tạo `playback`, `recording`, `chat`, `upload`, `reminder` trong [`NotificationChannels.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/notification/NotificationChannels.kt) kèm [`NotificationPermissionDialog.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/notification/NotificationPermissionDialog.kt) (từ chối quyền không crash).
- ✅ **Trả lời trực tiếp (Direct Reply) & nút *Đã đọc* ngay trên thanh thông báo** (`D23`, `K16`): [`ChatActionReceiver.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/notification/ChatActionReceiver.kt) (`exported="false"`) gọi [`NotificationReplySender.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/notification/NotificationReplySender.kt) — ưu tiên Socket ACK trong `1500 ms`, nếu quá hạn tự fallback sang REST `POST /v1/conversations/{id}/messages` cùng `clientId`.
- ✅ **Chạm thông báo khi app đã tắt mở đúng phòng chat, bấm Back về `MainActivity`** (`D23`, `K16`): Dựng chuỗi điều hướng bằng `TaskStackBuilder` trong [`ChatNotifications.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/notification/ChatNotifications.kt).

#### S20 · Nhắc viết nhật ký toàn màn hình (`D24`, `D25`, `K17`, `K18`)
- ✅ **Bật sáng màn khóa đúng giờ, chọn emoji điền sẵn cảm xúc & nút *Viết ngay* giữ trống cảm xúc** (`D24`, `K17`, `K18`): [`ReminderScheduler.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/reminder/ReminderScheduler.kt) khóa tuần tự bằng `Mutex` (tự hạ cấp `INEXACT` nếu thiếu `SCHEDULE_EXACT_ALARM` và fallback thông báo chuẩn nếu tắt `canUseFullScreenIntent()` trên Android 14+); kiểm chứng bằng [`ReminderNotificationDeviceTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/ReminderNotificationDeviceTest.kt), [`ReminderWriteMoodDeviceTest.kt`](MomentBox_App/app/src/androidTest/java/com/ntq/training/momentbox/ReminderWriteMoodDeviceTest.kt) và thực nghiệm `D24` ([ảnh `m5_reminder.png`](docs/media/screenshots/m5_reminder.png)).
- ✅ **Hoãn `10 phút`, bỏ qua hôm nay & khôi phục lịch sau khi khởi động lại máy / đổi múi giờ** (`K17`): [`ReminderRescheduleReceiver.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/reminder/ReminderRescheduleReceiver.kt) xử lý `BOOT_COMPLETED`, `TIME_SET`, `TIMEZONE_CHANGED`, `MY_PACKAGE_REPLACED` với `goAsync()` ([`ReminderSystemEventTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/reminder/ReminderSystemEventTest.kt) **3/3 PASS**).
- ✅ **Không để lại thẻ rác trong Recents**: [`ReminderActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/reminder/ReminderActivity.kt) cấu hình `launchMode="singleInstance"`, `excludeFromRecents="true"` và `taskAffinity` riêng (`K17`).
- ✅ **Tự động bỏ qua lời nhắc nếu trong ngày đã viết nhật ký** (`D25`): [`ReminderAlarmReceiver.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/reminder/ReminderAlarmReceiver.kt) kiểm tra Room trước khi kích hoạt [`ReminderRingingService.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/reminder/ReminderRingingService.kt) và tự dời lịch sang ngày kế tiếp.

#### S21 · Trang cá nhân (`D26`, `K19`)
- ✅ **Dùng `ViewPager2` + `FragmentStateAdapter(this)` (`childFragmentManager`) & hỗ trợ deep link `momentbox://user/{id}`** (`D26`): Quản lý 3 tab (*Bài viết*, *Video*, *Đã lưu*) tại [`ProfileFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/tabs/ProfileFragment.kt), [`ProfileActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/profile/ProfileActivity.kt) và [`ProfileLinkActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/profile/ProfileLinkActivity.kt) ([ảnh `m5_profile.png`](docs/media/screenshots/m5_profile.png)).
- ✅ **Đổi ảnh đại diện cập nhật tức thì trên cả S21 & Bảng tin S04, kiểm chặt URI đầu vào** (`D26`): Bỏ cache cũ bằng Glide `ObjectKey` sau ACK upload, kiểm thử bởi [`ProfileAvatarUriPolicyTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/profile/ProfileAvatarUriPolicyTest.kt) (**3/3 PASS**), [`m5-profile.cjs`](mock-server/test/m5-profile.cjs) và [`m5-following.cjs`](mock-server/test/m5-following.cjs) (`K19`).
- ✅ **Vuốt mượt giữa 3 tab, giữ vị trí cuộn riêng & làm mờ ảnh bìa nhẹ RAM**: Đặt `offscreenPageLimit = 1` trong [`ProfilePageFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/profile/ProfilePageFragment.kt) và thu nhỏ kích thước trước khi blur bằng [`QuarterBlurTransformation.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/profile/QuarterBlurTransformation.kt).

#### S22 & S22b · Cài đặt, Xuất JSON, Ngôn ngữ & Đăng xuất (`D27`, `D28`, `D30`, `K19`, `K22`)
- ✅ **Toàn bộ thiết lập lưu bằng `DataStore`, đọc bất đồng bộ qua `Flow`** (`D27`): Triển khai tại [`SettingsActivity.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/settings/SettingsActivity.kt) và [`SettingsViewModel.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/settings/SettingsViewModel.kt) (không gọi `runBlocking` trên Main Thread, [ảnh `m5_settings_dark.png`](docs/media/screenshots/m5_settings_dark.png)).
- ✅ **Đo & xóa bộ nhớ đệm ảnh Glide cập nhật dung lượng thật** (`K19`): [`ImageCacheRepository.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/settings/ImageCacheRepository.kt) xóa disk cache trên `Dispatchers.IO` và memory cache trên Main.
- ✅ **Xuất nhật ký ra tệp `momentbox_journal_YYYYMMDD.json` đối chiếu khớp 100% với Room DB** (`D27`, `K22`): [`JournalExportCodec.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/settings/JournalExportCodec.kt) (`ExportInstantAdapter` ISO-8601 UTC) + [`JournalDownloadWriter.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/settings/JournalDownloadWriter.kt) (`MediaStore.Downloads` trên API 29+ / SAF trên API ≤ 28), kiểm thử khứ hồi trong [`JournalExportCodecTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/settings/JournalExportCodecTest.kt) (**1/1 PASS**).
- ✅ **Đăng xuất nguyên tử trên `Application` scope, Back từ S03 thoát thẳng ra Launcher** (`D30`): [`LogoutCoordinator.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/settings/LogoutCoordinator.kt) thu dọn tuần tự token, socket, upload, ghi âm, `:player` IPC, lịch nhắc, cache theo SHA-256 (giữ nguyên nhật ký nếu chọn) rồi mở S03 với `FLAG_ACTIVITY_CLEAR_TASK` ([`ProfileOfflineLogoutRegressionTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/feature/profile/ProfileOfflineLogoutRegressionTest.kt) **10/10 PASS**, [`logout-config.cjs`](mock-server/test/logout-config.cjs)).
- ✅ **Đổi ngôn ngữ trực tiếp (`vi` / `en` / `ja`) đồng bộ với Cài đặt hệ thống Android 13+** (`D28`, `K19`): [`LanguageDialogFragment.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/feature/language/LanguageDialogFragment.kt) + [`locales_config.xml`](MomentBox_App/app/src/main/res/xml/locales_config.xml) + `enableSplit = false` trong [`app/build.gradle.kts`](MomentBox_App/app/build.gradle.kts).

#### S23 · Developer tools — Chỉ bản Debug (`D29`, `K20`, `K21`)
- ✅ **Bản Release sạch tuyệt đối mã Debug (`0` symbol trong Manifest & `3` file DEX)** (`K20`): Cô lập hoàn toàn [`DevToolsActivity.kt`](MomentBox_App/app/src/debug/java/com/ntq/training/momentbox/debug/DevToolsActivity.kt), [`LeakLabActivity.kt`](MomentBox_App/app/src/debug/java/com/ntq/training/momentbox/debug/LeakLabActivity.kt) và [`DebugGlideModule.kt`](MomentBox_App/app/src/debug/java/com/ntq/training/momentbox/debug/DebugGlideModule.kt) trong `src/debug/`; quét thực tế `app-release-unsigned.apk` (`9.86 MiB` / `10.34 MB`, `10,344,092` bytes) ghi nhận **`0`** dấu vết debug/LeakCanary ([ảnh `m5_devtools.png`](docs/media/screenshots/m5_devtools.png)).
- ✅ **Giả lập 401 quan sát trọn chuỗi `401 → refresh 200 → retry 200` với log đã che token** (`D29`, `K21`): [`DebugHeaderInterceptor.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/network/DebugHeaderInterceptor.kt) + [`NetworkLogInterceptor.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/network/NetworkLogInterceptor.kt) (ring buffer tối đa `MAX_LOGS = 100` request, giới hạn preview JSON `≤ 4 KiB`) + che nhạy cảm bằng [`DebugLogPrivacy.kt`](MomentBox_App/app/src/main/java/com/ntq/training/momentbox/core/network/DebugLogPrivacy.kt) ([`DebugLogPrivacyTest.kt`](MomentBox_App/app/src/test/java/com/ntq/training/momentbox/core/network/DebugLogPrivacyTest.kt) **3/3 PASS**).
- ✅ **Leak Lab thực hành đủ 3 kịch bản GC root**: *Static Activity*, *Listener chưa hủy* và *Handler delay* trong [`LeakLabActivity.kt`](MomentBox_App/app/src/debug/java/com/ntq/training/momentbox/debug/LeakLabActivity.kt) kèm nút dọn sạch tham chiếu để đối chứng với LeakCanary (`K20`).

</details>

---

### 4.3 Bản đồ phủ 19 chủ đề kiến thức (Mục 2 BA) & Công cụ Android Studio (Mục 14.1 BA)

<details>
<summary><b>Xem đối chiếu đầy đủ 19 dòng kiến thức & 7 công cụ Android Studio + Tương thích API 24–36</b></summary>

#### Bản đồ phủ 19 chủ đề kiến thức (Mục 2 BA)

| # | Chủ đề BA | Triển khai thực tế trong `MomentBox_App` | Trạng thái |
|---:|---|---|---|
| 1 | Kotlin · Generic (`in`/`out`/`where`) | `BaseActivity<VB>`, `BaseFragment<VB>`, `BaseListAdapter<T, VB>`, `ApiResponse<T>`, `UiState<out T>`, `Mapper<in I, out O>` | ✅ Đạt |
| 2 | Kotlin · Collection API | `JournalStatsCalculator` (`groupBy`, `groupingBy().eachCount()`, `sumOf`, `maxByOrNull`, `flatMap`, `zipWithNext`), `MediaStoreRepository` | ✅ Đạt |
| 3 | Kotlin · Coroutines & Flow | `viewModelScope`, `repeatOnLifecycle(STARTED)`, `callbackFlow` (Socket/Network/ContentObserver), `suspendCancellableCoroutine`, `async/await`, `Dispatchers.IO/Default`, 0 `GlobalScope` | ✅ Đạt |
| 4 | Activity: Task, LaunchMode, Đa ngôn ngữ | `MainActivity` (`singleTask`), `ChatActivity`/`PlayerActivity` (`singleTop`), `ReminderActivity` (`singleInstance` + `taskAffinity` riêng), `AppCompatDelegate.setApplicationLocales` | ✅ Đạt |
| 5 | Service: AIDL, FGS, PendingIntent, Full-screen | `PlayerService` (`:player` + AIDL), `RecordingService` (`microphone`), `ReminderRingingService` (`mediaPlayback`), `FLAG_IMMUTABLE` / `FLAG_MUTABLE` (RemoteInput) | ✅ Đạt |
| 6 | BroadcastReceiver | `NoisyReceiver` (`RECEIVER_NOT_EXPORTED`), `ReminderAlarmReceiver`, `ReminderRescheduleReceiver` (`BOOT_COMPLETED`, `TIME_SET`, `TIMEZONE_CHANGED`, `MY_PACKAGE_REPLACED`), `ChatActionReceiver` | ✅ Đạt |
| 7 | Content Provider | `MediaStoreRepository` (S10), `GalleryExporter` (`IS_PENDING`, S13), `JournalDownloadWriter` (`MediaStore.Downloads`, S22), `CreateMediaFileProvider` | ✅ Đạt |
| 8 | View, CustomView, Canvas, Touch, Multi-touch, Drag & Drop | `PageIndicatorView`, `WaveformView`, `MoodCalendarView`, `DonutChartView`, `LineChartView`, `CropOverlayView`, `StickerCanvasView`, `RecorButton`, `RecordingWaveformView`, `PlayerChipRow`; `layout-land`, `layout-sw600dp`, `values-night`, `values-v31` | ✅ Đạt |
| 9 | Fragment & DialogFragment | `supportFragmentManager` (`add/show/hide`) cho 4 tab chính, `childFragmentManager` cho S21 `ViewPager2`, `BottomSheetDialogFragment`, `DialogFragment`, Fragment Result API | ✅ Đạt |
| 10 | MVVM | Tách biệt rõ UI → ViewModel (`StateFlow`/`SharedFlow`/`SavedStateHandle`) → Repository → DataSource | ✅ Đạt |
| 11 | RecyclerView | Feed 7 `viewType`, list-in-list dùng chung `RecycledViewPool`, `ListAdapter` + `DiffUtil` + payload, so sánh `NestedScrollView` vs `ConcatAdapter`, 0 `notifyDataSetChanged()` | ✅ Đạt |
| 12 | ViewPager, ViewPager2, TabLayout | S02 `ViewPager` + `PagerAdapter` tự viết; S04/S05 album `ViewPager2`; S21 `ViewPager2` + `FragmentStateAdapter` + `TabLayoutMediator` + custom tab | ✅ Đạt |
| 13 | Data Storage | `SettingsDataStore` / `PostDraftStore` / `ReminderStore` + `AppDatabase` (Room 7 bảng + `FTS4`, truy vấn lọc/sort trong SQL) | ✅ Đạt |
| 14 | Design | Font `Be Vietnam Pro`, icon Vector Asset, hệ màu semantic `values/` & `values-night/`, lưới 4dp, edge-to-edge `WindowInsets` | ✅ Đạt |
| 15 | Android Studio Tools | `DevToolsActivity` + `LeakLabActivity` (S23), LeakCanary sạch runtime, APK Release audit sạch debug | ✅ Đạt / 🛠️ Demo trực tiếp |
| 16 | Glide, Gson, Retrofit, Socket.IO | Glide (`circleCrop`, `ObjectKey`, `QuarterBlurTransformation`), Gson (`JsonDeserializer` feed đa kiểu, `ExportInstantAdapter`), Retrofit (5 interceptor + `TokenAuthenticator`), Socket.IO (backoff + ACK + fallback REST) | ✅ Đạt |
| 17 | Ảnh, Video, Camera | S10 `MediaStore`, S11 CameraX + `ImageAnalysis` filter realtime, S12 Crop `Matrix`, S04b/S06 Media3 ExoPlayer (MP4 & HLS) | ✅ Đạt |
| 18 | Audio & Recorder | `MediaPlayer` (Feed voice/Chat voice/PlayerService), `AudioTrack MODE_STATIC` (`StaticPcmSound`), `AudioTrack MODE_STREAM` (âm thanh nền S08), `MediaRecorder` (S14/S17) | ✅ Đạt |
| 19 | Audio Focus | `AndroidPlaybackAudio`, `PlayerFocusPolicy`, `PlayerAudioBridge` (bắt tay `nonce` giữa process chính và `:player`) | ✅ Đạt |

#### Checklist công cụ Android Studio (Mục 14.1 BA) & Tương thích API 24 → 36 (Mục 15 BA)

- ✅ **APK Analyzer (Release Audit):** Đã kiểm toán `app-release-unsigned.apk` (Manifest & 3 file DEX) — **0** dấu vết `DevToolsActivity`, `LeakLabActivity`, `LeakCanary`.
- ✅ **LeakCanary:** Chạy kiểm thử toàn bộ luồng app trên Realme RMX3350 — **0** `APPLICATION LEAKS`.
- 🛠️ **Các công cụ trình diễn trực tiếp trên Android Studio khi bảo vệ:** Database Inspector (`journal_entries`), Network Inspector (chuỗi `401 → refresh → retry`), Device Explorer (`files/datastore/`, `cache/image_manager_disk_cache/`, `files/journal/`), Memory Profiler (`LeakLabActivity`), Layout Inspector & Conditional Breakpoint (`TokenAuthenticator`) đều đã được chuẩn bị sẵn màn hình & dữ liệu để trình diễn trực tiếp cùng mentor.
- ✅ **Tương thích Android 7.0 (API 24) → Android 16 (API 36):** `FileProvider`, Notification Channels (API 26+), `network_security_config` tách debug/release (API 28+), Scoped Storage `IS_PENDING` (API 29+), `foregroundServiceType` + quyền tương ứng (API 30–34+), `FLAG_IMMUTABLE`/`SCHEDULE_EXACT_ALARM`/SplashScreen API (API 31+), `POST_NOTIFICATIONS`/`READ_MEDIA_*`/per-app language (API 33+), `READ_MEDIA_VISUAL_USER_SELECTED`/`RECEIVER_NOT_EXPORTED`/`canUseFullScreenIntent()` (API 34+), Edge-to-edge `WindowInsets` (API 35+), `OnBackPressedDispatcher` predictive back & adaptive `sw600dp` (API 36).

</details>

---

## 5. Cấu trúc Repository

| Thư mục / File | Nội dung |
|---|---|
| [`MomentBox_App/`](MomentBox_App/) | Mã nguồn ứng dụng Android (Kotlin + XML + ViewBinding): `app/src/main/java/.../` (`core/`, `data/`, `domain/`, `feature/`), `app/src/main/aidl/` (5 file AIDL cho `:player`), `app/src/debug/` (`DevToolsActivity`, `LeakLabActivity`, `DebugGlideModule`, debug `network_security_config.xml`), `app/src/test/` (Unit tests) và `app/src/androidTest/` (Instrumented tests). |
| [`mock-server/`](mock-server/) | Backend giả lập miễn phí (Node.js + Express + Socket.IO 4 + Multer + tự sinh file WAV mẫu), kèm bộ test tự động. Xem chi tiết API & Socket events tại [`mock-server/README.md`](mock-server/README.md). |
| [`docs/media/`](docs/media/) | Bộ 22 ảnh chụp màn hình thật ([`screenshots/`](docs/media/screenshots/)) nhúng trong README này (5 video demo được phát trực tuyến qua YouTube). |
| [`mockups/`](mockups/) | 26 mockup thiết kế chuẩn (720×1560), gồm bản sạch, `annotated/` (đánh số khớp BA), `pairs/` và `boards/` (7 board theo nhóm + `00_Tong-quan.png`). |
| [`mockup-src/`](mockup-src/) | Mã nguồn HTML tạo bộ mockup (chỉnh `src/*.html` rồi chạy `node render.js` để xuất lại ảnh). |
| [`MomentBox_Tai-lieu-BA.docx`](MomentBox_Tai-lieu-BA.docx) | Tài liệu đặc tả nghiệp vụ & tiêu chí nghiệm thu bản đầy đủ (S01 → S23). |

---

## 6. Hướng dẫn Cài đặt & Chạy ứng dụng

### Yêu cầu môi trường
- **Android Studio** (khuyến nghị bản hỗ trợ AGP `9.2.0`), **JDK 17**, **Android SDK 36**.
- **Node.js `>= 18`** (để chạy `mock-server`).

### Bước 1 — Khởi chạy Mock Server

```bash
cd mock-server
npm install
npm start
```

Kiểm tra nhanh toàn bộ API đang hoạt động:

```bash
node test/smoke.js http://localhost:3000
```

*(Tùy chọn: đặt `ACCESS_TOKEN_TTL=60` để kiểm thử chu kỳ tự động refresh token nhanh hơn).*

### Bước 2 — Build & cài đặt Android App (`MomentBox_App/`)

#### A. Chạy trên Android Emulator (mặc định `http://10.0.2.2:3000/`)

```powershell
cd MomentBox_App
.\gradlew.bat :app:installDebug
```

#### B. Chạy trên Thiết bị thật qua cáp USB (khuyến nghị khi demo)

Bật **USB Debugging**, nối cáp USB và chuyển tiếp cổng 3000:

```powershell
adb reverse tcp:3000 tcp:3000
cd MomentBox_App
.\gradlew.bat :app:installDebug "-PmomentboxBaseUrl=http://127.0.0.1:3000/"
```

*(Nếu dùng cùng mạng Wi-Fi không cắm cáp, truyền `-PmomentboxBaseUrl=http://<IP_LAN_MAY_TINH>:3000/` và thêm IP vào `app/src/debug/res/xml/network_security_config.xml`).*

#### C. Build bản Release (bắt buộc HTTPS)

Bản Release yêu cầu URL HTTPS thực tế của backend theo môi trường qua biến môi trường `MOMENTBOX_RELEASE_BASE_URL` hoặc Gradle property `-PmomentboxReleaseBaseUrl`. URL bắt buộc phải dùng `https://`, có hostname hợp lệ, kết thúc bằng `/` và không chứa credentials, query hay fragment — build sẽ tự dừng nếu thiếu hoặc sai định dạng:

```powershell
cd MomentBox_App
.\gradlew.bat :app:assembleRelease "-PmomentboxReleaseBaseUrl=https://api.momentbox.dev/"
```

### Tài khoản demo & 3 nguồn dữ liệu

| Nguồn dữ liệu | Tài khoản / Mật khẩu | Ghi chú |
|---|---|---|
| **MB Server** *(khuyên dùng)* | `minhanh@momentbox.dev` / `123456` *(chính)*<br/>`lananh@momentbox.dev`, `quan@momentbox.dev` / `123456` *(Bot tự trả lời chat)*<br/>`travel@momentbox.dev`, `trang@momentbox.dev`, `khang@momentbox.dev`, `linh@momentbox.dev` / `123456` | Hỗ trợ đầy đủ REST, Socket.IO realtime, Upload multipart, Audio WAV mẫu và endpoint Debug (S23). Có thể bấm nút **Dùng tài khoản demo** ở S03. |
| **DummyJSON** | `emilys` / `emilyspass` | REST public (`https://dummyjson.com/`), không cần chạy mock-server (không có Socket.IO / upload). |
| **Offline Mode** | Bấm **Dùng tài khoản demo** | Chạy cục bộ qua `MockInterceptor` + Room, không cần kết nối mạng. |

---

## 7. Kiểm thử & Bảng số liệu chất lượng

Các lệnh kiểm thử chuẩn chạy từ thư mục `MomentBox_App/` và `mock-server/`:

```powershell
# 1. Local Unit Tests (JUnit 4 + Coroutines Test + MockWebServer)
cd MomentBox_App
.\gradlew.bat :app:testDebugUnitTest

# 2. Instrumentation Tests trên thiết bị thật / emulator
.\gradlew.bat :app:connectedDebugAndroidTest

# 3. Android Lint kiểm tra code, layout, overdraw, draw allocation
.\gradlew.bat :app:lintDebug

# 4. Kiểm thử Mock Server (regression + smoke test)
cd ..\mock-server
node --test test/comment-retry.cjs test/logout-config.cjs test/m5-following.cjs test/m5-profile.cjs test/m5-send.cjs test/post-retry.cjs
node test/smoke.js http://127.0.0.1:3000
```

### Kết quả kiểm chứng mới nhất (ngày 30/11/2026 · `v1.0.0` / `versionCode 12` · sau `3d5ff78`)

| Hạng mục kiểm chứng | Phạm vi / Thiết bị | Kết quả thực tế |
|---|---|---|
| **Android Lint (`:app:lintDebug`)** | Toàn bộ mã nguồn, XML layout & tài nguyên | **0 errors · 40 warnings** (40 cảnh báo 100% là gợi ý nâng phiên bản AGP/SDK/thư viện cố định theo BA: `GradleDependency: 27`, `NewerVersionAvailable: 11`, `OldTargetApi: 1`, `AndroidGradlePluginVersion: 1`; **0** Overdraw / `DrawAllocation` / `NotifyDataSetChanged` / layout / logic) |
| **Local Unit Tests** | `:app:testDebugUnitTest` (**22** suite test) | **100 / 100 PASS** trong **`2.19s`** (bao gồm `PostDetailViewModelTest` 18, `JournalRegressionTest` 15, `ProfileOfflineLogoutRegressionTest` 10, `LoginViewModelRegressionTest` 6, `ChatPlayerReminderRegressionTest` 6, `CreateMediaRegressionTest` 6, `VoiceAttachmentPlaybackTest` 6, `PcmEnvelopeTest` 3, `CommentLikeResponseTest` 3, `CommentCountRepositoryTest` 3, `ProfileAvatarUriPolicyTest` 3...) |
| **Instrumentation Tests** | Thiết bị thật **Realme RMX3350** & AVD (`src/androidTest/`) | **16** file test (**44** phương thức `@Test`), bao gồm `FeedAdapterMediaTest`, `CommentsAdapterTest`, `PostDetailActivityPaginationTest`, `RecordingServiceNotificationTest`, `JournalVoicePlaybackDeviceTest`, `ReminderWriteMoodDeviceTest` (`K18`), `M5PlatformContractTest` |
| **Mock Server Tests** | `node --test` (6 suite) & `node test/smoke.js` | **18 / 18 PASS** (`13.54s`) + **34 / 34 PASS** (**52 / 52 PASS**) |
| **Release Security Audit (S23)** | Quét `AndroidManifest.xml` & toàn bộ `3` file `classes*.dex` trong `app-release-unsigned.apk` (`9.86 MiB` / `10.34 MB`, `10,344,092` bytes) | **0** dấu vết `DevToolsActivity`, `LeakLabActivity`, `DebugGlideModule`, `LeakCanary` |
| **Kiểm thử kịch bản live (M1–M5)** | **Realme RMX3350** (Android 13) + **AVD Pixel 6a / Pixel 7a** (API 34–35) | **30 / 30 Đạt** toàn bộ `D01–D30` + đo thực tế `K01` (`prefs 20ms` / `config 121ms` online, `127ms` / `162ms` offline ≤ 3s), `K02` (**4 / 4 Đạt**, double-tap gửi đúng 1 `POST /v1/auth/login`), bộ 22 ảnh chụp màn hình & 5 video demo; 0 crash runtime |

---

## 8. Điểm nhấn Bảo mật & Engineering

- **Cách ly tuyệt đối mã Debug khỏi bản Release:** `DevToolsActivity`, `LeakLabActivity`, `DebugGlideModule` và `network_security_config.xml` cho phép HTTP nội bộ đều nằm riêng trong source set `src/debug/`; `LeakCanary` chỉ khai báo `debugImplementation`; bản Release ép dùng HTTPS qua Gradle validation và cấm cleartext HTTP.
- **Bảo mật log & phiên xác thực:** `DebugLogPrivacy` che nhạy cảm `Authorization`/`Cookie`/token (có `DebugLogPrivacyTest`), `TokenAuthenticator` đồng bộ khóa refresh 1 lần khi nhiều request 401 đồng thời, ô mật khẩu đặt `saveEnabled="false"`.
- **An toàn IPC đa tiến trình (`:player`):** `PlayerService` đặt `android:exported="false"`, mọi lệnh Binder đi qua `enforceOwner()` (`Binder.getCallingUid() != Process.myUid()`), callback dùng `oneway` + `RemoteCallbackList` tránh deadlock & leak khi UI process chết, phối hợp AudioFocus liên process bằng `nonce`.
- **Chống trùng dữ liệu & race condition:** Áp dụng `clientId` idempotent cho cả đăng bài (S15), gửi bình luận (S05) và gửi tin nhắn/Direct Reply (S17/S19); gắn `generation` fence (`ScopedChatEvent`) chặn dữ liệu phiên cũ ghi nhầm vào Room khi đổi tài khoản.
- **Đăng xuất nguyên tử không bị hủy bởi xoay màn hình:** `LogoutCoordinator` chạy ở `Application` scope, bọc từng bước cleanup độc lập (`AUTH`, `SOCKET`, `CHAT_SENDS`, `REPLIES`, `POST_UPLOAD`, `RECORDER`, `PLAYER_IPC`, `REMINDER`, xóa cache theo thư mục hash SHA-256 kiểm tra `canonicalFile`, giữ nguyên file đính kèm nhật ký nếu người dùng chọn giữ).

---

## 9. Tài liệu liên quan

- [Đặc tả REST API, Socket.IO & Media mẫu (`mock-server/README.md`)](mock-server/README.md)
- [Tài liệu BA & Tiêu chí nghiệm thu chi tiết (`MomentBox_Tai-lieu-BA.docx`)](MomentBox_Tai-lieu-BA.docx)
