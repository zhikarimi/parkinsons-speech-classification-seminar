# Early Detection of Parkinson's Disease from Speech Signals (Seminar & Code)

این مخزن شامل نوت‌بوک‌های پایتون، مستندات و اسلایدهای سمینار با عنوان **«تشخیص خودکار بیماری پارکینسون در مراحل اولیه»** (استاد راهنما: دکتر محمد منثوری) است[cite: 45].

## ساختار مخزن
- `notebooks/Seminar_2.ipynb`: پیاده‌سازی طبقه‌بند SVM با هسته سفارشی `m-arcsinh` و ارزیابی روی داده‌های گفتاری پارکینسون[cite: 31].
- `notebooks/Seminar_P_8.ipynb`: مقایسه طبقه‌بندهای `KNN`، `MLP`، `SVM` و `RF` همراه با `StandardScaler`، `SelectKBest` و `RFECV` روی مجموعه ویژگی‌های گفتاری پارکینسون[cite: 57].
- `docs/`: فایل‌های ارائه (`pptx` و `pdf`) و توضیحات اسلایدها و ساختار کد (`docx`)[cite: 44, 45, 56, 58, 59, 63].
- `references/`: مقالات مرجع بررسی‌شده در سمینار[cite: 22, 32].

## نکات کلیدی و مقایسه مقاله با خروجی کد
- در مقاله مرجع (مجموعه داده UCI شامل ۱۸۸ بیمار PD و ۶۴ فرد سالم با ۷۵۴ ویژگی صوتی)، انتخاب زیرمجموعه ویژگی با روش Wrapper روی ۸ تا ۲۰ ویژگی انجام شده و طبقه‌بند **SVM** بهترین عملکرد را ثبت کرده است[cite: 32, 34, 40].
- در اجرای کد `Seminar_P_8.ipynb` با تقسیم `train_test_split` و استانداردسازی، طبقه‌بند **KNN** (`n_neighbors=3`) با دقت `0.92`، Recall برابر `0.98` و F1-score برابر `0.95` بهترین نتیجه را به دست آورده است؛ همچنین `SelectKBest` برای MLP و SVM تعداد `10` ویژگی و `RFECV` برای RF تعداد `87` ویژگی انتخاب کرده است[cite: 57].

## راه‌اندازی محیط و اجرا
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook