# 👥 نظام التحقق من الاسم بالقائمة - Username List Verifier

تطبيق عملي على التكرار اللانهائي `while True` والبحث داخل القوائم. يطلب البرنامج اسم المستخدم ويقارنه بقائمة الأسماء المسموحة، ولا يتوقف البرنامج (`break`) إلا إذا تم إدخال اسم صحيح موجود مسبقاً في القائمة.

### 💻 كود البرنامج:
```python
names_list = ["ali", "ahmed", "omer"]

while True:
    user_name = input("ادخل اسمك: ")
    
    if user_name in names_list:
        print("OK")
        break  # يكسر الـ while ويتوقف البرنامج بنجاح
    else:
        print("حاول مرة أخرى")
