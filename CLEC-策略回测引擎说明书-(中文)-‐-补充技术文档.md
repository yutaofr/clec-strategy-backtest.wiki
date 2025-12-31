# CLEC 策略回测引擎说明书 (中文)

**版本**:  1.0  
**项目**: CLEC Strategy Backtest  
**最后更新**: 2025年12月  
**受众**: 专业投资者、量化分析师、风险管理人员

---

## 📋 目录

1. [系统概述](#系统概述)
2. [核心架构](#核心架构)
3. [数据输入](#数据输入)
4. [回测Pipeline](#回测pipeline)
5. [数学计算公式](#数学计算公式)
6. [投资策略详解](#投资策略详解)
7. [杠杆与保证金机制](#杠杆与保证金机制)
8. [风险指标](#风险指标)
9. [实现细节](#实现细节)

---

## 系统概述

### 1.1 简介

CLEC 回测引擎是一个高性能的金融模拟平台，专注于：
- **资产类别**: 纳斯达克100指数（QQQ）及其2倍杠杆版本（QLD）
- **时间粒度**: 月度离散时间步长 (每个月计算一次)
- **功能范围**: 支持复杂的长期投资场景，包含杠杆、借贷、再平衡和自适应策略
- **应用场景**: 养老规划、FIRE(财务自由)模拟、风险分析

### 1.2 核心特性

| 特性 | 说明 |
|------|------|
| **多资产配置** | QQQ + QLD + 现金三种资产 |
| **灵活贡献** | 支持一次性投入 + 定期定额(DCA)投资 |
| **再平衡机制** | 无再平衡、年度再平衡、智能调整、灵活再平衡 |
| **杠杆借贷** | 支持保证金账户、可配置的质押比率、LTV监控 |
| **利息管理** | 三种利息服务模式(月付、到期、资本化) |
| **生活支出** | 支持固定或比例型的年度提取 |
| **破产保护** | 自动监测LTV，触发清算机制 |

---

## 核心架构

### 2.1 系统流程图

```
开始 (初始资本投入)
  ↓
┌─────────────────────────────────────┐
│ 每月循环 (时间步长 t)                 │
├─────────────────────────────────────┤
│ 步骤1: 银行阶段                      │
│  • 现金利息应计                      │
│  • 债务利息计算与服务                │
├─────────────────────────────────────┤
│ 步骤2: 策略阶段                      │
│  • 执行定期贡献 (DCA)               │
│  • 执行再平衡逻辑                   │
├─────────────────────────────────────┤
│ 步骤3: 杠杆阶段                      │
│  • 处理年度生活支出提取             │
│  • 计算LTV与保证金比率              │
│  • 检查破产条件                     │
├─────────────────────────────────────┤
│ 步骤4: 估值阶段                      │
│  • 计算组合净值                     │
│  • 计算投资组合Beta系数             │
│  • 记录历史数据与事件               │
└─────────────────────────────────────┘
  ↓
所有月份循环完成？ ─ 否 ─→ 下一月
  ↓ 是
生成回测报告与指标
  ↓
结束
```

### 2.2 数据流

```
市场数据 (Historical OHLC)
     ↓
策略配置 (资产权重, 贡献, 杠杆参数)
     ↓
[回测引擎:  runBacktest()]
     ↓
投资组合历史 (每月快照)
     ↓
财务指标计算 (CAGR, Sharpe, 最大回撤等)
     ↓
回测结果报告 (JSON + 可视化)
```

---

## 数据输入

### 3.1 市场数据 (MarketDataRow)

```typescript
{
  date: "2020-01-31",        // ISO 8601 日期格式 (YYYY-MM-DD)
  qqqClose: 9150.22,         // QQQ 收盘价 (用于交易执行)
  qldClose: 184.56,          // QLD 收盘价
  qqqLow: 9120.50,           // QQQ 最低价 (用于保证金计算)
  qldLow: 183.20             // QLD 最低价
}
```

**说明**: 
- `Close` 价格用于**交易执行**和**资产估值**
- `Low` 价格用于**保证金保护**，采用更保守的估值（防止低估风险）

### 3.2 资产配置 (AssetConfig)

```typescript
{
  // 初始投资
  initialCapital: 100000,            // 初始资本 ($)
  
  // 定期贡献 (Dollar Cost Averaging)
  contributionAmount: 1000,          // 每期贡献金额
  contributionIntervalMonths: 12,    // 贡献间隔 (1=月, 3=季, 12=年)
  yearlyContributionMonth: 12,       // 年度贡献月份 (1-12, 默认12月)
  
  // 初始投资组合配置
  qqqWeight: 30,                     // QQQ 权重 (%)
  qldWeight: 50,                     // QLD 权重 (%)
  // cashWeight = 100 - qqqWeight - qldWeight
  
  // 定期贡献的配置
  contributionQqqWeight: 30,         // 贡献中 QQQ 比例
  contributionQldWeight: 50,         // 贡献中 QLD 比例
  
  // 现金管理
  cashYieldAnnual: 3.5,              // 年化现金收益率 (%)
  
  // 杠杆与生活支出
  leverage: LeverageConfig,          // 详见下节
  annualExpenseAmount: 50000,        // 年度生活支出 ($)
  cashCoverageYears: 15              // 现金覆盖年数
}
```

### 3.3 杠杆配置 (LeverageConfig)

```typescript
{
  enabled: true,                     // 是否启用杠杆
  
  // 借贷参数
  interestRate: 5.0,                 // 年化贷款利率 (%)
  
  // 质押比率 (担保品价值占比)
  qqqPledgeRatio: 0.70,              // QQQ 质押比率 (0-1)
  qldPledgeRatio: 0.10,              // QLD 质押比率 (0-1)
  cashPledgeRatio: 0.95,             // 现金质押比率 (0-1)
  
  // LTV 和清算参数
  maxLtv: 100,                       // 最大 LTV 比率 (%) [触发清算]
  ltvBasis: 'TOTAL_ASSETS',          // LTV 计算基准
                                     // 'TOTAL_ASSETS' = 总资产
                                     // 'COLLATERAL' = 有效担保品
  
  // 生活支出提取模式
  withdrawType: 'FIXED',             // 'FIXED' = 固定金额, 'PERCENT' = 比例
  withdrawValue: 50000,              // 固定值($)或比例(%)
  inflationRate: 2.5,                // 年化通胀率(%) [用于FIXED模式调整]
  
  // 利息支付方式
  interestType: 'CAPITALIZED'        // 'MONTHLY'=月付, 
                                     // 'MATURITY'=到期,
                                     // 'CAPITALIZED'=资本化(复利)
}
```

---

## 回测Pipeline

### 4.1 完整的月度计算流程

#### 第1步：银行阶段 (Banking Phase)

**4.1.1 现金利息应计**

计算月化现金收益率：
$$r_m^{cash} = (1 + r_{annual}^{cash}/100)^{1/12} - 1$$

应计利息：
$$I_t^{cash} = Cash_t \times r_m^{cash}$$

更新现金余额：
$$Cash_{t+1} = Cash_t + I_t^{cash}$$

**4.1.2 债务利息计算**

计算月化贷款利率：
$$r_m^{loan} = (1 + r_{annual}^{loan}/100)^{1/12} - 1$$

本月应付利息：
$$I_t^{debt} = Debt_t \times r_m^{loan}$$

**4.1.3 债务利息服务 (三种模式)**

**模式A: 月付模式 (MONTHLY)**

从现金中支付利息，不足则资本化到债务：

如果 $Cash_t \geq I_t^{debt}$: 
$$Cash_{t+1} = Cash_t - I_t^{debt}$$
$$Debt_{t+1} = Debt_t$$

否则：
$$PaidByCash = Cash_t$$
$$Shortfall = I_t^{debt} - Cash_t$$
$$Cash_{t+1} = 0$$
$$Debt_{t+1} = Debt_t + Shortfall$$
$$AccruedInterest_{t+1} = AccruedInterest_t$$

**模式B: 到期模式 (MATURITY) - 简单利息**

利息单独追踪，不计复利：
$$AccruedInterest_{t+1} = AccruedInterest_t + I_t^{debt}$$
$$Debt_{t+1} = Debt_t$$
$$Cash_{t+1} = Cash_t$$

**模式C: 资本化模式 (CAPITALIZED) - 复利**

利息直接加入本金，形成复利：
$$Debt_{t+1} = Debt_t + I_t^{debt}$$
$$AccruedInterest_{t+1} = AccruedInterest_t$$
$$Cash_{t+1} = Cash_t$$

---

#### 第2步：策略阶段 (Strategy Phase)

根据当前策略应用投资逻辑：

**2.1 无再平衡策略 (NO_REBALANCE)**

- **第一个月**: 按初始投资组合权重配置资本
  $$Shares_{QQQ} = \frac{InitialCapital \times w_{qqq}}{Price_{QQQ}}$$
  $$Shares_{QLD} = \frac{InitialCapital \times w_{qld}}{Price_{QLD}}$$
  $$Cash = InitialCapital \times w_{cash}$$

- **后续月份**: 在贡献月份进行DCA投资
  - 检查是否为贡献月份 (基于 `contributionIntervalMonths`)
  - 按贡献权重分配 $ContributionAmount$

**2.2 年度再平衡策略 (REBALANCE)**

执行 `NO_REBALANCE` 逻辑，然后：

每年1月（月份索引 m=0），执行再平衡：
$$V_{total} = Shares_{QQQ} \times Price_{QQQ} + Shares_{QLD} \times Price_{QLD} + Cash$$

重置权重到目标值 $\mathbf{w}$：
$$Shares_{QQQ} := \frac{V_{total} \times w_{qqq}}{Price_{QQQ}}$$
$$Shares_{QLD} := \frac{V_{total} \times w_{qld}}{Price_{QLD}}$$
$$Cash := V_{total} \times w_{cash}$$

**2.3 智能调整策略 (SMART)**

在每年12月（年底）执行特殊逻辑：

计算 QLD 全年利润：
$$Profit_{QLD} = Val_{QLD,end} - (Val_{QLD,start} + \sum Inflows_{QLD})$$

- **牛市情况** ($Profit_{QLD} > 0$): 卖出利润的1/3转为现金
  $$SellAmount = \frac{Profit_{QLD}}{3}$$
  $$Shares_{QLD} -= \frac{SellAmount}{Price_{QLD}}$$
  $$Cash += SellAmount$$

- **熊市情况** ($Profit_{QLD} \leq 0$): 用现金买入QLD
  $$BuyAmount = V_{total} \times 2\% = V_{total} \times 0.02$$
  $$ActualBuy = \min(BuyAmount, Cash)$$
  $$Shares_{QLD} += \frac{ActualBuy}{Price_{QLD}}$$
  $$Cash -= ActualBuy$$

---

#### 第3步：杠杆阶段 (Leverage Phase)

**3.1 生活支出提取**

仅在1月和9月的第一个月执行（按年度周期）：

**固定金额模式 (FIXED)**：
年数过去的通胀调整：
$$yearsPassed = \left\lfloor\frac{monthsSinceStart}{12}\right\rfloor$$
$$WithdrawAmount = withdrawValue \times (1 + inflationRate/100)^{yearsPassed}$$

**比例模式 (PERCENT)**：
$$WithdrawAmount = V_{total} \times (withdrawValue / 100)$$

更新债务余额：
$$Debt_{t+1} = Debt_t + WithdrawAmount$$

**3.2 担保品价值计算**

使用**低价** (Low prices) 进行保守估值：
$$Val_{QQQ}^{low} = Shares_{QQQ} \times Price_{QQQ}^{low}$$
$$Val_{QLD}^{low} = Shares_{QLD} \times Price_{QLD}^{low}$$
$$Val_{Cash} = Cash$$
$$V_{total}^{low} = Val_{QQQ}^{low} + Val_{QLD}^{low} + Val_{Cash}$$

有效担保品价值：
$$Collateral_{effective} = Val_{QQQ}^{low} \times r_{qqq} + Val_{QLD}^{low} \times r_{qld} + Val_{Cash} \times r_{cash}$$

其中 $r_{qqq}, r_{qld}, r_{cash}$ 分别为质押比率。

**3.3 LTV 计算与清算检查**

$$LTV = \frac{Debt_t + AccruedInterest_t}{Basis_t} \times 100\%$$

其中 $Basis_t$ 的定义取决于 `ltvBasis` 参数：

- **总资产基础** (`TOTAL_ASSETS`): $Basis_t = V_{total}^{low}$
- **担保品基础** (`COLLATERAL`): $Basis_t = Collateral_{effective}$

清算条件：
$$\text{if } LTV > maxLTV \text{ then } \text{破产} = \text{True}$$

账户标记为破产，净值 = 0，后续所有月份冻结。

---

#### 第4步：估值阶段 (Valuation Phase)

**4.1 使用收盘价计算总资产**

$$V_{assets} = Shares_{QQQ} \times Price_{QQQ}^{close} + Shares_{QLD} \times Price_{QLD}^{close} + Cash$$

**4.2 计算净权益**

$$NetEquity = \max(0, V_{assets} - Debt_t - AccruedInterest_t)$$

**4.3 计算投资组合 Beta 系数**

Beta 反映相对于 QQQ 的有效杠杆程度：
- QQQ:  $\beta = 1.0$
- QLD: $\beta = 2.0$ (2倍杠杆)
- 现金: $\beta = 0.0$

加权 Beta（按净权益）：
$$\beta_p = \frac{Val_{QQQ} \times 1 + Val_{QLD} \times 2 + Val_{Cash} \times 0}{NetEquity}$$

若 $NetEquity \leq 0$，则 $\beta_p = 0$。

**4.4 记录历史数据**

保存 `PortfolioState` 快照：
```typescript
{
  date: dataRow.date,
  shares: { QQQ, QLD },
  cashBalance: Cash,
  debtBalance: Debt,
  accruedInterest: AccruedInterest,
  totalValue: NetEquity,
  ltv: LTV,
  beta: β_p,
  events: [... ], // 该月所有金融事件日志
  strategyMemory: {... } // 策略使用的内部状态
}
```

---

## 数学计算公式

### 5.1 性能指标

#### 复合年增长率 (CAGR)

$$CAGR = \left(\frac{V_{end}}{V_{start}}\right)^{\frac{1}{n}} - 1$$

其中：
- $V_{start}$ = 初始投资
- $V_{end}$ = 最终资产净值
- $n$ = 投资年数

**解释**:  表示平均每年的增长速率（假设收益完全再投资）。

**示例**: $100 → 121 in 2 年 = (121/100)^{1/2} - 1 = 10\%$

#### 内部收益率 (IRR)

使用 Newton-Raphson 迭代法求解：

$$NPV(r) = -InitialInv + \sum_{t=1}^{T} \frac{CashFlow_t}{(1+r)^t} = 0$$

其中现金流包含：
- $t=0$: 初始投资 (负值)
- $t \in [1,T)$: 定期贡献 (负值)
- $t=T$: 最终资产 (正值)

迭代更新：
$$r_{n+1} = r_n - \frac{NPV(r_n)}{NPV'(r_n)}$$

最终 IRR = $(1 + r_{monthly})^{12} - 1$，转换为年化百分比。

#### Sharpe 比率

$$Sharpe = \frac{\bar{R}_a - R_f}{\sigma_a}$$

计算步骤：

1. 计算月度收益率序列：
   $$r_t = \frac{V_t - V_{t-1}}{V_{t-1}}$$

2. 计算月度平均收益与波动率：
   $$\bar{r}_m = \frac{1}{n}\sum r_t$$
   $$\sigma_m = \sqrt{\frac{1}{n}\sum (r_t - \bar{r}_m)^2}$$

3. 年化：
   $$\bar{R}_a = \bar{r}_m \times 12$$
   $$\sigma_a = \sigma_m \times \sqrt{12}$$

4. 最终比率（假设无风险率为0）：
   $$Sharpe = \frac{\bar{R}_a}{\sigma_a}$$

**解释**: 单位风险下的超额收益。值越高越好（>1表示优秀）。

#### 最大回撤 (Maximum Drawdown)

$$MDD = \max_{t \in [0,T]} \frac{Peak_t - V_t}{Peak_t} \times 100\%$$

其中 $Peak_t = \max_{s \leq t} V_s$ 是到第 $t$ 个月的历史最高值。

**解释**: 从峰值到谷值的最大百分比下跌。

**示例**: 
```
价值序列: 100 → 150 (峰值) → 75 (谷值) → 120
MDD = (150 - 75) / 150 = 50%
```

#### Ulcer 指数 (疼痛指数)

$$UI = \sqrt{\frac{1}{n}\sum_{t=1}^{n} D_t^2}$$

其中 $D_t$ 是回撤百分比：
$$D_t = \frac{\max(Peak_t - V_t, 0)}{Peak_t} \times 100$$

**解释**: 衡量回撤的持续时间和幅度。对长期低迷敏感。

#### 最大恢复时间

从跌破新高点到重新创造新高的最长月份数。

**解释**: 衡量从损失中恢复所需的时间。

#### Calmar 比率

$$Calmar = \frac{CAGR}{MDD}$$

**解释**: 年化回报与最大回撤的比率，综合评估收益-风险效率。

---

### 5.2 实际价值 (通胀调整)

$$RealValue = \frac{NominalValue}{(1 + inflationRate/100)^{years}}$$

**用途**: 将名义收益转换为实际购买力。

---

## 投资策略详解

### 6.1 基础策略对比

| 策略 | 特点 | 适用场景 |
|------|------|---------|
| **NO_REBALANCE** | 简单DCA，无维护 | 被动投资，自动驾驶 |
| **REBALANCE** | 每年1月重置配置 | 目标风险管理 |
| **SMART** | 年底智能卖出/买入 | 动量交易+低吸 |
| **FLEXIBLE_1** | 防守型，优先现金缓冲 | 接近退休期 |
| **FLEXIBLE_2** | 激进型，现金充足后增加权益 | 积累期晚段 |

### 6.2 详细策略算法

#### 6.2.1 NO_REBALANCE (无再平衡)

**初始化** ($t=0$):
```
按初始权重分配初始资本
QQQ_shares = initialCapital * w_qqq / P_qqq
QLD_shares = initialCapital * w_qld / P_qld
cash = initialCapital * w_cash
```

**月度逻辑** ($t > 0$):
```
if 是贡献月份 {
  buy_qqq = contribution * w_contrib_qqq / P_qqq
  buy_qld = contribution * w_contrib_qld / P_qld
  add_cash = contribution * w_contrib_cash
  
  QQQ_shares += buy_qqq
  QLD_shares += buy_qld
  cash += add_cash
}
totalValue = QQQ_shares*P_qqq + QLD_shares*P_qld + cash
```

#### 6.2.2 REBALANCE (年度再平衡)

执行 NO_REBALANCE 逻辑，然后：

```
if 月份 == 1月 && 不是第一月 {
  // 重置到目标权重
  targetValue = totalValue
  QQQ_shares = targetValue * w_qqq / P_qqq
  QLD_shares = targetValue * w_qld / P_qld
  cash = targetValue * w_cash
}
```

#### 6.2.3 SMART (智能调整)

核心是**年度智能交易**：

```typescript
// 每年初始化追踪变量
if 新年 {
  startQLDVal = QLD_shares * P_qld
  yearInflow = 0
}

// 追踪全年QLD流入
if 贡献月 {
  yearInflow += contribution * w_contrib_qld
}

// 年底执行（12月）
if 月份 == 12月 {
  endQLDVal = QLD_shares * P_qld
  profit = endQLDVal - (startQLDVal + yearInflow)
  
  if profit > 0 {  // 牛市获利了结
    sellAmount = profit / 3
    QLD_shares -= sellAmount / P_qld
    cash += sellAmount
    action = "获利1/3"
  } else {          // 熊市低吸
    buyAmount = min(totalValue * 0.02, cash)
    QLD_shares += buyAmount / P_qld
    cash -= buyAmount
    action = "低吸2%"
  }
}
```

#### 6.2.4 FLEXIBLE_1 & FLEXIBLE_2 (灵活再平衡)

这两个策略优先维护**现金缓冲目标**：

$$B_{target} = annualExpense \times cashCoverageYears$$

**FLEXIBLE_1 (防守型)**:

```
if 现金 < 目标 {
  // 积极建立现金
  if 牛市(利润 > 0) {
    卖出利润的1/3 → 现金
  } else {
    卖出QQQ 2% → 买QLD (无现金转换)
  }
} else {
  // 现金充足，执行SMART逻辑
  执行 SMART 策略
}
```

**FLEXIBLE_2 (激进型)**:

```
if 现金 < 目标 {
  // 同 FLEXIBLE_1
} else {
  // 现金充足，反向操作增加权益
  if 牛市(利润 > 0) {
    卖出QLD利润 → 买QQQ (加强基础资产)
  } else {
    购买QLD (低吸，同SMART)
  }
}
```

---

## 杠杆与保证金机制

### 7.1 保证金账户模型

#### 借贷限额

根据有效担保品计算最大可借额度：

$$MaxBorrow = Collateral_{effective} - Debt_{current}$$

### 7.2 三种 LTV 计算基准

#### 基准1：总资产基础 (TOTAL_ASSETS)

$$LTV = \frac{Debt + AccruedInterest}{V_{assets}^{low}} \times 100\%$$

**特点**：
- 市场下跌时LTV迅速上升
- 更敏感的清算风险
- 适合风险敏感型投资者

#### 基准2：有效担保品基础 (COLLATERAL)

$$LTV = \frac{Debt + AccruedInterest}{\sum (Asset_i^{low} \times ratio_i)} \times 100\%$$

**特点**：
- 只考虑实际可用担保品
- 更严格的限制
- 适合保守投资

### 7.3 清算机制

```
if LTV > maxLTV {
  立即清算账户
  设置 破产日期 = 当前日期
  净值 = 0
  后续所有月份冻结
  记录事件:  "! !!  保证金不足 / 清算(LTV:  XX%) !! !"
}
```

### 7.4 生活支出与负债增长

**固定金额提取** (FIXED):
$$W_t = W_0 \times (1 + i_{inflation})^{\lfloor t/12 \rfloor}$$

**比例提取** (PERCENT):
$$W_t = V_{assets,t} \times (r_{withdraw}/100)$$

### 7.5 破产条件

账户在以下任何情况下被标记为破产：

1. **LTV 触发**:  $LTV > maxLTV$
2. **负现金**:  $Cash < -\epsilon$ (浮点容差)

---

## 风险指标

### 8.1 Beta 系数 (投资组合系统性风险)

$$\beta_p = \frac{Val_{QQQ} \times 1.0 + Val_{QLD} \times 2.0 + Val_{Cash} \times 0}{NetEquity}$$

**解释**：
- $\beta < 1$:  风险低于市场
- $\beta = 1$: 风险等于市场(QQQ)
- $\beta > 1$: 风险高于市场(杠杆)
- $\beta = 2$: 100% QLD配置

**示例**:
```
配置:  50% QQQ + 50% QLD + 0% 现金
净值: $100,000

β = (50000*1 + 50000*2 + 0*0) / 100000 = 150000/100000 = 1.5

含义:  相对QQQ，该组合风险高50%，预期波动率约为QQQ的1.5倍
```

### 8.2 集中度风险

QLD 的二阶导数导数特性：
- 市场上升 2% → QLD 上升 ~4%
- 市场下跌 2% → QLD 下跌 ~4%
- 波动率 × 2 → 复利侵蚀

### 8.3 流动性风险

现金充足度：
$$CashRatio = \frac{Cash}{AnnualExpense}$$

**安全目标**:  $CashRatio \geq 15$ (15年开支覆盖)

---

## 实现细节

### 9.1 数据类型与接口

**PortfolioState 快照**:
```typescript
interface PortfolioState {
  date: string                                 // "YYYY-MM-DD"
  shares: { QQQ: number; QLD: number }        // 股份数
  cashBalance: number                         // 现金余额
  debtBalance: number                         // 债务本金
  accruedInterest: number                     // 应计利息(简单/到期)
  totalValue: number                          // 净权益
  ltv: number                                 // LTV %
  beta: number                                // β_p
  events: FinancialEvent[]                    // 该月事件
  strategyMemory:  Record<string, unknown>     // 策略内部状态
}
```

**财务事件**:
```typescript
interface FinancialEvent {
  type: 'INTEREST_INC' | 'INTEREST_EXP' | 'DEBT_INC' |
        'TRADE' | 'DEPOSIT' | 'WITHDRAW' | 'INFO'
  amount?:  number         // 金额
  description:  string     // 描述
}
```

### 9.2 时间步长与日期处理

- **粒度**: 月度离散，每月计算一次
- **日期格式**: ISO 8601 (YYYY-MM-DD)
- **月份提取**: `date.substring(5, 7)` 获取 MM (01-12)

### 9.3 浮点数精度处理

- **现金余额检查**: $epsilon = 0.01$ (1美分)
- **LTV 计算**: 使用低价格保守评估
- **迭代精度**: Newton-Raphson 容差 $10^{-7}$

### 9.4 边界条件处理

| 条件 | 处理方式 |
|------|---------|
| 初始价值为0 | CAGR = 0，Sharpe = 0 |
| 价值始终上升 | 最大回撤 = 0 |
| 历史只有1个数据点 | Sharpe = 0，波动率 = 0 |
| 债务/利息为0 | LTV = 0，无清算风险 |
| 贡献周期超过模拟长度 | 无任何DCA交易 |

### 9.5 性能优化

- **时间复杂度**: $O(n)$ (单次遍历历史数据)
- **空间复杂度**: $O(n)$ (存储完整历史)
- **瓶颈**:  大型历史数据集的 IRR 计算 (Newton-Raphson 迭代)

---

## 附录

### A.  术语表

| 术语 | 中文 | 解释 |
|------|------|------|
| CAGR | 年化增长率 | 复合年增长率 |
| DCA | 定期定额 | Dollar Cost Averaging，定期投入 |
| IRR | 内部收益率 | 使NPV=0的折扣率 |
| LTV | 贷款价值比 | Loan-to-Value，债务占资产比 |
| QQQ | 纳指100 | Nasdaq-100 ETF |
| QLD | 2倍纳指 | 2x Leveraged Nasdaq-100 |
| Sharpe | 夏普比率 | 单位风险的超额收益 |
| UI | 疼痛指数 | Ulcer Index，回撤持续性度量 |

### B. 常见场景分析

#### 场景1：保守储蓄者
```
初始资本: $100,000
年度贡献: $10,000 (DCA)
配置: 80% QQQ, 20% 现金
杠杆: 禁用
策略: NO_REBALANCE

预期年化: 8-10% CAGR
最大回撤: 15-20%
Sharpe: 0.8-1.0
```

#### 场景2：积极增长期
```
初始资本: $50,000
年度贡献: $24,000
配置: 30% QQQ, 50% QLD, 20% 现金
杠杆:  启用 (maxLTV=80%)
策略: SMART

预期年化: 12-15% CAGR
最大回撤: 30-40%
Sharpe:  0.6-0.8
```

#### 场景3：带提取的退休
```
初始资本: $1,000,000
年度提取: $40,000 (4% 规则)
配置: 60% QQQ, 30% QLD, 10% 现金
杠杆:  启用 (maxLTV=70%)
策略: FLEXIBLE_1

预期成功率: 92% (不破产概率)
持续年限: 30+ 年
```

---

### C. 数据验证清单

运行回测前，确保：

- [ ] 市场数据日期连续（月度，无缺失）
- [ ] 价格数据有效（close > 0, low ≤ close）
- [ ] 初始资本 > 0
- [ ] 权重百分比合理 (0-100, 总和通常≤100)
- [ ] 贡献间隔 ≥ 1 (至少月度)
- [ ] 杠杆比率在 [0, 1] 范围
- [ ] 利率 ≥ 0 (非负)
- [ ] maxLTV 在有意义范围 (通常 50-150%)

---

## 总结

CLEC 回测引擎通过**月度离散模拟**、**三层利息模式**、**灵活的再平衡机制**和**实时风险监控**，为投资者提供了一个强大的投资场景分析工具。

**核心优势**：
✅ 精确的数学模型  
✅ 灵活的参数配置  
✅ 全面的风险指标  
✅ 实时的破产保护  
✅ 详细的事件追踪  

通过理解本说明书中的各项公式和逻辑，用户可以设计并验证符合个人目标的投资策略。

---

**版本历史**
- v1.0 (2025-12): 初版发布，包含完整的数学公式和策略说明

**维护者**:  CLEC Team  
**最后更新**: 2025-12-31