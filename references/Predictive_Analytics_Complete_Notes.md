# TÀI LIỆU THAM KHẢO: PREDICTIVE ANALYTICS

**Wharton School – University of Pennsylvania** · Customer Analytics · Tuần 2

| | |
|---|---|
| **Giảng viên** | Prof. Peter Fader & Prof. Raghu Iyengar |
| **Nội dung** | Regression · Probability Models · BTYD · CBCV |
| **Ngôn ngữ** | Tiếng Việt |
| **Cập nhật** | 2026-06-10 |

---

## Mục lục

1. [Giới thiệu Tuần 2 – Predictive Analytics](#chuong-01)
2. [Dữ liệu Khách hàng & Hai Loại Dự đoán](#chuong-02)
3. [Hồi quy Tuyến tính (Regression Analysis) – Phần 1: Lý thuyết](#chuong-03)
4. [Hồi quy Tuyến tính – Phần 2: Ứng dụng & Dự đoán](#chuong-04)
5. [RFM & Giới hạn của Regression – Khi nào cần Probability Models?](#chuong-05)
6. [Dataset Thực tế – Phân tích Hành vi Người dùng theo Cohort](#chuong-06)
7. [Recency vs Frequency – Bài học quan trọng nhất của RFM](#chuong-07)
8. [Buy Till You Die (BTYD) – Mô hình Xác suất Hành vi Khách hàng](#chuong-08)
9. [Kết quả Mô hình BTYD – Dự đoán & Xác nhận](#chuong-09)
10. [Mở rộng Mô hình BTYD – Bells & Whistles](#chuong-10)
11. [Ứng dụng Bất ngờ của BTYD Ngoài Marketing](#chuong-11)
12. [BTYD vs Machine Learning – So sánh & Bổ sung nhau](#chuong-12)
13. [Customer-Based Corporate Valuation (CBCV) – Định giá Công ty từ Dữ liệu Khách hàng](#chuong-13)
14. [Case Study – CBCV với Farfetch (IPO Analysis)](#chuong-14)

<div style="page-break-after: always;"></div>

---

## Phần I – Giới thiệu & Nền tảng

*Tổng quan về Predictive Analytics và hai nhóm công cụ dự đoán chính.*

---

<h2 id="chuong-01">Chương 1 · Giới thiệu Tuần 2 – Predictive Analytics</h2>

| # | Điểm chính | Chi tiết |
|---|-----------|---------|
| 1 | **Mục tiêu của Predictive Analytics** | Không chỉ tóm tắt dữ liệu quá khứ mà còn **dự đoán hành vi chưa xảy ra** của khách hàng |
| 2 | **Các loại dự đoán phổ biến** | • Khách hàng nào sẽ mua tiếp theo? <br>• Họ sẽ mua bao nhiêu lần? <br>• Tỷ lệ **churn** (rời bỏ) là bao nhiêu? |
| 3 | **Hai nhóm công cụ** | Tuần 2 sẽ chia công cụ thành 2 "bucket" để học viên hiểu rõ dùng tool nào cho quyết định nào |
| 4 | **Mục tiêu học tập** | Không phải học chi tiết kỹ thuật, mà là **hiểu khi nào dùng công cụ nào** và trong ngữ cảnh nào |

---

> "If you want to have an understanding of just **which tools you're gonna pull out of that kit** and use for which kinds of decisions and which kinds of contexts, you're absolutely in the right place."

<div style="page-break-after: always;"></div>

<h2 id="chuong-02">Chương 2 · Dữ liệu Khách hàng & Hai Loại Dự đoán</h2>

### Dữ liệu khách hàng bao gồm:

- Quảng cáo được xem
- Thư trực tiếp / Email marketing
- Lịch sử mua hàng & trả hàng
- Liên hệ dịch vụ khách hàng
- Hoạt động trên mạng xã hội (đánh giá, bình luận)
- Dữ liệu kinh tế vĩ mô, thông tin cạnh tranh

---

| # | Điểm chính | Chi tiết |
|---|-----------|---------|
| 1 | **Quá khứ vs Tương lai** | Tóm tắt dữ liệu (thị phần, doanh số) là nhìn về **quá khứ**. Phân tích dự đoán hướng về **tương lai** |
| 2 | **Nhóm 1: Dự đoán trong một khoảng thời gian cố định** | Trong tháng tới/năm tới: <br>• Khách hàng sẽ mua bao nhiêu? <br>• Họ có churn không? |
| 3 | **Nhóm 2: Dự đoán dài hạn (nhiều period)** | Khi nào khách hàng sẽ rời đi? Họ sẽ có giá trị như thế nào trong dài hạn? |
| 4 | **Phân chia theo loại công cụ** | Hai giảng viên sẽ mỗi người phụ trách một nhóm: <br>• **Rigou (Iyengar)**: Dự đoán trong 1 period (Regression) <br>• **Fader**: Dự đoán dài hạn (Probability Models) |

---

```
Dữ liệu khách hàng
        │
        ▼
  Phân tích dự đoán
        │
   ┌────┴────┐
   ▼         ▼
Ngắn hạn   Dài hạn
(1 period)  (nhiều period)
Regression  Probability
  Models     Models
```

---

> "We want to be making some predictions about the future, and that's the **hard part**."

<div style="page-break-after: always;"></div>

---

## Phần II – Regression Analysis

*Phân tích hồi quy tuyến tính: lý thuyết, ứng dụng thực tế và giới hạn.*

---

<h2 id="chuong-03">Chương 3 · Hồi quy Tuyến tính (Regression Analysis) – Phần 1: Lý thuyết</h2>

### 1. Regression là gì?

> **Định nghĩa:** Kỹ thuật dùng mô hình tuyến tính để **lượng hóa mối quan hệ** giữa hai hay nhiều biến.

- **Biến phụ thuộc (Dependent variable / Y):** Cái muốn giải thích → *Sales/Demand*
- **Biến độc lập (Independent variable / X):** Nguyên nhân → *Price, Advertising...*

### 2. Phương trình hồi quy cơ bản

```
Sales = a + b × Price + e

Trong đó:
  a  = Intercept (mức nhu cầu cơ sở khi giá = 0)
  b  = Price sensitivity (độ nhạy cảm theo giá)
  e  = Error term (sai số – những yếu tố chưa đưa vào mô hình)
```

### 3. Ý nghĩa các hệ số

| Hệ số | Tên | Ý nghĩa |
|-------|-----|---------|
| `b` | Price sensitivity | Nếu giá tăng $1 → nhu cầu giảm bao nhiêu đơn vị? |
| `a` | Intercept | Mức nhu cầu cơ sở (khi giá = 0) |
| `e` | Error term | Các yếu tố chưa được đưa vào mô hình (khuyến mãi, quảng cáo...) |

### 4. R-squared (R²) – Chỉ số đánh giá mô hình

| Giá trị R² | Diễn giải |
|-----------|-----------|
| 0.87 | Mô hình giải thích được 87% sự biến thiên của doanh số |
| > 0.70 | **Ngưỡng chấp nhận được** (Good model) |
| Gần 0 | Mô hình kém |
| Gần 1 | Mô hình tốt |

### 5. Quy trình xây dựng Regression

```
1️⃣  Thu thập dữ liệu (giá + doanh số qua nhiều thời điểm)
2️⃣  VẼ BIỂU ĐỒ – Bước đầu tiên bắt buộc! (Plot the data)
3️⃣  Nhận diện xu hướng (giá tăng → nhu cầu giảm)
4️⃣  Chạy hồi quy → tìm a, b
5️⃣  Kiểm tra R² để đánh giá chất lượng mô hình
6️⃣  Dùng mô hình để dự đoán
```

---

> Kết quả: `Sales = 10.13 - 0.9 × Price` với `R² = 87%`

**Diễn giải:**
- Khi giá = $0 → ~10 đơn vị được bán
- Khi giá tăng $1 → doanh số giảm 0.9 đơn vị
- Mô hình giải thích 87% sự biến động doanh số

---

> "The very first thing you should do when you start thinking about **quantifying the relationship** is just **plot the data**."

<div style="page-break-after: always;"></div>

<h2 id="chuong-04">Chương 4 · Hồi quy Tuyến tính – Phần 2: Ứng dụng & Dự đoán</h2>

### 1. Đọc kết quả Regression

Từ ví dụ bài học:
```
Sales = 10.13 + (-0.9) × Price
R² = 89%
```

| Ý nghĩa | Diễn giải |
|---------|-----------|
| Hệ số Price = -0.9 | Giá tăng $1 → Sales giảm 0.9 đơn vị |
| Dấu âm | Hợp lý! Giá tăng → nhu cầu giảm |
| Giá ≈ $0 | Ước tính ~10 đơn vị sẽ được bán |
| R² = 89% | Mô hình rất tốt |

### 2. Ba bước sử dụng Regression để dự đoán

```
Bước 1: Kiểm tra R² → Mô hình có đủ tốt không?
        ↓ (Nếu R² > 70% → tiếp tục)
Bước 2: So sánh Predicted vs Actual với dữ liệu đã có
        ↓ (Nếu khớp tốt → tin tưởng mô hình)
Bước 3: Đưa vào các mức giá MỚI (chưa có trong dữ liệu)
        → Dự đoán nhu cầu tại giá đó
```

### 3. ⭐ Sức mạnh của Regression: Dự đoán ngoài vùng dữ liệu

> **Điểm khác biệt so với chỉ nhìn biểu đồ:** Regression cho phép dự đoán nhu cầu tại mức giá **chưa bao giờ được thử nghiệm**.

### 4. Từ Regression → Tối ưu giá

```
Dự đoán nhu cầu ở nhiều mức giá khác nhau
         ↓
Tính Doanh thu = Giá × Nhu cầu
         ↓
Tính Lợi nhuận = Doanh thu - Chi phí
         ↓
Xác định Giá tối ưu → Maximize Profit
```

### 5. Multiple Regression (Hồi quy Đa biến)

Mở rộng với nhiều biến độc lập:

```
Sales = a + b₁×Price + b₂×Advertising + b₃×Promotions + e
```

| Biến | Ý nghĩa |
|------|---------|
| Price | Tác động của giá lên doanh số |
| Advertising | Tác động của quảng cáo |
| Promotions | Tác động của khuyến mãi |

Mỗi hệ số `b` cho biết tác động **riêng lẻ** của từng yếu tố lên Sales.

### 6. Các kỹ thuật khác ngoài Regression

> Bài nhắc đến: **CART** (Classification And Regression Trees) và **Neural Networks** là các ví dụ khác của predictive analytics – sẽ được giới thiệu sau trong khóa học.

---

> "That's the **beauty of regression**. Looking at some data, we can start understanding how quantitatively demand relates to prices... Once you can make demand predictions, **optimal prices are just one step away**."

<div style="page-break-after: always;"></div>

<h2 id="chuong-05">Chương 5 · RFM & Giới hạn của Regression – Khi nào cần Probability Models?</h2>

### 1. Lịch sử & nguồn gốc của RFM

> Được phát triển vào **cuối thập niên 1960 – đầu 1970** trong kỷ nguyên Direct Marketing, khi lần đầu tiên có thể theo dõi hành vi từng khách hàng riêng lẻ.

**Mục tiêu:** Tìm ra một **vài chỉ số đơn giản** nhưng **dự đoán chính xác** giá trị khách hàng trong tương lai, dù dữ liệu và sức mạnh tính toán còn hạn chế.

### 2. ⭐ RFM Framework – Ba chỉ số cốt lõi

| Chữ cái | Tên | Định nghĩa | Ví dụ |
|---------|-----|-----------|-------|
| **R** | **Recency** (Gần đây) | Lần cuối cùng khách hàng thực hiện hành động có giá trị kinh tế | Mua hàng 2 tuần trước vs 2 năm trước |
| **F** | **Frequency** (Tần suất) | Số lần mua hàng / hành động trong một khoảng thời gian | 5 lần/năm vs 1 lần/năm |
| **M** | **Monetary Value** (Giá trị tiền tệ) | Giá trị trung bình của mỗi giao dịch | Mỗi lần chi $200 vs $20 |

> **Thứ tự quan trọng:** Recency > Frequency > Monetary Value

### 3. Giới hạn của Regression khi dự đoán dài hạn

```
Period 1 Data → Regression → Predict Period 2 ✅ (Tốt)
Period 1 Data → Regression → Predict Period 3 ⚠️  (Cần Period 2 data làm input)
Period 1 Data → Regression → Predict Period 4+ ❌ (Không có data để làm input!)
```

**Vấn đề cốt lõi:**
> Regression cần **dữ liệu thực tế** làm biến đầu vào (X) để dự đoán đầu ra (Y). Khi không có dữ liệu tương lai, không thể dự đoán thêm.

### 4. Khi nào Regression là đủ?

| Trường hợp | Giải pháp phù hợp |
|-----------|------------------|
| Dự đoán trong 1-2 period | ✅ Regression |
| Dự đoán: "Khách hàng có churn kỳ tới không?" | ✅ Regression |
| Dự đoán CLV dài hạn | ❌ Cần Probability Models |
| Hỏi "Khi nào khách hàng sẽ churn?" | ❌ Cần Probability Models |

### 5. Tại sao cần Probability Models?

Để trả lời các câu hỏi **dài hạn** và **"khi nào"**:
- **Customer Lifetime Value (CLV):** Tổng giá trị dài hạn của khách hàng
- **Customer Centricity:** Đầu tư vào khách hàng tốt vì họ có giá trị dài hạn cao
- **"When" questions:** Khi nào khách hàng sẽ rời đi?

---

> "If all you're interested in is making statements about **period two**, regression type models are fine. In fact, you **can't do better** than regression type models."

> "There are times, especially when we want to ask **'when' type questions**... regression won't really work well."

<div style="page-break-after: always;"></div>

---

## Phần III – Probability Models & BTYD

*Mô hình xác suất hành vi khách hàng: từ RFM đến Buy Till You Die.*

---

<h2 id="chuong-06">Chương 6 · Dataset Thực tế – Phân tích Hành vi Người dùng theo Cohort</h2>

### 1. Cohort Analysis – Phân tích theo Nhóm

> **Cohort:** Nhóm khách hàng được **thu nạp cùng một thời điểm** (hoặc qua cùng kênh, cùng chiến dịch, hoặc có cùng giao dịch đầu tiên).

**Tại sao quan trọng?**
- Giúp theo dõi hành vi **xuyên suốt vòng đời** của nhóm khách hàng
- Phát hiện xu hướng churn theo thời gian
- So sánh chất lượng giữa các cohort khác nhau

### 2. Cấu trúc Dataset

| Đặc điểm | Chi tiết |
|---------|---------|
| Số khách hàng | 11,104 người |
| Thời điểm thu nạp | 1995 |
| Giai đoạn quan sát | 6 năm (1996-2001) |
| Giai đoạn dự đoán | 5 năm tiếp theo |
| Dữ liệu | Binary: 1 (có quyên góp), 0 (không quyên góp) |

**Ví dụ cấu trúc bảng:**
```
Khách hàng | 1995 | 1996 | 1997 | 1998 | 1999 | 2000 | 2001
----------|------|------|------|------|------|------|-----
Bob        |  1   |  1   |  1   |  1   |  1   |  1   |  1
Sarah      |  1   |  0   |  0   |  0   |  0   |  0   |  0
Mary       |  1   |  1   |  0   |  1   |  1   |  0   |  1
Sharmila   |  1   |  1   |  1   |  1   |  1   |  1   |  0
Chris      |  1   |  0   |  1   |  1   |  0   |  1   |  1
```

### 3. ⭐ Tính phổ quát của cấu trúc dữ liệu này

Cấu trúc 0/1 theo thời gian này áp dụng được cho **rất nhiều lĩnh vực**:

| Ngành | "1" nghĩa là | "0" nghĩa là |
|-------|-------------|-------------|
| Phi lợi nhuận | Có quyên góp | Không quyên góp |
| Khách sạn | Có lưu trú | Không lưu trú |
| Thẻ tín dụng | Có lãi xoay vòng | Không có lãi |
| Mobile gaming | Có chơi game | Không chơi |
| E-commerce | Có mua hàng | Không mua hàng |

> **Thời gian** cũng linh hoạt: có thể là năm, tháng, tuần, ngày, thậm chí giây.

### 4. Bài tập thực hành: Dự đoán cho từng khách hàng

| Khách hàng | Pattern | Câu hỏi |
|-----------|---------|---------|
| **Bob** | 1-1-1-1-1-1 (6/6) | Dự đoán số lần quyên góp trong 5 cơ hội tiếp theo? |
| **Sarah** | 0-0-0-0-0-0 (0/6) | Tại sao vẫn cần quan tâm đến Sarah? |
| **Mary vs Sharmila** | Mary: 4/6 (cuối cùng = 1) vs Sharmila: 5/6 (cuối cùng = 0) | Ai có giá trị cao hơn? |

### 5. ⭐ Insight quan trọng: Tại sao quan tâm đến "Sarah"?

> Sarah đại diện cho ~33% dataset – thậm chí >50% trong nhiều tập dữ liệu khác!

- Từng cá nhân Sarah: giá trị thấp
- **Toàn bộ nhóm Sarah cộng lại**: có thể chiếm chunk giá trị đáng kể

---

> "While it might be hard for me to make statements about **any one of them**, once I start **grouping them together**... I want to be able to make statements about the Bobs **on average**."

> "There are about **1,200 Bobs** [in this dataset]."

<div style="page-break-after: always;"></div>

<h2 id="chuong-07">Chương 7 · Recency vs Frequency – Bài học quan trọng nhất của RFM</h2>

### 1. ⭐ Case Study: Mary vs Sharmila

| | Mary | Sharmila |
|--|------|---------|
| Số lần quyên góp | 4/6 | 5/6 |
| Lần cuối quyên góp | **Gần nhất** (period 6) | **Không quyên góp** period cuối |
| Kết quả dự đoán | **Giá trị cao hơn** ✅ | Giá trị thấp hơn |

**Câu hỏi:** Tại sao Mary (4/6) có giá trị cao hơn Sharmila (5/6)?

**Câu trả lời:**
> Cái "0" cuối cùng của Sharmila **không đơn giản là "quên"** – nó có thể là dấu hiệu của:
> - Không còn nhu cầu với tổ chức/sản phẩm
> - Chuyển đến địa lý khác
> - Mất đi (churn thực sự)
> - Hoặc thực sự... mất khả năng (died)

### 2. ⭐ Nguyên tắc vàng: Recency > Frequency

> **"Recency trumps Frequency"** – Recency (lần mua gần đây nhất) quan trọng hơn Frequency (tổng số lần mua)

Thứ tự quan trọng của RFM:
```
R (Recency) > F (Frequency) > M (Monetary Value)
```

Người tiên phong Direct Marketing đã phát hiện điều này qua nhiều thập kỷ thực nghiệm.

### 3. Cái gì nằm "dưới bề mặt dữ liệu"?

> Recency và Frequency không phải là mục tiêu cuối cùng – chúng là **chỉ số gián tiếp** của hai thứ không quan sát được:

| Thứ quan sát được | Thứ không quan sát được |
|------------------|------------------------|
| Recency (R) | **Propensity to purchase** (xu hướng mua) |
| Frequency (F) | **Probability of still being active** (khả năng vẫn còn là khách hàng) |

### 4. Phân biệt: Dormant vs Lapsed Customer

| Loại | Định nghĩa | Ví dụ |
|------|-----------|-------|
| **Dormant** (Ngủ đông) | Vẫn là khách hàng tiềm năng, nhưng chưa mua gần đây | Sarah: không bao giờ mua → có thể propensity rất thấp |
| **Lapsed** (Đã rời đi) | Đã thực sự rời khỏi → không quay lại | Sharmila: từng mua đều đặn, đột nhiên dừng → nhiều khả năng đã "chết" |

### 5. Case Study: Mary vs Chris

| | Mary | Chris |
|--|------|-------|
| Pattern | 1-0-1-1-0-1 | 0-1-1-0-1-1 |
| Recency (R) | **Như nhau** | **Như nhau** |
| Frequency (F) | **Như nhau** | **Như nhau** |
| Kết quả | **Tie** (Hòa) | **Tie** (Hòa) |

**Bài học:** Khi R và F giống nhau → **nên chấp nhận tie**. Đừng cố phân tích "order thứ 3" (third-order recency) vì không thêm được thông tin thực sự.

> "Shame, shame, shame" – Đừng over-analyze patterns khi R và F đã giống nhau!

### 6. Khi nào nên chấp nhận tie?

> Trong phân tích khách hàng, **tie không phải là thất bại** – đôi khi đó là câu trả lời trung thực và đúng nhất khi không có đủ thông tin để phân biệt.

---

> "It's not only a function of **how many donations** did they make... but it's also very important to take into account **when** they made or missed those opportunities."

> "If you voted for Mary, you were doing is making a trade-off between R and F. **Recency trumps frequency**."

> "When we're not necessarily trusting the data, we're looking at the data as an indication of something that's going on **below the surface**."

<div style="page-break-after: always;"></div>

<h2 id="chuong-08">Chương 8 · Buy Till You Die (BTYD) – Mô hình Xác suất Hành vi Khách hàng</h2>

### 1. Triết lý cốt lõi: "As-If Random"

> Mặc dù con người không thực sự "tung đồng xu" để quyết định mua hàng, nhưng **từ góc nhìn bên ngoài**, hành vi của họ **có vẻ như ngẫu nhiên** vì có quá nhiều yếu tố ảnh hưởng mà ta không thể quan sát.

**Ví dụ:** Nhìn từ trên cao xuống, dòng người đi bộ trông như ngẫu nhiên – mỗi người có lý do riêng (rẽ trái vì gần nhà, rẽ phải vì thấy cửa hàng), nhưng từ trên cao ta không thấy lý do đó.

### 2. ⭐ Mô hình "Buy Till You Die" – Hai đồng xu

#### Đồng xu 1: Buy Coin (Đồng xu Mua hàng)

```
Tung đồng xu mỗi period:
  - Heads → Mua hàng / Quyên góp / Hoạt động
  - Tails → Không làm gì
```

#### Đồng xu 2: Death Coin (Đồng xu Rời bỏ)

```
Tung đồng xu mỗi period:
  - Heads → Vẫn còn là khách hàng (tiếp tục flip Buy Coin)
  - Tails → RỜI ĐI VĨNH VIỄN (không quay lại!)
```

**Quy trình mỗi period:**
```
Đầu period: Flip Death Coin
  → Tails: Khách hàng rời đi vĩnh viễn ❌
  → Heads: Vẫn còn → Flip Buy Coin
              → Heads: Mua hàng ✅
              → Tails: Không mua trong period này ⬜
```

### 3. Heterogeneity – Sự khác biệt giữa các khách hàng

> **Key insight:** Không phải tất cả đồng xu đều như nhau! Mỗi người có **đồng xu khác nhau** với xác suất "heads" khác nhau.

| Khách hàng | Buy Coin | Death Coin |
|-----------|---------|-----------|
| Bob | 90% heads (mua rất hay) | 5% tails (ít khi rời đi) |
| Sarah | 5% heads (mua rất ít) | Không biết – có thể đã "die" |
| Khách hàng trung bình | 40% heads | 20% tails |

**Phân phối xác suất có thể có nhiều hình dạng:**
- Đồng đều (uniform)
- Lệch phải (nhiều người có xu hướng mua cao)
- Lệch trái (nhiều người ít mua)
- Hình chữ U (chia thành 2 nhóm rõ ràng)

### 4. Tại sao BTYD tốt hơn Regression cho dự đoán dài hạn?

| Tiêu chí | Regression | BTYD |
|---------|-----------|------|
| Dự đoán ngắn hạn (1 period) | ✅ Tốt nhất | ✅ Tốt |
| Dự đoán dài hạn (nhiều period) | ❌ Hạn chế | ✅ Xuất sắc |
| Cần data đầu vào tương lai | ❌ Có | ✅ Không |
| Kể chuyện về "bên dưới dữ liệu" | ❌ Không | ✅ Có |
| Trả lời câu hỏi "When" | ❌ Khó | ✅ Dễ |

### 5. Thông tin cần thiết của mô hình

> BTYD chỉ cần **R và F** (Recency và Frequency) để hoạt động – đơn giản nhưng cực kỳ mạnh mẽ!

```
Input:  - Recency (khi nào giao dịch gần nhất)
        - Frequency (bao nhiêu lần giao dịch)

Output: - Dự đoán bao nhiêu giao dịch trong tương lai
        - Xác suất còn là "khách hàng sống"
        - Customer Lifetime Value (CLV)
```

---

> "I'm going all the way to that extreme. I'm gonna build this **as-if random model** of customer behavior."

> "Different people are flipping **different coins**. It's not a 50-50 coin for everybody."

> "When this [Death] coin comes up tails, I'm gone and **I'm gone for good**."

> "That gives us what I like to call a **buy till you die model**. These are models that have been around in marketing for close to **30 years now**."

<div style="page-break-after: always;"></div>

<h2 id="chuong-09">Chương 9 · Kết quả Mô hình BTYD – Dự đoán & Xác nhận</h2>

### 1. ⭐ Kết quả dự đoán: Bảng RF (Recency-Frequency)

Bảng dự đoán số lần quyên góp **trong 5 period tiếp theo**:

| Khách hàng | Pattern (6 năm) | Dự đoán BTYD | Thực tế |
|-----------|---------------|-------------|--------|
| **Bob** | 6/6 ✅✅✅✅✅✅ | **3.75** | **3.53** |
| **Sarah** | 0/6 ❌❌❌❌❌❌ | **0.07** | ~0.07 |
| **Mary** | 4/6, cuối = 1 | **2.71** | ~2.71 |
| **Sharmila** | 5/6, cuối = 0 | **1.81** | ~1.81 |

### 2. ⭐ Insight Shock: "Bob không phải siêu nhân"

> Bob đã quyên góp 6/6 lần → Nhiều người đoán **5/5** cho 5 năm tới. Nhưng mô hình dự đoán chỉ **3.75**, và thực tế còn thấp hơn: **3.53!**

**Tại sao?**
- Ngay cả Bob cũng có xác suất "chết" (rời khỏi)
- Ngay cả khi còn là khách hàng, xác suất mua cũng không phải 100%
- **Bài học quan trọng cho doanh nghiệp:** Đừng kỳ vọng quá cao vào nhóm khách hàng tốt nhất!

**Cảnh báo thực tế:**
> Nhiều công ty tạo "President's Gold Medal Club" cho nhóm Bob → Sau đó ngạc nhiên tại sao Bob không còn tốt như trước → Trong khi thực ra đó là **hồi quy về trung bình** tự nhiên!

### 3. Mary (4 lần, gần nhất = 1) vs Sharmila (5 lần, gần nhất = 0)

| | Mary | Sharmila |
|--|------|---------|
| Số lần quyên góp | 4 | 5 |
| Giao dịch gần nhất | Có ✅ | Không ❌ |
| Dự đoán BTYD | **2.71** | **1.81** |
| Chênh lệch | Mary hơn **50%** so với Sharmila! |

> **Bài học xác nhận:** Recency thực sự quan trọng hơn Frequency, và sự chênh lệch là **50% – không nhỏ chút nào!**

### 4. Đánh giá chất lượng mô hình

#### Dự đoán theo Frequency Group:

- Bobs (6/6): Model dự đoán 3.75, Actual = 3.53 → Sai số ~6% ✅
- Tất cả các nhóm khác đều có sai số tương tự nhỏ

#### Dự đoán theo Recency Group:

- Nhìn chung mô hình khớp tốt
- Nhóm không mua gần đây: model hơi "giết chết sớm" (underestimate)

#### Dự đoán tổng thể (Cumulative Purchases):

- **Gần như hoàn hảo** khi nhìn 5 năm tổng thể
- Model bỏ qua 9/11, suy thoái kinh tế... nhưng vẫn dự đoán đúng!

> "This shows you the **power of this as-if random story** – that we can ignore very impactful factors."

### 5. "Alive Probability" – Xác suất còn sống

Mô hình còn cho biết **xác suất khách hàng còn active**:

| Tình huống | Xác suất còn sống |
|-----------|-----------------|
| Mua gần nhất (period 6) | ~100% |
| Sharmila (18/18, skip lần cuối) | **Rất thấp** |
| Sarah (0/6) | Thấp nhưng cao hơn Sharmila! |

> **Insight bất ngờ:** Sarah (không bao giờ mua) có xác suất còn sống **cao hơn** Sharmila (hay mua nhưng dừng đột ngột). Vì:
> - Sarah có thể chỉ có propensity mua rất thấp
> - Sharmila cho thấy dấu hiệu rõ ràng của việc "chết" (drop out)

### 6. Kết quả với Dataset 2 (nonprofit khác, 19 năm)

- Tương tự dataset đầu nhưng dài hơn nhiều
- Thấy rõ heat map về giá trị khách hàng theo R/F
- Xác nhận: Bobs dài hạn (18/18) mà miss lần cuối → rất có thể đã "died"

---

> "Those ones we think would go through the **gates of hell** to stay with us. And we look at what they do in a future period and it's often **much, much less than you think**."

> "If we don't have the **right long-run expectations** for our customers, we're often going to **over or perhaps under invest**."

> "The Marys are worth **50% more** than the Sharmilas."

<div style="page-break-after: always;"></div>

---

## Phần IV – Mở rộng & Ứng dụng Nâng cao

*Các mở rộng của BTYD và ứng dụng ngoài lĩnh vực Marketing.*

---

<h2 id="chuong-10">Chương 10 · Mở rộng Mô hình BTYD – Bells & Whistles</h2>

### 1. Bối cảnh: Zodiac và thực tế kinh doanh

> **Zodiac** là startup ứng dụng các mô hình BTYD vào thực tế. Qua quá trình làm việc với nhiều công ty, giảng viên nhận ra mô hình cơ bản cần được **mở rộng thêm**.

### 2. Mở rộng #1: Time-Varying Covariates (Biến thay đổi theo thời gian)

**Vấn đề:** Mô hình cơ bản bỏ qua các peaks và valleys (đỉnh và đáy) trong doanh số:
- Seasonality (mùa vụ, ví dụ: Giáng sinh)
- Marketing activities
- Competition
- Macroeconomic factors

**Tại sao cần bổ sung?**

| Ảnh hưởng | Hệ quả nếu bỏ qua |
|----------|-----------------|
| Tốt cho dự đoán **tổng hợp** (aggregate) | Mô hình cơ bản vẫn ổn |
| Xấu khi dự đoán **từng khách hàng** | Model **"stretches" heterogeneity** quá mức → Bobs được đánh giá quá cao, Sarahs quá thấp |

> **Kết quả:** Bổ sung time-varying covariates vào BTYD mà không làm chậm tốc độ tính toán đáng kể.

### 3. Mở rộng #2: Clumpiness & Regularity (Tụ cụm & Định kỳ)

Mô hình cơ bản giả định mỗi period độc lập (Markov). Nhưng thực tế:

| Khái niệm | Định nghĩa | Ví dụ |
|-----------|-----------|-------|
| **Regularity** (Định kỳ) | Khách hàng có chu kỳ mua hàng đều đặn | Mua tạp hóa mỗi thứ Ba |
| **Clumpiness** (Tụ cụm) | Xu hướng làm nhiều việc liên tiếp, rồi dừng | Binge-watching Netflix |

> Regularity và Clumpiness là **hai đối cực** – nhưng đều quan trọng và cần được mô hình hóa.

**Hệ quả nếu bỏ qua:** Mô hình dự báo sai, ảnh hưởng đến quyết định marketing.

### 4. Mở rộng #3: Cross-Cohort Effects (Hiệu ứng xuyên Cohort)

**Quy luật thực tế:** Chất lượng khách hàng qua các cohort thường **giảm dần** theo thời gian:

```
Cohort tháng 1: ⭐⭐⭐⭐⭐ (Early adopters – tốt nhất)
Cohort tháng 3: ⭐⭐⭐⭐
Cohort tháng 6: ⭐⭐⭐
Cohort tháng 12: ⭐⭐ (Thị trường bão hòa dần)
```

**Ứng dụng:**
- Cần **ít nhất 10-12 cohort** để phân tích cross-cohort dynamics
- Startups (chỉ 1-2 cohort) khó áp dụng
- Dùng để **dự đoán chất lượng cohort tương lai** trước khi thu nạp

### 5. Mở rộng #4: Dữ liệu đầu vào hạn chế (Limited Data Inputs)

**Vấn đề:** Đôi khi không có transaction log đầy đủ vì:
- Công ty không thu thập/lưu trữ được
- Quá nhiều data
- Quy định pháp lý (GDPR ở EU, CCPA ở California)

**Giải pháp:** Sử dụng **aggregated metrics** thay vì raw data:
- Số khách hàng active
- Tổng số đơn hàng
- % khách hàng mua ≥3 lần

> **Kết quả đáng kinh ngạc:** Với đủ "điểm dữ liệu" đúng loại, kết quả gần như **tương đương** raw data!

---

## Tóm tắt 4 mở rộng chính

```
BTYD Cơ bản
    │
    ├─ #1 Time-Varying Covariates (Mùa vụ, Marketing, Kinh tế)
    ├─ #2 Clumpiness & Regularity (Pattern liên kết giữa các period)
    ├─ #3 Cross-Cohort Effects (Chất lượng thay đổi theo cohort)
    └─ #4 Limited Data Inputs (Aggregated metrics thay vì raw data)
```

---

> "It'll make the **good customers too good**. It'll make the **bad customers too bad** because the model isn't able to capture those differences over time."

> "Those customers you acquire first are **amazing, they're great**. They're the ones who are lining up around the block... Then the next group, slightly worse."

> "We found that if you have the right data points... we can do it **almost as well as if we had all the raw data** in the first place."

<div style="page-break-after: always;"></div>

<h2 id="chuong-11">Chương 11 · Ứng dụng Bất ngờ của BTYD Ngoài Marketing</h2>

### 1. Nguyên tắc: Mô hình BTYD là phổ quát

> Bất kỳ tình huống nào có:
> - Đối tượng **lặp đi lặp lại** một hành động
> - Tại một thời điểm nào đó **dừng hẳn** (vĩnh viễn hoặc dài hạn)
> - Ta quan sát được **Recency và Frequency**
>
> → Có thể áp dụng BTYD!

### 2. ⭐ 5 Ứng dụng Bất ngờ

#### #1: Doctors Without Borders (Bác sĩ Không Biên giới)

| BTYD Customer Analytics | Doctors Without Borders |
|------------------------|------------------------|
| Khách hàng | Bác sĩ tình nguyện |
| Giao dịch (Transaction) | Chuyến công tác ở vùng nguy hiểm |
| "Die" | Không còn nhận nhiệm vụ nữa |
| Mục tiêu | Dự đoán bác sĩ nào sẽ còn tham gia, bao lâu |

> **Kết quả:** Sinh viên Wharton đã dùng BTYD **thắng cuộc thi** phân tích dữ liệu của Doctors Without Borders!

---

#### #2: Animal Tracking (Theo dõi Động vật Hoang dã)

| BTYD Customer Analytics | Animal Tracking |
|------------------------|----------------|
| Khách hàng | Sư tử núi (Mountain Lion) |
| Giao dịch | Mỗi lần đi qua sensor trên cây |
| "Die" | Con vật thực sự chết / di chuyển khỏi vùng |
| Câu hỏi | Con sư tử này còn sống không? Nó có quay lại không? |

> Các nhà nghiên cứu dùng **đúng mô hình BTYD** để theo dõi hành vi động vật!

---

#### #3: Library Books (Sách Thư viện)

| BTYD Customer Analytics | Library Books |
|------------------------|--------------|
| Khách hàng | Cuốn sách |
| Giao dịch | Mỗi lần được mượn |
| "Die" | Sách không còn được mượn nữa |
| Ứng dụng | **Quyết định cuốn sách nào cần giữ vs cất vào kho** |

---

#### #4: Pediatric Asthma (Hen suyễn Trẻ em)

| BTYD Customer Analytics | Pediatric Asthma |
|------------------------|-----------------|
| Khách hàng | Trẻ em bị hen |
| Giao dịch | Mỗi lần kê đơn thuốc xịt |
| "Die" | Hết hen suyễn (khỏi bệnh tự nhiên) |
| Ứng dụng | Dự đoán bé còn cần thuốc bao lâu; phân biệt hen mãn tính vs tạm thời |

> **Tên thay thế:** "Prescribe Until You Don't Need It Anymore" 😄

---

#### #5: Crime Recidivism (Tái phạm tội)

| BTYD Customer Analytics | Crime Recidivism |
|------------------------|-----------------|
| "Khách hàng" | Người có tiền án |
| "Giao dịch" | Mỗi lần phạm tội |
| "Die" | Dừng hẳn không tái phạm |
| Ứng dụng | • Dự đoán ai có nguy cơ tái phạm <br>• Đánh giá hiệu quả chương trình cải tạo |

### 3. Tại sao điều này có giá trị?

1. **Xác nhận tính phổ quát** của mô hình
2. **Cung cấp baseline:** Biết bao nhiêu tội phạm "đáng lẽ" tái phạm để đánh giá hiệu quả chính sách
3. Làm việc **ít nhất tốt bằng** Regression hay Machine Learning

### 4. Preview: Customer-Based Corporate Valuation (CBCV)

> **Tiếp theo:** Dùng BTYD để định giá toàn bộ công ty – không chỉ từng khách hàng!

---

> "These buy till you die models **transcend the idea of customer analytics**. It's kind of life in general."

> "Given the transactions... in this case, the volunteer assignments that you've taken on. Given how many have done, can we make projections about how many more you'll do and for how long? That sounds an awful lot like **buy till you die**."

> "The model will work well... give us some really good forecast... work at least as well as regression or machine learning."

<div style="page-break-after: always;"></div>

---

## Phần V – Machine Learning & Định giá Doanh nghiệp

*So sánh BTYD với ML và ứng dụng Customer-Based Corporate Valuation.*

---

<h2 id="chuong-12">Chương 12 · BTYD vs Machine Learning – So sánh & Bổ sung nhau</h2>

### 1. Machine Learning giỏi gì? (Chỉ 2 thứ, nhưng rất quan trọng)

#### Thing #1: Phân loại vào "Buckets" (Buckets Classification)

> Machine Learning xuất sắc trong **các câu hỏi Yes/No**:
> - Khách hàng này có phải credit risk tốt không?
> - Khách hàng này có churn trong kỳ tới không?
> - Khách hàng này có mua hàng năm tới không?
> - Trong 3 thương hiệu, khách hàng sẽ chọn cái nào?

**Quy tắc:** Nếu câu hỏi có thể **đóng khung thành bucket**, dùng Machine Learning!

#### Thing #2: Giải thích biến nào quan trọng (Feature Importance)

> ML nói với bạn: "X variables nào **kết hợp tốt nhất** để phân loại đúng?"

---

### 2. BTYD (Probability Models) giỏi gì?

BTYD tốt hơn Machine Learning khi:

| Điều kiện | Ví dụ |
|----------|-------|
| **"When" questions** (câu hỏi về thời gian) | Khi nào khách hàng churn? |
| **Longitudinal questions** (dài hạn) | Khách hàng sẽ mua bao nhiêu lần trong 15 năm? |
| **Long horizon + granular inferences** | Bob vs Sarah trong 10 năm nữa |

---

### 3. ⭐ Ma trận So sánh

| Câu hỏi | Machine Learning | BTYD |
|---------|-----------------|------|
| "Khách hàng có churn kỳ này không?" | ✅ Tốt nhất | ✅ Tốt |
| "Khi nào khách hàng sẽ churn?" | ❌ Hạn chế | ✅ Xuất sắc |
| "Trong 15 năm sẽ mua bao nhiêu?" | ❌ | ✅ |
| Phân loại nhóm khách hàng | ✅ Xuất sắc | ⬜ Có thể |
| Giải thích biến nào quan trọng | ✅ | ❌ |
| Mô hình hóa hành vi theo thời gian | ❌ | ✅ |

---

### 4. ⭐ Kết hợp BTYD + Machine Learning: "1-2 Punch"

#### Phương pháp 1: BTYD tính CLV → ML phân loại

```
BTYD → CLV cho từng khách hàng
         ↓
ML → Phân loại: Ai là High Value vs Low Value?
         ↓
ML → Tìm đặc điểm phân biệt 2 nhóm
         ↓
Ứng dụng: "Khách hàng mới này thuộc nhóm nào?"
```

#### Phương pháp 2: BTYD → Residuals → ML phân tích

```
BTYD → Dự đoán baseline
         ↓
Tính Residuals (Over vs Under forecast)
         ↓
ML → Tìm X variables liên quan đến sai số
         ↓
Insight: "Yếu tố nào khiến mô hình over/under estimate?"
```

**Ý nghĩa:**
- BTYD: Capture baseline behavior (hành vi nền tảng)
- ML: Giải thích sai số (những gì ngoài baseline)

---

### 5. Khi nào dùng cái nào?

```
Câu hỏi quản lý
      │
      ▼
Có thể đóng khung thành Yes/No?
   │                │
  Có               Không
   │                │
   ▼                ▼
Machine           BTYD +
Learning        Probability
(Best!)           Models
      │          │
      └────┬─────┘
           ▼
    Có thể kết hợp
    cả hai (1-2 Punch)
```

---

> "Machine learning is good at **two things**. Only two things. Turns out, though, that there are really, really important valuable things."

> "Anytime we can take a managerial problem and break it down into a **bucket type question**, will they or won't they – **you can't beat machine learning**."

> "There's a beautiful **complementarity** between the two different approaches."

> "**Bucket type questions** go with the machine learning. **Longitudinal long horizon** with granular inferences – these more probabilistic models are going to tend to work a little bit better."

<div style="page-break-after: always;"></div>

<h2 id="chuong-13">Chương 13 · Customer-Based Corporate Valuation (CBCV) – Định giá Công ty từ Dữ liệu Khách hàng</h2>

### 1. Nguồn gốc ý tưởng CBCV

> Một công ty **private equity** yêu cầu: "Chúng tôi không cần dashboard. Hãy tính **tổng tất cả CLV** để biết công ty đáng giá bao nhiêu."

**Câu hỏi cốt lõi:** Thay vì nhìn từ trên xuống (balance sheet, income statement), hãy nhìn **từ dưới lên** (từng khách hàng):
> "Mỗi đồng doanh thu của công ty đều đến từ một khách hàng. Nếu tôi có thể dự đoán hành vi của tất cả khách hàng, tôi biết công ty đáng giá bao nhiêu."

### 2. Logic của CBCV

```
Dự đoán số khách hàng sẽ được thu nạp
         ↓
    [BTYD Model]
         ↓
Dự đoán mỗi khách hàng:
  ├─ Sẽ ở lại bao lâu?
  ├─ Sẽ mua bao nhiêu lần?
  └─ Sẽ chi bao nhiêu mỗi lần?
         ↓
    Tổng hợp → Tổng Doanh thu dự báo
         ↓
    Chiết khấu → Giá trị hiện tại (Corporate Value)
```

### 3. ⭐ Mô hình tổng hợp trong CBCV

| Mô hình | Dự đoán cái gì |
|---------|--------------|
| **Acquisition Model** | Bao nhiêu khách hàng mới sẽ được thu nạp? |
| **BTYD Model** | Khách hàng sẽ ở lại bao lâu và mua bao nhiêu lần? |
| **Spend Model** | Mỗi lần mua, họ chi bao nhiêu? |

### 4. Theta Equity Partners

> Công ty do giảng viên Fader và học trò **Dan McCarthy** đồng sáng lập, chuyên về CBCV.

**Khách hàng:**
- Private equity firms (mua/bán công ty)
- Hedge funds (đầu tư vào cổ phiếu)
- Công ty muốn tự đánh giá giá trị

### 5. Hai tình huống dữ liệu

#### Tình huống 1: Có đầy đủ Transaction Log

→ Chạy BTYD trực tiếp → Kết quả tốt nhất

#### Tình huống 2: Chỉ có Aggregated Metrics (từ báo cáo công khai)

→ Áp dụng kỹ thuật **Reverse Engineering**:
- Lấy các metrics công ty đã công bố (số khách hàng active, tổng đơn hàng...)
- "Match up" với formulas từ BTYD model
- Rút ra parameters → Tính CLV

### 6. Ý nghĩa Cách mạng

**Vấn đề hiện tại:**
- Balance sheet, income statement **không phản ánh** giá trị khách hàng trung thành
- Nhà đầu tư không thấy được "customer asset"

**Mục tiêu của CBCV:**
- Thuyết phục Finance department, CFO về giá trị của customer metrics
- Vận động để các công ty **công khai customer metrics** theo chuẩn
- Viết thư lên **Financial Accounting Standards Board (FASB)**

### 7. Liên hệ với NPS (Net Promoter Score)

> **Rob Markey (Bain & Company)** – người tạo ra NPS – đã hợp tác với giảng viên:
- NPS đo lường **thái độ** (attitudinal): "Bạn có giới thiệu chúng tôi không?"
- Customer metrics CBCV đo lường **hành vi** (behavioral): Số khách active, số đơn hàng...
- **Hai cái bổ sung cho nhau!**

---

> "Every penny that the company brings in... is coming through a **customer**. If we can project those different kinds of behaviors... that tells us the **value of the company**."

> "I'm a marketing professor, but we're trying to **revolutionize finance** through customer-based corporate valuation."

> "If I can win over **finance**... I can work on every different part of the organization."

> "Why don't we **tighten it up?** Why don't we formalize it? Why don't we **agree upon a certain set of metrics** that should be disclosed?"

<div style="page-break-after: always;"></div>

<h2 id="chuong-14">Chương 14 · Case Study – CBCV với Farfetch (IPO Analysis)</h2>

### 1. Farfetch là gì?

| Thông tin | Chi tiết |
|---------|---------|
| Công ty | Farfetch |
| Loại | Online luxury marketplace |
| Trụ sở | Anh Quốc |
| IPO | 2018 (F-1 filing – foreign company) |

### 2. Vấn đề với IPO Metrics truyền thống

> Khi công ty IPO, họ công bố **"trophy metrics"** – các số liệu đẹp nhưng không nói lên nhiều:
> - Nhà đầu tư nhìn vào: "Okay. Yeah. Fine. Whatever."
> - Không đủ để đánh giá chính xác giá trị công ty

**Câu hỏi:** Liệu ta có thể dùng những con số ít ỏi này để **reverse-engineer** ra giá trị thực?

### 3. ⭐ Reverse Engineering với BTYD

**Bước 1:** Lấy các metrics từ F-1 filing của Farfetch:
- Số active customers
- Số đơn hàng
- Gross Merchandise Volume (GMV) theo cohort

**Bước 2:** Không phải tìm mô hình "fit data tốt nhất" (như ML):
> "Tôi **biết trước** đây là mô hình BTYD đúng. Tôi không nhìn vào data để quyết định – tôi biết trong lòng mình đây là model đúng."

**Bước 3:** Match observed metrics với BTYD model formulas → Rút ra parameters

### 4. Kết quả kiểm chứng

Mô hình **khớp xuất sắc** với dữ liệu Farfetch:

| Metric | Fit Quality |
|--------|------------|
| Active customers count | ✅ Xuất sắc |
| Total orders | ✅ Xuất sắc |
| Cohort GMV curves | ✅ Xuất sắc |

> "If you look at the lower left, you can see how **amazingly well** the Buy Till You Die model picks up on it."

### 5. ⭐ Retention Curve và Insight về Heterogeneity

Biểu đồ retention của Farfetch có dạng:
```
100% ─┐
      │\
      │  \
      │    \___________
      │                ─────────
0%  ──┴─────────────────────────→ Time
      ↑ Steep drop then levels off
```

**Ý nghĩa:** Khách hàng rất **heterogeneous** (đa dạng):
- Nhóm 1: Mua 1 lần rồi đi → "One-time buyers" nhiều
- Nhóm 2: Khách hàng thực sự trung thành → Ở lại gần như mãi mãi

> **"Leveling off"** = Có nhóm khách hàng với Customer Lifetime Value rất cao – đây là **"customer asset"** mà Farfetch sở hữu!

### 6. Bốn hành vi được dự đoán từ CBCV

```
1. Customer Acquisition: Bao nhiêu khách hàng mới sẽ được thu nạp?
2. Customer Retention: Họ sẽ ở lại bao lâu?
3. Purchase Frequency: Họ sẽ mua bao nhiêu lần?
4. Spend per Purchase: Mỗi lần chi bao nhiêu?
                    ↓
          Tổng Doanh thu dự báo
                    ↓
             Giá cổ phiếu!
```

### 7. Kết quả thực tế: Định giá Farfetch

| Thời điểm | Giá |
|----------|-----|
| 1 tháng trước IPO – Theta ước tính | **~$20/cổ phiếu** |
| Khi mở cửa giao dịch | Cao hơn nhiều (thị trường hype) |
| Sau đó | Giảm về gần $20 |

**Lesson:** Mô hình BTYD/CBCV cho giá trị **"fair value"** dựa trên fundamentals khách hàng, không bị ảnh hưởng bởi cảm xúc thị trường.

### 8. Các công ty khác đã phân tích

Theta Equity Partners đã làm tương tự với:
- **Slack** (enterprise SaaS)
- **Lyft** (ride-sharing)
- **Revolve** (women's clothing)

---

```
Week 1: Dữ liệu Khách hàng (Types of Data)
                    ↓
Week 2: Predictive Analytics
         │
         ├─ Regression Analysis (Short-term, 1 period)
         │     ├─ Simple Regression
         │     ├─ Multiple Regression
         │     └─ RFM Framework
         │
         └─ Probability Models (Long-term, multi-period)
               ├─ Buy Till You Die (BTYD) / BG-BB
               │     ├─ Coin 1: Buy Coin (Purchase propensity)
               │     └─ Coin 2: Death Coin (Dropout)
               ├─ Model Extensions
               │     ├─ Time-varying covariates
               │     ├─ Clumpiness & Regularity
               │     └─ Cross-cohort effects
               ├─ Applications
               │     ├─ Nonprofit donors
               │     ├─ Animal tracking
               │     ├─ Medical (asthma, crime)
               │     └─ Library books
               └─ CBCV (Customer-Based Corporate Valuation)
                     └─ IPO Analysis (Farfetch, Lyft, Slack...)
```

---

> "I know in my **heart of hearts** that Buy Till You Die is the right model for them. I'm not looking at the data to decide."

> "**Nothing special about Farfetch.** We've done the same thing with Slack, Lyft, Revolve."

> "I hope that you've learned a lot about **Buy Till You Die**. I hope you've learned a thing or two about just **modeling in general**."

> "It is your own questions, your own feedback... that motivated me to put this additional content together. **Let's keep in touch.**"

<div style="page-break-after: always;"></div>
