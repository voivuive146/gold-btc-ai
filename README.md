# GOLD & BTC AI — bản thử nghiệm PWA

## Đã có trong bản thử nghiệm
- Giao diện điện thoại cài như ứng dụng web (PWA).
- Biểu đồ nến BTCUSDT trực tiếp.
- Chuyển Binance Spot / USD-M Futures.
- Khung M1, M5, M15, H1, H4.
- Bộ lọc kỹ thuật thử nghiệm EMA20/50, RSI14, MACD, ATR14.
- Tín hiệu BUY / SELL / WAIT và thông báo trình duyệt.
- Ô nhập số dư và tính mức rủi ro 1% bằng USD.

## Chưa có
- Feed XAUUSD/Exness: cần quyền và thông tin kỹ thuật Exness API phù hợp tài khoản.
- Dữ liệu TradingView: bản này dùng Lightweight Charts và feed Binance, không phải feed TradingView.
- Đồng bộ tín hiệu đa khung H1/M15/M5/M1; hiện tín hiệu tính trên khung chart đang chọn.
- Tính lot chính xác cho Exness: cần contract size, tick size/value và currency của từng symbol.
- APK native đã ký. Đây là PWA source để thử trước.

## Cài thử trên Android
1. Đưa thư mục này lên một hosting HTTPS (ví dụ hosting riêng).
2. Mở đường dẫn bằng Chrome trên Android.
3. Chọn menu ⋮ > "Cài đặt ứng dụng" hoặc "Thêm vào màn hình chính".
4. Mở ứng dụng từ biểu tượng mới tạo.

Không mở file index.html trực tiếp bằng trình quản lý tệp vì WebSocket, service worker và cài PWA cần môi trường web phù hợp.

## Lưu ý an toàn
- Bản này chỉ là nguyên mẫu kỹ thuật, không phải lời khuyên đầu tư.
- Không kết nối tài khoản giao dịch, không đặt lệnh, không cần API key Binance.
- Tín hiệu chưa được backtest và không được dùng làm căn cứ duy nhất để giao dịch tiền thật.
- Dữ liệu BTC Spot và Futures là hai thị trường khác nhau; không trộn lẫn.
- Bảo đảm tuân thủ điều khoản của nhà cung cấp dữ liệu khi triển khai thương mại.
