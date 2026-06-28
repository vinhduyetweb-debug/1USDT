# BTC +1 USDT DAILY SNIPER V2

Mini app PWA tĩnh dùng để lập phiếu futures BTCUSDT thủ công trên OKX với mục tiêu nhỏ: **mỗi ngày chỉ săn +1 USDT net**, không auto trade, không dùng API key, không kết nối private API, không đặt lệnh thật.

Tinh thần sản phẩm:

> Con đường chính là tích sản BTC. Futures chỉ là tiền trà / sân tập phản xạ. BTC mới là kho thóc.

## App này làm gì?

App là một **bộ chặn tay + bộ tính phí + bộ lập phiếu + bộ nhắc kỷ luật**:

- Cập nhật giá BTC bằng public ticker OKX `BTC-USDT-SWAP`, có fallback public ticker và Manual Mode.
- Tính TP/SL cho Long và Short.
- Tính phí theo **notional**, không theo margin.
- Tính gross PnL, fee estimate, net TP, net SL, R:R sau phí.
- Chấm setup S/A/B/C theo checklist 7 điều kiện.
- Khóa futures khi đạt target +1 USDT net, chạm daily stop -2 USDT net hoặc đủ 2 lệnh/ngày.
- Lưu nhật ký lệnh bằng LocalStorage.
- Có Export/Import JSON để backup/restore dữ liệu.
- Có module MFE / chốt non để đánh giá chất lượng thoát lệnh.

## Giới hạn quan trọng

- App **không phải lời khuyên tài chính**.
- App **không đảm bảo lợi nhuận**.
- App không tự đặt lệnh, không auto trade, không gọi private API, không yêu cầu API key.
- Giá public ticker có thể lỗi hoặc chậm; khi lỗi hãy dùng Manual Mode.
- Người dùng tự chịu trách nhiệm nếu nhập lệnh thật trên OKX.

## Công thức chính

Phí tính theo notional:

```text
Fee open = Notional × openFeeRate
Fee close = Notional × closeFeeRate
Total fee = Fee open + Fee close
Gross PnL = Notional × priceMovePercent
Net PnL = Gross PnL - Total fee
```

Mặc định:

- Maker fee: 0.02%
- Taker fee: 0.05%
- Round-trip fee: 0.07%
- Notional mặc định: 350 USDT
- TP: +0.40%
- SL: -0.25%
- Daily target: +1 USDT net
- Daily stop: -2 USDT net
- Max trades/day: 2

Ví dụ với 350 USDT:

- TP +0.40% → gross +1.40 USDT
- Fee 0.07% → khoảng 0.245 USDT
- Net TP → khoảng +1.155 USDT
- SL -0.25% → gross -0.875 USDT
- Net SL → khoảng -1.120 USDT

## Cách dùng mỗi ngày

1. Mở app.
2. Bấm **Cập nhật giá BTC** hoặc nhập tay entry.
3. Tick checklist setup 7 điều kiện.
4. Chọn Safe / Standard / Strong theo grade:
   - Setup S: tối đa 400 USDT.
   - Setup A: 350 USDT.
   - Setup B: 300 USDT hoặc bỏ.
   - Setup C: không trade.
5. Bấm **Lập phiếu**.
6. Chỉ tự nhập lệnh thủ công trên OKX nếu Final Decision là `TRADE`.
7. Sau khi đóng lệnh, lưu nhật ký thực tế.
8. Nếu net hôm nay ≥ +1 USDT: dừng futures.
9. Nếu net hôm nay ≤ -2 USDT hoặc đã đủ 2 lệnh: dừng futures.

## Notional, leverage, margin, fee

- **Notional**: giá trị vị thế dùng để tính PnL và phí.
- **Leverage**: đòn bẩy chỉ làm giảm margin bị khóa, không làm PnL/fee tốt hơn.
- **Margin required** = Notional / Leverage.
- **Fee** luôn tính theo notional.

Ví dụ: 350 USDT notional, x50 → margin khoảng 7 USDT, nhưng PnL và fee vẫn tính trên 350 USDT.

## Cách chạy local

Cách 1: mở trực tiếp `index.html` trong trình duyệt.

Cách 2: chạy server tĩnh để test service worker đúng hơn:

```bash
python -m http.server 5173
```

Sau đó mở:

```text
http://localhost:5173
```

## Cách test

Cần Node.js để chạy validator:

```bash
npm run check
npm run validate
```

## Cách deploy Vercel

```bash
npm run check
npm run validate
git status
git add .
git commit -m "Release V2.0.0 BTC Daily Sniper"
git push origin main
npx vercel --prod
```

Với GitHub Pages, deploy toàn bộ thư mục source vì đây là static PWA.

## Backup / Restore dữ liệu

- Bấm **Export JSON** để tải file backup.
- Bấm **Import JSON** để khôi phục.
- `Clear today` chỉ xóa nhật ký ngày hiện tại.
- `Reset all data` xóa toàn bộ dữ liệu LocalStorage của app này trên trình duyệt.

## LocalStorage keys

```text
BTC_SNIPER_V2_settings
BTC_SNIPER_V2_records
BTC_SNIPER_V2_history
BTC_SNIPER_V2_version
```

## File structure

```text
/
  index.html
  style.css
  app.js
  manifest.json
  service-worker.js
  README.md
  CHANGELOG.md
  package.json
  icons/
    icon.svg
  tools/
    validate-app.js
    logic-tests.js
```

## Version hiện tại

`2.0.0`
"# 1USDT" 
