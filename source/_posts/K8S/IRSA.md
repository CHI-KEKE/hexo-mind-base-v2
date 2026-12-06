---
title: IRSA
date: 2026-11-11 08:29:00
categories: kubernetes
top_img: https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Devops/k8s/k8s2.png
cover : https://raw.githubusercontent.com/CHI-KEKE/pics/refs/heads/main/Devops/k8s/k8s2.png
tags:
    -
toc:
toc_number:
comments :
---

{% tabs IRSA %}

<!-- tab IRSA-->
<style>
.kubernetes-helm{--kh-blue:#326de6;--kh-link:#2455b5;--kh-bg:#fff;--kh-ink:#333;--kh-soft:#eef4ff;--kh-line:#d5deed;--kh-code:#182235;--kh-code-ink:#f3f6fc;--kh-red:#b74745;--kh-red-soft:#fff1ef;--kh-amber:#9a671d;--kh-amber-soft:#fff6e7;--kh-green:#287558;--kh-green-soft:#edf8f0;background:var(--kh-bg);color:var(--kh-ink);padding:24px;font-family:'Segoe UI','PingFang TC','Microsoft JhengHei',sans-serif;line-height:1.8;overflow-wrap:anywhere}
.kubernetes-helm *{box-sizing:border-box}
#article-container .kubernetes-helm h2,#article-container .kubernetes-helm h3,.kubernetes-helm h2,.kubernetes-helm h3{color:var(--kh-ink);line-height:1.38;margin:0 0 15px;font-weight:800}
.kubernetes-helm h2{font-size:clamp(1.55rem,3.5vw,2.3rem)}
.kubernetes-helm h3{font-size:1.16rem}
.kubernetes-helm p{max-width:48em;margin:10px 0 18px}
.kubernetes-helm a{color:var(--kh-link);text-decoration:underline;text-underline-offset:3px}
.kubernetes-helm code{font-family:Consolas,monospace;background:var(--kh-soft);color:var(--kh-ink);padding:2px 5px;border-radius:3px;overflow-wrap:anywhere}
.kubernetes-helm .kh-hero{padding:8px 0 24px;margin-bottom:30px;border-bottom:3px solid var(--kh-blue)}
.kubernetes-helm .kh-emblem{display:block;width:55px;height:55px;margin-bottom:17px;background:var(--kh-blue);clip-path:polygon(50% 0,89% 19%,99% 61%,72% 96%,28% 96%,1% 61%,11% 19%)}
.kubernetes-helm .kh-eyebrow{display:block;color:var(--kh-blue);font-size:.79rem;font-weight:800;letter-spacing:.08em;margin-bottom:8px}
.kubernetes-helm .kh-section{padding-left:13px;border-left:5px solid var(--kh-blue);margin:30px 0 18px}
.kubernetes-helm .kh-note{padding:15px 18px;margin:22px 0;background:var(--kh-soft);border-left:4px solid var(--kh-blue);border-radius:4px;max-width:52em}
.kubernetes-helm .kh-note p{margin:0}
.kubernetes-helm .kh-note.amber{background:var(--kh-amber-soft);border-color:var(--kh-amber)}
.kubernetes-helm .kh-note.green{background:var(--kh-green-soft);border-color:var(--kh-green)}
.kubernetes-helm .kh-source{font-size:.86rem;opacity:.84;margin-top:22px;border-top:1px solid var(--kh-line);padding-top:12px}
.kubernetes-helm .kh-credential-flow{max-width:54em;margin:22px 0 30px;border-left:3px solid var(--kh-line)}
.kubernetes-helm .kh-credential-step{display:grid;grid-template-columns:8.5em 1fr;gap:18px;padding:0 0 24px 22px;position:relative}
.kubernetes-helm .kh-credential-step:last-child{padding-bottom:0}
.kubernetes-helm .kh-credential-step:before{content:'';position:absolute;left:-8px;top:4px;width:13px;height:13px;border-radius:50%;background:var(--kh-blue);border:3px solid var(--kh-bg)}
.kubernetes-helm .kh-domain{font-size:.78rem;font-weight:800;color:var(--kh-blue);letter-spacing:.05em;text-transform:uppercase}
.kubernetes-helm .kh-credential-body b{display:block;margin-bottom:3px}
.kubernetes-helm .kh-credential-body p{margin:0;font-size:.94rem}
.kubernetes-helm .kh-boundaries{display:grid;grid-template-columns:1fr 1fr;gap:22px;max-width:54em;margin:20px 0 28px}
.kubernetes-helm .kh-boundary{border-top:4px solid var(--kh-blue);padding-top:14px;min-width:0}
.kubernetes-helm .kh-boundary.aws{border-color:var(--kh-ink)}
.kubernetes-helm .kh-boundary ul{margin:10px 0 0;padding-left:20px}
.kubernetes-helm .kh-boundary li{margin:8px 0}
.kubernetes-helm .kh-options{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;max-width:54em;margin:20px 0 28px}
.kubernetes-helm .kh-option{padding:14px 15px;border:1px solid var(--kh-line);border-top:4px solid var(--kh-blue);min-width:0}
.kubernetes-helm .kh-option b{display:block;margin-bottom:5px}
.kubernetes-helm .kh-option p{margin:0;font-size:.92rem}
.kubernetes-helm .kh-setup{max-width:54em;margin:22px 0 30px;counter-reset:khsetup}
.kubernetes-helm .kh-setup-row{counter-increment:khsetup;position:relative;padding:0 0 28px 54px;border-left:2px solid var(--kh-line);margin-left:16px}
.kubernetes-helm .kh-setup-row:last-child{border-left:0;padding-bottom:4px}
.kubernetes-helm .kh-setup-row:before{content:counter(khsetup);position:absolute;left:-17px;top:0;width:32px;height:32px;border-radius:50%;background:var(--kh-blue);color:#fff;text-align:center;line-height:32px;font-weight:800}
.kubernetes-helm .kh-setup-row b{display:block;margin-bottom:5px}
.kubernetes-helm .kh-setup-row p{margin:0}
.kubernetes-helm .kh-code{margin:18px 0 28px;background:var(--kh-code);color:var(--kh-code-ink);border-radius:4px;overflow:hidden;max-width:54em}
.kubernetes-helm .kh-code-label{padding:8px 15px;border-bottom:1px solid #43516a;font-size:.82rem;letter-spacing:.04em}
#article-container .kubernetes-helm pre.kh-pre,.kubernetes-helm pre.kh-pre{margin:0!important;padding:16px!important;background:var(--kh-code)!important;color:var(--kh-code-ink)!important;border:0!important;border-radius:0!important;box-shadow:none!important;text-shadow:none!important;white-space:pre!important;overflow-x:auto!important;font:13px/1.7 Consolas,monospace!important}
.kubernetes-helm .kh-role-compare{display:grid;grid-template-columns:1fr 1fr;gap:22px;max-width:54em;margin:22px 0 28px}
.kubernetes-helm .kh-role{border:1px solid var(--kh-line);padding:18px;min-width:0}
.kubernetes-helm .kh-role.node{border-top:4px solid var(--kh-ink)}
.kubernetes-helm .kh-role.irsa{border-top:4px solid var(--kh-blue)}
.kubernetes-helm .kh-role-label{display:block;font-size:.77rem;font-weight:800;letter-spacing:.05em;color:var(--kh-blue);margin-bottom:8px}
.kubernetes-helm .kh-role p{margin:7px 0}
.kubernetes-helm .kh-tree{max-width:54em;margin:22px 0 30px}
.kubernetes-helm .kh-tree-root{max-width:29em;margin:0 auto 26px;padding:16px 18px;border:2px solid var(--kh-blue);text-align:center;font-weight:800;position:relative}
.kubernetes-helm .kh-tree-root:after{content:'';position:absolute;left:50%;bottom:-28px;width:2px;height:26px;background:var(--kh-line)}
.kubernetes-helm .kh-tree-branches{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;position:relative;padding-top:24px}
.kubernetes-helm .kh-tree-branches:before{content:'';position:absolute;left:16.66%;right:16.66%;top:0;height:2px;background:var(--kh-line)}
.kubernetes-helm .kh-tree-leaf{padding:15px;border-top:4px solid var(--kh-blue);text-align:center;position:relative}
.kubernetes-helm .kh-tree-leaf:before{content:'';position:absolute;left:50%;top:-28px;width:2px;height:24px;background:var(--kh-line)}
.kubernetes-helm .kh-tree-leaf b{display:block}
.kubernetes-helm .kh-tree-leaf span{font-size:.9rem}
.kubernetes-helm .kh-mappings{max-width:54em;margin:22px 0 30px}
.kubernetes-helm .kh-map-row{display:grid;grid-template-columns:1fr 2.3em 1fr 2.3em 1fr;align-items:center;gap:8px;padding:16px 0;border-bottom:1px solid var(--kh-line)}
.kubernetes-helm .kh-map-node{padding:11px 12px;background:var(--kh-soft);border-left:4px solid var(--kh-blue);font-weight:750;min-width:0;overflow-wrap:anywhere}
.kubernetes-helm .kh-map-arrow{text-align:center;color:var(--kh-blue);font-weight:900}
.kubernetes-helm .kh-principle{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;max-width:54em;margin:20px 0 28px}
.kubernetes-helm .kh-principle-item{padding:15px 0;border-top:4px solid var(--kh-blue)}
.kubernetes-helm .kh-principle-item b{display:block;margin-bottom:5px}
.kubernetes-helm .kh-principle-item p{margin:0;font-size:.92rem}
[data-theme='dark'] .kubernetes-helm{--kh-blue:#7fa9ff;--kh-link:#a4c2ff;--kh-bg:#17202e;--kh-ink:#eef2f8;--kh-soft:#23334e;--kh-line:#52647f;--kh-red:#ff9993;--kh-red-soft:#382627;--kh-amber:#f0c079;--kh-amber-soft:#3b3021;--kh-green:#8fdbaf;--kh-green-soft:#1d352c}
@media(max-width:700px){.kubernetes-helm{padding:14px}.kubernetes-helm .kh-boundaries,.kubernetes-helm .kh-options,.kubernetes-helm .kh-role-compare,.kubernetes-helm .kh-principle{grid-template-columns:1fr}.kubernetes-helm .kh-credential-step{grid-template-columns:1fr;gap:3px;padding-left:18px}.kubernetes-helm .kh-tree-branches{grid-template-columns:1fr;padding-top:0}.kubernetes-helm .kh-tree-branches:before,.kubernetes-helm .kh-tree-leaf:before,.kubernetes-helm .kh-tree-root:after{display:none}.kubernetes-helm .kh-tree-root{margin-bottom:12px}.kubernetes-helm .kh-map-row{grid-template-columns:1fr}.kubernetes-helm .kh-map-arrow{transform:rotate(90deg)}.kubernetes-helm .kh-setup-row{padding-left:38px}}
</style>
<div class="kubernetes-helm">
<div class="kh-hero"><span class="kh-emblem" aria-hidden="true"></span><span class="kh-eyebrow">Kubernetes / AWS Identity</span><h2>Pod 不需要保存長期金鑰，也能呼叫 AWS</h2><p>IRSA 把 Kubernetes 的 ServiceAccount 身分接到 AWS IAM。應用程式取得的是短期憑證，不必共用整台 Node 的 IAM Role。</p></div>
<h3 class="kh-section">IRSA 是什麼</h3>
<p>IRSA 全名是 IAM Roles for Service Accounts。它是 Amazon EKS 的整合功能，讓 Pod 透過指定的 Kubernetes ServiceAccount 取得特定 IAM Role 的權限，進而存取 S3、SQS、DynamoDB 等 AWS 服務。</p>
<div class="kh-credential-flow" aria-label="IRSA 從 Pod 身分到 AWS 臨時憑證的流程">
<div class="kh-credential-step"><span class="kh-domain">Kubernetes</span><div class="kh-credential-body"><b>Pod 使用 ServiceAccount</b><p>Pod 規格透過 <code>serviceAccountName</code> 指定工作負載身分。</p></div></div>
<div class="kh-credential-step"><span class="kh-domain">Kubernetes</span><div class="kh-credential-body"><b>ProjectedServiceAccountToken</b><p>EKS 將具備指定 audience 的 OIDC JSON Web Token 投射到 Pod。</p></div></div>
<div class="kh-credential-step"><span class="kh-domain">AWS SDK</span><div class="kh-credential-body"><b>讀取 Role ARN 與 Token</b><p>相容的 AWS SDK 讀取 <code>AWS_ROLE_ARN</code> 與 <code>AWS_WEB_IDENTITY_TOKEN_FILE</code>。</p></div></div>
<div class="kh-credential-step"><span class="kh-domain">AWS STS</span><div class="kh-credential-body"><b>AssumeRoleWithWebIdentity</b><p>STS 驗證 Token 簽章、audience，以及 ServiceAccount 對應的 subject。</p></div></div>
<div class="kh-credential-step"><span class="kh-domain">AWS IAM</span><div class="kh-credential-body"><b>發出 IAM Role 臨時憑證</b><p>Trust Policy 通過後，STS 回傳具有效期的 AWS 存取憑證。</p></div></div>
<div class="kh-credential-step"><span class="kh-domain">AWS Service</span><div class="kh-credential-body"><b>依 Role 權限呼叫資源</b><p>應用程式使用臨時憑證存取被允許的 S3 Bucket、SQS Queue 或 DynamoDB Table。</p></div></div>
</div>
<div class="kh-note"><p>IRSA 串接的是兩套身分系統。ServiceAccount 與 OIDC Token 屬於 Kubernetes；IAM Role、Trust Policy 與 STS 屬於 AWS。</p></div>
<div class="kh-boundaries" aria-label="Kubernetes 與 AWS 在 IRSA 中的責任分界">
<div class="kh-boundary"><h3>Kubernetes 端</h3><ul><li>ServiceAccount 表示 Pod 的工作負載身分。</li><li>Projected Token 帶有 namespace、ServiceAccount 與 audience。</li><li>Pod 透過 <code>serviceAccountName</code> 選擇身分。</li></ul></div>
<div class="kh-boundary aws"><h3>AWS 端</h3><ul><li>OIDC Provider 讓 IAM 信任 EKS 叢集的簽發者。</li><li>Trust Policy 限制哪些 ServiceAccount 可以 Assume Role。</li><li>IAM Policy 決定臨時憑證可以操作哪些資源。</li></ul></div>
</div>
<h3 class="kh-section">它不是 Kubernetes 的通用功能名稱</h3>
<p>原生 Kubernetes 沒有名為 IRSA 的功能。其他雲端提供相似的工作負載身分整合，例如 Azure Workload Identity 與 GKE Workload Identity。Amazon EKS 也提供較新的 EKS Pod Identity。</p>
<div class="kh-options" aria-label="不同雲端的工作負載身分方案">
<div class="kh-option"><b>Amazon EKS</b><p>IRSA 或 EKS Pod Identity</p></div>
<div class="kh-option"><b>Microsoft Azure</b><p>Azure Workload Identity</p></div>
<div class="kh-option"><b>Google Cloud</b><p>GKE Workload Identity</p></div>
</div>
<div class="kh-note green"><p>AWS 目前通常建議新的受支援 EKS 工作負載優先評估 EKS Pod Identity。已經穩定使用 OIDC 與 IRSA 的系統仍可繼續採用 IRSA；Fargate、Windows Node 或 SDK 支援條件也會影響選擇。</p></div>
<p class="kh-source">資料來源：<a href="https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html">AWS：IAM roles for service accounts</a>；<a href="https://docs.aws.amazon.com/eks/latest/best-practices/identity-and-access-management.html">AWS EKS Best Practices：Identity and Access Management</a></p>
</div>
<!-- endtab -->

<!-- tab 典型流程-->
<div class="kubernetes-helm">
<div class="kh-hero"><span class="kh-eyebrow">01 / 設定順序</span><h2>從 IAM Policy 到 Pod，四步完成授權</h2><p>權限先在 AWS 定義，再把 EKS 的工作負載身分加入信任條件。最後由 ServiceAccount 與 Pod 規格接起兩端。</p></div>
<div class="kh-setup" aria-label="IRSA 的四個設定步驟">
<div class="kh-setup-row"><b>建立 IAM Policy 與 IAM Role</b><p>Policy 只開放應用程式需要的動作與資源，例如只讀取指定 S3 Bucket。Role 承接這組權限。</p></div>
<div class="kh-setup-row"><b>讓 Role 信任 EKS OIDC Provider</b><p>Trust Policy 驗證 audience 為 <code>sts.amazonaws.com</code>，並以 subject 限制指定 namespace 與 ServiceAccount。</p></div>
<div class="kh-setup-row"><b>在 ServiceAccount 標註 Role ARN</b><p>Annotation 指向允許該工作負載 Assume 的 IAM Role。</p></div>
<div class="kh-setup-row"><b>讓 Pod 使用該 ServiceAccount</b><p>Pod 無論被排程到哪個 Node，都以同一個工作負載身分交換臨時憑證。</p></div>
</div>
<div class="kh-code"><div class="kh-code-label">ServiceAccount 指向 IAM Role</div><pre class="kh-pre">apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-service
  namespace: production
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/order-service-role</pre></div>
<div class="kh-code"><div class="kh-code-label">Pod 使用指定的 ServiceAccount</div><pre class="kh-pre">spec:
  serviceAccountName: order-service</pre></div>
<h3 class="kh-section">Node IAM Role 與 IRSA IAM Role 的邊界</h3>
<div class="kh-role-compare" aria-label="Node IAM Role 與 IRSA IAM Role 比較">
<div class="kh-role node"><span class="kh-role-label">NODE LEVEL</span><h3>Node IAM Role</h3><p><strong>綁定位置：</strong>EC2 Node 或 Instance Profile。</p><p><strong>主要用途：</strong>供 kubelet、拉取映像與 Node 層級元件執行 AWS 操作。</p><p><strong>授權範圍：</strong>屬於 Node 身分，不應直接當成每個應用程式的共用權限。</p></div>
<div class="kh-role irsa"><span class="kh-role-label">WORKLOAD LEVEL</span><h3>IRSA IAM Role</h3><p><strong>綁定位置：</strong>Kubernetes ServiceAccount。</p><p><strong>主要用途：</strong>供使用該 ServiceAccount 的 Pod 存取 AWS 資源。</p><p><strong>授權範圍：</strong>可依應用服務切分，縮小到必要動作與資源。</p></div>
</div>
<div class="kh-note green"><p>IRSA 的主要價值是把應用程式權限從整台 Node 拆出來。每個服務可以使用自己的 ServiceAccount 與 IAM Role，較容易落實最小權限原則，也不需要在容器映像或環境變數保存長期 Access Key。</p></div>
<p class="kh-source">設定參考：<a href="https://docs.aws.amazon.com/eks/latest/userguide/associate-service-account-role.html">AWS：Assign IAM roles to Kubernetes service accounts</a>；<a href="https://docs.aws.amazon.com/eks/latest/userguide/enable-iam-roles-for-service-accounts.html">AWS：Create an IAM OIDC provider</a></p>
</div>
<!-- endtab -->

<!-- tab IRSA、Pod-->
<div class="kubernetes-helm">
<div class="kh-hero"><span class="kh-eyebrow">02 / 權限維度</span><h2>一個 ServiceAccount，可以被多個 Pod 共用</h2><p>IRSA 的權限綁在 ServiceAccount，不是每個 Pod 自動取得一套獨立 IAM Role。共用同一個 ServiceAccount 的 Pod，也會共用同一組 Role 權限。</p></div>
<div class="kh-tree" aria-label="IAM Role 經由 ServiceAccount 提供給多個 Pod">
<div class="kh-tree-root">IAM Role<br><code>order-service-role</code><br>ServiceAccount：<code>order-service</code></div>
<div class="kh-tree-branches">
<div class="kh-tree-leaf"><b>Pod A</b><span>order-service</span></div>
<div class="kh-tree-leaf"><b>Pod B</b><span>order-service</span></div>
<div class="kh-tree-leaf"><b>Pod C</b><span>order-service</span></div>
</div>
</div>
<div class="kh-note"><p>較精確的說法是：AWS 權限可以獨立於 Node IAM Role，並綁定至特定 Kubernetes ServiceAccount。只有使用該 ServiceAccount 的 Pod 會透過 IRSA 取得這組 Role 憑證。</p></div>
<h3 class="kh-section">以服務為單位切分權限</h3>
<p>服務維度通常成立，因為每個應用服務可以建立專屬 ServiceAccount，再連到各自的 IAM Role。</p>
<div class="kh-mappings" aria-label="兩個應用服務分別綁定 ServiceAccount 與 IAM Role">
<div class="kh-map-row"><div class="kh-map-node">order-service</div><div class="kh-map-arrow">→</div><div class="kh-map-node">order-service-sa</div><div class="kh-map-arrow">→</div><div class="kh-map-node">Order IAM Role</div></div>
<div class="kh-map-row"><div class="kh-map-node">payment-service</div><div class="kh-map-arrow">→</div><div class="kh-map-node">payment-service-sa</div><div class="kh-map-arrow">→</div><div class="kh-map-node">Payment IAM Role</div></div>
</div>
<div class="kh-principle" aria-label="ServiceAccount 維度的三個重點">
<div class="kh-principle-item"><b>同服務副本共用</b><p>同一 Deployment 的多個 Pod 副本可使用同一個 ServiceAccount 與 Role。</p></div>
<div class="kh-principle-item"><b>不同服務分開</b><p>訂單與付款服務使用不同 Role，避免權限互相擴散。</p></div>
<div class="kh-principle-item"><b>權限跟著身分</b><p>Pod 重新排程到其他 Node，仍依 ServiceAccount 取得同一組 IRSA 權限。</p></div>
</div>
<div class="kh-note amber"><p>IRSA 不會把容器變成完整的安全邊界。若 EC2 Instance Metadata Service 沒有限制，Pod 仍可能接觸 Node IAM Role。需要搭配 IMDS 存取限制、網路與 Pod 安全控制，才能維持憑證隔離。</p></div>
<p class="kh-source">安全邊界參考：<a href="https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html">AWS：IAM roles for service accounts</a></p>
</div>
<!-- endtab -->

{% endtabs %}
