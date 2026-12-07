# BÁO CÁO THỰC HÀNH LAB 1 – FIT4112
**Họ và tên:** Lê Quốc Việt  
**Lớp / Mã SV:** CNTT18-08 – 1871020648  
**Tên bài:** Khai phá luật kết hợp từ giỏ hàng (Apriori)  

---

## Phần A – Tiền xử lý dữ liệu và tạo ma trận Basket

### 1. Kết quả làm sạch dữ liệu (`01_preprocessing_and_eda.ipynb`)
- **Số dòng dữ liệu ban đầu:** `153` dòng (`44` hóa đơn)[cite: 12].
- **Số dòng sau khi làm sạch:** `148` dòng (`40` hóa đơn hợp lệ), loại bỏ `5` dòng không hợp lệ[cite: 12].
- **Lý do lọc các giao dịch không hợp lệ:**
  - *Hóa đơn hủy (mã `InvoiceNo` bắt đầu bằng chữ `C`):* Phản ánh các đơn hàng đã bị hủy/hoàn trả, nếu giữ lại sẽ làm sai lệch nhu cầu mua sắm thực tế.
  - *Số lượng (`Quantity <= 0`) hoặc đơn giá (`UnitPrice <= 0`):* Thường là lỗi nhập liệu, hàng tặng kèm hoặc điều chỉnh kho, không phản ánh giao dịch mua bán thông thường.
  - *Dữ liệu thiếu (`NaN`) hoặc ngoài phạm vi thị trường `United Kingdom`:* Loại bỏ để đảm bảo tính đồng nhất khi gom nhóm sản phẩm theo hóa đơn (`InvoiceNo`).

### 2. Ma trận Basket (`02_basket_preparation.ipynb`)
Kích thước ma trận basket thu được là `(40, 9)` (40 hóa đơn $\times$ 9 sản phẩm), tỷ lệ ô có sản phẩm là `0.4111`[cite: 14].

**5 hàng đầu tiên của ma trận `basket_bool`:**

| InvoiceNo | Apples | Bread | Butter | Coffee | Cookies | Eggs | Milk | Rice | Tea |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **600001** | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| **600002** | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| **600003** | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| **600004** | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| **600005** | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

*(Ghi chú: Có thể đính kèm thêm ảnh chụp màn hình Cell `[9]` của Notebook 02 vào bản PDF)*[cite: 14].

- **Giải thích cấu trúc:**
  - **Một hàng:** Đại diện cho **một hóa đơn mua hàng** (`InvoiceNo`) — tức một giỏ hàng hoàn chỉnh của khách tại một lần thanh toán[cite: 14].
  - **Một cột:** Đại diện cho **một mặt hàng/sản phẩm** cụ thể (`Apples`, `Bread`, `Butter`, `Coffee`, `Cookies`, `Eggs`, `Milk`, `Rice`, `Tea`)[cite: 14].
  - **Giá trị `0 / 1`:** `1` cho biết hóa đơn đó **có mua** sản phẩm tương ứng (không tính mua bao nhiêu đơn vị); `0` cho biết hóa đơn đó **không mua** sản phẩm đó[cite: 14]. Thuật toán Apriori chỉ xét sự đồng xuất hiện của các sản phẩm trong cùng một giỏ hàng nên dữ liệu cần chuẩn hóa về dạng nhị phân `0/1`[cite: 14].

### 3. Xác nhận kết quả đầu ra (`03_apriori_rules.ipynb`)
Đã chạy tuần tự cả 3 notebook và hệ thống đã lưu đầy đủ 3 file trung gian/kết quả trong thư mục `data/processed/`:
- `cleaned_transactions.csv`[cite: 13]
- `basket_bool.csv`[cite: 14]
- `association_rules.csv`[cite: 17]

---

## Phần B – Kết quả khai phá luật và so sánh `min_support`

### 1. Bảng 5 luật kết hợp tiêu biểu (trích từ `rules_view` của Notebook 03)

| STT | Tiền đề (Antecedents) | Kết quả (Consequents) | Support | Confidence | Lift |
|:---:|---|---|---:|---:|---:|
| 1 | `Rice, Tea` | `Eggs` | `0.20` | `1.000` | `5.000` |
| 2 | `Eggs` | `Rice, Tea` | `0.20` | `1.000` | `5.000` |
| 3 | `Eggs` | `Rice` | `0.20` | `1.000` | `4.000` |
| 4 | `Bread, Eggs` | `Rice` | `0.20` | `1.000` | `4.000` |
| 5 | `Coffee` | `Milk` | `0.25` | `1.000` | `3.077` |

*(Số liệu thực tế từ bảng `rules_view` trong Notebook 03 của bạn)*.

### 2. So sánh hai cấu hình `MIN_SUPPORT` trên dữ liệu demo

| Ngưỡng `min_support` | Số tập mục phổ biến (Itemsets) | Số luật kết hợp (Rules) |
|:---:|---:|---:|
| `0.10` | `[Điền số chạy ra ở mức 0.10]` | `[Điền số chạy ra ở mức 0.10]` |
| `0.20` | `35` | `64` |

- **Nhận xét vì sao tăng `min_support` làm giảm số luật:** `min_support` quy định tỷ lệ xuất hiện tối thiểu của một nhóm sản phẩm trên toàn bộ `40` hóa đơn[cite: 14]. Khi tăng `min_support` từ `0.10` (yêu cầu xuất hiện ít nhất ở `4` hóa đơn) lên `0.20` (yêu cầu xuất hiện ít nhất ở `8` hóa đơn), các tổ hợp sản phẩm có tần suất xuất hiện từ `4` đến `7` hóa đơn bị loại bỏ ngay ở bước tìm tập mục phổ biến theo nguyên lý đóng của Apriori. Số lượng tập mục phổ biến giảm kéo theo số lượng luật kết hợp được sinh ra giảm theo.

### 3. Tại sao cần xem xét đồng thời cả `Confidence` và `Lift`?
- **Giải thích lý thuyết & ví dụ:** Chỉ số `Confidence(A -> B)` chỉ đo xác suất mua `B` trong số các giỏ đã có `A`, nhưng lại bỏ qua độ phổ biến tự nhiên của `B`. Ví dụ trên bộ dữ liệu này, `Tea` (trà) và `Cookies` (bánh quy) là hai mặt hàng cực kỳ phổ biến (`Support(Tea) = 0.800`, `Support(Cookies) = 0.700`)[cite: 15]. Một luật dạng `X -> Tea` có thể đạt `Confidence = 0.80` (rất cao), nhưng khi tính:
  $$\text{Lift}(X \rightarrow \text{Tea}) = \frac{\text{Confidence}(X \rightarrow \text{Tea})}{\text{Support}(\text{Tea})} = \frac{0.80}{0.80} = 1.0$$
  Điều này cho thấy khách mua `Tea` đơn giản vì `Tea` vốn đã có mặt ở 80% số giỏ hàng, chứ không phải do `X` thúc đẩy[cite: 15]. Vì vậy, luôn phải kết hợp thêm **`Lift > 1`** để xác nhận mối liên kết mua kèm thực sự có ý nghĩa.

---

## Phần C – Diễn giải và Đề xuất kinh doanh

### 1. Diễn giải 2 luật tiêu biểu
- **Luật 1 (`Coffee -> Milk`):** Trong toàn bộ `40` hóa đơn hợp lệ, có `25%` (`Support = 0.25`, tương đương `10` hóa đơn) khách hàng mua đồng thời cả Cà phê (`Coffee`) và Sữa (`Milk`)[cite: 14, 15]. Trong số những khách hàng đã chọn mua `Coffee`, có tới `100%` (`Confidence = 1.000`) mua kèm `Milk`[cite: 15]. Hệ số `Lift = 3.077 > 1` cho thấy xác suất khách mua `Milk` khi giỏ đã có `Coffee` cao gấp `3,077` lần so với tỷ lệ mua `Milk` ngẫu nhiên[cite: 15]. *(Lưu ý: Đây là mối tương quan đồng xuất hiện trong hành vi tiêu dùng, không khẳng định việc mua cà phê là nguyên nhân bắt buộc sinh ra hành vi mua sữa).*
- **Luật 2 (`Rice, Tea -> Eggs`):** Có `20%` tổng số hóa đơn (`Support = 0.20`, tức `8` hóa đơn) xuất hiện đồng thời cả Gạo (`Rice`), Trà (`Tea`) và Trứng (`Eggs`)[cite: 14, 15]. Trong các giỏ hàng đã có sẵn `Rice` và `Tea`, tỷ lệ khách lấy thêm `Eggs` đạt `100%` (`Confidence = 1.000`), với mức độ gắn kết rất cao `Lift = 5.000` (cao gấp `5` lần xác suất mua trứng thông thường)[cite: 15].

### 2. Đề xuất hoạt động kinh doanh
- **Hoạt động đề xuất:** Thiết kế **Combo bữa sáng / đồ uống "Cà phê – Sữa"** (giảm giá nhẹ 5–10% khi mua cặp `Coffee` + `Milk`) hoặc **trưng bày chéo (Cross-merchandising)** đặt quầy/tủ sữa (`Milk`) ngay sát kệ cà phê (`Coffee`) tại cửa hàng.
- **Điều kiện áp dụng:** Áp dụng khi biên lợi nhuận gộp của cặp sản phẩm đủ bù đắp chi phí chiết khấu combo, đồng thời đảm bảo tồn kho `Milk` luôn đầy đủ vào các khung giờ cao điểm bán `Coffee` để tránh đứt gãy cơ hội bán kèm.

### 3. Hạn chế của phân tích
1. **Dữ liệu giả lập quy mô nhỏ:** Bộ `transactions_demo.csv` chỉ gồm `40` hóa đơn hợp lệ và `9` mặt hàng để minh họa thuật toán, chưa phản ánh đầy đủ biến động thực tế, tính mùa vụ hay hành vi mua sắm đa dạng của tệp khách hàng lớn[cite: 12, 14].
2. **Thiếu ngữ cảnh giao dịch:** Ma trận `0/1` không xét đến số lượng mua sỉ hay lẻ, phân khúc khách hàng (`CustomerID`), khung giờ mua trong ngày hoặc tác động của các chương trình giảm giá sẵn có[cite: 14].
3. **Tương quan không đồng nghĩa với nhân quả:** Các luật kết hợp chỉ phản ánh tần suất các sản phẩm được mua cùng nhau trong giỏ hàng chứ không chứng minh được sản phẩm vế trái là nguyên nhân trực tiếp tạo ra nhu cầu mua sản phẩm vế phải.