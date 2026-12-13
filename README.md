# 負載平衡演算法實驗室 Load Balancer Lab

在完全相同的請求流量上並排比較七種負載平衡演算法的離散事件模擬。

## 功能
- 演算法：Round Robin、Weighted RR（Nginx 平滑加權）、Least Connections、Least Response Time（EWMA×佇列預測）、IP Hash、Consistent Hashing（100 虛擬節點/台）、Power of Two Choices
- 可調：請求率、時長、平均服務時間與分佈（指數/固定/對數常態/雙峰）、到達模式（Poisson/等間隔/突發）、伺服器數與速度不均、佇列上限、客戶端 IP 數、種子、故障情境（單台故障恢復/反覆上下線）
- 結果：完成/丟棄、平均與 p50/p95/p99 延遲、最大佇列、負載變異係數、每台負載條與利用率、百分位圖

## 原理
種子 PRNG（mulberry32）產生一份流量，七種演算法共用。每台伺服器單執行緒 FIFO 佇列，實際服務時間 = 服務量/速度；佇列滿丟棄；故障期間不分派新請求。

## 注意（簡化）
無網路/連線成本；故障不中斷進行中請求；IP-Hash 以健康台數取模；權重由速度推導。教育用途，不構成容量規劃建議。
