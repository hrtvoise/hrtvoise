# برنامه اجرایی MVP هم‌حلقه

## ۱) خروجی فاز MVP (۸ تا ۱۲ هفته)

- ثبت‌نام و ورود با OTP
- پروفایل پایه کاربر
- ایجاد/انتشار رویداد (نسخه کنترل‌شده)
- جستجو و مشاهده جزئیات رویداد
- رزرو، پرداخت و صدور رسید
- امتیازدهی پایه پس از رویداد
- پنل ادمین حداقلی برای نظارت

---

## ۲) معماری منطقی سرویس‌ها

- **Auth Service:** OTP، JWT، مدیریت نشست‌ها
- **User Service:** پروفایل، علاقه‌مندی‌ها، وضعیت احراز
- **Event Service:** رویداد، ظرفیت، قوانین، وضعیت انتشار
- **Booking Service:** رزرو، ضد overbooking، سیاست لغو
- **Payment Service:** تراکنش، callback درگاه، تسویه
- **Review Service:** امتیاز و بازخورد دوطرفه
- **Admin Service:** گزارش‌ها، تأییدها، مسدودسازی

---

## ۳) مدل داده پیشنهادی (سطح بالا)

- `users`
- `user_profiles`
- `verifications`
- `events`
- `event_slots`
- `bookings`
- `payments`
- `wallets`
- `wallet_transactions`
- `reviews`
- `reports`
- `notifications`

**اصل کلیدی:** اطلاعات حساس (آدرس دقیق، شماره تماس) باید رمزنگاری‌شده در DB ذخیره شود.

---

## ۴) APIهای کلیدی MVP

### احراز هویت
- `POST /auth/otp/request`
- `POST /auth/otp/verify`
- `POST /auth/refresh`

### کاربران
- `GET /me`
- `PATCH /me/profile`

### رویداد
- `GET /events`
- `GET /events/{id}`
- `POST /events` *(محدود به میزبان مجاز)*
- `PATCH /events/{id}`

### رزرو و پرداخت
- `POST /bookings`
- `POST /payments/initiate`
- `POST /payments/callback`
- `GET /bookings/{id}/receipt`

### بازخورد
- `POST /reviews`
- `GET /users/{id}/ratings`

### ادمین
- `GET /admin/reports`
- `POST /admin/verifications/{id}/approve`
- `POST /admin/users/{id}/block`

---

## ۵) الزامات امنیتی اجرای MVP

- محدودسازی نرخ درخواست برای OTP و لاگین
- امضای امن callback پرداخت و idempotency key
- RBAC: نقش‌های `guest`،`host`،`admin`
- ثبت رخداد امنیتی (audit log) برای اقدامات حساس
- ماسک داده حساس در لاگ‌ها

---

## ۶) معیارهای پذیرش MVP

- زمان ثبت‌نام تا مشاهده لیست رویداد < ۳ دقیقه
- خطای رزرو همزمان (race condition) نزدیک صفر با قفل‌گذاری مناسب
- موفقیت callback پرداخت > ۹۹٪
- پوشش تست APIهای حیاتی > ۷۰٪

---

## ۷) بک‌لاگ اولویت‌دار (Sprint 0/1)

1. اسکلت پروژه و CI/CD
2. ماژول OTP و JWT
3. مدل کاربر/پروفایل
4. CRUD رویداد + جستجوی پایه
5. رزرو با کنترل ظرفیت
6. درگاه پرداخت sandbox
7. امتیازدهی پایه
8. پنل ادمین حداقلی

