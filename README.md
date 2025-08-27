برای نمایش درست این فایل در VSCode دکمه‌های **Ctrl + Shift + V** را به‌صورت همزمان فشار دهید.

# 📊 پروژه تحلیل احساسات متن (Sentiment Analysis)

این پروژه یک **وب‌اپلیکیشن مبتنی بر Jupyter Notebook و ipywidgets** است که قابلیت‌های زیر را ارائه می‌دهد:

1. **پاکسازی متن** از لینک‌ها، کاراکترهای اضافی و تکرار حروف.
2. **تشخیص زبان متن** با استفاده از کتابخانه `langdetect`.
3. **ترجمه خودکار متن به انگلیسی** (در صورت نیاز) با مدل `facebook/m2m100_418M`.
4. **تحلیل احساسات متن** با مدل `j-hartmann/emotion-english-distilroberta-base`.
5. **نمایش نتایج تحلیل** در قالب نمودار و جدول.
6. **ذخیره خروجی‌ها** به فایل‌های Excel و Word به همراه نمودارها.
7. **رابط کاربری تعاملی با تم روشن/تاریک (Dark/Light Mode)**.

---

## 📦 پیش‌نیازها

- **Python 3.10 یا بالاتر**.
- نصب بودن **pip**.
- (اختیاری) **GPU + CUDA** برای اجرای سریع‌تر مدل ترجمه.
- کتابخانه‌های مورد نیاز (در `requirements.txt` ذکر شده است):

```text
torch
transformers
langdetect
pandas
matplotlib
ipywidgets
python-docx
```

---

## ⚙️ مراحل نصب و راه‌اندازی

### 1. کلون کردن پروژه
```bash
git clone https://github.com/username/sentiment-analysis-text.git
cd sentiment-analysis-text
```

### 2. ساخت محیط مجازی (venv)
```bash
python -m venv venv
```

### 3. فعال کردن محیط مجازی
#### در ویندوز:
```bash
venv\Scripts\activate
```
#### در مک / لینوکس:
```bash
source venv/bin/activate
```

### 4. نصب کتابخانه‌ها
```bash
pip install -r requirements.txt
```

> توجه: اگر GPU دارید، اطمینان حاصل کنید که PyTorch مناسب با CUDA نصب شده باشد تا ترجمه سریع‌تر انجام شود.

---

## 🚀 اجرای پروژه

1. نوت‌بوک `Sentiment_Analysis.ipynb` را با Jupyter باز کنید:
```bash
jupyter notebook
```
2. سلول‌های نوت‌بوک را به ترتیب اجرا کنید.
3. صفحه اصلی برنامه نمایش داده می‌شود، از آنجا می‌توانید:
   - **تحلیل تک‌خطی** انجام دهید.
   - **تحلیل پاراگرافی** انجام دهید.
   - نتایج را ذخیره کنید (Excel یا Word).

---

## 📝 نکات مهم

1. **مدل ترجمه `M2M100`**:
   - فایل مدل حدود 1.6 گیگابایت است و در اولین اجرا به‌صورت خودکار دانلود می‌شود.
   - این فایل **نباید در GitHub قرار گیرد**.  
     در `.gitignore` اضافه کنید:
     ```text
     facebook_m2m100_418M/
     ```

2. **ذخیره نتایج**:
   - خروجی‌ها هم به **Excel** و هم به **Word** قابل ذخیره هستند.
   - اگر `python-docx` نصب نباشد، خروجی Word به صورت فایل متنی ذخیره می‌شود.

3. **رابط کاربری**:
   - دکمه تغییر تم در بالای صفحه امکان جابجایی بین **Light/Dark Mode** را فراهم می‌کند.
   - تمامی متن‌ها و کارت‌ها RTL (راست‌به‌چپ) هستند و مناسب فارسی.

4. **توجه به حجم ورودی**:
   - ترجمه و تحلیل احساسات برای متن‌های خیلی طولانی ممکن است زمان‌بر باشد.
   - توصیه می‌شود متن‌ها را به پاراگراف‌های کوتاه تقسیم کنید.

---

## 📂 ساختار فایل‌های پروژه

- `app.ipynb` → نوت‌بوک اصلی اجرای برنامه.
- `fonts/` → فونت فارسی (Vazir) برای رابط کاربری.
- `requirements.txt` → لیست کتابخانه‌های مورد نیاز.
- `README.md` → توضیحات پروژه و راهنمای استفاده.

---

## ⚠️ توجه

- اگر GPU ندارید، ترجمه ممکن است روی CPU کمی کند باشد.
- در صورت نیاز به به‌روزرسانی کتابخانه‌ها:
```bash
pip install --upgrade -r requirements.txt
```

---

## 🛠️ بازسازی `requirements.txt` (در صورت نیاز)
```bash
pip freeze > requirements.txt
```
توجه داشته باشید که PyTorch بسته به CPU/GPU بهتر است جداگانه نصب شود.

---

## 📜 فایل `.gitignore` پیشنهادی

```
# Ignore virtual environment
venv/

# Ignore Python cache
__pycache__/

# Ignore downloaded models (M2M100)
facebook_m2m100_418M/

# Ignore Jupyter checkpoints
.ipynb_checkpoints/

# Ignore OS files
.DS_Store
```
