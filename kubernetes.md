## minikube

最初にk8sクラスタの作成してnamespaceを作成します。

```bash
cd kubernetes
minikube start --vm-driver hyperkit
minikube addons enable ingress
# 状況監視
minikube dashboard
kubectl apply -f ns.yaml
```

次に必要なミドルウェアのコンテナを立てます。

nginxの設定に関しては各環境で異なる可能性が大きいです。  
nip.ioベースで `minikube ip` で確認できるIPに修正してください。

また、 `nginx/secret.yaml` にSSL証明書の準備をすると警告が出ずにアクセスができます。  
SSL証明書の設定を行わなかった場合、 `Kubernetes Ingress Controller Fake Certificate` の証明書が使われます。

```bash
kubectl apply -f postgres
kubectl apply -f redis
kubectl apply -f nginx
```

準備が整ったらdbの準備を行っていきます。  
1つずつ順番に実行してください。  
`db-create.yaml` は初回のためimage pullに時間がかかります。

```bash
cp rails/secret.yaml.sample secret.yaml
cp rails/cm.yaml.sample cm.yaml
kubectl apply -f rails/secret.yaml
kubectl apply -f rails/cm.yaml
kubectl apply -f rails/jobs/db-create.yaml
kubectl apply -f rails/jobs/db-migrate.yaml
kubectl apply -f rails/jobs/db-seed.yaml
kubectl delete -f rails/jobs
```

dbの準備が整ったらrailsのコンテナを立てます。

```bash
kubectl apply -f rails
```

動作確認は以下のコマンドからできます。

```bash
open https://abilitysheet.$(minikube ip).nip.io
```
