# FrogVu Digger Observation Layout — MT5 RC (29/12/2026)

Bố cục quan sát XAUUSD ba khung dựa trên cách Digger1/Jr thảo luận công khai; đây là cách triển khai riêng của FrogVu, không phải hệ thống nguyên gốc của họ, không phải tín hiệu hoặc cam kết hiệu quả.

![H1 MT5 demo ngày 29/12/2026](FrogVu-H1-Digger-70-30-29-12-2026.png)

## Ba màn hình

| Vị trí | Khung | Nội dung và mục đích |
| - | - | - |
| Trái | H1 | Market Map: SMA200 H1 (xanh nhạt), EMA200 M30 (vàng); mốc mở và cao/thấp/trung điểm kỳ trước ngày/tuần/quý. Đọc cấu trúc lớn, vùng còn ở phía trước. |
| Giữa | M15 | Camarilla D-2 (theo ngày broker), quý trước, MA Ribbon, OsMA/MACD 12/26/9, Stochastic 30/10/10. Quan sát phản ứng tại mốc hợp lưu, không coi oscillator là lệnh. |
| Phải | M30 | Market Map: EMA200 M30 (vàng), EMA200 M15 (hồng); mốc ngày và Pivot cổ điển. Quan sát vị trí giá so với cặp MA và mốc ngày. |

### 70/30

Digger1 mô tả khoảng 70% thời gian thị trường có vẻ ít đi đâu, di chuyển qua lại và chuẩn bị cho khoảng 30% chuyển động rõ hơn. Có thể quan sát theo ngày, tuần, quý; không phải thống kê tỷ lệ thắng, không phải quy tắc giá phải tăng/giảm 70/30 và chưa được FrogVu kiểm chứng định lượng. Digger cũng nói thời gian giao thoa các phiên và mức giá có ý nghĩa; đọc giá so với mốc trước, không đoán danh tính hoặc vị thế người tham gia chỉ từ nến.

1. H1: nhìn trái, đánh dấu mức đã phá/đã giữ; quan sát độ dốc và vị trí hai MA.
2. M30: so sánh hai MA với Pivot và mở ngày; xác định vùng đang giao tranh, không đuổi nến.
3. M15: xem phản ứng tại vùng, mốc vô hiệu, spread và rủi ro. Không tự động vào lệnh từ hình ảnh.
4. Ghi lại giả định và kiểm chứng sau phiên; không đồng nhất nhịp nhiễu với chuyển động mạnh.

Nguồn trực tiếp: [Digger1 giải thích 70/30, #26,131](https://www.metalsmine.com/thread/post/13694667), [70/30 trên ngày/tuần/quý](https://www.metalsmine.com/thread/930946-aussi-my-thread-and-anything-i-want-to?page=1646), [cặp MA200 đa khung, Jr](https://www.metalsmine.com/thread/post/15589155). Nguồn không xác định loại MA cho mọi cặp; SMA/EMA ở đây là lựa chọn FrogVu.

## Cài đặt

1. Tải ZIP, giải nén; MT5: File > Open Data Folder. Chép nội dung thư mục MQL5/Indicators/FrogVu và MQL5/Profiles/Templates vào đúng thư mục trong MT5. Chú ý sao lưu file trùng tên trước khi thay; gói dùng nguyên các indicator đã công bố của [Chart Pack RC](https://github.com/ForexfactoryVietnam/FrogVu/releases/tag/chart-pack-v1.0.0-rc.1).
2. Mở ba chart XAUUSD đúng tên symbol broker và chọn H1, M15, M30; tắt giao dịch tự động khi thử trên profile mới. Nhấp phải chart > Templates > Load Template, dùng lần lượt 01, 02, 03. Không dùng các mẫu này trực tiếp trên chart có EA đang hoạt động vì template có thể gỡ EA.
3. Window > Tile Vertically; sắp H1 trái, M15 giữa, M30 phải. Refresh Navigator nếu cần. Chờ lịch sử đủ dài (đặc biệt MA 3200), kiểm tra nhãn các mốc và múi giờ broker. TargetChart = 0 trỏ về chính chart. Lưu profile riêng.
4. Đây là **bộ quan sát visual-only**: không có EA, tài khoản, lịch sử giao dịch hoặc giá đóng cứng. Bản bot Confluence EA riêng: [release demo/paper RC](https://github.com/ForexfactoryVietnam/FrogVu/releases/tag/confluence-ea-v1.0.0-rc.1). Không thay đổi logic hoặc tham số EA, không đặt lệnh.
5. MT4: dùng bộ MT4 trong release Chart Pack cũ (không đổi đuôi EX5 sang EX4). Ba template mới là MT5; bản MT4 tương đương chưa kiểm thử và không nằm trong gói này.

## Kiểm tra

Bố cục thật H1/M15/M30 đã quan sát trên MT5 demo ngày 29/12/2026. Ba template được xuất từ MT5 và làm sạch: xóa EA, đối tượng giá lịch sử, ID chart, lịch sử/lệnh trên chart; kiểm tra cấu trúc và encoding UTF-16; các file indicator nguyên byte từ bản phát hành trước. Đã kiểm tra source TargetChart=0 và phụ thuộc. Bản ZIP phân phối chưa được nạp lại trên máy MT5 sạch, chưa có backtest; vì vậy phát hành **RC** để người dùng kiểm thử demo. Kiểm chứng SHA256SUMS.txt trước khi thử. Giao dịch CFD có rủi ro mất vốn.
