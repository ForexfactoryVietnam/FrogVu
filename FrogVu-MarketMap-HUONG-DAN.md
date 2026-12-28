# FrogVu Market Map: Hướng dẫn cài đặt và kết hợp chỉ báo MT4 / MT5

**Phiên bản 1.0 RC • 28/12/2026 • XAUUSD và công cụ có dữ liệu OHLC hợp lệ**

Bộ công cụ gom các phần hữu ích trong chart Jr Daily/Weekly, Jr Quarterly, D/W/MN Open, High/Low, Pivot, Camarilla và Stochastic của thư viện FrogVu. Mục tiêu là đọc **vị trí của giá, vùng hợp lưu, diễn biến đã xảy ra và khoảng trống đến mốc tiếp theo**, thay vì vào lệnh vì một chỉ báo vừa đổi màu. Học cách quan sát từ Digger1/Jr và Aussi, không sao chép hệ thống giữ lệnh thua hoặc khẳng định lợi nhuận của họ.

> **Trạng thái phát hành:** MT4 và MT5 đều đã biên dịch native MetaEditor với 0 errors, 0 warnings. Phần toán chung vượt kiểm thử công thức và 199 trường hợp bất biến, nhưng chưa kiểm tra hiển thị trên chart demo/real-time và chưa có backtest hiệu suất. Đây là bản RC, không phải EA, không tự đặt lệnh, không phải lời khuyên đầu tư cá nhân hoặc tín hiệu chắc thắng.

- [Tải bộ MT4 + MT5 (EX4, EX5, mã nguồn và hướng dẫn)](https://github.com/ForexfactoryVietnam/FrogVu/releases/download/market-map-v1.0.0-rc.1/FrogVu-MarketMap-v1.0-RC-MT4-MT5.zip)
- [Trang phát hành và changelog](https://github.com/ForexfactoryVietnam/FrogVu/releases/tag/market-map-v1.0.0-rc.1)
- SHA-256 ZIP: `d88ff9b03067dd7db3efff5a3c4a1084cb3177b7270698aed4b9eb12869b4df3`

## 1. Cài đặt đúng nền tảng

| Bước | MetaTrader 4 | MetaTrader 5 |
|---|---|---|
| Mở thư mục dữ liệu | File → Open Data Folder | File → Open Data Folder |
| Nơi đặt chỉ báo đã biên dịch | `MQL4/Indicators` | `MQL5/Indicators` |
| File chạy | `FrogVuMarketMap.ex4` | `FrogVuMarketMap.ex5` |
| Mã nguồn nếu muốn phát triển | `.mq4` + 2 file `.mqh` bên cạnh | `.mq5` + 2 file `.mqh` bên cạnh |

1. Giải nén ZIP. Chỉ chép file đúng nền tảng, không đổi đuôi EX4 thành EX5 hoặc ngược lại. Có thể tạo thư mục `FrogVuMarketMap` trong `Indicators` để không lẫn chỉ báo cũ.
2. Trong Navigator, mở Indicators → Refresh (hoặc khởi động lại terminal). Kéo chỉ báo mới vào chart demo **XAUUSD M30**. Nếu broker đặt tên `XAUUSDm`, `GOLD` hoặc hậu tố khác, mở đúng symbol đang dùng. Chỉ báo lấy dữ liệu từ symbol hiện tại.
3. Kiểm tra Inputs, tài liệu hướng dẫn và tab Experts/Journal. Không cần bật AutoTrading, DLL, WebRequest hay đăng nhập dịch vụ ngoài. Đây là indicator hiển thị, không phải Expert Advisor.
4. Nếu một lớp chưa có dữ liệu, panel sẽ hiện `--`; hãy tải lịch sử M15/M30/H1/D1/W1/MN1 và chờ. Với quý, cần đủ ba tháng kỳ trước và tháng mở đầu quý hiện tại; không bịa dữ liệu nếu thiếu.
5. Sau khi kiểm tra, lưu template mới qua Charts → Template → Save Template, đặt tên ví dụ `FrogVu Market Map RC`. Giữ template Jr gốc ở tên cũ. Chỉ báo desktop; app MetaTrader trên điện thoại không chạy EX4/EX5 tùy chỉnh.

Gỡ chỉ báo và các nhãn của nó qua Charts → Indicators List → Remove. Không cần xóa profile, lịch sử hoặc các tool khác.

## 2. Từng công cụ làm gì?

| Thành phần | Cách đọc | Sử dụng có ích | Giới hạn |
|---|---|---|---|
| D/W/M/Q OPEN | Giá mở đầu ngày/tuần/tháng/quý | So giá đang ở vị trí nào trong kỳ | Không phải mốc luôn giữ hoặc quay lại |
| Previous H/L | Đỉnh/đáy kỳ trước đã đóng | Mức ngang có thể xảy ra phản ứng/kiểm định lại | Không tự động là OB hay vùng đảo chiều |
| Previous MID | (High + Low) / 2 | Điểm giữa biên, phân biệt vùng trên/dưới | Có thể bị xuyên qua nhiều lần trong range |
| Classic Pivot | P, R1–R3, S1–S3 | Lập bản đồ mốc ngang kế tiếp | Công thức khác loại Traditional/Woodie/Fibonacci; không trộn |
| Camarilla H3/L3 | Mốc tương đối gần giá đóng kỳ trước | Quan sát giữ/phá hoặc phản ứng quay lại vùng giữa | Không mặc định cứ chạm là đảo chiều |
| Camarilla H4/L4 | Biên xa hơn H3/L3 | Theo dõi xử lý breakout, retest | Không phải lệnh breakout tự động |
| Camarilla H5/L5 | Mốc mở rộng tùy chọn | Bối cảnh khi biên lớn bị vượt qua | Công thức H5/L5 khác nhau giữa bộ công cụ; kiểm tra trước khi so |
| EMA200 M15 | Đường xanh lá, trung bình mượt ngắn hơn | Quan sát chuyển động gần và retest | Độ trễ, có thể nhiễu |
| EMA200 M30 | Đường vàng, trục tham chiếu chính | Đọc lực đi xuyên hoặc từ chối trên khung M30 | Không quyết định hướng chỉ bằng một lần cắt |
| SMA200 H1 | Đường xanh bạc | Nhìn lớp chậm hơn, kiểm tra mốc tiếp theo | Không phải EMA200 H1; cách làm mượt khác |
| Stochastic M30 | %K/%D, mặc định 30/10/10 | Đọc chu kỳ, trên/dưới 50, giao nhau để bổ trợ giá | Trên 80 hoặc dưới 20 không đồng nghĩa tự đảo chiều |
| MACD M30 | Main − Signal, 12/26/9 | Đối chiếu độ mạnh/yếu động lượng cùng giá | Không phải bộ xác nhận độc lập về xu hướng |

**Điểm quan trọng:** Market Map lấy giá mở cửa kỳ hiện tại, đỉnh/đáy và công thức Pivot/Cam từ kỳ trước đã hoàn tất. Nó ghép quý theo 3 nến tháng liên tục và kiểm tra khi chuyển năm. Đây là một bản đồ mức **hiện tại**, không vẽ lịch sử pivot từng kỳ. Không lấy đường ngang quý hôm nay áp cho biểu đồ tuần/tháng quá khứ để đánh giá hindsight.

Các đường MA lấy nến nguồn đã đóng vào lúc mở nến chart tương ứng; có độ trễ có chủ ý để tránh dùng dữ liệu tương lai. Đây không phải cùng cách vẽ một EMA đang biến động intrabar. Khi đối chiếu với MA tích hợp MetaTrader, phải tính đúng thời điểm và shift.

## 3. Cách thiết lập chart cho gọn

Đề nghị dùng 3 chart cùng symbol: **D1 / H1 / M30**; mở M15 khi cần xem nến phản ứng. Đừng chồng tất cả tool trên cùng một màn hình.

- `ShowDaily=true`, `ShowWeekly=true`, `ShowQuarterly=true`: bản đồ ngày/tuần/quý. Màu D xanh dương, W cam, Q tím, M bạc. `ShowMonthly=false` mặc định; bật khi cần phân tích rộng.
- `ShowClassic=true`: P/R1/S1. `ShowExtendedClassic=false` mặc định; bật R2/R3/S2/S3 khi nghiên cứu giá đi xa. `ShowDailyCamarilla=true`; Cam tuần và quý tắt mặc định, bật từng lớp nếu cần. `ShowCamarilla5=false` giữ chart gọn.
- `ShowMA=true`: ba đường MA. `HistoryBars=350` giới hạn phần đường MA hiển thị; không làm thay đổi chu kỳ MA200. Nến lịch sử thiếu sẽ không vẽ giá giả.
- `StochK=30`, `StochD=10`, `StochSlowing=10`: cấu hình M30 theo bộ FrogVu, dùng SMA và Close/Close. Có thể nghiên cứu 34/6/2 trên M15 riêng theo một trong các bài của Jr; không tự gọi là tốt hơn khi chưa kiểm thử. Thay input trong Market Map vẫn tính trên M30.
- `PanelFontSize`, `PanelColor`, `ShowLevelNames`, `ShowPanel`: điều chỉnh độ rõ nhãn trên nền chart hiện tại. Nếu các nhãn đè nhau, tắt bớt lớp hoặc tắt Name; dùng tooltip khi cần. Chỉ đặt một instance trên chart.

Panel cho biết timestamp **mở nến M30 đã đóng** theo giờ broker, giá đóng nến đó, ba giá MA, Stoch, MACD, biên ngày từ dữ liệu đã có, mốc gần trên/dưới và spread giá. `Above W open & M30 EMA` chỉ có nghĩa close M30 ở trên cả hai tham chiếu; `Below...` là ở dưới; `MIXED / CHECK` là không đồng thuận; `DATA NOT READY` là thiếu dữ liệu. Không có nghĩa là mua/bán, và không tự kiểm tra phản ứng nến. Mốc trên/dưới là mốc ngang gần nhất trong những lớp đang bật, không phải TP/SL. Khi nghỉ lễ, không có tick mới hoặc spread tăng mạnh, đọc timestamp và không nhầm số cũ là giá live.

## 4. Ghép các indicator cũ với Market Map như thế nào?

| Tool có sẵn trong repository | Phần được hợp nhất / cách dùng song song |
|---|---|
| `D_W_MN_open_line.mq4`, Daily Open | Map có open D/W/M/Q; mở thêm bản cũ chỉ khi cần xem lịch sử đường open |
| `Indicartor hight low phungvanvu.mq4` | Map hiển thị H/L và midpoint kỳ trước của kỳ hiện tại; bản cũ có thêm lịch sử và current highs/lows |
| `Forexfactoryvn Piviot indicartor.mq4` | Map cung cấp Classic; dùng bản cũ riêng khi cần Traditional, Fibonacci, Woodie hoặc nghiên cứu lịch sử |
| `GI_Quarterly Pivots Historical V2.mq4` | Map tính quarterly open/pivot từ nến tháng đóng. Historical indicator cũ vẫn hữu ích khi xem quý cũ |
| `Cam_Historical_H5_L5_Shift_BT_fixed.mq4` | Map có daily/weekly/quarterly Cam; bản cũ có tham số Shift để xem các kỳ trước, tránh bật trùng ngày và lớp |
| `Satosic setup color trade indi.mq4` | Map hiển thị K/D Stoch M30 ở panel; giữ indicator cũ trong **subwindow riêng** nếu cần xem toàn bộ đường Stoch và chu kỳ |
| `MACD_OsMA_4ColorH_2LVar_mtf nmc.ex4` | Map hiển thị MACD main−signal; dùng MACD tích hợp MetaTrader hoặc bản nguồn hợp lệ để xem lịch sử; không chuyển file EX4 cũ sang MT5 bằng đổi đuôi |
| `Jr Quarterly template.tpl`, `Jr daily and weekly template.tpl` | Giữ nguyên; tạo template RC mới, không ép các binary FX cũ phải chạy trên MT5 |

Market Map **không** thay thế từng tính năng lịch sử của toàn bộ thư viện, không chuyển đổi mọi EX4/EA cũ sang EX5. Bản MT5 mới là triển khai độc lập các thành phần cốt lõi tương đương. Nếu cần fractal, Fibonacci hoặc OB, thêm công cụ phù hợp trên chart phụ có nguồn rõ; hiện Market Map không tự phát hiện OB hoặc vẽ tín hiệu.

## 5. Quy trình đọc thị trường theo Digger/Jr và Aussi

### Bước 1 — Bối cảnh lớn

Trên D1/W1: xác định đỉnh/đáy gần nhất, vùng giá mở tuần/quý, mức nào đã giữ/từng bị phá. Trên H1: xem giá có đang bám một chiều, đảo lại hay đi ngang. Không lấy hướng của chart lớn làm lý do gồng lệnh ngược nhau.

### Bước 2 — Lập bản đồ mốc

Trên M30, đánh dấu D open, W open, Q open, previous High/Low và midpoint, các Pivot/Cam gần giá. Khi hai mốc nằm gần nhau, kiểm tra hành vi giá đã có tại vùng đó. Hợp lưu là một lý do **quan sát**, không bảo đảm vùng cứng. Khoảng cách giữa các mốc cần được so theo spread, độ biến động và đặc điểm symbol; không sử dụng một số pip cố định cho mọi broker.

### Bước 3 — Xác định điều kiện 2 chiều

- **Nếu** giá nằm dưới W open và EMA200 M30, có phản ứng thất bại tại mốc hồi lên thì nghiên cứu khả năng tiếp diễn giảm; chỉ chọn mức kế bên làm kịch bản tham khảo nếu có cơ sở.
- **Nếu** ngược lại, giá lấy lại W open, EMA M30 và kiểm định giữ được, giả định giảm không còn đủ căn cứ; nghiên cứu mốc phía trên hoặc đứng ngoài.
- **Nếu** giá kẹt giữa hai mức, MA đan xen, chỉ báo động lượng xung đột hoặc giá không xác nhận: đứng ngoài. Không cần giao dịch mỗi phiên.

### Bước 4 — Thời gian và xác nhận

Quan sát phiên Á, London và New York theo giờ broker/giờ địa phương (có đổi giờ mùa hè). Xem biên trong ngày đã chạy bao nhiêu và lịch tin chính thức. Không mặc định một phiên luôn tăng hay giảm. M15/M30 chỉ đánh giá nến đã đóng, retest/flip, rút râu hoặc thất bại khi qua mốc. Stochastic và MACD hỗ trợ diễn giải; một tín hiệu Stoch cắt lên trong xu hướng giảm chưa đủ xác nhận.

### Bước 5 — Kiểm tra khoảng trống và vô hiệu

Trước khi thử chiến lược trên demo, ghi mốc giả định, điều kiện vô hiệu, mức tiếp theo, spread, phí và khả năng trượt giá. Nếu giá đã sát mục tiêu hoặc chi phí/độ không chắc chắn quá lớn, bỏ qua. Nếu sử dụng bangers/runner để nghiên cứu, nhớ tổng rủi ro của cả nhóm vị thế, không đặt nhiều lệnh chỉ vì muốn tăng số lần thắng. Aussi dùng chốt đoạn ngắn và đôi khi xem swap; swap dương không bù được lỗ lớn, thay đổi theo broker và thời điểm. Không áp dụng martingale, gồng lỗ hoặc bỏ SL.

## 6. Ví dụ minh họa bằng số giả định (không phải giá vàng hiện tại)

Giả sử ngày trước H = 3.640, L = 3.560, C = 3.610. Biên R = 80 đơn vị giá. Từ đó:

| Mốc | Công thức | Kết quả |
|---|---|---:|
| Mid | (H + L) / 2 | 3.600,00 |
| Classic P | (H + L + C) / 3 | 3.603,33 |
| Classic R1 / S1 | 2P − L / 2P − H | 3.646,67 / 3.566,67 |
| Classic R2 / S2 | P + R / P − R | 3.683,33 / 3.523,33 |
| Classic R3 / S3 | H + 2(P − L) / L − 2(H − P) | 3.726,67 / 3.486,67 |
| Cam H3 / L3 | C ± 1,1R/4 | 3.632,00 / 3.588,00 |
| Cam H4 / L4 | C ± 1,1R/2 | 3.654,00 / 3.566,00 |
| Cam H5/L5 tùy chọn | H5 = H/L × C; L5 = 2C − H5 | 3.691,12 / 3.528,88 |

Lấy giả định W open 3.615, EMA200 M30 = 3.620, M30 close 3.605. Panel báo đang ở dưới W open và M30 EMA. D midpoint và Classic P gần nhau, giá nằm giữa chúng và vùng 3.615–3.620: **chưa phải điểm giao dịch chỉ vì đồng thuận giảm**.

Bước nghiên cứu là quan sát nếu giá hồi lên 3.615–3.620, sau đó nến M15/M30 không giữ được vùng, thì kiểm tra vùng hỗ trợ bên dưới và khoảng trống. Nếu đóng mạnh trên vùng rồi retest giữ được, bỏ kịch bản giảm ban đầu. Nếu không có khoảng trống hoặc dữ liệu Stoch/MACD chưa đủ, không nhận diện setup. Không coi 3.632 hoặc 3.588 là mức giá thực tế để đặt lệnh.

## 7. Nhật ký, thử nghiệm và quản lý rủi ro

Ghi vào nhật ký **trước** khi biết kết quả: ngày giờ broker, symbol, trạng thái D/W open và EMA200 M30, mốc đang xem xét, điều kiện nến, mức vô hiệu, spread/phí, lý do tham gia hoặc bỏ qua. Cuối ngày kiểm tra lại điều kiện đã thực sự xuất hiện chưa; không đánh dấu thắng chỉ vì giá sau đó có chạm mức. Kiểm thử lịch sử với mức tính từ thông tin có trước tại từng thời điểm, ưu tiên data cùng broker, có spread/slippage, mẫu đủ dài và giai đoạn ngoài mẫu. Đánh giá drawdown và kỳ vọng ròng, không chỉ tỷ lệ thắng.

MT4/MT5 khác cách cung cấp dữ liệu và handle; bộ toán dùng chung giúp giảm chênh logic, song báo giá, timezone, kỳ D1/W1 và contract size khác broker có thể cho mức khác. Bản RC cần so thử trực tiếp trên demo, xác minh nhãn/MA/quarter roll và không có lỗi Journal trước khi triển khai rộng. Không thử trên tài khoản đang có lệnh; một chỉ báo đứng riêng không cần quyền giao dịch.

## 8. Nguồn và hỗ trợ

- [Digger1/Jr — EMA200 và cấu trúc, trang 286](https://www.metalsmine.com/thread/930946-aussi-my-thread-and-anything-i-want-to?page=286)
- [Camarilla và mức giữ/phá, trang 292](https://www.metalsmine.com/thread/930946-aussi-my-thread-and-anything-i-want-to?page=292)
- [Stochastic JR, trang 3035](https://www.metalsmine.com/thread/930946-aussi-my-thread-and-anything-i-want-to?page=3035)
- [Aussi — scalping TP nhỏ, bài #47.888](https://www.metalsmine.com/thread/930946-aussi-my-thread-and-anything-i-want-to?page=2395)
- [Aussi — swap và rủi ro tài khoản, trang 67](https://www.metalsmine.com/thread/930946-aussi-my-thread-and-anything-i-want-to?page=67)
- [MetaQuotes MQL4 CopyRates](https://docs.mql4.com/series/copyrates) · [MQL5 CopyRates](https://www.mql5.com/en/docs/series/copyrates) · [MQL5 iMA](https://www.mql5.com/en/docs/indicators/ima) · [MQL5 CopyBuffer](https://www.mql5.com/en/docs/series/copybuffer)
- [CFTC — Rủi ro forex OTC và đòn bẩy](https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/CustomerAdvisory_MustKnowForex.html)
- [Thư viện FrogVu](https://frogvu.com/thu-vien-mt4/) · [FrogVu GOLD](https://frogvu.com/gold/)

Nếu gặp lỗi, gửi phiên bản MT4/MT5, tên symbol, khung, ảnh chart và thông báo Journal (che số tài khoản, số dư, thông tin đăng nhập). Không gửi mật khẩu/mã xác minh. Báo lỗi phần dữ liệu hoặc hình ảnh để được sửa; không xin kèo chắc thắng.
