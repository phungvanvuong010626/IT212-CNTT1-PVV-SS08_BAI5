BÀI 5: Thiết kế Cổng Kiểm toán Đối soát Giao dịch

1. Ý đồ thiết kế

Thiết kế quy trình 3 bước nhằm:

Lựa chọn kiến trúc đối soát phù hợp.
Xử lý sai lệch múi giờ giữa các hệ thống.
Sinh mã nguồn Java đối soát giao dịch chuẩn doanh nghiệp có logging và xử lý lỗi.
BƯỚC 1 - Prompt tư vấn giải pháp
Hãy đóng vai trò System Architect.

So sánh 2 phương án xây dựng hệ thống đối soát giao dịch:

1. Nạp toàn bộ dữ liệu vào Java Collection rồi đối soát trong bộ nhớ.
2. Thực hiện đối soát bằng SQL JOIN tại Database.

Yêu cầu:

- Lập bảng so sánh.
- Đánh giá hiệu năng.
- Đánh giá mức sử dụng RAM.
- Đánh giá khả năng mở rộng khi xử lý 5 triệu giao dịch/ngày.
- Đưa ra khuyến nghị cuối cùng.
  Minh chứng chạy thực tế
  Prompt
  Hãy đóng vai trò System Architect...
  AI trả lời
  So sánh:

| Tiêu chí         | Java Collection       | SQL JOIN            |
| ---------------- | --------------------- | ------------------- |
| Hiệu năng        | Nhanh với dữ liệu nhỏ | Tốt với dữ liệu lớn |
| RAM              | Rất cao               | Thấp hơn            |
| Khả năng mở rộng | Hạn chế               | Tốt                 |
| Bảo trì          | Dễ                    | Trung bình          |

Khuyến nghị:

Dữ liệu 5 triệu giao dịch/ngày nên ưu tiên SQL JOIN kết hợp đánh index.
BƯỚC 2 - Prompt What-if Scenario
Hãy đóng vai trò Java Solution Architect.

What-if:

Core Banking lưu thời gian theo GMT+7.
Visa/Mastercard lưu thời gian theo GMT+0.

Điều này gây sai lệch ngày giao dịch khi đối soát.

Hãy:

1. Phân tích rủi ro.
2. Đề xuất giải pháp sử dụng ZonedDateTime.
3. Chuẩn hóa toàn bộ thời gian về UTC.
4. Minh họa bằng ví dụ Java 17.
   Minh chứng chạy thực tế
   Prompt
   Hãy đóng vai trò Java Solution Architect...
   AI trả lời
   Rủi ro:

- Cùng một giao dịch nhưng khác ngày.
- Đối soát sai.

Giải pháp:

Sử dụng ZonedDateTime.

Ví dụ:

GMT+7:
2026-06-25T10:00+07:00

UTC:
2026-06-25T03:00Z

Code:

ZonedDateTime local =
ZonedDateTime.parse("2026-06-25T10:00:00+07:00");

ZonedDateTime utc =
local.withZoneSameInstant(ZoneOffset.UTC);
BƯỚC 3 - Prompt sinh mã nguồn
Hãy đóng vai trò Senior Java Developer.

Thiết kế class ReconciliationService.

Yêu cầu:

- Java 17.
- Phương thức:

reconcile(
List<Transaction> coreTxns,
List<Transaction> partnerTxns)

- Chuẩn hóa thời gian bằng ZonedDateTime về UTC.
- So khớp theo transactionId.
- Nếu lệch amount hoặc status thì ghi nhận lỗi.
- Ghi log bằng Lombok @Slf4j.
- Giải thích từng bước trước khi sinh code.
- Cuối cùng xuất mã nguồn Java hoàn chỉnh.
  Minh chứng chạy thực tế
  Prompt
  Hãy đóng vai trò Senior Java Developer...
  AI trả lời
  import lombok.extern.slf4j.Slf4j;

import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Slf4j
public class ReconciliationService {

    public void reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns) {

        Map<String, Transaction> partnerMap =
                partnerTxns.stream()
                        .collect(Collectors.toMap(
                                Transaction::getId,
                                t -> t));

        for (Transaction coreTxn : coreTxns) {

            Transaction partnerTxn =
                    partnerMap.get(coreTxn.getId());

            if (partnerTxn == null) {
                log.error("Missing transaction: {}",
                        coreTxn.getId());
                continue;
            }

            ZonedDateTime coreUtc =
                    coreTxn.getTransactionTime()
                            .withZoneSameInstant(
                                    ZoneOffset.UTC);

            ZonedDateTime partnerUtc =
                    partnerTxn.getTransactionTime()
                            .withZoneSameInstant(
                                    ZoneOffset.UTC);

            if (Double.compare(
                    coreTxn.getAmount(),
                    partnerTxn.getAmount()) != 0
                    || !coreTxn.getStatus()
                    .equals(partnerTxn.getStatus())) {

                log.error(
                        "Discrepancy found: {}",
                        coreTxn.getId());
            }

            log.info(
                    "Reconciled transaction {}",
                    coreTxn.getId());
        }
    }

}
