# 中国本地化会计科目表 (account.account-cn.csv)

> 本文件基于 `addons/l10n_cn/data/template/account.account-cn.csv` 生成，
> 按账户类型 (`account_type`) 分类列出全部科目，方便快速查阅。

## 科目总览

| 账户类型 | 科目数量 |
|----------|---------|
| 信用卡负债 (liability_credit_card) | 1 |
| 流动资产 (asset_current) | 10 |
| 非流动资产 (asset_non_current) | 2 |
| 固定资产 (asset_fixed) | 6 |
| 流动负债 (liability_current) | 2 |
| 非流动负债 (liability_non_current) | 1 |
| 所有者权益 (equity) | 4 |
| 未分配权益 (equity_unaffected) | 1 |
| 直接成本 (expense_direct_cost) | 7 |
| 收入 (income) | 3 |
| 营业外收入 (income_other) | 5 |
| 费用 (expense) | 32 |
| **合计** | **74** |

## 信用卡负债 (liability_credit_card)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 1003 | Credit Card | 信用卡 | ✅ |

## 流动资产 (asset_current)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 101201 | Bank Suspense Account | 银行待清算账户 | — |
| 101202 | Liquidity Transfer | 流动性转账 | ✅ |
| 1101 | Short-Term Investment | 短期投资 | — |
| 122101 | Tax Paid | 已付税金 | — |
| 122102 | Tax Receivable | 应收税金 | — |
| 1231 | Other Current Assets | 其他流动资产 | — |
| 140201 | Stock Interim (Received) | 暂收存货 | — |
| 140202 | Stock Interim (Delivered) | 暂付存货 | — |
| 1406 | Work In Progress | 在产品 | — |
| 140601 | Work In Progress Overhead | 在产品费用 | — |

## 非流动资产 (asset_non_current)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 1501 | Long-Term Bond Investment | 长期债券投资 | — |
| 1802 | Research And Development (R&D) Costs | 开发支出 | — |

## 固定资产 (asset_fixed)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 1602 | Tangible Assets Depreciation | 有形资产折旧 | — |
| 1604 | Construction In Progress | 在建工程 | — |
| 1605 | Construction Materials | 工程物资 | — |
| 1606 | Liquidation Of Fixed Assets | 固定资产清理 | — |
| 1621 | Productive Biological Assets | 生产性生物资产 | — |
| 1622 | Accumulated Depreciation Of Productive Biological Assets | 生产性生物资产累计折旧 | — |

## 流动负债 (liability_current)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 2232 | Profit Payable | 应付利润 | — |
| 2301 | Other Current Liabilities | 其他流动负债 | — |

## 非流动负债 (liability_non_current)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 2801 | Other Non-Current Liabilities | 其他非流动负债 | — |

## 所有者权益 (equity)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 3001 | Paid-In Capital | 实收资本 | — |
| 3002 | Capital Reserve | 资本公积 | — |
| 3101 | Surplus Reserve | 盈余公积 | — |
| 3104 | Profit Distribution | 利润分配 | — |

## 未分配权益 (equity_unaffected)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 3103 | Current Year Profit | 本年利润 | — |

## 直接成本 (expense_direct_cost)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 4001 | Production Costs | 生产成本 | — |
| 4101 | Depreciation | 制造费用 | — |
| 4301 | R&D Expenditure | 研发支出 | — |
| 4401 | Construction Cost | 工程施工 | — |
| 4403 | Cost Of Repair | 机械作业 | — |
| 5401 | Main Business Costs | 主营业务成本 | — |
| 5402 | Other Business Costs | 其他业务成本 | — |

## 收入 (income)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 5001 | Revenue | 主营业务收入 | — |
| 5051 | Other Operating Income | 其他业务收入 | — |
| 5111 | Income From Investments | 投资收益 | — |

## 营业外收入 (income_other)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 5301 | Non-Operating Income | 营业外收入 | — |
| 530101 | Government Subsidies | 政府补助 | — |
| 530102 | Foreign Exchange Gain | 汇兑收益 | — |
| 530103 | Cash Difference Gain | 现金溢余收益 | — |
| 530104 | Cash Discount Gain | 现金折扣收益 | — |

## 费用 (expense)

| Code | 英文名 (name) | 中文名 (name@zh_CN) | 允许核销 (reconcile) |
|------|---------------|----------------------|---------------------|
| 5403 | Operating Taxes And Surcharges | 营业税金及附加 | — |
| 540301 | Consumption Tax | 消费税 | — |
| 540302 | Business Taxes And Surcharges | 营业税 | — |
| 540303 | Urban Maintenance And Construction Tax | 城市维护建设税 | — |
| 540304 | Resource Tax | 资源税 | — |
| 540305 | Land Value Added Tax | 土地增值税 | — |
| 540306 | Urban Land Use Tax | 城镇土地使用税 | — |
| 540307 | Property Tax | 房产税 | — |
| 540308 | Vehicle And Vessel Tax | 车船税 | — |
| 540309 | Stamp Duty | 印花税 | — |
| 540310 | Education Fee Surcharge | 教育费附加 | — |
| 540311 | Mineral Resource Compensation Fee | 矿产资源补偿费 | — |
| 540312 | Pollution Discharge Fee | 排污费 | — |
| 5601 | Sales Expenses | 销售费用 | — |
| 560101 | Product Repair Fee | 商品维修费 | — |
| 560102 | Advertising And Promotion Expenses | 广告费和业务宣传费 | — |
| 5602 | Administrative Expenses | 管理费用 | — |
| 560201 | Start-Up Expense | 开办费 | — |
| 560202 | Entertainment Expenses | 业务招待费 | — |
| 560203 | Research Expense | 研究费用 | — |
| 5603 | Financial Expenses | 财务费用 | — |
| 560301 | Interest Expenses | 利息费用 | — |
| 560302 | Foreign Exchange Loss | 汇兑损失 | — |
| 560303 | Cash Difference Loss | 现金短缺损失 | — |
| 560304 | Cash Discount Loss | 现金折扣损失 | — |
| 5711 | Non-Operating Expenses | 营业外支出 | — |
| 571101 | Bad Debt Expenses | 坏账损失 | — |
| 571102 | Unrecoverable Losses On Long-Term Bond Investments | 无法收回的长期债券投资损失 | — |
| 571103 | Unrecoverable Losses On Long-Term Equity Investments | 无法收回的长期股权投资损失 | — |
| 571104 | Losses Caused By Force Majeure Factors Such As Natural Disasters | 自然灾害等不可抗力因素造成的损失 | — |
| 571105 | Late Tax Payment Expenses | 税收滞纳金 | — |
| 5801 | Income Tax Expenses | 所得税费用 | — |
