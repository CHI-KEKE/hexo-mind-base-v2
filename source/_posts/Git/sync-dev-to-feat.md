---
title: sync-dev-to-feat
date: 2026-10-29 08:23:00
categories: Git
description:
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/git.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/style/git.png
tags:
toc:
toc_number:
comments :
---

{% tabs sync-dev-to-feat %}

<!-- tab 背景-->

<style>
:root{--gg-orange:#f05133;--gg-coral:#f25d3b;--gg-light:#f46640;--gg-paper:#fff8f4;--gg-white:#fff;--gg-ink:#2d2928;--gg-muted:#746761;--gg-line:#e8d8d1;--gg-code:#2d2928;--gg-code-ink:#fff8f4;--gg-blue:#366a91;--gg-green:#2d7a57;--gg-red:#b33a32;}
.gg-hero,.gg-grid,.gg-card,.gg-note,.gg-flow,.gg-graph-card,.gg-table-scroll,.gg-code,.gg-decision,.gg-before-after,.gg-steps,.gg-tree{box-sizing:border-box;font-family:'Segoe UI','PingFang TC','Microsoft JhengHei',sans-serif;}
.gg-hero *,.gg-grid *,.gg-card *,.gg-note *,.gg-flow *,.gg-graph-card *,.gg-table-scroll *,.gg-code *,.gg-decision *,.gg-before-after *,.gg-steps *,.gg-tree *{box-sizing:border-box;}
.gg-hero{position:relative;overflow:hidden;padding:42px 38px;margin:0 0 28px;background:var(--gg-orange);color:#fff;border-radius:12px;isolation:isolate;}
.gg-hero::before,.gg-hero::after{content:'';position:absolute;border-radius:50%;background:rgba(255,255,255,.08);z-index:-1;}
.gg-hero::before{width:360px;height:360px;left:-170px;bottom:-240px;}
.gg-hero::after{width:310px;height:310px;right:-150px;top:-200px;}
.gg-hero h2{margin:0 0 12px!important;color:#fff!important;font-size:clamp(1.8rem,5vw,3.2rem);font-weight:850;letter-spacing:-.03em;line-height:1.15;}
.gg-hero p{max-width:47em;margin:0;color:#fff;font-size:1.02rem;line-height:1.8;}
.gg-hero code{background:rgba(255,255,255,.14)!important;color:#fff!important;border:1px solid rgba(255,255,255,.22);}
.gg-graph-mark{position:absolute;right:30px;bottom:24px;width:150px;height:84px;opacity:.72;}
.gg-graph-mark line{stroke:#fff;stroke-width:2;}
.gg-graph-mark circle{fill:#fff;}
.gg-section{margin:32px 0 14px;padding-left:14px;border-left:5px solid var(--gg-orange);color:var(--gg-ink);font-weight:800;line-height:1.4;}
.gg-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px;margin:22px 0;}
.gg-grid.two{grid-template-columns:repeat(2,minmax(0,1fr));}
.gg-card{min-width:0;padding:19px;background:var(--gg-white);border:1px solid var(--gg-line);border-top:5px solid var(--gg-orange);border-radius:8px;color:var(--gg-ink);box-shadow:0 8px 22px rgba(79,45,34,.07);}
.gg-card.blue{border-top-color:var(--gg-blue);}
.gg-card.green{border-top-color:var(--gg-green);}
.gg-card.red{border-top-color:var(--gg-red);}
.gg-card h4{margin:0 0 8px!important;color:var(--gg-ink)!important;}
.gg-card p{margin:0;color:var(--gg-muted);line-height:1.72;}
.gg-card ul{margin:8px 0 0;padding-left:20px;color:var(--gg-muted);}
.gg-card li{margin:5px 0;line-height:1.6;}
.gg-note{margin:22px 0;padding:17px 20px;background:var(--gg-paper);border-left:5px solid var(--gg-orange);border-radius:4px;color:var(--gg-ink);line-height:1.75;}
.gg-note.info{border-left-color:var(--gg-blue);}
.gg-note.ok{border-left-color:var(--gg-green);}
.gg-note.warn{border-left-color:var(--gg-red);}
.gg-note strong{display:block;margin-bottom:4px;}
.gg-note p{margin:0;}
.gg-note ul{margin:7px 0 0;padding-left:20px;}
.gg-flow{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));align-items:stretch;gap:10px;margin:22px 0;}
.gg-flow.three{grid-template-columns:minmax(0,1fr) 52px minmax(0,1fr) 52px minmax(0,1fr);}
.gg-flow-step{padding:18px;background:var(--gg-white);border:1px solid var(--gg-line);border-radius:8px;color:var(--gg-ink);text-align:center;}
.gg-flow-step strong{display:block;margin-bottom:6px;}
.gg-flow-step p{margin:0;color:var(--gg-muted);line-height:1.65;}
.gg-flow-arrow{display:flex;align-items:center;justify-content:center;color:var(--gg-orange);font-size:1.65rem;font-weight:800;}
.gg-graph-card{margin:22px 0;padding:18px;background:var(--gg-white);border:1px solid var(--gg-line);border-radius:10px;color:var(--gg-ink);overflow-x:auto;}
.gg-graph-card h4{margin:0 0 12px!important;color:var(--gg-ink)!important;}
.gg-graph-card p{margin:10px 0 0;color:var(--gg-muted);line-height:1.7;}
.gg-svg{display:block;min-width:640px;width:100%;height:auto;color:var(--gg-ink);}
.gg-svg line,.gg-svg path{fill:none;stroke:var(--gg-orange);stroke-width:4;stroke-linecap:round;stroke-linejoin:round;}
.gg-svg .secondary{stroke:var(--gg-blue);}
.gg-svg .soft{stroke:var(--gg-line);stroke-width:2;}
.gg-svg circle{fill:var(--gg-orange);}
.gg-svg circle.secondary{fill:var(--gg-blue);stroke:none;}
.gg-svg circle.hollow{fill:var(--gg-white);stroke:var(--gg-orange);stroke-width:4;}
.gg-svg text{fill:currentColor;font:700 15px 'Segoe UI','Microsoft JhengHei',sans-serif;}
.gg-svg text.small{font-size:13px;font-weight:600;fill:var(--gg-muted);}
.gg-svg text.label{font-size:14px;fill:#fff;}
.gg-table-scroll{max-width:100%;margin:22px 0;overflow-x:auto;}
#article-container table.gg-table,.gg-table{width:auto;max-width:100%;margin:0;border-collapse:collapse;background:var(--gg-white);color:var(--gg-ink);}
.gg-table th,.gg-table td{padding:12px 15px;border:1px solid var(--gg-line);text-align:left;vertical-align:top;background:var(--gg-white);line-height:1.65;}
.gg-table th{background:var(--gg-paper);font-weight:750;}
.gg-code{margin:22px 0;background:var(--gg-code);color:var(--gg-code-ink);border-radius:8px;overflow:hidden;}
.gg-code-label{padding:9px 16px;background:var(--gg-orange);color:#fff;font-size:.86rem;font-weight:750;}
#article-container pre.gg-pre,.gg-code pre.gg-pre{margin:0!important;padding:18px!important;background:var(--gg-code)!important;color:var(--gg-code-ink)!important;border:0!important;border-radius:0!important;box-shadow:none!important;text-shadow:none!important;white-space:pre!important;overflow-x:auto!important;font:14px/1.75 Consolas,monospace!important;}
.gg-decision{margin:22px 0;padding:24px;background:var(--gg-paper);border:1px solid var(--gg-line);border-radius:10px;color:var(--gg-ink);}
.gg-question{max-width:420px;margin:0 auto;padding:14px 18px;background:var(--gg-orange);color:#fff;border-radius:8px;text-align:center;font-weight:800;}
.gg-branches{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:24px;margin-top:24px;}
.gg-branch{padding:18px;background:var(--gg-white);border:1px solid var(--gg-line);border-radius:8px;text-align:center;}
.gg-branch strong{display:block;margin-bottom:7px;color:var(--gg-orange);}
.gg-branch p{margin:0;color:var(--gg-muted);line-height:1.7;}
.gg-before-after{display:grid;grid-template-columns:minmax(0,1fr) 90px minmax(0,1fr);align-items:center;gap:16px;margin:24px 0;}
.gg-snapshot{padding:20px;background:var(--gg-white);border:1px solid var(--gg-line);border-radius:8px;color:var(--gg-ink);}
.gg-snapshot h4{margin:0 0 10px!important;color:var(--gg-ink)!important;}
.gg-snapshot p,.gg-snapshot ul{margin:0;color:var(--gg-muted);line-height:1.7;}
.gg-snapshot ul{padding-left:20px;}
.gg-command{text-align:center;color:var(--gg-orange);font:700 .9rem/1.5 Consolas,monospace;overflow-wrap:anywhere;}
.gg-steps{position:relative;margin:24px 0;padding-left:30px;}
.gg-steps::before{content:'';position:absolute;left:10px;top:12px;bottom:12px;border-left:2px solid var(--gg-orange);}
.gg-step{position:relative;margin:0 0 18px;padding:17px 18px;background:var(--gg-white);border:1px solid var(--gg-line);border-radius:8px;color:var(--gg-ink);}
.gg-step::before{content:'';position:absolute;left:-26px;top:20px;width:12px;height:12px;background:var(--gg-orange);border:3px solid var(--gg-paper);border-radius:50%;}
.gg-step strong{display:block;margin-bottom:5px;}
.gg-step p{margin:0;color:var(--gg-muted);line-height:1.7;}
.gg-tree{margin:22px 0;padding:20px;background:var(--gg-code);color:var(--gg-code-ink);border-radius:8px;font:14px/1.75 Consolas,monospace;overflow-x:auto;white-space:pre;}
#article-container .highlight,#article-container .highlight .code{background:var(--gg-code)!important;color:var(--gg-code-ink)!important;}
#article-container .highlight table{width:100%!important;background:transparent!important;}
#article-container .highlight pre{background:transparent!important;color:var(--gg-code-ink)!important;}
#article-container .highlight .gutter{background:#3b3533!important;color:#d8c8c1!important;}
[data-theme='dark']{--gg-paper:#211d1b;--gg-white:#2b2624;--gg-ink:#fff7f2;--gg-muted:#d4c3bb;--gg-line:#594740;--gg-orange:#ff6b4a;--gg-coral:#d94b30;--gg-light:#ed6040;--gg-code:#171412;--gg-code-ink:#fff8f4;--gg-blue:#72a8cf;--gg-green:#67b98e;--gg-red:#ef786e;}
@media(max-width:720px){.gg-hero{padding:30px 22px 86px;}.gg-graph-mark{left:22px;right:auto;bottom:12px;width:120px;}.gg-grid,.gg-grid.two,.gg-branches{grid-template-columns:1fr;}.gg-flow{grid-template-columns:1fr;}.gg-flow.three{grid-template-columns:1fr;}.gg-flow-arrow{transform:rotate(90deg);}.gg-before-after{grid-template-columns:1fr;}.gg-svg{min-width:620px;}.gg-table th,.gg-table td{min-width:9em;}}
</style>

<div class="gg-hero">
<h2>把 Develop 的最新進度同步到 Feature</h2>
<p>登入功能尚未完成時，遠端 <code>develop</code> 可能已經加入其他人的修改。這篇文章從 <code>HEAD</code>、Branch 與 Commit 的關係開始，逐步說明如何在不遺失目前工作的前提下，把最新開發基礎整合進 <code>feature/login</code>。</p>
<svg class="gg-graph-mark" viewBox="0 0 150 84" role="img" aria-label="Git 分支節點裝飾"><line x1="12" y1="70" x2="62" y2="42"></line><line x1="62" y1="42" x2="108" y2="12"></line><line x1="62" y1="42" x2="126" y2="70"></line><circle cx="12" cy="70" r="5"></circle><circle cx="62" cy="42" r="6"></circle><circle cx="108" cy="12" r="5"></circle><circle cx="126" cy="70" r="5"></circle></svg>
</div>

<h2 class="gg-section">情境中的三個 Branch</h2>

<div class="gg-grid">
<div class="gg-card"><h4><code>master</code></h4><p>正式環境使用的分支，保存準備發布或已發布的版本。</p></div>
<div class="gg-card blue"><h4><code>develop</code></h4><p>團隊日常開發與整合功能的分支，其他同事會持續把新程式碼合併進來。</p></div>
<div class="gg-card green"><h4><code>feature/login</code></h4><p>從 <code>develop</code> 建立，用來開發登入功能。部分功能已完成並建立 Commit，但整體工作尚未結束。</p></div>
</div>

<div class="gg-graph-card">
<h4>兩天後，兩條開發歷史已經分開前進</h4>
<svg class="gg-svg" viewBox="0 0 760 250" role="img" aria-label="develop 與 feature login 從共同 Commit 分岔"><line x1="70" y1="125" x2="210" y2="125"></line><line x1="210" y1="125" x2="350" y2="65"></line><line x1="350" y1="65" x2="500" y2="65"></line><line class="secondary" x1="210" y1="125" x2="350" y2="185"></line><line class="secondary" x1="350" y1="185" x2="500" y2="185"></line><circle cx="70" cy="125" r="18"></circle><circle cx="210" cy="125" r="18"></circle><circle cx="350" cy="65" r="18"></circle><circle cx="500" cy="65" r="18"></circle><circle class="secondary" cx="350" cy="185" r="18"></circle><circle class="secondary" cx="500" cy="185" r="18"></circle><text class="label" x="65" y="130">A</text><text class="label" x="205" y="130">B</text><text class="label" x="345" y="70">C</text><text class="label" x="495" y="70">D</text><text class="label" x="342" y="190">F1</text><text class="label" x="492" y="190">F2</text><text x="555" y="70">origin/develop</text><text x="555" y="190">feature/login</text><text class="small" x="270" y="27">同事加入的新 Commit</text><text class="small" x="270" y="232">尚未完成的登入功能</text></svg>
<p>建立 <code>feature/login</code> 時，兩個 Branch 都停在 Commit B。之後遠端 <code>develop</code> 前進到 D，Feature 也累積了 F1 與 F2。</p>
</div>

<h2 class="gg-section">中央問題</h2>

<div class="gg-decision">
<div class="gg-question">停在 <code>feature/login</code> 時，可以直接整合遠端 <code>develop</code> 嗎？</div>
<div class="gg-branches">
<div class="gg-branch"><strong>可以直接整合</strong><p><code>git pull --no-rebase origin develop</code> 會先取得遠端更新，再把 <code>origin/develop</code> 合併進目前所在的 <code>feature/login</code>。</p></div>
<div class="gg-branch"><strong>也可以分開執行</strong><p>先執行 <code>git fetch origin</code>，再明確選擇 <code>git merge origin/develop</code> 或 <code>git rebase origin/develop</code>，流程較容易檢查。</p></div>
</div>
</div>

<div class="gg-note ok">
<strong>不必先更新本機 <code>develop</code></strong>
<p>只要目標是把遠端 <code>develop</code> 的最新內容整合進 Feature，就不必先切回本機 <code>develop</code>。先更新本機 <code>develop</code> 再切回 Feature 也能完成，但多了一次切換，結果取決於最後合併或 Rebase 的來源是否正確。</p>
</div>

<div class="gg-flow three">
<div class="gg-flow-step"><strong>工作目錄先保持乾淨</strong><p>提交已完成內容，或用 <code>git stash</code> 暫存尚未完成的修改。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>取得遠端更新</strong><p>執行 <code>git fetch origin</code>，更新 <code>origin/develop</code>。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>選擇整合方式</strong><p>共用 Feature 優先考慮 Merge；個人 Feature 可以評估 Rebase。</p></div>
</div>

<!-- endtab -->

<!-- tab HEAD-->

<h2 class="gg-section"><code>HEAD</code> 記錄目前工作位置</h2>

<div class="gg-note info">
<strong>書籤比喻</strong>
<p>專案裡可以同時有 <code>master</code>、<code>develop</code> 與 <code>feature/login</code>。<code>HEAD</code> 像一張書籤，標示目前選擇哪一條 Branch 進行查看、修改與提交。</p>
</div>

<div class="gg-before-after">
<div class="gg-snapshot"><h4>切換前</h4><p><code>HEAD → develop → Commit C</code></p></div>
<div class="gg-command">git switch<br>feature/login</div>
<div class="gg-snapshot"><h4>切換後</h4><p><code>HEAD → feature/login → Commit D</code></p></div>
</div>

<div class="gg-flow three">
<div class="gg-flow-step"><strong><code>HEAD</code></strong><p>目前檢出位置的特殊 Reference。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>Branch Reference</strong><p>容易記住的名稱，例如 <code>develop</code>，指向一個 Commit。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>Commit</strong><p>保存專案快照、父 Commit 與提交資訊。</p></div>
</div>

<h2 class="gg-section">Reference 讓 Commit 容易被找到</h2>

<div class="gg-graph-card">
<h4><code>develop</code> 是會移動的 Reference</h4>
<svg class="gg-svg" viewBox="0 0 760 190" role="img" aria-label="develop reference 指向 commit"><line x1="90" y1="95" x2="270" y2="95"></line><line x1="270" y1="95" x2="450" y2="95"></line><circle cx="90" cy="95" r="22"></circle><circle cx="270" cy="95" r="22"></circle><circle cx="450" cy="95" r="22"></circle><text class="label" x="84" y="100">A</text><text class="label" x="264" y="100">B</text><text class="label" x="444" y="100">C</text><text x="520" y="82">develop</text><text class="small" x="520" y="108">指向 Commit C</text><path d="M520 118 L475 105"></path></svg>
<p>Commit Hash 可能是 <code>a83f92c...</code>。Branch 名稱提供穩定、容易閱讀的入口，新的 Commit 建立後，該名稱可以移向新的 Commit。</p>
</div>

<h2 class="gg-section">切換 Branch 時，工作目錄也會跟著調整</h2>

<div class="gg-grid two">
<div class="gg-card"><h4><code>develop</code> 的版本</h4><p><code>LoginService.cs</code> 有 100 行。切換到這個 Branch 時，Git 準備對應版本供查看與修改。</p></div>
<div class="gg-card blue"><h4><code>feature/login</code> 的版本</h4><p><code>LoginService.cs</code> 有 150 行。Git 會依版本差異更新 Working Tree；若存在未提交修改，Git 會先判斷能否安全保留。</p></div>
</div>

<div class="gg-note">
<strong>Checkout 的概念</strong>
<p>檢出表示把選定版本準備到工作目錄。<code>git switch</code> 專注於切換 Branch；較早期的 <code>git checkout</code> 同時也能操作檔案。</p>
</div>

<h2 class="gg-section">建立 Commit 時，<code>HEAD</code> 決定哪個 Branch 前進</h2>

<div class="gg-before-after">
<div class="gg-snapshot"><h4>提交前</h4><ul><li><code>HEAD → feature/login</code></li><li><code>feature/login → D</code></li><li><code>develop → C</code></li></ul></div>
<div class="gg-command">git commit -m<br>"Complete login API"</div>
<div class="gg-snapshot"><h4>提交後</h4><ul><li>建立 Commit E</li><li><code>feature/login → E</code></li><li><code>develop</code> 仍指向 C</li></ul></div>
</div>

<div class="gg-note info">
<strong><code>HEAD</code> 也能直接指向 Commit</strong>
<p>這種狀態稱為 Detached HEAD，適合暫時查看歷史版本。一般開發時，<code>HEAD</code> 會指向 Branch，讓新 Commit 自動推進正確的 Branch Reference。</p>
</div>

<h2 class="gg-section"><code>HEAD</code> 在 Repository 裡的實際位置</h2>

<div class="gg-flow three">
<div class="gg-flow-step"><strong><code>.git/HEAD</code></strong><p>內容可能是 <code>ref: refs/heads/develop</code>。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong><code>refs/heads/develop</code></strong><p>保存或解析出目前 Commit Hash。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong><code>a1b2c3...</code></strong><p>Git 依 Hash 找到對應的 Commit 物件。</p></div>
</div>

<div class="gg-code"><div class="gg-code-label">查看 HEAD</div><pre class="gg-pre">cat .git/HEAD
ref: refs/heads/develop</pre></div>

<div class="gg-note">
<strong>Reference 不一定只存在於鬆散檔案</strong>
<p>一般非 Bare Repository 常能在 <code>.git/refs/heads/</code> 找到 Branch Reference。Git 也可能把 Reference 儲存在 <code>packed-refs</code> 等結構中，因此概念重點是名稱與 Commit 的指向關係，不是固定檔案排列。</p>
</div>

<!-- endtab -->

<!-- tab Git 如何儲存 Commit-->

<h2 class="gg-section">Commit 保存快照，也記錄歷史關係</h2>

<div class="gg-graph-card">
<h4><code>develop</code> 已累積三個 Commit</h4>
<svg class="gg-svg" viewBox="0 0 760 190" role="img" aria-label="A B C 三個 commit 形成歷史"><line x1="100" y1="95" x2="300" y2="95"></line><line x1="300" y1="95" x2="500" y2="95"></line><circle cx="100" cy="95" r="24"></circle><circle cx="300" cy="95" r="24"></circle><circle cx="500" cy="95" r="24"></circle><text class="label" x="93" y="100">A</text><text class="label" x="293" y="100">B</text><text class="label" x="493" y="100">C</text><text class="small" x="63" y="145">初始化專案</text><text class="small" x="250" y="145">新增會員 API</text><text class="small" x="450" y="145">新增訂單 API</text><text x="570" y="101">develop</text></svg>
<p>每個 Commit 保存當時的專案快照，也記錄父 Commit 等資訊。Commit C 的 Parent 是 B，B 的 Parent 是 A。</p>
</div>

<h2 class="gg-section">從 <code>develop</code> 建立 Feature</h2>

<div class="gg-code"><div class="gg-code-label">建立並切換 Branch</div><pre class="gg-pre">git switch develop
git switch -c feature/login</pre></div>

<div class="gg-steps">
<div class="gg-step"><strong>1. 切換到 <code>develop</code></strong><p><code>HEAD</code> 指向 <code>develop</code>，目前基礎版本是 Commit C。</p></div>
<div class="gg-step"><strong>2. 建立 <code>feature/login</code></strong><p>Git 建立新的 Branch Reference，讓它同樣指向 Commit C。</p></div>
<div class="gg-step"><strong>3. 切換 <code>HEAD</code></strong><p><code>HEAD</code> 改為指向 <code>feature/login</code>，但不會因此複製歷史或建立新 Commit。</p></div>
</div>

<div class="gg-graph-card">
<h4>建立 Branch 的當下，兩個名稱仍指向同一個 Commit</h4>
<svg class="gg-svg" viewBox="0 0 760 210" role="img" aria-label="develop 與 feature login 同時指向 commit C"><line x1="100" y1="105" x2="300" y2="105"></line><line x1="300" y1="105" x2="500" y2="105"></line><circle cx="100" cy="105" r="24"></circle><circle cx="300" cy="105" r="24"></circle><circle cx="500" cy="105" r="24"></circle><text class="label" x="93" y="110">A</text><text class="label" x="293" y="110">B</text><text class="label" x="493" y="110">C</text><text x="565" y="82">develop</text><text x="565" y="112">feature/login</text><text class="small" x="565" y="140">HEAD 在這裡</text></svg>
</div>

<h2 class="gg-section">Feature 的第一個 Commit 才讓歷史分岔</h2>

<div class="gg-code"><div class="gg-code-label">開發登入功能</div><pre class="gg-pre">git add .
git commit -m "Add login API"</pre></div>

<div class="gg-graph-card">
<h4>Commit D 建立後</h4>
<svg class="gg-svg" viewBox="0 0 760 220" role="img" aria-label="feature login 從 commit C 前進到 commit D"><line x1="90" y1="110" x2="270" y2="110"></line><line x1="270" y1="110" x2="450" y2="110"></line><line class="secondary" x1="450" y1="110" x2="610" y2="110"></line><circle cx="90" cy="110" r="22"></circle><circle cx="270" cy="110" r="22"></circle><circle cx="450" cy="110" r="22"></circle><circle class="secondary" cx="610" cy="110" r="22"></circle><text class="label" x="84" y="115">A</text><text class="label" x="264" y="115">B</text><text class="label" x="444" y="115">C</text><text class="label" x="604" y="115">D</text><text class="small" x="418" y="65">develop</text><text x="568" y="65">feature/login</text><text class="small" x="578" y="165">HEAD</text></svg>
<p><code>develop</code> 保持在 C，<code>feature/login</code> 移到 D，D 的 Parent 是 C，<code>HEAD</code> 仍指向 <code>feature/login</code>。</p>
</div>

<h2 class="gg-section">Commit、Branch、HEAD 與 Merge 各自解決什麼問題</h2>

<div class="gg-table-scroll" role="region" aria-label="Git 核心概念比較" tabindex="0">
<table class="gg-table">
<thead><tr><th scope="col">概念</th><th scope="col">主要作用</th><th scope="col">實際解決的問題</th></tr></thead>
<tbody><tr><th scope="row">Commit</th><td>保存專案快照與父 Commit</td><td>如何保留並串起歷史版本</td></tr><tr><th scope="row">Branch</th><td>用可移動的 Reference 標記進度</td><td>如何讓不同開發方向各自前進</td></tr><tr><th scope="row"><code>HEAD</code></th><td>標記目前檢出位置</td><td>如何知道新 Commit 要接在哪個方向</td></tr><tr><th scope="row">Merge</th><td>整合不同歷史</td><td>如何把分開發展的成果重新接在一起</td></tr></tbody>
</table>
</div>

<div class="gg-note info">
<strong>如果沒有 <code>HEAD</code></strong>
<p>Git 仍可透過 Commit 與 Branch 形成分岔歷史，但每次提交都需要另一種方式指定要更新哪個 Branch。<code>git commit --branch feature/login</code> 是用來說明概念的假想指令，實際 Git 沒有這個選項。<code>HEAD</code> 讓目前位置成為後續操作的共同起點。</p>
</div>

<!-- endtab -->

<!-- tab 開新的 Branch 意義-->

<h2 class="gg-section">開 Branch 是新增一個可以獨立移動的指標</h2>

<div class="gg-flow three">
<div class="gg-flow-step"><strong>建立前</strong><p><code>develop → C</code><br><code>HEAD → develop</code></p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>建立後</strong><p><code>develop → C</code><br><code>feature/login → C</code></p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>切換後</strong><p><code>HEAD → feature/login</code><br>兩個 Branch 仍指向 C</p></div>
</div>

<div class="gg-note">
<strong>建立 Branch 不會複製整份專案</strong>
<p>Git 只新增一個 Branch Reference。Commit A、B、C 仍是同一組歷史，也不會因為建立 Branch 就多出一個 Commit。</p>
</div>

<h2 class="gg-section">什麼時候真正開始分岔</h2>

<div class="gg-graph-card">
<h4>兩個新的 Commit 都能把 C 當成 Parent</h4>
<svg class="gg-svg" viewBox="0 0 760 270" role="img" aria-label="commit D 與 E 從 commit C 分岔"><line x1="70" y1="135" x2="210" y2="135"></line><line x1="210" y1="135" x2="350" y2="135"></line><line class="secondary" x1="350" y1="135" x2="540" y2="70"></line><line x1="350" y1="135" x2="540" y2="200"></line><circle cx="70" cy="135" r="20"></circle><circle cx="210" cy="135" r="20"></circle><circle cx="350" cy="135" r="20"></circle><circle class="secondary" cx="540" cy="70" r="20"></circle><circle cx="540" cy="200" r="20"></circle><text class="label" x="64" y="140">A</text><text class="label" x="204" y="140">B</text><text class="label" x="344" y="140">C</text><text class="label" x="534" y="75">D</text><text class="label" x="534" y="205">E</text><text x="590" y="75">feature/login</text><text x="590" y="205">develop</text><text class="small" x="430" y="35">登入功能</text><text class="small" x="430" y="247">同事的新修改</text></svg>
<p>Commit 不限制只能有一個子 Commit。Feature 建立 D、Develop 建立 E 之後，歷史自然形成兩條路徑，Branch 則標記每條路徑目前走到哪裡。</p>
</div>

<div class="gg-steps">
<div class="gg-step"><strong>1. 建立 Commit D</strong><p>Feature 上執行 <code>git add .</code> 與 <code>git commit -m "Add login API"</code>。</p></div>
<div class="gg-step"><strong>2. 記錄 Parent</strong><p>D 的 Parent 是共同起點 C。</p></div>
<div class="gg-step"><strong>3. 移動 Feature</strong><p><code>feature/login</code> 從 C 移到 D，<code>develop</code> 仍停在 C。</p></div>
<div class="gg-step"><strong>4. Develop 也能前進</strong><p>其他同事可以從 C 建立 E，兩條歷史互不覆蓋。</p></div>
</div>

<h2 class="gg-section">建立與切換可以分開，也可以一次完成</h2>

<div class="gg-grid two">
<div class="gg-card"><h4>分成兩步</h4><p><code>git branch feature/login</code> 只建立指標；<code>git switch feature/login</code> 或 <code>git checkout feature/login</code> 才切換 <code>HEAD</code>。</p></div>
<div class="gg-card blue"><h4>一次完成</h4><p><code>git switch -c feature/login</code> 會建立 Branch 並立即切換。<code>-c</code> 是 <code>--create</code> 的縮寫。</p></div>
</div>

<div class="gg-table-scroll" role="region" aria-label="建立與切換 Branch 指令比較" tabindex="0">
<table class="gg-table">
<thead><tr><th scope="col">指令</th><th scope="col">建立 Branch</th><th scope="col">切換 <code>HEAD</code></th></tr></thead>
<tbody><tr><th scope="row"><code>git branch feature/login</code></th><td>是</td><td>否</td></tr><tr><th scope="row"><code>git switch feature/login</code></th><td>否</td><td>是</td></tr><tr><th scope="row"><code>git switch -c feature/login</code></th><td>是</td><td>是</td></tr></tbody>
</table>
</div>

<div class="gg-note info">
<strong><code>git checkout</code> 的角色較廣</strong>
<p><code>git checkout</code> 是較早期的指令，既能切換 Branch，也能操作檔案。<code>git switch</code> 把切換 Branch 的目的表達得更明確。</p>
</div>

<!-- endtab -->

<!-- tab Stash-->

<h2 class="gg-section"><code>stash</code> 是暫時收起尚未提交的修改</h2>

<div class="gg-grid two">
<div class="gg-card"><h4>作為動詞</h4><p>把某個東西藏起來，留待稍後使用。例句：<code>I stashed some cash in my drawer.</code></p></div>
<div class="gg-card blue"><h4>作為名詞</h4><p>私藏或儲藏的東西。例句：<code>He has a stash of snacks in his office.</code></p></div>
</div>

<div class="gg-graph-card">
<h4>修改尚未成為 Commit</h4>
<svg class="gg-svg" viewBox="0 0 760 220" role="img" aria-label="feature login 停在 C 但 working tree 有修改"><line x1="90" y1="105" x2="280" y2="105"></line><line x1="280" y1="105" x2="470" y2="105"></line><circle cx="90" cy="105" r="22"></circle><circle cx="280" cy="105" r="22"></circle><circle cx="470" cy="105" r="22"></circle><text class="label" x="84" y="110">A</text><text class="label" x="274" y="110">B</text><text class="label" x="464" y="110">C</text><text x="535" y="88">feature/login</text><text class="small" x="535" y="116">HEAD 仍在 C</text><text class="small" x="535" y="145">Working Tree 有修改</text></svg>
<p><code>LoginService.cs</code> 已加入登入驗證邏輯，但功能做到一半，尚未建立 Commit。</p>
</div>

<div class="gg-code"><div class="gg-code-label">目前狀態</div><pre class="gg-pre">git status
On branch feature/login
Changes not staged for commit:
    modified: LoginService.cs</pre></div>

<h2 class="gg-section">需要先同步 Develop，但不想建立半成品 Commit</h2>

<div class="gg-flow three">
<div class="gg-flow-step"><strong>Working Tree 有修改</strong><p><code>LoginService.cs</code> 還在開發中。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong><code>git stash</code></strong><p>暫時保存尚未 Commit 的修改，讓工作目錄恢復乾淨。</p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>同步後取回</strong><p>整合 <code>develop</code> 後，再套用 Stash 繼續工作。</p></div>
</div>

<div class="gg-note">
<strong>Stash 底層也會使用 Commit 物件</strong>
<p>Stash 會以特殊 Commit 物件保存 Working Tree 與 Staging Area 的狀態，並透過 <code>refs/stash</code> 管理。它與 Feature 上的正常開發 Commit 分開，不會推進 <code>feature/login</code>。</p>
</div>

<h2 class="gg-section">Repository 中與 Stash 有關的位置</h2>

<div class="gg-tree">MyProject/
├── .git/
│   ├── HEAD
│   ├── objects/              保存 Commit、Tree、Blob 等物件
│   ├── refs/
│   │   ├── heads/
│   │   │   ├── develop
│   │   │   └── feature/login
│   │   └── stash             指向最新一筆 Stash
│   └── logs/refs/stash       記錄 Stash 指標變動
└── LoginService.cs</div>

<div class="gg-note info">
<strong>這是概念示意</strong>
<p>Git 可能把物件打包，也可能使用其他 Reference 儲存方式，因此實際檔案排列不一定完全相同。</p>
</div>

<div class="gg-before-after">
<div class="gg-snapshot"><h4>執行前</h4><ul><li><code>feature/login → C</code></li><li>Working Tree 有未提交修改</li></ul></div>
<div class="gg-command">git stash</div>
<div class="gg-snapshot"><h4>執行後</h4><ul><li><code>feature/login</code> 仍指向 C</li><li><code>refs/stash → S</code></li><li>Working Tree 恢復乾淨</li></ul></div>
</div>

<h2 class="gg-section">常用 Stash 指令</h2>

<div class="gg-code"><div class="gg-code-label">檢視、套用與清理</div><pre class="gg-pre"># 查看目前有哪些 Stash
git stash list
# 查看修改摘要
git stash show 'stash@{1}'
# 查看實際程式碼差異，-p 代表 Patch
git stash show -p 'stash@{1}'
# 套用修改，保留 Stash 記錄
git stash apply 'stash@{1}'
# 刪除指定的一筆
git stash drop 'stash@{1}'
# 刪除所有 Stash
git stash clear</pre></div>

<!-- endtab -->

<!-- tab Merge 和 Rebase-->

<h2 class="gg-section">兩種方式都能把最新 Develop 帶進 Feature</h2>

<div class="gg-grid two">
<div class="gg-card"><h4>Merge</h4><p>保留兩邊原本的 Commit，必要時新增 Merge Commit。適合已經與其他人共用的 Feature Branch。</p></div>
<div class="gg-card blue"><h4>Rebase</h4><p>把 Feature Commit 重新建立在最新 Develop 後面，形成線性歷史。適合尚未與其他人共用的個人 Feature Branch。</p></div>
</div>

<div class="gg-code"><div class="gg-code-label">停在 feature/login 時直接整合</div><pre class="gg-pre"># 使用 Merge
git pull --no-rebase origin develop
# 使用 Rebase
git pull --rebase origin develop</pre></div>

<div class="gg-note info">
<strong>拆成兩步更容易看清楚</strong>
<p><code>git pull</code> 會把取得遠端更新與整合連在一起。若希望先檢查遠端狀態，可以執行 <code>git fetch origin</code>，再選擇 <code>git merge origin/develop</code> 或 <code>git rebase origin/develop</code>。</p>
</div>

<div class="gg-graph-card">
<h4>Merge：保留分岔，再用 M 接回來</h4>
<svg class="gg-svg" viewBox="0 0 760 280" role="img" aria-label="merge 保留 develop 與 feature 歷史"><line x1="70" y1="140" x2="200" y2="140"></line><line x1="200" y1="140" x2="340" y2="75"></line><line x1="340" y1="75" x2="470" y2="75"></line><line class="secondary" x1="200" y1="140" x2="340" y2="210"></line><line class="secondary" x1="340" y1="210" x2="470" y2="210"></line><line x1="470" y1="75" x2="620" y2="140"></line><line class="secondary" x1="470" y1="210" x2="620" y2="140"></line><circle cx="70" cy="140" r="18"></circle><circle cx="200" cy="140" r="18"></circle><circle cx="340" cy="75" r="18"></circle><circle cx="470" cy="75" r="18"></circle><circle class="secondary" cx="340" cy="210" r="18"></circle><circle class="secondary" cx="470" cy="210" r="18"></circle><circle cx="620" cy="140" r="22"></circle><text class="label" x="65" y="145">A</text><text class="label" x="195" y="145">B</text><text class="label" x="335" y="80">C</text><text class="label" x="465" y="80">D</text><text class="label" x="332" y="215">F1</text><text class="label" x="462" y="215">F2</text><text class="label" x="612" y="145">M</text><text class="small" x="350" y="38">develop</text><text class="small" x="350" y="255">feature/login</text></svg>
<p>C、D、F1 與 F2 的 Hash 都保留，M 同時記錄兩條父歷史。</p>
</div>

<div class="gg-graph-card">
<h4>Rebase：把 Feature Commit 重新接到 D 後面</h4>
<svg class="gg-svg" viewBox="0 0 760 210" role="img" aria-label="rebase 將 feature commits 重新建立在 develop 後面"><line x1="55" y1="105" x2="170" y2="105"></line><line x1="170" y1="105" x2="285" y2="105"></line><line x1="285" y1="105" x2="400" y2="105"></line><line class="secondary" x1="400" y1="105" x2="535" y2="105"></line><line class="secondary" x1="535" y1="105" x2="670" y2="105"></line><circle cx="55" cy="105" r="18"></circle><circle cx="170" cy="105" r="18"></circle><circle cx="285" cy="105" r="18"></circle><circle cx="400" cy="105" r="18"></circle><circle class="secondary" cx="535" cy="105" r="20"></circle><circle class="secondary" cx="670" cy="105" r="20"></circle><text class="label" x="50" y="110">A</text><text class="label" x="165" y="110">B</text><text class="label" x="280" y="110">C</text><text class="label" x="395" y="110">D</text><text class="label" x="525" y="110">F1'</text><text class="label" x="660" y="110">F2'</text><text class="small" x="500" y="60">重新建立，Hash 改變</text></svg>
<p>F1 與 F2 的修改內容會依序套用到 D 後面，形成新的 F1' 與 F2'。</p>
</div>

<div class="gg-table-scroll" role="region" aria-label="Merge 與 Rebase 比較" tabindex="0">
<table class="gg-table">
<thead><tr><th scope="col">比較面向</th><th scope="col">Merge</th><th scope="col">Rebase</th></tr></thead>
<tbody><tr><th scope="row">既有 Feature Commit Hash</th><td>保留</td><td>重新建立後改變</td></tr><tr><th scope="row">歷史外觀</th><td>保留分岔與合併點</td><td>呈現單一路線</td></tr><tr><th scope="row">共用 Feature</th><td>較容易安全協作</td><td>需要先協調歷史改寫</td></tr><tr><th scope="row">個人 Feature</th><td>可以使用</td><td>適合整理尚未共享的歷史</td></tr></tbody>
</table>
</div>

<!-- endtab -->

<!-- tab 一般多人協作為什麼更適合 merge-->

<h2 class="gg-section">共用 Branch 的關鍵是保持共同歷史</h2>

<div class="gg-steps">
<div class="gg-step"><strong>1. 建立 F1 與 F2</strong><p>F1 新增登入 API，F2 新增密碼驗證，兩個 Commit 已推送到遠端 <code>feature/login</code>。</p></div>
<div class="gg-step"><strong>2. 同事取得相同歷史</strong><p>同事拉下 <code>feature/login</code>，並以 F2 為基礎繼續開發。</p></div>
<div class="gg-step"><strong>3. Develop 前進到 C、D</strong><p>遠端 <code>develop</code> 已加入新的團隊修改。</p></div>
<div class="gg-step"><strong>4. Feature 需要同步</strong><p>此時整合方式會決定原本的 F1 與 F2 是否仍然有效。</p></div>
</div>

<h2 class="gg-section">Rebase 會建立另一組 Commit</h2>

<div class="gg-before-after">
<div class="gg-snapshot"><h4>同事的本機</h4><p><code>F1 → F2 → F3</code><br>F3 以原本的 F2 為 Parent。</p></div>
<div class="gg-command">git pull --rebase<br>origin develop</div>
<div class="gg-snapshot"><h4>Rebase 後的本機</h4><p><code>C → D → F1' → F2'</code><br>F1' 與 F2' 是新的 Commit。</p></div>
</div>

<div class="gg-note warn">
<strong>一般 Push 通常會被拒絕</strong>
<p>遠端仍停在原本的 F2，Rebase 後的 F2' 不是 F2 的 Fast Forward 後繼，因此 <code>git push origin feature/login</code> 通常會失敗。若執行 <code>git push --force-with-lease origin feature/login</code>，就會改寫共用遠端 Branch 的歷史。</p>
</div>

<div class="gg-graph-card">
<h4>Merge 保留 F1 與 F2</h4>
<svg class="gg-svg" viewBox="0 0 760 280" role="img" aria-label="多人協作時 merge 保留原本 feature commits"><line x1="65" y1="140" x2="185" y2="140"></line><line x1="185" y1="140" x2="320" y2="65"></line><line x1="320" y1="65" x2="455" y2="65"></line><line class="secondary" x1="185" y1="140" x2="320" y2="215"></line><line class="secondary" x1="320" y1="215" x2="455" y2="215"></line><line x1="455" y1="65" x2="610" y2="140"></line><line class="secondary" x1="455" y1="215" x2="610" y2="140"></line><circle cx="65" cy="140" r="18"></circle><circle cx="185" cy="140" r="18"></circle><circle cx="320" cy="65" r="18"></circle><circle cx="455" cy="65" r="18"></circle><circle class="secondary" cx="320" cy="215" r="18"></circle><circle class="secondary" cx="455" cy="215" r="18"></circle><circle cx="610" cy="140" r="22"></circle><text class="label" x="60" y="145">A</text><text class="label" x="180" y="145">B</text><text class="label" x="315" y="70">C</text><text class="label" x="450" y="70">D</text><text class="label" x="312" y="220">F1</text><text class="label" x="447" y="220">F2</text><text class="label" x="602" y="145">M</text><text class="small" x="630" y="145">可正常推送</text></svg>
<p>M 同時連接 Develop 與 Feature 的歷史。原本的 F1、F2 與同事基於 F2 建立的工作不會因為同步 Develop 而失去共同基礎。</p>
</div>

<div class="gg-table-scroll" role="region" aria-label="共用 Feature 使用 Merge 與 Rebase 的差異" tabindex="0">
<table class="gg-table">
<thead><tr><th scope="col">問題</th><th scope="col">Merge</th><th scope="col">Rebase</th></tr></thead>
<tbody><tr><th scope="row">會改寫既有 Feature Commit 嗎</th><td>不會</td><td>通常會</td></tr><tr><th scope="row">同事原本的 Commit 基礎還有效嗎</th><td>是</td><td>可能與新歷史分歧</td></tr><tr><th scope="row">推送到共用遠端 Feature</th><td>通常可正常 Push</td><td>可能需要 Force Push</td></tr><tr><th scope="row">共同開發的 Feature</th><td>較安全</td><td>需要事先協調</td></tr></tbody>
</table>
</div>

<div class="gg-note ok">
<strong>個人維護的 Feature 可以考慮 Rebase</strong>
<p>如果 Feature 尚未被其他人拉取，也沒有人依賴既有 Commit，Rebase 可以讓歷史保持線性。判斷重點不是團隊人數，而是該 Branch 的歷史是否已經共享。</p>
</div>

<!-- endtab -->

<!-- tab rebase 具體來說好處-->

<h2 class="gg-section">Rebase 讓 Feature 像是從最新 Develop 開始</h2>

<div class="gg-before-after">
<div class="gg-snapshot"><h4>原本</h4><p>Develop 已前進到 C、D、E；Feature 的 F1、F2 仍從較早的共同 Commit 分出。</p></div>
<div class="gg-command">git rebase<br>origin/develop</div>
<div class="gg-snapshot"><h4>完成後</h4><p>F1 與 F2 重新建立為 F1'、F2'，依序接在 E 後面。</p></div>
</div>

<div class="gg-graph-card">
<h4>Rebase 後的線性歷史</h4>
<svg class="gg-svg" viewBox="0 0 900 180" role="img" aria-label="A 到 E 再接 F1 prime F2 prime 的線性歷史"><line x1="55" y1="90" x2="845" y2="90"></line><circle cx="55" cy="90" r="18"></circle><circle cx="170" cy="90" r="18"></circle><circle cx="285" cy="90" r="18"></circle><circle cx="400" cy="90" r="18"></circle><circle cx="515" cy="90" r="18"></circle><circle class="secondary" cx="665" cy="90" r="20"></circle><circle class="secondary" cx="815" cy="90" r="20"></circle><text class="label" x="50" y="95">A</text><text class="label" x="165" y="95">B</text><text class="label" x="280" y="95">C</text><text class="label" x="395" y="95">D</text><text class="label" x="510" y="95">E</text><text class="label" x="655" y="95">F1'</text><text class="label" x="805" y="95">F2'</text><text class="small" x="640" y="45">登入功能</text></svg>
<p>查看歷史時，可以沿著單一路線從 Develop 的最新版本讀到 Feature 修改。</p>
</div>

<h2 class="gg-section">好處一：減少反覆同步產生的 Merge Commit</h2>

<div class="gg-grid two">
<div class="gg-card"><h4>多次 Merge</h4><p><code>F1 → M1 → F2 → M2 → F3 → M3</code><br>每次同步都可能留下新的合併節點，完整反映整合過程。</p></div>
<div class="gg-card blue"><h4>Rebase</h4><p><code>A → B → C → D → E → F1' → F2' → F3'</code><br>Feature Commit 集中在最新 Develop 後面，閱讀路徑較直接。</p></div>
</div>

<div class="gg-code"><div class="gg-code-label">查看 Commit Graph</div><pre class="gg-pre">git log --oneline --graph</pre></div>

<h2 class="gg-section">好處二：整理尚未共享的 Feature Commit</h2>

<div class="gg-flow three">
<div class="gg-flow-step"><strong>F1</strong><p><code>Add login API</code></p></div>
<div class="gg-flow-arrow">+</div>
<div class="gg-flow-step"><strong>F2 與 F3</strong><p><code>Fix login API bug</code><br><code>Fix typo</code></p></div>
<div class="gg-flow-arrow">→</div>
<div class="gg-flow-step"><strong>F</strong><p><code>Implement login API</code></p></div>
</div>

<div class="gg-code"><div class="gg-code-label">Interactive Rebase</div><pre class="gg-pre">git rebase -i HEAD~3</pre></div>

<div class="gg-note info">
<strong>同步 Develop 與整理 Commit 是兩件事</strong>
<p>一般 Rebase 的主要作用，是把 Feature 的修改重新接到新的基礎之後。使用 Interactive Rebase 把 F2、F3 Squash 進 F1，是額外的歷史整理能力，不會在每次同步 Develop 時自動發生。</p>
</div>

<div class="gg-decision">
<div class="gg-question">這條 Feature 歷史已經被其他人使用嗎？</div>
<div class="gg-branches">
<div class="gg-branch"><strong>是</strong><p>優先使用 Merge，保留大家共同依賴的 Commit Hash。</p></div>
<div class="gg-branch"><strong>否</strong><p>可以評估 Rebase，取得線性歷史與整理 Commit 的彈性。</p></div>
</div>
</div>

<!-- endtab -->

{% endtabs %}
