# راه اندازی zabbix server روی kubernetes




## توضیحات 
### zabbix-ns
در این فایل namespace مورد نظر برای ساخته شدن تعریف شده است که zabbix stack قرار است در این namespace راه اندازی شود.

```shell
kubectl apply -f zabbix-ns.yaml
```
### secret
رمزهای عبور و نام‌های کاربری در فایل *secret* تعریف شده‌اند، از همین رو باید قبل از apply کردن configهای مرتبط، پیکربندی secret را apply کنیم.
```shell
kubectl apply -f secret.yaml
```
### postgresdb-deployment

فایل deployment مخصوص database از نوع postgres را تعریف میکند

**خلاصه فایل**
- تعریف یک PersistentVolume
- تعیین کردن storageClassName به manual به این معنی که PVC از این PV قرار است استفاده کند
- مشخص کردن حداکثر فضای PV
- مشخص کردن آدرس mount در ماشین میزبان
- تعریف PersistentVolumeClaim
- استفاده از storageClassName از نوع manual برای provision شدن PV برای آن
- تعریف accessModes از نوع ReadWriteOnce به این معنا که این PVC فقط توسط یک pod روی node مورد نظر قابل استفاده باشد
- اختصاص تمام حجم در نظر گرفته شده در PV برای این PVC
- در ادامه با استفاده از nodSelector مشخص می‌کنیم که این pod تنها روی worker-02 راه اندازی شود
- تعداد replica را به دلیل محیط تستی و منابع محدود ۱ در نظر می‌گیریم

پیچیدگی deployment های در همین یک فایل بود، الباقی فایل deployment ها را نیز با استفاده از env های معرفی شده در سایت رسمی zabbix به فایل ها اضافه میکنیم

## قدم نهایی (ساخت container ها)

*در زمان راه اندازی حتمأ باید به ترتیب apply کردن deployment ها دقت کنید*

1. راه اندازی database

با استفاده از دستور زیر database را ایجاد کنید:

```
kubectl apply -f postgresdb-deployment.yaml
```

2. راه اندازی zabbix server

با استفاده از دستور زیر فایل zabbix server را ایجاد کنید:

```
kubectl apply -f zabbix-srv.yaml
```

3. راه اندازی zabbix nginx

در نهایت با استفاده از دستور زیر nginx را ایجاد کنید:

```
kubectl apply -f zabbix-nginx.yaml
```

در نهایت با استفاده از آدرس https://masternodeIP:30080 وارد پنل zabbix شوید

نام کاربری و رمز عبور پیش فرض
```
username: Admin
password: zabbix
```

