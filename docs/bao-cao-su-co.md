# Báo cáo sự cố - Hệ thống Thuê xe tự lái

## 1. Hiện tượng
Người dùng thực hiện đặt xe thành công (hợp đồng được tạo), nhưng sau đó đơn hàng bị hủy với lý do **"Xe chua qua kiem dinh"**. Hệ thống đã tự động hoàn tiền cọc cho khách hàng. Người dùng nhìn thấy thông báo đơn hàng ở trạng thái `CANCELLED`.

## 2. Mã truy vết
`trace.id`: **`4HPEQaIBtbt6ic1SST0b`** (Dựa trên trường `_id` của document log).

## 3. Dòng thời gian

| Thời điểm (mili giây) | Service | Nội dung log |
|---|---|---|
| 22:55:04.598 | `bangiao-service` | WARN: "Tu choi ban giao hop dong 9: Xe chua qua kiem dinh" (không kèm exception) |
| 22:55:04.739 | `hopdong-service` | WARN: "Hop dong 9 bi huy do ban giao tu choi" (có kèm exception) |

**Khoảng cách thời gian:** Từ nguyên nhân gốc (log của `bangiao-service`) đến hậu quả (log của `hopdong-service`) là **141 mili giây** (22:55:04.739 - 22:55:04.598).

## 4. Nguyên nhân gốc
Dòng log **đầu tiên** bất thường là từ `bangiao-service`:
> `WARN: Tu choi ban giao hop dong 9: Xe chua qua kiem dinh`

Đây là **nghiệp vụ có kiểm soát** (điều kiện từ chối đã được bật từ trước). `bangiao-service` đã chủ động từ chối bàn giao vì lý do "Xe chưa qua kiểm định". Dòng log này **không kèm theo exception** (không có `error.type`), chứng tỏ đây là một quyết định nghiệp vụ hợp lệ, không phải lỗi hệ thống.

## 5. Hậu quả kéo theo
Sau khi `bangiao-service` từ chối, `hopdong-service` nhận được phản hồi và ghi nhận log WARN:
> `WARN: Hop dong 9 bi huy do ban giao tu choi`

Dòng log này **có kèm exception** (thường là `HttpClientErrorException$BadRequest`), vì `hopdong-service` coi việc bàn giao thất bại là một ngoại lệ cần xử lý. Sau đó, `hopdong-service` đã thực hiện đúng quy trình: cập nhật trạng thái hợp đồng thành `CANCELLED` và gọi `khach-service` để hoàn tiền cọc cho khách hàng.

## 6. Kết luận
Sự cố thuộc loại **nghiệp vụ có kiểm soát** (điều kiện từ chối được bật), **không phải hỏng hóc hạ tầng**. Hệ thống đã xử lý đúng logic nghiệp vụ: từ chối bàn giao, hủy hợp đồng và hoàn tiền cho khách hàng. Nguyên nhân gốc nằm ở `bangiao-service` (service chủ động từ chối), không phải ở `hopdong-service` (service chỉ ghi log hậu quả).