# اتصال ceph pool به RKE2 Kubernetes cluster با استفاده از ceph-csi
در این بخش، یک pool بر روی ceph cluster موجود، خواهیم ساخت و با استفاده از اپراتور ceph-csi به kubernetes cluster متصل خواهیم کرد
## پیش‌نیازها
1. یک ceph cluster
2. یک RKE2 cluster
3. تصاویر یا imageهای مرتبط با ceph-csi
4. Helm
5. Kubectl


## آماده‌سازی ceph cluster 
### نقشه کلی

<p align="center">
![ceph-csi](pictures/block_device_and_kuber.PNG "ceph-csi")
</p>

### ساخت pool 
با استفاده از دستور زیر، یک pool ایجاد کنید و آن را راه‌اندازی کنید (pool ایجاد شده *kube* نام‌گذازی شده)
```shell
sudo su -
ceph osd pool create kube 32
rbd pool init kube
ceph osd pool application enable kube rbd
```
### ساخت کاربر
برای اینکه kubernetes cluster بتواند به ceph pool دسترسی داشته باشد باید برای آن یک نام کاربری به غیر از کاربر *admin* تعریف کنیم.
در ادامه با دستور زیر یک کاربر به نام *kube* ایجاد می‌کنیم و در خروجی ترمینال، رمز کاربر ایجاد شده را بصورت *base64* مشاهده می‌کنیم (این رمز را در جایی مطمئن ذخیره کنید)

```shell
sudo ceph auth get-or-create client.kube mon 'profile rbd' osd 'profile rbd pool=rbd' mgr 'profile rbd pool=rbd'
```
### استخراج مشخصات monitor ها 
در ادامه به مشخصات monitor ها نیاز خواهیم داشت، برای این منظور با استفاده از دستور زیر مشخصات monitor ها و fsid را مشاهده و ذخیره کنید
```shell
sudo ceph mon dump
```

## نصب ceph-csi در kubernetes 
در kubernetes cluster خود

دانلود chart های ceph-csi

```shell
helm repo add ceph-csi https://raw.githubusercontent.com/ceph/ceph-csi/devel/charts
helm repo update
```
در فایل‌های دانلود شده و در قسمت `ceph-csi/charts/ceph-csi-rbd` می‌توانید فایل `ceph-csi-rbd-values.yaml` را مشاهده کنید

میتوانید از این نمونه برای پیکربندی *ceph-csi* خود استفاده کنید

اما در این مخزن می‌توانید از فایل آماده و از قبل پیکربندی شده به نام `my-ceph-csi-values.yaml` استفاده کنید.

## فایل‌های پیکربندی یا config files 
در ابتدا یک *namespace* ایجاد کنید
```shell
kubectl create ns ceph-csi
```
برای اینکه دسترسی مناسب به اینترنت وجود نداشت، تمام *image* های مورد نظر را با استفاده از دستور ```docker pull <image name>``` دانلود و با استفاده از دستور ```docker save -o <new-dockername.tar> <main image name>``` با فرمت tar ذخیره شده و به تمام node های kubernetes cluster در مسیر `/var/lib/rancher/rke2/agent/images` کپی و اضافه شدند

حالا در فایل `my-ceph-csi-values.yaml` تمام namespace ها و سایر اطلاعات مورد نیاز را مطابق با ceph cluster خود تغییر دهید و با استفاده از دستور زیر، آن را *apply* کنید

```shell
helm install ceph-csi ceph-csi/ceph-csi-rbd \
  -n ceph-csi \
  -f ./my-ceph-csi-values.yaml
```

با استفاده از دستور زیر بررسی کنید که آیا تمام pod های مرتبط با *ceph-csi* ایجاد شده باشند

```shell
kubectl -n ceph-csi get pod
```

### ساخت یک storage class 
همانند فایل `ceph-csi-sc.yaml` یک **storage class** ایجاد کنید و آن را *apply* کنید
```shell
kubectl apply -f ceph-csi-sc.yaml
```
دقت کنید که storage class ها در سطح cluster ایجاد می‌شوند و نه در سطح namespace ها، از این رو نیازی به مشخص کردن *namespace* برای آنها نیست

### ایجاد یک PVC (Persistent Volume Claim)
همانند فایل `ceph-pvc.yaml` یک فایل مناسب برای pvc ایجاد کنید
```shell
kubectl apply -f ceph-pvc.yaml
```
در نوشتن فایل pvc باید توجه داشته باشید که pvc ها در سطح namespace هایی ایجاد خواهند شد که pod هایی که قرار است از آنها استفاده کنند در آن namespace حضور داشته باشند.

### بررسی صحت عملکرد 
در صورت انجام مراحل، بدون مشکل یا خطا، خروجی دستور زیر، به ما خواهد گفت که اتصال بین kubernetes و ceph برقرار شده است یا خیر، اگر status برابر با Bound بود،‌اتصال برقرار است، اما اگر Pending بود، به احتمال بسیار زیاد، مقادیر `my-ceph-csi-values.yaml` را به درستی تعریف نکرده‌اید (به دنبال ایراد در clusterID ها یا نام‌های کاربری باشید، البته اگر از صحت عملکرد و ارتباط خوشه ceph خود مطمئن هستید)

```shell
$ kubectl get pvc
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
test-pvc   Bound    pvc-857bb0b3-1b56-4315-b7f0-c2fe9919c0f3   10Gi       RWO            csi-rbd-sc     <unset>                 104m
```
### استفاده از pvc در یک pod 

برای استفاده از pvc ایجاد شده در یک pod می‌توانید از نمونه فایل `testpod.yaml` استفاده کنید

```sh
kubectl apply -f testpod.yaml
```
