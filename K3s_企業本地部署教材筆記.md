# K3s 企業本地部署教材筆記

## 1. 目標

本筆記用來說明如何在**本地 VM 環境**中，先以 **2 台起步**建立 K3s，並保留未來擴充到 **3 台以上**的空間。

這份教材的重點是：

- 先讓系統能跑起來
- 再逐步增加可用性與擴充性
- 支援**離線安裝**或內網環境
- 適合部署像 `AppSix` 這類 Docker 化應用

## 2. 方案選擇

### 推薦方案

- `K3s`

### 為什麼選 K3s

- 安裝簡單
- 資源需求低
- 適合 VM 實驗環境
- 支援離線安裝
- 未來可擴展到多節點

### 不優先考慮的方案

- `kind`：適合本機測試，但不是跨 VM 的正式叢集方案
- `kubeadm`：較接近原生 Kubernetes，但安裝與維運較繁瑣
- `OpenShift`：平台完整，但對小型實驗環境太重

## 3. 教學情境

### 現況

- 全部在本地
- 使用虛擬機
- 先做 2 台起步
- 預留未來擴展到 3 台以上

### 教學目標

1. 學會規劃 VM 規格
2. 學會檢查安裝前條件
3. 學會離線安裝 K3s
4. 學會把應用部署到叢集
5. 學會從 2 台擴展到 3 台以上

## 4. 建議拓撲

### 2 台起步版本

- `VM1`: `K3s server + worker`
- `VM2`: `K3s agent`

這個版本可以先跑應用，但**不算真正 HA**。

### 可擴充版本

- `VM1`: `K3s server + worker`
- `VM2`: `K3s agent`
- `VM3`: `K3s agent` 或未來升級成 `server`

### 進一步擴展版本

- `VM1`: `server`
- `VM2`: `server`
- `VM3`: `server`
- 再加更多 `worker`

## 4.1 完整架構圖

下面這張圖描述的是「本地 VM + K3s + AppSix」的完整教學架構，包含使用者入口、叢集入口、應用層、節點層與可選周邊元件。

```mermaid
flowchart TB
  U["User / Browser / curl"]
  DNS["DNS / Hosts 檔"]
  ING["Ingress Controller"]
  SVC["Service: ClusterIP"]
  DEP["Deployment: AppSix"]

  subgraph VMNET["Local VM Network"]
    subgraph VM1["VM1: k3s-1"]
      S1["K3s server + worker"]
      P1["AppSix Pod 1"]
      N1["Container runtime / kubelet"]
    end

    subgraph VM2["VM2: k3s-2"]
      A1["K3s agent"]
      P2["AppSix Pod 2"]
      N2["Container runtime / kubelet"]
    end

    subgraph VM3["VM3: k3s-3"]
      A2["K3s agent or future server"]
      P3["Optional future worker / replica"]
      N3["Container runtime / kubelet"]
    end
  end

  REG["Optional: Private Registry"]
  STG["Optional: NFS / Longhorn / Other Storage"]
  MON["Optional: Prometheus / Grafana"]

  U --> DNS --> ING --> SVC --> DEP
  DEP --> P1
  DEP --> P2

  ING --> VM1
  ING --> VM2
  ING --> VM3

  P1 --- S1
  P2 --- A1
  P3 --- A2

  N1 --- REG
  N2 --- REG
  N3 --- REG

  P1 --- STG
  P2 --- STG
  P3 --- STG

  S1 --- MON
  A1 --- MON
  A2 --- MON
```

### 圖解重點

- 使用者先透過 `DNS` 或 `hosts` 解析到入口
- `Ingress Controller` 負責把流量導到 `Service`
- `Service` 再把流量分配到 `Deployment` 管理的 Pod
- `Pod` 會分散到不同 VM，盡量避免都在同一台
- `VM1` 是起始 server，後面可逐步升級成多 server 架構
- `Private Registry`、`Storage`、`Monitoring` 都是可選擴充元件

## 4.2 叢集演進圖

這張圖更適合用來說明「從 2 台起步，未來擴到 3 台以上」的路線。

```mermaid
flowchart LR
  subgraph P1["Phase 1: 2 台起步"]
    VM1A["VM1\nK3s server + worker"]
    VM2A["VM2\nK3s agent"]
    APP1["AppSix\n2 replicas"]
    VM1A --> APP1
    VM2A --> APP1
  end

  subgraph P2["Phase 2: 加第 3 台"]
    VM3B["VM3\nK3s agent"]
    APP2["AppSix\nmore stable scheduling"]
    VM3B --> APP2
  end

  subgraph P3["Phase 3: 3+ 台正式化"]
    CP1["CP1"]
    CP2["CP2"]
    CP3["CP3"]
    W1["Worker 1"]
    W2["Worker 2"]
    W3["Worker 3+"]
    CP1 --- CP2 --- CP3
    W1 --- W2 --- W3
  end
```

## 5. 三台 VM 建議規格

### 基本配置

| 項目 | VM1 | VM2 | VM3 |
|---|---|---|---|
| 主機名稱 | `k3s-1` | `k3s-2` | `k3s-3` |
| 角色 | `server + worker` | `agent` | `agent` |
| OS | `Ubuntu Server 22.04 LTS` | `Ubuntu Server 22.04 LTS` | `Ubuntu Server 22.04 LTS` |
| CPU | `2 vCPU` | `2 vCPU` | `2 vCPU` |
| RAM | `4 GB` | `4 GB` | `4 GB` |
| Disk | `40 GB SSD` | `40 GB SSD` | `40 GB SSD` |
| IP | `192.168.56.11` | `192.168.56.12` | `192.168.56.13` |
| Gateway | `192.168.56.1` | `192.168.56.1` | `192.168.56.1` |
| DNS | `8.8.8.8` 或內網 DNS | `8.8.8.8` 或內網 DNS | `8.8.8.8` 或內網 DNS |

### 如果想更接近正式 HA

- 每台可提高到 `4 vCPU`
- 每台可提高到 `6~8 GB RAM`
- 磁碟可提高到 `60 GB SSD`

## 6. 安裝前檢查清單

### 主機與作業系統

- [ ] 3 台 VM 都已建立完成
- [ ] OS 一致，建議 `Ubuntu Server 22.04 LTS`
- [ ] 3 台主機名都唯一
- [ ] 3 台都有固定 IP
- [ ] 3 台可互相 ping 通
- [ ] 時間同步正常
- [ ] 磁碟空間足夠
- [ ] 建議使用 SSD

### 網路

- [ ] `6443/tcp` 可通
- [ ] 如果使用 Flannel VXLAN，`8472/udp` 可通
- [ ] 若要用 metrics server，`10250/tcp` 可通
- [ ] 若未來升級成 embedded etcd HA，`2379-2380/tcp` 預留好

### 系統設定

- [ ] `systemd` 正常
- [ ] `iptables` / `nftables` 不會干擾 K3s
- [ ] 防火牆可先關閉，或先放行必要埠
- [ ] 如果是離線環境，安裝檔與映像檔已準備完成

## 7. K3s 安裝前提

根據官方文件，K3s 的基本條件包括：

- 每台節點主機名不能重複
- 需要可用的網路連線
- 預設情況下，server 需讓 `6443/tcp` 對其他節點可達
- 使用 Flannel 時需注意內部網路埠
- SSD 會比傳統磁碟更適合

## 8. 離線安裝觀念

K3s 支援 `air-gapped` 安裝。離線安裝時，通常需要準備：

- `k3s` binary
- `install.sh`
- `k3s-airgap-images-*.tar.zst`
- 若有私有 registry，再加上 `registries.yaml`

### 離線安裝核心流程

1. 在可上網的機器下載所需檔案
2. 把檔案搬到 VM
3. 將映像檔放到 `/var/lib/rancher/k3s/agent/images/`
4. 將 `k3s` 放到 `/usr/local/bin/k3s`
5. 執行安裝時使用 `INSTALL_K3S_SKIP_DOWNLOAD=true`

## 9. 離線安裝檔清單

### 必備檔案

- `k3s`
- `install.sh`
- `k3s-airgap-images-amd64.tar.zst`

### 可選檔案

- `registries.yaml`
- 私有 registry 的憑證
- `k3s-selinux` RPM

## 9.1 K3s 離線安裝步驟

以下流程適合沒有外網，或不希望 VM 直接對外下載的情境。

### 步驟 1：在可上網的機器準備檔案

下載與目標 K3s 版本相同的檔案：

```bash
curl -Lo k3s https://github.com/k3s-io/k3s/releases/download/<VERSION>/k3s
curl -L -o k3s-airgap-images-amd64.tar.zst "https://github.com/k3s-io/k3s/releases/download/<VERSION>/k3s-airgap-images-amd64.tar.zst"
curl -Lo install.sh https://get.k3s.io
chmod +x install.sh
```

### 步驟 2：把檔案搬到 3 台 VM

把以下檔案複製到每一台 VM：

- `k3s`
- `install.sh`
- `k3s-airgap-images-amd64.tar.zst`

### 步驟 3：在每台 VM 放置映像檔

```bash
sudo mkdir -p /var/lib/rancher/k3s/agent/images/
sudo cp k3s-airgap-images-amd64.tar.zst /var/lib/rancher/k3s/agent/images/
```

### 步驟 4：安裝 k3s binary

```bash
sudo install -m 0755 k3s /usr/local/bin/k3s
```

### 步驟 5：安裝 VM1 server

```bash
INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_EXEC='server --node-name k3s-1' ./install.sh
```

### 步驟 6：取得加入 token

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

### 步驟 7：安裝 VM2、VM3 agent

```bash
INSTALL_K3S_SKIP_DOWNLOAD=true K3S_URL=https://192.168.56.11:6443 K3S_TOKEN=<YOUR_TOKEN> ./install.sh
```

### 步驟 8：確認節點加入

```bash
kubectl get nodes
```

### 步驟 9：如果是完全離線環境

- 確認映像檔已完整放入每一台 VM
- 確認版本一致
- 確認沒有讓安裝程序嘗試對外下載
- 如果有私有 registry，先完成 `registries.yaml` 設定

### 離線安裝提醒

- 如果 VM 沒有 default route，先補上
- 如果防火牆開著，要先放行必要埠
- 如果是 SELinux 環境，可能要先處理 `k3s-selinux`

## 10. 安裝流程

### 第一步：先裝 VM1

- 將 `VM1` 設為 `K3s server`
- 讓它先建立叢集

### 第二步：加入 VM2

- 讓 `VM2` 作為 `agent` 加入

### 第三步：加入 VM3

- `VM3` 也以 `agent` 加入
- 未來若要提高可用性，可把它改成 `server`

## 10.1 部署步驟

下面這一段是實際把 `AppSix` 放上叢集的流程，教學時可以直接照這個順序操作。

### 步驟 1：確認叢集狀態

- 用 `kubectl get nodes` 確認 3 台節點都在線
- 用 `kubectl get pods -A` 確認核心元件都正常
- 確認 `VM1` 已經是 `Ready`

### 步驟 2：建立 namespace

- 為 `AppSix` 建立專屬 namespace
- 例如：`appsix`
- 這樣之後的部署、權限、資源配額都比較好管理

### 步驟 3：準備映像檔

- 如果是離線環境，先把 `AppSix` image 放到私有 registry
- 如果是內網環境，確認 K3s 節點可以拉到 image
- 映像檔版本要固定，不要教學中途換版

### 步驟 4：建立 Deployment

- 設定 `replicas: 2`
- 設定容器 `image`
- 設定 `resources requests/limits`
- 加入 `readinessProbe`
- 加入 `livenessProbe`

### 步驟 5：加入分散規則

- 加入 `pod anti-affinity`
- 讓副本盡量不要排在同一台 VM
- 如果只剩一台可用節點，叢集仍然能先跑，但可用性會下降

### 步驟 6：建立 Service

- 內部通訊使用 `ClusterIP`
- 如果要給叢集外存取，通常搭配 `Ingress`

### 步驟 7：建立 Ingress

- 將外部流量導到 `AppSix`
- 可透過網域名稱或測試用主機名存取
- 若要簡化教學，可以先用 IP 測試，之後再換成 DNS 名稱

### 步驟 8：驗證部署

- 用 `kubectl get pods -n appsix` 檢查 Pod 是否正常
- 用 `kubectl describe pod` 檢查事件與錯誤
- 用 `kubectl logs` 看應用是否有啟動失敗
- 實際從瀏覽器或 `curl` 測試連線

### 步驟 9：做故障測試

- 停掉一台 worker 看 Pod 是否重建
- 關閉某個 Pod 看是否自動拉起
- 驗證 `readinessProbe` 是否真的會影響流量切換

### 步驟 10：記錄結果

- 記錄部署版本
- 記錄 node IP 與 hostname
- 記錄 image tag
- 記錄測試結果與故障情況

## 10.2 部署範本建議

教學中可準備以下四份 YAML：

- `namespace.yaml`
- `deployment.yaml`
- `service.yaml`
- `ingress.yaml`

這樣學生可以清楚看到 Kubernetes 物件之間的關係。

## 11. 應用部署原則

### AppSix 建議做法

- 用 `Deployment`
- `replicas` 設成 `2`
- 用 `Service` 提供服務發現
- 用 `Ingress` 對外暴露
- 加上 `readinessProbe`
- 加上 `livenessProbe`

### 分散副本

建議使用：

- `pod anti-affinity`

這樣兩個副本會盡量分散在不同 VM，避免都跑到同一台。

## 11.1 AppSix 範例 YAML

下面提供一組最基本的教學範例，可以拿來當教材起手式。

### namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: appsix
```

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: appsix
  namespace: appsix
spec:
  replicas: 2
  selector:
    matchLabels:
      app: appsix
  template:
    metadata:
      labels:
        app: appsix
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - appsix
              topologyKey: kubernetes.io/hostname
      containers:
        - name: appsix
          image: your-registry/appsix:1.0.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20
```

### service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: appsix
  namespace: appsix
spec:
  selector:
    app: appsix
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

### ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: appsix
  namespace: appsix
spec:
  rules:
    - host: appsix.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: appsix
                port:
                  number: 80
```

### 套用指令

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

### 驗證指令

```bash
kubectl get ns
kubectl get pods -n appsix -o wide
kubectl get svc -n appsix
kubectl get ingress -n appsix
```

### 教學說明重點

- `Namespace` 用來隔離環境
- `Deployment` 管理副本數與更新
- `Service` 負責叢集內流量導引
- `Ingress` 負責對外入口
- `anti-affinity` 幫助副本分散到不同節點
- `readinessProbe` 與 `livenessProbe` 用來提升穩定性

## 12. 2 台起步時的限制

### 可以做到

- 跑應用
- 驗證 Deployment
- 驗證 Service / Ingress
- 驗證 Pod 重建
- 驗證應用層冗餘

### 做不到

- 真正的 control plane HA
- 真正的 etcd quorum HA
- 節點完全故障時無感切換

## 12.1 注意事項

### 架構注意事項

- 2 台起步時不要把它說成完整 HA
- `VM1` 會是比較關鍵的節點，建議先保留較多資源
- 如果 `AppSix` 有狀態資料，資料層要另外規劃，不要只靠單一節點磁碟

### 安裝注意事項

- 主機名不可重複
- IP 要固定
- 時間同步要正常
- 防火牆規則要先確認
- 離線環境要先準備好所有檔案
- 安裝版本要固定，避免教學過程中版本不一致

### 部署注意事項

- `replicas` 不等於可用性保證，還要搭配節點分散
- `readinessProbe` 很重要，避免流量打到未就緒容器
- `resources limits` 要設定，避免單一服務吃光主機資源
- 如果使用 `Ingress`，要先確認 ingress controller 已安裝

### 教學注意事項

- 先教學生理解「叢集」與「應用」是兩個不同層次
- 先講清楚 2 台的限制，再進到擴展策略
- 如果是實驗環境，不要一開始就導入太多元件，例如複雜儲存層或多重網路插件

## 12.2 常見故障排除

### 問題 1：`kubectl get nodes` 顯示 `NotReady`

可能原因：

- 網路還沒通
- CNI 還沒完成
- 服務尚未完全啟動
- 主機名或 IP 設定有誤

排查方式：

```bash
kubectl describe node <node-name>
kubectl get pods -A
```

### 問題 2：Agent 加不進叢集

可能原因：

- `K3S_TOKEN` 錯誤
- `K3S_URL` 寫錯
- `6443/tcp` 沒通
- server 還沒完成初始化

排查方式：

```bash
sudo journalctl -u k3s -f
sudo cat /var/lib/rancher/k3s/server/node-token
```

### 問題 3：Pod 卡在 `Pending`

可能原因：

- 節點資源不足
- `pod anti-affinity` 太嚴格
- 沒有可用節點
- image 無法拉取

排查方式：

```bash
kubectl describe pod <pod-name> -n appsix
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### 問題 4：`ImagePullBackOff`

可能原因：

- image 名稱寫錯
- tag 不存在
- 私有 registry 沒設定好
- 離線環境沒有預先載入 image

排查方式：

```bash
kubectl describe pod <pod-name> -n appsix
```

### 問題 5：Ingress 打不開

可能原因：

- ingress controller 還沒安裝
- `host` 名稱沒有對應 DNS
- 入口 port 沒放行
- Service selector 寫錯

排查方式：

```bash
kubectl get ingress -n appsix
kubectl get svc -n appsix
kubectl get pods -n appsix -o wide
```

### 問題 6：節點名稱重複

可能原因：

- VM 複製後 hostname 沒改
- 自動化流程重複使用相同名稱

處理方式：

- 每台 VM 都要重新設定唯一 hostname
- 如果是自動化部署，要確保 node name 不重複

### 問題 7：安裝時想自動下載但失敗

可能原因：

- VM 沒有外網
- DNS 沒設好
- 防火牆或代理阻擋

處理方式：

- 改用離線安裝
- 先把 binary 與 images 全部準備好
- 不要在離線環境依賴即時下載

## 13. 後續擴展策略

### Phase 1

- 2 台 VM 先跑起來
- 先驗證 AppSix

### Phase 2

- 加第 3 台 VM
- 讓架構更接近 HA

### Phase 3

- 擴到 3 台以上
- 規劃更多 worker
- 補上監控、日誌、備份、registry

## 14. 教學重點整理

### 核心概念

- K3s 適合 VM 實驗與小型部署
- 2 台可以起步，但不是完整 HA
- 3 台以上才比較接近正式 HA
- 離線安裝是可行的
- 未來擴展要從一開始就保留 IP、命名與角色規劃

### 老師可強調的觀念

- 不是所有「雙機」都等於 HA
- 應用層冗餘和 control plane HA 是兩回事
- 規格要先規劃，後面才不會重做

## 15. 參考文件

- [K3s Installation](https://docs.k3s.io/installation)
- [K3s Requirements](https://docs.k3s.io/installation/requirements)
- [K3s Networking](https://docs.k3s.io/networking)
- [K3s Air-Gap Install](https://docs.k3s.io/installation/airgap)
- [Kubernetes Production environment](https://kubernetes.io/docs/setup/production-environment/)
