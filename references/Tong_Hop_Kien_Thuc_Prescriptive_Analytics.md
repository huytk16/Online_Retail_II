# TÀI LIỆU THAM KHẢO: PHÂN TÍCH CHỈ ĐỊNH (PRESCRIPTIVE ANALYTICS)
> **Chuyên ngành:** Phân tích Dữ liệu Khách hàng (Customer Analytics)  
> **Phương pháp nghiên cứu:** Tối ưu hóa quyết định dựa trên dữ liệu (Data-driven Decision Optimization)

---

## Mục lục
- [Phần I: Tổng quan về Phân tích Chỉ định (Prescriptive Analytics)](#phan-i-tong-quan-ve-phan-tich-chi-dinh-prescriptive-analytics)
- [Phần II: Tối ưu hóa Doanh thu (Revenue Maximization)](#phan-ii-toi-uu-hoa-doanh-thu-revenue-maximization)
- [Phần III: Tối ưu hóa Lợi nhuận (Profit Maximization) & Nguyên lý MR = MC](#phan-iii-toi-uu-hoa-loi-nhuan-profit-maximization-nguyen-ly-mr-mc)
- [Phần IV: Cấu trúc Thị trường & Chiến lược Định giá Gói (Bundling)](#phan-iv-cau-truc-thi-truong-chien-luoc-dinh-gia-goi-bundling)
- [Phần V: Tương tác Chiến lược & Mô hình Quảng cáo Trực tuyến](#phan-v-tuong-tac-chien-luoc-mo-hinh-quang-cao-truc-tuyen)
- [Phần VI: Phân tích Nhân quả & Thiết kế Thực nghiệm Kiểm chứng](#phan-vi-phan-tich-nhan-qua-thiet-ke-thuc-nghiem-kiem-chung)

---

<div class='page-break'></div>

## Phần I: Tổng quan về Phân tích Chỉ định (Prescriptive Analytics)

### 1. Phân loại các cấp độ Phân tích Dữ liệu (Data Analytics)
Trong khoa học dữ liệu và phân tích kinh doanh, tiến trình khai thác dữ liệu được chia làm ba cấp độ chính:

*   **Phân tích Mô tả (Descriptive Analytics):** Tập trung thu thập, xử lý dữ liệu lịch sử và ánh xạ chúng thành các mô hình trực quan giúp hiểu rõ các xu hướng và hành vi đã diễn ra (ví dụ: vẽ đường cầu từ dữ liệu bán hàng quá khứ).
*   **Phân tích Dự đoán (Predictive Analytics):** Sử dụng các mô hình thống kê và học máy để dự báo hành vi tương lai của đối tượng dựa trên hành vi quá khứ (ví dụ: dự đoán lượng cầu của khách hàng tại các mức giá khác nhau).
*   **Phân tích Chỉ định (Prescriptive Analytics):** Cấp độ cao nhất, kết hợp kết quả từ hai cấp độ trên để đưa ra các khuyến nghị hành động cụ thể cho doanh nghiệp nhằm thay đổi hành vi của khách hàng và tối ưu hóa kết quả kinh doanh.

### 2. Khung phân tích (Framework) 3 thành phần của Bài toán Chỉ định
Một bài toán phân tích chỉ định tiêu chuẩn được cấu thành bởi ba thành phần cốt lõi:

$$\text{Bài toán Chỉ định} = \text{Mục tiêu} + \text{Hành động} + \text{Mô hình}$$

*   **Mục tiêu (Objective / Goal):** Chỉ số mà doanh nghiệp mong muốn tối đa hóa (ví dụ: sản lượng, doanh thu, lợi nhuận) hoặc tối thiểu hóa (ví dụ: chi phí, rủi ro).
*   **Hành động (Actions):** Các biến số quyết định nằm trong tầm kiểm soát của doanh nghiệp (ví dụ: giá bán, ngân sách quảng cáo, danh mục sản phẩm).
*   **Mô hình (Model):** Hàm số hoặc hệ thống toán học mô tả cách thức hành động tác động và làm thay đổi chỉ số mục tiêu.

### 3. Bài toán Định giá Cơ bản: Tối đa hóa Sản lượng
*   **Mục tiêu:** Tối đa hóa sản lượng tiêu thụ ($Q$).
*   **Hành động:** Thay đổi mức giá bán ($P$).
*   **Mô hình:** Đường cầu tuyến tính thu được từ thực nghiệm hồi quy: 
    $$Q = f(P)$$ 
    Với đặc tính: Giá tăng thì sản lượng giảm và ngược lại.
*   **Phân tích tối ưu:** 
    Để bán được nhiều hàng nhất, doanh nghiệp áp dụng phương trình hồi quy và tiến hành ngoại suy (extrapolation) về mức giá $P = 0$. Tại đây, mô hình cho thấy lượng cầu đạt cực đại ($Q = 10.13$ đơn vị). Như vậy, dưới mục tiêu sản lượng thuần túy, khuyến nghị đưa ra là miễn phí sản phẩm.

---

<div class='page-break'></div>

## Phần II: Tối ưu hóa Doanh thu (Revenue Maximization)

### 1. Cơ chế và Công thức Doanh thu
Khi mục tiêu thay đổi từ sản lượng sang tối đa hóa doanh thu ($R$), mô hình định giá trở nên phức tạp hơn do sự xuất hiện của hai lực tác động ngược chiều.

*   **Công thức tính doanh thu:**
    $$R = P \times Q(P)$$
    Trong đó sản lượng $Q$ là một hàm phụ thuộc vào giá $P$.

### 2. Hiện tượng Đánh đổi (Trade-off) trong Định giá
Sự biến động của giá bán tác động trực tiếp và gián tiếp lên doanh thu thông qua hai chiều hướng:

*   **Hiệu ứng giảm giá:** 
    Khi giảm giá bán ($P \downarrow$), sản lượng tiêu thụ tăng ($Q \uparrow$) nhưng số tiền thu về trên mỗi đơn vị bán ra lại thấp đi. Doanh thu tổng hợp có thể tăng hoặc giảm tùy thuộc vào tốc độ tăng của sản lượng so với tốc độ giảm của giá.
*   **Hiệu ứng tăng giá:** 
    Khi tăng giá bán ($P \uparrow$), số tiền thu về trên mỗi đơn vị tăng lên nhưng sản lượng tiêu thụ lại giảm ($Q \downarrow$). 

Mối liên hệ phi tuyến này tạo ra một **đường cong doanh thu dạng hình chuông (hump-shaped)** trên đồ thị, biểu thị doanh thu tăng dần đến một điểm đỉnh rồi đi xuống.

### 3. Phương pháp Xác định Mức giá Tối ưu Doanh thu
Doanh nghiệp có thể xác định mức giá tối ưu bằng hai phương pháp:

*   **Phương pháp lập bảng dữ liệu rời rạc (Bảng phân tích độ nhạy doanh thu):**
    
    | Mức giá ($P$) | Lượng cầu ước lượng ($Q$) | Doanh thu dự kiến ($R = P \times Q$) |
    | :--- | :--- | :--- |
    | $3.00 | 7.43 | $22.29 |
    | ... | ... | ... |
    | **$5.50** | **...** | **Doanh thu đạt cực đại** |
    | $6.00 | ... | ... |

*   **Phương pháp đồ thị:** Vẽ đường cong doanh thu theo biến giá. Mức giá tối ưu được xác định tại đỉnh của parabol doanh thu, tương ứng với giá trị xấp xỉ **$5.50**.

---

<div class='page-break'></div>

## Phần III: Tối ưu hóa Lợi nhuận (Profit Maximization) & Nguyên lý MR = MC

### 1. Mối quan hệ giữa Chi phí, Doanh thu và Lợi nhuận
Lợi nhuận ($\pi$) mới là mục tiêu tối thượng của hầu hết các doanh nghiệp. Tối đa doanh thu không đồng nghĩa với tối đa lợi nhuận vì chưa tính đến chi phí sản xuất ($C$).

*   **Công thức lợi nhuận:**
    $$\pi = R - C = [P \times Q(P)] - [c \times Q(P)]$$
    *(Trong đó $c$ là chi phí biến đổi trên mỗi đơn vị sản phẩm - Marginal Cost).*
*   **Đặc điểm biên giới hạn:** 
    Nếu đặt giá bán quá thấp để kích cầu, sản lượng tăng cao kéo theo tổng chi phí sản xuất tăng lớn hơn tổng doanh thu, dẫn đến lợi nhuận bị âm (lỗ).

### 2. Nguyên lý Doanh thu Biên bằng Chi phí Biên (MR = MC)
Để tìm điểm tối ưu lợi nhuận mà không cần vẽ đồ thị phức tạp, kinh tế học áp dụng nguyên lý phân tích biên:

*   **Doanh thu biên (Marginal Revenue - MR):** Doanh thu tăng thêm khi bán thêm 1 đơn vị sản phẩm.
*   **Chi phí biên (Marginal Cost - MC):** Chi phí tăng thêm để sản xuất thêm 1 đơn vị sản phẩm.

$$\text{Điều kiện tối ưu hóa lợi nhuận:} \quad MR = MC$$

*   **Nếu $MR > MC$:** Doanh nghiệp nên tiếp tục tăng sản lượng (bằng cách điều chỉnh giá phù hợp) vì đơn vị bán thêm vẫn đóng góp tích cực vào lợi nhuận.
*   **Nếu $MR < MC$:** Doanh nghiệp đã sản xuất quá mức tối ưu, chi phí sản xuất đơn vị mới cao hơn doanh thu thu về.

### 3. Phân tích Thực nghiệm Incremental Price
Xem xét ví tế khi chi phí sản xuất mỗi sản phẩm là $c = $2$:

*   **Kịch bản 1: Tăng giá bán từ $1.50 lên $2.00**
    *   Sự thay đổi doanh thu ($\Delta R$): +$3.49
    *   Sự thay đổi chi phí ($\Delta C$): -$0.90 (do giá tăng nên sản lượng giảm, dẫn đến giảm chi phí sản xuất)
    *   Biến động lợi nhuận ($\Delta \pi$): $\Delta R - \Delta C = 3.49 - (-0.90) = +$4.39. Lợi nhuận tăng, hành động tăng giá là hợp lý.
*   **Kịch bản 2: Tăng giá bán từ $6.50 lên $7.00**
    *   Sự thay đổi doanh thu ($\Delta R$): -$1.01
    *   Sự thay đổi chi phí ($\Delta C$): -$0.90
    *   Biến động lợi nhuận ($\Delta \pi$): -$1.01 - (-0.90) = -$0.11. Lợi nhuận giảm, hành động tăng giá là bất hợp lý.

**Kết luận tối ưu:** Mức giá tối ưu lợi nhuận nằm tại điểm lợi nhuận biên bằng 0, tương ứng với giá trị xấp xỉ **$6.50** (cao hơn mức giá tối ưu doanh thu $5.50).

---

<div class='page-break'></div>

## Phần IV: Cấu trúc Thị trường & Chiến lược Định giá Gói (Bundling)

### 1. Vai trò của Cấu trúc Thị trường trong Định giá
Khuyến nghị định giá phụ thuộc rất lớn vào giả định về cấu trúc khách hàng trên thị trường:
*   **Thị trường nhiều người mua (mỗi người mua tối đa 1 đơn vị):** Doanh nghiệp chỉ có thể áp dụng chiến lược một giá (single-pricing) chung cho toàn bộ thị trường. Mức giá tối ưu lợi nhuận duy trì ở mức $6.50.
*   **Thị trường một người mua duy nhất (hoặc người mua có nhu cầu tiêu thụ nhiều đơn vị):** Doanh nghiệp xuất hiện cơ hội áp dụng chiến lược **Phân biệt giá (Price Discrimination)** và **Định giá gói (Bundling)**.

### 2. Mức sẵn lòng chi trả (Willingness to Pay - WTP)
*   **Quy luật lợi ích cận biên giảm dần (Diminishing Marginal Utility):** 
    Người tiêu dùng sẵn lòng trả mức giá cao cho sản phẩm đầu tiên, nhưng mức sẵn lòng chi trả (WTP) sẽ giảm dần đối với các sản phẩm thứ 2, thứ 3 tiếp theo.
*   **Định lượng WTP:** WTP cho mỗi đơn vị sản phẩm bổ sung được tính bằng diện tích hình thang dưới đường cầu tại khoảng sản lượng tương ứng.

### 3. Chiến lược Định giá Gói (Bundling)
Định giá gói là chiến lược đưa ra lời đề nghị "mua cả gói hoặc không mua gì" (take-it-or-leave-it). Giá của gói được đặt bằng tổng mức sẵn lòng chi trả tích lũy của khách hàng cho đến khi WTP cận biên giảm xuống bằng đúng chi phí biên sản xuất sản phẩm ($c = $2$).

#### So sánh hiệu quả kinh tế:
*   **Chiến lược một giá:** Bán lẻ sản phẩm với giá $6.50. Sản lượng bán ra thấp, lợi nhuận đạt khoảng **$18.00 - $20.00**.
*   **Chiến lược bán gói tối ưu (Bundle pricing):**
    *   Cấu phần gói: **8.5 đơn vị sản phẩm**.
    *   Giá bán gói: **$55.53** (bằng tổng WTP tích lũy của 8.5 đơn vị).
    *   Tổng chi phí sản xuất: $8.5 \times $2 = $17.00$.
    *   Lợi nhuận thu về: $55.53 - $17.00 = **$38.53**.

> 💡 **Nhận xét khoa học:** Chiến lược định giá gói giúp doanh nghiệp chuyển dịch toàn bộ thặng dư tiêu dùng (consumer surplus) thành thặng dư sản xuất (producer surplus), mang lại mức lợi nhuận gần **gấp đôi** so với chiến lược đơn giá.

---

<div class='page-break'></div>

## Phần V: Tương tác Chiến lược & Mô hình Quảng cáo Trực tuyến

### 1. Cạnh tranh Thị trường và Tương tác Chiến lược
Trong các mô hình trước, doanh nghiệp được giả định hoạt động độc lập. Trên thực tế, thị trường luôn tồn tại sự cạnh tranh:

*   **Tương tác chiến lược (Strategic Interaction):** Quyết định thay đổi giá của doanh nghiệp A sẽ kích hoạt phản ứng thay đổi giá của đối thủ cạnh tranh B.
*   **Hậu quả của việc thiếu phân tích cạnh tranh:** Nếu doanh nghiệp liên tục hạ giá để giành thị phần mà không tính đến phản ứng của đối thủ, thị trường sẽ rơi vào một **cuộc chiến giá cả (price war)**, đẩy lợi nhuận của toàn ngành về mức 0.
*   **Giải pháp:** Áp dụng **Lý thuyết trò chơi (Game Theory)** và các mô hình **Tổ chức công nghiệp (Industrial Organization - IO)** để dự báo trạng thái cân bằng thị trường (Nash Equilibrium).

### 2. Mô hình Quảng cáo Trực tuyến và Click-Through Rate (CTR)
Trong phân tích marketing trực tuyến, doanh nghiệp cần tối ưu hóa phân bổ quảng cáo thông qua việc đo lường hiệu quả kênh:

*   **Tỷ lệ nhấp chuột (Click-Through Rate - CTR):**
    $$CTR = \frac{\text{Số lượt nhấp chuột (Clicks)}}{\text{Số lượt hiển thị (Impressions)}} \times 100\%$$
*   **Hiện tượng ghi nhận trên dữ liệu quan sát:**
    Dữ liệu thô từ các chiến dịch quảng cáo thường cho thấy: Khách hàng tiếp xúc với quảng cáo trên càng nhiều kênh (0, 1, 2, 3+ kênh) thì CTR trung bình càng cao. Điều này dễ dẫn đến khuyến nghị sai lầm là tăng tối đa tần suất hiển thị trên mọi website.

---

<div class='page-break'></div>

## Phần VI: Phân tích Nhân quả & Thiết kế Thực nghiệm Kiểm chứng

### 1. Thiên lệch Lựa chọn (Selection Bias) trong Quảng cáo
Mối quan hệ đồng biến giữa số lượng kênh quảng cáo hiển thị và CTR cao trong thực tế bị nhiễu do hành vi của các mạng quảng cáo (Ad Networks):

```
Ad Network muốn tối đa hóa CTR để tính phí dịch vụ cao
  → Sử dụng thuật toán tự động nhận diện nhóm khách hàng mục tiêu cao
    → Hiển thị quảng cáo cho những người vốn ĐÃ quyết định mua hàng
      → Dữ liệu thô ghi nhận CTR cao (nhưng không thực chất)
```

Đây là hiện tượng **Thiên lệch lựa chọn (Selection Bias)**. Sự tương quan giữa quảng cáo và hành vi nhấp chuột của người dùng không phản ánh mối quan hệ nhân quả.

### 2. Thiết kế Thực nghiệm Kiểm chứng Nhân quả (Natural Experiment)
Để bóc tách tác động thực sự của quảng cáo, một thực nghiệm đã được thiết lập: Chỉ hiển thị quảng cáo cho nhóm người dùng đã ghé thăm trang web của nhà quảng cáo (nhóm có ý định mua hàng cao sẵn).

*   **Kết quả thực nghiệm:**
    *   **Hiển thị 1 quảng cáo đầu tiên:** Ghi nhận CTR tăng thực chất. Quảng cáo đóng vai trò gợi nhớ sản phẩm (nhắc nhở giỏ hàng bị bỏ quên).
    *   **Hiển thị từ quảng cáo thứ 2 trở đi:** CTR không tăng thêm và hội tụ về mức cơ bản (baseline). 

> ⚠️ **Lưu ý cốt lõi:** Việc hiển thị quảng cáo lặp đi lặp lại nhiều lần không tạo ra thêm hành vi nhấp chuột mới. Việc ad network hiển thị nhiều quảng cáo chỉ là hành vi nhắm vào người dùng có sẵn thói quen nhấp chuột để thu tiền nhà quảng cáo.

### 3. Nguyên tắc Phân tích Nhân quả trong Prescriptive Analytics
*   **Tương quan không phải Nhân quả (Correlation is not Causation):** Không bao giờ được suy diễn trực tiếp mối quan hệ nhân quả từ dữ liệu quan sát lịch sử mà không hiểu rõ cơ chế thu thập dữ liệu và hành vi của các bên trung gian.
*   **Thực nghiệm hóa (Experimentation):** Để đưa ra chỉ định hành động chính xác, doanh nghiệp cần thiết kế các thực nghiệm ngẫu nhiên kiểm soát (A/B Testing) nhằm loại bỏ các yếu tố nhiễu và đo lường chính xác tác động biên thực tế của hành động lên mục tiêu.

---
