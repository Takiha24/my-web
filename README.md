# BÁO CÁO BÀI TẬP LỚN

## XÂY DỰNG WEB TÍNH TIỀN ĐIỆN

**Môn:** Tư duy tính toán

  

---

  

## 1. Thông tin sinh viên

- **Họ và tên:** Trần Kiến Hoà

- **MSSV:** 24120313

- **Lớp:** 24CTT6

  

---

  

## 2. Problem Analysis (Phân tích bài toán)

  

### 2.1. Mục tiêu

Xây dựng một ứng dụng web đơn giản chạy local cho phép người dùng nhập số điện tiêu thụ và tính toán tiền điện theo bậc thang.

  

### 2.2. Input

- Số điện tiêu thụ (kWh)

- Số người sử dụng

- Loại hình sử dụng:

- Hộ gia đình

- Phòng trọ

- Kinh doanh
  

### 2.3. Output

- Tổng tiền điện (VNĐ)

- Tiền điện trung bình mỗi người

- Cảnh báo nếu mức tiêu thụ tăng bất thường

- Gợi ý tiết kiệm điện

  

### 2.4. Quy tắc xử lý

- Tính tiền điện theo bậc thang

- Lưu lịch sử sử dụng bằng localStorage

- So sánh với lần trước để cảnh báo

- Đưa ra gợi ý nếu tiêu thụ cao

  

---

  

## 3. Quá trình làm việc với AI

  

### 3.1. Prompt ban đầu

  

| Nhóm vấn đề | Nội dung phân tích |

|------------|------------------|

| Số kWh sử dụng | Số kWh đã sử dụng? Có giới hạn không? Phân theo loại hình sử dụng? |

| Chi phí phải trả | Giá điện theo khu vực? Điện dân dụng vs kinh doanh? |

| Sai số & rủi ro | Đồng hồ có sai số? Hao hụt điện? |

| Nguồn điện | Có nguồn điện dự trữ không? Giá thế nào? |

  
---

  

### 3.2. Các câu hỏi từ AI

  

**Input dữ liệu**

- Người dùng nhập chỉ số hay kWh?

- Có nhập nhiều tháng không?

- Có nhập số người không?

- Có chọn loại hình không?

  

**Logic xử lý**

- Giá điện có thay đổi được không?

- Có cần chia tiền nhiều người không?

- Có cảnh báo bất thường không?

  

**Feature**

- Có hiển thị từng bậc điện không?

- Có biểu đồ không?

- Có so sánh tháng không?

- Có gợi ý tiết kiệm không?

  

**UI/UX**

- Đối tượng sử dụng là ai?

- Giao diện đơn giản hay nhiều tab?

  

**Data**

- Có lưu lịch sử không?

- Có cần đăng nhập không?

- Lưu local hay server?

  

**Độ tin cậy**

- Có validate input không?

- Có minh bạch cách tính không?

  

---

  

### 3.3. Câu trả lời của sinh viên

- Có nhập kWh, số người, loại hình

- Có thể thay đổi logic

- Có cảnh báo và gợi ý

- Giao diện 1 trang

- Lưu localStorage

- Có validate input

  

---

  

### 3.4. Plan từ AI

  

#### Mục tiêu hệ thống

- Tính tiền điện theo bậc thang

- Phân tích tiêu thụ

- Cảnh báo bất thường

- Gợi ý tiết kiệm

  

#### Frontend

- HTML + CSS + JavaScript

- Single Page Application

  

#### Backend

- Không cần (chạy local)

  

#### Data

- Lưu lịch sử kWh và tiền điện

  

#### Input Module

- Nhập kWh, số người, loại hình

- Validate dữ liệu hợp lệ

  

#### Tính tiền điện

- Lặp qua từng bậc giá

- Nhân đơn giá theo kWh

  

Ví dụ config:


[  
 { "max": 50, "price": 1800 },  
 { "max": 100, "price": 1900 }  
]




---

  

## 3.5. Prompt implement

“Hãy viết toàn bộ code HTML, CSS, JavaScript cho hệ thống trên.”

  

---

  

## 4. Kết quả implement

  

### 4.1. Chức năng đã hoàn thành

- Nhập số điện tiêu thụ

- Tính tiền điện theo bậc thang

- Tính tiền mỗi người

- Hiển thị kết quả

- Lưu lịch sử bằng localStorage

- Cảnh báo mức tiêu thụ bất thường

- Gợi ý tiết kiệm điện

  

---

  

### 4.2. Công nghệ sử dụng

- HTML

- CSS

- JavaScript

  

---

  

## 5. Chỉnh sửa và cải tiến

  

### 5.1. Các chỉnh sửa

- Thêm validate dữ liệu đầu vào

- Thêm cảnh báo khi mức tiêu thụ tăng > 30%

- Thêm gợi ý tiết kiệm điện

- Thêm chức năng lưu lịch sử

  

---

  

### 5.2. Prompt bổ sung

- “Thêm cảnh báo bất thường”

- “Thêm gợi ý tiết kiệm”

- “Lưu lịch sử bằng localStorage”

  

---

  

## 6. Đánh giá kết quả

  

### 6.1. Ưu điểm

- Giao diện đơn giản, dễ sử dụng

- Logic rõ ràng, dễ hiểu

- Có thêm các tính năng nâng cao

- Chạy trực tiếp trên trình duyệt, không cần server

  

---

  

### 6.2. Hạn chế

- Chưa có biểu đồ trực quan

- Chưa hỗ trợ nhiều biểu giá điện

- Giao diện chưa tối ưu trên thiết bị di động

  

---

  

### 6.3. Hướng phát triển

- Thêm biểu đồ hiển thị dữ liệu

- Hỗ trợ nhiều loại giá điện khác nhau

- Tối ưu UI/UX cho mobile

- Deploy hệ thống lên web thực tế

  

---

  

## 7. AI Usage Declaration

  

Trong quá trình thực hiện bài tập, em đã sử dụng AI (ChatGPT) để hỗ trợ:

  

- Phân tích yêu cầu bài toán

- Đặt câu hỏi làm rõ yêu cầu

- Đề xuất kế hoạch xây dựng chương trình

- Sinh code HTML, CSS, JavaScript ban đầu

- Gợi ý các chức năng nâng cao như lưu lịch sử, cảnh báo và gợi ý

  

Sau khi nhận kết quả từ AI, em đã:

  

- Tự kiểm tra và hiểu rõ logic chương trình

- Chỉnh sửa và bổ sung các chức năng cần thiết

- Hoàn thiện giao diện và đảm bảo chương trình hoạt động đúng yêu cầu

  

**Cam kết:**

Bài làm là kết quả học tập của bản thân, AI chỉ là công cụ hỗ trợ.

  

---

  

## 8. Kết luận

  

Bài tập đã hoàn thành mục tiêu xây dựng một website tính tiền điện cơ bản bằng HTML, CSS và JavaScript.

  

Thông qua bài này, sinh viên:

- Hiểu cách xây dựng ứng dụng web frontend

- Nắm được cách xử lý logic tính toán

- Biết sử dụng AI như một công cụ hỗ trợ học tập hiệu quả

  

---
