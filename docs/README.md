<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1231.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612314-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612314-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612314-NasDHSolutions.json)</sup></sup></sub>
- ✨: Diagnose (chẩn đoán hình ảnh, thăm dò chức năng): phát hành cùng `DH.ChuKySo.dll` 24.26.1231.0 - khung chữ ký Viettel MySign trên phiếu hiện theo cấu hình của đơn vị: ảnh chữ ký nhân viên (bên trái, bên phải hoặc phía trên), người ký, chức danh, ngày ký, viền, dấu tích.
- 🐛: Ký PDF 1 người bằng Viettel MySign không kèm metadata nay ghi đúng mã nhân viên của người ký.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/316
- 📗: Không thêm bảng, cột.
- 📕: Cần `DH.ChuKySo.dll` 24.26.1231.0 và dịch vụ ký số Go 1.26.1231.2 trở lên. Cấu hình tại HospitalAdmin, chưa cấu hình thì khung ký giữ như cũ. Hướng dẫn: [Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md))
  - ![Ô chữ ký mẫu theo 4 lựa chọn](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-o-chu-ky-mau.png)
  - ![Chữ ký trên PDF - máy chủ Viettel giả lập](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukysogo-khungkyviettel-pdf-da-ky.png)

## [v.3.26.1231.3]()

## Diagnose.v.3.26.1231.3

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Nội dung:** Phát hành đồng bộ `Diagnose.exe` tiêu thụ `XtraRPT 3.26.1231.4`, `DH.ReportCLS 3.26.1231.2`, `Utilities.Executable 1.26.1231.1`: đồng bộ quy tắc phiên BS trực & thông báo 3 dòng rõ ràng khi `DA_TRINH_KY`, giữ audit kép người bấm máy thật.
- **CSDL:** Zero-DDL 100% (tương thích PostgreSQL 9.4+).
- **Phiên bản đồng bộ DAG:** `XtraRPT 3.26.1231.4` → `DH.ReportCLS 3.26.1231.2`, `Utilities.Executable 1.26.1231.1` → `Diagnose 3.26.1231.3`.

### Phần 2 — Chi tiết kỹ thuật & bằng chứng E2E (`0% PII`)
- ✨: Consumer rebuild đồng bộ `XtraRPT 3.26.1231.4` + `DH.ReportCLS 3.26.1231.2` + `Utilities.Executable 1.26.1231.1` (bỏ ép `tkHienThi`, `OnCancelDhEmr` dùng `this.manv` thật, cảnh báo 3 dòng `DA_TRINH_KY`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/315
- 📗: Zero-DDL 100%. E2E ký số thật `50.88:5441` (`EMR_KY_THEO_QUY_TRINH=false`): `96148 SA200` (2 cấp), `96148 DT01` (2 cấp), `96148 Đơn thuốc TT05` PASS; `96152 SA201` (`175; 317`) chưa có CTS trên `:5441`; live `true` kiểm bằng **31/31 unit tests**.
- ![96148 SA200 và DT01 ký số DH-EMR thật trên 50.88:5441](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-315/202612310629-867_item401_real5088_96148_sa_dt_signed_v2.png)
- ![96148 Đơn thuốc TT05 (FrmRaToa) và zoom dấu tích xanh cấp 2 SA200](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-315/202612310629-869_item401_real5088_96148_rx_and_zoom_v3.png)

#

## [v.3.26.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612310-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (Item #391 · PA 1 · PR #915)

- **Vị trí trên phần mềm (UI HIS):**
  - **Thiết kế & in mọi mẫu EMR có chữ ký bệnh nhân (`<<BNSIGN>>`):** **Tình hình phẫu thuật** → **Giấy cam kết PTTT TT32** (`treat_giay_camket_pt`) và toàn bộ các mẫu có `<<BNSIGN>>` / `<<PATIENTSIGN>>` / `<<VTSIGN>>` / `<<BNNAME>>` / `<<BNTIME>>` trên các phân hệ dùng chung `XtraRPT.dll`, `DH.SignEvolis.dll`, `DH.XML4750.dll`.
- **Mục đích nghiệp vụ:**
  1. **Chuẩn hóa 3 parameter chữ ký bệnh nhân ẩn đồng nhất với `Printer` (Zero-DDL, mọi mẫu có `<<BNSIGN>>`):**
     - `pTenNguoiKyBenhNhan` — Tên người ký (bệnh nhân / thân nhân)
     - `pNgayKyBenhNhan` — Ngày ký của bệnh nhân (`Ngày dd tháng MM năm yyyy`, để trống `""` khi chưa ký trên phiếu EMR — không chèn dấu chấm)
     - `pNgayGioKyBenhNhan` — Ngày giờ ký của bệnh nhân (`dd/MM/yyyy HH:mm:ss`, để trống `""` khi chưa ký)
     - Tự động xuất hiện trong **Field List → Parameters** ngay lần mở Report Designer đầu tiên (kể cả mẫu cũ lưu trong DB chưa khai báo), không ghi đè parameter đã tồn tại, không làm rác báo cáo thống kê thuần túy.
     - **Bảo toàn 100% `[Parameters.loaiqh]`** (lấy từ `current.psdangky.loaiqh`, không bị ghi đè bởi `tennguoiky`).
  2. **Bổ sung marker `<<BNTIME>>` / `<<BNTIME:report>>` / `<<BNTIME:<key>>>`:** Tự lấy font/cỡ chữ/căn lề/màu giống `<<BNNAME>>`, giữ nguyên tiền tố/hậu tố xung quanh (VD: `Ký lúc: <<BNTIME>>`), tự xóa thành `""` khi chưa ký để không lọt chữ marker ra bản in/PDF.
  3. **Khai báo sẵn 3 parameter trên mẫu mặc định Giấy cam kết PTTT TT32** (`xtraGiay_CamKet_PhauThuat`) và **gửi trường JSON tùy chọn `"tennguoiky"`** cho luồng **Ký sau qua QR** (`DH.SignEvolis` → `POST /api/his/phien` & `POST /api/his/phien/{id}/kysau`, tương thích ngược 100% server `dh-benhnhan-ky-go` cũ).
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không chạy script SQL).
- **Lưu ý triển khai:** Nếu đơn vị muốn bật lưu `tennguoiky` cho luồng **Ký sau qua QR** trên web/tablet, cần triển khai đồng bộ bản nâng cấp dịch vụ `dh-benhnhan-ky-go` trên server khách hàng.
- **Bảng phiên bản tương thích (DAG 8 repo — Item #391 · PR #915):**
  | Tầng | Module | Phiên bản cũ | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 (DLL) | `DH.SignEvolis.dll` | `1.26.1224.0` | `1.26.1231.0` |
  | 1 (DLL) | `XtraRPT.dll` | `3.26.1230.3` | `3.26.1231.0` |
  | 1 (DLL) | `DH.XML4750.dll` | `1.26.1230.0` | `1.26.1231.0` |
  | 2 (EXE) | `Prescription.exe` (`Prescription`) | `3.26.1230.10` | `3.26.1231.0` |
  | 2 (EXE) | `Treatment.exe` (`Treatment`) | `4.26.1230.7` | `4.26.1231.0` |
  | 2 (EXE) | `Diagnose.exe` (`Diagnose`) | `3.26.1230.5` | `3.26.1231.0` |
  | 2 (EXE) | `HospitalPrinter.exe` (`Printer`) | `3.26.1231.1` | `3.26.1231.2` |
  | 2 (EXE) | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` | `3.26.1231.0` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- 📦: `[Diagnose v.3.26.1231.0 | Item #391 | PR #915]` Phát hành đồng bộ EXE tiêu thụ `XtraRPT.dll v.3.26.1231.0`, `DH.SignEvolis.dll v.1.26.1231.0` và `DH.XML4750.dll v.1.26.1231.0` (không sửa mã nguồn C# của EXE).
- 🐛: Qua independent read-only review đã vá triệt để 3 P1: (1) không ghi `pTenNguoiKyBenhNhan` / `pNgayKyBenhNhan` / `pNgayGioKyBenhNhan` vào static `Xtra.htPara` (tránh rò rỉ chéo giữa 2 BN & xung đột kiểu `DateTime`), (2) chọn slot đã ký cho parameter cấp báo cáo trong multi-slot `<<BNSIGN>>`, (3) bảo vệ Phiếu 01/KBCB (`preserveExistingDates`) không ghi đè `"Ngày ..... tháng ..... năm ......"` hoặc timestamp của `Printer`; đồng thời ưu tiên `soleKey` trước `sqlAny` và tách `hasModifiedPdf` khỏi `hasEmbedded`.
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/915
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · tương thích ngược `tennguoiky`, `ptennguoiky`, `<<BNNAME...>>` và `Printer` (Phiếu 01/KBCB).
- 📕: Build Release 0 lỗi + Unit tests `95/95 PASS` + E2E thực địa `dh-his-bridge v3.31.8` (`0% PII`, `6/6` ảnh S3 `HTTP 200`):

![Ca 1 — Report Designer Giấy cam kết PTTT TT32 tự hiện sẵn 3 parameter mới](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612301959-743_capture_e2e-item391-tt32_1798660746917.png)

![Ca 4 — Chưa ký: không lọt chữ <<BNTIME>> hay <<BNNAME>>, giữ nguyên tiền tố Ký lúc:](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302001-746_capture_e2e-item391-tt32_1798660859452.png)

![FormSign — Ký lần đầu với chuỗi quan hệ tùy chỉnh Người thân test (Con)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-747_capture_e2e-item391-tt32_1798660923939.png)

![Ca 2 — Ký lần đầu: nét ký + <<BNNAME>> + Ký lúc: <<BNTIME>> + 3 parameter + loaiqh giữ nguyên](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302002-748_capture_e2e-item391-tt32_1798660947306.png)

![Đối chiếu side-by-side Ca 4 (Chưa ký) vs Ca 2 (Ký lần đầu)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302012-752_item391_compare_ca4_vs_ca2.png)

![Ca 3 — Hồi quy HospitalPrinter.exe Phiếu 01/KBCB (0% PII, giữ nguyên layout)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-391-patientsign-params-bntime/202612302013-753_item391_ca3_phieu01_regression_redacted.png)

## [v.3.26.1230.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612305-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612305-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612305-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Cấu hình PACS Việt Tiến:** `HospitalAdmin.exe` → **Cấu hình tích hợp hệ thống PACS** (`XFrmOptionPACS`) → Tab **2. Cấu hình Chi tiết Đối tác** → **Việt Tiến**.
  - **Chẩn đoán hình ảnh:** `Diagnose.exe` → **Danh sách bệnh nhân** (`FrmDanhSach`) → nút **Kết quả** (`btnKetQua`), **Xem ảnh PACS**, và thao tác tay **Lấy kết quả / Hủy Việt Tiến**.
- **Mục đích nghiệp vụ (YEUCAU#1138 · bình luận #74779 · PA 1):**
  1. **Ưu tiên `pacsUrl` động từ API `GET_RESULT` cho PACS Việt Tiến (chế độ `Auto`):** Khắc phục lỗi mở nhầm HTTP 404 khi bệnh viện còn điền `Mẫu link xem film` chứa `{orderNumber}` (ví dụ `https://.../view/{orderNumber}`). Ở chế độ `Auto`, hệ thống luôn ưu tiên `pacsUrl` động do API/log Việt Tiến trả về (ví dụ `UAT1-273026.jpg`) và chỉ dùng mẫu dự phòng khi API không có `pacsUrl`. Chế độ `PatternOnly` và `QrUrlPattern` riêng vẫn tôn trọng mẫu; `ApiOnly` tuyệt đối không fallback sang mẫu.
  2. **Chống kẹt `pacsUrl` cũ khi ca còn `IN_PROGRESS`:** Bản ghi log chưa `COMPLETED`/`FINAL` quá 60 giây sẽ tự gọi lại `GET_RESULT` (fail-open về URL hợp lệ cũ trong 15 giây nếu mất mạng/timeout); thao tác tay **Lấy kết quả** / **Hủy Việt Tiến** xóa cache RAM ngay lập tức (`InvalidateOrder`).
  3. **Cảnh báo & nút 1-click trên Tab 2 Việt Tiến:** Hiển thị nhãn xanh khuyến nghị để trống `Mẫu link xem film`, hiện **cảnh báo màu cam** khi có nhập mẫu, kèm nút **`[Xóa mẫu — Dùng pacsUrl API]`** (1 click xóa sạch mẫu & cập nhật xem trước).
  4. **Tăng tốc nút `Kết quả` gấp ~45,8× khi ca chưa có ảnh cục bộ:** Bổ sung kiểm tra `Count > 0 && !IsNullOrWhiteSpace(folderImageServer)` trước `Directory.Exists(folderImageServer)` tại 4 hàm in trong `ClsHinhAnh.cs` (`printXquang_DN_LHN`, `printHinhAnhSieuAm`, `printSieuAmTim`, `printSieuAmTim2`), giúp `CH131` (0 ảnh `pshinhanh`, `folderimage` UNC không phản hồi) mở trang in từ **25.447 ms** xuống **556 ms** (warm) / **3.978 ms** (cold kèm `GET_RESULT`).
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (PostgreSQL `9.4+`, 4 truy vấn chính đều `Index Scan < 0,5 ms`, `0 Seq Scan`).
- **Khuyến nghị vận hành:** Với các bệnh viện dùng PACS Việt Tiến, Tổ Triển Khai có thể vào **Tab 2 → Việt Tiến** bấm **`[Xóa mẫu — Dùng pacsUrl API]`** rồi bấm **Lưu** để cấu hình sạch hoàn toàn.
- **Tương thích ngược:** Giữ nguyên 100% hành vi `Pattern > API` (`0` HTTP thừa) cho `SAVINA_MODERN`, `ECO_HL7`, `VIETRAD_JSON/FHIR` và `EngineMode = Legacy`.
- **Bảng phiên bản tương thích (DAG 6 repo):**

| Tầng | Module | Phiên bản |
| :---: | :--- | :--- |
| DLL (Tầng 1) | `DH.PublicCLS.dll` | `3.26.1230.2` |
| DLL (Tầng 2) | `OTH.XForms.v.1.0.dll` | `1.26.1230.5` |
| DLL (Tầng 2) | `DH.ReportCLS.dll` | `3.26.1230.2` |
| DLL (Tầng 2) | `Utilities.Executable.dll` | `1.26.1230.1` |
| EXE (Tầng 3) | `HospitalAdmin.exe` | `3.26.1230.5` |
| EXE (Tầng 3) | `Diagnose.exe` | `3.26.1230.5` |

- **Tài liệu kỹ thuật DH-02:** https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md

---

### Phần 2 — Chi tiết thay đổi

- ✨: `DH.PublicCLS/Pacs/Services/PacsViewerUrlResolver.cs` — bổ sung `IsVietTienApiFirst`, `IsFinalStudyStatus`, `InvalidateOrder(provider, orderNumber)`, TTL cache tách riêng theo từng slot (`600s` final, `60s` non-final `IN_PROGRESS`, `15s` cooldown fallback/chặn URL nguy hiểm `_unsafeCooldown`), kiểm tra độ tươi bản ghi `pacs_message_log` bằng `EXTRACT(EPOCH FROM (now()::timestamp - created_at))` (bám index `idx_pacs_log_order`).
- 🐛: `DH.PublicCLS/Pacs/Services/PacsViewerUrlResolver.cs` — đảm bảo `VIETTIEN_REST` ở chế độ `Auto` ưu tiên `pacsUrl` từ API/log trước `VietTien.ViewerUrlPattern`, chặn tuyệt đối fallback sang mẫu ở chế độ `ApiOnly` và trong cửa sổ cooldown 15s sau khi API trả URL nguy hiểm (`javascript:`, `file:///`, `user:pass@`).
- ✨: `OTH.XForms.v.1.0/HosAdmin/Inputs/XFrmOptionPACS.cs` — cập nhật Tab 2 **Việt Tiến** với nhãn gợi ý để trống, cảnh báo màu cam khi nhập mẫu chứa `{orderNumber}`/`{studyInstanceUid}`, nút **`[Xóa mẫu — Dùng pacsUrl API]`** (1 click xóa mẫu, bật/tắt theo chế độ Sửa), bảo toàn `ReadVietTien` giữ `ViewerUrlPattern`.
- 🐛: `DH.ReportCLS/KetQua/HA/ClsHinhAnh.cs` — thêm điều kiện `dtPsHinhAnh.Rows.Count > 0 && !string.IsNullOrWhiteSpace(folderImageServer)` (hoặc `arr.GetLength(0) > 0`) trước `Path.GetFullPath` & `Directory.Exists(folderImageServer)` tại 4 hàm `printHinhAnhSieuAm`, `printSieuAmTim`, `printSieuAmTim2`, `printXquang_DN_LHN`.
- 🐛: `Utilities.Executable/Forms/Diagnose/FrmDanhSach.cs` — kiểm tra `RowState`/`Table` an toàn trước khi đọc `idpacs`, gọi `PacsViewerUrlResolver.InvalidateOrder` sau thao tác tay `GET_RESULT` / `CANCEL` thành công, bọc `Cursors.WaitCursor` trong `try/finally` tại `case "btnKetQua":`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · `EXPLAIN (ANALYZE, BUFFERS)`: `idx_pacs_log_order` `0.048 ms`, `chidinhcls_idx_report` `0.048 ms`, `idx_pskhamha_mabn_makb_macls` `0.036 ms`, `pshinhanh_idx` `0.425 ms` (`0 Seq Scan`) · `0%` sửa `OTH`/`XtraRPT`/`OTH.Entity`.
- 📕: Unit tests `Yc1138Pa1Tests.exe`: **33/33 PASS** · MSBuild Release 6/6 repo: **0 lỗi** · E2E WinForms MCP loopback (`0% PII`, `0` secret, 5/5 ảnh S3 `HTTP 200`):

![So sánh Trước / Sau btnKetQua & VietTien ApiFirst (#74779)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1534_debug-image-diagnose-yc1138-74779-compare-before-after.png)

![Cấu hình PACS Việt Tiến Tab 2 (1366x768 & 1024x768)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1535_debug-image-admin-xfrmoptionpacs-yc1138-74779-compare-tab2.png)

![Kiểm chứng sau sửa PA 1 — btnKetQua 556ms (CH131, 0 ảnh, UNC chết)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1530_debug-image-diagnose-yc1138-74779-case2-after-clean.png)

![Tab 2 Việt Tiến 1366x768 — Cảnh báo cam khi nhập {orderNumber}](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1532_debug-image-admin-xfrmoptionpacs-yc1138-74779-viettien-warning-1366.png)

![Tab 2 Việt Tiến 1024x768 — Sau khi bấm Xóa mẫu dùng pacsUrl API](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1533_debug-image-admin-xfrmoptionpacs-yc1138-74779-viettien-cleared-1024.png)

---

## [v.3.26.1230.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612304-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612304-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612304-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Khám bệnh / Bệnh án ngoại trú (Hồ sơ EMR):** `Prescription.exe` → **Khám bệnh** (`FrmKhamBenh`) → Tab **Bệnh án ngày (Hồ sơ EMR)** → `Chung (20)` → **Phiếu khám bệnh vào viện** (`Prescription_BANTChung`) → Tab **Trang in / Ký số** (và toàn bộ các phân hệ in/ký số dùng chung thư viện lõi `XtraRPT.dll`: `HospitalPrinter.exe`, `Treatment.exe`, `Diagnose.exe`, `DH.Laboratory.exe`).
- **Mục đích nghiệp vụ:**
  1. **Hết báo động giả xung đột mẫu đa vai trò (`<<SIGN:1:044>>`):** Khi mẫu in hợp lệ có sẵn ô ký phục vụ người ký hiện tại (khớp trực tiếp `manv` hoặc ô động `[Parameters.*]` / `[Field]` / `DataBindings` hoặc ô tĩnh `<<SIGN>>` / `<<SIGN:n>>`), hệ thống không còn báo xung đột giả với các ô cố định vai trò khác (như ô Giám đốc `<<SIGN:1:044>>` đặt cạnh ô động Bác sĩ `<<SIGN:1:[Parameters.manv_bacsi]>>`). Vẫn bảo toàn 100% cảnh báo thật (`TOLAPTRINH#244`) khi mẫu *chỉ* có marker hardcode khác người ký, và giữ nguyên chốt chặn cứng marker đánh giá rỗng `<<SIGN:n:>>` (`PR #901`).
  2. **Ẩn modal cảnh báo khi mới mở tab xem trước nhúng:** Không bật hộp thoại cảnh báo chặn ngang lúc người dùng mới chuyển tab **Trang in / Ký số** (`EmbeddedMode`); chỉ kiểm tra và cảnh báo xung đột thật đúng thời điểm người dùng bấm **Ký số** (chống lặp 2 lần ở chế độ non-embedded, không chặn cứng luồng ký 3 tầng DH-EMR).
  3. **Hiển thị sắc nét `[‹‹SIGN:1:044››]` trên hộp thoại cảnh báo:** Chuẩn hóa chuỗi hiển thị bằng `EscapeXMsgBoxText` tương thích DevExpress v17.1 `XFrmMsgBox` (`AllowHtmlString=true`, `UseMnemonic=true`), hết lỗi hiện `[lt;lt;SIGN:1:044gt;gt;]`.
- **Yêu cầu CSDL & mẫu in:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột, index hay hàm SQL) · **`0%` sửa `.repx`**.
- **Lưu ý triển khai cho đơn vị `77154`:** Đơn vị xác nhận lại nghiệp vụ mẫu **Phiếu khám bệnh vào viện** (`Prescription_BANTChung`) có cần Giám đốc (`044`) ký cùng Bác sĩ không và kiểm tra tham số **`EMR_KY_THEO_QUY_TRINH`** trên dịch vụ ký số (khi đặt `false`, dịch vụ ký số tự ký cả CTS Giám đốc `044` nếu cả 2 tài khoản đều có CTS hoạt động).
- **Bảng phiên bản tương thích (DAG 6 repo):**
  | Tầng | Module | Phiên bản |
  | :---: | :--- | :--- |
  | DLL | `XtraRPT.dll` | `3.26.1230.3` |
  | EXE | `Prescription.exe` (`Prescription`) | `3.26.1230.8` |
  | EXE | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.7` |
  | EXE | `Treatment.exe` (`Treatment`) | `4.26.1230.7` |
  | EXE | `Diagnose.exe` (`Diagnose`) | `3.26.1230.4` |
  | EXE | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.1` |
- **Tài liệu hướng dẫn:** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi

- ✨: Nâng cấp `PrintSignSignerResolver.FindConflictingHardcodedSignMarkers` (`XtraRPT/PrintSign/PrintSignSignerResolver.cs`) hỗ trợ quét đủ `XRLabel` / `XRTableCell` / `XRSubreport` (bỏ qua control ẩn tĩnh `Visible=false`), `DataBindings` / `ExpressionBindings`, phân tích chuẩn `:Chức danh`, unwrap `{{manv}}`, bỏ qua `<<SIGN:QR>>` và không để marker rỗng `<<SIGN:1:>>` che lấp xung đột thật; bổ sung overload `(XtraReport, IEnumerable<string>)` & `BuildHardcodedConflictWarningMessage` (giữ nguyên chữ ký public `(XtraReport, string)` tương thích ngược ABI 100%).
- 🐛: Điều chỉnh `Xtra._ShowPdfSignVerificationForm` (`XtraRPT/ClsXtraRPT.SignVerification.cs`) không bật modal `XMsgBox.Warn` khi nạp xem trước nhúng (`option.EmbeddedMode` / `IsPreviewTabSwitch`), chuyển kiểm tra xung đột thật sang thời điểm bấm **Ký số** (`thucHienKySoAction` / trước `CallSignAPI`) với cờ `hasWarnedHardcodedConflict` chống lặp 2 lần, chuẩn hóa `taikhoan → manv` cho `dicSignManv` qua `GetManvByTaikhoanlv`, và chọn top-level owner form an toàn cho form nhúng.
- 🐛: Chuẩn hóa escape chuỗi cảnh báo trên `XFrmMsgBox` bằng `EscapeXMsgBoxText` (`<` → `‹`, `>` → `›`, `&` → `&&`) tại `BuildHardcodedConflictWarningMessage` và 3 vị trí chặn marker rỗng trong `XtraRPT/ClsXtraRPT.chukyso.cs` giúp hiển thị sắc nét `[‹‹SIGN:1:044››]` trên DevExpress v17.1.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/312
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/911
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · `0%` sửa `.repx` · bảo toàn kiến trúc 3 tầng DH-EMR (không ghi đè `vt.MaNv`, không chặn cứng cục bộ sau khi đóng cảnh báo).
- 📕: Kiểm thử Release DLL `10/10 PASS` + E2E WinForms thực địa `0% PII` (4 ảnh S3 `HTTP 200`):

![Mẫu thật 77154 — Chuyển tab Trang in / Ký số (0 popup cảnh báo giả)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1521_item387_e2e_a_preview_0popup_v2.png)

![Mẫu thật 77154 — Bấm Ký số (0 popup xung đột giả, đi thẳng CallSignAPI)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1522_item387_e2e_a_click_kyso_no_conflict.png)

![Giả lập TOLAPTRINH#244 (chỉ 1 ô hardcode 044) — Tab Trang in / Ký số (0 modal lúc xem trước)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301228-1523_item387_e2e_b_preview_0popup_clean.png)

![Giả lập TOLAPTRINH#244 — Bấm Ký số (hiển thị sắc nét cảnh báo [‹‹SIGN:1:044››])](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-387-xtrarpt-sign-conflict/202612301247-item387_e2e_b2_clean.png)

## [v.3.26.1230.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612303-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612303-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612303-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **In phiếu KCB / Bảng kê chi phí 01/KBCB & Mở khóa chứng từ:** `HospitalPrinter.exe` → **In phiếu KCB** (`FrmInPhieuKCB` — menu in lại / ký số / **Mở khóa chứng từ** / **Hủy ký số Phiếu 01**), **Khám bệnh** / **Điều trị** / **CLS** dùng chung thư viện `XtraRPT.dll`, `DH.ChuKySo.dll`, `OTH.dll`, `OTH.XForms.dll`, `HosPrinter.dll`.
  - **Giấy ra viện Bệnh án ngoại trú (BANT):** `Prescription.exe` → **Khám bệnh / Bệnh án ngoại trú** (`FrmTKBANTChung`, `FrmTKBANTPHCN`, `FrmTKBANTRHM`, `FrmTKBANTYHCT`) → **In Giấy ra viện / Ký số**.
  - **Thiết kế & kiểm tra mẫu báo cáo:** **Report Designer** (`OTH.dll` — preset `Prescription_GiayRaVien` và công cụ kiểm tra mẫu `DesignerTemplateValidator`).
- **Phạm vi phát hành này (`Diagnose v.3.26.1230.3`):** Đóng gói lại `Diagnose.exe` dùng chung bản `XtraRPT.dll 3.26.1230.2`, `OTH.dll 1.26.1230.0`, `OTH.XForms.dll 1.26.1230.2` (không đổi mã nguồn C# của `Diagnose`, gom đủ `TOLAPTRINH#308` & `#309`).
- **Mục đích nghiệp vụ:**
  1. **Tự chữa lệch trạng thái in lại thông minh & đồng bộ hủy ký số (`PR #900` / `TOLAPTRINH#309`):** Khi phiếu đã bị hủy/thu hồi/từ chối trên Web EMR (`trang_thai ∈ {3, 4, 5}` hoặc `da_huy = true`), hệ thống không còn mở nhầm PDF `[ĐÃ HỦY KÝ]`, không bung popup *"chưa có mã đối chiếu nội dung"* cho phiếu cũ, tự động cập nhật `current.uuid_state.state = 5`, xóa cache và chuyển thẳng sang ký mới; khi mất mạng/HTTP `5xx`/timeout tuyệt đối không ghi nhầm `state = 5`; xử lý idempotent khi đua trạng thái `HUYKY` trả `SAI_TRANG_THAI (4/5)` hoặc `KHONG_TIM_THAY`; đồng bộ mở khóa UUID v5 & hủy trạng thái UUID v7 trên Phiếu 01 (`HuyKySoPhieu01TatCa`).
  2. **Chuẩn hóa người ký Giấy ra viện BANT & chặn marker rỗng (`PR #901` / `TOLAPTRINH#308`):** Quy đổi bắt buộc `taikhoan → manv` trên 4 form BANT (`Chung`, `PHCN`, `RHM`, `YHCT`) và `ClsDhEmrOutpatientHelper`; truyền đủ `Parameters.manv_truongkhoa`, `Parameters.manv_giamdoc` và `DataSet("GiayRaVienBANT")` đồng nhất; không nhồi bác sĩ điều trị vào slot `<<SIGN>>` của Giấy ra viện; chặn rõ ràng marker động evaluate rỗng (`<<SIGN:1:>>`, `<<SIGN:2:>>`) bằng `XMsgBox.Warn` và **escape HTML** (`WebUtility.HtmlEncode`) để thông báo hiển thị nguyên văn `<<SIGN:178>>` thay vì `[ >]`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột, index hay hàm SQL.
- **Hành vi mặc định an toàn cho 3 nhóm khách hàng:**
  - **Nhóm 1 — Đang tắt ký số / tắt `SmartReprint` / nút mặc định `In toa thuốc + Mẫu BHYT ▼` (`Enabled = false`):** Giữ nguyên 100% luồng cũ, `0` thay đổi hành vi, `0` phát sinh thao tác thêm.
  - **Nhóm 2 — Đang bật ký số / `SmartReprint` / Phiếu 01 & mẫu Giấy ra viện cũ (`77154`):** Tự động chữa lệch trạng thái `3/4/5` an toàn khi Gateway xác nhận rõ; mẫu cũ `[TruongKhoa.manv_truongkhoa]` / `[NguoiDaiDien.manv_nguoidaidien]` tự nhận đúng `manv` và họ tên từ `DataSet("GiayRaVienBANT")`.
  - **Nhóm 3 — Đang bật ký theo quy trình nhiều cấp (`EMR_KY_THEO_QUY_TRINH`) / mẫu chuẩn mới:** Preset `Prescription_GiayRaVien` dùng `<<SIGN:1:[Parameters.manv_truongkhoa]>>` + `<<SIGN:2:[Parameters.manv_giamdoc]>>`, truyền đúng `manv` chuẩn theo thứ tự `1 → 2` và cảnh báo `TRAP_11` / `TRAP_12` trên mẫu lỗi.
- **Bảng phiên bản tương thích (DAG 10 repo — phát hành chung 1 bản `XtraRPT.dll`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | DLL 1 | `DH.ChuKySo.dll` | `24.26.1230.1` |
  | DLL 2 | `XtraRPT.dll` | `3.26.1230.2` |
  | DLL 3 | `OTH.dll` | `1.26.1230.0` |
  | DLL 3 | `OTH.XForms.dll` | `1.26.1230.2` |
  | DLL 4 | `HosPrinter.dll` | `3.26.1230.2` |
  | EXE | `HospitalPrinter.exe` (`Printer`) | `3.26.1230.5` |
  | EXE | `Prescription.exe` (`Prescription`) | `3.26.1230.4` |
  | EXE | `Treatment.exe` (`Treatment`) | `4.26.1230.3` |
  | EXE | `Diagnose.exe` (`Diagnose`) | `3.26.1230.3` |
  | EXE | `DH.Laboratory.exe` (`Laboratory`) | `3.26.1230.0` |
- **Tài liệu hướng dẫn:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan)

---

### Phần 2 — Chi tiết thay đổi

- ✨: [TOLAPTRINH#309 | PR #900] Bổ sung `XemTaiLieuResult`, `XemTaiLieuChiTiet(..., layTep)` và `LayPdfDaKyConHieuLuc(...)` trong `DH.ChuKySo/CallAPI.cs` (giữ nguyên chữ ký cũ `XemTaiLieu`/`LayPdfDaKy` đảm bảo tương thích nhị phân); tự chữa lệch trạng thái `3/4/5` trong `UnifiedPrintSignCoordinator.cs` (không ghi nhầm `state = 5` khi HTTP `5xx`/timeout); xử lý idempotent `KHONG_TIM_THAY`/`SAI_TRANG_THAI (4/5)` và quyền `moKhoaKhacEkip` trong `ClsXtraRPT.SignVerification.cs`; đồng bộ hủy UUID v7 trong `OTH.XForms/HosPrinter/callForm.cs` và `HosPrinter/Classes/MoKhoaHuyKySoHelper.cs`.
- 🐛: [TOLAPTRINH#308 | PR #901] Chuẩn hóa quy đổi `taikhoan → manv`, truyền đủ `Parameters.manv_truongkhoa`/`manv_giamdoc` và `DataSet("GiayRaVienBANT")` trên 4 form `FrmTKBANTChung`/`PHCN`/`RHM`/`YHCT` và `ClsDhEmrOutpatientHelper.cs`; chặn marker động evaluate rỗng `<<SIGN:n:>>` bằng `XMsgBox.Warn` trong `ClsXtraRPT.SignBrickExtractor.cs`/`ClsXtraRPT.chukyso.cs`; cập nhật preset & validator (`TRAP_11`/`TRAP_12`) trong `OTH/ClsXtraRPT/DesignerTools/`; escape HTML (`WebUtility.HtmlEncode`) cho marker `<<SIGN:...>>` trong `XFrmMsgBox` (`c2621226d`) để `<<SIGN:178>>` hiển thị nguyên văn thay vì `[ >]`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/308
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/309
- 📗: Zero-DDL 100% — tương thích PostgreSQL `9.4+`, không thêm/sửa bảng, cột hay SQL nâng cấp; tái sử dụng `current.uuid_state` và `current.dmcts` hiện hữu.
- 📕: E2E ký số thật `0% PII`, `15/15` ảnh S3 `HTTP 200` (bucket `ohau27.08` & `votranh415`), `outboundGuard` 100% host test `192.168.50.88:5441` (`0` traffic CA/HĐĐT prod):
  - **PR #900 / TOLAPTRINH#309 (8 ảnh):**
  - ![SC3 legacy rec==null OK](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-988_sc3_legacy_rec_null_ok_clean.png)
  - ![SC4 mokhoact before](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-989_sc4_mokhoact_before.png)
  - ![SC4 resigned after unlock](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-991_sc4_resigned_after_unlock_clean.png)
  - ![SC5 mokhoa confirm popup](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-992_sc5_mokhoa_confirm_popup_clean.png)
  - ![SC5 resigned after race](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-993_sc5_resigned_after_race_clean.png)
  - ![SC6 PDF real signatures v2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-item-378-realsign/202612300811-996_sc6_pdf_real_signatures_v2_clean.png)
  - ![Item 378 printer regression v1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612300740-capture_item378-printer_1798616091941.png)
  - ![Item 378 printer regression v2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300740-capture_item378-printer-v2_1798616389464.png)
  - **PR #901 / TOLAPTRINH#308 (7 ảnh):**
  - ![Item 374 real S1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300851-732_capture_item374-real_1798620641794.png)
  - ![Item 374 real S2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300856-734_capture_item374-real_1798620998816.png)
  - ![Item 374 r2fresh S3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300822-730_capture_item374-r2fresh_1798618951129.png)
  - ![Item 374 real S4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300858-735_capture_item374-real_1798621115306.png)
  - ![Item 374 pre 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612300751-capture_item374-pre_1798617080098.png)
  - ![Item 374 pre 2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300752-capture_item374-pre_1798617113582.png)
  - ![Item 374 77154 bound synthetic](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612300751-giayravien_77154_bound_synthetic.png)

## [v.3.26.1230.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612302-NasDHSolutions.json)</sup></sup></sub>
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#283)
- **Mục đích & màn hình:** `Diagnose.exe` (tích hợp `DH.ReportCLS` — `ClsHinhAnh.cs`, `clsPrintInfo.cs`) — phát hành đồng bộ chuẩn hóa luồng ký số kết quả CĐHA (Siêu âm, X-Quang, CT, MRI, Nội soi, CN Hô hấp, Monitor) theo nguyên tắc **3 tầng DH-EMR**.
- **Mặc định bật/tắt:** Kích hoạt theo tham số hiện hành `cks.url` (địa chỉ `dh-chukyso-go`) và `cks.ketquacls` (`0`: tắt, `1`: thủ công, `2`: tự động ký). Quy trình trình ký tuân tự do Tầng 3 (`EMR_KY_THEO_QUY_TRINH`) quyết định.
- **Yêu cầu CSDL / dịch vụ:** **Zero-DDL 100%** (PostgreSQL 9.4+). Tương thích `dh-chukyso-go v1.26.1228.1+`, `dh-emr-web-go` (`a134ab52ed`), `XtraRPT` (`PR #848`+) và `DH.ReportCLS v3.26.1230.1`.
- **Hướng dẫn:** [Wiki dh-assets/dh-huong-dan](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki) · Đặc tả: [Mo-ta-chuan-hoa-ky-so-emr-3-tang-4-nhom-tolaptrinh-283.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-chuan-hoa-ky-so-emr-3-tang-4-nhom-tolaptrinh-283.md)
---
### Phần 2 — Chi tiết thay đổi
- ✨: [Diagnose | TOLAPTRINH#283] Phát hành đồng bộ `Diagnose.exe` kèm `DH.ReportCLS v3.26.1230.1`: chuẩn hóa `MaNvTrinhKy = XtraRPT.Xtra.GetManvByTaikhoanlv(taikhoan)`, bổ sung `TenPhieu`, chuẩn hóa `pModule = Diagnose` ở `ClsHinhAnh.cs` và `clsPrintInfo.cs`.
- 🐛: Khắc phục lỗi P0 mạo danh tài khoản đăng nhập (`taikhoan = tkKq`) tại `clsPrintInfo.cs`, bỏ gán nhầm `TenNvTrinhKy` và bỏ khóa cứng `NguoiKyTheoThuTu[1/2]` ở cả `ClsHinhAnh.cs` và `clsPrintInfo.cs`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/283
- 📗: Zero-DDL 100%. Kiểm chứng `EXPLAIN ANALYZE` trên `pkpn_26122026_full`: `current.chidinhcls` (`Index Scan`, `0.573 ms`), `current.pskhamha` (`Index Scan`, `0.236 ms`).
- 📕: Đã kiểm chứng E2E trên `pkpn_26122026_full` cả Case 1 (`192.168.50.88:5441`, `DA_KY_DU`, đủ `DHEmrContext`) và Case 2 (`dh-chukyso-go`: `tknhu5` → `DA_KY`, `admin`/`dhkiet` → `DA_TRINH_KY`) + Web EMR `dh-emr-web-go` (`0% PII`):
  - ![E2E Case 1 ClsHinhAnh & Case 2 DA_KY / DA_TRINH_KY (0% PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-283/202612300659-922_composed-283-v3-case1-case2.png)
  - ![E2E Web EMR dh-emr-web-go PHIEU_DIENTIM DA_KY (0% PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-283/202612300713-924_composed-283-v3-web-emr-phieu-dientim.png)
  - ![E2E Trước/Sau DH.ReportCLS (0% PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-283/202612300423-909_composed-283-before-after-reportcls-v2.png)
  - ![E2E dh-emr-web-go Case 3 (0% PII)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-283/202612300609-911_dh_emr_web_go_case3_clean.png)

## [v.3.26.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612301-NasDHSolutions.json)</sup></sup></sub>

### Diagnose.v.3.26.1230.1 — Thống nhất View URL & QR PACS đa hãng, sửa log #73869 & tồn đọng #67482 (YEUCAU#1138 · PR #898)

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Ghi chú bản patch:** Bổ sung đầy đủ nhật ký phát hành trong git commit message & kích hoạt bot `@dhgitea` tự đăng link tải (`0` đổi mã nguồn C#, `0` rebuild 5 DLL tầng dưới đã xanh trên `dhlibraries`).
- **Mục đích:** Xử lý dứt điểm lỗi ghi log `pacs_message_log` (`#73869`), tồn đọng `GET_RESULT` / retry Việt Tiến (`#67482`), gỡ popup giả `UNSUPPORTED_BY_PARTNER`, và thống nhất 1 luồng View URL & mã QR (`Parameters.qrcode`) cho mọi hãng PACS (`VIETTIEN_REST`, `SAVINA_MODERN`, `ECO_HL7`, `VIETRAD`).
- **Phạm vi ảnh hưởng:** `HospitalAdmin` (`XFrmOptionPACS` Tab 2/3) và `Diagnose` (`FrmDanhSach`, `FrmPACSView`, in phiếu kết quả `DH.ReportCLS`, 5 form CĐHA). Giữ nguyên 100% nhánh Legacy & 5 BV QR cũ.
- **Mặc định an toàn:** **`Zero-DDL 100%`** (PostgreSQL `9.4+`, JSON `current.coderun['EOptionPACS']`); `VIETTIEN_REST` hết popup giả ngay khi cập nhật; **tự mở link film & in QR mặc định tắt opt-in** cho tới khi KTV tick trên Tab 3 `3. Mapping Nhóm Máy (dmloaicls)`; `LogDetailedPayload` mặc định bật `true` và che 100% secret/`X-Api-Key` (`false` chỉ ghi tóm tắt 0% PII).
- **Thiết kế mẫu in QR:** Dùng lại nút **`Chèn mã QR → QR PACS / Kết quả (Parameters.qrcode)`** đã có sẵn trên 5/5 Report Designer (không cần sửa `OTH`/`XtraRPT`).
- **Tài liệu đặc tả DH-02:** [Mo-ta-yeucau-1138-viettien-modern-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md)
- **Bảng phiên bản tương thích (DAG 7 repo code):**

| Tầng | Module | Tập tin | Phiên bản trước | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.Entity` | `OTH.Entity.dll` | `1.26.1230.0` | `1.26.1230.1` |
| 1 | `DH.PublicCLS` | `DH.PublicCLS.dll` | `3.26.1228.0` | `3.26.1230.1` |
| 2 | `OTH.XForms.v.1.0` | `OTH.XForms.v.1.0.dll` | `1.26.1230.0` | `1.26.1230.1` |
| 2 | `DH.ReportCLS` | `DH.ReportCLS.dll` | `3.26.1229.0` | `3.26.1230.0` |
| 2 | `Utilities.Executable` | `Utilities.Executable.dll` | `1.26.1229.1` | `1.26.1230.0` |
| 3 | `HospitalAdmin` | `HospitalAdmin.exe` | `3.26.1230.1` | `3.26.1230.2` |
| 3 | `Diagnose` | `Diagnose.exe` | `3.26.1230.0` | `3.26.1230.1` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Diagnose | `PR #898` · patch phát hành] Phát hành `Diagnose.exe v.3.26.1230.1` — bản patch bổ sung đầy đủ nhật ký phát hành trong git commit message & xoay `docs/README.md` chuẩn để kích hoạt `@dhgitea` tự đăng link tải + ảnh E2E lên `YEUCAU#1138` (**0 đổi mã nguồn C#**, 0 rebuild 5 DLL tầng dưới đã xanh trên `dhlibraries`).
- 🐛: Khắc phục thiếu thân nhật ký & dòng bare URL issue trong commit message bản `v.3.26.1230.0` (`68a3753d6b`) khiến `@dhgitea` không đăng thông báo phát hành; đóng gói đầy đủ sửa log `#73869`, tồn đọng `#67482`, gỡ popup giả `UNSUPPORTED_BY_PARTNER`, tháo deadlock `QUERY` và in mã QR đa hãng (`Parameters.qrcode`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: Zero-DDL 100% (tương thích PostgreSQL `9.4+`). `EXPLAIN (ANALYZE, BUFFERS)` trên `tuan_pkba2_102026:5433`: `Index Scan using idx_pacs_log_order on pacs_message_log`, `Execution Time: 0.113 ms`, `Buffers: shared hit=2`, `0 Seq Scan`. 0 query/HTTP khi `maloai` tắt trên Tab 3.
- 📕: Unit test `59/59 PASS`, MSBuild Release 0 lỗi (7/7 project), review độc lập chỉ-đọc đã xử lý dứt điểm `P0 #1`, `P1 #2` và các mục `P2`, DevExpress v17.1 QR proof (`VIETTIEN` cache `10->11->11`, `SA` tắt `11->11`, `Legacy` `11->11`, timeout fail-open `3513 ms`). Đầy đủ **9/9 ảnh E2E S3 (`HTTP 200`, `0% PII`, `0` video)**:

  1. ![So sánh Trước / Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1430_debug-image-diagnose-yc1138-compare-before-after.png)
  2. ![Trước sửa — UNSUPPORTED_BY_PARTNER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1420_debug-image-diagnose-yc1138-case1-before-unsupported.png)
  3. ![Tab 3 XFrmOptionPACS — Tự mở link film + In mã QR PACS](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1422_debug-image-admin-xfrmoptionpacs-yc1138-tab3-qr-col.png)
  4. ![Tab 2 Việt Tiến — Mẫu link xem film + nút chèn nhanh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1423_debug-image-admin-xfrmoptionpacs-yc1138-tab2-viettien.png)
  5. ![Tab 3 — Cảnh báo vàng IP nội bộ LAN](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1424_debug-image-admin-xfrmoptionpacs-yc1138-tab3-lan-warn.png)
  6. ![Sau sửa — CH131 GET_RESULT OK, RAM cache 0 HTTP lần 2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1427_debug-image-diagnose-yc1138-case2-after-viewer.png)
  7. ![Sau sửa — CREATE CH103 đủ JSON id=50 (0 lộ API key)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1428_debug-image-diagnose-yc1138-case2-create-log.png)
  8. ![Sau sửa — HTTP 400 error body id=51](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1429_debug-image-diagnose-yc1138-case3-http400-body.png)
  9. ![2x2 DevExpress v17.1 XRBarCode QR đa hãng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-debug-image-report-yc1138-qr-multiprovider.png)

---

## [v.3.26.1229.1]()

### Nhật ký phát hành Diagnose.exe v.3.26.1229.1 · 2026-12-26

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- Mở **Chẩn đoán → Kết quả**. Trong 16 form trả kết quả, nút **Tiền sử CLS** (`btnTienSu`, **Alt+T** hoặc **F8**) nằm cạnh **Bỏ qua** khi nhập/sửa hoặc **Đóng** khi xem.
- Cửa sổ **Tiền sử CLS** chọn **★ Cùng DV / vùng (N)** khi có dữ liệu phù hợp. Chọn **Tất cả theo lượt (K)** để duyệt kết quả theo lượt khám. Khi N=0, cửa sổ tự chọn danh sách theo lượt và hiển thị thông báo. Chuyển phạm vi bằng **Máy này** hoặc **Tất cả CĐHA**.
- Chọn một dòng để xem **Mô tả**, **Kết luận** và **Lời dặn** dạng văn bản. Dùng splitter để điều chỉnh chiều cao khung chi tiết. Mở phiếu bằng nút **Xem** trên dòng, nút **Xem phiếu KQ**, nhấp đúp hoặc **Enter**.
- Tính năng có hiệu lực mặc định, dùng dữ liệu và chỉ mục hiện có theo **Zero-DDL**. Giữ khả năng tương thích cho ba nhóm khách hàng đang triển khai, chữ ký constructor 12 tham số và cách mở cửa sổ MDI từ `FrmDanhSach`.
- Triển khai cùng Utilities.Executable.dll v.1.26.1229.1. Diagnose nạp DLL từ dhlibraries theo tham chiếu hiện có.

### Phần 2 — Chi tiết thay đổi

- ✨: Phát hành Diagnose.exe đồng bộ với Utilities.Executable.dll v.1.26.1229.1 để đưa chức năng Tiền sử CLS vào phân hệ Chẩn đoán.
- 🐛: Chuyển RTF trong Mô tả, Kết luận và Lời dặn thành văn bản. Khi mở phiếu, dùng thông tin của dòng được chọn, gồm khóa kết quả và kỳ kế toán.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/301

#### Ảnh kiểm chứng E2E · 10/10 HTTP 200 · 0% PII · 0% QR

1. [Bảng ưu tiên ở 1024×768](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290812-972_item355_final_priority_1024.png)
2. [Lời dặn dạng văn bản](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290812-973_item355_final_plain_loidan_1024.png)
3. [Xem phiếu kết quả](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290812-971_item355_final_preview_report.png)
4. [Chuyển sang toàn bộ lượt khi N=0](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290820-975_item355_final_fallback_n0.png)
5. [Cảnh báo khi K=0](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290820-977_item355_final_warning_k0.png)
6. [Đối chiếu thanh nút trước và sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290820-974_item355_baseline_toolbar_comparison.png)
7. [Thanh nút Siêu âm ở chế độ nhập](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290820-976_item355_final_add_toolbar.png)
8. [Điện tim ở 1024×768](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290812-970_item355_final_dtdn_1024.png)
9. [X-quang ở 1024×768](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290820-978_item355_final_xquang_1024.png)
10. [Nội soi tai mũi họng ở 1024×768](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/item355/202612290822-979_item355_final_tmh_1024.png)

---

#

## [v.3.26.1229.0]()

### v.3.26.1229.0 — 1 payload ký số 3 tầng thống nhất + sửa #287 và view giaycv_tt01 (TOLAPTRINH#282 · TOLAPTRINH#287 · PR #869)

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):** `Prescription` → **Khám bệnh** (`FrmKhamBenh`: Phiếu hẹn, Phiếu thỏa thuận TT), **Bệnh án Ngoại trú** (`FrmBenhAnNgoaiTru`: Phiếu theo dõi điều trị TT32 `36/BV2`, `FrmTKBANTRHM` / `FrmTKBANTYHCT` nút **Tóm tắt** `52/BV2`), **Chuyển viện** (`FrmChuyenVien` → **In - Ký số** `giaycv_tt01`); `Diagnose` → **Chẩn đoán** (`FrmDanhSach` → **Kết quả** Siêu âm); `Treatment` (đồng bộ thư viện ký số 3 tầng nội trú).
- **Mục đích:** Chuẩn hóa kiến trúc ký số **3 tầng** với **1 payload duy nhất** từ DH-HIS gửi lên dịch vụ ký số Go (`manv_dang_nhap`, `nguoi_thao_tac`, `luot_ky[]` sắp xếp rõ `thu_tu`, `vai_tro`, `vi_tri_kyso`, `thoi_gian_ky`, `uuid`, `du_lieu_dac_ta`, PDF). Dịch vụ ký số Go tự quyết định duy nhất theo biến môi trường **`EMR_KY_THEO_QUY_TRINH`**: `false` = ký thẳng theo `thu_tu` bằng `current.dmcts` (kể cả khi người đăng nhập như `admin`/`00` chưa có CTS, ghi đủ dual-audit `manv_trinhky=00`, `ky_thay=true`); `true` = trình ký tuần tự `DA_TRINH_KY`, không ký thay.
- **Cấu hình & tương thích:**
  - **Yêu cầu CSDL:** **`Zero-DDL 100%`** (không thêm bảng/cột/index, tương thích PostgreSQL `9.4+`).
  - **Biến môi trường:** **KHÔNG thêm** `EMR_CHO_PHEP_KY_THAY`. **CHỈ** dùng duy nhất **`EMR_KY_THEO_QUY_TRINH`** trên dịch vụ ký số Go.
  - **Tương thích dịch vụ ký số Go:** Bắt buộc cập nhật **`dh-chukyso-go >= 1.26.1229.0`** đồng bộ với bộ 6 repo C# này.
- **Lưu ý kiểm tra riêng (không chặn bản phát hành này):**
  - Tại `Prescription/Forms/FrmChuyenVien.cs:2103`, nút **In - Ký số** vẫn truyền `pInTrucTiep=true` nên ký thẳng (cả `DA_KY` và `DA_TRINH_KY` đều chạy đúng) mà chưa mở hộp kiểm chứng `XFrmPdfSignVerification`.
  - Log dịch vụ Go PocketBase ghi nhận `PAdES valid=false, sigs=1` trên tệp xuất bản QR của `giaycv_tt01` (`ENV 1`) — theo dõi riêng phía kiểm định PAdES/QR.
  - Bố cục trang 2 trắng & ẩn `xrLabel20` của `Prescription_PhieuThoaThuanTT` là đặc thù mẫu XML gốc (đã tách theo dõi riêng).
- **Bảng phiên bản đồng bộ (6 repo DAG — PR #869):**

| Tầng | Module | Phiên bản mới |
| :---: | :--- | :--- |
| 1 | `XtraRPT.dll` | `v.3.26.1229.0` |
| 2 | `DH.XML4750.dll` | `v.1.26.1229.0` |
| 3 | `HospitalToaThuoc.dll` | `v.1.26.1229.0` |
| 4 | `Prescription.exe` | `v.3.26.1229.0` |
| 4 | `Diagnose.exe` | `v.3.26.1229.0` |
| 4 | `Treatment.exe` | `v.4.26.1229.0` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: Đóng gói lại theo cây DAG để đồng bộ XtraRPT.dll v.3.26.1229.0 cho phân hệ Chẩn đoán hình ảnh / Siêu âm (đã E2E PASS cả 2 ENV: ENV 1 DA_KY_DU 438+253, ENV 2 DA_TRINH_KY chờ 438).
- 🐛: Gỡ bỏ hoàn toàn chặn cục bộ `choPhepKyThay=false` / `enforceAccountLock` và không đổ oan thiếu CTS cho `00` (`admin`) khi không nằm trong `luot_ky[]`; giữ nguyên `IsSubmittedForApproval=true` khi server trả đồng thời `DA_TRINH_KY` + `manv_thieu_cts[]`; không rơi về fallback plaintext CTS khi gặp lỗi server (`TIMEOUT`, `HTTP_ERROR`, `NETWORK_ERROR`, `UNAUTHORIZED`, `VALIDATION_ERROR`).
- 🐛: Mở lại màn hình ký số trên `FrmTKBANTRHM` và `FrmTKBANTYHCT` ngay cả khi `EmrBant.BatHoSoEmrTaiKhamBenh=false` (sửa `TOLAPTRINH#287`); giữ nguyên bố cục không đụng `dhlibraries`/`otherlibraries` hay `dh-javascript-sources`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/282
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/287
- 📗: Kiểm thử E2E Vòng 4 (tài khoản `admin`/`00`, `in_dmcts=false`, Zero-DDL, `0% PII`, `0% QR`): **ENV 1 (`EMR_KY_THEO_QUY_TRINH=false`)** đạt **7/7 phiếu `DA_KY` / `DA_KY_DU`** (`9/9` dòng `emr_trinhky` `trang_thai=2`, `manv_trinhky=00`, `ky_thay=true`, `TT32` mở lại trả file cache `22 ms`, `0` popup `00` thiếu CTS, `8` `POST /kyso → 200`, `0` HTTP `400`); **ENV 2 (`EMR_KY_THEO_QUY_TRINH=true`)** cùng bộ C# đạt **5/5 phiếu `DA_TRINH_KY`** (`7/7` dòng `emr_trinhky` `trang_thai=1`, `ky_thay=null`, `6` `POST /kyso → 200`, `0` HTTP `400`).
- 📕: Zero-DDL — không phát sinh script SQL thay đổi cấu trúc CSDL.

### Ảnh kiểm chứng E2E Vòng 4 (12/12 HTTP 200 · 0% PII · 0% QR)

- ENV 1 (false) — `Prescription_PhieuHen` (`DA_KY`, `1/1p`, `admin`/`00` ký qua BS `318`):
  ![ENV 1 (false) — Prescription_PhieuHen (DA_KY, 1/1p, admin/00 ký qua BS 318)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612290104-616_capture_r4-rx_1798506269461.png)
- ENV 1 (false) — `Prescription_PhieuThoaThuanTT` (`DA_KY`, `admin`/`00` ký qua BS `318`):
  ![ENV 1 (false) — Prescription_PhieuThoaThuanTT (DA_KY, admin/00 ký qua BS 318)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612290105-618_capture_r4-rx_1798506327286.png)
- ENV 1 (false) — `XRptPhieuTheoDoiDieuTriTT32` (`DA_KY_DU`, `admin`/`00` ký qua BS `626`, mở lại trả cache `22 ms`):
  ![ENV 1 (false) — XRptPhieuTheoDoiDieuTriTT32 (DA_KY_DU, admin/00 ký qua BS 626, mở lại trả cache 22 ms)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290107-620_capture_r4-rx_1798506411068.png)
- ENV 1 (false) — `SieuAm` `SA201` (`DA_KY_DU`, `admin`/`00` ký qua BS `438` + `253`):
  ![ENV 1 (false) — SieuAm SA201 (DA_KY_DU, admin/00 ký qua BS 438 + 253)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290114-627_capture_r4-diag_1798506825724.png)
- ENV 1 (false) — `Prescription_TomTatBANTRHM` (`#287`, `DA_KY`, `BatHoSoEmrTaiKhamBenh=false`, BS `516`):
  ![ENV 1 (false) — Prescription_TomTatBANTRHM (#287, DA_KY, BatHoSoEmrTaiKhamBenh=false, BS 516)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290108-623_capture_r4-rx_1798506505308.png)
- ENV 1 (false) — `Prescription_TomTatBANTYHCT` (`#287`, `DA_KY`, `BatHoSoEmrTaiKhamBenh=false`, BS `524`):
  ![ENV 1 (false) — Prescription_TomTatBANTYHCT (#287, DA_KY, BatHoSoEmrTaiKhamBenh=false, BS 524)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612290109-624_capture_r4-rx_1798506556596.png)
- ENV 2 (true) — `SieuAm` alert `DA_TRINH_KY` (chờ cấp 1 NV `438`):
  ![ENV 2 (true) — SieuAm alert DA_TRINH_KY (chờ cấp 1 NV 438)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612290115-628_capture_r4-diag_1798506922063.png)
- ENV 2 (true) — `SieuAm` PDF chưa ký (`Ký lần 1` còn sáng):
  ![ENV 2 (true) — SieuAm PDF chưa ký (Ký lần 1 còn sáng)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290116-630_capture_r4-diag_1798506956263.png)
- ENV 2 (true) — `Prescription_PhieuHen` alert `DA_TRINH_KY` (chờ cấp 1 NV `318`):
  ![ENV 2 (true) — Prescription_PhieuHen alert DA_TRINH_KY (chờ cấp 1 NV 318)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612290116-629_capture_r4-rx_1798506947907.png)
- ENV 2 (true) — `XRptPhieuTheoDoiDieuTriTT32` idempotent alert `DA_TRINH_KY` (chờ cấp 1 NV `626`):
  ![ENV 2 (true) — XRptPhieuTheoDoiDieuTriTT32 idempotent alert DA_TRINH_KY (chờ cấp 1 NV 626)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612290117-632_capture_r4-rx_1798507037101.png)
- ENV 2 (true) — `Prescription_TomTatBANTRHM` alert `DA_TRINH_KY` (chờ cấp 1 NV `516`):
  ![ENV 2 (true) — Prescription_TomTatBANTRHM alert DA_TRINH_KY (chờ cấp 1 NV 516)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290119-633_capture_r4-rx_1798507122391.png)
- ENV 2 (true) — `Prescription_giaycv_tt01` alert `DA_TRINH_KY` (chờ cấp 1 NV `574`):
  ![ENV 2 (true) — Prescription_giaycv_tt01 alert DA_TRINH_KY (chờ cấp 1 NV 574)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/bridge-debug/202612290120-634_capture_r4-rx_1798507223667.png)

## [v.3.26.1228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612281-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Cho phép cấu hình ánh xạ nhóm máy PACS (**Tab 3 `XFrmOptionPACS` — `Mapping Nhóm Máy (dmloaicls)`**) có hiệu lực đầy đủ khi bệnh viện dùng kết nối **`ECO_HL7`** (cả khi gửi chỉ định mới `CREATE_ORDER` lẫn hủy chỉ định `CANCEL_ORDER`, trường `OBR-24`), đồng thời giữ an toàn mặc định ECO và chặn ký tự đặc biệt HL7 làm lệch bản tin.
- **Phạm vi ảnh hưởng:** Tab 3 `XFrmOptionPACS` (`HospitalAdmin`) và luồng gửi/hủy chỉ định `ECO_HL7` (`Diagnose`, `Prescription`, `Treatment`, `Register`, `Fees`). Giữ nguyên `ORC-5=SC` khi gửi mới và `ORC-5=CA` khi hủy.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — cấu hình lưu trong JSON `current.coderun` (`code = 'EOptionPACS'`), **0 query phát sinh mới** (dùng cache RAM TTL 60s sẵn có của `PacsOptionHelper`), tương thích hoàn toàn **PostgreSQL `9.4+`**.
- **Tương thích ngược:** Các bệnh viện `ECO_HL7` cũ **chưa có** hoặc để `ModalityGroupMap = null` vẫn giữ nguyên ánh xạ chuẩn ECO (`XQ/XQKTS → DX`, `CCT → CT`, `MRI → MR`, `SA → US`, `NS1 → ES`, `NS2 → ED`, `DT → ECG`, `DN → EEG`, `LX/CN/LHN/TL/DC → OT`, `MG → DX`); mở `XFrmOptionPACS` không còn tự bơm bộ mặc định VIETRAD (`XQ → DR`, `DT → TDCN`...).
- **Lưu ý quan trọng cho Tổ Triển Khai:** Rà soát lại **Tab 3 `Mapping Nhóm Máy (dmloaicls)`** tại các bệnh viện đang bật `ECO_HL7` mà **trước đây đã từng lưu giá trị nháp / thử nghiệm** (ví dụ `CCT → CTXXX` trên `emr_omon`) trước khi đưa vào vận hành chính thức, vì từ bản này `ECO_HL7` sẽ gửi đúng giá trị đã cấu hình trên Tab 3 vào `OBR-24`.
- **Bảng phiên bản tương thích (9 repo DAG — `PR #862` / `e2fb0abb1f`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | 1 | `OTH.Entity.dll` | `v.1.26.1228.1` |
  | 1 | `DH.PublicCLS.dll` | `v.3.26.1228.0` |
  | 2 | `OTH.XForms.v.1.0.dll` | `v.1.26.1228.2` |
  | 3 | `HospitalAdmin.exe` | `v.3.26.1228.4` |
  | 3 | `Diagnose.exe` | `v.3.26.1228.1` |
  | 3 | `Prescription.exe` | `v.3.26.1228.1` |
  | 3 | `Treatment.exe` | `v.4.26.1228.2` |
  | 3 | `Register.exe` | `v.3.26.1228.0` |
  | 3 | `Fees.exe` | `v.3.26.1228.1` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Diagnose | `PR #862` (`e2fb0abb1f`)] Phát hành `Diagnose.exe v.3.26.1228.1`: Đóng gói phát hành `Diagnose.exe v.3.26.1228.1` tích hợp bộ DLL `PR #862` (`OTH.Entity v.1.26.1228.1`, `DH.PublicCLS v.3.26.1228.0`, `OTH.XForms.v.1.0 v.1.26.1228.2`). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục lỗi `ECO_HL7` bỏ qua `ModalityGroupMap` khi gửi mới (`DO56/LX` gửi `OBR-24=OT` thay vì `SC`, `CH3079/CCT` gửi `OBR-24=CT` thay vì `CTXXX`) và gửi thô `LX`/`CCT` khi hủy; chặn lệch số cột `|` bằng `SanitizeHl7Modality()` (`| ^ ~ \ &` + `char.IsControl`); vá P1 #1 tại `XFrmOptionPACS.LoadDataFromDB()` tránh ghi đè mặc định VIETRAD vào `current.coderun` của BV `ECO_HL7` cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1165
- 📗: Zero-DDL 100% — JSON `current.coderun` (`code = 'EOptionPACS'`), 0 query DB phát sinh mới (`EXPLAIN (ANALYZE, BUFFERS)`: `0.097 ms`, `shared hit=2`).
- 📕: Unit test `Yc1165Tests` **153/153 PASS**, review độc lập chỉ-đọc **`APPROVE_WITH_NOTES` (`0 P0 / 0 P1`)**, E2E WinForms trên clone `tmp_repro_yc1165` (`dh-his-bridge v3.31.3`, mock loopback, `0% PII`, **6/6 ảnh S3 `HTTP 200`**):
  1. ![So sánh Trước / Sau (Case 1 vs Case 2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1292_debug-image-diagnose-yc1165-compare-before-after.png)
  2. ![Case 1 — Trước sửa (DO56→OT, CH3079→CT)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1288_debug-image-diagnose-yc1165-case1-before-clean.png)
  3. ![Case 2 — XFrmOptionPACS Tab 3 (ECO_HL7, caption/hint mới, SC)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1289_debug-image-admin-xfrmoptionpacs-yc1165-tab3-eco.png)
  4. ![Case 2 — XFrmOptionPACS Reset mặc định ECO_HL7](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1290_debug-image-admin-xfrmoptionpacs-yc1165-reset-eco.png)
  5. ![Case 2 — Sau sửa (DO56→SC, CH3079→CTXXX CREATE & CANCEL)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1291_debug-image-diagnose-yc1165-case2-after.png)
  6. ![Vá P1 #1 — Mở XFrmOptionPACS ECO_HL7 (ModalityGroupMap=null) giữ Mặc định ECO](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281230-1293_debug-image-admin-xfrmoptionpacs-yc1165-eco-null-map-safe.png)

<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612270-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Vá trọn bộ **6 lỗi** liên quan tới kết quả CĐHA/Nội soi và phiếu PTTT trên `Diagnose`: (1) `Hủy KQ` mất dòng trên danh sách chờ hủy, (2) khóa nút `Xem KQ` ngoài danh sách sau khi hủy phiếu PTTT, (3) `Prescription`/`Treatment` xóa lọt chỉ định CLS đã có kết quả, (4) in/ký số mẫu `06/BV-02` / `01/BV2` rơi về tài khoản `00`, (5) chặn `Chỉnh`/`Hủy` khi người lập phiếu lệch bác sĩ trực/người lưu KQ/ê kíp/Admin (**Mức B**), và (6) mất `Mã máy` (`phauthuat.mamay`) trên phiếu PTTT tự sinh.
- **Phạm vi ảnh hưởng & an toàn:** Áp dụng cho `Diagnose`, `Prescription`, `Treatment`. Bảo toàn đầy đủ khóa phiếu `01/BV`, chặn người ngoài khoa không thuộc ê kíp/Admin, và giữ nguyên hành vi reset `dath = 0` đối với chỉ định `PT/TT` thuần (không có kết quả CĐHA/Nội soi).
- **Cấu hình & tham số:** Không cần bật/tắt tham số mới.
- **CSDL:** `Zero-DDL` (không yêu cầu chạy script SQL, tương thích PostgreSQL `9.4+`).
- **Phiên bản phần mềm tương thích (PR #828 / `dfb0fccd2`):** `DH.DALCLS v3.26.1227.0`, `HosPre.DataAccess v1.26.1227.0`, `Utilities.Executable v1.26.1227.0`, `Diagnose v3.26.1227.0`, `Prescription v3.26.1227.0`, `Treatment v4.26.1227.0`.
- **Tài liệu:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki).

---

### Phần 2 — Chi tiết thay đổi

- ✨: [Diagnose | DH.DALCLS | Utilities.Executable] Đóng gói phát hành `Diagnose.exe v3.26.1227.0` đồng bộ `DH.DALCLS.dll v3.26.1227.0` và `Utilities.Executable.dll v1.26.1227.0` (`PA 1 + Mức B`, PR #828 / `dfb0fccd2`). Không thay đổi mã nguồn C# của `Diagnose.exe`.
- 🐛: Khắc phục trọn bộ 6 lỗi PTTT/CLS `Diagnose`: mất dòng `Hủy KQ`, khóa `Xem KQ`, rơi người thực hiện `06/BV-02`/`01/BV2` về tài khoản `00`, chặn `Chỉnh`/`Hủy` theo người lập lệch BS trực (**Mức B** qua `CoQuyenSuaHuyPhieuPTTT()` kèm guard `cungKhoa`), và mất `Mã máy` `phauthuat.mamay`. Giữ nguyên `LOI#1100` và `PR #826`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/250
- 📗: Zero-DDL — không thay đổi cấu trúc CSDL, tương thích PostgreSQL `9.4+`. Đã kiểm chứng `EXPLAIN (ANALYZE, BUFFERS)` dùng **Index Scan** (không `Seq Scan`) trên `pkpn_26122026_full` (`28.52 GB`), `pknp_26122026_full` (`39.03 GB`) và kế hoạch hợp lệ trên PG `9.4.26` (`an_thotnot_chuyenphong_25112025`).
- 📕: Kiểm chứng E2E WinForms thật (`dh-his-bridge`, `eInvoiceMode=block`, `blockSigning=true`, `0% PII`, PR #828 / `dfb0fccd2`, review độc lập `0 P0 / 0 P1`, **3/3 ảnh S3 HTTP 200**):
  1. ![Lỗi 1, 2, 3 — Hủy KQ, nút Kết quả, chặn xóa Prescription/Treatment](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-289/202612261604-292_item289_sheet1_loi1_loi2_loi3.png)
  2. ![Lỗi 4, 6 — In/ký số 06/BV-02 chọn đúng 607 và hiện Mã máy](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-289/202612261604-293_item289_sheet2_loi4_loi6_preview.png)
  3. ![Lỗi 5 Mức B — Phân quyền Chỉnh/Hủy và kiểm chứng 96152](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-289/202612261604-294_item289_sheet3_loi5_mucB_and_96152.png)

## [v.3.26.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612260-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[Diagnose | Utilities.Executable]` Đóng gói phát hành `Diagnose.exe` đồng bộ `Utilities.Executable.dll v.1.26.1226.0` (`175549c` / `dhlibraries 4a533d2`, Item #284 / PR #826): mở khóa gõ/sửa tay tự do 2 ô tên **Chẩn đoán phụ trước/sau PT-TT** (`txtKQCDoanPT`, `txtKQCDoanPSPT`) trên `FrmThuThuatPhauThuat` (`MaxLength = 1000`, `TabStop = true`, đồng bộ `ReadOnly`/`BackColor` tại 5 điểm `SetReadOnlyEditBox`, `Enter` focus ô tên & `F2` mở `FrmICDChon2`). Không thay đổi mã nguồn C# của `Diagnose.exe`.
- 🐛: Khắc phục lỗi nạp lại phiếu và bấm Hủy bị `TextChanged` ghi đè/xóa mất free-text CĐ phụ (`_isLoadingIcd`, `kqcdoanptOld`/`kqcdoanpsOld`, `HandleIcdLookupChanged` giữ nguyên free-text khi mã ICD rỗng/đang gõ dở); giữ nguyên hiển thị `kqcdoant + ';' + kqcdoanpt` trên Mẫu `06/BV-02` & Giấy cam kết PTTT TT32.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/250
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+` (khớp `current.phauthuat.kqcdoanpt`/`kqcdoanps varchar(1000)`, chặn lỗi PG `22001`).
- 📕: E2E WinForms thật trên `Diagnose.exe` (`tmp_repro_pttt_cdphu`, 6/6 TC PASS, 0% PII, 4/4 ảnh S3 HTTP 200, PR #826):
  ![TC1 — Edit mode mở khóa gõ tay CĐ phụ không cần mã ICD](https://toaphtkusnojnfctgvnz.storage.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-250/202612261253-01_freetext_no_icd_edit.png)
  ![TC2 — Mã ICD K29/J00 + sửa tay → Lưu → Reload giữ nguyên text](https://toaphtkusnojnfctgvnz.storage.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-250/202612261253-02_icd_plus_manual_reload.png)
  ![TC5A — Xem trước Mẫu 06/BV-02 hiển thị đúng kqcdoant;kqcdoanpt](https://toaphtkusnojnfctgvnz.storage.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-250/202612261253-03_print_06bv02.png)
  ![TC5B — Giấy cam kết PTTT TT32 hiển thị đúng kqcdoant;kqcdoanpt](https://toaphtkusnojnfctgvnz.storage.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-250/202612261253-04_giay_cam_ket_tt32.png)

## [v.3.26.1225.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612255-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612255-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612255-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Item #258 — PR #810 + PR #811] Đóng gói bản build mới đồng bộ OTH.v.1.26.1225.0 và XtraRPT.v.3.26.1225.1 (bổ sung bộ công cụ Report Designer Zero-Script: nút dropdown Chèn mã QR 3 preset + cảnh báo mềm khi lưu và dropdown Chèn chữ ký / EMR 8 lệnh + Wizard 5 kiểu gán người ký + Auto-add Parameter Confirm + Validator 10 bẫy).
- 🐛: Không thay đổi mã nguồn C# của EXE; cập nhật tham chiếu DLL mới nhất từ dhlibraries (OTH.dll, XtraRPT.dll).
- ☑: Item #258 (PR #810 + PR #811)
- 📗: Zero-DDL — không thay đổi CSDL.
- 📕: Áp dụng tự động trên tất cả màn hình Trình thiết kế mẫu in (XtraDesign, XtraDesignV2, DesignForm, XtraPrint, ClsXtraReport Bar/Ribbon).

## [v.3.26.1225.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612254-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612254-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612254-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp bản phát hành `Diagnose.exe` kèm `DH.ChuKySo.dll` (`v.24.26.1225.1`, commit `3a31e46`) lọc đúng `PHIEU_CHIDINH_CLS` trong `LaySigningTimeChiDinh`, parse chuẩn ISO-8601 có offset (`UTC Z -> UTC+7`) và log chẩn đoán 0% PII.
- 🐛: Khắc phục lấy nhầm giờ ký của `PHIEU_DIENTIM` (`07:31:10`) thay vì `PHIEU_CHIDINH_CLS` (`07:31:16`) khi `/get-metadata` trả nhiều bản ghi; giữ fallback an toàn khi không có bản ghi khớp.
- ☑: Item #261 — https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/229 (PR #809)
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng PASS 100% (0% PII): loopback HTTP 5/5 PASS & E2E WinForms `Diagnose.exe` ca thật `DT01` (BEFORE `08:40:00` → AFTER `07:31:16` → Case B fallback `07:31:10`; đủ 5/5 ảnh S3 HTTP 200 trong `DH.ChuKySo/docs/README.md`).

## [v.3.26.1225.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612253-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612253-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612253-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp bản phát hành `Diagnose.exe` kèm `XtraRPT.dll` (`v.3.26.1225.0`, commit `d037b7d`) bổ sung `SignEntry.SignedDocumentName`, chuẩn hóa `DemSoBuocKy` và bộ helper hủy ký thông minh `TryHuyKySoWithSmartFallback`.
- 🐛: Khắc phục lỗi hủy ký số phiếu XQuang (PKĐK Phương Nam `96148`) báo `Không tìm thấy tài liệu`: đồng bộ `SignedDocumentName` (cả QT10+QT4 lẫn fallback `_0`/`_0_1`), chỉ fallback candidate khi lỗi thật sự là không tìm thấy tài liệu và giữ nguyên lỗi gốc (`KHONG_CO_QUYEN`, `SAI_TRANG_THAI`, mạng/timeout), sửa `DemSoBuocKy` tránh trả `0` làm `isSaveFile=false` khi cùng BS chỉ định & KQ.
- ☑: Item #259 — https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/806
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng PASS 100% (0% PII): 3/3 Case WinForms E2E thật (`XFrmPdfSignVerification`), 14/14 loopback `Item259Verifier` và smoke test `Prescription.exe` (7/7 ảnh S3 HTTP 200 trong `XtraRPT/docs/README.md`).

## [v.3.26.1225.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp bản phát hành `Diagnose.exe` kèm `Utilities.dll` (`v.1.26.1225.3`, commit `36fee09`) bổ sung `ClsKhamCls.ApplyViewerHostOverride` cho `ReadHL7PACS_Savina`.
- 🐛: Khắc phục link xem ảnh Savina PACS (`FrmDanhSach.btnXemPACS_Click`) và mã QR PDF (`DH.ReportCLS` `ClsHinhAnh.cs`) dùng IP thay vì tên miền trong `ha.server_link_viewer`; chỉ thay `scheme://host[:port]`, giữ nguyên 100% `Path`, `Query` (`/view-images-h` & `his_code=0`) và `Fragment`, bảo toàn hành vi cũ khi tham số trống/không hợp lệ.
- ☑: Orca Item #258 (PKĐK Phương Nam `96148` — Savina PACS viewer host override)
- 📗: Zero-DDL 100%, không thêm SQL mới.
- 📕: Kiểm chứng 36/36 unit+loopback E2E PASS, 0 ảnh WinForms S3 (0% PII).

## [v.3.26.1225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp bản phát hành `Diagnose.exe` kèm `Utilities.dll` (`1.26.1225.2`, commit `e94f37c`) và các DLL liên quan của `TOLAPTRINH#247`.
- 🐛: Khắc phục `UPDATE current.chidinhcls SET mamay = :mamay` trong `ReadHL7PACS_Savina` (`Utilities/Classes/ClsKhamCls.cs`) lọc theo `ngaykcb = :ngaykcb` khi có `ngaykcb` hoặc `idpacs = :idpacs` đối với caller cũ (tránh cập nhật diện rộng nhiều lần chỉ định cùng `macls`).
- ☑: [TOLAPTRINH#247](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/247)
- 📗: Script SQL Admin `UpdateStruc` `Cap-nhat-cau-truc-CSDL-Admin-tolaptrinh-247-kqcls-noitru.sql` đã phát hành bản nháp `draft-tolaptrinh-247-kqcls-noitru-mamay` trên `FrmAppDriveFile`.
- 📕: Mô tả chi tiết: [Mo-ta-tolaptrinh-247-lis-pacs-xml3-fratoa-noitru.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-tolaptrinh-247-lis-pacs-xml3-fratoa-noitru.md).

## [v.3.26.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612250-NasDHSolutions.json)</sup></sup></sub>
- ✨: [PA 2] Tổng hợp thay đổi từ `OTH.Entity`, `DH.PublicCLS`, `OTH.XForms.v.1.0`, `DH.ReportCLS`, `Utilities`, `Utilities.Executable`: cấu hình mẫu link xem film PACS (`{ORC-2}`/`{OBR-2}`) & tự mở theo từng loại CLS (`dmloaicls`), kiểm tra an toàn URL, chống mở lặp 2 tab, tối ưu 0 query `GetIDPacs` khi `maloai` tắt tự mở, giữ bấm tay `Xem KQ PACS` luôn mở.
- 🐛: Vá P1 #4 (`OTH.Entity` thiếu `GetResultEndpoint`), bug `SavinaPacsProvider.BuildViewerUrl` map `{OBR-2}` sang `idpacs` và bỏ fallback chết `/viewer?order=`, vá P1 #6 thủ công (`OBX|^URL` khi pattern rỗng), sửa `UseMnemonic=false` trên nhãn xem trước `&service_id=`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1136#issuecomment-69251 (hdhiswork/YEUCAU#1136)
- 📗: Zero-DDL 100% (lưu JSON trong `current.coderun`, `code = 'EOptionPACS'`).
- 📕: 66/66 unit test PASS, Release DAG 13/13 build 0 lỗi, E2E loopback `127.0.0.1:18941` trên DB clone `tmp_repro_yc1136_69251` (0% PII):
  - Case 1 (pattern rỗng): 0 hit `/viewer?order=`, bấm tay fallback `/token` → `/get-result` → `/viewImgsH?...&source=obx_url`.
  - Case 2 (`CH967` `XQKTS`, `CH929` `CCT`): sinh đúng `ris_exam_id=<idpacs>&service_id=<idpacs>`, bảo toàn `GetResultEndpoint`.
  - Case 3 (`SI335` `SA`): 0 tự mở, 0 query `GetIDPacs`, bấm tay vẫn mở đúng URL.
  - Case 4 (`CH982` `MRI` `idpacs=""`, URL `javascript:alert(1)`): cảnh báo/chặn đúng.
  - Cấu hình URL mẫu `XFrmOptionPACS`: ![XFrmOptionPACS URL mẫu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250240-945_debug-image-admin-xfrmoptionpacs-savina-viewer-url-v3.png)
  - Chặn URL nguy hiểm (`javascript:alert(1)`): ![XFrmOptionPACS chặn URL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250240-943_debug-image-admin-xfrmoptionpacs-invalid-url-blocked-v2.png)
  - Tab 3 `Mapping Nhóm Máy (dmloaicls)`: ![XFrmOptionPACS Tab 3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250240-939_debug-image-admin-xfrmoptionpacs-tab3-auto-open.png)
  - Case 3 `SI335` (`SA`, không tự mở, 0 query `GetIDPacs`): ![SI335 SA không tự mở](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250257-940_debug-image-diagnose-si335-sa-no-auto-open-v2.png)
  - Case 2 & 3 bấm tay `Xem KQ PACS` trên `FrmDanhSach`: ![FrmDanhSach Xem KQ PACS](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250240-942_debug-image-diagnose-frmdanhsach-pa2-cases-clean.png)
---
- ✨: Đồng bộ luồng Lập phiếu PTTT tại `Diagnose` (`FrmThuThuatPhauThuat`) qua `DH.DALCLS`, `DH.XML4750`, `Utilities.Executable`: lọc ICD đã xóa, bổ sung CĐ phụ trước/sau, in Mẫu `06/BV-02` TT32 + `UnifiedPrintSignButtonHelper` (`YEUCAU#1130`), bật `Giấy cam kết PTTT TT32` và `prefill` BS chính.
- 🐛: Khắc phục tình trạng popup ICD lấy cả mã đã xóa, thiếu CĐ phụ, tự bật Crystal `MS: 14/BV-01` cũ và lỗi ngoại trú `xfrmGiayChapThuan_PhauThuat`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/250
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng E2E qua `dh-his-bridge` trên DB `pkpn_16122026_chuadoisoat_e2e` (0% PII). Tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-dong-bo-lap-phieu-pttt-diagnose-mau06-tt32.md
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmicdchon2-active13626.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmprintpreview-phieupttt-06bv02.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmthuthuatphauthuat-layout.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-xfrmgiaychapthuan-prefill.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmicdchon2-bacsi6.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmthuthuatphauthuat-cdphu.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-kyso-phieupttt-06bv02.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-prescription-regression-giaycamket.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-treatment-regression-giaycamket.png)

## [v.3.26.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ luồng Lập phiếu PTTT tại `Diagnose` (`FrmThuThuatPhauThuat`) qua `DH.DALCLS`, `DH.XML4750`, `Utilities.Executable`: lọc ICD đã xóa, bổ sung CĐ phụ trước/sau, in Mẫu `06/BV-02` TT32 + `UnifiedPrintSignButtonHelper` (`YEUCAU#1130`), bật `Giấy cam kết PTTT TT32` và `prefill` BS chính.
- 🐛: Khắc phục tình trạng popup ICD lấy cả mã đã xóa, thiếu CĐ phụ, tự bật Crystal `MS: 14/BV-01` cũ và lỗi ngoại trú `xfrmGiayChapThuan_PhauThuat`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/250
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng E2E qua `dh-his-bridge` trên DB `pkpn_16122026_chuadoisoat_e2e` (0% PII). Tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-dong-bo-lap-phieu-pttt-diagnose-mau06-tt32.md
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmicdchon2-active13626.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmprintpreview-phieupttt-06bv02.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmthuthuatphauthuat-layout.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-xfrmgiaychapthuan-prefill.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmicdchon2-bacsi6.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-frmthuthuatphauthuat-cdphu.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-diagnose-kyso-phieupttt-06bv02.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-prescription-regression-giaycamket.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-250/debug-image-treatment-regression-giaycamket.png)

## [v.3.26.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612230-NasDHSolutions.json)</sup></sup></sub>
- ✨: [PA A · Dồn nhật ký từ `DH.PublicCLS` & `Utilities`] Phân hệ CĐHA (`Diagnose`) khi `SAVINA_MODERN` gửi kết quả `ORU^R01` dùng builder riêng `SavinaPacsProvider.BuildHl7OruMessage(...)` thay cho `HL7Builder.BuildORU(...)`.
- 🐛: Sửa lỗi `OBX-5` chứa `\r` làm vỡ segment HL7 (38 → 8 segment) khi lưu kết quả ở `FrmChupCT` và các form CĐHA gọi `ExportHL7Report_Savina`; bảo toàn 100% Legacy (`92013`/`96148`/`96152`) và các provider khác.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1136#issuecomment-68120 (hdhiswork/YEUCAU#1136)
- 📗: Zero-DDL / 0 SQL mới.
- 📕: Đã kiểm chứng trước/sau qua `dh-his-bridge` loopback `127.0.0.1` (`binh_pk_hongduc_pacs:5433`, `CH929`, 0% PII, 0 secret). Tài liệu hệ thống & đối chiếu đối tác: [Mo-ta-yeucau-1136-savina-modern-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1136-savina-modern-pacs.md) | [Doi-chieu-SVINA-v2-va-DH-HIS.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Savina-docs/Doi-chieu-SVINA-v2-va-DH-HIS.md)
![Ca 1 Trước sửa](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612231324-839_debug-image-diagnose-frmchupct-savina-oru-before.png)
![Ca 2 Sau sửa](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612231324-840_debug-image-diagnose-frmchupct-savina-oru-after.png)
![Đối soát Trước/Sau](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612231324-841_debug-image-diagnose-frmchupct-savina-oru-compare.png)

## [v.3.26.1222.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612225-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612225-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612225-NasDHSolutions.json)</sup></sup></sub>
- ✨: Dồn nhật ký PA C tích hợp `SAVINA_MODERN` (`DH.PublicCLS` → `Utilities` → `Utilities.Executable` → `Diagnose`): hoàn thiện lấy kết quả (`/get-result`), gửi kết quả (`/oru` + tự refresh JWT khi `401`), và hủy chỉ định/kết quả (`ORC|CA`) qua helper chung `ClsKhamCls` cho phân hệ CĐHA (`Diagnose`), bảo toàn 100% Legacy (`96148`/`96152`/`92013`), `VietTien`, `Expect100Continue = false` và `btnKetQua`.
- 🐛: Khắc phục lỗi mở `FrmXQuang` nổ 2 popup lỗi liên tiếp (`POST /token` 404 + `JsonReaderException`) khi `ip_server_pacs` chỉ chứa origin; khắc phục `FrmHuyKetQua` nuốt lỗi hủy PACS; khóa `IsSavinaActive` không kích hoạt nhầm ở chế độ `Legacy`; bỏ ghi nguyên HL7 chứa PII ra log text.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1136
- 📗: Zero-DDL (không thay đổi cấu trúc CSDL; thêm field tùy chọn `Savina.GetResultEndpoint` trong JSON `current.coderun`/`EOptionPACS`, tương thích ngược JSON cũ).
- 📕: Tài liệu đặc tả DH-02: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1136-savina-modern-pacs.md | Ảnh E2E (`0% PII`, loopback mock): ![Case 2a FrmXQuang GET_RESULT](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612221143-787_debug-image-diagnose-frmxquang-savina-modern-get-result-2a.png) ![Case 2b FrmXQuang No Result](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612221144-788_debug-image-diagnose-frmxquang-savina-modern-no-result-2b.png) ![Case 2c FrmXQuang SEND_ORU 401 Refresh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612221147-789_debug-image-diagnose-frmxquang-savina-modern-send-oru-2c.png) ![Case 2d FrmHuyKetQua Cancel Warn](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612221152-791_debug-image-diagnose-frmhuyketqua-savina-modern-cancel-warn-2d-clean.png)

## [v.3.26.1222.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612224-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612224-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612224-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành lại `Diagnose.exe` (`3.26.1222.4`) đồng bộ `OTH.Entity.v.1.26.1222.3`, `HosPre.DataAccess.v.1.26.1222.0`, `Hospital.v.3.26.1222.0`, `DH.XML4750.v.1.26.1222.0`, `XtraRPT.v.3.26.1222.1`, `Utilities.v.1.26.1222.0`, `Utilities.Executable.v.1.26.1222.1`: tích hợp Menu In & Ký số Hợp nhất (`#194`) và `AutoSignOnSave` cho 12 form Diagnose cùng `FrmCNHoHap`/`FrmCNHoHap2`, và mapping ký số XtraReport đủ 3 block (`EMR_Info`, `EMR_XtraPara`, `HIS_Info`).
- 🐛: Đóng gói lại sau khi sửa lỗi CI/CD build `XtraRPT.dll` đồng bộ cùng `OTH.Entity.dll` (`1.26.1222.3`); **Ghi chú 3 mẫu TT32 chưa bổ sung:** `18/BV-02`, `20/BV-02`, `26/BV-02`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/210
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/194
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/206
- 📗: Zero-DDL 100% (`current.coderun` `print_sign_unified_option`, `current.uuid_state`).
- 📕: Kiểm chứng E2E `#194` trên `FrmXQuang`: ![e2e-194-frmxquang](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612220152-198_composed_horizontal_1797904166411.png)
  - Đối soát Web EMR `/kho` CĐHA: ![e2e-kho-cdha-3block](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612220152-final_step_363.png)

## [v.3.26.1222.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612223-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612223-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612223-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp Phase 2 PACS Việt Tiến (`VIETTIEN_REST`) theo `Tich HIS-RIS.pdf`: `CREATE`/`UPDATE` 12 trường (`action`, `targetAe`), `QUERY`, `CANCEL`, `GET_RESULT` và mở `pacsUrl` an toàn (`http`/`https`) trên màn hình CĐHA (`Diagnose`). Không tự gọi `LIST`/`CLEANUP`.
- 🐛: Đảm bảo khóa an toàn `UPDATE`/`CANCEL` khi ca đã có kết quả, yêu cầu khớp `accessionNumber` với `status="OK"`, fallback `TargetAeMap` không phân biệt hoa/thường, cho phép gửi lại sau hủy thành công, giữ nguyên `Expect100Continue=false` (`PR #737`) và `btnKetQua` (`PR #742`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: Zero-DDL. Tài liệu DH-02: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md
- 📕: Build Release 0 lỗi theo DAG `DH.PublicCLS` → `OTH.XForms.v.1.0` → `Utilities.Executable` → `Diagnose`. Ảnh E2E Phase 2 (`0% PII`, S3 HTTP 200):
  - ![debug-image-diagnose-viettien-phase2-checks-v2.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1138/202612220246-470_debug-image-diagnose-viettien-phase2-checks-v2.png)
  - ![debug-image-diagnose-viettien-phase2-get-result-v2.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612220247-471_debug-image-diagnose-viettien-phase2-get-result-v2.png)
  - ![debug-image-diagnose-viettien-phase2-bad-url-v2.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1138/202612220247-472_debug-image-diagnose-viettien-phase2-bad-url-v2.png)
  - ![debug-image-diagnose-viettien-phase2-cancel.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612220247-473_debug-image-diagnose-viettien-phase2-cancel.png)

## [v.3.26.1222.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612222-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật phân hệ CĐHA/TDCN (`Diagnose.exe`) đồng bộ `Utilities.v.1.26.1222.0`, `Utilities.Executable.v.1.26.1222.1`, `XtraRPT`, `DH.XML4750`, `OTH.Entity`: tích hợp Menu In & Ký số Hợp nhất (`#194`) và `AutoSignOnSave` cho 12 form Diagnose (`FrmXQuang`, `FrmXQuangNhuAnh`, `FrmSieuAmNoiSoi`, `FrmChupCT`, `FrmChupMRI`, `FrmDTDN`, `FrmNoiSoiTMH`, `FrmSieuAmTim*`, `FrmThamDoChucNang_MS_CD01`) cùng `FrmCNHoHap`/`FrmCNHoHap2`, và mapping ký số XtraReport đủ 3 block (`EMR_Info`, `EMR_XtraPara`, `HIS_Info`).
- 🐛: Sửa lỗi đóng form nhầm khi chọn `PrintOnly` hoặc tắt `AutoSignOnSave` (`ShouldCloseFormAfterInKySo`), bổ sung null-check `benhnhan` trong `GetDhsStrId`/`BuildDhsHoso`. **Ghi chú 3 mẫu TT32 chưa bổ sung:** `18/BV-02`, `20/BV-02`, `26/BV-02`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/210
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/194
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/206
- 📗: Zero-DDL 100% (`current.coderun` `print_sign_unified_option`, `current.uuid_state`).
- 📕: Kiểm chứng E2E `#194` trên `FrmXQuang` (`dh-his-bridge v3.30.3`): ![e2e-194-frmxquang](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612220152-198_composed_horizontal_1797904166411.png)
  - Đối soát Web EMR `/kho` CĐHA: ![e2e-kho-cdha-3block](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612220152-final_step_363.png)

## [v.3.26.1222.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612221-NasDHSolutions.json)</sup></sup></sub>
- ✨: [YEUCAU#1138 – Việt Tiến Phase 1] Hiển thị rõ ca gửi PACS Việt Tiến chưa có ACK và lý do DI189 bị bỏ qua.
- 🐛: Yêu cầu đối soát Worklist trước khi gửi thủ công lại sau HTTP 200.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: Các cột audit hiện hữu được sử dụng, không có DDL. [Đặc tả DH-02](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md)
- 📕: Kiểm tra Worklist trước khi đồng ý gửi lại. Chờ mẫu ACK thật trước khi bật tại cơ sở mới.
![debug-image-diagnose-viettien-phase1-tc1-tc3-tc5-tc6.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612220159-debug-image-diagnose-viettien-phase1-tc1-tc3-tc5-tc6.png)
![debug-image-diagnose-viettien-phase1-tc4-gui-lap.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612220159-debug-image-diagnose-viettien-phase1-tc4-gui-lap.png)
![debug-image-diagnose-viettien-phase1-tc5-di189.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612220159-debug-image-diagnose-viettien-phase1-tc5-di189.png)

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
- ✨: TOLAPTRINH#238 (PA A-V2): Đóng gói `OTH.Entity.dll`, `OTH.XForms.v.1.2.dll` & `Utilities.Executable.dll` hỗ trợ tùy chọn để trống `NV thực hiện` & `Máy thực hiện` ở ca đầu tiên và tự nhớ NV/Máy đã chọn trong phiên RAM `Diagnose.exe` (khi không chọn Bộ ê kíp `Item #175`).
- 🐛: Bảo toàn 100% hành vi mặc định (TẮT = `false`), ưu tiên Bộ ê kíp (`Item #175`), bảo toàn dữ liệu khi cập nhật ca `dath = 4`, hiệu lực tức thì không cần khởi động lại app khi Admin bật/tắt trên `HospitalAdmin`, và đồng bộ gia cố `DataSource is DataTable` (`TOLAPTRINH#236`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/238
- 📗: Zero-DDL; `current.coderun` (`EOptionCLS`, ~0.03 ms), `current.pskhamha` (`Index Scan`, ~0.04 ms), 0 SQL thừa khi chọn NV thực hiện.
- 📕: Hướng dẫn thao tác khách hàng theo mọi tổ hợp option & lưu đồ Mermaid: [Mo-ta-tolaptrinh-238-batdau-trong-nvth.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-tolaptrinh-238-batdau-trong-nvth.md)
![HospitalAdmin XFrmOptionCLS — Tắt vs Bật tùy chọn trống NV thực hiện](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-964_debug-image-hosadmin-xfrmoptioncls-tolaptrinh-238-before-after.png)
![Diagnose XFrmBatDauThucHienCDHA — Tắt option vs Ca 1 trống vs Ca 2 nhớ phiên RAM vs Cập nhật dath=4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-965_debug-image-diagnose-xfrmbatdauthuchien-tolaptrinh-238-before-after.png)
![HospitalAdmin XFrmOptionCLS — Trạng thái bật đủ 6 dòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-capture_qa-238-admin_1797896734875.png)
![Diagnose XFrmBatDauThucHienCDHA — Ca 1 mặc định trống cả 3 ô](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-capture_qa-238-diag_1797896812381.png)
![Diagnose XFrmBatDauThucHienCDHA — Ca 2 tự nhớ NV thực hiện & Máy trong phiên RAM](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-capture_qa-238-diag_1797896852614.png)
- ✨: TOLAPTRINH#239 (PA B-V2): Đóng gói `DH.ReportCLS.dll` & `Utilities.Executable.dll` tích hợp `UnifiedPrintSign` 3 chế độ trên nút `Kết quả` (`FrmDanhSach` — khóa `Diagnose.FrmDanhSach`), hỗ trợ `PrintOnly` (Preview / DirectPrint đủ 16/16 loại CĐHA), `SignDhEmr` (Smart Reprint / Cancel / View Signed) và `SignDhs` (chuẩn hóa `strID = KQ_{mabn}_{makb}_{macls}_{yyyyMMddHHmmss}` đồng nhất mặt tiền + 14 form CĐHA).
- 🐛: Vá đủ 4 điểm kiểm toán V3 (`forcePrintOnly` trên `printXQUANG`/`printXquang_DN_LHN`, `CheckBADT()` bằng `XMsgBox.Warn`, `BeforeAction` kiểm tươi DB `GetDaKham == 1`, `ResolveMauBieuMauEmr` khớp 1-1 `ClsHinhAnh`/`clsPrintInfo`); bảo toàn 100% nút gốc `71px` & luồng cũ khi Tắt `UnifiedPrintSign`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/239
- 📗: Zero-DDL; 0 N+1 SQL khi chọn dòng trên `FrmDanhSach`, `current.coderun` cache RAM 45s, `GetDaKham` dùng `Index Scan` (`~0.07 ms`).
- 📕: Hướng dẫn thao tác khách hàng theo 5 tổ hợp tham số & 3 lưu đồ Mermaid: [Mo-ta-tolaptrinh-239-unified-btnketqua.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-tolaptrinh-239-unified-btnketqua.md)
![Diagnose FrmDanhSach — Unified TẮT (71px) vs Unified BẬT (146px, căn giữa 5 nút)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-239/202612212358-973_debug-image-diagnose-frmdanhsach-tolaptrinh-239-before-after.png)
![Cấu hình XFrmPrintSignConfig & In không ký XQ khi cks.ketquacls=2 (0 cảnh báo CTS thừa)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-239/202612212358-974_debug-image-diagnose-printsign-tolaptrinh-239-config-preview.png)
![XFrmPrintSignConfig — Cấu hình 3 chế độ trên khóa Diagnose.FrmDanhSach](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-239/202612212358-967_capture_qa-239-diag_1797897232608.png)
![Diagnose FrmDanhSach — Trạng thái bật UnifiedPrintSign (nút In không ký 146px)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-239/202612212358-968_capture_qa-239-diag_1797897235383.png)

## [v.3.26.1221.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612213-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612213-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612213-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành cập nhật `Diagnose` tích hợp bản vá từ `Utilities.Executable` (`FrmDanhSach`) gia cố cơ chế truy xuất và cập nhật dòng an toàn trên `dtBenhNhan`, `dtDichVu`, `dgDanhSach`, `dgDichVu` (`SelectRowsSafe`, `UpdateMatchingRows`, `EscapeRowFilterLiteral`, kiểm tra `is DataTable` và `IndexOf(row) >= 0`).
- 🐛: Khắc phục lỗi hồi quy `System.IndexOutOfRangeException: There is no row at position -1` khi người dùng không bật Bộ ê kíp (`!IsBoEkipActive`, `ha.sudungstt = '0'`) mở bất kỳ form nào trong 16 form CĐHA rồi bấm `Bỏ qua` -> `Có` (`showDiagnose` nhánh `else` truy xuất `dtDichVu.Rows[-1]` sau khi `txt_TextChanged` làm mới `DataTable`). Giữ nguyên hành vi giữ `dath = 4` khi đang bật Bộ ê kíp (Item #175).
- ☑: [TOLAPTRINH#236](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/236)
- 📗: Zero-DDL (100% không thay đổi cấu trúc/schema/DDL cơ sở dữ liệu; không chạm `DH.DALCLS` hay nhị phân thư viện).
- 📕: Kiểm chứng E2E thực địa `Diagnose` qua `dh-his-bridge` (0% PII, 0 secret/token, HTTP 200, 0 video E2E; ghi nhận [dh-his-bridge#212](https://i.dh-his.com/code-dh-hospital/dh-his-bridge/issues/212) cho phím `Return` trên `GridEX` thuộc MDI child ở TC3 nên mở cùng luồng `showDiagnose` qua nút `Chẩn đoán`):
  - TC1 Trước sửa (`Diagnose v3.26.1221.2`, `!IsBoEkipActive`, `ha.sudungstt=0`, `FrmXQuang` -> `Bỏ qua` -> `Có`, tái hiện `IndexOutOfRangeException: There is no row at position -1`): ![tc1-before-crash](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-236/202612211407-tc1_before_crash.png)
  - TC2 Sau sửa X-Quang (`PA 2`, `FrmXQuang` -> `Bỏ qua` -> `Có`, đóng sạch, `0` exception, giữ `dath=0`): ![tc2-after-xquang](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-236/202612211408-tc2_after_xquang.png)
  - So sánh Trước vs Sau TC1/TC2: ![tc1-tc2-before-after](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-236/202612211408-tc1_tc2_before_after.png)
  - TC3 Sau sửa Siêu âm (`FrmSieuAmNoiSoi` -> `Bỏ qua` -> `Có`, đóng sạch, `0` exception, giữ `dath=0`): ![tc3-after-sieuam](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-236/202612211408-tc3_after_sieuam_enter.png)
  - TC4A Không hồi quy Item #175 (bật Bộ ê kíp -> `FrmXQuang` -> `Bỏ qua` -> `Có` -> giữ `dath=4` & hiển thị cột Ê kíp/Máy TH): ![tc4a-ekip-keep-dath4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-236/202612211411-tc4a_ekip_keep_dath4.png)
  - TC4B Hoàn nguyên Hủy thực hiện (bấm `Hủy thực hiện` trả về `dath=0`, `0` rác `pskhamha`): ![tc4b-after-huyth-dath0](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-236/202612211408-tc4b_after_huyth_dath0.png)

## [v.3.26.1221.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612212-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612212-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612212-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter / Utilities / Utilities.Executable] Kiểm soát khoảng thời gian tối thiểu từ thời điểm trả kết quả CLS đến thời điểm lập toa thuốc trên đủ 15/15 form CĐHA (`FrmSieuAmTim`, `FrmSieuAmTim2`, `FrmSieuAmTim10`, `FrmSieuAmTim11`, `FrmSieuAmNoiSoi`, `FrmNoiSoiTMH`, `FrmDanHoiGan`, `FrmXQuang`, `FrmXQuangNhuAnh`, `FrmChupCT`, `FrmChupMRI`, `FrmDTDN`, `FrmCNHoHap`, `FrmCNHoHap2`, `FrmThamDoChucNang_MS_CD01`) ngay sau `CheckThoiGianKhamBenhCLSNhanVien` và trước `Add`/`Update`: chặn cứng bằng `XMsgBox.Warn` (mức 2) hoặc hỏi xác nhận bằng `XMsgBox.Ques` focus mặc định *Bỏ qua* (mức 1).
- 🐛: Không (triển khai mới Giai đoạn 2 C# thin-gate).
- ☑: [TOLAPTRINH#162](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/162)
- 📗: Zero-DDL runtime (100% không chạy DDL lúc thực thi); gọi `current.fn_check_kqcls_toathuoc` (8 tham số, mode `CLS_RESULT`) với 2 tham số `canhbao.thoigiankqclsdentoathuoc.bhyt` và `.thuphi`, tự kiểm `pg_proc` + cache TTL 180s tương thích ngược khi DB chưa cập nhật SQL Admin.
- 📕: Khi bác sĩ CĐHA lưu kết quả CLS cho hồ sơ Ngoại trú hoặc BANT ngày, hệ thống tự đối chiếu giờ trả kết quả cuối cùng với giờ lập toa thuốc hợp lệ gần nhất và cảnh báo/chặn theo cấu hình tham số hệ thống (0% PII, HTTP 200, 0 video E2E):
  - TC1 Trước vs Sau sửa (`Diagnose`, `bhyt=3|2`, `ngaykq=10:50:58` > toa `10:40:01`): ![tolaptrinh-162-tc1-before-after-diagnose](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-162/202612211220-748_tolaptrinh-162-tc1-before-after-diagnose.png)
  - TC2 Cảnh báo mức 1 (`Diagnose`, `bhyt=3|1`) & TC3 Hợp lệ (`bhyt=3|2`, `10:36:00`): ![tolaptrinh-162-tc2-tc3-diagnose-warn-valid](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-162/202612211220-749_tolaptrinh-162-tc2-tc3-diagnose-warn-valid.png)
  - TC4a Chặn cứng (`Prescription` `FrmRaToa`, `bhyt=0|2`, `10:35:00`) & TC4b Hợp lệ (`10:40:01`): ![tolaptrinh-162-tc4-prescription-block-valid](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-162/202612211220-750_tolaptrinh-162-tc4-prescription-block-valid.png)

## [v.3.26.1221.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612211-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.PublicCLS] Tối ưu tầng vận chuyển HTTP PACS (`PacsHttpClient` & `SavinaPacsProvider`): tắt `Expect: 100-continue` cục bộ trên `request.ServicePoint` (không sửa global `ServicePointManager.Expect100Continue`), bổ sung deadline tổng mỗi attempt và cấu hình riêng `GET_TOKEN` timeout tối đa `8s` với `3` lần thử (backoff `250ms`), giữ nguyên `30s` / `1` lần thử cho `/omi`, `/adt`, `/oru`.
- 🐛: [DH.PublicCLS] Khắc phục lỗi treo `30s` khi `Diagnose / FrmDanhSach` gửi chỉ định Savina VRPACS (`SAVINA_MODERN`) gặp header `Expect: 100-continue` hoặc `100 Continue` mồ côi; chặn retry sai cho lỗi client `400`/`401`/`403`/`404`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1136
- 📗: Zero-DDL (không thay đổi cấu trúc CSDL, không sửa legacy `SavinaPACS.cs`). Tài liệu đặc tả DH-02: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1136-savina-modern-pacs.md
- 📕: Đã kiểm chứng wire header Trước vs Sau (`0` `Expect: 100-continue`), unit test `6/6` pass và E2E thực địa `Diagnose / FrmDanhSach` (loopback mock `0% PII`, S3 HTTP 200): ![Diagnose FrmDanhSach Savina Expect100 Token Retry](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612210910-740_debug-image-diagnose-frmdanhsach-savina-expect100-token-retry-clean.png)

## [v.3.26.1221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thêm provider REST PACS Việt Tiến và cấu hình MWL, API key được che trong audit log.
- 🐛: Chặn báo thành công giả khi ACK rỗng, thu hồi mã khi lỗi và ngăn gửi tự động lặp khi chưa đối soát.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: Dùng current.chidinhcls và current.pacs_message_log, không chạy DDL từ ứng dụng.
- 📕: GET_RESULT, hủy, viewer và PDF thông báo chưa được đối tác hỗ trợ.
- 📗: DH-02: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md
- 📕: E2E WinForms loopback mock (0% PII, S3 HTTP 200):
![Tắt PACS Legacy · 0 POST](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-legacy.png)
![Bật Modern Việt Tiến](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-enabled.png)
![Cấu hình XFrmOptionPACS · khóa đã che](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-config.png)
![Kiểm tra HEAD 200](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-head.png)
![MWL ACK giả lập · 10 trường](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-mwl-ack.png)
![HTTP 401](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-http401.png)
![HTTP 500](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-http500.png)
![Timeout](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-timeout.png)
![HTTP 200 body rỗng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-http200-empty.png)
![ACK duplicate mâu thuẫn bị từ chối](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-duplicate-ack.png)
![GET_RESULT HTTP 200 rỗng · chưa hỗ trợ](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-get-result.png)
![Hủy chỉ định chưa hỗ trợ · giữ idpacs](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-debug-image-diagnose-cancel-unsupported.png)
![So sánh Tắt/Bật PACS](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-458_debug-image-diagnose-viettien-before-after.png)
![Ma trận lỗi biên MWL](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612201958-456_debug-image-diagnose-viettien-failure-matrix.png)
![CANCEL_RESULT chưa hỗ trợ · XMsgBox thật](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612202226-20261221-debug-image-diagnose-viettien-cancel-result-unsupported.png)
![Viewer chưa hỗ trợ · XMsgBox thật](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612202226-20261221-debug-image-diagnose-viettien-viewer-unsupported.png)

## [v.3.26.1220.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612202-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612202-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612202-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói build đồng bộ lại đúng thứ tự phụ thuộc DAG (`DH.ChuKySo` -> `XtraRPT` -> `DH.ReportCLS` -> `Diagnose`) sau khi `DH.ChuKySo.dll` `24.26.1220.1`, `XtraRPT.dll` `3.26.1220.1` và `DH.ReportCLS.dll` `3.26.1220.1` đã lên `dhlibraries` để gói `.msi` đóng kèm đúng toàn bộ DLL mới cho Item #182.
- 🐛: Khắc phục lệch thứ tự build lần trước (`Diagnose.exe 3.26.1220.1` build trước `XtraRPT.dll 3.26.1220.0`) và chuẩn hóa commit message `Diagnose.v.3.26.1220.2` để CI `@dhgitea` tự đăng lên `TOLAPTRINH#229` (đã E2E trên DB thực tế PKĐK Phương Nam ca `SA31`, mẫu `XtraPhieuSieuAm_SA_design`: cờ `'0'` dùng giờ CA thật `T2`, cờ `'1'` lượt 1 `SER-454` đóng đúng `T1` `07:37:38 20/12/2026`, lượt 2 `SER-178` giữ giờ CA thật `T2` 0 rò `T1`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/229
- 📗: Zero-DDL (không thay đổi cấu trúc CSDL, giữ nguyên tệp PDF đã ký cũ, không backfill DB). Tham số `current.system`: `cks.ketquacls.gio_chidinh` (mặc định `'0'` = tắt, PKĐK Phương Nam bật `'1'`).
- 📕: Tài liệu đặc tả đầy đủ: [Mo-ta-item-182-tach-gio-ky-phieu-sieu-am-cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-item-182-tach-gio-ky-phieu-sieu-am-cls.md). Cần chạy kèm dịch vụ NodeJS `dhchukyso` bản mới (`dh-javascript-sources` PR #22, `d0f43dd2`).
  ![So sánh cờ 0 vs cờ 1 trên phiếu siêu âm SA201](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-433_item182-e2e-comparison-sa201-flag0-vs-flag1.png)
  ![Đối soát BEFORE vs Lượt 2 BS kết quả SER-660](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-434_item182-e2e-before-vs-turn2-ser660.png)
  ![Kiểm tra không hồi quy Prescription FrmKhamBenh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-430_item182-prescription-frmkhambenh.png)
  ![Kiểm tra không hồi quy Printer FrmInPhieuKCB](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-431_item182-printer-frminphieukcb.png)
  ![Kiểm chứng E2E DB thực tế PKĐK Phương Nam ca SA31 (0% PII)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-182/202612201028-439_item182-REAL-sa31-3panel-0pii.png)

## [v.3.26.1220.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612201-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ChuKySo / XtraRPT / DH.ReportCLS] Bổ sung công tắc `current.system` `cks.ketquacls.gio_chidinh` (mặc định `'0'`/trống = tắt) kiểm soát việc đóng lùi giờ phiếu chỉ định gốc (`T1`) vào ảnh con dấu lượt 1 (BS chỉ định) trên phiếu kết quả CLS.
- 🐛: [DH.ChuKySo / XtraRPT / DH.ReportCLS] Tách `metadata.signingTime` & `filebody.timeSign` theo từng lượt ký, sửa thứ tự ưu tiên `GoiKySoPdf()`, chặn va chạm `<<SIGN>>` giữ `ThuTuKy = 1`, chuẩn hóa parse `DateTime.TryParseExact` (`en-US` safe) và tối ưu fallback SQL `current.chidinhcls` (`COALESCE(xoa,0)=0 ORDER BY COALESCE(ngaycd, giocls, ngaykcb) DESC NULLS LAST LIMIT 1`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/229
- 📗: Zero-DDL (không đổi cấu trúc bảng, giữ nguyên tệp PDF đã ký cũ, không backfill DB). Cần nâng cấp kèm dịch vụ `dhchukyso` bản mới (`dh-javascript-sources` PR #22).
- 📕: Trên `Diagnose.exe` → `Chẩn đoán` (`FrmDanhSach`) mở phiếu siêu âm/CLS và ký số tại `XFrmPdfSignVerification`: cờ `'0'` cả 2 lượt hiển thị giờ CA thật `T2`; cờ `'1'` lượt 1 BS chỉ định hiển thị `T1`, lượt 2 BS KQ hiển thị `T2`. Thực hiện theo mô tả [Mo-ta-item-182-tach-gio-ky-phieu-sieu-am-cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-item-182-tach-gio-ky-phieu-sieu-am-cls.md)
  ![So sánh cờ 0 vs cờ 1 trên phiếu siêu âm](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-433_item182-e2e-comparison-sa201-flag0-vs-flag1.png)
  ![Đối soát BEFORE vs Lượt 2 BS kết quả SER-660](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-434_item182-e2e-before-vs-turn2-ser660.png)
  ![Kiểm tra không hồi quy Prescription FrmKhamBenh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-430_item182-prescription-frmkhambenh.png)
  ![Kiểm tra không hồi quy Printer FrmInPhieuKCB](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-182/202612201001-431_item182-printer-frminphieukcb.png)

## [v.3.26.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Dồn nhật ký **YEUCAU #1136 (PA1)** cho phân hệ Chẩn đoán hình ảnh (`Diagnose.exe`, phụ thuộc `DH.PublicCLS` & `Utilities.Executable`): hoàn thiện `SavinaPacsProvider` (`ModernFramework` — `/token` + cache JWT + refresh khi `401` + `/omi`/`/adt`/`/oru` + `Authorization: Bearer` + `PacsAuditLogger` che secret), chặn nuốt lỗi DB `22001` khi ghi `current.chidinhcls.idpacs`, và cung cấp script SQL Admin nâng `idpacs` lên `character varying(50)`.
- 🐛: Khắc phục triệt để lỗi stub rỗng (0 HTTP call, 0 outbound log) và lỗi nuốt ngoại lệ PostgreSQL `22001` gây báo *"Gửi PACS thành công!"* giả trên `FrmDanhSach`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1136
- 📗: Không tự chạy DDL lúc runtime. Script SQL Admin nâng `current.chidinhcls.idpacs` lên `character varying(50)` (PG 9.4+, `SET LOCAL lock_timeout = '5s'`, trigger/view-safe, idempotent; pass 15/15 DB PG 9.4/11.5/11.19; `EXPLAIN ANALYZE` 0.038–0.072 ms qua `chidinhcls_idx_report`): [Mo-ta-yeucau-1136-savina-modern-pacs.md](../../Mo-ta-he-thong/PACS/Mo-ta-yeucau-1136-savina-modern-pacs.md) | [yeucau-1136-nang-idpacs-varchar50.sql](../../Mo-ta-he-thong/PACS/SQL/yeucau-1136-nang-idpacs-varchar50.sql)
- 📕: Đã kiểm chứng E2E thực địa trên `Diagnose / FrmDanhSach` (`binh_pk_hongduc_pacs`, HTTP mock cục bộ `127.0.0.1:18936`, 0% PII): ![Compare Case 0 vs Case 2A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612191239-422_debug-image-diagnose-frmdanhsach-compare-case0-vs-case2a.png) ![Compare Case 0 vs Case 1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612191239-423_debug-image-diagnose-frmdanhsach-compare-case0-vs-case1.png) ![Case 0](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612191239-case0-clean.png) ![Case 2A](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612191239-case2a-clean.png) ![Case 1](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612191239-case1-clean.png) ![Case 3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612191239-case3-clean.png) ![Case 2B](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612191239-case2b-clean.png) ![Case 2C](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612191239-case2c-clean.png) ![Case 2D](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1136/202612191239-case2d-clean.png) ![Case 2E (R2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612191303-case2e-clean.png)

## [v.3.26.1218.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612182-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp hoàn thiện giải pháp **`V3-A` (Zero-DDL, PG `9.4+`)** cho phân hệ `Diagnose`: chuẩn hóa nghiệp vụ gắn ê kíp giao ca (`e4520`), vá Split-Brain `4/4` chỗ trên `16/16` form kết quả, hiển thị cột `Ê kíp / Thực hiện`, `Máy TH`, `Giờ bắt đầu` + nút `👁` theo từng dòng dịch vụ, thêm Banner Giao ca với nút `[Đổi sang ê kíp hiện tại]` 1 chạm, và chặn NV `Nghỉ` / thiếu quyền CĐHA qua đủ 5 chốt chặn (`xfrmEKip_TraKQ`, Auto-restore `DongBoEkipTuDanhSach`, `XFrmBatDauThucHienCDHA`, `FrmDanhSach.showDiagnose`, `16/16` form kết quả + `CheckLock` sớm).
- 🐛: Khắc phục triệt để các lỗi giao ca (hạ `dath` sai khi `Bỏ qua` ở `FrmSieuAmNoiSoi`, lệch `BS trực`/`👁` khi `Ekip-2` nhận ca, hồi quy `TOLAPTRINH#192` khi `ha.taikhoan = ''`), không chặn nhầm BS CĐHA có `duockham = '0', thuchien = 1`, bảo vệ ca lịch sử (`FlagSave == true` không bị chặn mở/xem/in và chỉ cảnh báo xác nhận khi sửa → lưu), và đảm bảo cô lập tuyệt đối với `Laboratory` (`loai == 1`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/228 · Orca Item `#175` — PA `V3-A` · Chi tiết đầy đủ tại: [Mo-ta-item-175-diagnose-chan-nv-nghi-va-chuan-hoa-ekip-giao-ca.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-item-175-diagnose-chan-nv-nghi-va-chuan-hoa-ekip-giao-ca.md) · Ảnh chứng minh E2E (`18 R1 + 6 R2`, `0% PII`, `HTTP 200`): ![Split-Brain & Đổi 1 chạm (R1)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/item-175/202612180904-item175_pair_splitbrain_switch.png) ![Case 1 Ekip-1 4/4 chỗ (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c1_frmsieuam_ekip1_consistent.png) ![Case 1-EYE Flyout Ekip-1 (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c1b_frmsieuam_flyout_ekip1.png) ![Case 2 Sau đổi Ekip-2 (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c2_after_switch_to_ekip2.png) ![Lưới dgDichVu & Con mắt (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_pair_grid_eye.png) ![Case 3A Dòng đã gắn (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c3a_frmdanhsach_bound_eye.png) ![Case 3B Dòng chưa gắn (R1)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/item-175/202612180904-item175_c3b_frmdanhsach_unbound_eye.png) ![Case 4 TOLAPTRINH#192 (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c4_tolaptrinh192_empty_doc.png) ![Case 5A Tô cảnh báo thiếu quyền (R1)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/item-175/202612180904-item175_c5_1_highlight.png) ![Case 5A-2 Tô cảnh báo NV Nghỉ (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c5_1b_highlight_nghi_074.png) ![Case 5B Chặn chọn NV Nghỉ (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c5b_block_nghi_074.png) ![Case 5D Cho phép BS CĐHA (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c5d_allow_cdha_duockham0.png) ![Case 5E Auto-Restore (R1)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/item-175/202612180904-item175_c5e_auto_restore_nghi.png) ![Case 5F Chặn lưu ca mới (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c5f_block_save_new_nghi.png) ![Case 6A Ca cũ xem bình thường (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c6a_old_case_nghi_open_ok.png) ![Case 6B Ca cũ sửa lưu cảnh báo (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c6b_old_case_sua_luu_warn_only.png) ![Case 7 CheckLock sớm (R1)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612180904-item175_c7_batdau_early_checklock.png) ![Lab Sanity (R1)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/item-175/202612180904-item175_lab_sanity.png) ![Case 1 Banner giao ca rõ chữ (R2)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/item-175/202612181024-900_item175_c1_frmsieuam_ekip1_consistent_r2.png) ![Case 1B Flyout Ekip-1 rõ chữ (R2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612181021-897_item175_c1b_frmsieuam_flyout_ekip1_r2.png) ![Case 3B Con mắt chưa gắn EKIP2 (R2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612181021-895_item175_c3b_frmdanhsach_unbound_eye_r2.png) ![Case 5B Chặn chọn 074 rõ chữ (R2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612181020-893_item175_c5b_block_nghi_074_r2.png) ![Case 6B Ca cũ nút Bỏ qua R2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/item-175/202612181024-898_item175_c6b_old_case_sua_luu_warn_only_r2.png) ![Case 7 CheckLock sớm rõ chữ (R2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/item-175/202612181024-899_item175_c7_batdau_early_checklock_r2.png)
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`; đã đo `EXPLAIN ANALYZE` trên PG `9.4.26` & `11.5` (`0.076 ms` – `0.430 ms`, 0 `Seq Scan` thừa, 0 N+1 query); đã hoàn nguyên 100% DB test sau kiểm thử E2E.
- 📕: Đóng gói tổng thể luồng vận hành `Diagnose.exe` kế thừa đầy đủ từ các DLL tầng dưới (`OTH.Adapter`, `DH.Classes`, `DH.BaoCao`, `OTH.XForms.v.1.2`, `DataHelper`, `Utilities.Executable`) mà không sửa trực tiếp file `.cs` nào trong `Diagnose` hay `DH.DALCLS`.

## [v.3.26.1218.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật phân hệ CĐHA/TDCN (`Diagnose.exe`) tích hợp `DH.ReportCLS` và `Utilities.Executable`: đặt sẵn marker ký số DHS `kysoEMR_S2`/`kysoEMR_S1` đúng khung chữ ký trên `XtraPhieuCNHoHap_CN_design` và đồng bộ `strID` DHS (`KQ_...`) giữa `FrmDanhSach` và `FrmCNHoHap2` / `FrmCNHoHap`.
- 🐛: Khắc phục lỗi `AddExactS1S2` chèn đè marker `##{S2}##`/`##{S1}##` lên `KẾT LUẬN`/`LỜI DẶN` khi ký DHS lần đầu và lỗi lệch `strID` khi ký/hủy ký qua lại giữa màn hình danh sách và màn hình chi tiết Chức năng Hô Hấp.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1122#issuecomment-65459 (hdhiswork/YEUCAU#1122)
- 📗: Zero-DDL 100% (không thay đổi cấu trúc CSDL). Riêng mã mặc định `EMR_CHUCNANGHOHAP` trong `OTH.Entity/BADT/DHS.cs` giữ nguyên `""` chờ phía triển khai DHS cung cấp mã chuẩn `fileDocTypeCode`.
- 📕: Thực hiện theo tài liệu [Mo-ta-tolaptrinh-194-nen-tang-in-kyso-hop-nhat.md](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-tolaptrinh-194-nen-tang-in-kyso-hop-nhat.md). ![Trước/Sau marker S1/S2](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1122/debug-image-diagnose-xtraphieucnhohap-truoc-sau-marker-s1-s2.png)

## [v.3.26.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1218.0` (hỗ trợ Viettel MySign theo đơn vị `#64647`, mở đồng bộ ký PDF cho VNPT SmartCA `loai = 3`, cache CTS tổ chức XML4750).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản cập nhật `YEUCAU#1111#64746`.
- ☑: [hdhiswork/YEUCAU#1111#64746](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1111#issuecomment-64746 (hdhiswork/YEUCAU#1111)) | [PR #696](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/696)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: [Tích hợp chữ ký số VNPT SmartCA & đa nhà cung cấp CKS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md).

## [v.3.26.1217.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành kèm thư viện `DH.ChuKySo.v.24.26.1217.2` và `XtraRPT.v.3.26.1217.2` (chặn cứng trùng CTS ký XML BHXH `xml = 1`, bổ sung `ORDER BY` xác định, và thông báo tường minh khi ký PDF với tài khoản gắn cờ `xml = 1`).
- 🐛: Đóng gói lại bản phát hành đồng bộ bản vá hậu kiểm toán `TOLAPTRINH#201#issuecomment-64681`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/201#issuecomment-64681 (hdhiswork/TOLAPTRINH#201)
- 📗: Zero-DDL.
- 📕: Tài liệu mô tả chi tiết: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-201-chan-trung-cts-xml-va-cboloai.md

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Dồn nhật ký **Đợt 2 (`TOLAPTRINH#205` — A10, A11, A12)** cho phân hệ Chẩn đoán hình ảnh (`Diagnose.exe`, phụ thuộc `DH.XML4750`, `OTH.XForms.v.1.2`, `Utilities`, `Utilities.Executable`): nâng cấp toàn bộ 15 form CĐHA, hộp thoại `Bắt đầu thực hiện` (`XFrmBatDauThucHienCDHA`), kiểm tra chéo mã máy (`mamay.thoigianthuchien.toithieu`) và nhân viên (`nhanvien.thoigian.kb.cls`) sang hộp thoại đếm lùi / chọn nhanh 1-click dùng chung `XFrmChoLuuThoiGianBacSi`.
- 🐛: Giữ nguyên 100% nhánh cảnh báo hỏi (`canhbao:1` / `mucapdung:1` dùng `XMsgBox.Ques`) và tối ưu hiệu năng truy vấn `GetNgayKetQuaNhanVien` (nhanh 14.8x–40x trên CSDL 60+ GB).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/205 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/667
- 📗: Zero-DDL 100%; build Release `Diagnose.exe` 0 lỗi. Xem đặc tả Đợt 2: [Mo-ta-tolaptrinh-205-cai-thien-ux-dem-lui-thoi-gian-toi-thieu-dot2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/Mo-ta-tolaptrinh-205-cai-thien-ux-dem-lui-thoi-gian-toi-thieu-dot2.md)
- 📕: Đã kiểm chứng E2E trên `Diagnose.exe` thật tại PKĐK Phương Nam (`96148`) & PKĐK Nam Phương (`96152`).
![A12 Mã máy Trước vs Sau PKNP](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-205/202612170102-debug-image-diagnose-a12-mamay-before-after-pknp.png)

## [v.3.26.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật phân hệ CĐHA/TDCN (`Diagnose.exe`) tích hợp `OTH.Entity v.1.26.1216.0`, `OTH.Adapter v.1.26.1216.0`, `OTH.XForms v.1.26.1216.0`, `XtraRPT v.3.26.1216.0`, `DH.ReportCLS v.3.26.1216.0` và `Utilities.Executable v.1.26.1216.0`: bổ sung mẫu XtraReport tự thiết kế động `XtraPhieuCNHoHap_CN_design` (17+ dòng chỉ số, RTF, `<<SIGN>>`), Nền tảng Nút In & Ký số Hợp nhất trên `FrmCNHoHap2` & `FrmCNHoHap`, `BAĐT - Hủy Ký số` trên `FrmDanhSach`, và đồng nhất nhãn `"In - Ký số"` trên toàn bộ form CĐHA/TDCN.
- 🐛: Sửa `FrmCNHoHap2` hết gán nhầm `EMR_DOLOANXUONG` (chuyển sang `EMR_CHUCNANGHOHAP = 49` & `loaiphieu = 11` không đụng Monitor Sản Khoa `MO`), sửa `FrmDanhSach` tự phân giải loại phiếu theo `maloai`, và vá 7 nhánh chết `BADT - EMR` trong `clsPrintInfo.cs`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1122
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/194
- 📗: Zero-DDL 100% (không thay đổi cấu trúc CSDL).
- 📕: Thực hiện theo mô tả [NỀN TẢNG NÚT IN & KÝ SỐ HỢP NHẤT (ZERO-DDL) VÀ CHUẨN HÓA PHIẾU KẾT QUẢ CHỨC NĂNG HÔ HẤP TỰ THIẾT KẾ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-194-nen-tang-in-kyso-hop-nhat.md). ![Trước/Sau Chức năng Hô Hấp](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-194/202612150801-086_e2e_1122_compare_before_after_cnhohap.png)

## [v.3.26.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612151-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[Diagnose / FrmHinhAnh3]` Nâng cấp form chụp hình [FrmHinhAnh3.cs](../../Utilities.Executable/Forms/Diagnose/FrmHinhAnh3.cs) (`Utilities.Executable.dll`) dùng `SplitContainer` kéo tỷ lệ khung Trái/Phải và lưới Card động `FlowLayoutPanel` cho cả Nội soi (`NS1` / `92127`) lẫn Siêu âm (`SA` / `MO` / khác); bổ sung thanh công cụ tinh chỉnh Live (`⚙ Giao diện`) và lưu tách 2 khóa con độc lập (`FrmHinhAnh3_NS1`, `FrmHinhAnh3_SA`) theo từng máy trạm vào `current.cauhinhmay.cauhinh_json`.
- 🐛: `[Diagnose / FrmHinhAnh3]` Khắc phục lỗi nhánh Nội soi (`NS1`) hiển thị danh sách ảnh 1 cột dọc thừa khoảng trắng lớn hai bên và khôi phục đầy đủ ô tích `[ ] In` (2 hình A6) cho đơn vị `96148/96152/87014` trên nhánh `NS1`.
- ☑: [TOLAPTRINH#195](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/195) | [PR #643](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/643) | [Đặc tả DH-02](../../Mo-ta-he-thong/Chan-doan-hinh-anh/Mo-ta-tuy-chinh-bo-cuc-FrmHinhAnh3.md)
- 📗: Zero-DDL — tái sử dụng cột `current.cauhinhmay.cauhinh_json` (đọc 1 lần khi mở form, 0 query khi chỉnh Live, chỉ `UPDATE` khi bấm `Lưu bố cục` hoặc `Mặc định`).
- 📕: Trên `Diagnose` (`FrmSieuAmNoiSoi` / `FrmSieuAmTim2` / `FrmDanHoiGan`), người dùng mở `FrmHinhAnh3`, bấm `⚙ Giao diện` để tùy chỉnh số cột, tỷ lệ chia, chế độ giãn ảnh (`Zoom`/`Stretch`/`Center`), cỡ ô, khoảng cách rồi bấm `Lưu bố cục` hoặc `Mặc định`.
![Đối chiếu Trước/Sau FrmHinhAnh3 TOLAPTRINH#195](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-tolaptrinh-195/202612151430-123_tolaptrinh_195_before_after_v2.png)
🎬 **Video kiểm thử E2E:** [Xem/Tải video (122_video_qa-195-final2_1797345037520.mp4 · 2.64 MB)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-tolaptrinh-195/202612151430-122_video_qa-195-final2_1797345037520.mp4)

## [v.3.26.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói các DLL `OTH.Entity.dll`, `OTH.XForms.v.1.0.dll`, `OTH.XForms.v.1.2.dll`, `Utilities.Executable.dll` — bổ sung tùy chọn `EOptionCLS` mặc định để trống BS đọc KQ khi `Bắt đầu thực hiện` CĐHA (toàn viện hoặc theo Loại CLS như `XQ`, `DT`), nạp cache `dmmamay` 1 lần vào RAM (0 SQL thừa khi đổi NV) và đồng bộ lọc `Chọn ê-kíp` theo Loại CLS (`TOLAPTRINH#183`).
- 🐛: Khắc phục lỗi hardcode `'004'` ở `LoadDMMamay` không tự nhảy mã máy thực hiện (nay khớp cả `dmmamay.manv` & `manv_sudung`), lỗi giữ `TAIKHOAN` khi xóa trắng BS đọc KQ, lỗi reset `cbMamay` hoặc ghi đè rỗng khi chọn/hủy `Chọn ê-kíp`, và lỗi gộp trùng mã máy mặc định của BS đọc KQ khi mở form trả kết quả (`FrmXQuang`, `FrmDTDN`...).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/192
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL); cấu hình lưu trong `current.coderun` (`code = 'EOptionCLS'`).
- 📕: Thực hiện theo mô tả [BẮT ĐẦU THỰC HIỆN CĐHA MẶC ĐỊNH ĐỂ TRỐNG BS ĐỌC KẾT QUẢ THEO TÙY CHỌN EOPTIONCLS, TỰ ĐỘNG NẠP MÃ MÁY THỰC HIỆN TRONG RAM VÀ ĐỒNG BỘ LỌC Ê-KÍP THEO LOẠI CLS TRÊN DIAGNOSE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-tolaptrinh-192-bat-dau-thuc-hien-cdha-trong-bs-doc-kq-va-loc-ma-may-ekip.md) ![comp1](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-192/202612150805-059_issue192-comp1-case1-xq3020-v2.png) ![comp2](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-192/202612150805-056_issue192-comp2-case1-dt01.png) ![comp3](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-192/202612150805-057_issue192-comp3-case3-ekip.png) ![comp4](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-192/202612150805-060_issue192-comp4-option-case4.png) ![comp5](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-192/202612150805-061_issue192-comp5-case2-diagnose.png)

## [v.3.26.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612140-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.XForms] Đồng bộ phát hành nút **Đóng** nổi bật (+ phím tắt **ESC**) ngay bên phải cụm `Thao tác ký số` trên màn hình `[Xác nhận ký số]` (`XFrmPdfSignVerification`) khi xem/ký số Phiếu siêu âm, X-Quang, nội soi và các phiếu CĐHA.
- 🐛: [OTH.XForms] Bảo đảm nhấn `ESC` khi thanh tìm kiếm `Find` của `PdfViewer` đang mở chỉ đóng thanh tìm kiếm trước, nhấn `ESC` lần kế tiếp mới đóng màn hình `[Xác nhận ký số]`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/186
- 📗: Không thay đổi cấu trúc hoặc dữ liệu cơ sở dữ liệu (Zero-DDL / Zero-DML).
- 📕: Mở màn hình `[Xác nhận ký số] - Phiếu siêu âm` / CĐHA trên `Diagnose`, bấm nút **Đóng** bên phải cụm `Thao tác ký số` hoặc nhấn **ESC** để đóng nhanh về `FrmDanhSach`.
- Thực hiện theo mô tả [BỔ SUNG NÚT ĐÓNG NỔI BẬT VÀ PHÍM TẮT ESC TRÊN MÀN HÌNH XÁC NHẬN KÝ SỐ DÙNG CHUNG TOÀN HỆ THỐNG](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUNG/Mo-ta-tolaptrinh-186-nut-dong-xac-nhan-ky-so.md)
- Ảnh kiểm chứng E2E Trước/Sau (Diagnose): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-186/202612131529-debug-image-diagnose-xfrmpdfsignverification-truoc-sau-nut-dong.png
- Ảnh kiểm chứng E2E đóng mượt về form cha (Diagnose): https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-186/202612131529-debug-image-diagnose-xfrmpdfsignverification-dong-ve-form-cha.png
- ✨: [Diagnose / DH.DALCLS / DH.BLLCLS / DH.Classes / DH.BaoCao / Utilities.Executable] Đồng bộ phát hành tính năng ưu tiên Khoa Cận Lâm Sàng (khoaduoc = 5) nhóm theo Đơn vị trên FrmDSBacSi (giữ nguyên bố cục 1 form với nút xanh Chọn ê kíp thực hiện, mặc định thu gọn ẩn toàn bộ row chỉ hiển thị các nhóm Đơn vị — nhấn `+` để bung) và lọc danh sách Ê kíp thực hiện (xfrmEKip_TraKQ) theo Loại CLS cấu hình của máy Diagnose kèm checkbox Hiển thị tất cả ê kíp và khai báo nhiều Loại CLS.
- 🐛: Tương thích ngược 100% khi CSDL chưa chạy SQL Admin bổ sung current.dmekip.maloaicls (0 crash, fallback dmmamay.maloaicls), bảo toàn phân quyền Thêm/Sửa/Xóa ê kíp (TOLAPTRINH#180), 0% hồi quy Laboratory (FrmDSBacSi(1)) và FrmThuThuatPhauThuat.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/183
- 📗: Cung cấp script SQL Admin PostgreSQL 9.4+ idempotent (SQL-Admin-tolaptrinh-183-dmekip-maloaicls-pg94.sql, 0 DDL runtime). Thực hiện theo mô tả [ƯU TIÊN KHOA CẬN LÂM SÀNG KHI CHỌN NHÂN VIÊN CHẨN ĐOÁN VÀ LỌC Ê KÍP THỰC HIỆN THEO LOẠI CLS CỦA MÁY TRÊN DIAGNOSE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-tolaptrinh-183-diagnose-chon-bs-ekip-theo-loaicls.md)
- 📕: Bật tùy chọn trên HospitalAdmin → XFrmOptionCLS, sau đó thao tác trên Diagnose → Tiện ích → Chọn nhân viên chẩn đoán (FrmDSBacSi) và Chọn ê kíp (xfrmEKip_TraKQ):
  - Đối chiếu FrmDSBacSi Trước vs Sau: ![E2E 2 - FrmDSBacSi](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-183/202612131934-debug-image-diagnose-frmdsbacsi-truoc-sau-khoa-cls.png)
  - Lọc xfrmEKip_TraKQ theo Loại CLS máy & Hiển thị tất cả ê kíp: ![E2E 3 - xfrmEKip_TraKQ](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-183/202612131913-debug-image-diagnose-xfrmekip-loc-theo-loaicls-may.png)
  - Bảo toàn phân quyền #180, Hồi quy & EXPLAIN ANALYZE: ![E2E 4 - Regression & EXPLAIN](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-183/202612131913-debug-image-diagnose-hoiquy-phanquyen180-lab-explain.png)

## [v.3.26.1213.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612132-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung áp dụng phân quyền Thêm/Sửa/Xóa Danh sách ê kíp thực hiện (`xfrmEKip_TraKQ`, `DH.BaoCao.dll`) trên phân hệ `Diagnose` cho cả **Form chọn bác sĩ (`FrmDSBacSi` → Chọn ê kíp)**, **Lập phiếu PTTT trên form danh sách (`FrmThuThuatPhauThuat` → Chọn ê kíp)** và **Bắt đầu thực hiện CĐHA (`XFrmBatDauThucHienCDHA`)** theo cấu hình `EOptionAdmin.EkipPtttPhanQuyen` (`0`/`1`/`2`).
- 🐛: Đảm bảo nhận diện chính xác tài khoản đăng nhập `ClsDangNhap.Taikhoan` & quyền Admin phân hệ `DIAGNOSE` (`module = "6"`), khóa chặt Thêm/Sửa/Xóa `dmekip` kèm thanh ghi chú đáy form khi bật khóa, đồng thời giữ nguyên 100% chức năng **`Chọn ê kíp`** trả dữ liệu về form cha.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/180
- 📗: Không thay đổi cấu trúc CSDL (0 DDL runtime); dùng chung cấu hình `EOptionAdmin` trong `current.coderun` và truy vấn quyền chỉ đọc `current.psndnhom`, `current.dmnhomnd`, `current.psquyennhom` (`COALESCE(b.admin, false) = true`).
- 📕: Cấu hình tại `Admin → Công cụ hỗ trợ → Cấu hình tùy chọn quản trị` → Tab `Phân quyền chức năng` (mặc định `0` giữ nguyên hành vi hiện tại). Tài liệu đặc tả DH-02: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PTTT/Mo-ta-tolaptrinh-180-phanquyen-ekip-pttt-coderun.md
  ![Diagnose — Đối chiếu 4 trạng thái phân quyền ê kíp thực hiện (Cấp 0 / Cấp 1 thường / Cấp 1 Admin Diagnose / Cấp 2 Whitelist)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612131125-diag_e2e_collage_cap0_cap1_cap2.png)
  ![Diagnose Điểm vào 1 — Form chọn bác sĩ (FrmDSBacSi): khóa Thêm/Sửa/Xóa ở Cấp 1 nhưng bấm Chọn ê kíp thiết lập về FrmDSBacSi thành công](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612131125-diag_e2e_01_entrypoint1_dsbacsi_locked_chon_ok.png)
  ![Diagnose Điểm vào 2 — Danh sách -> Lập phiếu PTTT (FrmThuThuatPhauThuat): đối chiếu Cấp 0 mặc định vs Cấp 1 bị khóa (vẫn Chọn ê kíp trả thành viên về phiếu PTTT bình thường)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612131125-diag_e2e_02_entrypoint2_pttt_cap0_vs_cap1.png)
  ![Diagnose Cấp 2 — Đối chiếu tài khoản nằm trong DsTaiKhoan (được phép + banner xanh) vs ngoài danh sách (bị khóa + banner vàng)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612131125-diag_e2e_03_cap2_whitelist_vs_outside.png)

## [v.3.26.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp `DH.ChuKySo v.24.26.1213.1` & `XtraRPT v.3.26.1213.1` cho phân hệ Chẩn đoán hình ảnh (`Diagnose`), hỗ trợ ký số song song SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) với khung chữ ký 1:1 theo `XRLabel <<SIGN>>` (timeout `120s`).
- 🐛: Khắc phục lỗi hardcode `["loai"] = 0` trong luồng QT10 `kyTheoQuyTrinh` trên `XtraRPT` (đọc động `loai` từ `current.dmcts`), chuyển `MessageBox.Show` sang `XMsgBox` trên `DH.ChuKySo`, và đồng bộ bản vá `TOLAPTRINH#177` chống `read ECONNRESET` trên dịch vụ ký số.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104) | [hdhiswork/TOLAPTRINH#177](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/177) | [PR C# #575](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/575) | [PR NodeJS #11](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/11)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); dùng chung `cks.url = http://<server>:8440` và `current.dmcts` (`COALESCE(loai, 0)`). Thực hiện theo mô tả [Tích hợp chữ ký số Viettel MySign & tối ưu dịch vụ ký số chung](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1104-tich-hop-cks-viettel-mysign.md).
- 📕: Ký số Phiếu kết quả CĐHA & quy trình trình ký EMR ổn định với cả SoftDream và Viettel MySign.
![Ký số Phiếu chỉ định CLS thật trên Prescription bằng Viettel MySign](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-prescription-frmcanlamsang-in-cls-cks-viettel-1x1.jpg)

## [v.3.26.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật tích hợp chữ ký số Viettel MySign (`loai = 1`) và hỗ trợ chạy song song đa nhà cung cấp (SoftDream `loai = 0` + Viettel MySign `loai = 1`) cho phân hệ Chẩn đoán hình ảnh (`Diagnose`, tích hợp `DH.ChuKySo v.24.26.1213.0` & `XtraRPT v.3.26.1213.0`).
- 🐛: Nâng timeout ký số lên `120s` và vẽ khung chữ ký Viettel 1:1 theo khung `XRLabel` `<<SIGN>>` trên phiếu kết quả CĐHA (không ảnh hưởng layout SoftDream cũ).
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104#issuecomment-60095 (hdhiswork/YEUCAU#1104)) | [PR C# #525](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/525) | [PR NodeJS #10](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/10)
- 📗: Không thay đổi cấu trúc CSDL; dùng chung `cks.url` và `current.dmcts` (`loai = 0` SoftDream, `loai = 1` Viettel MySign).
- 📕: Ký số phiếu kết quả CĐHA qua `XFrmPdfSignVerification` với tài khoản Viettel MySign đã bật "Lưu phiên ký tự động".
  ![Ký số Phiếu KQXN thật bằng Viettel MySign trên XFrmPdfSignVerification](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-his-xfrmpdfsign-phieuthathis-viettel-live.png)

## [v.3.26.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612080-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.XML4750, DH.DALCLS] Tăng tốc lưu KQ CĐHA: sửa câu kiểm tra thời gian theo nhân viên và 3 câu kiểm tra `pskhamha` để dùng index.
- 🐛: [DH.XML4750, DH.DALCLS] Lưu KQ X-quang ~3 phút tại PK Medic Miền Đông (câu kiểm tra theo nhân viên nối nhầm `ha.makb = ha.makb`, các câu `ngaycd::date` quét toàn bảng `pskhamha`). Đối chiếu trên bản sao lưu đơn vị: tổng ~23 giây → ~0,15 giây / lần lưu, kết quả kiểm tra giống hệt.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1078 (Phân tích và triển khai: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/468)
- 📗: [Tổng hợp DLL liên quan] DH.XML4750 (Helper.GetThoiGianThucHienYLenhNhanVien / GetNgayKetQuaNhanVien), DH.DALCLS (PsKhamHAAdapter). Không thay đổi cấu trúc CSDL. Script tối ưu CSDL cho HTTK trong tài liệu: [Mo-ta-yeucau-1078-toc-do-tra-ket-qua-cls-chan-doan-cu.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-yeucau-1078-toc-do-tra-ket-qua-cls-chan-doan-cu.md) ([Local Relative](../../Mo-ta-he-thong/CHANDOANHINHANH/Mo-ta-yeucau-1078-toc-do-tra-ket-qua-cls-chan-doan-cu.md))
- 📕: Diagnose -> Chẩn đoán -> X-quang / Siêu âm ... -> nhập KQ -> Lưu.
![Diagnose X-quang: Chỉnh → Lưu kết quả lưu ngay (sau sửa)](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1078/debug-image-yeucau1078-diagnose-xquang-luu.gif)
![Đối chiếu trước / sau](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1078/debug-image-yeucau1078-doi-chieu-truoc-sau.png)

## [v.3.26.1206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chức năng **BAĐT - Ký số Phiếu Phẫu thuật/Thủ thuật** và **BAĐT - Hủy Ký số Phiếu Phẫu thuật/Thủ thuật** (từ `Utilities.Executable v1.26.1206.0`, form `FrmThuThuatPhauThuat`) trên phân hệ `Diagnose`, hoạt động tương đương `FrmPhauThuat` trên `Prescription`.
- 🐛: Đảm bảo an toàn dữ liệu khi ký số/hủy ký số: kiểm tra `IsNullDate`, đồng bộ lưới Ê kíp `dgEKip`, đồng nhất `strID` giữa Ký số & Hủy Ký số.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1088
- 📗: Không thay đổi DDL CSDL; tái sử dụng cấu hình `current.coderun` (`code = 'badt'`, `EMR_PHIEUPTTT = EMR80009`), mẫu in `precription_phauthuat_thuthuat`, ghi log `badt_dhs.signs` (`module = 'Diagnose'`, `loaikyso = 'EMR_PHIEUPTTT'`, `trangthai = 'KY' | 'HUYKY'`).
- 📕: Đã kiểm thử E2E thành công trên CSDL `nghia_db_vienydhdt2026015943` (BN `2026015944`, dịch vụ `NO13` — Nội soi trực tràng ống mềm không sinh thiết).
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1088/202612060114-416_debug-image-diagnose-frmdanhsach-chon-noisoi.png)
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1088/202612060121-420_debug-image-diagnose-frmthuthuatphauthuat-nut-kyso-ro.png)
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1088/202612060122-421_debug-image-diagnose-kyso-emr-pdf-thanhcong.png)
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1088/202612060123-422_debug-image-diagnose-huykyso-emr-hoantat-e2e.png)
🎬 [Video E2E có overlay hướng dẫn](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1088/202612060123-423_video_agy-issue-1088-diagnose-e2e-v3_1796520213643.mp4)

## [v.3.26.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612050-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable] Cải thiện UX trên `FrmDSBacSi`: đưa nút **Chọn ê kíp thực hiện** (`pnlChonEkip`, nền xanh dương `#1976D2`, icon nhóm nhân viên) xuống đáy panel **Danh sách nhân viên/bác sĩ** và nút **Hủy bộ ê kíp** (`pnlHuyEkip`, nền đỏ nhạt pha trắng `#FDE6E6`, chữ & icon hủy chọn đỏ đậm `#B71C1C`) xuống đáy panel **Danh sách nhân viên/bác sĩ đã chọn**, cả hai nút đều `DockStyle.Fill` toàn chiều rộng panel đáy.
- 🐛: [Utilities.Executable] Khắc phục bố cục 2 nút thao tác ê kíp bị tách xa 2 bên ở thanh đáy `groupBox5`, căn giữa cụm `cbButton` (`Xóa` / `Đóng`), giữ ẩn 2 panel ê kíp khi `loai != 0` và phát hành đồng bộ `Diagnose.exe` kèm `Utilities.Executable.dll` mới nhất.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1104#issuecomment-56883 (hdhiswork/LOI#1104)
- 📗: Không thay đổi cấu trúc CSDL; giữ nguyên luồng đồng bộ `ClsDiagnoseEkipHelper` và `current.lichtruc_diagnose` / `current.dmekip` / `current.ekippt`. Tài liệu: [Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md](../../Mo-ta-he-thong/DIAGNOSE/Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md)
- 📕: Trên phân hệ `Diagnose` (`FrmDSBacSi`), người dùng thao tác **Chọn ê kíp thực hiện** và **Hủy bộ ê kíp** trực tiếp ngay dưới danh sách tương ứng với kích thước full-panel và màu sắc trực quan theo trạng thái.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/202612050247-365_debug-image-diagnose-frmdsbacsi-ux-fill-thu-cong.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/202612050250-367_debug-image-diagnose-frmdsbacsi-ux-fill-do-nhat.png)

## [v.3.26.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói phát hành lại `Diagnose.exe` đồng bộ đầy đủ với `DH.PublicCLS.dll` (`3.26.1203.1`), `OTH.XForms.v.1.0.dll` (`1.26.1203.0`) và `OTH.Entity.dll` (`1.26.1203.0`) trên `dhlibraries`, áp dụng cấu hình mapping `EOptionPACS.ModalityGroupMap` (`dmloaicls.maloai -> orders[].group`).
- 🐛: Đảm bảo bản đóng gói CI `Diagnose.exe` mang đúng `DH.PublicCLS.dll v.3.26.1203.1` mới nhất hỗ trợ mapping động theo `dmloaicls` và lọc `kho` phi hình ảnh an toàn.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Đọc bảng `ModalityGroupMap` từ `current.coderun` (`code = 'EOptionPACS'`), ghi log kiểm toán vào `current.pacs_message_log` và cập nhật/rollback `current.chidinhcls.idpacs`. Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Đóng gói lại bộ cài `Diagnose` đồng bộ đầy đủ DLL mới nhất từ `dhlibraries`.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-diagnose-vietradjson-fullflow.png)

## [v.3.26.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phân hệ Chẩn đoán hình ảnh (`Diagnose.exe`) sử dụng `DH.PublicCLS` mới hỗ trợ cấu hình mapping nhóm máy `EOptionPACS.ModalityGroupMap` theo `dmloaicls` (`XQ/XQKTS -> DR`, `CCT -> CT`, ...) khi gửi/hủy/cập nhật/xem ảnh PACS VIETRAD & đối tác khác.
- 🐛: Đảm bảo các phiếu X-Quang gửi từ `Diagnose` áp dụng đúng `orders[].group` từ cấu hình `EOptionPACS` và hiển thị thông báo đồng bộ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Sử dụng cấu hình JSON `EOptionPACS.ModalityGroupMap` trong `current.coderun`, cập nhật `current.chidinhcls.idpacs` và log `current.pacs_message_log`. Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Đóng gói phát hành EXE `Diagnose` đồng bộ với thư viện lõi `DH.PublicCLS`.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-diagnose-vietradjson-fullflow.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-publiccls-vietradjson-send-cancel-viewer.png)

## [v.3.26.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32612020-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable] Chuẩn hóa điều phối Bộ ê kíp thực hiện (`ClsDiagnoseEkipHelper`), phủ đồng bộ `dtEkip` lên toàn bộ 15 form kết quả CĐHA/TDCN (`SA`, `NS1`, `MO`, `NS2`, `CCT`, `MRI`, `XQ`, `XQKTS`, `TDCN`, ...) và bổ sung thanh hiển thị chế độ + nút **Hủy bộ ê kíp** trên `FrmDSBacSi`.
- 🐛: [Utilities.Executable] Sửa triệt để lỗi form `NS2`/`CCT`/`MRI`/`XQ`/`XQKTS` không nhận bộ ê kíp, lỗi vi phạm ràng buộc `ekippt_loai_chk` (`"01"`/`"02"`) khi xóa/chỉnh thành viên trực, lỗi chế độ trực thủ công kích hoạt nhầm bộ ê kíp và lỗi `mamay.Split(';')` làm mất fallback `GetMaMayNV`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1104#issuecomment-56501 (hdhiswork/LOI#1104)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1104#issuecomment-56503 (hdhiswork/LOI#1104)
- 📗: Không thay đổi cấu trúc CSDL; đảm bảo mọi bản ghi lưu `current.ekippt` chỉ dùng mã `CHINH`/`PHU`/`GIUPVIEC`/`VANHANH`. Tài liệu: [Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md](../../Mo-ta-he-thong/DIAGNOSE/Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md)
- 📕: Trên phân hệ `Diagnose` (EXE chính), thao tác Bộ ê kíp, Hủy bộ ê kíp, chọn trực thủ công và lưu kết quả trên toàn bộ 15 form CLS hoạt động đồng nhất.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-frmdsbacsi-retest_chon_bo_ekip.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-frmdsbacsi-retest_xoa_thanh_vien.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-frmsieuamnoisoi-retest_mo_sa200.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-frmsieuamnoisoi-retest_luu_sa200.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-frmdanhsach-retest_ketqua_pttt.png)

## [v.3.26.1129.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611291-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable] Đồng bộ thành viên ê kíp thực hiện trực tiếp từ danh mục `current.dmekip` (hoặc `current.lichtruc_diagnose` khi tùy chỉnh trực tiếp) trên `FrmDSBacSi`, `FrmDanhSach`, `ClsEkipFlyoutHelper` và `FrmSieuAmNoiSoi`.
- 🐛: [Utilities.Executable] Khắc phục lỗi khi thay đổi/xóa thành viên bộ ê kíp trong danh mục nhưng nút con mắt và dữ liệu lưu `current.ekippt` vẫn giữ bộ ê kíp cũ; bổ sung hộp thoại xác nhận hiển thị danh sách cũ/mới khi lưu kết quả phát hiện thay đổi ê kíp.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1104
- 📗: Không thay đổi cấu trúc CSDL. Đọc đồng bộ từ `current.dmekip` / `current.lichtruc_diagnose` và lưu `current.ekippt`. Tài liệu: [Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md](../../Mo-ta-he-thong/DIAGNOSE/Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md)
- 📕: Trên phân hệ `Diagnose` (EXE chính), cập nhật `Utilities.Executable.v.1.26.1129.0` đồng bộ luồng chọn/xem/lưu ê kíp thực hiện CLS.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-xfrmekip-chon-bo-ekip.jpg)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-frmsieuamnoisoi-xem-ekip-conmat.jpg)

## [v.3.26.1129.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611290-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.PublicCLS] Chuẩn hóa tích hợp PACS VIETRAD (JSON thuần theo PDF Mục 3.3.1–3.3.6) trên 1 luồng điều phối chung với `ECO_HL7`: chuẩn hóa JSON Order/Cancel (`status = 'NEW'/'CANCELLED'`, `priority`, `healthInsurance`), phân tích phản hồi Array/Object lỗi, tạo link Viewer ký MD5 (`serviceID`, `user`, `expires`, `signature`), đọc kết quả `orders[].diagnosis[]` và bổ sung `EnrichBhytDates` (`bnnoitru` / `psdangky`) cùng timeout động `EOptionPACS`.
- 🐛: [DH.PublicCLS] Khắc phục sai lệch payload JSON gửi Vietrad khi gửi/hủy chỉ định và chữ ký MD5 link Viewer, giữ tương thích ngược hoàn toàn với `ECO_HL7` và các chế độ PACS hiện có.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/355
- 📗: Đọc hạn thẻ BHYT từ `current.bnnoitru` / `current.psdangky`, cấu hình `current.coderun` (`EOptionPACS`), cập nhật/rollback `current.chidinhcls.idpacs` (`varchar(50)`). Không thay đổi hàm `badt_dhs.insertdiagnose`.
- 📕: Trên phân hệ `Diagnose` (EXE chính), chỉ định/hủy/xem phim PACS cấu hình `VIETRAD_JSON` vận hành thống nhất qua `DH.PublicCLS` trên 1 luồng chung với `ECO_HL7`.
- Tài liệu mô tả: [Tích hợp PACS VIETRAD (JSON thuần) và InsertDiagnose - Issue #1058](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-publiccls-vietradjson-send-cancel-viewer.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-diagnose-vietradjson-fullflow.png)
![](https://images-worker.tlt15.workers.dev/i/01a2169b-9319-73e0-82ce-58431ecd581a)
![](https://images-worker.tlt49.workers.dev/i/01a2169b-5e8a-75c7-a427-af67d337bc37)
- ✨: [Utilities.Executable] Đồng bộ thành viên ê kíp thực hiện trực tiếp từ danh mục `current.dmekip` (hoặc `current.lichtruc_diagnose` khi tùy chỉnh trực tiếp) trên `FrmDSBacSi`, `FrmDanhSach`, `ClsEkipFlyoutHelper` và `FrmSieuAmNoiSoi`.
- 🐛: [Utilities.Executable] Khắc phục lỗi khi thay đổi/xóa thành viên bộ ê kíp trong danh mục nhưng nút con mắt và dữ liệu lưu `current.ekippt` vẫn giữ bộ ê kíp cũ; bổ sung hộp thoại xác nhận hiển thị danh sách cũ/mới khi lưu kết quả phát hiện thay đổi ê kíp.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1104
- 📗: Không thay đổi cấu trúc CSDL. Đọc đồng bộ từ `current.dmekip` / `current.lichtruc_diagnose` và lưu `current.ekippt`. Tài liệu: [Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md](../../Mo-ta-he-thong/DIAGNOSE/Mo-ta-loi-1104-dong-bo-ekip-khi-thay-doi-bo-ekip.md)
- 📕: Trên phân hệ `Diagnose` (EXE chính), cập nhật `Utilities.Executable.v.1.26.1129.0` đồng bộ luồng chọn/xem/lưu ê kíp thực hiện CLS.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-xfrmekip-chon-bo-ekip.jpg)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1104/debug-image-diagnose-frmsieuamnoisoi-xem-ekip-conmat.jpg)

## [v.3.26.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611260-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.PublicCLS] Chuẩn hóa tích hợp PACS VIETRAD (JSON thuần theo PDF Mục 3.3.1–3.3.6) trên 1 luồng điều phối chung với `ECO_HL7`: chuẩn hóa JSON Order/Cancel (`status = 'NEW'/'CANCELLED'`, `priority`, `healthInsurance`), phân tích phản hồi Array/Object lỗi, tạo link Viewer ký MD5 (`serviceID`, `user`, `expires`, `signature`), đọc kết quả `orders[].diagnosis[]` và bổ sung `EnrichBhytDates` (`bnnoitru` / `psdangky`) cùng timeout động `EOptionPACS`.
- 🐛: [DH.PublicCLS] Khắc phục sai lệch payload JSON gửi Vietrad khi gửi/hủy chỉ định và chữ ký MD5 link Viewer, giữ tương thích ngược hoàn toàn với `ECO_HL7` và các chế độ PACS hiện có.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/355
- 📗: Đọc hạn thẻ BHYT từ `current.bnnoitru` / `current.psdangky`, cấu hình `current.coderun` (`EOptionPACS`), cập nhật/rollback `current.chidinhcls.idpacs` (`varchar(50)`). Không thay đổi hàm `badt_dhs.insertdiagnose`.
- 📕: Trên phân hệ `Diagnose` (EXE chính), chỉ định/hủy/xem phim PACS cấu hình `VIETRAD_JSON` vận hành thống nhất qua `DH.PublicCLS` trên 1 luồng chung với `ECO_HL7`.
- Tài liệu mô tả: [Tích hợp PACS VIETRAD (JSON thuần) và InsertDiagnose - Issue #1058](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-publiccls-vietradjson-send-cancel-viewer.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-diagnose-vietradjson-fullflow.png)
![](https://images-worker.tlt15.workers.dev/i/01a2169b-9319-73e0-82ce-58431ecd581a)
![](https://images-worker.tlt49.workers.dev/i/01a2169b-5e8a-75c7-a427-af67d337bc37)

## [v.3.26.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ thư viện `DH.PublicCLS` mới nhất: chuẩn hóa cô lập `idpacs` theo từng dòng dịch vụ khi gửi thủ công / gửi lại PACS và thống nhất cấu trúc HL7 `OBR-2` dạng `|[idpacs]^[idpacs]|`.
- 🐛: Khắc phục lỗi mất/trùng `idpacs` khi xử lý theo `idchidinh` và chuẩn hóa `OBR-2`, `ORC-12` khi gửi chỉ định từ phân hệ Chẩn đoán hình ảnh (`Diagnose`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1052 , https://i.dh-his.com/hdhiswork/LOI/issues/1103
- 📗: Không thay đổi cấu trúc CSDL tại `Diagnose`; sử dụng `current.chidinhcls` và `current.pacs_message_log`.
- 📕: Mở Chẩn đoán hình ảnh (`Diagnose`) -> Chọn chỉ định chưa gửi -> Bấm Gửi PACS -> Lưu đúng `idpacs` riêng cho từng dịch vụ và xuất `OBR-2` chuẩn `|[idpacs]^[idpacs]|`.
![Minh chứng kiểm thử](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1052/debug-image-publiccls-pacsdispatcher-bac-si-va-idpacs.png)

## [v.3.26.1122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung cơ chế hỏi thiết kế trang in X-Quang ở cả 2 trạng thái (Chưa ký và Đã ký) cho tài khoản admin; truyền form cha thực tế cho hộp thoại DevExpress
- 🐛: Sửa lỗi tài khoản admin bị thiếu khi fallback in thường khiến không hiển thị hộp thoại thiết kế trang in X-Quang; sửa lỗi phiếu đã ký gọi thẳng ViewFileKySoEMR ngắt luồng không hỏi thiết kế
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1100#issuecomment-54244 (hdhiswork/LOI#1100)
- 📗: current.chidinhcls, current.pskhamha, current.system (cks.ketquacls), current.dmcts, current.xtrareports (Diagnose_Xquang)
- 📕: Quản trị viên admin khi xem/in kết quả X-Quang ở bất kỳ trạng thái nào (đã ký số hoặc chưa ký số) đều nhận được hộp thoại hỏi thiết kế lại trang in; chọn Đồng ý để mở DevExpress Report Designer, chọn Bỏ qua để xem in hoặc xem file PDF đã ký bình thường

## [v.3.26.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ giao diện Chẩn đoán hình ảnh (Diagnose) với cơ chế ký số kết quả CLS: Bảo toàn tài khoản `admin` khi in kết quả X-Quang để hiển thị hộp thoại hỏi thiết kế lại trang in; Cảnh báo rõ ràng cho người dùng khi bác sĩ thực hiện Điện tim chưa được cấp Chứng thư số (CTS).
- 🐛: Khắc phục lỗi khi `cks.ketquacls = 2`, xem kết quả X-Quang không hiện thông báo hỏi thiết kế lại trang in; Khắc phục lỗi in/xem kết quả Điện tim không ký số và không có thông báo lỗi.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1100
- 📗: CSDL `pkpn_16`, bảng `current.system`, `current.dmcts`, `current.pskhamha`, `current.xtrareports`.
- 📕: Bác sĩ và Quản trị viên sử dụng phân hệ Chẩn đoán hình ảnh: Quản trị viên được vào thiết kế mẫu in để chỉnh kích thước cụm chữ ký; Bác sĩ được thông báo minh bạch khi chưa có chứng thư số để liên hệ quản trị cấu hình.

## [v.3.26.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Nâng kích thước chữ ký số tối ưu (Width tối thiểu 250 pt, Height 65-75 pt) và kiểm soát chính xác luồng ký số thủ công theo tham số cks.ketquacls = 1
- 🐛: Khắc phục lỗi khi cks.ketquacls = 1 trả kết quả X-Quang (hoặc CLS khác) click Lưu vẫn thực hiện ký số; tối ưu kích thước cụm con dấu to rõ, đậm nét theo thiết kế và chống đè chữ (LOI #1100)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1100
- 📗: CSDL pkpn_16 @ 192.168.50.79:5433 - Tham số cks.ketquacls, ha.ketquacls, bảng current.xtrareports, current.chidinhcls, current.dmcts
- 📕: Phân hệ Chẩn đoán hình ảnh (Diagnose) - Khi cks.ketquacls = 1, form lưu kết quả gọi xem trước thông thường (thucHienKySo = false), chỉ ký số khi bác sĩ chủ động chọn menu 'Ký số SoftDream' hoặc bấm Ký số; kích thước con dấu được mở rộng tối ưu 250 pt bề ngang, vừa vặn trang in và hiển thị to rõ
- ✨: Chuẩn hóa tọa độ và vị trí con dấu chữ ký số khớp chính xác 100% theo thuộc tính Size và TextAlignment của XRLabel thiết kế (Quy đổi Points 72 DPI), rà soát toàn diện luồng ký số theo tham số cks.ketquacls (0, 1, 2)
- 🐛: Khắc phục lỗi con dấu chữ ký số bị đè lên chức danh Bác sĩ điều trị và Bác sĩ chuyên khoa do lệch hệ tọa độ PDF và căn lề dọc (LOI #1100)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1100
- 📗: CSDL pkpn_16 @ 192.168.50.79:5433 - Tham số cks.ketquacls, ha.ketquacls, bảng current.xtrareports, current.chidinhcls, current.dmcts
- 📕: Phân hệ Chẩn đoán hình ảnh (Diagnose) - Tự động nhận diện căn lề TextAlignment (TopCenter: đáy = maxY - H; MiddleCenter: căn giữa tâm marker), quy đổi đơn vị thiết kế sang PDF Points, chống đè chữ tuyệt đối
- ✨: Mở rộng khả năng thiết kế trang in DevExpress, trích xuất kích thước chữ ký số CLS theo đúng thuộc tính Size của XRLabel thiết kế và kiểm soát luồng ký số theo tham số cks.ketquacls
- 🐛: Khắc phục lỗi nút Thiết kế trang in bị khóa mờ khi admin in kết quả; sửa lỗi con dấu chữ ký số bị nhỏ; sửa lỗi printXQUANG tự động gọi ký số khi cks.ketquacls = 0 (LOI #1100)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1100
- 📗: CSDL pkpn_16 @ 192.168.50.79:5433 - Tham số cks.ketquacls, ha.ketquacls, bảng current.xtrareports, current.chidinhcls, current.dmcts
- 📕: Phân hệ Chẩn đoán hình ảnh (Diagnose) - Quản trị viên đăng nhập admin mở danh sách CLS, in/xem trước hoặc ký số đều có quyền thiết kế mẫu in, kích thước con dấu hiển thị to rõ theo đúng kích thước thiết kế XRLabel (label16, label15...) và tuân thủ đúng tham số cks.ketquacls
![Minh chứng kết quả in Phiếu X-Quang tọa độ chữ ký số chuẩn xác](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1100/debug-image-diagnose-phieuxquang-cks-toado-chuan.png)
![Hộp thoại hỏi admin thiết kế lại trang in khi ký số](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1100/debug-image-diagnose-hopthoai-thietketrangin-dongy.jpg)
![Nút Thiết kế trang in sáng rõ trên FrmPrintPreview](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1100/debug-image-diagnose-frmprintpreview-btneditxrpt-enabled.jpg)
![Minh chứng tọa độ chữ ký số chuẩn khớp thiết kế XtraLabel](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1100/debug-image-diagnose-clsxtrarpt-toado-cks-chuan.png)
![Trích xuất kích thước chữ ký động theo thuộc tính Size của label marker](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1100/debug-image-diagnose-clsxtrarpt-kichthuoc-theolabel.png)
![Nút Thiết kế trang in được bật cho admin](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1100/debug-image-diagnose-frmprintpreview-thietketranginenabled.png)
![Kích thước con dấu chữ ký số 260x95 pt](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1100/debug-image-diagnose-clsxtrarpt-kichthuoccks200x75.png)

## [v.3.26.1118.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611181-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose] Đồng bộ Utilities.Executable (v.1.26.1118.1) và DH.PublicCLS (v.3.26.1118.1) mới nhất, tối ưu hóa chuỗi chẩn đoán OBR-31 gửi máy chủ PACS ECO.
- 🐛: [Diagnose] Khắc phục triệt để lỗi chuỗi chẩn đoán bị lặp tên bệnh phụ không có mã ICD chen vào giữa khi gửi PACS thủ công từ danh sách chỉ định CĐHA (LOI #1096 Comment #53731).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1096#issuecomment-53731 (hdhiswork/LOI#1096)
- 📗: Không thay đổi CSDL; ghi nhận log gửi PACS vào current.pacs_message_log và cập nhật idpacs vào current.chidinhcls.
- 📕: Phân hệ Chẩn đoán hình ảnh (Diagnose) gửi bản tin HL7 OMI^O23 chuẩn sang PACS ECO với OBR-31 hiển thị đúng thứ tự từng chẩn đoán kèm mã ICD tương ứng.

## [v.3.26.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611180-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose] Đồng bộ Utilities.Executable và DH.PublicCLS mới nhất, tối ưu hóa chuỗi chẩn đoán OBR-31 gửi máy chủ PACS ECO.
- 🐛: [Diagnose] Khắc phục triệt để lỗi chuỗi chẩn đoán bị lặp tên bệnh phụ không có mã ICD chen vào giữa khi gửi PACS thủ công từ danh sách chỉ định CĐHA (LOI #1096 Comment #53731).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1096#issuecomment-53731 (hdhiswork/LOI#1096)
- 📗: Không thay đổi CSDL; ghi nhận log gửi PACS vào current.pacs_message_log và cập nhật idpacs vào current.chidinhcls.
- 📕: Phân hệ Chẩn đoán hình ảnh (Diagnose) gửi bản tin HL7 OMI^O23 chuẩn sang PACS ECO với OBR-31 hiển thị đúng thứ tự từng chẩn đoán kèm mã ICD tương ứng.

## [v.3.26.1117.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611171-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & DH.PublicCLS] Đồng bộ thư viện DH.PublicCLS.dll (v.3.26.1117.0) cập nhật chuẩn hóa chuỗi chẩn đoán ICD và bản tin HL7 OMI^O23 gửi máy chủ PACS ECO.
- 🐛: [Diagnose] Sửa lỗi gửi lại PACS thủ công (ProcessManualResendPacs) tách đúng chẩn đoán chính và phụ từ chuỗi kqcdoan gộp, đảm bảo mã ICD chính đi liền sau tên chẩn đoán chính thay vì bị đẩy ra cuối (LOI #1096).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1096
- 📗: Không thay đổi CSDL; dữ liệu đọc từ current.chidinhcls.
- 📕: Phân hệ Chẩn đoán hình ảnh (Diagnose) đóng gói kèm DH.PublicCLS.dll mới nhất, chức năng Gửi lại PACS tạo chuỗi OBR-31 chuẩn.

## [v.3.26.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Không có
- 🐛: Dồn nhật ký từ DH.ReportCLS: Sửa lỗi không ký số BAĐT được cho phiếu X-Quang, XQKTS và MRI
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1097
- 📗: Đối soát dữ liệu ký số tại bảng badt_dhs.signs trên CSDL emr_omon
- 📕: Xem chi tiết đặc tả tại [Mo-ta-sua-loi-ky-so-badt-xquang-mri-loi-1097.md](../../Mo-ta-he-thong/CHANDOANHINHANH/Mo-ta-sua-loi-ky-so-badt-xquang-mri-loi-1097.md)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1097/debug-image-diagnose-xq-badt-kyso.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1097/debug-image-diagnose-fullflow-mdi.png)

## [v.3.26.1116.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Sổ chẩn đoán hình ảnh: cột "Nhân viên thực hiện y lệnh" hiển thị người trả kết quả + toàn bộ bộ ekip đã chọn khi thực hiện (giống XML3.NGUOI_THUC_HIEN), bỏ trùng tên, cách nhau "; ". Cập nhật DLL liên quan: DataHelper (SoAdapter.GetSoChanDoan). Reports dùng chung form Sổ CĐHA nên nhận thay đổi khi cập nhật DataHelper.dll.
- 🐛: Khắc phục Sổ chẩn đoán hình ảnh chỉ hiện 1 nhân viên (tài khoản trả kết quả) trong khi XML3.NGUOI_THUC_HIEN đã xuất đủ bộ ekip.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1009 (báo cáo: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/342)
- 📗: Không thay đổi CSDL. Mô tả: [Mo-ta-yeucau-1009-so-cdha-nhanvien-ekip.md](../../Mo-ta-he-thong/DIAGNOSE/Mo-ta-yeucau-1009-so-cdha-nhanvien-ekip.md)
- 📕: Báo cáo -> Sổ chẩn đoán -> chọn thời gian -> Xem: CLS có chọn bộ ekip hiện "người trả KQ; thành viên ekip..."; CLS không có ekip hiện như cũ.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1009/debug-image-diagnose-frmsochandoanhinhanh-nhanvien-ekip.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1009/debug-image-diagnose-sochandoanhinhanh-nhanvien-ekip.png)

## [v.3.26.1115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ cập nhật phân hệ Chẩn đoán hình ảnh (Diagnose.exe) theo thư viện nền tảng DH.PublicCLS và Utilities.Executable mới nhất; chuẩn hóa giao tiếp PACS theo từng đối tác y tế.
- 🐛: Loại bỏ lỗi 404 Savina và các popup cảnh báo rác khi mở danh sách bệnh nhân và các form chẩn đoán hình ảnh tại BV ĐK Tâm Phúc (60152).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1093#issuecomment-53156 (hdhiswork/LOI#1093)

## [v.3.26.1113.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611132-NasDHSolutions.json)</sup></sup></sub>
- ✨: `Đồng bộ cập nhật Utilities.Executable.dll hỗ trợ chuyển PACS tiếng Việt có dấu và định tuyến modern flow`
- 🐛: `Khắc phục triệt để lỗi mất dấu tiếng Việt và lỗi cột chuyenpacs trên phân hệ Chẩn đoán hình ảnh Diagnose`
- ☑: `https://i.dh-his.com/hdhiswork/LOI/issues/1091`

## [v.3.26.1113.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật thư viện DLL liên quan: DH.PublicCLS hỗ trợ chuẩn hóa điều kiện kích hoạt Modern/Legacy PACS và báo lỗi gửi PACS chuẩn xác.
- 🐛: Khắc phục lỗi không gửi được PACS đối với bệnh viện sử dụng cấu hình Legacy (như BV Tâm Phúc), đảm bảo sinh mã Accession Number đúng theo tham số ha.idpacs.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1093 (hdhiswork/LOI#1093)

## [v.3.26.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật thư viện DLL liên quan: Utilities.Executable hỗ trợ chuẩn gửi dữ liệu Unicode tiếng Việt có dấu sang hệ thống Modern PACS.
- 🐛: Khắc phục lỗi gửi thông tin không có dấu tiếng Việt sang hệ thống PACS khi bấm nút Gửi PACs trên module Diagnose.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1091 (hdhiswork/LOI#1091)

## [v.3.26.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mở rộng tham số hệ thống cks.ketquacls bổ sung giá trị 2 (tự động ký số khi lưu kết quả) trong diễn giải cấu hình hệ thống FrmMain2; tích hợp tự động ký số kết quả CĐHA/TDCN từ Utilities.Executable và DH.ReportCLS.
- 🐛: Đồng bộ luồng ký số tự động 1-click cho các kỹ thuật X-quang, CT, MRI, Siêu âm, Nội soi, Điện tim, Điện não, Chức năng hô hấp khi lưu kết quả.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/990
- 📗: Cập nhật tài liệu đặc tả hệ thống [Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-YEUCAU-Issue-990-Tu-Dong-Ky-So-Chi-Dinh-CLS.md).
- 📕: Cấu hình cks.ketquacls = 2 trên phân hệ Chẩn đoán hình ảnh tự động hiển thị form xem trước kết quả đã ký số EMR sau khi lưu.

## [v.3.26.1110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611100-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ReportCLS] Cấu hình tên miền trong mã QR xem hình ảnh CĐHA theo tham số `ha.server_link_viewer` (BV Trung Mỹ Tây).
- 🐛: [DH.ReportCLS] Khắc phục lỗi hardcode tên miền cũ `http://qr.benhvienquan12.vn:8088/QR?token=` không thể cấu hình thay đổi trên HIS; Bổ sung kiểm tra mã loại `MRI` để hỗ trợ hiển thị mã QR trên mẫu phiếu tự thiết kế DevExpress.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1011
- 📗: Đọc tiền tố tên miền từ tham số `ha.server_link_viewer` trong `current.system`. Mặc định fallback: `https://pacs.bvdktrungmytay.vn/QR?token=` khi tham số trống đối với mã BV 79029.
- 📕: Tại phân hệ Chẩn đoán hình ảnh (Diagnose), khi in phiếu kết quả CLS (XQ, XQKTS, CT, MRI), mã QR trên phiếu kết quả truy cập hệ thống PACS với tên miền mới và bảo toàn chuỗi mã hóa token TripleDES.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1011/debug-image-diagnose-admin-cauhinh-ha-server-link-viewer.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1011/debug-image-diagnose-cls-phieu-in-qrcode.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1011/debug-image-diagnose-cls-qr-pacs-viewer.png)

## [v.3.26.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611090-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose.exe, Utilities.Executable] Cập nhật và liên kết phiên bản mới Utilities.Executable v.1.26.1109.0 vào module EXE Diagnose: đảm bảo nút 'Lập phiếu PTTT' và 2 cột 'TT/PT', 'Có PT-TT' hiển thị chuẩn xác cho mọi cơ sở dữ liệu bệnh viện (Thánh Tâm, Tâm Phúc, PK Phương Nam...); cho phép click cột TT/PT mở form Lập phiếu PTTT cho tất cả CLS.
- 🐛: [Diagnose.exe] Khắc phục tình trạng Diagnose.exe được build trước khi Utilities.Executable.dll hoàn tất xuất bản làm lệch phiên bản nhị phân; loại bỏ hoàn toàn các rào cản mã cơ sở y tế khi click thao tác lập phiếu PT-TT trên lưới danh sách.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1004#issuecomment-52183 (hdhiswork/YEUCAU#1004)
- 📗: current.chidinhcls, current.phauthuat, current.ekippt, current.dmicd, current.khambenh
- 📕: Khởi chạy Diagnose.exe -> Danh sách bệnh nhân CLS kiểm tra nút 'Lập phiếu PTTT' và 2 cột TT/PT, Có PT-TT hiển thị rõ ràng cho tất cả khách hàng; click cột TT/PT hoặc nút Lập phiếu PTTT mở form tự động nạp ngày thực hiện/kết quả và chẩn đoán chính.
### 📸 HÌNH ẢNH KIỂM CHỨNG KỸ THUẬT ISSUE #1004 (SUPABASE S3)
- URL 1 (FrmDanhSach): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1004/debug-image-diagnose-frmdanhsach-button-columns.png
- URL 2 (FrmThuThuatPhauThuat): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1004/debug-image-diagnose-frmthuthuatphauthuat-auto-fill.png
- URL 3 (CSDL current.phauthuat & current.ekippt): https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1004/debug-image-diagnose-db-ekippt-pttt-tam.png

## [v.3.26.1108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32611080-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose.exe, DH.DALCLS, Utilities.Executable] Rà soát và hoàn thiện dữ liệu đầu ra khi chọn bộ ê kíp trong phân hệ Diagnose: tự động lưu ê kíp thực hiện cho cận lâm sàng không có loại PTTT vào current.ekippt và current.phauthuat (pttt_tam = 1) phục vụ xuất XML3.NGUOI_THUC_HIEN, hiển thị 2 cột TT/PT và Có PT-TT cho tất cả khách hàng, đổi nhãn nút "Lập phiếu PTTT", tự động nạp ngày thực hiện/ngày kết quả và chẩn đoán trước/sau phẫu thuật thủ thuật khi mở hoặc bấm nút Chỉnh.
- 🐛: [DH.DALCLS, Utilities.Executable] Khắc phục lỗi thiếu CCHN người thực hiện trong XML3 đối với các CLS không cấu hình Loại PTTT do bị điều kiện chặn maloaipt tại tầng DAL làm mất dữ liệu ê kíp; khắc phục lỗi các ô Ngày giờ bắt đầu/kết thúc và Chẩn đoán trước/sau PT-TT bị trống hoặc trùng giờ khi bấm nút Chỉnh tại form Lập phiếu PTTT.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1004#issuecomment-52165 (hdhiswork/YEUCAU#1004)
- 📗: current.phauthuat, current.ekippt, current.chidinhcls, current.pskhamha, current.dmcls, current.dmicd, current.khambenh
- 📕: Khởi chạy Diagnose.exe -> Danh sách bệnh nhân CLS kiểm tra 2 cột TT/PT và Có PT-TT; kiểm tra nút Lập phiếu PTTT; mở form Lập phiếu PTTT bấm nút Chỉnh kiểm tra tự động nạp ngày giờ thực hiện/kết quả và chẩn đoán chính; kiểm tra xuất dữ liệu XML3 nạp đủ CCHN ê kíp.
### 📸 HÌNH ẢNH KIỂM CHỨNG KỸ THUẬT ISSUE #1004 (SUPABASE S3)
1. **Hình 1 - Kiểm chứng Giao diện Danh sách CLS (FrmDanhSach):**
   - URL: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1004/debug-image-diagnose-frmdanhsach-button-columns.png
   - Ghi nhận: Nút chức năng `btnEkipCLS` hiển thị nhãn `"Lập phiếu PTTT"`; trên lưới dịch vụ `dgDichVu`, 2 cột `"TT/PT"` và `"Có PT-TT"` hiển thị rõ ràng cho tất cả cơ sở dữ liệu bệnh viện.
2. **Hình 2 - Kiểm chứng Form Lập phiếu PTTT khi bấm nút Chỉnh (FrmThuThuatPhauThuat):**
   - URL: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1004/debug-image-diagnose-frmthuthuatphauthuat-auto-fill.png
   - Ghi nhận: `PT/TT lúc` nạp ngày thực hiện (`12:24:14 07/11/2026`), `Xong lúc` nạp ngày kết quả (`12:24:14 07/11/2026`), `Chẩn đoán trước PT/TT` và `sau PT/TT` tự động nạp mã `A00` và tên `Bệnh tả`, lưới ê kíp nạp đủ 3 nhân viên (`067`, `108`, `085`).
3. **Hình 3 - Kiểm chứng Dữ liệu CSDL và Đầu ra Ê kíp cho CLS không có Loại PTTT (SI107):**
   - URL: https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1004/debug-image-diagnose-db-ekippt-pttt-tam.png
   - Ghi nhận: Bảng `current.phauthuat` có bản ghi chỉ định `CLS.20261107.122441` với `macls = SI107`, `maloai = NULL` (không vi phạm check constraint foreign key), `pttt_tam = 1`; bảng `current.ekippt` lưu đủ 3 dòng thành viên ê kíp (`067`, `108`, `085`) đảm bảo XML3.NGUOI_THUC_HIEN nạp đủ CCHN và XML4/XML5 tự động loại trừ an toàn.

## [v.3.26.1031.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610312-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610312-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610312-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hoàn thiện tính năng ký số kết quả CĐHA & TDCN: bảo vệ thông tin Bác sĩ trả kết quả trên 15 form, tự động nạp tài khoản ký số đối soát theo 4 trường khóa.
- 🐛: Khắc phục lỗi khi mở lại ca bệnh đã có kết quả hoặc ký số từ danh sách/form CĐHA bị tài khoản đang đăng nhập ghi đè lên Bác sĩ trả kết quả, làm mất con dấu ký số của Bác sĩ chuyên khoa.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/919
- 📗: Đối soát bảng `current.pskhamha` và `current.chidinhcls` theo đủ 4 trường khóa `(mabn, makb, macls, ngaykcb)` bằng `NpgsqlParameter` chuẩn xác.
- 📕: Phân hệ Diagnose (CĐHA & TDCN): Khi mở xem lại hoặc ký số từ danh sách, tự động bảo vệ `manv_truc = manvOld`, đảm bảo giữ nguyên bác sĩ đã đọc kết quả và tài khoản ký số hợp lệ.
![Phiếu kết quả X-Quang 2 chữ ký số hợp lệ](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-xfrmpdfsign-xquang-2chukyso-hop-le.png)

## [v.3.26.1031.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610311-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose.exe] Cập nhật phân hệ Chẩn đoán hình ảnh tích hợp bộ lọc tìm kiếm nhanh ê kíp, cho phép tự nhập mã ngắn gọn và đồng bộ trạng thái Bác sĩ kiêm thực hiện trên lịch trực.
- 🐛: [Diagnose.exe] Đồng bộ xử lý tích chọn ô Thực hiện cho Bác sĩ đọc kiêm thực hiện và tối ưu trải nghiệm chọn ê kíp theo phản hồi kiểm thử #51033.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/978#issuecomment-51033 (hdhiswork/YEUCAU#978)
- 📗: current.lichtruc_diagnose, current.dmekip, current.dmnhanvien
- 📕: Khởi chạy Diagnose.exe, thiết lập ê kíp và kiểm tra danh sách trực hiển thị chuẩn xác cả Được khám và Thực hiện cho Bác sĩ kiêm nhiệm.
![](https://images-worker.tlt02.workers.dev/i/01a17c4a-a685-7217-b255-2499f818515b)

## [v.3.26.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610310-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ReportCLS, XtraRPT] Hoàn thiện quy trình ký số 2 cấp trên phiếu kết quả Cận lâm sàng CĐHA (X-quang, CT Scanner, MRI, Siêu âm, Nội soi, TDCN) với NodeJS CKS Service `1.261030.11754`.
- 🐛: [DH.ReportCLS, XtraRPT] Sửa lỗi không lấy được chữ ký số của Bác sĩ đọc kết quả trên phiếu X-quang (Comment #51193 & Comment #51242); hỗ trợ kích hoạt ký trung gian ở bước 1 và liên kết sự kiện nút `Ký lần 2` trên form xác thực ký số.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/919
- 📗: CSDL `tuan_thanhtam_full_kyso_final`: Kiểm tra bảng `current.dmcts` cấu hình chứng thư số cho BS chỉ định (`00`) và BS thực hiện (`024`), đối chiếu `current.chidinhcls` và `current.pskhamha` của bệnh nhân Lâm Thị Phụng (`2026000010`).
- 📕: Bác sĩ chuyên khoa tại các phòng máy CĐHA thực hiện nhập kết luận, bấm Lưu và In kết quả; hệ thống tự động hoàn thiện đầy đủ cả 2 chữ ký số hợp lệ trên phiếu kết quả Mẫu 08/BV-02.

## [v.3.26.1027.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp nút xem ê kíp kèm Flyout popup DevExpress trên FrmDanhSach và bên trong ô Bác sĩ/Người thực hiện tại FrmSieuAmNoiSoi; đổi nhãn nút Lập ê kíp PT/TT thực hiện
- 🐛: Đồng bộ tái hiện danh sách ê kíp và CCHN từ session hoặc phục hồi từ cơ sở dữ liệu đã lưu
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/978
- 📗: current.chidinhcls, current.dmnhanvien, current.dmekip, current.lichtruc_diagnose, current.pskhamha
- 📕: Nút xem ê kíp sau nút Bắt đầu thực hiện (enable khi có session ê kíp); ButtonEdit tích hợp icon xem ê kíp trong Form kết quả
![](https://images-worker.tlt02.workers.dev/i/01a17c4a-a685-7217-b255-2499f818515b)

## [v.3.26.1027.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610270-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ChuKySo / XtraRPT] Tối ưu hóa điều phối chữ ký số 2 cấp và tự động bổ sung thẻ `ho_ten` vào metadata ký số EMR
- 🐛: [DH.ChuKySo] Sửa lỗi phiếu kết quả X-quang hiển thị sai năm ký (năm 1413) của Bác sĩ chỉ định, thiếu trường họ tên người bệnh và bọc an toàn lỗi kết nối socket rỗng khi gọi dịch vụ ký số
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/919
- 📗: Đối soát thông tin chỉ định và kết quả CLS qua CSDL `yhct_ct_full` (`current.chidinhcls`, `current.pskhamha`, `current.system`, `current.dmbenhnhan`)
- 📕: Bác sĩ trả kết quả X-quang thực hiện Lưu/Xem kết quả, hệ thống tự động gán chính xác mốc thời gian ký chỉ định và bổ sung đầy đủ trường `ho_ten` người bệnh lên EMR Web
![Phiếu kết quả X-Quang có 2 chữ ký số](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-xfrmpdfsign-xquang-2chukyso.png)
![Giao diện FrmXQuang chuẩn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmxquang-normal.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmdiagnose-main-fullflow.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmxquang-maximized.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmmain2-fullflow.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-loi-ketnoi-callapi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-postman-metadata-signingtime.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmxquang-chukyso-bsdieutri.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-web-emr-metadata-hoten-signingtime.png)

## [v.3.26.1022.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Dồn nhật ký cập nhật từ `DH.ReportCLS`: Chuẩn hóa truyền tham số `maba` trên phiếu kết quả X-Quang và các dịch vụ CĐHA ngoại trú.
- 🐛: Khắc phục lỗi ghi nhận nhầm `maba` bằng `makb` trong metadata ký số EMR khi ký số phiếu kết quả CLS ngoại trú tại phân hệ Diagnose.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/919, https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/165
- 📗: Không thay đổi cấu trúc database; dữ liệu `maba` ngoại trú được truyền rỗng đúng chuẩn.
- 📕: Bác sĩ chuyên khoa tại phân hệ Diagnose ký trả kết quả CLS ngoại trú với mẫu in 2 chữ ký số, metadata ghi nhận chính xác `maba` không bị trùng lặp với `makb`.

## [v.3.26.1019.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610191-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp hoàn thiện ký số 2 cấp (Dual Sign) tự động cho toàn bộ biểu mẫu kết quả CĐHA & TDCN (X-quang, CT, MRI, Siêu âm, Nội soi, Điện tim, Điện não...):
  - Tự động nhận diện cấu hình chứng thư số của Bác sĩ chuyên khoa trả kết quả (current.dmcts) để kích hoạt giao diện ký số khi Lưu / In kết quả.
  - Kế thừa mốc thời gian ký chỉ định gốc của Bác sĩ chỉ định qua API QT9 (/get-metadata) để ký lượt 1 với marker <<SIGN:1:manv_chidinh>>.
  - Bác sĩ chuyên khoa thực hiện ký số lượt 2 với marker <<SIGN:2:manv_thuchien>> (hoặc marker <<SIGN>> mặc định).
  - Tự động fallback in thường an toàn nếu Bác sĩ chuyên khoa chưa cấu hình CKS, không gây lỗi popup chặn thao tác.
  - Sinh mã định danh maphieu chống đè dữ liệu theo chuẩn: ${mabn}${makb}_KQ_${macls}${ngaykcb}.
- 🐛: Khắc phục triệt để lỗi sai lệch mốc thời gian ký của Bác sĩ chỉ định và loại bỏ thao tác chọn menu ký số thủ công tại phân hệ Chẩn đoán hình ảnh (Diagnose).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/919
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/165
- 📗: Không thay đổi cấu trúc bảng CSDL HIS, kết nối API qua endpoint NodeJS EMR Gateway /get-metadata.
- 📕: Áp dụng trực tiếp tại phân hệ Diagnose.exe trên toàn hệ thống DH-HIS.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmdiagnose-main-fullflow.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmxquang-normal.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmxquang-maximized.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-xfrmpdfsign-xquang-2chukyso.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-919/debug-image-diagnose-frmmain2-fullflow.png)

## [v.3.26.1019.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật module EXE đầu ra Diagnose đồng bộ toàn diện với bản tin HL7 OMI^O23 của PACS ECO thông qua `Utilities.Executable` và `DH.PublicCLS`.
- 🐛: Khắc phục triệt để lỗi bản tin HL7 gửi PACS từ Diagnose chưa khớp với Prescription theo phản hồi kiểm thử Comment #49482 trên Issue DUAN#38: OBR-47.1 phân định chuẩn BHYT (1) vs Thu phí (0), OBR-5 hiển thị đúng Cấp cứu (Y) vs Thường (N), OBR-19 hiển thị chuẩn makb.madv.maphong thay vì fallback về OrderNumber.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-49482 (hdhiswork/DUAN#38)

## [v.3.26.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610160-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose] Đồng bộ phân hệ Chẩn đoán hình ảnh (Diagnose) với chuẩn kết nối PACS ECO của Prescription, Register, Treatment: chống gửi trùng dữ liệu khi CLS đã được gửi tự động, hiển thị xác nhận khi gửi lại.
- 🐛: [Diagnose] Đồng bộ bản tin HL7 OMI^O23 gửi PACS từ Diagnose thông qua PacsDispatcherHelper: chuẩn hóa OBR-47.1 phân định dịch vụ BHYT/thu phí, bổ sung PV1-19 (AdmissionCode = makb), OBR-19 (ParaClinReqCode = makb.madv.maphong), OBR-5 (cấp cứu Y/N) và loại bỏ tiền tố (1) ở tên dịch vụ OBR-4.2.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-49291 (hdhiswork/DUAN#38)
- 📗: current.chidinhcls (idpacs, pacs2, madv, maphong, bhyt), current.khambenh (makb).
- 📕: Thực hiện theo mô tả [Đồng bộ chỉ định PACS ECO phân hệ Diagnose](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-tu-dong-gui-chi-dinh-pacs-onsaveorder-da-phan-he.md)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Diagnose khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ tiêu đề DH.HIS Diagnose trên tab Form Home và thanh trạng thái chứa logoDH
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-diagnose-frmmain-home.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & dh-javascript-sources] Bổ sung cơ chế cô lập mã dịch vụ CLS (OBR-4 / maDichVu) trong câu truy vấn findChiDinhSql và chuẩn hóa xử lý Idempotent khi tiếp nhận kết quả hoặc hủy kết quả từ đối tác PACS (ECO HL7 v2.7 / Vietrad JSON) tại pacsQueries.js và pacsService.js; đảm bảo cập nhật đúng dòng dịch vụ chỉ định theo bộ 4 khóa nghiệp vụ (mabn, makb, macls, ngaykcb), cô lập tuyệt đối không để xảy ra hiện tượng nhảy sang dòng CLS khác cùng phiếu chỉ định.
- 🐛: [Diagnose & dh-javascript-sources] Khắc phục triệt để lỗi ghi đè kết quả và hủy nhầm dịch vụ khi bệnh nhân có nhiều chỉ định cùng thời điểm theo phản hồi kiểm thử Comment #46468 trên Issue DUAN#38: (1) Trước đây trong findChiDinhSql, điều kiện maDichVu ($4) nằm trong khối OR khiến câu lệnh bỏ qua mã dịch vụ khi đã khớp orderNumber hoặc idchidinh; kết hợp với mệnh đề ORDER BY ưu tiên dath=0 dẫn đến khi gửi lại kết quả lần 2 cho CH3070, hệ thống tự động gán kết quả vào dòng XQ188; tương tự khi gửi hủy lần 2 cho CH3070, hệ thống hủy luôn dòng XQ188; (2) Trước đây updateChiDinhIdPacsSql cập nhật idpacs theo idchidinh chung dẫn đến mọi dịch vụ cùng phiếu đều bị gán chung 1 mã idpacs; (3) Bổ sung phân nhánh Idempotent an toàn: khi nhận lại kết quả cho dịch vụ đã dath=1 thì cập nhật lại pskhamha/chidinhcls mà không gọi insertdiagnose (tránh báo lỗi và không trừ kho phim lần 2); khi hủy lại dịch vụ đã dath=0 thì trả về thành công an toàn mà không hoàn kho phim lần 2.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46468 (hdhiswork/DUAN#38)
- 📗: current.chidinhcls (cô lập tìm kiếm theo macls/macls_byt, cập nhật idpacs và dath chính xác theo bộ 4 khóa mabn, makb, macls, ngaykcb), current.pskhamha (cập nhật kết quả idempotent, tránh nhân đôi bản ghi).
- 📕: Phân hệ CĐHA (Diagnose) & PACS Webhook: Đảm bảo khi gửi kết quả hay gửi hủy nhiều lần bằng Postman hoặc từ hệ thống PACS cho một dịch vụ cụ thể (như CH3070), hệ thống chỉ tác động duy nhất lên dịch vụ đó, các dịch vụ khác cùng phiếu chỉ định (như XQ188) được bảo toàn 100% nguyên trạng thái trên lưới FrmDanhSach.
- Thực hiện theo mô tả [CÔ LẬP MÃ DỊCH VỤ VÀ XỬ LÝ IDEMPOTENT KHI TIẾP NHẬN/HỦY KẾT QUẢ PACS TRÊN CÙNG PHIẾU CHỈ ĐỊNH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-co-lap-ma-dich-vu-va-idempotent-ket-qua-pacs.md)
![](https://i.vgy.me/WJjH5M.png)
![](https://i.vgy.me/DRwFAG.png)

## [v.3.26.1006.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610062-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS Diagnose.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS Diagnose.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.1006.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610061-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & Utilities.Executable, OTH.Entity] Đồng bộ cập nhật các thư viện OTH.Entity.dll và Utilities.Executable.dll vào module EXE đầu ra Diagnose; khôi phục thuộc tính TextBtnBoTV và TextTrangThaiDangThucHien bảo toàn tương thích nhị phân; bổ sung cơ chế bảo vệ an toàn cách ly hàm nạp cấu hình Tivi và bẫy lỗi cấu trúc DataTable trên form FrmDanhSach
- 🐛: [Diagnose & Utilities.Executable, OTH.Entity] Khắc phục triệt để chuỗi 3 lỗi phát sinh tại phân hệ Chẩn đoán hình ảnh (Diagnose) theo phản hồi kiểm thử Comment #46411 trên Issue DUAN#38: (1) Lỗi MissingMethodException: get_TextBtnBoTV() khi click menu Chẩn đoán, (2) Lỗi Cannot find column [mabn] khi bấm nút Làm mới, (3) Lỗi Cannot find column [tinhtrang] khi thao tác lọc và tính số ca cấp cứu
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46411 (hdhiswork/DUAN#38)
- 📗: Không thay đổi cơ sở dữ liệu (sử dụng cấu hình coderun mã monitor_cls_tv_option hiện hữu)
- 📕: Phân hệ Khám bệnh & Chẩn đoán hình ảnh (Diagnose): Khởi động và nạp form FrmDanhSach trơn tru, danh sách bệnh nhân và cấu hình phòng hiển thị bình thường; bác sĩ/KTV tiếp tục thực hiện xem kết quả PACS và mở PACS Web Viewer không bị gián đoạn
- Thực hiện theo mô tả [Khắc phục lỗi khởi tạo danh sách bệnh nhân Diagnose và khôi phục tương thích nhị phân EMonitorClsOption](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-khac-phuc-loi-khoi-tao-danh-sach-diagnose-va-khoi-phuc-entity-monitor-tv.md)

![](https://i.vgy.me/C1MDKW.png)

![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-38/debug-image-diagnose-frmdanhsach-hien-thi-thanh-cong.png)

## [v.3.26.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610060-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & Utilities.Executable, OTH.Entity] Đồng bộ cập nhật các thư viện OTH.Entity.dll và Utilities.Executable.dll vào module EXE đầu ra Diagnose; khôi phục thuộc tính TextBtnBoTV và TextTrangThaiDangThucHien bảo toàn tương thích nhị phân; bổ sung cơ chế bảo vệ an toàn cách ly hàm nạp cấu hình Tivi và bẫy lỗi cấu trúc DataTable trên form FrmDanhSach
- 🐛: [Diagnose & Utilities.Executable, OTH.Entity] Khắc phục triệt để chuỗi 3 lỗi phát sinh tại phân hệ Chẩn đoán hình ảnh (Diagnose) theo phản hồi kiểm thử Comment #46411 trên Issue DUAN#38: (1) Lỗi MissingMethodException: get_TextBtnBoTV() khi click menu Chẩn đoán, (2) Lỗi Cannot find column [mabn] khi bấm nút Làm mới, (3) Lỗi Cannot find column [tinhtrang] khi thao tác lọc và tính số ca cấp cứu
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-46411 (hdhiswork/DUAN#38)
- 📗: Không thay đổi cơ sở dữ liệu (sử dụng cấu hình coderun mã monitor_cls_tv_option hiện hữu)
- 📕: Phân hệ Khám bệnh & Chẩn đoán hình ảnh (Diagnose): Khởi động và nạp form FrmDanhSach trơn tru, danh sách bệnh nhân và cấu hình phòng hiển thị bình thường; bác sĩ/KTV tiếp tục thực hiện xem kết quả PACS và mở PACS Web Viewer không bị gián đoạn
- Thực hiện theo mô tả [Khắc phục lỗi khởi tạo danh sách bệnh nhân Diagnose và khôi phục tương thích nhị phân EMonitorClsOption](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-khac-phuc-loi-khoi-tao-danh-sach-diagnose-va-khoi-phuc-entity-monitor-tv.md)

![](https://i.vgy.me/C1MDKW.png)

![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-38/debug-image-diagnose-frmdanhsach-hien-thi-thanh-cong.png)

## [v.3.26.1005.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32610050-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & DH.ReportCLS, DH.XML4750] Đồng bộ cập nhật các thư viện phụ thuộc DH.ReportCLS.dll và DH.XML4750.dll vào module EXE đầu ra Diagnose; nâng cấp cơ chế xem trước kết quả CLS CĐHA: tự động nhận diện kết quả PACS để ưu tiên kích hoạt trình duyệt web xem ảnh DICOM chất lượng cao (PacsIntegrationService) và hiển thị phiếu in kết quả, bọc khối gọi file ký số EMR trong try...catch an toàn.
- 🐛: [Diagnose & DH.ReportCLS, DH.XML4750] Khắc phục triệt để lỗi sập màn hình khi bấm nút "Kết quả" trên giao diện DHG.Hospital Diagnose (System.Exception: Error converting value "File does not exist" to type ApiResponse) theo phản hồi kiểm thử Comment #44685 và Comment #44728 trên Issue DUAN#38: trước đây khi tiếp nhận kết quả từ PACS (qua HL7 hoặc JSON), hệ thống lưu link viewer vào trường filepath của bảng current.pskhamha kèm cờ api = 1, khiến module Diagnose hiểu nhầm là file PDF ký số EMR và gọi sang EMR bị báo lỗi "File does not exist". Đã chuẩn hóa dữ liệu PACS (tenmay = 'PACS', api = NULL, filepath = NULL) và hoàn thiện cơ chế fallback an toàn trên Client C#.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-44728 (hdhiswork/DUAN#38)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38#issuecomment-44685 (hdhiswork/DUAN#38)
- 📗: current.pskhamha (chuẩn hóa tenmay = 'PACS', api = NULL, filepath = NULL đối với các ca kết quả PACS), current.chidinhcls (idpacs = AccessionNo).
- 📕: Phân hệ Khám bệnh & Chẩn đoán hình ảnh: Bác sĩ chọn bệnh nhân có kết quả từ PACS và bấm nút "Kết quả" hiển thị trơn tru phiếu in kết quả và tự động kích hoạt trình duyệt xem ảnh PACS Web Viewer bình thường, không bị sập màn hình.
- Thực hiện theo mô tả [KHẮC PHỤC LỖI XEM KẾT QUẢ CĐHA VÀ MỞ PACS WEB VIEWER TRÊN HIS (BÓC TÁCH LUỒNG EMR FILE KÝ SỐ VÀ PACS URL)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-khac-phuc-loi-xem-ket-qua-cdha-va-pacs-viewer-tren-his.md)
![](https://i.vgy.me/j2PYsz.png)
![](https://i.vgy.me/pyW6aw.png)
![](https://i.vgy.me/C1MDKW.png)

## [v.3.26.0930.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609301-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & Utilities.Executable] Khôi phục cấu trúc giao diện chuẩn ban đầu cho form trả kết quả CT Scanner (FrmChupCT.Designer.cs) đồng nhất với FrmXQuang và FrmChupMRI

- 🐛: [Diagnose & Utilities.Executable] Khắc phục triệt để lỗi mất nút [Lưu] (F2) do bị nút [Tham khảo kết quả XN] đè lên, nhãn 'tuổi' đè vào ô nhập tuổi, và xô lệch các dòng thông tin bệnh nhân do trước đó bị ép đổi AutoScaleDimensions và co form

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938

- 📗: current.pscls_lcd

- 📕: [Diagnose & Utilities.Executable] Revert toàn bộ file FrmChupCT.Designer.cs về thông số chuẩn AutoScaleDimensions = (8F, 16F) và ClientSize = (1344, 688); đưa vị trí nút btnKetQuaXN về X = 170 và cbButton về X = 457 cách nhau 139px an toàn; nhãn lbdvtuoi về X = 239 ngay sau ô số tuổi; bảo lưu hoàn toàn cơ chế gọi clearDanhSachChoLCD() xóa màn hình Monitor Tivi khi lưu kết quả

- Thực hiện theo mô tả [Cập nhật hiển thị danh sách bệnh nhân phòng xét nghiệm và CĐHA trên monitor tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)

## [v.3.26.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609300-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & DH.DALCLS & Utilities.Executable] Chuẩn hóa toàn diện cơ chế tự động xóa bệnh nhân khỏi màn hình Tivi Monitor CLS trên toàn bộ 15 form trả kết quả CĐHA và danh sách FrmDanhSach
- 🐛: [Diagnose & DH.DALCLS & Utilities.Executable] Khắc phục triệt để lỗi trả kết quả CĐHA thành công nhưng dòng bệnh nhân vẫn tồn tại trên Tivi do thứ tự gọi hàm giải phóng form và thiếu đồng bộ cơ chế xóa trên các form kết quả CĐHA khác nhau (CT, MRI, X-Quang, Siêu âm, Điện tim, Hô hấp...)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: [DH.DALCLS] Tự động cập nhật `hoantat_cls = hoantat_cls + soLuongVuaLuu` và xóa dòng trên `current.pscls_lcd` khi hoàn tất toàn bộ CLS theo phòng, không phụ thuộc và không truy vấn bảng `current.chidinhcls`
- 📕: [Utilities.Executable] Điều phối gọi `clearDanhSachChoLCD()` ngay sau khi lưu kết quả trước khi xem/đóng form trên toàn bộ các form trả kết quả CĐHA (FrmChupCT, FrmChupMRI, FrmXQuang, FrmXQuangNhuAnh, FrmSieuAmNoiSoi, FrmSieuAmTim, FrmSieuAmTim2, FrmSieuAmTim10, FrmSieuAmTim11, FrmDanHoiGan, FrmCNHoHap, FrmCNHoHap2, FrmDTDN, FrmNoiSoiTMH, FrmThamDoChucNang_MS_CD01); bổ sung chốt chặn quét dọn Tivi kép khi trở về FrmDanhSach
- Thực hiện theo mô tả [Cập nhật hiển thị danh sách bệnh nhân phòng xét nghiệm và CĐHA trên monitor tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)

## [v.3.26.0928.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609283-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609283-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609283-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung nút [Bỏ TV] trên danh sách bệnh nhân Xét nghiệm và Chẩn đoán hình ảnh; hỗ trợ nạp nhãn nút động từ cấu hình Monitor CLS (coderun monitor_cls_tv_option)
- 🐛: Sửa lỗi nút [Bỏ TV] bị ẩn do điều kiện cứng theo mã bệnh viện; sửa lỗi không chuyển trạng thái "Đang thực hiện" trên Monitor Tivi khi lấy mẫu/chẩn đoán; sửa lỗi trả kết quả 1 dịch vụ đã tự xóa bệnh nhân khỏi Tivi; sửa lỗi vỡ form trả kết quả CT Scanner (FrmChupCT) do lệch DPI
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd (trangthai, tong_cls, hoantat_cls), current.chidinhcls (dath), current.cauhinh_phong_cls
- 📕: 1. Tại FrmDanhSach (Lab & Diagnose): Luôn hiển thị nút [Bỏ TV] và nạp nhãn động từ cấu hình coderun; khi lấy mẫu đủ tất cả dịch vụ hoặc bấm Chẩn đoán/Gửi PACS tự động kích hoạt trạng thái "Đang thực hiện".
  2. Tại FrmXetNghiem, FrmChupCT, FrmXQuang, FrmSieuAmNoiSoi, FrmSieuAmTim*: Bổ sung kiểm tra đa dịch vụ CheckAndClearDanhSachKhiTraKQ khi lưu kết quả; chỉ xóa khỏi màn hình Tivi khi tất cả dịch vụ của bệnh nhân thuộc phòng đã có kết quả.
  3. Khôi phục AutoScaleDimensions chuẩn 6F, 13F cho FrmChupCT.Designer.cs, căn chỉnh lại toolbar và nút [Lưu].
  - Thực hiện theo mô tả [Cập nhật hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)
  ![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0928.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609282-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable & DH.BLLCLS, DH.DALCLS, HosPre.DataAccess] Bổ sung nút Bỏ TV trên giao diện Xét nghiệm và mở rộng hiển thị trên Chẩn đoán hình ảnh theo cauhinh_phong_cls; cập nhật trạng thái Đang thực hiện khi lấy mẫu đủ hoặc mở chẩn đoán/gửi PACS; kiểm tra hoàn tất toàn bộ dịch vụ của phòng trước khi xóa dòng trên Tivi
- 🐛: Khắc phục tình trạng mất dòng bệnh nhân trên Tivi khi mới trả 1 kết quả dù còn nhiều chỉ định tại phòng; bổ sung công cụ hủy Tivi khi bệnh nhân bỏ về
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd, current.chidinhcls
- 📕: Giao diện FrmDanhSach (XN & CĐHA), FrmXetNghiem, FrmSieuAmNoiSoi, FrmSieuAmTim, FrmSieuAmTim2, FrmSieuAmTim10, FrmSieuAmTim11; nạp text nút Bỏ TV động từ EMonitorClsOption (current.coderun code monitor_cls_tv_option)
- Thực hiện theo mô tả [Cập nhật việc hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)

![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0928.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609281-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable & DH.BLLCLS, DH.DALCLS, HosPre.DataAccess] Bổ sung nút Bỏ TV trên giao diện Xét nghiệm và mở rộng hiển thị trên Chẩn đoán hình ảnh theo cauhinh_phong_cls; cập nhật trạng thái Đang thực hiện khi lấy mẫu đủ hoặc mở chẩn đoán/gửi PACS; kiểm tra hoàn tất toàn bộ dịch vụ của phòng trước khi xóa dòng trên Tivi
- 🐛: Khắc phục tình trạng mất dòng bệnh nhân trên Tivi khi mới trả 1 kết quả dù còn nhiều chỉ định tại phòng; bổ sung công cụ hủy Tivi khi bệnh nhân bỏ về
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd, current.chidinhcls
- 📕: Giao diện FrmDanhSach (XN & CĐHA), FrmXetNghiem, FrmSieuAmNoiSoi, FrmSieuAmTim, FrmSieuAmTim2, FrmSieuAmTim10, FrmSieuAmTim11; nạp text nút Bỏ TV động từ EMonitorClsOption (current.coderun code monitor_cls_tv_option)
- Thực hiện theo mô tả [Cập nhật việc hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)

![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0928.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609280-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose] Đồng bộ và build lại phân hệ Diagnose (Diagnose.exe) nhận định chuẩn thứ tự số nguyên cố định của LoaiPhieuKySoEnum từ OTH.Entity bản mới, khắc phục triệt để lỗi ký số EMR kết quả chẩn đoán hình ảnh bị lệch mã loại phiếu (fileDocTypeCode).
- 🐛: [Diagnose] Sửa lỗi phiếu kết quả CĐHA (Điện tim, Siêu âm, X-Quang, Loãng xương...) khi ký số EMR bị gán nhầm mã phiếu tài liệu cấu hình (Điện tim bị nhầm thành Loãng xương do lệch enum index). Sau khi cập nhật, phiếu Điện tim map chính xác mã cấu hình EMR_DIENTIM = EMR40005.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/160
- 📗: CSDL emr_omon (TTYT KV Ô Môn) - bảng badt_dhs.signs, các key cấu hình EMR CĐHA trong file .env (EMR_DIENTIM, EMR_SIEUAM, EMR_XQUANG...).
- 📕: Vào Cận lâm sàng -> Chọn bệnh nhân (MaBN: 2024041617, MaBA: 2025010898) -> Trả kết quả Điện tim -> Bấm [BADT - Ký số EMR]: hệ thống ký số thành công và lưu vết vào badt_dhs.signs với đúng mã phiếu filedoctypecode = 'EMR40005'.
- Thực hiện theo mô tả [ĐỊNH CHUẨN THỨ TỰ LOAIPHIEUKYSOENUM KHẮC PHỤC SAI MÃ KÝ SỐ EMR](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/EMR/Mo-ta-Dinh-chuan-thu-tu-LoaiPhieuKySoEnum-khac-phuc-sai-ma-ky-so.md)
![](https://i.vgy.me/6hLrqv.png)

## [v.3.26.0924.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609240-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable] Chuẩn hóa kích thước Form 1344x688 và tối ưu tỷ lệ co giãn cho màn hình lớn khi trả kết quả CLS Chụp CT (FrmChupCT).
- 🐛: [Utilities.Executable] Sửa lỗi bể form giao diện FrmChupCT: co cụm kích thước (1231x641), ẩn combobox Bệnh lý và điều khiển Mã máy, nút thanh đáy bị đè lấn 77px, lệch nhãn thông tin bệnh nhân.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1007
- 📗: Không thay đổi cấu trúc CSDL; liên kết dữ liệu kết quả qua bảng current.pskhamha và danh mục máy current.dmthietbi_yte.
- 📕: Vào Cận lâm sàng -> Chụp CT: form mở chuẩn kích thước 1344x688, hiển thị đầy đủ Bệnh lý và Mã máy, cụm nút bấm thanh đáy thông thoáng không bị đè lấn.
- Thực hiện theo mô tả [SỬA LỖI BỂ FORM GIAO DIỆN TRẢ KẾT QUẢ CLS CHỤP CT (DIAGNOSE - FRMCHUPCT)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-fix-loi-giao-dien-chup-ct-1007.md)

![](https://pacuujokpkfteaofgkkd.supabase.co/storage/v1/object/public/vuongdh-his-project/issues/issue-1007/debug-image-diagnose-frmchupct-maximized.png)
![](https://pacuujokpkfteaofgkkd.supabase.co/storage/v1/object/public/vuongdh-his-project/issues/issue-1007/debug-image-diagnose-frmchupct-normal.png)

## [v.3.26.0922.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Tích hợp `DH.ReportCLS v3.26.0921.0` — sửa lỗi phiếu kết quả MRI không hiển thị chữ ký scan bác sĩ (`loaiphieu == 6` → `loaiphieu == 7` trong `ClsHinhAnh.printXtraPhieuKetQua`)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1016
- 📗: DB: `duc_so10_kyscan` — bảng `current.chidinhcls`, `current.benhan_khoadieutri`, cột `ha.chukymri`
- 📕: Form `XtraPhieuCongHuongTu_MRI_design` — in phiếu kết quả MRI loại 7, hiển thị chữ ký scan bác sĩ chẩn đoán

## [v.3.26.0911.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp cấu hình BuildZip|AnyCPU (xuất bin\BuildZip) + Pre/PostBuildEvent gọi visualstudio-external-tool.js; nhận Resources/DH.ModuleClient.exe bản mới tự động qua syncModuleClientExe khi build DH.ModuleClientV2
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📕: Phân hệ luôn embed đúng bản DH.ModuleClient.exe mới nhất, thống nhất nguồn tải cập nhật remote/local
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt11.workers.dev/i/01a08e79-8ad8-7ce3-944c-604c313576cc)
![](https://images-worker.tlt10.workers.dev/i/01a08e79-d157-7b05-94ff-19611903d50b)
![](https://images-worker.tlt02.workers.dev/i/01a08f3b-912b-7723-8dc2-6350fb2e951c)

> ⚠️ **Lộ trình triển khai an toàn:** bản client cũ không biết CSDL remote (chỉ đọc `{DB}_app` local). Phải publish bản mới bằng **cách cũ** cho mọi trạm xong, rồi mới tạo/bật remote (`EOptionAdmin.Enabled = true`), sau đó mới publish tiếp lên remote. Không bật remote khi còn trạm cũ.

## [v.3.26.0904.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609043-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609043-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609043-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & Statistics] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmDiagnose_Load` và tự động nạp `background_dh` qua `Utilities.Forms.FrmHome`, tự động đổi tiêu đề thành `DH.HIS Diagnose`, nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (expMain.Groups["Help"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt49.workers.dev/i/01a06c64-dac1-7f68-9176-ce5e0d13b1c3)
![](https://images-worker.tlt16.workers.dev/i/01a06c6e-d40b-7700-8ef1-7a96cf42bfae)

## [v.3.26.0904.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609042-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Statistics, Diagnose, Laboratory, Reports] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmDiagnose_Load` (Diagnose.exe -> DH.HIS Diagnose), `FrmLaboratory_Load` (DH.Laboratory.exe -> DH.HIS Laboratory), và `FrmReports_Load` (Reports.exe -> DH.HIS Reports), tự động đổi tiêu đề phân hệ, nạp ảnh nền `background_dh.png`, cập nhật bản quyền DH và ẩn menu/group trợ giúp khi `DHHIS_BANQUYEN=1`.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt22.workers.dev/i/01a06c38-61c3-7158-949d-2a79c7820a33)
![](https://images-worker.tlt48.workers.dev/i/01a06c56-7c24-7eaa-852d-0a993b4f9c7c)
![](https://images-worker.tlt21.workers.dev/i/01a06c56-4f43-7c4a-b6d7-2a36d7c4ae6e)

## [v.3.26.0904.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & DH.ReportCLS] Bổ sung parameter dhsemr_admissionaode (và alias dhsemr_admissioncode) luôn luôn nhận giá trị mã khám bệnh thực tế (makb) vào báo cáo DevExpress XtraReport phiếu in kết quả CĐHA (printXtraPhieuKetQua và printXQUANG).
- 🐛: [Diagnose & DH.ReportCLS] Khắc phục lỗi phiếu kết quả CĐHA cho bệnh nhân nội trú/BANT bị ghi đè parameter makb thành maba, dẫn đến mã QR Code tra cứu hồ sơ kết quả EMR (https://patient.bvdkomon.dhsc.vn/?AdmissionCode={0}) nhận nhầm maba thay vì makb. Giữ nguyên logic cũ của parameter makb để đảm bảo 100% tương thích ngược.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/155
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/22
- 📕: [Diagnose & DH.ReportCLS] Phục vụ cấu hình in mã QR Code tra cứu kết quả hồ sơ EMR trực tuyến trên mẫu phiếu in Chẩn đoán hình ảnh (X-Quang, Siêu âm, Nội soi, CT...) tại TTYT KV Ô Môn.
- Thực hiện theo mô tả [BỔ SUNG PARAMETER DHSEMR_ADMISSIONAODE TRUYỀN MAKB VÀO PHIẾU KẾT QUẢ CĐHA](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thong-mo-ta-bo-sung-para-dhsemr_admissionaode-in-phieu-ket-qua-cls.md)

## [v.3.26.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609040-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & DH.ReportCLS] Bổ sung parameter dhsemr_admissionaode (và alias dhsemr_admissioncode) luôn luôn nhận giá trị mã khám bệnh thực tế (makb) vào báo cáo DevExpress XtraReport phiếu in kết quả CĐHA (printXtraPhieuKetQua và printXQUANG).
- 🐛: [Diagnose & DH.ReportCLS] Khắc phục lỗi phiếu kết quả CĐHA cho bệnh nhân nội trú/BANT bị ghi đè parameter makb thành maba, dẫn đến mã QR Code tra cứu hồ sơ kết quả EMR (https://patient.bvdkomon.dhsc.vn/?AdmissionCode={0}) nhận nhầm maba thay vì makb. Giữ nguyên logic cũ của parameter makb để đảm bảo 100% tương thích ngược.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/155
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/22
- 📕: [Diagnose & DH.ReportCLS] Phục vụ cấu hình in mã QR Code tra cứu kết quả hồ sơ EMR trực tuyến trên mẫu phiếu in Chẩn đoán hình ảnh (X-Quang, Siêu âm, Nội soi, CT...) tại TTYT KV Ô Môn.
- Thực hiện theo mô tả [BỔ SUNG PARAMETER DHSEMR_ADMISSIONAODE TRUYỀN MAKB VÀO PHIẾU KẾT QUẢ CĐHA](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thong-mo-ta-bo-sung-para-dhsemr_admissionaode-in-phieu-ket-qua-cls.md)

## [v.3.26.0903.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609034-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609034-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609034-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thực hiện theo mô tả [THAM_SO_HE_THONG
  /Hau-mota-them-thamso-cauhinh_phong_cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Hau-mota-them-thamso-cauhinh_phong_cls.md)
- ✨: Mở chức năng hiển thị hàng chờ Tivi Cận lâm sàng (optCLS) trên FrmMainV2 và FrmShow_OMon_CDHA, tự động khởi động FrmMainV2 khi bật tham số cauhinh_phong_cls = 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/903
  https://i.dh-his.com/hdhiswork/YEUCAU/issues/886
- 📗: Đọc dữ liệu hàng chờ gọi bệnh nhân từ current.pscls_lcd, nạp danh sách phòng từ current.cauhinhmay và current.dmphong_cls.
- 📕: Chạy Monitor.exe trên PC kết nối Tivi phòng CLS (Extend screen), chọn Cận lâm sàng -> Chọn phòng CLS -> Bấm [Hiển thị] để chiếu danh sách gọi bệnh nhân và video truyền thông.
  ![](https://images-worker.tlt36.workers.dev/i/01a06633-b4e8-7682-91b3-1965c27c14fa)
  ![](https://images-worker.tlt26.workers.dev/i/01a06630-e46b-788d-95bf-daa43345ddc0)
  ![](https://images-worker.tlt34.workers.dev/i/01a06638-20a8-7a50-a75c-cf82caa80003)
  ![](https://images-worker.tlt43.workers.dev/i/01a0663e-51a3-7023-a271-d9540ce0e432)
  ![](https://images-worker.tlt41.workers.dev/i/01a0663d-9378-7656-ae22-bcaa5f265be7)
  ![](https://images-worker.tlt44.workers.dev/i/01a06641-5b79-7e58-94ce-8fb5a6055414)

## [v.3.26.0903.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609033-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609033-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609033-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi không load được mã máy đã cấu hình khi thực hiện trả kết quả.
![](https://lh3.googleusercontent.com/pw/AP1GczNzVn5z3uNVNcTWqCUH1oCJ6oqalXEzMpXEY8oY8YjSaSh5qo3Pha97WLO3YefO0ZqNz0PQ-wrfGC-bnDSlBUH-8McW7dekobtZ_18yUsrclTI6p9Gnw9m5dH_9piHdw1WTDKnTVOhu_pokWZ_zxcrj=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/934#issuecomment-34068 (hdhiswork/LOI#934)

## [v.3.26.0903.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609032-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & Utilities.Executable, DH.PublicCLS] Tích hợp gửi chỉ định CĐHA sang ECO PACS (HL7 v2.7 OMI^O23): Chuẩn hóa luồng lấy bác sĩ chỉ định từ current.chidinhcls.manv, xử lý ca chỉ định tự do / bệnh nhân tự đến (manv = TD), tự động ánh xạ 9 chủng loại máy OBR-24 (CT, MR, DX, US, ES, ED, ECG, EEG, OT) đồng bộ toàn diện theo chuẩn chung của các hệ thống PACS (Vĩnh Phát, Savina HL7, Tam Phúc, HL7 FHIR), cập nhật tên bác sĩ chỉ định sang ORC-12.2 ({MaBS}^{TenBS}) theo đặc tả API HL7 ver 1.9 (03/09/2026).
- 🐛: [Diagnose & Utilities.Executable, DH.PublicCLS] Khắc phục triệt để lỗi thiếu tên bác sĩ chỉ định (chuyển sang ORC-12.2) và sai lệch mã loại máy OBR-24 khi gửi PACS; loại bỏ câu query sai vào benhan_khoadieutri/khambenh khi manv rỗng.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
  https://i.dh-his.com/hdhiswork/DUAN/issues/38
- 📗: [DH.PublicCLS & Utilities.Executable] Đọc current.chidinhcls.manv, tra cứu current.dmnhanvien, tham số hệ thống tuden và ghi log lưu vết bản tin HL7 vào current.pacs_message_log.
- 📕: [Diagnose] Trên giao diện Chẩn đoán (FrmDanhSach), nhấn nút "Gửi PACS" hoặc "Hủy PACS" để đồng bộ chỉ định sang hệ thống ECO PACS với đầy đủ thông tin bác sĩ chỉ định (ORC-12.2) và loại máy chuẩn hóa.
  ![](https://images-worker.tlt38.workers.dev/i/01a0654b-3dbc-7d58-a4dc-148615fe711a)

## [v.3.26.0903.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609031-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Diagnose & Utilities.Executable, DH.PublicCLS] Tích hợp gửi chỉ định CĐHA sang ECO PACS (HL7 v2.7 OMI^O23): Chuẩn hóa luồng lấy bác sĩ chỉ định từ current.chidinhcls.manv, xử lý ca chỉ định tự do / bệnh nhân tự đến (manv = TD), tự động ánh xạ 9 chủng loại máy OBR-24 (CT, MR, DX, US, ES, ED, ECG, EEG, OT) đồng bộ toàn diện theo chuẩn chung của các hệ thống PACS (Vĩnh Phát, Savina HL7, Tam Phúc, HL7 FHIR).
- 🐛: [Diagnose & Utilities.Executable, DH.PublicCLS] Khắc phục triệt để lỗi thiếu ORC-12.3 (Tên bác sĩ chỉ định) và sai lệch mã loại máy OBR-24 khi gửi PACS; loại bỏ câu query sai vào benhan_khoadieutri/khambenh khi manv rỗng.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
  https://i.dh-his.com/hdhiswork/DUAN/issues/38
- 📗: [DH.PublicCLS & Utilities.Executable] Đọc current.chidinhcls.manv, tra cứu current.dmnhanvien, tham số hệ thống tuden và ghi log lưu vết bản tin HL7 vào current.pacs_message_log.
- 📕: [Diagnose] Trên giao diện Chẩn đoán (FrmDanhSach), nhấn nút "Gửi PACS" hoặc "Hủy PACS" để đồng bộ chỉ định sang hệ thống ECO PACS với đầy đủ thông tin bác sĩ chỉ định và loại máy chuẩn hóa.
  ![](https://images-worker.tlt29.workers.dev/i/01a06521-0f49-766d-a0d2-512ddf2abcfb)
  ![](https://images-worker.tlt06.workers.dev/i/01a0651f-b86b-798b-bcd7-1afb8645bea0)

## [v.3.26.0903.0]()
- ✨: [Diagnose & Utilities.Executable, DH.PublicCLS] Tích hợp gửi chỉ định CĐHA sang ECO PACS (HL7 v2.7 OMI^O23): Chuẩn hóa luồng lấy bác sĩ chỉ định từ current.chidinhcls.manv, xử lý ca chỉ định tự do / bệnh nhân tự đến (manv = TD), tự động ánh xạ 9 chủng loại máy OBR-24 (CT, MR, DX, US, ES, ED, ECG, EEG, OT) đồng bộ toàn diện theo chuẩn chung của các hệ thống PACS (Vĩnh Phát, Savina HL7, Tam Phúc, HL7 FHIR).
- 🐛: [Diagnose & Utilities.Executable, DH.PublicCLS] Khắc phục triệt để lỗi thiếu ORC-12.3 (Tên bác sĩ chỉ định) và sai lệch mã loại máy OBR-24 khi gửi PACS; loại bỏ câu query sai vào benhan_khoadieutri/khambenh khi manv rỗng.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
  https://i.dh-his.com/hdhiswork/DUAN/issues/38
- 📗: [DH.PublicCLS & Utilities.Executable] Đọc current.chidinhcls.manv, tra cứu current.dmnhanvien, tham số hệ thống tuden và ghi log lưu vết bản tin HL7 vào current.pacs_message_log.
- 📕: [Diagnose] Trên giao diện Chẩn đoán (FrmDanhSach), nhấn nút "Gửi PACS" hoặc "Hủy PACS" để đồng bộ chỉ định sang hệ thống ECO PACS với đầy đủ thông tin bác sĩ chỉ định và loại máy chuẩn hóa.
  ![](https://images-worker.tlt29.workers.dev/i/01a06521-0f49-766d-a0d2-512ddf2abcfb)
  ![](https://images-worker.tlt06.workers.dev/i/01a0651f-b86b-798b-bcd7-1afb8645bea0)

## [v.3.26.0902.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32609020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thực hiện theo Mô tả: [DH-PACS/mota-thaydoi-hethong-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/mota-thaydoi-hethong-pacs.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ![](https://images-worker.tlt05.workers.dev/i/01a06134-19aa-701e-b8e7-6c016db36387)
- ![](https://images-worker.tlt02.workers.dev/i/01a06133-9dfb-70c2-a544-ae578def98bd)
- ![](https://images-worker.tlt09.workers.dev/i/01a06132-e5fa-71ba-b588-24434263473d)
- ![](https://images-worker.tlt10.workers.dev/i/01a06132-80b4-768c-8224-25f3870f2857)
- ![](https://images-worker.tlt07.workers.dev/i/01a06147-67f9-7120-9bee-a0f18971e819)

## [v.3.26.0828.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608281-NasDHSolutions.json)</sup></sup></sub>
- ✨: Xây dựng toàn bộ core framework tích hợp PACS Đa đối tác trong namespace DH.PublicCLS.Pacs gồm Models (HisPacsPatient, HisPacsEncounter, HisPacsItem, HisPacsOrder, HisPacsCancelRequest, HisPacsResult, PacsSendResponse, HisPacsCatalogService), Interfaces (IPacsProvider, IPacsIntegrationService), Transport (PacsHttpClient, PacsAuditLogger), Providers (VietradJsonPacsProvider, VietradFhirPacsProvider, EcoHl7JsonPacsProvider, LegacyPacsProviders), Factory và Services (PacsProviderFactory, PacsLegacyDispatcher, PacsIntegrationService).
- 🐛: Loại bỏ phụ thuộc cứng vào từng mã bệnh viện, chuẩn hóa xử lý lỗi, retry tự động và ghi nhận nhật ký chi tiết hai chiều HIS <-> PACS.
- 📗: Ghi log giao tiếp hai chiều vào bảng current.pacs_message_log; cập nhật trạng thái kết quả, bác sĩ đọc và link xem ảnh vào bảng current.chidinhcls.
- 📕: Thực hiện quy trình gửi chỉ định CĐHA sang PACS, hủy chỉ định, đồng bộ thông tin bệnh nhân, tiếp nhận kết quả từ PACS và sinh link mở Viewer trực tiếp cho bác sĩ.
- ✨: Thực hiện theo Mô tả: [DH-PACS/mota-thaydoi-hethong-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/mota-thaydoi-hethong-pacs.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ![](https://images-worker.tlt20.workers.dev/i/01a0461d-7241-703b-b11a-c15bea4c9f16)
- ![](https://images-worker.tlt25.workers.dev/i/01a045f1-a1eb-72cd-bcc1-d50fddaee223)
- ![](https://images-worker.tlt23.workers.dev/i/01a04658-449d-745d-8542-ec9d01aa117b)

## [v.3.26.0828.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung menu `Cấu hình kết nối Hệ thống PACS` (mnuOptionPACS) trong menu Tiện ích (ngay phía dưới menu `Cập nhật Hạn sử dụng chức năng riêng`) trong HosAdmin.FrmMain để mở form XFrmOptionPACS cấu hình kết nối và tham số tích hợp PACS đa đối tác (VIETRAD / ECO / Legacy).
- 📕: Vào menu Tiện ích -> Chọn `Cấu hình kết nối Hệ thống PACS` để thực hiện quản trị, thiết lập các tham số kết nối API REST / HL7 và kiểm tra thông tuyến đối tác PACS.
- ✨: Thực hiện theo Mô tả: [DH-PACS/mota-thaydoi-hethong-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/mota-thaydoi-hethong-pacs.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ![](https://images-worker.tlt20.workers.dev/i/01a0461d-7241-703b-b11a-c15bea4c9f16)
- ![](https://images-worker.tlt25.workers.dev/i/01a045f1-a1eb-72cd-bcc1-d50fddaee223)
- ![](https://images-worker.tlt23.workers.dev/i/01a04658-449d-745d-8542-ec9d01aa117b)

## [v.3.26.0824.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi CLS BHYT không thanh của người bệnh BHYT bị cảnh báo không cho thực hiện.
![](https://lh3.googleusercontent.com/pw/AP1GczMfXsEx8TgfH6LZWsAjFpvDqEWaCRVJ58JumQXwNDcDPq1NWmdmJoE4WckNvjD50fd1sTtjHET5da7oFzUrIjdzlOfGrnXKuIizAzjpj9viCpIO9BEc1OL4v2x3FKkjnHl6VHsR0Ey_w5qa63rj6VlC=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/978#issuecomment-33818 (hdhiswork/LOI#978)

## [v.3.26.0822.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form chọn ảnh từ thư mục: cho phép chọn tối đa 8 (CLS có loại là NS1) ảnh theo mô tả: [CHANDOANHINHANH/So-luong-anh-maloai-NS1.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/So-luong-anh-maloai-NS1.md).
![](https://lh3.googleusercontent.com/pw/AP1GczN7Y7bDRo5U9NYy6Q49Nt6nHpYcKhZ2T4St2DxcJHciOmRzoAiK7eDrWFEhxvMeUqVzXAFd7mN8ZyjZ4wdMW2B8on5PDsRYP-8I-vabo3xFpTrgO0b4cZpgbp6zKcA9p6MA6c8I1m0Uzm-DDoakeLMy=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN9PcmaOtr8JVS86N3gc3lDW0f0D7S7Xf8Y5bvoSFzP3HjUa6thrUAUQyJjInaeE7hEd5MNBxdEZYOHd1ZdK2rrw2xudHJEHLtNnqc-SbhAOLI0isv1wWcCLrAVrt8_gmx200A3-OqxPL_2hNcha_jb=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/872#issuecomment-33484 (hdhiswork/YEUCAU#872)

## [v.3.26.0818.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608180-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ mẫu nội soi cho lấy 8 ảnh thuộc loại NS1 theo mô tả [CHANDOANHINHANH/So-luong-anh-maloai-NS1.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/So-luong-anh-maloai-NS1.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNNm5CkAXoD1dxMA-ZjZ95Xq2m1iaApF6sYlt6uLbpsylcJaZKQuODZX50qe72C2IRxax_nS4E9Qkl5yjwTRL4NdicZnplzQDGfk0SJ1YbCf8_DU9Aw_zrYBHLE1uQyJG2OBWqZtdBIrxPdiOEdJj02=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNp8be63Xh5zJm98vS3iU_6m49MwZ9IHIwPF-B4vGVwSL-6y0I4hRB5SzhG85fQXuBDskGRdGDpVaN_hwS3c4EKWAhrlK72z0Az5ijjafk4fbFZoqfd4N__04beTTchiFmlH-FRdPWH1wmEGLkvnE2X=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOfZjelPyUqqbZqsJlVnUiVHrLQwiMw50n-sqrI_eehZn58xtKf4GRO0vgfpl61UdI0HSBauybTkSdielifHZYeroB6ZjzvYLmrymUOGLmgR5Jn-3McjEstOuTr_njLXmnAi15jUuosPuT2rH5u-NBm=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczONnQyGMV6cYvKKhFcY6H2cHuCXoDJKerIdrkiKQkQWRz3L-paRoeFG4qXgbYPF_dEJX98CR_Cso-yUIDfcm-P_u3xkVPAhsyUqiaiUZwGri5vQMRz2a8tdx2vyyYc4wqd1KOrVELwsq--ug4-e-rFJ=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/872#issuecomment-32937 (hdhiswork/YEUCAU#872)

## [v.3.26.0813.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32608130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cảnh báo/chặn trùng mã máy thực hiện cận lâm sàng theo mô tả [THAM_SO_HE_THONG/Kiem-soat-trung-ma-may-thuc-hien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Kiem-soat-trung-ma-may-thuc-hien.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPRLLgQ02SPeFP9MSgrRO2ro1Ioob5GV1xFm1CfeZRY3z-Mb-Zy3DqkEIYq0jBdGdcvH2XYVDB95bvrfIr2PevDTAPKiFNgHmeyZSsEyYOOv-_faghDSEk2GoEiJg06vNqeXGEB_rQtQD_ekIBnvuMa=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/870#issuecomment-32585 (hdhiswork/YEUCAU#870)

## [v.3.26.0729.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607291-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose cảnh báo hoặc chặn khi bấm nút Chẩn đoán nếu chưa Gửi PACS #861
	- Cập nhật:
	- Thêm tham số:

	![](https://i.vgy.me/J4Yc1e.png)

	```sql
		DO $$
		DECLARE
			tents TEXT := 'pacs.savina.canhbaothuchiencls';
			ts_noidung TEXT := E'PACS SAVINA: Cảnh báo hoặc chặn theo kho cấu hình, khi thực hiện CLS nếu chưa gửi PACS.';
    
			ts_giatri TEXT := 
				E'- canhbao:\n'
				|| E'    0: Không sử dụng\n'
				|| E'    1: Cảnh báo\n'
				|| E'    2: Chặn\n'
				|| E'- kho: kho CLS cần cảnh báo/chặn\n';

			diengiai TEXT := '';
			giatri TEXT := 'canhbao:0|kho:HA;CN';
			loai TEXT := '0';
			module TEXT := '0';
		BEGIN
			diengiai := ts_noidung
						|| E'\n\nCú pháp giá trị mẫu:\n'
						|| giatri
						|| E'\n\nGiải thích:\n'
						|| ts_giatri;

			EXECUTE format($f$
				INSERT INTO current.system (id, tents, diengiai, giatri, loai, module)
				SELECT (SELECT COALESCE(MAX(id),0) + 1 FROM current.system),
					   %L, %L, %L, %L, %L
				WHERE NOT EXISTS (
					SELECT 1 FROM current.system WHERE UPPER(tents) = UPPER(%L)
				);
			$f$, tents, diengiai, giatri, loai, module, tents);

		EXCEPTION
			WHEN unique_violation THEN
				NULL;
			WHEN OTHERS THEN
				RAISE NOTICE 'Error executing insert for %: %', tents, SQLERRM;
		END
		$$;

	```
	- canhbao:0

	![](https://i.vgy.me/Az4TQn.gif)

	- canhbao:1

	![](https://i.vgy.me/EEQiiA.gif)

	- canhbao:2

	![](https://i.vgy.me/BCnTfz.gif)

	- kho:`HA;CN` : kho cận lâm sàng cần cảnh báo/chặn nhập cách nhau bởi dấu `;`

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/861

## [v.3.26.0729.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: In phiếu kết quả ký số không in được chữ ký số (PK Minh Quang) #948
![](https://i.vgy.me/ixq4yX.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/948

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>
- ✨: cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨: **_Bổ sung key theo Hợp đồng: `74167`._**
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0722.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose không lấy được mã máy mặc định theo cấu hình khi bấm vào nút Chẩn đoán #930
- 🐛: Chức năng Cấu hình mã máy theo nhân viên: thêm điều kiện lấy theo loại cận lâm sàng
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/930

## [v.3.26.0722.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose không lấy được mã máy mặc định theo cấu hình khi bấm vào nút Chẩn đoán #930
- 🐛: Cấu hình mã máy theo nhân viên, Điện tim và XQuang chưa lấy được mã mãy mặc định theo cấu hình
![](https://i.vgy.me/9NWcpf.png)
![](https://i.vgy.me/7Hdx62.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/930

## [v.3.26.0721.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607211-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose không lấy được mã máy mặc định theo cấu hình khi bấm vào nút Chẩn đoán #930
- 🐛: Chưa lấy được mã máy theo nhân viên
![](https://i.vgy.me/tGgMp8.png)
![](https://i.vgy.me/E1Wgbe.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/930

## [v.3.26.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose không lấy được mã máy mặc định theo cấu hình khi bấm vào nút Chẩn đoán #930
![](https://i.vgy.me/LRuNc3.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/930

## [v.3.26.0716.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung chức năng gởi hình Siêu âm, Điện tim, Nội Soi qua PACS Savina #812
	- Fix lỗi trường hợp: không truyền dữ liệu hình ảnh
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/812

## [v.3.26.0715.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607153-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607153-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607153-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung chức năng gởi hình Siêu âm, Điện tim, Nội Soi qua PACS Savina #812

    ## ✅  **Cập nhật mô tả** ✅

	 [DIAGNOSE/Vuong_mota_gui_HA_SA_DT_Pacs_Savina.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Vuong_mota_gui_HA_SA_DT_Pacs_Savina.md)
	
	- Cập nhật: Yêu cầu hỗ trợ thêm chức năng gởi hình Siêu âm, Nội soi, Điện Tim sang PACS Savina
	
	![](https://i.vgy.me/hVE0dl.png)
	![](https://i.vgy.me/gDD171.png)
	![](https://i.vgy.me/untHAW.png)

	TEST hình ảnh base64:

	![https://i.vgy.me/1eZGCl.png]
	![](https://i.vgy.me/BNDPJt.png)
	![](https://i.vgy.me/vdqtSJ.png)

	- Cập nhật log:
	- Thư mục cài đặt phần mềm DHG.Hospital\Log
      - Tên Log: error_[ngày]: mỗi ngày 1 log (nếu có)
      - Nội dung log:
 
  ![](https://i.vgy.me/ztJ9C9.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/812

## [v.3.26.0715.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung chức năng gởi hình Siêu âm, Điện tim, Nội Soi qua PACS Savina #812
	- Fix lỗi khi mở form điện tim
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/812

## [v.3.26.0715.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung chức năng gởi hình Siêu âm, Điện tim, Nội Soi qua PACS Savina #812
	- Cập nhật phần:
		Yêu cầu 1. Mở thêm chức năng Load kết quả từ PACS (Hiện tại chưa có)

		![](https://i.vgy.me/43H3Ds.gif)
		Trao đổi: @hvtuan Em test nội dung (1) trước để kịp tiến độ

		Yêu cầu 2. (Tiếp tục cập nhật) Yêu cầu hỗ trợ thêm chức năng gởi hình Siêu âm, Nội soi, Điện Tim sang PACS Savina: Mô tả lại cách thức ghi log và đang hoàn thiện
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/812

## [v.3.26.0715.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi vào form `Cấu hình máy` tại module `Diagnose`.
![](https://lh3.googleusercontent.com/pw/AP1GczPSIhLh15KDr0WrnORmxtZueLg7VcfPMxV7A4glxteeJexIkoXD1QlAeNUsK459jCtf8-PEa4t2vx63NHd2R3sFzKhxwLAhwgSbxA5xWKNYrocfqTCKhQoxZeFD_7V6mTzlRzP3uNHn3bLc2xA_jymP=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/922#issuecomment-30801

## [v.3.26.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sử dụng UserControl `MaMayControl` cho phép chọn nhiều mã máy khi thực hiện CLS.
![](https://lh3.googleusercontent.com/pw/AP1GczNPuzn5BvEaKemJwqkbfPmMEiRIyZ9qT9YT8gZpKXPLPM-CmPGtB_9wkAzFGtVbDfiq70ueT8cEkuuHTA_p0gdz_WEuWKPcdl_Afcp_4gAAKJ_Bn1atlwFFPknnRef08kJE4MHcY8RDT3jVs3ETLwmQ=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/706#issuecomment-30270

## [v.3.26.0707.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32607070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ẩn đi cột Tồn cuối tại form dự trù thuốc, VTYT #820
        - Diagnose:

		- Tham số: dutru.tonkho = 0

		Dự trù phim:

		![](https://i.vgy.me/9deZmM.png)

		Dự trù vật tư:

		![](https://i.vgy.me/69hbcj.png)

		- Tham số: dutru.tonkho = 1

		Dự trù phim:
		![](https://i.vgy.me/2JCpjp.png)

		Dự trù vật tư:
		![](https://i.vgy.me/Dn4vHe.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/820

## [v.3.26.0624.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606240-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cải tiến hàm `current.fn_check_sudung()` theo mô tả [Quan-tri-Admin/Danh-muc-Ma-may.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Danh-muc-Ma-may.md) áp dụng cho mã máy.
![](https://lh3.googleusercontent.com/pw/AP1GczPb6pSNwuJOAcZUQjVtd0rKqe8qB6Zd_oNW18Bh-DVe4mtOOITi32axnpRssTuROb7K_XXO-3N0qSgDxrBGAxbph-FHLanm5nV8_FWvK_EO4_ADx2ZGoizEgxeNGw4M2INspRK7iUSEv1TOc_zSkT-U=w1321-h861-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29998

## [v.3.26.0618.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606181-NasDHSolutions.json)</sup></sup></sub>

- ✨: Lấy danh mục mã máy theo mô tả [Quan-tri-Admin/Danh-muc-Ma-may.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Danh-muc-Ma-may.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMRTf4F2GZoxF9tb_p42gFTjEFdGDbsI3y-6Tcz7HJspoGzmTsP7XPJOs4CPSBW10Box5_jpxTIxqx8_XZ6n1lggMoygZC5hguRKMFNg2nkqKSY4RmnGIA2urvHfgL6gIEfPd_5DhTVohAOcg7dfNYg=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29357

## [v.3.26.0618.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose ghi nhận sai Bác sĩ đọc kết quả khi Chọn nhân viên chẩn đoán khi không đăng xuất phần mềm #891
![](https://i.vgy.me/kDbkgh.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/891

## [v.3.26.0612.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606121-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung kết nối PACS theo cách mới với Savina (Loại bỏ cách kết nối cũ hiện tại của phòng khám) #799
- ✨: Loại bỏ ghi log kết quả PACS
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/799

## [v.3.26.0612.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Lấy danh mục mã máy theo mô tả [Quan-tri-Admin/Danh-muc-Ma-may.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Danh-muc-Ma-may.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNTgf_nhdPsnBLar8PXc29cTXtxmiHu8NLvASzVviO6ZMuyMo9N8P3RT300XJgoqe4EyKWVm2dkyauAT1snLJrvqVL802uJfTOg6L_5Kj-d_gZwtgkmbCm_xJ9682QmzLDWqFQzoS5k-t8Wt9lGbxvs=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29357

## [v.3.26.0611.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606112-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung kết nối PACS theo cách mới với Savina (Loại bỏ cách kết nối cũ hiện tại của phòng khám) #799
- ✨: ghi log kết quả nhận được từ PACS
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/799

## [v.3.26.0611.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung kết nối PACS theo cách mới với Savina (Loại bỏ cách kết nối cũ hiện tại của phòng khám) #799
- 🐛: Chưa xem được hình ảnh PACS
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/799

## [v.3.26.0611.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung kết nối PACS theo cách mới với Savina (Loại bỏ cách kết nối cũ hiện tại của phòng khám) #799
- 🐛: Diagnose.exe v.3.26.0609.1 chưa có nút Load kết quả từ PACS và chưa hiển textbox AssignCode (ID PACS) giống như kết nối với BV YHCT
![](https://i.vgy.me/L9V62t.png)
![](https://i.vgy.me/vdCVFs.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/799

## [v.3.26.0609.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606091-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung kết nối PACS theo cách mới với Savina (Loại bỏ cách kết nối cũ hiện tại của phòng khám) #799
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/799
- 📕: Bổ sung ghi log hl7Message khi gửi PACS

## [v.3.26.0609.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung kết nối PACS theo cách mới với Savina (Loại bỏ cách kết nối cũ hiện tại của phòng khám) #799
- 🐛: Diagnose.exe v.3.26.0608.0 đã hiển nút Hủy và Gửi PACS nhưng khi chọn bệnh nhân và bấm Gửi hoặc hoặc hủy không có cảnh báo và chưa gởi được qua PACS (Thao tác trực tiếp tại đơn vị).
![](https://i.vgy.me/7BhaLz.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/799

## [v.3.26.0608.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose bổ sung kết nối PACS theo cách mới với Savina (Loại bỏ cách kết nối cũ hiện tại của phòng khám) #799
![](https://i.vgy.me/Z5ESUQ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/799
- 📕: Trên form `FrmDanhSach`(form chẩn đoán) module `Diagnose` loại bỏ các chức bắt theo mabvbh=`94168`||`96152` và thay thể theo key `pacs_release`

## [v.3.26.0603.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606031-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713

	- Fix lỗi Quên chưa lập phiếu PTTT đối với CLS có phân loại, đã in phiếu 6556 để kết thúc khám, vào form lập phiếu PTTT thì vẫn cho lưu.

	![](https://i.vgy.me/rFEl5e.gif)

	- Fix Khách hàng sử dụng tham số thuchiencls_phieu01: Kiểm soát thực hiện trả kết quả cận lâm sàng (Xét nghiệm/Chẩn đoán hình ảnh/Thăm dò chức năng) người bệnh BHYT sau khi đã in phiếu quyết toán 01/KBCB - 6556 (hoặc đối với bệnh án đã xuất viện) . BN đã in phiếu 6556 để kết thúc khám, vào form chẩn đoán để nghị bắt luôn ngay khi bấm nút Chỉnh phải cảnh báo liền cho người dùng biết, hiện tại vẫn cho nhấn nút Chỉnh, đến lúc lưu mới cảnh báo lên, phiền người dùng phải nhập nội dung rồi mới cảnh báo. Mục đích để cải thiện thao tác người dùng.

	![](https://i.vgy.me/y1AABj.png)

	- Lấy đồng bộ danh sách ekip form thực hiện và form pt-tt

	![](https://i.vgy.me/nAhcRz.png)
	![](https://i.vgy.me/qZuOJt.png)
	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713
<<<<<<< HEAD

## [v.3.26.0603.0]()
- 🐛: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713

	- Fix lỗi Quên chưa lập phiếu PTTT đối với CLS có phân loại, đã in phiếu 6556 để kết thúc khám, vào form lập phiếu PTTT thì vẫn cho lưu.

	![](https://i.vgy.me/rFEl5e.gif)

	- Fix Khách hàng sử dụng tham số thuchiencls_phieu01: Kiểm soát thực hiện trả kết quả cận lâm sàng (Xét nghiệm/Chẩn đoán hình ảnh/Thăm dò chức năng) người bệnh BHYT sau khi đã in phiếu quyết toán 01/KBCB - 6556 (hoặc đối với bệnh án đã xuất viện) . BN đã in phiếu 6556 để kết thúc khám, vào form chẩn đoán để nghị bắt luôn ngay khi bấm nút Chỉnh phải cảnh báo liền cho người dùng biết, hiện tại vẫn cho nhấn nút Chỉnh, đến lúc lưu mới cảnh báo lên, phiền người dùng phải nhập nội dung rồi mới cảnh báo. Mục đích để cải thiện thao tác người dùng.

	![](https://i.vgy.me/y1AABj.png)

	- Lấy đồng bộ danh sách ekip form thực hiện và form pt-tt

	![](https://i.vgy.me/nAhcRz.png)
	![](https://i.vgy.me/qZuOJt.png)
	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713
=======

## [v.3.26.0602.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32606020-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi không kiểm soát thời gian theo mô tả [THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md).
1. Trường hợp click lưu tại Prescription trước, Diagnose sau:
![](https://lh3.googleusercontent.com/pw/AP1GczN3kwe13gZ5EQDk8ZlhW2HJP7c6838WfayJe6ni9EhyaTy9yTupMCWwOeNyRiItiaqVmprNRc1ira-Eqj1_WdYzRmrU2pfWvoTz-h6NrH4_ioZsI4Fx0Hbdcf7qakttjWdvvidus3NwdJN-QgrbgxCe=w1248-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMdBZTvjN2SVw9LP_T0a0PBhRhbszpIbmWPqXHy79OFujhcSb7bE21h2aDIK2VneCpon8dVCFPtrvlDXiH4Au2MgABzcTRJgVEQOF3N1v0_OWuyVvY5yjg1d8JsXm_tYAkJvZNvGj7L9_WwUGmpfNLc=w1654-h879-s-no-gm?authuser=0)
2. Trường hợp click lưu tại Diagnose trước, Prescription sau:
![](https://lh3.googleusercontent.com/pw/AP1GczPemxzU2RJG3xjLSTGocoopjVbo62qoJVBAnthXCQr3lVlOEhpFUMFEA4L-fKQFP7nJeLdf1UOygrZBTb2fvinN6b4KyS4oUynWgOQHSaZ9N_MTUpvzoVdzrP0mQamdDUf6_5sm5RLZWoWwR4D1sLSi=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNDH1MPPnVUgUknOfA2koQuF3koEgvbYlWzkxBDndupviNwGbsinfnLy3CJTT1AWPMz-JlI-kui9YlzHA7x1SdkfjKNRDQcwdlA7wcFWahK70WIcaiywl3AnC1g_Dq7X6QxG_HVGFi1EHpKAe7rFZuF=w1248-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/774#issuecomment-28880

## [v.3.26.0528.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605281-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi không kiểm soát thời gian theo mô tả [THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md).
1. Lỗi => khi Tham số chỉ kiểm tra đối tượng BHYT phần mềm kiểm tra luôn đối tượng thu phí: `nhanvien.thoigian.kb.cls = mucapdung:1|sophut:2|doituong:1`
![](https://lh3.googleusercontent.com/pw/AP1GczMddPNaDb7DlasgChiFMEbOkVKkvN_XsF_eJjdp7xMD8hwkVaNpLuE_cA7_rMaJ4peBGLCvNMo3u6P5ffoBqbGKS75q5ZwZop1GSrPwkjCUzkrho-sbTif88JEIFG61oBz0P4QIyLk-fknDpWcDVoDB=w1806-h879-s-no-gm?authuser=0)
2. Bắt sai đối tượng khi `nhanvien.thoigian.kb.cls = mucapdung:1|sophut:2|doituong:2`
![](https://lh3.googleusercontent.com/pw/AP1GczNKLySQOgJUSErFTLTI5twGf1vlJ0R6yJ2LelNHtqaeiomIQuV2iEK_ANP7_pTKhQSEpaCHW8QsOwDoim9zgxmX8ZjSFlTgfLuiNt4C9UvE0H7lo5cdvEsplU4PTSDfhxcAZ_Y3VHZdOjH7zhMrPthr=w1809-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/774#issuecomment-28698

## [v.3.26.0528.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi 
	- 1. Diagnose Sau khi LƯU kết quả Siêu âm (Lúc bấm nút Bắt đầu thực hiện đã chọn ekipt trả kết quả) và chọn => Lập ekip thực hiện và lưu lại. Sau đó vào lại nút Lập ekip thực hiện=> Hủy phiếu. Thì lúc này bên Prescription xem lại Phẫu thuật thì vẫn còn màu hồng (các thông tin khác đã xóa trống ok)

	 ![](https://i.vgy.me/Hpwm9o.png)
	 ![](https://i.vgy.me/vp61HS.png)
	 ![](https://i.vgy.me/4K4hEX.png)
	 ![](https://i.vgy.me/JCWSAo.png)

	- 3. Diagnose=> Form Chọn nhân viên chẩn đoán: Khi người dùng nhập tên để tìm và bấm Enter thì báo mã nhân viên này đã Tồn tại. Người dùng phải bấm bỏ qua và chọn lại tên vừa nhập

	![](https://i.vgy.me/D46tFV.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0525.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605250-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi bắt sai số phút tối thiểu theo mô tả [THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMXtG6JPS9UYdZObz1NSsIyuRoxQDwqorxunZeHhjP0EpKXe-pL-t106GK70GtFw3QfdB0FAbuRxkwtyhD26mz7qnMCEvWNiDc4UF8m-Fv93Y8QSpEThQdpRLMa35FhtR0JWS-i8TQApU2I1QMhFjm-=w1818-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPXDXm53oug5AL7EIfAnWg6q1EmGNS5tbZ4eZeMmJC5513DrBDBtBgFoKE5HV4oo0568FfuM_zs62xpYMvjpPPbkbLbzN-I1J2CiFa_S4_mmicYjzVS-MQom3Ce7uvUyvaq9hHJQoXn6MnDqYXujizj=w1828-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/774#issuecomment-28480

## [v.3.26.0522.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng kiểm tra trùng thời gian trả kết quả cls so với thời gian khám bệnh theo mô tả [THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Kiem-soat-thoi-gian-kham-benh-va-tra-ket-qua-cls.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOnlKDUuVZepHQfGVIS1LkqsSVKl0TCAVxkRIScyEYE-wJ664bATo3mLPSj20Za9qeR9I5qQYhCPumJMZZlgGjHcNU0q4rxGgm1DfA91i4nzZJYWr1sbKysBaym1DLDPIIT67KmuOBh7cxRCNXoEJg9=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/774#issuecomment-28308

## [v.3.26.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Báo cáo sổ chẩn đoán hình ảnh, sổ xét nghiệm khi in báo lỗi (BV Cái Răng) #859
![](https://i.vgy.me/jkunXU.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/859

## [v.3.26.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose không vào được chức năng thiết kế mẫu kết quả Điện tim
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/850
- 📕: FrmDTDN kiểm tra truyền vào tài khoản đăng nhập nếu không ký số EMR

![](https://i.vgy.me/uFUTb8.png)

## [v.3.26.0514.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose: Phiếu kết quả CLS có thêm chữ ký số bác sĩ chỉ định (triển khai CKS cá nhân)
- 🐛: Fix khi có design nhiều chữ ký nhưng 1 chữ ký không thành công thì in ra trang in không có chữ ký nào
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/738

![](https://i.vgy.me/0dk5Ly.png)

## [v.3.26.0514.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose không vào được chức năng thiết kế mẫu kết quả (PK Minh Quang)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/850
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/738
- 📕: Fix lỗi khi đăng nhập tài khoản quản trị nhưng bị set lại tài khoản nhân viên trực khi mở các Form CĐHA

![](https://i.vgy.me/NSeQZh.png)


- ✨: Yêu cầu - Diagnose/Laboratory: Bổ sung cảnh báo/chặn khi lưu kết quả nếu không nhập mã máy thực hiện
- 🐛: Fix lỗi lần đầu mở Form kết quả lên nếu không chọn mã máy sẽ phát sinh lỗi
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/767
- 📕: Điều chỉnh hàm CheckMaMay sử dụng toVString để trả về chuỗi rỗng nếu người dùng không chọn mã máy

![](https://i.vgy.me/A5D2TY.png)

## [v.3.26.0513.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605131-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chặn khi lưu kết quả nếu không nhập mã máy thực hiện theo mô tả [Quan-tri-Admin/BO_SUNG_THONG_TIN_NHAP_MA_MAY_PTTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/BO_SUNG_THONG_TIN_NHAP_MA_MAY_PTTT.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOKbDz_4Je33Tu6sT8F0BrXyqyO67tlrh0fk0MqTsc5z7uVG-JbwVV0Q3DS4pjvb80Y0S7uTvJz6nefmpf9-EX9s6AKbK4ZOtVoiqz2v-Pf2TiSUw92H7L-L42Hl_7RL336WDczmdYZpK2ytBUXo6Ac=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/767#issuecomment-27664

## [v.3.26.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thông báo chi tiết nhân viên ký số không thành công
- 🐛: Không vào được form thiết kế mẫu kết quả dù sử dụng tài khoản admin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/738
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/850

![](https://i.vgy.me/wVpHxY.png)

![](https://i.vgy.me/TjnpKm.png)

## [v.3.26.0508.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605081-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose: Phiếu kết quả CLS có thêm chữ ký số bác sĩ chỉ định (triển khai CKS cá nhân)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/738
- 📗: Mô tả : https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/BO_SUNG_CHU_KY_SO_KET_QUA_CDHA.md

- Bổ sung para để ký số bác sĩ chỉ định
![](https://i.vgy.me/snHPHh.png)

- Bổ sung upload PDF xem kết quả Online
![](https://i.vgy.me/TqLNyl.png)

## [v.3.26.0508.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật: Fix lỗi 
		- Diagnose Sau khi Lưu kết quả và lập phiếu TT/PL xong thì bên Prescription chưa cập nhật được trạng thái đã lập phiếu TT/PT (Vẫn còn màu trắng)
		- Prescription Sổ Thủ thuật, sổ Phẫu thuật khi chọn báo cáo theo ngày không load được các trường hợp đã lập phiếu TT/PT bên Diagnose. Phải chọn Tất cả mới có thông tin bệnh nhân trên sổ và bấm chọn lại theo ngày mới thấy được
		
		![](https://i.vgy.me/jXkazC.png)
		![](https://i.vgy.me/GOP6HJ.png)
		![](https://i.vgy.me/sOOp28.png)
		![](https://i.vgy.me/lWxayi.png)

		P/s: Sổ PT-TT chỉ load CLS có phân loại

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32605050-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Cập nhật lỗi không upload pdf lên VPS DH.***
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0429.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604291-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: Chữ ký số cá nhân lấy sai tài khoản ký số #834
![](https://i.vgy.me/ZG99lQ.png	)
![](https://i.vgy.me/B3H8Bt.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/834

## [v.3.26.0429.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật: Fix lỗi hủy kết quả
		
		![](https://i.vgy.me/DxkuNF.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0428.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604282-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật: 
		- Xóa khóa ngoại:
		```sql
		ALTER TABLE current.phauthuat DROP CONSTRAINT phauthuat_fk5 RESTRICT;
		```
		- Hỗ trợ lưu nhanh phiếu pt-tt tạm, cls chưa phân loại phẫu thuật 
		
		![](https://i.vgy.me/Owi3nP.png)
	P/s: các tính năng bảng trước vẫn hỗ trợ (lưu nhanh phiếu tt-ptt)	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0428.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: Chữ ký số cá nhân lấy sai tài khoản ký số #834
![](https://i.vgy.me/psJe7D.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/834

## [v.3.26.0428.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật:
		- Hỗ trợ lưu nhanh phiếu pt-tt tạm 
		
		![](https://files.catbox.moe/x02f3v.gif)
		
		- Khi cần điều chỉnh:

		![](https://i.vgy.me/4un3qJ.png)

		- Hỗ trợ load ekip có sẵn khi lập phiếu pt-tt có phân loại cận lâm sàng

		![](https://files.catbox.moe/7k4wlt.gif)

		- Khi cần điều chỉnh:

		![](https://i.vgy.me/4un3qJ.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0424.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604241-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0424.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0423.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604232-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0423.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604231-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604230-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Labolatory - Diagose: Up load file lên bucket không được- Lỗi
- 🐛:  ***Chỉnh lỗi  không upload được các file pdf (do Google yêu cầu phải billing bucket). Xử lý chuyển qua hệ thống VPS của DH (https://pocketbasedh.dpdns.org).***
- 🐛: Cài đặt `pocketbase` trên VPS, tạo tài khoản và tích hợp vào code để lưu trữ các pdf từ phía Khách hàng. Triển khai tạm các thông tin cố định và theo dõi hệ thống, khi ổn định sẽ tiến hành cập nhật các thông số cấu hình để thực hiện đa dạng Khách hàng.
![](https://images-worker.tlt43.workers.dev/i/019db94d-7de7-7da8-9d67-007098d1ec50)
![](https://images-worker.tlt24.workers.dev/i/019db94e-3a1b-7553-b212-0b5a420ba5a9)
- []: Cập nhật mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/827

## [v.3.26.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật:
		- Hủy kết quả và xóa phiếu phẫu thuật, ê kíp với với pt-tt tạm
		![](https://i.vgy.me/Zg6ZZl.png)
		![](https://i.vgy.me/TUPHkj.png)

		- Lập phiếu pt-tt mới
		![](https://i.vgy.me/JlZhph.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0406.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật:
		- Lỗi xóa và lập lại pt-tt
		![](https://files.catbox.moe/7r5fbz.gif)

		- Lỗi đã kết thúc (in phiếu) vẫn chỉnh, xóa được phiếu pt-tt
		![](https://i.vgy.me/b2kYNl.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0406.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật: Rebuild

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0403.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604031-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật: Lập PT-TT tạm: load tự động ekip đã chọn từ file

- Chọn form thực hiện: chọn ekip thực hiện

![](https://i.vgy.me/6HWlTl.png)
	
- Ghi file tạm và thư mục TAM:
	
   time = ngaykcb.ToString("yyyyMMdd_HHmmss")

   tenfile = ekip_{mabn}_{makb}_{maba}_{macls}_{time}.json

![](https://i.vgy.me/bxSVdT.png)

- Trả kết quả: 

  ![](https://i.vgy.me/85ZEUd.png)

- Ekip được load từ file tạm.

  ![](https://i.vgy.me/Aox723.png)

  Lưu thành công xóa file tạm

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0403.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	
	- Cập nhật: Lập PT-TT tạm: load tự động ekip đã chọn từ file

- Chọn form thực hiện: chọn ekip thực hiện

![](https://i.vgy.me/6HWlTl.png)
	
- Ghi file tạm và thư mục TAM:
	
   time = ngaykcb.ToString("yyyyMMdd_HHmmss")

   tenfile = ekip_{mabn}_{makb}_{maba}_{macls}_{time}.json

![](https://i.vgy.me/bxSVdT.png)

- Trả kết quả: 

  ![](https://i.vgy.me/85ZEUd.png)

- Ekip được load từ file tạm.

  ![](https://i.vgy.me/Aox723.png)

  Lưu thành công xóa file tạm713

## [v.3.26.0401.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32604010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	- Cập nhật:
		- Không cho phép lập phiếu PTTH trước khi lưu kết quả CĐHA: khi tham số ekip_thuchien = 1 và CLS đã trả kết quả --> chọn được thao tác lập phiếu PT-TT:

		![](https://i.vgy.me/lKCGX2.png)
		![](https://i.vgy.me/mlHEOu.png)

		- Trả kết quả CHĐA:

		![](https://i.vgy.me/Vva3h9.png)

		- Lập PT-TT: các thông tin tự động lấy từ kết quả CĐHA: 
			- PT/TT lúc (lấy ngày thực hiện y lệnh),
			- Xong lúc: (lấy theo ngày kết quả),
			- Chẩn đoán trước, sau PT/TT: lấy theo chuẩn đoán chính của phần CĐHA.
			- Danh sách ekip cũng lấy tự động.

		![](https://i.vgy.me/qhWLHB.png)

		- Người dùng có thể thêm nhân viên vào ekip: thêm từng người hoặc chọn từ danh sách

		![](https://i.vgy.me/QidOLb.png)

		- Xem lại phiếu PT-TT đã lập:

		![](https://i.vgy.me/92pRh0.png)

		- Kiểm tra nguoi_thuc_hien trong bảng xml130.bang3
		
		![](https://i.vgy.me/oGw8bA.png)
		

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0323.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713

	- Script:
  
	![](https://files.catbox.moe/xn5z49.png)

	- Khi bật tham số: ekip_thuchien = 1, mới thực hiện được chức năng này
  
	![](https://files.catbox.moe/cs25mm.png)

	![](https://files.catbox.moe/83lpyj.png)

	- Chọn ê kíp cần thực hiện:

	![](https://files.catbox.moe/5va670.png)

	- Lưu sau khi chọn xong ê kíp:

	  ![](https://files.catbox.moe/6eonrv.png)

	- Thực hiện trả kết quả CLS:

	  ![](https://files.catbox.moe/ijf9ie.png)
	  ![](https://files.catbox.moe/whjpe8.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0320.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603201-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Hỗ tạo bộ ekip trả kết quả Chẩn đoán hình ảnh gồm Mã máy , Bác sĩ đọc kết quả, nhân viên thực hiện y lệnh #707
	- Cập nhật:
		+ Bổ sung fix sau khi hiển thị FORM BẮT ĐẦU THỰC HIỆN, mất vị trị CLS được chọn:

		![](https://files.catbox.moe/cvkzs1.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/707

## [v.3.26.0320.0]()
- ✨: Yêu cầu - Diagnose Hỗ tạo bộ ekip trả kết quả Chẩn đoán hình ảnh gồm Mã máy , Bác sĩ đọc kết quả, nhân viên thực hiện y lệnh #707
	- Cập nhật:
		+ Bổ sung fix sau khi hiển thị FORM "BẮT ĐẦU THỰC HIỆN", mất vị trị CLS được chọn:

		![](https://files.catbox.moe/cvkzs1.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/707

## [v.3.26.0317.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Hỗ tạo bộ ekip trả kết quả Chẩn đoán hình ảnh gồm Mã máy , Bác sĩ đọc kết quả, nhân viên thực hiện y lệnh #707
	- Cập nhật:
		+ Cập nhật cấu trúc:

		![](https://i.vgy.me/1apggd.png)

		+ Diagnose:

		![](https://i.vgy.me/acYtxz.png)

		![](https://i.vgy.me/ik6R5M.png)
		![](https://i.vgy.me/rIMHH8.png)
		![](https://i.vgy.me/q2V6Wu.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/707

## [v.3.26.0306.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription, Diagnose, Treatment Hỗ cấu hình Mã máy thực hiện theo bộ ekip khi lập phiếu Thủ thuật, Phẫu thuật #700
	- Cập nhật Diagnose:
Build lại
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/688

## [v.3.26.0305.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription, Diagnose, Treatment Hỗ cấu hình Mã máy thực hiện theo bộ ekip khi lập phiếu Thủ thuật, Phẫu thuật #700
	- Cập nhật Diagnose:


		![](https://i.vgy.me/btSibt.png)
		![](https://i.vgy.me/OdytQ4.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/688

## [v.3.26.0305.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription, Diagnose, Treatment Hỗ cấu hình Mã máy thực hiện theo bộ ekip khi lập phiếu Thủ thuật, Phẫu thuật #700
	- Cập nhật Diagnose:


		![](https://i.vgy.me/btSibt.png)
		![](https://i.vgy.me/OdytQ4.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/688
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/700

## [v.3.26.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription Hỗ trợ cho chọn nhanh bộ ekipt khi lập phiếu Thủ thuật, Phẫu thuật #688
	- Cập nhật:
		- Bổ sung nhật ký thêm/sửa/xóa
		
		![](https://i.vgy.me/g1dJ0S.png)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/688

## [v.3.26.0302.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32603020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription Hỗ trợ cho chọn nhanh bộ ekipt khi lập phiếu Thủ thuật, Phẫu thuật #688
	- Cập nhật:
		- Fix lỗi không xóa ekip cũ khi chọn lại ekip
		
		![](https://files.catbox.moe/qrynnq.gif)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/688

## [v.3.26.0226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription Hỗ trợ cho chọn nhanh bộ ekipt khi lập phiếu Thủ thuật, Phẫu thuật #688
	- Cập nhật:
		- Script tạo bảng dmekip:
		
		![](https://i.vgy.me/jrRKGy.png)

		- Fix lỗi thiếu cột: sophuthuchienylenh

		![](https://files.catbox.moe/pb62vm.gif)


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/688

## [v.3.26.0225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription Hỗ trợ cho chọn nhanh bộ ekipt khi lập phiếu Thủ thuật, Phẫu thuật #688
	- Cập nhật:
		
		![](https://i.vgy.me/ZZ5zTS.png)
		![](https://i.vgy.me/WDzRJt.png)
		![](https://i.vgy.me/BNjXPc.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/688

## [v.3.26.0211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: BV Lấp Vò: Phần mềm không phục hồi được phim XQ khi chỉnh ngày kết quả CLS, Phim chưa được phục hồi do hủy kết quả #702
	- Cập nhật:
		+ Bổ sung cấu trúc phục hồi phim X-Quang:
		
		```sql
		DO $$ 
			BEGIN
				BEGIN
					ALTER TABLE current.pshdxncls ADD COLUMN create_date TIMESTAMP WITHOUT TIME ZONE;
				EXCEPTION
					WHEN duplicate_column THEN RAISE NOTICE 'Cot <create_date> da co trong table <pshdxncls>.';
				END;
				BEGIN
					ALTER TABLE current.pskhamha ADD COLUMN create_date TIMESTAMP WITHOUT TIME ZONE;
				EXCEPTION
					WHEN duplicate_column THEN RAISE NOTICE 'Cot <create_date> da co trong table <pskhamha>.';
				END;
			END;
		$$;
		```
		
		![](https://i.vgy.me/RS8pNq.png)

		![](https://i.vgy.me/OayaA4.png)
		![](https://i.vgy.me/bYzU3v.png)
		![](https://i.vgy.me/nfBkjo.png)

		+ Hủy kết quả:

		![](https://i.vgy.me/rKGy3p.png)

		+ Danh sách chờ phục hồi:

		![](https://i.vgy.me/SXmFHp.png)

		+ Lập phiếu lần 2:

		![](https://i.vgy.me/Fj3dV5.png)
		![](https://i.vgy.me/nZVYq1.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/702

## [v.3.26.0204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cải tiến Diagnose - Xử lý lại, hạn chế lấy dữ liệu từ current.chidinhcls
- 🐛: Fix lỗi null khi kiểm tra ngày ra ngoại trú
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/103
- 📗: Mô tả : https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/THAY_DOI_TOI_UU_DIAGNOSE.md

![](https://i.vgy.me/ArLcLb.png)

## [v.3.26.0203.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602031-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cải tiến Diagnose - Xử lý lại, hạn chế lấy dữ liệu từ current.chidinhcls
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/103
- 📗: Mô tả : https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/THAY_DOI_TOI_UU_DIAGNOSE.md

![](https://files.catbox.moe/s1jonz.png)

## [v.3.26.0203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: Truyền thiếu dữ liệu khi thực hiện kết nối PACs tại BV Tâm Phúc
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/721

![](https://files.catbox.moe/g80sfh.png)

## [v.3.26.0202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32602020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin bổ sung chức năng Ngưng sủ dụng chữ ký số và thêm nút Xóa Chữ ký số
- Cập nhật lại chức năng ký số, khi kiểm tra chứng thư số, chỉ kiểm tra chứng thư số có `current.dmcts.xoa = 0`
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuc-nang-ngung-su-dung-chu-ky-so.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/657

## [v.3.26.0127.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601271-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: BV Lấp Vò: Phần mềm không phục hồi được phim XQ khi chỉnh ngày kết quả CLS, Phim chưa được phục hồi do hủy kết quả #702
	- Cập nhật:
		- Điều kiện phục hồi tồn kho khi hủy kết quả.
			- Tham số: ha.phuchoiphim = 1
			- Tham số: ha.khophimxq = 1
        

		![](https://files.catbox.moe/xzhwnr.gif)
		

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/702
<<<<<<< HEAD

## [v.3.26.0127.0]()
- 🐛: Lỗi - Diagnose: BV Lấp Vò: Phần mềm không phục hồi được phim XQ khi chỉnh ngày kết quả CLS, Phim chưa được phục hồi do hủy kết quả #702
	- Cập nhật:
		- Điều kiện phục hồi tồn kho khi hủy kết quả.
			- Tham số: ha.phuchoiphim = 1
			- Tham số: ha.khophimxq = 1
        

		![](https://files.catbox.moe/xzhwnr.gif)
		

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/702
=======

## [v.3.26.0126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601260-NasDHSolutions.json)</sup></sup></sub>
✨: Yêu cầu - Diagnose Chức năng Chọn mã máy thực theo nhân viên load thêm điều kiện Nhân viên có check Được thực hiện CLS
- 🐛: Fix chưa set mặc định mã máy nếu bỏ trống không cấu hình theo Form cấu hình mới
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/661

![](https://files.catbox.moe/8u89k6.png)

## [v.3.26.0123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose Chức năng Chọn mã máy thực theo nhân viên load thêm điều kiện Nhân viên có check Được thực hiện CLS
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/661

- Mở chức năng Cấu hình mã máy theo Nhân viên

![](https://files.catbox.moe/f0rmpu.png)

- Load Danh sách nhân viên bao gồm các nhân viên được check thực hiện

![](https://files.catbox.moe/n8d1v2.png)

- Load thông tin lại trên Form Tra cứu kết quả

![](https://files.catbox.moe/l7j38f.png)

## [v.3.26.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: BV Lấp Vò: Phần mềm không phục hồi được phim XQ khi chỉnh ngày kết quả CLS, Phim chưa được phục hồi do hủy kết quả #702
	- Cập nhật:
		- Điều kiện phục hồi tồn kho khi hủy kết quả.
			- Tham số: ha.phuchoiphim = 1
			- Tham số: ha.khophimxq = 1
        
		- Tồn kho trước khi trả kết quả

		![](https://i.vgy.me/ve0kFr.png)
		
		- Tồn kho sau khi trả kết quả:

		![](https://i.vgy.me/OLnaMr.png)
		![](https://i.vgy.me/gedJaV.png)
		
		- Tồn kho sau khi hủy kết quả:

		![](https://i.vgy.me/UCJK1W.png)
		![](https://i.vgy.me/cdASHS.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/702

## [v.3.26.0120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Load danh sách mã máy cấu hình theo nhân viên kết hợp với cấu hình riêng PK Phương Nam trên Form bắt đầu thực hiện
- ✨: Bổ sung cột mã loại CLS lên Form cấu hình mã máy theo nhân viên
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/613

![](https://i.vgy.me/WXhk1C.png)

![](https://i.vgy.me/XNHldJ.png)

## [v.3.26.0119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose chức năng trả kết quả CLS (BV Thạnh Trị)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/698
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/700
- 📕: Chỉnh query hàm lấy phim mặc định theo macls

![](https://i.vgy.me/23qq9a.png)

## [v.3.26.0116.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601161-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose ghi nhận mã máy BYT mặc định theo Người thực hiện y lệnh và người đọc kết quả
- ✨: Load danh mục mặc định theo Kho CLS, mã máy cấu hình nhân viên theo maloaicls
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/613

![](https://i.vgy.me/9FOkw6.png)

## [v.3.26.0116.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose ghi nhận mã máy BYT mặc định theo Người thực hiện y lệnh và người đọc kết quả
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/613
- 📕: Bổ sung phân biệt mã máy theo mã loại CLS vào danh sách mã máy cho chức năng Bắt đầu thực hiện CĐHA

![](https://i.vgy.me/SN19eo.png)

## [v.3.26.0115.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601151-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi khi mở chức năng Xuất điều về kho phim Xquang trên Diagnose
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/103

![](https://i.vgy.me/tA0U4D.png)

## [v.3.26.0115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cải tiến Diagnose - Xử lý lại, hạn chế lấy dữ liệu từ current.chidinhcls
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/103
- 📕: Thêm thông tin madt, bhyt cho Entity
- 📕: Mô tả [THAY_DOI_TOI_UU_DIAGNOSE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/THAY_DOI_TOI_UU_DIAGNOSE.md)

![](https://i.vgy.me/9rt8O8.png)

## [v.3.26.0114.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601142-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ chẩn đoán hình ảnh => Bổ sung cột `[Tài khoản chỉ định]` trên lưới.
![](https://lh3.googleusercontent.com/pw/AP1GczMU2vaK2OmBvSHCVpTmd65QJK2v9qQSxFrY7cs4p72FMdhR4WHb91SWJ4cNXjzZaBAa-bMe5QyFSN4RgV7tVK6ov16MJ2vXaSABG0RTH2bjmBnOjU7QZv0sIiiIBdTg1HFBicqNkT5EGGIpAtFpyzGM=w1491-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/647

## [v.3.26.0114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601141-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi đăng nhập.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/101

## [v.3.26.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ chẩn đoán hình ảnh => Bổ sung cột `[Tài khoản chỉ định]` trên lưới.
![](https://lh3.googleusercontent.com/pw/AP1GczMU2vaK2OmBvSHCVpTmd65QJK2v9qQSxFrY7cs4p72FMdhR4WHb91SWJ4cNXjzZaBAa-bMe5QyFSN4RgV7tVK6ov16MJ2vXaSABG0RTH2bjmBnOjU7QZv0sIiiIBdTg1HFBicqNkT5EGGIpAtFpyzGM=w1491-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/647

## [v.3.26.0113.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601132-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng cập nhật: `Không sử dụng SELECT *`
	+ Các form Danh mục: bất thường, bệnh lý, mô tả bệnh lý.
	+ Các form thực hiện trả kết quả: tất cả các loại chẩn đoán hình ảnh (kho HA) và thăm dò chức năng (kho CN).
	+ Các form tại menu quản lý Kho: phim XQ/CT/MRI.
	+ Các chức năng cấu hình: Phim XQ/CT/MRI, Hủy kết quả, dự trù phim XQ/CT, dự trù thuốc, vật tư.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/101

## [v.3.26.0113.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601131-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không set lại chidinhcls.giolaymau khi huỷ kết quả CDHA
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/609

![](https://files.catbox.moe/jnmazg.gif)

## [v.3.26.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng cập nhật: `Không sử dụng SELECT *`
	- Các form Danh mục: bất thường, bệnh lý, mô tả bệnh lý.
	- Các form thực hiện trả kết quả: tất cả các loại chẩn đoán hình ảnh (kho HA) và thăm dò chức năng (kho CN).
	- Các form tại menu quản lý Kho: phim XQ/CT/MRI.
	- Các chức năng cấu hình: Phim XQ/CT/MRI, Hủy kết quả, dự trù phim XQ/CT, dự trù thuốc, vật tư.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/101

## [v.3.26.0112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose chức năng nhập ekipt phẫu thuật thủ thuật BV ĐKT TPCT #687
	- Cập nhật:

		![](https://i.vgy.me/obZqmh.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/687

## [v.3.26.0109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose ghi nhận mã máy BYT mặc định theo Người thực hiện y lệnh và người đọc kết quả
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/613
- 📗: Mô tả : [CAU_HINH_MA_MAY_THEO_NHAN_VIEN.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/CAU_HINH_MA_MAY_THEO_NHAN_VIEN.md)

![](https://i.vgy.me/Guzlhl.png)


- ✨: Bổ sung lọc bệnh nhân theo phòng khám
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/609

![](https://i.vgy.me/hHOBJJ.png)

## [v.3.26.0106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601060-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Bỏ api trong pathview kết quả Online, sử dụng chức năng xem kết quả online theo option bổ sung

![](https://i.vgy.me/Apx7iZ.png)

## [v.3.26.0103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32601030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Xuất Excel theo lưới bị ký tự lỗi của XML 
![](https://images-worker.tlt14.workers.dev/i/019b82f9-94fb-7cd7-8a81-ac47fcdc2e7a)
![](https://images-worker.tlt15.workers.dev/i/019b82f9-76eb-7aa6-a748-06a4bbb34173)

## [v.3.25.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng bổ sung chỉ số chuẩn đoán hình ảnh đối với XML4 (BV Thạnh Trị)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/585
- 📗: Bổ sung cột theo mô tả [CAU_HINH_CHI_SO_XML4_CHO_CDHA.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/CAU_HINH_CHI_SO_XML4_CHO_CDHA.md)
- 📕: Bổ sung dữ liệu ma_chi_so và ten_chi_so khi thêm và chỉnh mô tả bệnh lý để sử dụng cho XML4

![](https://i.vgy.me/5WYvPK.png)

## [v.3.25.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512151-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Bổ sung parameters.chuthichchidinh trên mẫu thiết kế Phiếu chỉ định CLS và Phiếu trả kết quả Chẩn đoán hình ảnh XQ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/601

![](https://files.catbox.moe/9n1upd.png)
![](https://files.catbox.moe/4c41s6.png)

## [v.3.25.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512150-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Bổ sung parameters.chuthichchidinh trên mẫu thiết kế Phiếu chỉ định CLS và Phiếu trả kết quả Chẩn đoán hình ảnh XQ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/601

![](https://files.catbox.moe/9n1upd.png)
![](https://files.catbox.moe/4c41s6.png)

## [v.3.25.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512090-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Gọi xoá pdf kết quả khi huỷ kết quả CDHA, bổ sung thông báo để xác nhận huỷ kết quả

![](https://files.catbox.moe/dexh86.png)

## [v.3.25.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512080-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28

- Cập nhật bổ sung thư viện Xoá pdf khi huỷ kết quả

![](https://files.catbox.moe/5mp15l.png)

- 🐛: Lỗi - Diagnose: PK Đông Tây: Lỗi mất hình ảnh phiếu kết quả CLS
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/653

![](https://files.catbox.moe/vcsvgi.gif)

## [v.3.25.1205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512051-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28

- 📗: Bổ sung cột theo mô tả [MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KET%20QUA%20CLS%20ONLINE/MO_TA_XEM_KET_QUA_CLS_ONLINE_QRCODE.md)
- Gọi cập nhật uuid file pdf vào dữ liệu
- Xoá pdf khi huỷ kết quả 

![](https://files.catbox.moe/5mp15l.png)

## [v.3.25.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512050-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung kiểm soát Số phút tối đa (XML03.NGAY_TH_YL đến XML03.NGAY_KQ) người bệnh BHYT thuộc kho TT, PT, HA, CN.
![](https://lh3.googleusercontent.com/pw/AP1GczOhhYlBQ8PQqECgMqDQIjIf0Qash9VcRRfCt7HwPPdWgXBjUohBdf5I-p0Gl3cmWNYkXhsDcAULbPQPqt2V1PkE2wB6NI4Q18trE9NQ2wIjPjy17SoqcjM1r4RXpnweSFzZqWuqUjbLgO8y0YtjQdRw=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPhhuIecNC4EeKI9b75CoiENVK4U6jjmXEqJ19QlEqUDEGiK6VQLvWRA1n9V5XRmj5CRW_e5YoBJXFANDvae2EY7nc1kCvu4pNaYbpq0z1oOIKtdgtDHnIZSFLGG2cgCu2-lfNHC43l3Uq_TJ5qG7fl=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/590

## [v.3.25.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: PK Đông Tây: Lỗi mất hình ảnh phiếu kết quả CLS
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/653
- 📕: bỏ code dư set lại giá trị cho dtMota khi xem kết quả gây ra lỗi tại các form trả kết quả CDHA

![](https://files.catbox.moe/xc2uhj.png)

## [v.3.25.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: PK Đông Tây: Lỗi mất hình ảnh phiếu kết quả CLS
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/653
- 📕: Thể hiện lỗi chi tiết cho form Siêu âm PK Đông Tây

## [v.3.25.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512020-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Điều chỉnh sinh ra UUID bệnh nhân để gán vào QRCode xem kết quả CLS online không dựa vào ngaykcb

![](https://files.catbox.moe/5olho4.png)

## [v.3.25.1201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32512010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose chức năng trả kết quả cls ghi nhận không đúng mô tả bệnh lý (BV Thạnh Trị)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/625

- 📕: Kiểm tra lấy mô tả bệnh lý theo đúng mã bệnh lý.

![](https://files.catbox.moe/qjxy1i.gif)

## [v.3.25.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511280-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Cập nhật thư viện xử lý lại khi sinh QRCode xem kết quả online

![](https://files.catbox.moe/vv9co5.png)

## [v.3.25.1127.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511272-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511272-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511272-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Thay đổi xử lý metadata cho file PDF

## [v.3.25.1127.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511271-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Tạo QRCode và lưu kết quả để quét xem kết quả trên web

![](https://files.catbox.moe/y3n5n1.gif)
![](https://files.catbox.moe/0liub8.png)
![](https://files.catbox.moe/wr8zm4.png)

## [v.3.25.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511270-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cảnh báo sai thời gian thực hiện y lệnh theo nhân viên.
![](https://lh3.googleusercontent.com/pw/AP1GczOSCbmAljaItfBED40c9AP0EbccjG74eqcbEzfPciOBIb4_dQhLOhKjYWtu_Ymmupcsvbeg5oXHajwwcIRyGEi3VbMVX0oU-xLOD71QwzKHR-dAoyuYPRwR-Hvb1CvJ3XYpNRGnCGaQehhv_mdjcPDz=w1661-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/568

## [v.3.25.1124.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory Bổ sung para đối với mẫu kết quả KSK Hợp đồng (BV Cái răng)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/578

![](https://files.catbox.moe/zzu593.png)

![](https://files.catbox.moe/7cgowy.png)

## [v.3.25.1122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511220-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hàm kiểm tra thời gian thực hiện y lệnh bệnh nhân theo mô tả [CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMtlkKhg4hEuOsfn2oEz6wZ7liwAGRNozr3ztEBe8FpoY8X91rMcP11kI3BeqyEYrFgJXsOpQtlaupc1RMI0ULI2F8RmRfR-gjyoRvNTBHIWEiUkJtNtYlyzIcsM5PA-eLbdhclHS5SXq60dEzYaufp=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/515

## [v.3.25.1121.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511211-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hàm kiểm tra thời gian thực hiện y lệnh bệnh nhân theo mô tả [CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMtlkKhg4hEuOsfn2oEz6wZ7liwAGRNozr3ztEBe8FpoY8X91rMcP11kI3BeqyEYrFgJXsOpQtlaupc1RMI0ULI2F8RmRfR-gjyoRvNTBHIWEiUkJtNtYlyzIcsM5PA-eLbdhclHS5SXq60dEzYaufp=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/515

## [v.3.25.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hàm kiểm tra thời gian thực hiện y lệnh/đọc kết quả theo tài khoản nhân viên thực hiện y lệnh/đọc kết quả theo mô tả [CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-ket-qua-doi-voi-nhan-vien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-ket-qua-doi-voi-nhan-vien.md) khi tham số cls.thoigianthuchien.nhanvien (canhbao:1) và chọn [Bỏ qua].
![](https://lh3.googleusercontent.com/pw/AP1GczMiY2y9W7MrtxmFO2KVIdUjLA0s5HMz6Fj5qninmCx7LDNeUML38tPhiZm2tIos-URrepMTXCkik8JT9bXyaAsOYfxognOhcTbIz36Fbgmk49mjkNDRWR-e_EuFDvL8fjYkbDW5gFtlPcy-2qqJvpim=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOOFNgGhPb5zZgE3tYEFwqdF_-Di777gMQrDlw4ksI5FV3DdtuzL_y31SJYD2ZhLX33AuF5ORfzJ351sowWFu89vCun-dboDT_rfs-Fv2qOJ_9zmKH3Qd0ANCmcB2qzOUAH1Pr39ihJ5pgYco1IQsYh=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/568

## [v.3.25.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Bổ sung chức năng cảnh báo ngày thực hiện y lệnh/ngày kết quả theo nhân viên thực hiện y lệnh/người đọc kết quả theo mô tả [CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-ket-qua-doi-voi-nhan-vien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-ket-qua-doi-voi-nhan-vien.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMGLHSDkNfKqGGEMyPeY8xkb6IkjZCvN6bXvH2T-hqY6WIgyYpI_VqjseuBSYYrhP3vNQsCkz7qQraNJPtFwDX3A8zDu5bZBeJon4lWblC6aBb6clJZ6bfJl0VeqIjavEZ-gaWxjWAUXCGxoayJ8j56=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN0S0kKKTMGWoxrdFjZQ6n31RbzO-UMSoyf0Kl5-P8tTEZHM6ZX6xeUCYlw9igDQlQq9umUff2WZawyrLpX_sGNVf6nhqbeq4hSOSYhKJ0yIKRxR0wcqd2496-pgUO_y-p1dx5qRGyBiI3zkfqFE3pL=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPD0aEvEyeqsDCl6O-sfmJTnEdqrQ3ajJfPtMebfdwr1xr5LhoHtVdTKEBVl8APtIq4SihhcDd98QRef5o67ykn4FI1IZ8K7UzFzldqv-OHKrtwel8pF4TUKGkrEJ75qhQ20GS3grINQKxbWi6AtEuc=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMuALRqQ_9HJQ9rk0yn2jVgv4WmVyc7rz-a7AmrThkkYRZvxnPdxjbo4KGlSA7LICu4YPfpFU_GuZrVXLWmeHvT-IRU4TEsZaXxS0TaKbt_MBuZBFwZvAwC8kGVNNFla6lkkwG9viR0demzkh1ztypJ=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/568

## [v.3.25.1119.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511191-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thực hiện bổ sung các hàm kiểm tra ngày thực hiện y lệnh theo mô tả: [CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPszMYpCxAoL5gup4a0Rc6FZwL4wxSUgzol9YsEbPYC1ZNxGf61g7zUU3EMHGLnLG3sow3oK_MUtedfhFqzecOoBnUwnbsC0J3lbWwHS7hblwXwCd41HKMgqRuExIbKJ4i2RkeO4EfU8efSuxVougcS=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPNMXtiUSjeHCuuarKBv4Gpa1pZsk5kZhF25uHsxmswCkDaAu74LzcZ-aCEZlE-a20HGpiQsTKj5lIysaoR5hhmYULHIn_owMceb6ZInLWGGbnLtfm1uUL5L-WgD7QPC_r0RcyW-qQ0bAmtzxfHGpsB=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/515

## [v.3.25.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thực hiện bổ sung các hàm kiểm tra ngày thực hiện y lệnh theo mô tả: [CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Thoi-gian-thuc-hien-y-lenh-CDHA-TDCN-TT-PT.md).
![](https://lh3.googleusercontent.com/pw/AP1GczODrbNQSXvBET_HfenR7eYEysj4gKr0fYCDYYVRrJfvnE8UXN1KaD6xqJXlktSzbdQDc9GK-SEYNEJj6jrEPPJyzPQivPoR2m3b1usKS6TQoSuspMlFck0U727AgtKnNbqr9vmI0-t_yX6WxTzDOfm1=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczM-CCsL_GxktSSu02NG0YRA3YOCNcmQeZFzYXuvhtK0jJT8AeY1gmgWXwc2ktd2zHmLoTc0GHwuvHXBqb60gmfI8YynQ6NFmxXYZ7I1CqRcM8fc6t-IFw1JDTFb-GxJwkuPI76UvaDTj4wRNjdRvaAP=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/515

## [v.3.25.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose chức năng trả kết quả cls ghi nhận không đúng mô tả bệnh lý (BV Thạnh Trị)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/625
- 📕: Chặn không cho nhập ký tự nháy đơn hoặc nháy đôi vào mã bệnh lý, ràng buộc Mabl phải hợp lệ khi lưu kết quả.

![](https://files.catbox.moe/p0px0f.png)

## [v.3.25.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagonose Tài khoản không có chữ ký số vào xem kết quả không view được phiếu kết quả mà in ra luôn
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/618

![](https://files.catbox.moe/79nxnj.png)
![](https://files.catbox.moe/2v9a0l.png)

## [v.3.25.1106.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511062-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Diagnose: Hiệu chỉnh sql để lấy danh sách mã máy - LOI - dh-issue- #610
- 🐛:  ***Xử lý mặc định null là còn sử dụng đối với danh mục mã máy.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/06/DESKTOP-2FLMTI6-explorer-2025-11-06-15h31p35.296.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/610#issuecomment-18487

## [v.3.25.1106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511061-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Diagnose: Hiệu chỉnh sql để lấy danh sách mã máy - LOI - dh-issue- #610
- 🐛:  ***Xử lý mặc định null là còn sử dụng đối với danh mục mã máy.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/06/DESKTOP-2FLMTI6-explorer-2025-11-06-15h31p35.296.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/610#issuecomment-18487

## [v.3.25.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511060-NasDHSolutions.json)</sup></sup></sub>
✨: Yêu cầu - Diagnose: Load thời gian thực hiện y lệnh theo thời gian bắt đầu gửi từ PACS
☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/551
📕: Thử nghiệm bổ sung lấy giá trị ngày thực hiện y lệnh từ obr-7 từ chuỗi hl7 trả về BV YHCT

## [v.3.25.1105.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Rà soát cách kiểm soát hạn triển khai các phân hệ Diagnose, Laboratory

## [v.3.25.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung bắt key theo private code đối với chức năng gọi Led bằng Diagnose
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-explorer-2025-11-05-08h09p43.535.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-explorer-2025-11-05-08h09p16.173.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-sidekick-2025-11-05-08h08p52.385.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/05/DESKTOP-2FLMTI6-explorer-2025-11-05-08h08p06.757.png)

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose chưa Ký số được Kết quả Siêu âm Tim
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/593

![](https://files.catbox.moe/j1wef1.png)

## [v.3.25.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Điều chỉnh ngày kết quả trên các sổ kết quả khớp với ngày kết quả của xuất XML4750/XML3176.
![](https://lh3.googleusercontent.com/pw/AP1GczOa2oYrlGMrT6lxzTnniAgA_wjUsnUvOCOaDTj51LLzwcUwZVexOKn04xYOUswAcDGODsxJgYReVTdnSX1m8ptHl8qdO4kcAiXqCWbx1vaB4WLnD05mv_nkfB2zg2MmYlu7taz9fKNlNRs2swyg_5D_=w1581-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMA-m-3xDmrNC74DBGgab4bZA3Zrafz9RYywtp_o2rNfOqmTTG1J4DxPYn_vtR1U4sQzfKcpD-qbNrH6wiLOSKaLr6ANMxr5vIDaHdmwCRNe-f96n8c_uGCfq3P99n0d15MTJhBnEPlkOQ2b6DOEr3w=w1588-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/68

## [v.3.25.1020.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510202-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510202-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510202-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose Phiếu kết quả XQuang không hiển thị mô tả bệnh lý
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/581

![](https://files.catbox.moe/r844xu.png)

## [v.3.25.1020.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510201-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lấy sai loại phiếu khi ký số Nội soi
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

![](https://files.catbox.moe/gzy95b.png)

## [v.3.25.1020.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phiếu đo mật độ xương chưa cấu hình ký số
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/55

- Fix lỗi sai mã phiếu khi ký số kết quả CT, Fix lấy sai thông tin CLS khi chuyển XML đưa vào ký số EMR

![](https://files.catbox.moe/hia4jx.png)

- Bổ sung thêm ký số đối với các CLS có cấu hình Đo loãng xương

![](https://files.catbox.moe/3vpgvy.png)

![](https://files.catbox.moe/mzie6o.png)

## [v.3.25.1015.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510151-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không hiển thị Nút Kết quả khi chọn CLS đã thực hiện
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/50

![](https://files.catbox.moe/a2jsp9.png)

## [v.3.25.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không view được kết quả từ EMR
- ☑: Cập nhật module nhận kết quả chẩn đoán hình ảnh

![](https://files.catbox.moe/ueh0xt.png)

## [v.3.25.1009.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510091-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Hủy ký số sau khi vừa ký số xong báo lỗi không thể hủy dữ liệu của người khác ký
![](https://i.vgy.me/vNspDf.gif)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/44

## [v.3.25.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- ✨: Tách chức năng xem kết quả từ EMR và ký số softdream ra riêng 2 button.
![](https://i.vgy.me/UWNWAk.png)
- 🐛: Fix lỗi ký số softdream - Chưa trả kết quả được XQuang thường và XQuang Kỹ thuật số.
![](https://i.vgy.me/driEcx.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.1008.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510082-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi function ViewFileKySoEMR - lỗi khi ấn xem kết quả trên diagnose
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.1008.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510081-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi function ViewFileKySoEMR - lỗi khi ấn xem kết quả trên diagnose
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cải tiến tốc độ thao tác lưu khi thực hiện chẩn đoán hình ảnh/thăm dò chức năng.
[Xem chi tiết Video](https://gofile.me/78TQg/8GyTw2FHj)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/487

## [v.3.25.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Cập nhật tham số ha.ketluan = 2 bắt kết luận không được để trống cho tất cả đối tượng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/482

- Bắt buộc nhập kết luận hoặc cảnh báo bỏ trống kết luận nếu CLS có thanh BHYT không phân biệt theo đối tượng theo tham số ha.ketluan

![](https://i.vgy.me/Hq3ZEx.png)

## [v.3.25.1003.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510032-NasDHSolutions.json)</sup></sup></sub>
- 🐛: fix lỗi không hiển thị được chữ ký
![](https://i.vgy.me/T1ZJS7.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/536

## [v.3.25.1003.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510031-NasDHSolutions.json)</sup></sup></sub>
- 🐛: fix lỗi không hiển thị được chữ ký
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/536

## [v.3.25.1003.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chưa ký số được phiếu XQuang
- 🐛: Tài khoản Bác sĩ A trả kết quả có ký số thành công, Lấy tài khoản BS B có ký số vào xem kết quả thì phiếu kết quả hiển thị chữ ký số BS B nên sai.
![](https://i.vgy.me/AEvaRu.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/536

## [v.3.25.1001.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32510010-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose Tài khoản không ký số vào xem kết quả Chẩn đoán hình ảnh của bác sĩ có chữ ký số trả báo lỗi
![](https://i.vgy.me/jRAATJ.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/536

## [v.3.25.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509300-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose Tài khoản không ký số vào xem kết quả Chẩn đoán hình ảnh của bác sĩ có chữ ký số trả báo lỗi
![](https://i.vgy.me/jRAATJ.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/536

## [v.3.25.0925.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509252-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung thông tin mô tả hình ảnh vào Json gửi ký số kết quả CĐHA
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

![](https://i.vgy.me/y27S6G.png)

## [v.3.25.0925.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509251-NasDHSolutions.json)</sup></sup></sub>
- ✨: DHS - Bổ sung mẫu Monitor sản khoa, bổ sung ký số cho CT và MRI
- 🐛: Fix lỗi không ký số được đối với CLS cấu hình mã loai = MO và truyền sai manv vào SigntoryCode
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/32
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

- Bổ sung ký số cho CT và MRI 
![](https://i.vgy.me/qWPVRl.png)

![](https://i.vgy.me/HxJ9og.png)

- Fix lấy sai thông tin SigntoryCode khi ký số và huỷ ký số EMR

![](https://i.vgy.me/ejqgK2.png)

![](https://i.vgy.me/XfPPuT.png)

- Fix không ký số Đo loãng xương cấu hình maloai = MO

![](https://i.vgy.me/y8bZ1R.png)

## [v.3.25.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng ngưng sử dụng mã máy thực hiện cls (BV Thanh Bình)
- ✨: Khi load danh sách máy thực hiện CLS thêm điều kiện xoa = 0.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/448

## [v.3.25.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thêm hình ảnh chuyển thành base64 truyền vào ký số EMR - build lại
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

![](https://i.vgy.me/nWUm2U.png)

## [v.3.25.0922.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung xử lý chuyển hình ảnh sang Base64 add vào Json Ký số EMR tại ClsHinhAnh
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

- Thêm thông tin PCReqDltVoucherNo.
- Thêm thông tin UOMName.
- Đổi định dạng NgayChiDinh,NgayThucHien, NgayKetQua sang yyyy-MM-dd HH24:mm:ss
- Nếu có hình ảnh kết quả sẽ chuyển thành Base64 với IMAGE thứ tự tăng dần.

![](https://i.vgy.me/PkqD0h.png)

![](https://i.vgy.me/GcBv39.png)

## [v.3.25.0919.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509191-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- ✨: Fix lỗi - khi in ký số EMR thì lable ##{S1}##,##{S2}## đổi sang màu trắng nhưng khi in thường thì vẫn là màu đen
![](https://i.vgy.me/DFRtqy.gif)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0919.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thử nghiệm Bổ sung thông tin XML để ký số EMR
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

![](https://i.vgy.me/lPnpqd.png)

## [v.3.25.0917.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- ✨: Thêm thông báo khi không tìm thấy loại phiếu
![](https://i.vgy.me/3IaLuP.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0917.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi kết quả XQuang
	- Cập nhật
	![](https://i.vgy.me/THx1lg.png)
	![](https://i.vgy.me/YAdeCC.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/519

## [v.3.25.0916.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509161-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diangose: Tài khoản bác sĩ không có đăng ký Chữ ký số trả kết quả báo lỗi #519
	- Cập nhật: kiểm tra và cập nhật script

	![](https://i.vgy.me/SNCzne.png)
	![](https://i.vgy.me/5uwVVB.png)
	![](https://i.vgy.me/RukfzX.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/519
<<<<<<< HEAD

## [v.3.25.0916.0]()
- 🐛: Lỗi - Diangose: Tài khoản bác sĩ không có đăng ký Chữ ký số trả kết quả báo lỗi #519
	- Cập nhật:
	![](https://i.vgy.me/5uwVVB.png)
	![](https://i.vgy.me/RukfzX.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/519
=======

## [v.3.25.0915.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- 🐛: Fix lỗi khi in ký số EMR, phần lable đặt chữ ký chưa đổ sang màu trắng
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0915.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
- 🐛: Fix lỗi ký số EMR - phát sinh lỗi khi update lại xmlreport
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0915.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: HIS hiển thị thiếu thông tin CLS Chẩn đoán hình ảnh
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/16
- 📕: Xử lý nếu nhận kết quả từ EMR `api = 1` và `filePath != ''` thì view kết quả từ EMR tại DH.ReportCLS.KetQua.HA.ClsHinhAnh.Preview()

![](https://i.vgy.me/kLjcNe.png)

![](https://i.vgy.me/vB93XT.png)

![](https://i.vgy.me/bae1G6.png)

## [v.3.25.0914.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bệnh án điện tử tích hợp với DHS #5
	- Tích hợp ký số:
	- XQ:
	![](https://i.vgy.me/SF5beo.png)

	- Siêu âm:
	![](https://i.vgy.me/ZKsWAc.png)

	- Điện tim:
	![](https://i.vgy.me/6TD5GM.png)

	- Nội soi
	![](https://i.vgy.me/VBKJQn.png)

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/5

## [v.3.25.0911.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Diagnose: Bổ sung chức năng xuất file excel Danh mục bệnh lý. #417
	- Cập nhật: build lại
	
	![](https://i.vgy.me/zH4eF9.png)
	![](https://i.vgy.me/OOnGpV.png)
	![](https://i.vgy.me/Xo22hm.png)
	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/417

## [v.3.25.0910.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509101-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Diagnose: Bổ sung chức năng xuất file excel Danh mục bệnh lý. #417
	- Cập nhật:
	
	![](https://i.vgy.me/zH4eF9.png)
	![](https://i.vgy.me/OOnGpV.png)
	![](https://i.vgy.me/Xo22hm.png)
	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/417
<<<<<<< HEAD

## [v.3.25.0910.0]()
- 🐛: Yêu cầu - Diagnose: Bổ sung chức năng xuất file excel Danh mục bệnh lý. #417
	- Cập nhật:
	
	![](https://i.vgy.me/zH4eF9.png)
	![](https://i.vgy.me/OOnGpV.png)
	![](https://i.vgy.me/Xo22hm.png)
	
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/417
=======

## [v.3.25.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module liên quan hoàn thiện Chữ ký số theo cách mới
- ✨: Bổ sung ký số Phiếu Kết quả XQuang 
![](https://i.vgy.me/DWOnCK.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/436

## [v.3.25.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32509080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Các module liên quan hoàn thiện Chữ ký số theo cách mới
![](https://i.vgy.me/uPoIzU.png)
![](https://i.vgy.me/jvWZa2.png)
![](https://i.vgy.me/8G6Uif.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/436

## [v.3.25.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508200-NasDHSolutions.json)</sup></sup></sub>
	- Fix lỗi:
	  
	  + Không check xóa thư mục
	  ![](https://i.vgy.me/lwsS9g.png)
	  
	  + Fix Có cấu hình xóa thư mục chứa hình --> không xóa được hình
	  + Không cảnh báo chọn nhiều hơn 2 hình: đàn hồi gan
	   ![](https://i.vgy.me/jRIK91.png)
	   ![](https://i.vgy.me/nqlkEU.png)
	   ![](https://i.vgy.me/AJXx7a.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176

## [v.3.25.0819.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508191-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose ghi nhật ký message chuẩn HL7 khi gửi chỉ định PACS báo không thành công #385
	- Cập nhật:
		- Ghi log tất cả thao tác lỗi khi gửi dữ liệu sang PACS
		- Folder: Log
		- Mỗi ngày ghi 1 file

		![](https://i.vgy.me/JlTn70.png)
		![](https://i.vgy.me/OMLGJ5.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/385
<<<<<<< HEAD

## [v.3.25.0819.0]()
- ✨: Yêu cầu - Diagnose ghi nhật ký message chuẩn HL7 khi gửi chỉ định PACS báo không thành công #385
	- Cập nhật:
		- Ghi log tất cả thao tác lỗi khi gửi dữ liệu sang PACS
		- Folder: Log
		- Mỗi ngày ghi 1 file

		![](https://i.vgy.me/JlTn70.png)
		![](https://i.vgy.me/OMLGJ5.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/385
=======

## [v.3.25.0818.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508180-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung thao tác hỗ trợ kết nối PACS Savina (tại BV YHCT Cần Thơ). Lấy bổ sung lời dặn.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/422

## [v.3.25.0815.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32508150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose: Không chỉnh được kết quả CLS điện tim, điện não, lưu huyết đồ (tham số chukydtdn = 2)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/444

![](https://i.vgy.me/LUJZCv.gif)

## [v.3.25.0730.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507301-NasDHSolutions.json)</sup></sup></sub>

- ✨: Yêu cầu - Bổ sung chức năng [Tra cứu lịch sử CĐHA/TDCN] #387
![](https://lh3.googleusercontent.com/pw/AP1GczOvF9VGgbCTvC2yLI7si7AVyIv59VeqMyLFSyI_KYwwShInTLoB9kvduQxI25TvrHo6YApf_CxXTozkcvvzEgaFYmxCcDEStq2U_F_R7Bn3NUy0JWisjbc2swqS9ybCSk9G5mwtXOSJk6LFu17GcbQe=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/387

## [v.3.25.0730.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507300-NasDHSolutions.json)</sup></sup></sub>

- ✨: Yêu cầu - Bổ sung chức năng [Tra cứu lịch sử CĐHA/TDCN] #387
![](https://lh3.googleusercontent.com/pw/AP1GczOSjOukJmQCt2PkuFyRCmTLZLMEsRnSFODugUoq4IH2Y2GlAQ_2J7a-VwQi1bdZtWJSDQzzbrLO1sHZc1Gi6uNpdncSDkUVo6KxNyz3X7V8e501zsZgQ1L2gz_4KDOSKU6X-7rCRWDeWqQbtq5gH2Kz=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNxYhXz82kCoskWWoGSoMCNxh7C2-hd6KFuVVsyF4-Xw4Fi0Z5n0RgCj3CefieqPT28p7TMWMsWJxNqq3tvzTHhIir9LbMioFudc6yDU_zw7lN-OJ_K5owmkYmXCtAP4o1sNwL0fabIhIKCP4d9ADYj=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/387

## [v.3.25.0728.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507281-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung thao tác hỗ trợ kết nối PACS Savina (tại BV YHCT Cần Thơ). Sửa lỗi click lấy kết quả từ PACS.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/374

## [v.3.25.0728.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Yêu cầu - Thực hiện kết nối PACS với đối tác Savina - BV YHCT Cần Thơ #374
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/374

## [v.3.25.0714.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507140-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - DIAGNOSE - Lưu kết quả chậm
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/293

- Thay đổi xử lý nếu tham số cks.ketquacls = 0 thì bỏ qua bước kiểm tra chữ ký qua API để tối ưu thời gian lưu kết quả

![](https://live.staticflickr.com/65535/54653258211_4dfcb0ef8e_b.jpg)

## [v.3.25.0710.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tự thiết kế một số mẫu đối với Thông tư số 32/2023/TT-BYT. #176
	- Cập nhật:
		- Fix Cấu hình số 6. Siêu âm đàn hồi gan, không check cấu hình Sử dụng capture trực tiếp từ chương trình nhưng khi vào form chụp hình lại load chức năng chụp hình trực tiếp từ máy tính, chứ không mở form chọn hình như các CLS khác không có cấu hình đàn hồi gan
		![](https://i.vgy.me/1aaas3.png)

		- Fix lỗi Khi cấu hình số 3. Siêu âm tim kết quả in ngang A4, 2 ảnh, nhập đầu đủ hết tất cả các chỉ số, nhưng có 1 vài chỉ số không load được lên trang kết quả.
		![](https://i.vgy.me/0D4BRA.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176

## [v.3.25.0707.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507071-NasDHSolutions.json)</sup></sup></sub>

- ✨: YÊU CẦU - DIAGNOSE - Trả kết quả CLS Thu phí chỉ định cho đối tượng BHYT không bắt/áp dụng với 3 tham số ha.sophut...
![](https://lh3.googleusercontent.com/pw/AP1GczM4LtBJREHp0McqkQBbMBLiX_S8FeVPCiILgIyB0l90Q1iNYG7WuaDj2XUAvG9R6rbdZsSmIFYO5jkSy2yBAidDDKs_ukXydNOiEriyKNMKsHE3DgnmAgwXCJ_CjzHBvb_MR_zmzYQOHxXeKTvQGd8E=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/321

## [v.3.25.0707.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32507070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tự thiết kế một số mẫu đối với Thông tư số 32/2023/TT-BYT. #176
	- Cập nhật:
	- Trường hợp cấu hình số 3. Siêu âm tim kết quả in ngang A4, 2 ảnh: Có chọn hình, nhưng phiếu kết quả cũng không hiển thị được ảnh
	![](https://i.vgy.me/qKdIqc.png)

	- Đối với cấu hình số 5. 4 ảnh in ở trang thứ 2 A4 vẫn còn lỗi không chọn được 4 hình.	
	![](https://i.vgy.me/5LmjAv.png)
	![](https://i.vgy.me/FToUEY.png)

	- Đàn hồi gan:
	![](https://i.vgy.me/Xitmn4.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176

## [v.3.25.0630.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506301-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Đông Tây: Diagnose không chỉnh được kết quả CLS cũ #352	
	- Cập nhật thêm 1 số form, cận lâm sạng, theo từng loại Đo mật độ xương, nội soi tai mũi họng, XQuang, điện tim, lưu huyết não, điện não,...
	P/s: fix theo form, theo cận lâm sàng báo lỗi. Còn khi test lại cls khác, form khác là do báo lỗi không đầy đủ, không phải do lỗi phát sinh	
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/352
<<<<<<< HEAD

## [v.3.25.0630.0]()
- 🐛: Lỗi - PK Đông Tây: Diagnose không chỉnh được kết quả CLS cũ #352	
	- Cập nhật thêm 1 số form, cận lâm sạng, theo từng loại Đo mật độ xương, nội soi tai mũi họng, XQuang, điện tim, lưu huyết não, điện não,...
	P/s: fix theo form, theo cận lâm sàng báo lỗi. Còn khi test lại cls khác, form khác là do báo lỗi không đầy đủ, không phải do lỗi phát sinh	
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/352
=======

## [v.3.25.0625.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506252-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi - Diagnose: Không lưu được kết quả CLS (phần mềm báo ngày kết quả phải lớn hơn ngày kết quả trước đó). Sửa lỗi ngày kết quả lấy sai khi tham số ha.gioketqua = 1.
![](https://lh3.googleusercontent.com/pw/AP1GczO82U_LEVxd5KSGwB3zkfn_pO3RstspKUKFQNX9EYIwu1ti4wWzExEa6Iugrk2Qof0DSdGBsI0v7ELOlPIO7PaHTmb8kXioe_zTy5jCIiYJfV4JGHtOi7z0sQFQ_W9e9ZfA3RpDzD9K-wrEPHBhYMKp=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/389

## [v.3.25.0625.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506251-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi - Diagnose: Không lưu được kết quả CLS (phần mềm báo ngày kết quả phải lớn hơn ngày kết quả trước đó).
![](https://lh3.googleusercontent.com/pw/AP1GczO82U_LEVxd5KSGwB3zkfn_pO3RstspKUKFQNX9EYIwu1ti4wWzExEa6Iugrk2Qof0DSdGBsI0v7ELOlPIO7PaHTmb8kXioe_zTy5jCIiYJfV4JGHtOi7z0sQFQ_W9e9ZfA3RpDzD9K-wrEPHBhYMKp=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/389

## [v.3.25.0625.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506250-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi - Diagnose: Không lưu được kết quả CLS (phần mềm báo ngày kết quả phải lớn hơn ngày kết quả trước đó).
![](https://lh3.googleusercontent.com/pw/AP1GczN2ukgodDoXGD9aqZ4jaMdpRONtv-SJflrPgLAZRbrdtQSR7R-L7vpyLwZYlsJCY7dGaz4wKBaPzxl6-SHp1mds2iA3KDfBRCsAPN7S1Z7KpRTpSZ5fneGaBs9upe_8w7ibYEa-JZJOXmu1PVeCjzJW=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/389

## [v.3.25.0623.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - DIAGNOSE - Tham số ha.canhbaovuotthoigian =1 không cho lưu kết quả
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/360

- Fix lỗi kiểm tra sai theo tham số ha.sophut_thuchien_toithieu, không cấu hình trả về số phút = 0 vẫn kiểm tra 
- Nếu có cấu hình kiểm tra thì nguyên tắc thời gian thực hiện y lệnh của CLS sau phải cách tối thiếu số phút đã cấu hình so với ngày kết quả của CLS trước.

![](https://live.staticflickr.com/65535/54608812420_8ff74db677_b.jpg)
![](https://live.staticflickr.com/65535/54608525386_0bf30ea8da_b.jpg)

## [v.3.25.0623.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Tự thiết kế một số mẫu đối với Thông tư số 32/2023/TT-BYT. #176
	- Cập nhật:
		- Fix lỗi không hiển thị hết ảnh trong khung
		![](https://i.vgy.me/6nMERF.png)
		- Fix lỗi không hiển thị ảnh kết quả trang 2
		![](https://i.vgy.me/jmsBHu.png)
		- Fix lỗi không vào thiết kế được với tài khoảng đăng nhập là admin

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176

## [v.3.25.0620.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Đông Tây: Diagnose không chỉnh được kết quả CLS cũ #352
	- Fix: cảnh báo thời gian và cho người dùng lựa chọn có tiếp tục lưu hay không

	![](https://i.vgy.me/4BFtxx.png)
	![](https://i.vgy.me/Ghocqf.png)
	![](https://i.vgy.me/pCg34b.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/352

## [v.3.25.0617.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506170-NasDHSolutions.json)</sup></sup></sub>

- ✨: Ghi nhật ký thao tác Hủy PACS.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/324

## [v.3.25.0612.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tham số: cks.ketquacls: Sử dụng phiếu kết quả có chữ ký số bác sĩ (0: không sử dụng; 1: sử dụng).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0605.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật bổ sung mẫu 1 ảnh và 4 ảnh: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176
	- Cập nhật:
		- Fix lỗi lấy lộn tên bs chỉ định và bs trả kết quả

		![](https://img.upanh.tv/2025/06/05/DebugDiagnose_fzSXF0tMGl.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176

## [v.3.25.0605.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32506050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật bổ sung mẫu 1 ảnh và 4 ảnh: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176
	- Cập nhật:
		- Mở tất cả bệnh viện sử dụng
		- Bổ sung 2 mẫu siêu âm tim: 1 ảnh chung với kết quả và 4 ảnh in ở trang thứ 2

		- Mẫu 1 ảnh:
		![](https://img.upanh.tv/2025/06/05/AbeUBuqkfU.png)
		![](https://img.upanh.tv/2025/06/05/DebugDiagnose_4CgnnL60n1.png)

		- Mẫu 4 ảnh, 2 trang:
		![](https://img.upanh.tv/2025/06/05/DebugDiagnose_4CgnnL60n1.png)
		![](https://img.upanh.tv/2025/06/05/DebugDiagnose_qsLkIIFIBM.png)
		![](https://img.upanh.tv/2025/06/05/DebugDiagnose_KVWjZbMlrc.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176

## [v.3.25.0521.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Đông Hải: Diagnose Mẫu siêu âm tim và siêu âm đàn hồi gan lấy sai ngày kết quả khi xem lại kết quả trên form #299
	- Fix lỗi:
	- Siêu âm tim:
	![](https://i.ibb.co/0V9w4g8z/opera-h5-Yrr-Nwbwi.png)
	![](https://i.ibb.co/JRxPVrtc/n7douqzpv-C.png)

	- Đàn hồi gan:
	![](https://i.ibb.co/1krGnG9/opera-PBy-JYIc9hh.png)
	![](https://i.ibb.co/FLKF3x4G/Debug-Diagnose-j-KCvh-Ko-CQ6.png)


- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/299

## [v.3.25.0520.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505201-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tự thiết kế một số mẫu đối với Thông tư số 32/2023/TT-BYT. #176
	 ✅ Mẫu đã hoàn thành: Siêu âm tim, Đàn hồi gan
		1. Siêu âm tim:
		![](https://i.ibb.co/mVQdk7Zb/Debug-Diagnose-3aay-DEp-FGU.png)
		![](https://i.ibb.co/r2HCFkHk/Debug-Diagnose-Jkl-Owle7-Ws.png)

		2. Đàn hồi gan:
		![](https://i.ibb.co/DgvNbZfy/Debug-Diagnose-1-Fotoc-AAIg.png)
		![](https://i.ibb.co/jZWm4f8W/Debug-Diagnose-JAPajqp-O0-Y.png)

	  - Phạm vị áp dụng: Bệnh viện Quân Dân y tỉnh Đồng Tháp


- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176

## [v.3.25.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - PK Đông Tây: Diagnose không bắt số phút tối thiểu giữa 2 lần trả kết quả của người đọc kết quả khi tài khoản đăng nhập khác tài khoản đọc kết quả
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/301

- Fix lỗi sai mã NV đọc kết quả theo tham số chukydtdn khi kiểm tra số phút tối thiểu cho Điện tim, Điện não
![](https://i.ibb.co/3mscgcLz/f-Dxgp8-Dw5-F.png)
![](https://i.ibb.co/fVB5bVYt/y-Lmf-Hz4-Ac-C.png)

## [v.3.25.0519.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505193-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505193-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505193-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tự thiết kế một số mẫu đối với Thông tư số 32/2023/TT-BYT. #176
	 ✅ Mẫu đã hoàn thành: XQuang, Điện não, Lưu Huyết Não, Chức Năng Hô Hấp
		1. Xquang:
		![](https://ibb.co/Z6yC506C)
		![](https://ibb.co/W4J5Pmwt)

		2. Điện não:
		![](https://ibb.co/d08JsVkr)
		![](https://ibb.co/1Gtx8MPx)

		3. Lưu Huyết Não:
		![](https://ibb.co/gqDSwPH)
		![](https://ibb.co/Hf3kcY7N)

		4. Chức Năng Hô Hấp:
		![](https://ibb.co/C5T89xwH)
		![](https://i.ibb.co/q3NGDc5L/Debug-Diagnose-5-R35-ZZYGm-G.png)

	  ❌  Mẫu chưa hoàn thành, trễ hạn: Siêu âm tim, Đàn hồi gan

	  - Phạm vị áp dụng: Bệnh viện Quân Dân y tỉnh Đồng Tháp
	  - Cần nhóm triển khai hỗ trợ 1 bộ dữ liệu hoàn chỉnh cho các biểu mẫu trên để thuận tiện cho việc TEST

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/176
<<<<<<< HEAD

## [v.3.25.0519.2]()
- ✨: Yêu cầu - Tự thiết kế một số mẫu đối với Thông tư số 32 2023 TT-BYT. #176
	 ✅ Mẫu đã hoàn thành: XQuang, Điện não, Lưu Huyết Não, Chức Năng Hô Hấp
		1. Xquang:
		![](https://ibb.co/Z6yC506C)
		![](https://ibb.co/W4J5Pmwt)

		2. Điện não:
		![](https://ibb.co/d08JsVkr)
		![](https://ibb.co/1Gtx8MPx)

		3. Lưu Huyết Não:
		![](https://ibb.co/gqDSwPH)
		![](https://ibb.co/Hf3kcY7N)

		4. Chức Năng Hô Hấp:
		![](https://ibb.co/C5T89xwH)
		![](https://i.ibb.co/q3NGDc5L/Debug-Diagnose-5-R35-ZZYGm-G.png)

	  ❌  Mẫu chưa hoàn thành, trễ hạn: Siêu âm tim, Đàn hồi gan

	  - Phạm vị áp dụng: Bệnh viện Quân Dân y tỉnh Đồng Tháp
	  - Cần nhóm triển khai hỗ trợ 1 bộ dữ liệu hoàn chỉnh cho các biểu mẫu trên để thuận tiện cho việc TEST

## [v.3.25.0519.1]()
- ✨:Yêu cầu - Tự thiết kế một số mẫu đối với Thông tư số 32/2023/TT-BYT. #176
	 ✅ Mẫu đã hoàn thành: XQuang, Điện não, Lưu Huyết Não, Chức Năng Hô Hấp
		1. Xquang:
		![](https://ibb.co/Z6yC506C)
		![](https://ibb.co/W4J5Pmwt)

		2. Điện não:
		![](https://ibb.co/d08JsVkr)
		![](https://ibb.co/1Gtx8MPx)

		3. Lưu Huyết Não:
		![](https://ibb.co/gqDSwPH)
		![](https://ibb.co/Hf3kcY7N)

		4. Chức Năng Hô Hấp:
		![](https://ibb.co/C5T89xwH)
		![](https://i.ibb.co/q3NGDc5L/Debug-Diagnose-5-R35-ZZYGm-G.png)

	  ❌  Mẫu chưa hoàn thành, trễ hạn: Siêu âm tim, Đàn hồi gan

	  - Phạm vị áp dụng: Bệnh viện Quân Dân y tỉnh Đồng Tháp
	  - Cần nhóm triển khai hỗ trợ 1 bộ dữ liệu hoàn chỉnh cho các biểu mẫu trên để thuận tiện cho việc TEST

## [v.3.25.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ chẩn đoán hình ảnh: điều chỉnh cột [Ngày thực hiện] thành [Ngày đọc kết quả].
![](https://i.ibb.co/R4g7jgMc/image.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/240

## [v.3.25.0517.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505170-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sổ chẩn đoán hình ảnh bổ sung thêm cột Giờ thực hiện y lệnh và Người thực hiện Y Lệnh
![](https://i.postimg.cc/dVZ7mQRg/image.png)
![](https://i.postimg.cc/VvNvSzLG/image.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/240

## [v.3.25.0506.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32505060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mô tả thêm bắt thời gian thực hiện theo Kho CĐHA #22
	- Cập nhật:
		+ Nếu [Ngày thực hiện y lệnh đã chọn trên form] <= pskhamha.ngaycd (lấy max theo manv trả kết quả) => Cảnh báo và không cho lưu
		+ Chụp CT:
		![](https://i.imgur.com/KdFcrnT.png)
		![](https://i.imgur.com/Y5dKZQk.png)

		+ Siêu âm:
		![](https://i.imgur.com/SAYvfcR.png)

		+ Nếu [pskhamha.ngaycd + sophutthuchien] > [Ngày trả kết quả trên form] => Cảnh báo và không cho lưu
		+ Điện tim
		![](https://i.imgur.com/HlCqgkG.png)
		+ XQ:
		![](https://i.imgur.com/K3t1JlJ.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/22

## [v.3.25.0427.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504270-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi không gửi được kết quả CT và XQ sang hệ thống PACS (BV Tâm Phúc).
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0426.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Kết nối PACS Tâm Phúc. Hỗ trợ đẩy kết quả từ HIS => PACS. Thêm mới: đẩy khi status = 4; Hiệu chỉnh: đẩy khi status = 0.
![](https://i.imgur.com/juJyV0k.png)
- 🐛: Sửa lỗi phiếu XQ lỗi hiển thị mô tả (BV Tâm Phúc).
![](https://i.imgur.com/CpcLhGL.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0425.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504251-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ chuyển đổi nội dung HTML sang RTF các kết quả từ hệ thống PACS (BV Tâm Phúc).
![](https://i.imgur.com/HooVQH2.png)
![](https://i.imgur.com/Or90XUp.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0425.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504250-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi phiếu chụp CT không hiển thị được mô tả.
![](https://i.imgur.com/bfmP7Z5.png)
- ✨: Form thực hiện X-Quang và Chụp CT: Bổ sung nút load kết quả từ hệ thống PACS (BV Tâm Phúc).
![](https://i.imgur.com/LvcaSLK.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0424.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504241-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi siêu âm tim khi cấu hình siêu âm 1 ảnh chung với kết quả sẽ không ký số được.
![](https://i.imgur.com/e7Qdf56.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0424.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `Phiếu siêu âm tim (trang 2)` chưa ký số được.
![](https://i.imgur.com/K9X6qrS.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0422.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504222-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi form thực hiện Nội soi TMH khi tham số `ha.sudungmotabenhly = 3`.
![](https://i.imgur.com/EHeoSt5.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0422.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504221-NasDHSolutions.json)</sup></sup></sub>

- ✨: BV Tâm Phúc: Bổ sung chức năng lưu kết quả chụp CT gửi PACS theo trạng thái giống với XQ.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung áp dụng tham số `ha.sudungmotabenhly=3` đối với Chụp CT.
![](https://i.imgur.com/9RaaLZv.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0418.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504182-NasDHSolutions.json)</sup></sup></sub>
- ✨: PACS - Kết nối PACS (BV TÂM PHÚC) #6
	+ Cập nhật:
		- Gửi chỉ định theo mô tả:
		![](https://i.imgur.com/noZhkDI.png)
		Một số thao tác gửi:
		![](https://i.imgur.com/M7P51EH.gif)

		- Cập nhật chỉ định:
		+ XQ:
		![](https://i.imgur.com/zmyQKoI.png)
		![](https://i.imgur.com/pgSaLCi.png)

		+ CT:
		![](https://i.imgur.com/stj9XKS.png)

		Hệ thống PACS phản hồi khi nhận thông tin
		![](https://i.imgur.com/spoERCQ.png)
		![](https://i.imgur.com/eOkWkOS.png)

		+ Điện não:
		![](https://i.imgur.com/hRPG1WQ.png)
		![](https://i.imgur.com/ZlVvyly.png)

		+ Không hiển thị link sau khi thực hiện tác lưu kết quả

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0418.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504181-NasDHSolutions.json)</sup></sup></sub>
- ✨: update

## [v.3.25.0418.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504180-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ký số đối với các mẫu kết quả Chẩn đoán hình ảnh/Thăm dò chức năng.
![](https://i.imgur.com/3qXmOni.png)
![](https://i.imgur.com/bfmwrwi.png)
![](https://i.imgur.com/5Hu4B4W.png)
![](https://i.imgur.com/Ldd8DUQ.png)
![](https://i.imgur.com/c7At5JC.png)
![](https://i.imgur.com/SKgCO4g.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/66

## [v.3.25.0415.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504151-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Sổ chẩn đoán hình ảnh không thể hiện kết quả loại CLS chức năng hô hấp.
![](https://i.imgur.com/eL343F5.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/229

## [v.3.25.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Sổ chẩn đoán hình ảnh không thể hiện kết quả loại CLS chức năng hô hấp.
![](https://i.imgur.com/eL343F5.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/229

## [v.3.25.0409.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504093-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504093-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504093-NasDHSolutions.json)</sup></sup></sub>
- ✨: Kết nối PACS BV Tâm Phúc: Cập nhật gửi chỉ định và gửi kết quả sai trường chẩn đoán
	 
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0409.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504092-NasDHSolutions.json)</sup></sup></sub>

- ✨: Kết nối PACS BV Tâm Phúc: Bổ sung hàm lấy liên kết PatientPortalDirectLink tạo QRCode trên phiếu kết quả.
![](https://i.imgur.com/7mYHwJe.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/156

## [v.3.25.0409.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504091-NasDHSolutions.json)</sup></sup></sub>
- ✨: PACS - Kết nối PACS (BV TÂM PHÚC) #6
	- Cập nhật: BV Tâm Phúc lấy giá trị theo tham số khi kết nối PACS:
		+ ip_server_pacs
		+ ha.secret_key
		+ ha.server_link_viewer
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6
<<<<<<< HEAD

## [v.3.25.0409.0]()
- ✨: PACS - Kết nối PACS (BV TÂM PHÚC) #6
	- Cập nhật: BV Tâm Phúc lấy giá trị theo tham số khi kết nối PACS:
		+ ip_server_pacs
		+ ha.secret_key
		+ ha.server_link_viewer
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6
=======

## [v.3.25.0408.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - DIAGNOSE - Form trả kết quả nội soi nút Mở hình ảnh bấm vào không hiển thị form
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/211

![](https://i.imgur.com/LZXo20m.gif)

## [v.3.25.0407.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hiển thị kết quả `Phiếu XQ, Phiếu chụp CT` bổ sung `QRCode` từ `link viewer` ca chụp từ hệ thống PACS (Bệnh viện Tâm Phúc).
Phiếu X-Quang:
![](https://i.imgur.com/HryxIMU.png)

Phiếu Chụp CT:
![](https://i.imgur.com/21cOI3I.png)
![](https://i.imgur.com/CHwE19J.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/156

## [v.3.25.0406.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504060-NasDHSolutions.json)</sup></sup></sub>

- ✨: `Phiếu XQ, Phiếu chụp CT` bổ sung `QRCode` từ `link viewer` ca chụp từ hệ thống PACS (Bệnh viện Tâm Phúc).
Phiếu X-Quang:
![](https://i.imgur.com/6DbvFE8.png)

Phiếu Chụp CT:
![](https://i.imgur.com/21cOI3I.png)
![](https://i.imgur.com/CHwE19J.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/156

## [v.3.25.0404.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504042-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Gửi kết quả Xquang, City từ HIS sangPACS chưa được #203
	- Cập nhật: gửi kết quả mô tả và kết luận, có thể xuống dòng

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/203
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0404.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504041-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Gửi kết quả Xquang, City từ HIS sangPACS chưa được #203
	- Cập nhật: gửi chỉ định và kết quả với tiếng Việt có dấu (bản trước gửi không dấu)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/203
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0404.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Gửi kết quả Xquang, City từ HIS sangPACS chưa được #203
	- Cập nhật: gửi chỉ định và kết quả với tiếng Việt có dấu (bản trước gửi không dấu)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/203
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0403.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504031-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Gửi kết quả Xquang, City từ HIS sangPACS chưa được #203
	- Cập nhật:
		
		+ Khi lưu XQ mà chưa chụp bên PACS.
		![](https://i.imgur.com/XVvhLy6.gif)
		+ Lưu kết quả XQ, sau khi đã chụp bên PACS
		![](https://i.imgur.com/nNK4UAt.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/203
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6
<<<<<<< HEAD

## [v.3.25.0403.0]()
- 🐛: Lỗi: Gửi kết quả Xquang, City từ HIS sangPACS chưa được #203
	- Cập nhật:
		
		+ Khi lưu XQ mà chưa chụp bên PACS.
		![](https://i.imgur.com/XVvhLy6.gif)
		+ Lưu kết quả XQ, sau khi đã chụp bên PACS
		![](https://i.imgur.com/nNK4UAt.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/203
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6
=======

## [v.3.25.0402.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32504020-NasDHSolutions.json)</sup></sup></sub>

- ✨: Số chẩn đoán hình ảnh bổ sung cột `Tên phim` và `Số lượng`.
![](https://i.imgur.com/GaEjoSC.png)

- ✨: Báo cáo Sử dụng phim X-Quang => Theo tên bệnh nhân: bổ sung cột `Mã liên kết`, `Tên cận lâm sàng` và `Ngày chỉ định`.
![](https://i.imgur.com/yjJccfX.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/167

## [v.3.25.0326.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503261-NasDHSolutions.json)</sup></sup></sub>
- ✨: PACS - Kết nối PACS (BV TÂM PHÚC) #6
	+ Cập nhật:
	Đã TEST gửi và hủy dữ liệu:
	![](https://i.imgur.com/yxue5nA.jpeg)

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0326.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - DIAGNOSE - Hủy kết quả báo lỗi
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/179

![](https://i.imgur.com/L6eKVc3.gif)

## [v.3.25.0324.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose Trả kết quả Chức năng hô hấp (BV Lấp Vò)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/162

- Fix lỗi giao diện sai vị trí control Người thực hiện y lệnh
![](https://i.imgur.com/h4iqapn.png)

## [v.3.25.0322.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Cập nhật API kết nối PACS Bệnh viện Tâm Phúc #102
	 Fix lỗi: đã hủy gửi PACS, trên HIS vẫn chưa hủy
	 ![](https://i.imgur.com/IesblRM.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/102

## [v.3.25.0319.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Cập nhật API kết nối PACS Bệnh viện Tâm Phúc
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/102 

- Bổ sung kiểm tra kết quả và đưa vào mô tả bệnh lý và kết luận từ PACS nếu có 
- Mô tả bệnh lý áp dụng tham số ha.sudungmotabenhly = 0 và ha.sudungchitietmtbl = 0
![](https://i.imgur.com/6McIs4t.png)
![](https://i.imgur.com/0ZuEREy.gif)

## [v.3.25.0311.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503113-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503113-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503113-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng ghi nhận dữ liệu phân luồng kết quả theo tham số `phanluong.ketqua`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/109

## [v.3.25.0311.2]()

- ✨: Chức năng ghi nhận dữ liệu phân luồng kết quả theo tham số `phanluong.ketqua`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/109

## [v.3.25.0311.1]()

- ✨: Chức năng ghi nhận dữ liệu phân luồng kết quả theo tham số `phanluong.ketqua`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/109
<<<<<<< HEAD

## [v.3.25.0311.0]()

- ✨: Chức năng ghi nhận dữ liệu phân luồng kết quả theo tham số `phanluong.ketqua`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/109
=======

## [v.3.25.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32503100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Diagnose hỗ trợ chụp ảnh và trả kết quả cùng một Form
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/51

![](https://i.imgur.com/TUd6X5P.png)

![](https://i.imgur.com/HjzxlgJ.png)
<<<<<<< HEAD

## [v.3.25.0310.0]()
- ✨: Yêu cầu: Diagnose hỗ trợ chụp ảnh và trả kết quả cùng một Form
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/51

![](https://i.imgur.com/TUd6X5P.png)
![](https://i.imgur.com/HjzxlgJ.png)
=======

## [v.3.25.0228.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502285-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502285-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502285-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose trả kết quả điện tim (PK Sadec) #104
	Fix lỗi khi lưu lần 2:
	![](https://i.imgur.com/I39pFgj.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/104

## [v.3.25.0228.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502284-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502284-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502284-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose trả kết quả điện tim (PK Sadec) #104
	Fix lỗi khi lưu lần 2:
	![](https://i.imgur.com/I39pFgj.png)

## [v.3.25.0228.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502283-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502283-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502283-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose trả kết quả điện tim (PK Sadec) #104
	Fix lỗi khi lưu lần 2:
	![](https://i.imgur.com/I39pFgj.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/104

## [v.3.25.0228.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502282-NasDHSolutions.json)</sup></sup></sub>
- ✨: Update test đồng bộ dll

## [v.3.25.0228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Diagnose trả kết quả điện tim (PK Sadec) #104
	Fix lỗi khi lưu:
	![](https://i.imgur.com/mRtJyJV.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/104
<<<<<<< HEAD

## [v.3.25.0228.0]()
- 🐛: Lỗi - Diagnose trả kết quả điện tim (PK Sadec) #104
	Fix lỗi khi lưu:
	![](https://i.imgur.com/mRtJyJV.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/104
=======

## [v.3.25.0221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Form [Danh sách bệnh nhân] thực hiện cận lâm sàng không thể hiện được AssignCode đã gửi PACS.
![](https://i.imgur.com/MnrYYu8.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/85

## [v.3.25.0211.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502112-NasDHSolutions.json)</sup></sup></sub>
- ✨: PACS - Kết nối PACS (BV TÂM PHÚC) #6
		Cấu hình sử dụng PACS (BV Tâm Phúc)
			TEST:

			Server: 192.168.50.79
			Data: pacs_tamphuc
			Port: 5432

			- Cấu hình tham số:
			ip_server_pacs = http://115.78.238.215:8081

			- Cấp quyền sử dụng:
			![](https://i.imgur.com/drlC4xD.png)
			Lưu ý: không cấp quyền sẽ không thấy được chức năng

			- Gửi PACS:

			![](https://i.imgur.com/vdSLpt6.png)

			- Hủy gửi PACS:

			![](https://i.imgur.com/zlV3Q3K.png)

			- Xem kết quả từ PACS:

			![](https://i.imgur.com/hu3f3tx.png)
			![](https://i.imgur.com/hnHS9ud.png)

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6

## [v.3.25.0211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502111-NasDHSolutions.json)</sup></sup></sub>
- ✨: PACS - Kết nối PACS (BV TÂM PHÚC) #6
		Cấu hình sử dụng PACS (BV Tâm Phúc)
			TEST:

			Server: 192.168.50.79
			Data: pacs_tamphuc
			Port: 5432

			- Cấu hình tham số:
			ip_server_pacs = http://115.78.238.215:8081

			- Cấp quyền sử dụng:
			![](https://i.imgur.com/drlC4xD.png)
			Lưu ý: không cấp quyền sẽ không thấy được chức năng

			- Gửi PACS:

			![](https://i.imgur.com/vdSLpt6.png)

			- Hủy gửi PACS:

			![](https://i.imgur.com/zlV3Q3K.png)

			- Xem kết quả từ PACS:

			![](https://i.imgur.com/hu3f3tx.png)
			![](https://i.imgur.com/hnHS9ud.png)

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6
<<<<<<< HEAD

## [v.3.25.0211.0]()
- ✨: PACS - Kết nối PACS (BV TÂM PHÚC) #6
		Cấu hình sử dụng PACS (BV Tâm Phúc)
			TEST:

			Server: 192.168.50.79
			Data: pacs_tamphuc
			Port: 5432

			- Cấu hình tham số:
			ip_server_pacs = http://115.78.238.215:8081

			- Cấp quyền sử dụng:
			![](https://i.imgur.com/drlC4xD.png)
			Lưu ý: không cấp quyền sẽ không thấy được chức năng

			- Gửi PACS:

			![](https://i.imgur.com/vdSLpt6.png)

			- Hủy gửi PACS:

			![](https://i.imgur.com/zlV3Q3K.png)

			- Xem kết quả từ PACS:

			![](https://i.imgur.com/hu3f3tx.png)
			![](https://i.imgur.com/hnHS9ud.png)

- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/6
=======

## [v.3.25.0209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32502090-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng kết nối PACS (Vĩnh Phát) BV Nhi Đồng Cần Thơ.
![image](/attachments/65d4edf1-1252-4dcf-906e-dd739c8d5091)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/41

## [v.3.25.0123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501230-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng kết nối PACS (xuất thông tin chỉ định Excel) PK Phương Nam. Theo mô tả: [CHUC-NANG-RIENG/PACs-Excel-PK-Phuong-Nam.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/PACs-Excel-PK-Phuong-Nam.md)
![](https://i.imgur.com/t726BGn.png)
![](https://i.imgur.com/VDDiC7h.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/7

## [v.3.25.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện - Tích hợp vào hệ thống cấp key của HĐĐT - (dh-issue/YEUCAU/#18)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/18

## [v.3.25.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501100-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form `[Phân luồng]`: Sửa lỗi chưa ưu tiên phân vào phòng cấu hình cls có số BN ít nhất.
![](https://i.imgur.com/IJemxHt.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501090-NasDHSolutions.json)</sup></sup></sub>

- ✨: Thay đổi cách xác định phòng sau khi quét mã vạch tại form `[Phân luồng]`.
![](https://i.imgur.com/jodURPL.png)
![](https://i.imgur.com/FCYRv1P.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi form cấu hình máy mặc định load sai cận lâm sàng.
![](https://i.imgur.com/lTnrgpr.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/26

## [v.3.25.0104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình khu vực.
![](https://i.imgur.com/m5syUaX.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0101.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32501010-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung menu báo cáo `Sổ TT/PT TTYT Trà Cú (84006)`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/2

## [v.3.24.1229.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412291-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng `[Phân luồng]` và `[Gọi bệnh]`.
![image](https://github.com/user-attachments/assets/60fd738e-4d2f-412e-9136-db318e87936c)
![image](https://github.com/user-attachments/assets/866a802a-0ee4-4dae-8200-449ae5f4d2f6)
- ☑: https://github.com/dhhiswork/DuAn/issues/7
<<<<<<< HEAD

## [v.3.24.1229.0]()

- ✨: Bổ sung chức năng `[Phân luồng]` và `[Gọi bệnh]`.
![image](https://github.com/user-attachments/assets/60fd738e-4d2f-412e-9136-db318e87936c)
![image](https://github.com/user-attachments/assets/866a802a-0ee4-4dae-8200-449ae5f4d2f6)
- ☑: https://github.com/dhhiswork/DuAn/issues/7
=======

## [v.3.24.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lập phiếu TT/PT cho `TTYT huyện Trà Cú (mabv: 84006)`.
- ☑: https://github.com/dhhiswork/YeuCau/issues/66

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412180-NasDHSolutions.json)</sup></sup></sub>

- ✨: Yêu cầu - BV Sa Đéc: Tham số cảnh báo hoặc chặn lưu phiếu TT/PT khi trùng giờ ekip
- ✨: Bổ sung chức năng theo tham số `ttpt.canhbaothoigiantrungekip`, thực hiện theo [Mô tả Kiểm tra thời gian kết quả HA-CN-TT-PT](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20Ki%E1%BB%83m%20tra%20th%E1%BB%9Di%20gian%20k%E1%BA%BFt%20qu%E1%BA%A3%20HA-CN-TT-PT.md)
![](https://i.imgur.com/ueoTt9U.png) 
![](https://i.imgur.com/FKxq39J.png) 
![](https://i.imgur.com/t6ZrN6h.png) 
![](https://i.imgur.com/FkCUyX0.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/55

## [v.3.24.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form lập phiếu TT/PT: Bổ sung điều kiện chỉ áp dụng đối với BHYT và loại bỏ TT/PT trùng thời gian thực hiện.
- ☑: https://github.com/dhhiswork/YeuCau/issues/38

## [v.3.24.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412100-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form thực hiện TT/PT: Bổ sung điều kiện kiểm tra cận lâm sàng có bắt trùng thời gian thực hiện. Nếu `dmcls.trungekkip_thuchien <> 1` thì tiến hành kiểm tra trùng thời gian thực hiện của Ekip.
- ☑: https://github.com/dhhiswork/YeuCau/issues/38

## [v.3.24.1205.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412053-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412053-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412053-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription chỉnh sửa thông tin hồ sơ thanh toán BHYT đã in phiếu thanh toán và đã mở khóa ![](https://i.imgur.com/10OMhGk.png) ![](https://i.imgur.com/ZD0V7HS.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/4

## [v.3.24.1205.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412052-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412052-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412052-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription chỉnh sửa thông tin hồ sơ thanh toán BHYT đã in phiếu thanh toán và đã mở khóa ![](https://i.imgur.com/10OMhGk.png) ![](https://i.imgur.com/ZD0V7HS.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/4

## [v.3.24.1205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - mở khoá không xoá giờ kết thúc khám không cho thêm chi phí mới
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/4

- không hợp lệ > chặn
![](https://i.imgur.com/10OMhGk.png)
- hợp lệ cho phép lưu
![](https://i.imgur.com/ZD0V7HS.png)

## [v.3.24.1205.0]()
- ✨: Yêu cầu - mở khoá không xoá giờ kết thúc khám ràng buộc giờ kết quả không được lớn hơn giờ kết thúc khám
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/4

![](https://i.imgur.com/S6NSQl7.png)
![](https://i.imgur.com/xcB7PVx.png)
![](https://i.imgur.com/Dt31V89.png)

- Cho phép lưu nếu thời gian hợp lệ
![](https://i.imgur.com/18lDKhL.png)

## [v.3.24.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412020-NasDHSolutions.json)</sup></sup></sub>

- ✨: Kiểm soát thời gian thực hiện TT/PT đối với nhân viên trong EkipPT khi lưu phiếu TT/PT.
![image](https://github.com/user-attachments/assets/80e59624-fb40-4de0-829b-6ac219001493)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/6

## [v.3.24.1201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32412010-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi khi lưu kết quả (kết nối PACS Vĩnh Phát).
- ☑: https://github.com/dhhiswork/Loi/issues/54

## [v.3.24.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng kiểm tra theo tham số `ha.ketluan`: Cảnh báo/Chặn nội dung kết luận rỗng khi thực hiện Chẩn đoán hình ảnh/Thăm dò chức năng.
![image](https://github.com/user-attachments/assets/46005cb5-a344-4fb3-8bde-5a8f2138db7b)
![image](https://github.com/user-attachments/assets/0c38eab7-d5fc-49b2-b173-9181aa65e013)
- ☑: https://github.com/dhhiswork/YeuCau/issues/17

## [v.3.24.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Khi lưu kết quả phát sinh lỗi (BV Ung Bướu Cần Thơ) do lấy kết quả từ hệ thống PACS (Vĩnh Phát).
- ☑: https://github.com/dhhiswork/Loi/issues/12

## [v.3.24.1115.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung hạn sử dụng chức năng PACS BV Ung Bướu: 31/12/2024.

## [v.3.24.1103.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411031-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411031-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411031-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng kiểm tra thời gian khóa thực hiện (đối với nhân viên thực hiện y lệnh, bắt tương tự đối với bác sĩ trả kết quả).
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/21

## [v.3.24.1103.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411030-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411030-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411030-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng kiểm tra thời gian khóa thực hiện (đối với nhân viên thực hiện y lệnh, bắt tương tự đối với bác sĩ trả kết quả).
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/21

## [v.3.24.1102.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411020-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411020-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32411020-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng kiểm tra thời gian khóa thực hiện (đối với nhân viên thực hiện y lệnh, bắt tương tự đối với bác sĩ trả kết quả).
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/21

## [v.3.24.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410310-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410310-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410310-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form danh mục bệnh lý: Canh giữa tool format (phù hợp với các control còn lại trên form).
![image](https://github.com/user-attachments/assets/67ea95f4-2e95-46d4-805e-4917df917542)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/9

## [v.3.24.1030.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410300-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410300-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410300-NasDHSolutions.json)</sup></sup></sub>

- ✨: Danh mục bệnh lý: bổ sung format (định dang cỡ chữ, màu, in đậm, in nghiêng, ...) cho kết luận, lời dặn.
![image](https://github.com/user-attachments/assets/3586d9a0-10fb-47ac-a2e2-bccf0ab0261b)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/9

## [v.3.24.1028.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410281-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410281-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410281-NasDHSolutions.json)</sup></sup></sub>


- ✨: Danh mục bệnh lý: bổ sung format (định dang cỡ chữ, màu, in đậm, in nghiêng, ...) cho kết luận, lời dặn.
![image](https://github.com/user-attachments/assets/3586d9a0-10fb-47ac-a2e2-bccf0ab0261b)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/9

## [v.3.24.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410280-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410280-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410280-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410280-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410280-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDiagnoseexe%2F32410280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Danh mục bệnh lý: bổ sung format (định dang cỡ chữ, màu, in đậm, in nghiêng, ...) cho kết luận, lời dặn.
![image](https://github.com/user-attachments/assets/3586d9a0-10fb-47ac-a2e2-bccf0ab0261b)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/9

## [v.3.24.1014.0]()

- 🐛: Sửa lỗi: Mất Menu Tool chỉnh định dạng font chữ khi sử dụng Mô tả bệnh lý (không chỉnh được định dạng kết luận và lời dặn). ![image](https://github.com/user-attachments/assets/7e675c9c-26f4-4f8c-8673-7cc02f4278b1)
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/69

## [v.3.24.1012.0]()

- ✨: Bổ sung chức năng kết nối PACS (Cty Vĩnh Phát) BV Ung Bướu Cần Thơ. ![image](https://github.com/user-attachments/assets/efcd4749-23a9-4c6f-bb1c-ea2a80cd535c)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/657

## [v.3.24.1001.0]()

- 🐛: Sửa lỗi: Không hiển thị tiền công ekip PT/TT tại form lập phiếu TT/PT.
- ✨: Hiển thị mã loại PT tại cột TT/PT trên danh sách thực hiện CLS.
- ✨: Khóa các nút thêm nhân viên thực hiện Ekip TT/PT sau khi lập xong phiếu TT/PT.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/68

## [v.3.24.0930.0]()

- 🐛: Sửa các lỗi tổng hợp phiếu TT/PT. ![image](https://github.com/user-attachments/assets/56ff022e-af64-48f9-89d1-a9778429cb96)
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/68

## [v.3.24.0926.0]()

- 🐛: Sửa lỗi thực hiện Thủ thuật/Phẫu thuật.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/68

## [v.3.24.0923.0]()

- 🐛: Sửa lỗi: mất chức năng lập phiếu thủ thuật BV Tim Mạch CT.
- 🐛: Sửa lỗi: các form thực hiện cận lâm sàng load thiếu bệnh lý.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/68
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/67

## [v.3.24.0920.2]()

- 🐛: Sửa lỗi: mất chức năng lập phiếu thủ thuật BV Tim Mạch CT.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/68

## [v.3.24.0920.1]()

- 🐛: Sửa lỗi: các form thực hiện cận lâm sàng load thiếu bệnh lý.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/67

## [v.3.24.0920.0]()

- 🐛: Sửa lỗi: Load thiếu bệnh lý tại form [Chi tiết mô tả bệnh lý].
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/67

## [v.3.24.0918.0]()

- 🐛: Sửa lỗi load thiếu bệnh lý đối với danh mục mô tả bệnh lý. ![image](https://github.com/user-attachments/assets/df15fab3-ffa9-45e6-bc12-8ae40cfe6b46)
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/67

## [v.3.24.0829.0]()

- 🐛: Sửa lỗi không chọn được font mô tả khi sử dụng tham số `ha.sudungmotabenhly = 1`.
- 🐛: Lưu ý: do sử dụng tham số `ha.sudungmotabenhly = 1`, nên tại phiếu tự thiết kế phải kéo lại parameter mota mới trở lại phiếu kết quả (parameter cũ hỗ trợ Rtf, nên không còn phù hợp) ![image](https://github.com/user-attachments/assets/071e32e8-f2f4-4b3f-a9f4-0acebc40ab3f)
- 🐛: Với parameter mota mới, nhớ chọn thuộc tính `Multiline = Yes`: ![image](https://github.com/user-attachments/assets/5262feb0-3243-4f9f-a43b-c8cc1d85498e)
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/66

## [v.3.24.0822.0]()

- 🐛: Sửa lỗi không chặn hủy kết quả khi áp dụng tham số thuchiencls_phieu01.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/65

## [v.3.24.0821.0]()

- 🐛: Sửa lỗi không chọn được bệnh lý khi điều chỉnh kết quả.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/65

## [v.3.24.0814.0]()

- ✨: Bổ sung tùy chọn `Xóa toàn bộ ảnh từ thiết bị capture khác sau mỗi ca được thực hiện` tại form cấu hình thực hiện cận lâm sàng.
- ✨: Thực hiện kiểm soát tại các form thực hiện theo tùy chọn `Xóa toàn bộ ảnh từ thiết bị capture khác sau mỗi ca được thực hiện`.
![image](https://github.com/user-attachments/assets/cb2808d4-60fc-4c92-80e7-6d0b51b6f32f)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/593

## [v.3.24.0809.0]()

- 🐛: Sửa lỗi khi tài khoản đăng nhập có quyền thực hiện (không có quyền đọc kết quả) KHÔNG có tên trong danh sách chọn nhân viên thực hiện.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/64

## [v.3.24.0804.0]()

- ✨: Thay đổi kiểm tra số phút tối thiểu để trả kết quả từ lần trả kết quả gần nhất của người đọc kết quả theo loại cận lâm sàng theo tham số `ha.sophut_thuchien_toithieu` từ số sang chuỗi. ![image](https://github.com/user-attachments/assets/eb7e58ae-f9f6-4730-888f-7caf8c72b0ac)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/62
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/59

## [v.3.24.0802.0]()

- 🐛: Sửa lỗi không load phim CT khi thực hiện.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/63

## [v.3.24.0731.0]()

- ✨: Bổ sung kiểm tra [thời gian thực hiện y lệnh] và [thời gian trả kết quả] theo [Mô tả Kiểm tra thời gian Thực hiện y lệnh/Trả kết quả đối với Chẩn đoán hình ảnh/Thăm dò chức năng](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20Ki%E1%BB%83m%20tra%20th%E1%BB%9Di%20gian%20th%E1%BB%B1c%20hi%E1%BB%87n%20y%20l%E1%BB%87nh-tr%E1%BA%A3%20k%E1%BA%BFt%20qu%E1%BA%A3%20Ch%E1%BA%A9n%20%C4%91o%C3%A1n%20h%C3%ACnh%20%E1%BA%A3nh%20-%20Th%C4%83m%20d%C3%B2%20ch%E1%BB%A9c%20n%C4%83ng.md)
![image](https://github.com/user-attachments/assets/11231f7b-b8b5-4149-83de-cbc9c2ddd36d)
![image](https://github.com/user-attachments/assets/248775ea-3422-4d1d-b44c-2282e4fed0ad)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/555
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/527

## [v.3.24.0728.0]()

- ✨: Bổ sung chức năng cấu hình người thực hiện. ![image](https://github.com/user-attachments/assets/2ea15dca-8ed8-417b-b8cd-3002385e1289). 
- ✨: Bổ sung chức năng chọn người thực hiện tại các form trả kết quả. ![image](https://github.com/user-attachments/assets/32ce337f-8acc-4cd2-9fcb-33fdea37d557)
- ✨: Ghi nhận giá trị `chidinhcls.nguoi_thuc_hien` khi thực hiện cận lâm sàng.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/539

## [v.3.24.0722.0]()

- 🐛: Sửa lỗi không tìm thấy cột maphim khi vào form thực hiện XQuang. ![image](https://github.com/user-attachments/assets/9ba4c178-732e-4fa3-adaa-4a1dde8d1e55)
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/62

## [v.3.24.0721.0]()

- ✨: Bổ sung thêm mô tả dạng lưới (theo tham số ha.sudungmotabenhly = 1) đối với thực hiện CLS Thăm dò chức năng theo [Mô tả thực hiện cận lâm sàng Thăm dò chức năng `(KHO = 'CN')`](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20th%E1%BB%B1c%20hi%E1%BB%87n%20c%E1%BA%ADn%20l%C3%A2m%20s%C3%A0ng%20Th%C4%83m%20d%C3%B2%20ch%E1%BB%A9c%20n%C4%83ng.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/309
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/459

## [v.3.24.0719.0]()

- ✨: Thực hiện bổ sung form trả kết quả Thăm dò chức năng theo [Mô tả thực hiện cận lâm sàng Thăm dò chức năng `(KHO = 'CN')`](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20th%E1%BB%B1c%20hi%E1%BB%87n%20c%E1%BA%ADn%20l%C3%A2m%20s%C3%A0ng%20Th%C4%83m%20d%C3%B2%20ch%E1%BB%A9c%20n%C4%83ng.md) ![image](https://github.com/dh-hos/Mo-ta-he-thong/assets/112069710/b9668bb2-4d18-4bae-857a-3972caaffd92) và mẫu kết quả tự thiết kế ![image](https://github.com/dh-hos/Mo-ta-he-thong/assets/112069710/58ffae93-96b9-4d08-83d2-bc86e1086f23)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/309
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/459

## [v.3.24.0712.0]()

- 🐛: Sửa lỗi phiếu kết quả điện tim không hiển thị được hình ảnh đã chọn.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/61

## [v.3.24.0711.0]()

- 🐛: Sửa lỗi `Sổ chẩn đoán hình ảnh` mất chức năng lập Ekipt (BV Phụ sản - `92118`).
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/60

## [v.3.24.0704.0]()

- ✨: Thực hiện bổ sung ngày thực hiện y lệnh CĐHA #21.
- ✨: Sửa lỗi - TREO MÁY KHI LƯU KẾT QUẢ SIÊU ÂM #59.
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/21
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/59

## [v.3.24.0626.1]()

- 🐛: Sửa lỗi mẫu tự thiết kế Nội soi TMH không lấy được 6 hình.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/57

## [v.3.24.0626.0]()

- ✨: Thay đổi cách ghi nhận tên tập tin khi chuyển chỉ định. ![image](https://github.com/dh-hos/To_Trien_Khai/assets/112069710/b5f7a066-498a-47dd-9887-1e85738bbb66)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/62

## [v.3.24.0623.0]()

- ✨: Bổ sung chức năng kết xuất chỉ định XQuang sang máy XQuang (BV Tâm Phúc). Theo mô tả [MÔ TẢ KẾT XUẤT DỮ LIỆU CHỈ ĐỊNH SANG MÁY XQUANG](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20k%E1%BA%BFt%20xu%E1%BA%A5t%20d%E1%BB%AF%20li%E1%BB%87u%20ch%E1%BB%89%20%C4%91%E1%BB%8Bnh%20sang%20m%C3%A1y%20XQuang%20-%20BV%20T%C3%A2m%20Ph%C3%BAc%20%5BB%C3%ACnh%20Thu%E1%BA%ADn%5D.md)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/140

## [v.3.24.0613.0]()

- ✨: Bổ sung mẫu tự thiết kế MRI/CT.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/312

## [v.3.24.0606.0]()

- ✨: Fix lỗi mất logo
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/68

## [v.3.24.0531.1]()

- ✨: Bổ sung tham số chỉ số huyết áp `huyetap` cho phiếu điện tim tự thiết kế.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/56

## [v.3.24.0531.0]()

- ✨: Bổ sung tham số chỉ số huyết áp `huyetap` cho phiếu điện tim tự thiết kế.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/56

## [v.3.24.0523.0]()

- ✨: Bổ sung các tham số trên mẫu điện tim tự thiết kế, gồm: `ngaykq_ngay, ngaykq_thang, ngaykq_nam, ngaykq_gio, ngaykq_phut, ngaykq_giay` và `diaphuong`.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/56#issuecomment-2122486771

## [v.3.24.0521.2]()

- 🐛: Sửa lỗi thiếu dữ liệu thông tin para cannang và chieucao trên mẫu điện tim tự thiết kế.
- 🐛: Sửa lỗi para Lời dặn/đề nghị mất cỡ chữ trên mẫu điện tim tự thiết kế.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/56

## [v.3.24.0521.1]()

- 🐛: Sửa lỗi thiếu dữ liệu thông tin para cannang và chieucao trên mẫu điện tim tự thiết kế.
- 🐛: Sửa lỗi para Lời dặn/đề nghị mất cỡ chữ trên mẫu điện tim tự thiết kế.
- ☑: Lỗi - BV Phụ Sản Cần Thơ: mẫu kết quả điện tim theo yêu cầu dh-hos/dhg.hospitaldiagnose#56 (comment)

## [v.3.24.0521.0]()

- 🐛: Sửa lỗi không thể hiện được hình trên mẫu điện tim tự thiết kế.
- ☑: https://github.com/dh-hos/dhg.hospitaldiagnose/issues/56