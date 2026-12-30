---
Tên: EPC Combiner Tool
Trạng thái: stable
Người chịu trách nhiệm: quanghiep03198
Điểm vào: main.py
Phụ thuộc vào: MSSQL, PyQT6, Inno Setup, uhfReaderApi
Đánh giá lần cuối: 2026-12-30
---

# Phối tem

## 1. Phạm vi

**Chịu trách nhiệm**

- Quét EPC
- Nhập liệu thông tin sản phẩm cho EPC
- Chuyển MO seq (Manufacturing Order sequence)
- Bù lịch sử thành hình kết thúc vòng đời (Rework history)

**Không chịu trách nhiệm**

- Báo cáo (Xem trên hệ thống i-MES)

## 2. Thuật ngữ nghiệp vụ

| Thuật ngữ      | Định nghĩa                               | Tên trong code          |
| -------------- | ---------------------------------------- | ----------------------- |
| Chỉ lệnh       | Lệnh sản xuất cho các sản phẩm           | `mo_no`                 |
| PO             | Mã đơn hàng/đặt đơn của khách            | `or_custpo`             |
| Hình thể xưởng | Mã kiểu dáng giày quy định tại nhà máy   | `cust_shoestyle`        |
| Hình thể khách | Mã kiểu dáng giày do khách hàng quy định | `shoestyle_codefactory` |
| Size           | Kích cỡ của giày                         | `size_numcode`          |
| Kiểu phối      | Phối mới hay bù cho tem bị hỏng/mất      | `ri_type`               |

## 3. Quy tắc nghiệp vụ & bất biến (Invariants)

Những điều **luôn phải đúng**. Mỗi quy tắc có mã để tham chiếu trong code, test và PR.

<table>
  <thead>
    <tr>
      <th style="width: 10%; text-align: left;">Mã</th>
      <th style="width: 55%; text-align: left;">Quy tắc</th>
      <th style="width: 35%; text-align: left;">Nơi thực thi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>BR-01</code></td>
      <td>Luôn hủy trạng thái sử dụng của bản ghi trước khi phối lại</td>
      <td><a href='..\repositories\rfid_repository.py\#sym:reset_and_add_combinations'><code>reset_and_add_combinations</code></a></td>
    </tr>
    <tr>
      <td><code>BR-02</code></td>
      <td>Chỉ phối mới lại sau 2 ngày trở lên</td>
      <td><a href='..\repositories\rfid_repository.py\#sym:check_reasonable_combination'><code>check_reasonable_combination</code></a></td>
    </tr>
    <tr>
      <td><code>BR-03</code></td>
      <td>Luôn phải đảm bảo trước khi phối mới thì trạm trước đó quét được của EPC này phải là thành hình (103)</td>
      <td>
          <a href='..\repositories\rfid_repository.py\#sym:check_reasonable_combination'><code>reset_and_add_combinations</code></a>
      </td>
    </tr>
    <tr>
      <td><code>BR-04</code></td>
      <td>Khi bù lịch sử cho thành hình 103 thì phải luôn đảm bảo thời gian đi qua trạm này lớn hơn tất cả các trạm còn lại trong vòng đời sản xuất của nó</td>
      <td>
          <a href='..\repositories\sql\compensate_assembly.py\#sym:COMPENSATE_ASSEMBLY_SQL'><code>COMPENSATE_ASSEMBLY_SQL</code></a>
      </td>
    </tr>
  </tbody>
</table>

## 4. Database

**Dưới đây là các bảng cơ sở dữ liệu được sử dụng trong hệ thống**

| Database     | Bảng                          | Ý nghĩa                                                     | Tên trong code      |
| ------------ | ----------------------------- | ----------------------------------------------------------- | ------------------- |
| DV_DATA_LAKE | dv_rfidmatchmst               | Lưu trữ thông tin phối EPC                                  | `dv_rfidmatchmst`   |
| DV_DATA_LAKE | dv_RFIDrecordmst_backup_Daily | Lưu trữ lịch sử vong đời của 1 EPC trong quá trình sản xuất | `dv_RFIDrecordmst`  |
| DV_DATA_LAKE | dv_RFIDrecordmst              | Lưu trữ lịch sử vong đời của 1 EPC trong quá trình sản xuất | `dv_RFIDrecordmst`  |
| DV_DATA_LAKE | ta_manufacturdet              | Thông tin lệnh sản xuất                                     | `ta_manufacturdet`  |
| DV_DATA_LAKE | ta_manufacturdet              | Chi tiết lệnh sản xuất                                      | `ta_manufacturdet`  |
| wuerp_vnrd   | ta_brand                      | Thông tin thương hiệu                                       | `ta_brand`          |
| wuerp_vnrd   | ta_ordermst                   | Thông tin đơn hàng                                          | `ta_ordermst`       |
| wuerp_vnrd   | ta_orderdet                   | Chi tiết đơn hàng                                           | `ta_orderdet`       |
| wuerp_vnrd   | ta_productmst                 | Thông tin sản phẩm                                          | `ta_productmst`     |
| wuerp_vnrd   | ta_shoefactorymst             | Thông tin nhà máy sản xuất giày                             | `ta_shoefactorymst` |
| wuerp_vnrd   | ta_ordersizerun               | Thông tin size run của đơn hàng                             | `ta_ordersizerun`   |
| wuerp_vnrd   | ta_shoestylecolor             | Thông tin màu sắc kiểu dáng giày                            | `ta_shoestylecolor` |
| syscloud_vn  | ts_user                       | Thông tin người dùng                                        | `ta_shoestylecolor` |

> Lưu ý: Tên trong code là tên bảng được sử dụng trong các truy vấn SQL hoặc trong các repository tương ứng. Trong dự án không dùng bất cứ Stored Procedure nào do tất cả các thao tác đều được thực hiện thông qua repository.

## 5. Các sự cố bất thường

- Kiểm tra kết nối của máy RFID với hệ thống (cáp mạng, cổng kết nối, nguồn điện).
- Phải cắm đúng Antenna của máy RFID với setting trên phần mềm.
- Kiểm tra xem tem EPC có bị hỏng hoặc không hợp lệ không.
- Nếu vẫn không quét được, thử khởi động lại máy RFID và phần mềm điều khiển.
- Liên hệ bộ phận kỹ thuật nếu vấn đề vẫn tiếp diễn.
