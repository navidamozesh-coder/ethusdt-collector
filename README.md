# ETHUSDT Realtime Nobitex Dashboard

داشبورد زنده ETHUSDT با اتصال مستقیم به WebSocket عمومی نوبیتکس؛ بدون API Key و بدون اتصال به حساب کاربری.

## راه‌اندازی
در GitHub به Settings → Pages برو و این موارد را انتخاب کن:
- Source: Deploy from a branch
- Branch: main
- Folder: /docs

سپس داشبورد از این نشانی در دسترس خواهد بود:
https://navidamozesh-coder.github.io/ethusdt-collector/

## داده‌های زنده
- دفتر سفارشات: public:orderbook-ETHUSDT
- معاملات اجراشده: public:trades-ETHUSDT
- کندل‌ها: public:candle-ETHUSDT-5 و -15 و -60
- آمار بازار: public:market-stats-ETHUSDT

تاریخچه اولیه کندل‌ها از REST API دریافت می‌شود و سپس از طریق WebSocket به‌روزرسانی می‌شود.

## نکته
داده زنده تا وقتی صفحه باز و اینترنت متصل است دریافت می‌شود. دکمه JSON یک snapshot از آخرین داده‌های دریافت‌شده دانلود می‌کند. این نسخه در زمان بسته بودن صفحه داده جمع نمی‌کند و برای ذخیره دائمی به سرور همیشه‌فعال نیاز است.

این داشبورد فقط داده عمومی را می‌خواند و هیچ معامله‌ای انجام نمی‌دهد.
