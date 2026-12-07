# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Lê Quốc Việt  
**Lớp:** CNTT18-08  
**Mã sinh viên:** 1871020648  
**Dữ liệu:** transactions_demo.csv  
**Link mã nguồn (nếu có):** https://github.com/TrangLe1912/fit4112-lab01-1871020648

## 1. Làm sạch và tạo giỏ hàng
- Số dòng trước/sau làm sạch: 153 / 148
- Vì sao phải loại bỏ hóa đơn hủy và số lượng âm? Hóa đơn hủy (bắt đầu bằng chữ `C`) và các dòng có số lượng/đơn giá âm (`<= 0`) là giao dịch hoàn trả, lỗi nhập liệu hoặc điều chỉnh kho, không phản ánh nhu cầu mua sắm thực tế của khách hàng; nếu giữ lại sẽ làm sai lệch tần suất xuất hiện (`support`) và sinh ra các luật kết hợp giả.
- Kích thước ma trận basket (hóa đơn × sản phẩm): 40 × 9[cite: 14]
- Ý nghĩa của giá trị 0 và 1: `1` nghĩa là hóa đơn đó **có mua** mặt hàng tương ứng (không tính mua số lượng bao nhiêu); `0` nghĩa là hóa đơn đó **không mua** mặt hàng đó[cite: 14].

## 2. Năm luật kết hợp đáng chú ý

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---|---|---|---:|---:|---:|
| 1 | Rice, Tea | Eggs | 0.20 | 1.000 | 5.000 |
| 2 | Eggs | Rice, Tea | 0.20 | 1.000 | 5.000 |
| 3 | Eggs | Rice | 0.20 | 1.000 | 4.000 |
| 4 | Bread, Eggs | Rice | 0.20 | 1.000 | 4.000 |
| 5 | Coffee | Milk | 0.25 | 1.000 | 3.077 |[cite: 15]

## 3. Thử thay đổi min_support

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | [Điền số chạy ra ở mức 0.10] | [Điền số luật chạy ra ở mức 0.10] |
| 0.20 | 35 | 64 |[cite: 15]

**Nhận xét:** Khi tăng `min_support` từ `0.10` (tối thiểu 4/40 hóa đơn) lên `0.20` (tối thiểu 8/40 hóa đơn), chỉ các nhóm sản phẩm xuất hiện rất thường xuyên mới được giữ lại[cite: 14]. Các tổ hợp bán kèm có tần suất trung bình bị loại bỏ ngay từ bước tìm tập mục phổ biến theo nguyên lý đóng của Apriori, khiến cả số tập mục phổ biến và số luật kết hợp sinh ra đều giảm mạnh.

## 4. Diễn giải 2 luật
- Luật 1 (`Coffee -> Milk`): Có 25% tổng số hóa đơn (`Support = 0.25`) mua đồng thời cả Cà phê và Sữa; trong số các khách hàng đã mua Cà phê, có 100% (`Confidence = 1.000`) mua kèm Sữa, với mức độ liên kết cao gấp 3,077 lần so với tỷ lệ mua Sữa ngẫu nhiên (`Lift = 3.077 > 1`)[cite: 15]. Đây là mối tương quan đồng xuất hiện trong giỏ hàng, không chứng minh việc mua cà phê là nguyên nhân bắt buộc tạo ra hành vi mua sữa.
- Luật 2 (`Rice, Tea -> Eggs`): Có 20% tổng số giỏ hàng (`Support = 0.20`) xuất hiện đồng thời Gạo, Trà và Trứng; trong các hóa đơn đã có sẵn Gạo và Trà, tỷ lệ khách lấy thêm Trứng đạt 100% (`Confidence = 1.000`), cao gấp 5 lần xác suất mua Trứng thông thường (`Lift = 5.000`)[cite: 15].

## 5. Đề xuất và giới hạn
- **Đề xuất một hành động bán lẻ:** Thiết kế combo khuyến mãi "Cà phê – Sữa" (giảm giá nhẹ 5–10% khi mua chung) hoặc đặt tủ trưng bày Sữa (`Milk`) ngay sát quầy/kệ Cà phê (`Coffee`) trong cửa hàng (áp dụng khi biên lợi nhuận gộp đủ bù chiết khấu và đảm bảo tồn kho sữa vào khung giờ cao điểm).
- **Dựa vào luật nào và vì sao:** Dựa vào luật `Coffee -> Milk` vì luật này có độ hỗ trợ cao nhất trong nhóm (`Support = 0.25`, chiếm 1/4 tổng số đơn hàng), độ tin cậy tuyệt đối (`Confidence = 1.000`) và chỉ số `Lift = 3.077 > 1` chứng minh hai mặt hàng thực sự bổ trợ cho nhau thay vì chỉ trùng hợp ngẫu nhiên[cite: 15].
- **Một hạn chế của kết luận:** Dữ liệu `transactions_demo.csv` là bộ dữ liệu giả lập quy mô nhỏ (40 hóa đơn, 9 sản phẩm) và ma trận `0/1` chưa xét đến số lượng mua thực tế, phân khúc khách hàng hay thời điểm mua sắm nên kết quả chỉ mang tính tham khảo minh họa, chưa đủ đại diện để áp dụng đại trà ngoài thực tế[cite: 14].