# ساخت و مدیریت Rancher Kubernetes Engin V2 (RKE2 & Rancher UI) بر روی ماشین مجازی لینوکسی
در این پروژه یک **kubernetes cluster** را با استفاده از **RKE2** را بر روی سه ماشین مجازی لینوکسی، راه‌اندازی و پیاده‌سازی می‌کنیم و همچنین برای مدیریت راحت‌تر این cluster، پنل مدیریتی **Rancher UI** را نیز نصب می‌کنیم تا بتوانیم از طریق مرورگر و بصورت Graphical، این cluster را مدیریت کنیم.

## پیش‌نیازها
1. ماشین مجازی لینوکسی توزیع دبیان و نسخه ۱۲ (یک ماشین بعنوان *masternode* و دو ماشین بعنوان *workernode*)
2. مقدار منحصربه‌فرد machine-id و hostname به ازای هر ماشین
3. دسترسی به اینترنت (در این روش از script های برخط استفاده شده است)
4. Helm
5. Kubectl
6. Rancher UI
7. Certificate 
8. Nginx App

    

### پیکربندی ماشین مجازی
1. master node:    
   1. name: masternode-01
   2. config: 2 vCPU + 4GB RAM
   3. data store: 20GB for / + 20GB for /var + 10GB for /data
2. worker node 1:
   1. name: worker-01
   2. config: 4 vCPU + 8GB RAM
   3. data store: 20GB for / + 30GB for /var + 10GB for /data
3. worker node 2:
   1. name: worker-02
   2. config: 4 vCPU + 8GB RAM
   3. data store: 20GB for / + 30GB for /var + 10GB for /data

    

### شبکه:
1. Firewall: Allow HTTP, Allow HTTPS, Add another tag (rke-tag)
2. Hostname: masternode-01

| Port          | Protocol | Description                                                      |
| ------------- | -------- |------------------------------------------------------------------|
| `9345`        | TCP      | RKE2 cluster API (توسط agent ها برای register شدن استفاده میشود) |
| `6443`        | TCP      | Kubernetes API server                                            |
| `10250`       | TCP      | Kubelet metrics                                                  |
| `30000-32767` | TCP      | NodePorts                                                        |
| `8472`        | UDP      | Flannel VXLAN (if using default CNI)                             |


شماره پورت‌های مورد استفاده را می‌توانید از سایت رسمی rke2 در این آدرس، مشاهده کنید 
https://docs.rke2.io/install/requirements


### برقراری SSH به ماشین‌های مجازی
به ماشین مجازی خود SSH بزنید و به آن متصل شوید

### Update System
```sh
sudo apt update && sudo apt upgrade -y
```

### نصب پیش‌نیازها
```sh
sudo apt update && sudo apt install -y curl wget lsb-release apt-transport-https ca-certificates software-properties-common 
```


## نصب RKE2 Cluster 

### ساخت RKE2 Server Node بر روی masternode-01 
توجه داشته باشید که تمام دستورات را باید با کاربر *root* و یا دسترسی *sudo* اجرا کنید

```sh
sudo su
```

### اجرای نصاب 
```sh
curl -sfL https://get.rke2.io | sh -
```

### فعال کردن rke2-server سرویس 
```sh
systemctl enable rke2-server.service
```

### راه‌اندازی rke2-server سرویس (کمی طول می‌کشد تا اجرا شود) 
```sh
sudo systemctl start rke2-server.service
```

### برای بررسی لاگ‌ها می‌توانید از این دستور استفاده کنید 
```sh
journalctl -u rke2-server -f
```

تمام پیکربندی‌ها در این آدرس ذخیره می‌شوند `/etc/rancher/rke2/` 
```sh
sudo su
ls /etc/rancher/rke2
```

```sh
vim /etc/rancher/rke2/rke2.yaml
```
این خط را به انتهای فایل اضافه کنید و آن را ذخیره کنید

```sh
write-kubeconfig-mode: "0644"
```


بصورت پیش‌فرض kubectl, crictl و ctr نصب می‌شوند ولی در این آدرس: `/var/lib/rancher/rke2/bin/`

```sh
sudo ls /var/lib/rancher/rke2/bin/
```

از محیط `sudo` خارج شوید تا پیکربندی *kubectl* را انجام دهیم

```sh
exit
```

```sh
mkdir -p ~/.kube/config
sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config/
sudo chown $(whoami):$(whoami) ~/.kube/config/
```

حالا باید باینری‌های kubectl را به PATH اضافه کنیم

```sh
export PATH=$PATH:/var/lib/rancher/rke2/bin/
export KUBECONFIG="$HOME/.kube/config/rke2.yaml" >> $HOME/.bashrc
```
برای اینکه بتوانیم از *kubectl* برروی سیستم شخصی و ریموت نیز استفاده کنیم، فایل **rke2.yaml** را در سیستم شخصی خود دانلود کنید و مراحل قبلی را انجام دهید با این تفاوت که مقدار *server* را با مقدار IP سرور masternode خود تغییر دهید

اگر auto complete برای kubectl کار نمی‌کرد از دستورات زیر استفاده کنید

```shell
source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc
```

بررسی node ها
```sh
kubectl get nodes
```
```sh
kubectl get pods -A
```


مقدار *node-token* توکن را ذخیره کنید
```sh
sudo cat /var/lib/rancher/rke2/server/node-token
```
باید شبیه به این باشد

```sh
K10685ee9a59c125d6d9cb7b543542cf85cd05d677b036e4664::server:0810b3f5f2f6f07c916dfaf71bb
```


## ساخت RKE2 agent Node 
دستورات زیر را در *worker* های خود اجرا کنید

```sh
sudo su
```

### اجرا نصاب
```sh
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
```

### فعال کردن سرویس rke2-agent 
```sh
systemctl enable rke2-agent.service
```

### پیکربندی rke2-agent برای ملحق شدن به cluster 
```sh
mkdir -p /etc/rancher/rke2/
vim /etc/rancher/rke2/config.yaml
```

این مقادیر را در فایل config جایگذاری کنید و مقادیر را متناسب با cluster خود تغییر دهید 

```sh
server: https://<server>:9345
token: <token from server node>
```
که <token> آدرس سرور masternode و <sever> مقدار token است که در مراحل قبل ذخیره کردیم


### شروع کردن سرویس (چند دقیقه طول می‌کشد) 
```sh
systemctl start rke2-agent.service
```
برای بررسی لاگ‌ها نیز میتوانید از دستور زیر استفاده کنید

```sh
journalctl -u rke2-agent -f
```
برای بررسی node های اضافه شده از این دستور استفاده کنید

```sh
kubectl get nodes
```
در انتها با استفاده از دستور زیر، تمام pod ها را بررسی می‌کنیم، باید تمام pod ها در حالت *running* باشند و حدالامکان restart نشده باشند

```shell
kubectl get pods -A
```
## راه‌اندازی یک بارگُنج آزمایشی 

### یک deployment آزمایشی
```sh
kubectl create deployment nginx --image=nginx
```

### Expose کردن پورت ۸۰ برای دسترسی از بیرون
```sh
kubectl expose deployment nginx --port=80 --type=NodePort
```
با استفاده از دستور زیر، شماره پورت اختصاص داده شده به این pod را ببینید
```sh
kubectl get svc
```
حالا با استفاده از آدرس IP یکی از node ها و شماره پورت دیده شده در مرحله قبل و با استفاده از مرورگر خود وارد شوید

```sh
IP:NodePort
```

## راه‌اندازی Rancher UI 

### بر روی masternode 
نصب Helm

```sh
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
```
اضافه کردن Rancher به Helm

```sh
helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
helm repo update
```

### نصب Cert-Manager (چرا که Rancher برای مدیریت TLS نیاز به certificate دارد) 
ساخت cert-manager namespace
```sh
kubectl create namespace cert-manager
```

```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

```sh
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --version v1.14.2 \
  --set installCRDs=true
```
بسته به سرعت اینترنت و سخت‌افزار سیستم خود، کمی صبر کنید

حالا pod ها را بررسی کنید
```sh
kubectl get pods -n cert-manager
```


### نصب rancher 
ساخت cattle-system namespace
```sh
kubectl create namespace cattle-system
```

نصب Rancher با استفاده از امضا self-signed
```sh
helm install rancher rancher-latest/rancher \
  --namespace cattle-system \
  --set hostname=<CONTROL_PLANE_PUBLIC_IP>.nip.io \
  --set replicas=1 \
  --set bootstrapPassword=admin
```
##### توجه داشته باشید که باید کمی صبر کنید تا تمام pod ها ساخته و راه‌اندازی شوند تا بتوانید به صفحه UI متصل شوید 

1. به جای <CONTROL_PLANE_PUBLIC_IP> آدرس masternode را بگذارید
2. وقتی این دستور را اجرا می‌کنید، دو مقدار مهم را در ترمینال مشاهده خواهید کرد؛ در ابتدا، آدرس url برای ورود به صفحه UI و همچنین رمز اولیه ورود


```sh
echo https://192.168.107.66.nip.io/dashboard/?setup=$(kubectl get secret --namespace cattle-system bootstrap-secret -o go-template='{{.data.bootstrapPassword|base64decode}}')
```
```sh
kubectl get secret --namespace cattle-system bootstrap-secret -o go-template='{{.data.bootstrapPassword|base64decode}}{{ "\n" }}'
```

3. حالا به صورت زیر، آدرس را در مرورگر خود وارد کنید و خطای certificate مرورگر را نادیده بگیرید و وارد شوید
```sh
https://192.168.107.66.nip.io
```
4. در صفحه باز شده باید یک رمز جدید انتخاب کنید
5. Rancher داخل kubernetes cluster خود را register می‌کند و تمام موارد مورد نیاز را نمایش خواهد داد


