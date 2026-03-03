# 商品フロー

> severity: medium
> data_flow: 商品取込 -> 店舗在庫取込 -> 商品更新(BO) -> 外部連携

```mermaid
graph TD
    %% カスタムテーマ設定
    %% グラスモーフィズムを意識した淡い配色
    accTitle: System Job Flow
    accDescr: 順次処理と並列処理を組み合わせたバッチジョブのフロー図

    %% スタイルの定義
    classDef default fill:#ffffff66,stroke:#cbd5e1,stroke-width:1px,color:#1e293b,font-family:sans-serif;
    classDef primary fill:#eff6ffcc,stroke:#3b82f6,stroke-width:2px,color:#1e3a8a,font-weight:bold;
    classDef parallelZone fill:#f8fafc99,stroke:#e2e8f0,stroke-dasharray: 5 5;

    %% フローの定義
    N1[BK-Mid_Item001<br/>商品取込]
    N1 --> N2[BK-Mid_Stock2001<br/>店舗在庫取込]

    subgraph ParallelZone [" "]
        direction TB
        G1J1[BK-SalesItemPlanAfter001<br/>販売商品計画連携（実績後）]
        G1J2[BK-SalesItemPlanPre001<br/>販売商品計画連携（事前）]
        G1J3[BK-BtoB_ItemHierarchy001<br/>BtoB商品階層連携]
        G1J4[BK-BtoB_ItemMaster001<br/>BtoB商品マスタ連携]
        G1J5[BK-POS_ItemMaster001<br/>POS商品マスタ連携]
    end

    N2 --> G1J1
    N2 --> G1J2
    N2 --> G1J3
    N2 --> G1J4
    N2 --> G1J5

    %% 個別スタイルの適用
```