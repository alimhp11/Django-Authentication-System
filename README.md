# 🔐 سیستم احراز هویت حرفه‌ای با Django

این پروژه یک **سیستم احراز هویت (Authentication) حرفه‌ای** است که با استفاده از  
**Django** و **Django REST Framework** پیاده‌سازی شده و مناسب استفاده در پروژه‌های واقعی می‌باشد.

هدف این پروژه نمایش تسلط بر مفاهیم:
- طراحی بک‌اند
- امنیت
- احراز هویت
- API نویسی استاندارد

---

## 🎯 امکانات پروژه

- ✅ Custom User Model (بر پایه email)
- ✅ ثبت‌نام کاربر (Register API)
- ✅ ورود کاربر با JWT
- ✅ استفاده از Django REST Framework
- ✅ مدیریت دسترسی‌ها (Permissions)
- ✅ پنل ادمین حرفه‌ای
- ✅ ساختار تمیز و استاندارد پروژه
- ✅ مناسب توسعه Frontend یا اتصال به اپلیکیشن موبایل

---

## 🧠 چرا Custom User Model؟

در پروژه‌های واقعی:
- ورود با ایمیل
- نقش‌ها (Admin / User)
- توسعه‌پذیری
بسیار مهم است.

به همین دلیل در این پروژه از  
`AbstractBaseUser` و `PermissionsMixin`  
استفاده شده است.

---

## 🛠 تکنولوژی‌های استفاده شده

- Python
- Django
- Django REST Framework
- JWT Authentication (SimpleJWT)
- SQLite (برای محیط توسعه)

---

## 📂 ساختار پروژه

