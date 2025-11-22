# ساخت و مدیریت ceph cluster با استفاده از cephadm روی ماشین مجازی لینوکسی
در این پروژه یک **kubernetes cluster** را با استفاده از **RKE2** را بر روی سه ماشین مجازی لینوکسی، راه‌اندازی و پیاده‌سازی می‌کنیم و همچنین برای مدیریت راحت‌تر این cluster، پنل مدیریتی **Rancher UI** را نیز نصب می‌کنیم تا بتوانیم از طریق مرورگر و بصورت Graphical، این cluster را مدیریت کنیم.

## پیش‌نیازها
1. سه عدد ماشین مجازی که اطلاعات برروی تمام ماشین‌ها نوشته می‌شود
2. مقدار منحصربه‌فرد machine-id و hostname به ازای هر ماشین
3. اجازه دسترسی به حساب root ماشین‌های مجازی از طریق SSH ماشین مجازی admin
4. دسترسی به اینترنت (در این روش از script های برخط استفاده شده است)
5. اختلاف زمانی بین سیستم‌ها کمتر از 0.05 ثانیه باشد (استفاده از ntp server)
6. Docker or Podman Installed

### پیکربندی ماشین مجازی
1. bootstrap node:    
   1. name: ceph-01
   2. config: 2 vCPU + 4GB RAM
   3. data store: 16GB for / + 64GB with no filesystem
2. node 2:
   1. name: ceph-02
   2. config: 2 vCPU + 4GB RAM
   3. data store: 16GB for / + 64GB with no filesystem
3. node 3:
   1. name: ceph-03
   2. config: 2 vCPU + 4GB RAM
   3. data store: 16GB for / + 64GB with no filesystem

    

### شبکه:

پورت‌هایی که برای دسترسی ceph node ها به یکدیگر باید در سطح شبکه برای تمام node ها در دسترس باشند

| Port          | Protocol | Description        |
|---------------|----------|--------------------|
| `6789`        | TCP      | ceph monitor (MON) |
| `9283`        | TCP      | ceph manager (MGR) |
| `7300 - 6800` | TCP      | ceph OSD           |
| `8433`        | TCP      | ceph web dashboard |
| `22`          | TCP      | SSH                |


شماره پورت‌های مورد استفاده را می‌توانید از سایت رسمی ceph در این آدرس، مشاهده کنید 
https://docs.ceph.com/en/latest/

### برقراری SSH به ماشین‌ مجازی
به ماشین مجازی bootstrap خود SSH بزنید و به آن متصل شوید


### نصب پیش‌نیازها
```sh
sudo apt update && sudo apt install -y curl wget chrony cephadm ceph-common lvm2 software-properties-common 
```
همچنین پیش‌نیازها را با دستور زیر بر روی ماشین‌های ceph-02 و ceph-03 نیز نصب کنید
```shell
sudo apt update && sudo apt install -y curl wget chrony lvm2 software-properties-common
```

## تنظیمات اولیه
در ابتدا باید در ceph-02 و ceph-03 امکان لاگین با استفاده از کاربر root را فعال کنیم، برای این منظور به ceph-02 متصل می‌شویم

فایل `/etc/ssh/sshd_config` را ویرایش کنید و مقادیر زیر را به آن اضافه کنید

```shell
PermitRootLogin yes
PasswordAuthentication yes
```
سپس در `/etc/hosts` آدرس IP و Hostname سایر node ها را نیز اضافه کنید
```shell
sudo nano /etc/hosts/
<CEPH-01 IP ADD>  ceph-01
<CEPH-02 IP ADD>  ceph-02
<CEPH-03 IP ADD>  ceph-03
```
حالا به ماشین bootstrap خود که همان ceph-01 است بازگردید و مانند مرحله قبل فایل `/etc/hosts` را ویرایش کنید

هدف از این کار این است که تمام ceph node ها بتوانند با استفاده از hostname، یکدیگر را ببینند

در مرحله بعدی برروی ceph-01 یا همان bootstrap، یک فایل ایجاد کنید و تنظیمات دسترسی به سایر node ها در آن قرار دهید

```shell
sudo mkdir /root/.ssh/
cd /root/.ssh/
sudo cat <<EOF > config
Host ceph-02
Hostname <ceph-02 IP add>
port 22
user root
Host ceph-03
Hostname <ceph-03 IP add>
port 22
user root
EOF
```
در همان ceph-01 با استفاده از دستور زیر و وارد کردن رمز عبور کاربر root دیگر node ها، مشخصات ورود آن‌ها در سیستم ceph-01 ذخیره می‌شود
```shell
ssh-copy-id ceph-02
ssh-copy-id ceph-03
```

##  ایجاد bootstrap 
از آنجایی که ceph-01 را بعنوان bootstrap در نظر گرفته‌ایم، به این سرور متصل میشویم و با استفاده از دستور زیر، bootstrap را راه‌اندازی می‌کنیم

```sh
sudo cephadm bootstrap --mon-ip <ceph-01 IP>
```
پس از اجرای این دستور و در صورت موفقیت‌آمیز بودن فرآیند، نام‌کاربری و رمزعبور پنل به ما نمایش داده خواهد شد، با استفاده از مشخصات نمایش داده شده وارد پنل کاربری شوید

### expand cluster
در صفحه باز شده از طریق گزینه Add، تمام node های موجود را اضافه کنید

<لینک عکس>

دقت داشته باشید که این فرآیند کمی طول می‌کشد

سپس باید هارد دیسک‌ها را انتخاب کنید

<لینک عکس>

