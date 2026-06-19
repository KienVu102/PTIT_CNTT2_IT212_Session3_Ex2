# BÀI 2: TỐI ƯU PROMPT (THIẾT KẾ PROMPT TÓM TẮT & HỆ THỐNG HÓA TÀI LIỆU HỌC TẬP)
## Họ và tên: Vũ Đình Kiên
## Môn học: AI Application | Lesson 3

---

### 1. Nội dung Prompt sau khi tối ưu

> "Hãy đóng vai là một Giảng viên Java giàu kinh nghiệm và có phương pháp giảng dạy trực quan. Nhiệm vụ của bạn là hệ thống hóa và tóm tắt lại cơ chế hoạt động của Garbage Collection (GC) từ đoạn văn bản được cung cấp dưới đây theo đúng 2 định dạng đầu ra sau:
> 
> 1. **Bảng so sánh:** Phân biệt rõ hai vùng bộ nhớ `Young Generation` và `Old Generation` theo đúng các tiêu chí: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, và Tốc độ thực thi của GC.
> 2. **Sơ đồ ASCII:** Vẽ một sơ đồ dòng chảy (Flowchart) bằng ký tự ASCII đơn giản để trực quan hóa chính xác đường đi bước đi của một đối tượng từ lúc được khởi tạo bằng từ khóa `new` cho tới khi được thăng cấp (promoted) thành công lên vùng `Old Generation`.
> 
> *Tài liệu đầu vào:* [Dán đoạn văn bản mẫu về Garbage Collection vào đây]"

---

### 2. Phản hồi nhận được từ AI sau khi chạy thử Prompt tối ưu

Chào em! Để giúp em dễ dàng làm chủ kiến thức về cơ chế dọn rác (Garbage Collection) trong Java mà không bị ngợp bởi thuật ngữ, thầy đã hệ thống hóa lại tài liệu thành bảng so sánh trực quan và sơ đồ dòng chảy dưới đây:

#### Phần 1: Bảng so sánh phân biệt Young Generation và Old Generation

| Tiêu chí phân biệt | Vùng Young Generation | Vùng Old Generation |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Chia thành 3 vùng: Eden Space, Survivor 0 (S0), và Survivor 1 (S1). | Không chia thành các vùng con nhỏ hơn (Lưu trữ tập trung). |
| **Loại đối tượng lưu trữ** | Lưu trữ các đối tượng mới được khởi tạo, có vòng đời ngắn (phần lớn chết sớm). | Lưu trữ các đối tượng có thời gian sống dài, đã vượt qua ngưỡng tuổi quy định. |
| **Điều kiện kích hoạt GC** | Kích hoạt khi vùng không gian **Eden Space bị đầy** (Gọi là **Minor GC**). | Kích hoạt khi vùng không gian **Old Generation bị đầy** (Gọi là **Major GC** hoặc **Full GC**). |
| **Tốc độ thực thi của GC** | **Rất nhanh**, diễn ra liên tục do phạm vi quét nhỏ và chỉ giữ lại các đối tượng sống sót. | **Rất chậm**, tốn nhiều thời gian vì phải duyệt toàn bộ Heap và gây ra hiện tượng *Stop-the-world* (dừng ứng dụng). |

---

#### Phần 2: Sơ đồ ASCII trực quan hóa vòng đời và đường đi của đối tượng

```text
 [Đối tượng mới sinh] 
         │
         ▼ (Từ khóa 'new')
┌────────────────────────────────┐
│           Eden Space           │ ───► [Đầy] ───► Kích hoạt Minor GC
└────────────────────────────────┘                      │
         │ (Đối tượng còn sống)                         │
         ▼                                              ▼
┌────────────────────────────────┐            [Xóa đối tượng "chết"]
│   Survivor Spaces (S0 / S1)    │
└────────────────────────────────┘
         │
         │ (Sống sót qua nhiều đợt Minor GC và đạt ngưỡng tuổi)
         ▼
         │ [Thăng cấp (Promoted)]
         ▼
┌────────────────────────────────┐
│         Old Generation         │ ───► [Đầy] ───► Kích hoạt Full GC (Major GC)
└────────────────────────────────┘                      │ (Dừng hệ thống - STW)
                                                        ▼
                                              [Xóa đối tượng hết hạn]
