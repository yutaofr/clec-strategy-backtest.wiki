# 📊 CLEC 策略回测引擎说明书

## 目录
1. [引言](#引言)
2. [系统架构](#系统架构)
3. [数据定义](#数据定义)
4. [核心计算逻辑](#核心计算逻辑)
5. [投资策略](#投资策略)
6. [风险管理与杠杆机制](#风险管理与杠杆机制)
7. [性能指标](#性能指标)

---

## 引言

**CLEC 策略回测引擎** 是一个专业级的投资组合模拟与优化平台，专门用于分析基于 **纳斯达克100指数（QQQ）** 和 **2倍杠杆纳斯达克100（QLD）** 的长期投资策略。该引擎支持复杂的现金流管理、杠杆融资、多种投资策略以及全面的风险评估。

### 核心特性
- ✅ 离散月度时间步进模拟
- ✅ 三种债务利息服务模式（月付、到期、资本化）
- ✅ 灵活的杠杆配置与保证金追缴机制
- ✅ 五种投资策略（无再平衡、年度再平衡、智能调整、灵活1、灵活2）
- ✅ 详细的财务事件追踪与账务记录

---

## 系统架构

### 2.1 回测管道（Pipeline）流程

每个月度迭代严格按照以下顺序执行 **4 个阶段**：

```
┌─────────────────┐
│  1. 银行业务阶段  │ → 现金利息 + 债务利息服务
├─────────────────┤
│  2. 策略执行阶段  │ → DCA 定投 + 再平衡交易
├─────────────────┤
│  3. 杠杆处理阶段  │ → 生活支出提取 + LTV计算 + 破产检查
├─────────────────┤
│  4. 估值记录阶段  │ → 净资产 + Beta + 事件日志
└─────────────────┘
```

### 2.2 数据流

```
输入数据
  ├─ 市场数据 (MarketDataRow)
  │  ├─ 日期
  │  ├─ QQQ 收盘价、低价
  │  └─ QLD 收盘价、低价
  ├─ 资产配置 (AssetConfig)
  │  ├─ 初始资本
  │  ├─ 定投参数
  │  ├─ 目标权重分配
  │  └─ 杠杆配置
  └─ 投资策略函数
       └─ 每月执行一次

     ↓ [模拟引擎处理]

输出结果
  ├─ 投资组合历史 (history)
  │  ├─ 每月份额、现金、债务
  │  ├─ 资产总值、净资产
  │  ├─ LTV 及 Beta
  │  └─ 财务事件日志
  └─ 性能指标
     ├─ CAGR、IRR
     ├─ Sharpe 比率、Ulcer 指数
     ├─ 最大回撤、恢复周期
     └─ 年度收益率
```

---

## 数据定义

### 3.1 市场数据 (MarketDataRow)

| 字段 | 类型 | 说明 |
|------|------|------|
| `date` | string | ISO 格式日期 (YYYY-MM-DD) |
| `qqqClose` | number | QQQ 月度收盘价（用于交易执行） |
| `qldClose` | number | QLD 月度收盘价（用于交易执行） |
| `qqqLow` | number | QQQ 月度最低价（用于保证金计算） |
| `qldLow` | number | QLD 月度最低价（用于保证金计算） |

> **说明**：收盘价用于购买股票，而最低价用于风险评估（保证金追缴）。这样可以防止"虚假流动性"风险。

### 3.2 资产配置 (AssetConfig)

```typescript
{
  // 初始投资
  initialCapital: number              // 初始资本金
  contributionAmount: number          // 每期定投金额
  contributionIntervalMonths: number  // 定投间隔 (1=月, 3=季, 12=年)
  yearlyContributionMonth: number     // 年度定投月份 (1-12)

  // 投资组合权重（初始配置）
  qqqWeight: number                   // QQQ 百分比 (0-100)
  qldWeight: number                   // QLD 百分比 (0-100)
  // 现金权重 = 100 - qqqWeight - qldWeight

  // 定投权重（周期性贡献）
  contributionQqqWeight: number       // 定投中 QQQ 百分比
  contributionQldWeight:  number       // 定投中 QLD 百分比

  // 现金管理
  cashYieldAnnual: number             // 现金年化收益率 (%)

  // 灵活再平衡（可选）
  annualExpenseAmount?:  number        // 年度生活支出 (默认 2% 初始资本)
  cashCoverageYears?: number          // 现金缓冲年数 (默认 15 年)

  // 杠杆配置
  leverage: LeverageConfig            // 见下节
}
```

### 3.3 杠杆配置 (LeverageConfig)

```typescript
{
  enabled: boolean                    // 是否启用杠杆
  interestRate: number                // 年化贷款利率 (%)
  
  // 质押比例 (0. 0 - 1.0)
  qqqPledgeRatio: number              // QQQ 质押比例 (默认 0.70)
  qldPledgeRatio: number              // QLD 质押比例 (默认 0.10)
  cashPledgeRatio: number             // 现金质押比例 (默认 0.95)
  
  // 风险控制
  maxLtv: number                      // 最大 LTV% (触发平仓线)
  
  // 提取方式
  withdrawType: 'PERCENT' | 'FIXED'   // 按比例 或 固定金额
  withdrawValue: number               // 提取数值
  inflationRate: number               // 固定提取的通胀调整率 (%)
  
  // 利息服务
  interestType: 'MONTHLY'             // 月付（从现金）
               | 'MATURITY'           // 到期支付（单利）
               | 'CAPITALIZED'        // 资本化（复利）
  
  // LTV 计算基准
  ltvBasis: 'TOTAL_ASSETS'            // 按总资产价值
           | 'COLLATERAL'             // 按有效质押物价值
}
```

### 3.4 投资组合状态 (PortfolioState)

```typescript
{
  date: string                        // 当前日期
  shares: {
    QQQ: number                       // QQQ 份额数
    QLD: number                       // QLD 份额数
  }
  cashBalance: number                 // 现金余额
  debtBalance: number                 // 债务余额（本金）
  accruedInterest: number             // 应计利息（未支付）
  totalValue: number                  // 净资产价值 (资产 - 债务 - 应计利息)
  ltv: number                         // 贷款价值比 (%)
  beta: number                        // 投资组合 Beta
  strategyMemory: {}                  // 策略内部状态（智能调整等）
  events: FinancialEvent[]            // 本月财务事件日志
}
```

---

## 核心计算逻辑

### 4.1 投资组合估值

#### 总资产价值 (TAV)

$$V_{assets} = (S_{qqq} \times P_{qqq}) + (S_{qld} \times P_{qld}) + Cash$$

其中：
- $S_{qqq}$：QQQ 份额数
- $P_{qqq}$：QQQ 价格
- $S_{qld}$：QLD 份额数
- $P_{qld}$：QLD 价格
- $Cash$：现金余额

#### 净资产（股东权益）

$$E = \max(0, V_{assets} - Debt - AccruedInterest)$$

**说明**：当资产不足以覆盖债务时，净资产为零（破产状态）。

### 4.2 现金与债务管理

#### A. 现金利息（银行业务阶段第1步）

**月化收益率**：
$$r_{cash,m} = \sqrt[12]{1 + \frac{r_{cash,annual}}{100}} - 1$$

**月度利息收入**：
$$Interest_{income} = Cash_t \times r_{cash,m}$$

该利息直接加入现金余额。

#### B. 债务利息（银行业务阶段第2步）

**月化贷款利率**：
$$r_{loan,m} = \sqrt[12]{1 + \frac{r_{loan,annual}}{100}} - 1$$

**月度应付利息**：
$$I_t = Debt_t \times r_{loan,m}$$

根据利息服务类型，有三种处理方式：

##### 模式 1：资本化（复利）- CAPITALIZED

月度利息直接加入本金：
$$Debt_{t+1} = Debt_t + I_t$$
$$Cash_{t+1} = Cash_t$$
$$AccruedInterest_{t+1} = AccruedInterest_t$$

**影响**：债务快速增长，形成复利效应。

**应用场景**：激进策略或短期融资

##### 模式 2：月付（现金支付）- MONTHLY

尝试从现金中支付，不足部分资本化：

$$Paid\_by\_Cash_t = \min(Cash_t, I_t)$$
$$Shortfall_t = \max(0, I_t - Paid\_by\_Cash_t)$$

$$Cash_{t+1} = Cash_t - Paid\_by\_Cash_t$$
$$Debt_{t+1} = Debt_t + Shortfall_t$$
$$AccruedInterest_{t+1} = AccruedInterest_t$$

**影响**：优先使用现金，减轻复利压力。

**应用场景**：流动性充足的情况

##### 模式 3：到期支付（单利）- MATURITY

利息在独立账户累积，本金保持不变：

$$AccruedInterest_{t+1} = AccruedInterest_t + I_t$$
$$Debt_{t+1} = Debt_t$$
$$Cash_{t+1} = Cash_t$$

**影响**：债务在到期前保持稳定，利息集中支付。

**应用场景**：固定期限贷款

### 4.3 策略执行阶段

#### DCA 定投逻辑

每个月检查是否为定投月份：

- **月度定投**（间隔=1）：每月执行
  $$isContribution = monthIndex \bmod 1 = 0$$

- **季度定投**（间隔=3）：每3个月执行
  $$isContribution = monthIndex \bmod 3 = 0$$

- **年度定投**（间隔=12）：特定月份执行
  $$isContribution = (currentMonth = yearlyContributionMonth)$$

**定投分配**：

若定投月份，按贡献权重分配定投金额：

$$\Delta S_{qqq} = \frac{contributionAmount \times w_{qqq,contrib}}{P_{qqq}}$$
$$\Delta S_{qld} = \frac{contributionAmount \times w_{qld,contrib}}{P_{qld}}$$
$$\Delta Cash = contributionAmount \times w_{cash,contrib}$$

其中 $w_{cash,contrib} = \max(0, 100\% - w_{qqq,contrib} - w_{qld,contrib})$

### 4.4 杠杆与生活支出阶段

#### 年度提取

仅在每年首次月份（或特定日期）执行：

**固定金额模式**：
$$W_t = W_0 \times (1 + i_{inflation})^{yearsElapsed}$$

**按比例模式**：
$$W_t = V_{assets,t} \times \frac{withdrawValue}{100}$$

提取金额通过增加债务来实现：
$$Debt_{t+1} = Debt_t + W_t$$

### 4.5 LTV 计算与保证金追缴

#### 有效质押物计算

使用低价（不是收盘价）进行保守估值：

$$Collateral = (S_{qqq} \times P_{qqq,low} \times r_{qqq}) + (S_{qld} \times P_{qld,low} \times r_{qld}) + (Cash \times r_{cash})$$

其中 $r_{qqq}, r_{qld}, r_{cash}$ 分别是各资产的质押比例。

#### LTV 定义

根据计算基准，LTV 有两种计算方式：

**基准 1：总资产价值**（TOTAL_ASSETS）

$$LTV = \frac{Debt + AccruedInterest}{V_{assets}} \times 100\%$$

**基准 2：有效质押物**（COLLATERAL）

$$LTV = \frac{Debt + AccruedInterest}{Collateral} \times 100\%$$

#### 破产触发条件

当 $LTV > maxLtv$ 时，账户被标记为破产：

$$isBankrupt = (LTV > maxLtv)$$

此时，投资组合净值清零，所有后续月份记录为 $totalValue = 0$。

---

## 投资策略

### 5.1 无再平衡策略 (NO_REBALANCE)

**逻辑**：
1. **初始月** ($t=0$)：按初始权重购买
2. **后续月** ($t>0$)：仅执行 DCA 定投，**不进行再平衡**

**数学表达**：

初始购买：
$$S_{qqq,0} = \frac{InitialCapital \times w_{qqq}}{P_{qqq,0}}$$
$$S_{qld,0} = \frac{InitialCapital \times w_{qld}}{P_{qld,0}}$$
$$Cash_0 = InitialCapital \times (1 - w_{qqq} - w_{qld})$$

后续定投仅追加份额，不调整比例。

**适用**：
- 相信长期趋势
- 最小化交易成本
- 被动投资者

### 5.2 年度再平衡策略 (REBALANCE)

**逻辑**：
1. 执行基础 DCA 定投
2. **每年1月**（非初始月）：将投资组合重新分配回目标权重

**再平衡公式**（1月触发）：

$$S_{qqq,rebal} = \frac{TotalValue_t \times w_{qqq}}{P_{qqq,t}}$$
$$S_{qld,rebal} = \frac{TotalValue_t \times w_{qld}}{P_{qld,t}}$$
$$Cash_{rebal} = TotalValue_t \times (1 - w_{qqq} - w_{qld})$$

**适用**：
- 主动风险管理
- 在市场高涨后锁定收益
- 规律性资产配置调整

### 5.3 智能调整策略 (SMART)

**逻辑**：在每年12月底，评估 QLD 全年收益，据此调整策略。

**年度利润计算**：

$$P_{qld,year} = Val_{qld,year-end} - (Val_{qld,year-start} + \sum Inflows_{qld,year})$$

其中 $Inflows_{qld,year}$ 是该年所有 QLD 定投的累积金额。

#### 牛市情况（$P_{qld,year} > 0$）

收获 1/3 的利润，转移到现金：

$$SharestoSell = \frac{P_{qld,year} / 3}{P_{qld,t}}$$
$$S_{qld,new} = S_{qld,prev} - SharestoSell$$
$$Cash_{new} = Cash_{prev} + (SharestoSell \times P_{qld,t})$$

**含义**：在上涨时卖出部分，锁定利润。

#### 熊市情况（$P_{qld,year} \leq 0$）

利用现金购买 QLD，布局下一个机会：

$$BuyAmount = \min(2\% \times TotalValue_t, Cash_t)$$
$$SharesToBuy = \frac{BuyAmount}{P_{qld,t}}$$
$$S_{qld,new} = S_{qld,prev} + SharesToBuy$$
$$Cash_{new} = Cash_{prev} - BuyAmount$$

**含义**：在下跌时买入，趁低补仓。

**适用**：
- 动态的盈利/亏损响应
- 自动化的"高卖低买"
- 需要现金储备

### 5.4 灵活再平衡 - 防御型 (FLEXIBLE_1)

**核心思想**：优先维持 15 年生活支出的现金缓冲。

**目标现金**：
$$CashTarget = AnnualExpense \times CoverageYears$$

#### 现金不足情况（$Cash < CashTarget$）

**牛市**（$P_{qld,year} > 0$）：
- 卖出 1/3 QLD 利润，补充现金

**熊市**（$P_{qld,year} \leq 0$）：
- **资产互换**：从 QQQ 中卖出 2% 总资产价值，买入 QLD
- 目的：在不动用现金的前提下，趁低补仓

#### 现金充足情况（$Cash \geq CashTarget$）

切换到**智能调整**逻辑（同 5.3）

**适用**：
- 需要生活支出的投资者
- 保守型策略
- 平衡增长与安全

### 5.5 灵活再平衡 - 进攻型 (FLEXIBLE_2)

**核心思想**：在现金充足的前提下，更积极地获利。

#### 现金不足情况

同 FLEXIBLE_1（防御型）

#### 现金充足情况（$Cash \geq CashTarget$）

**牛市**（$P_{qld,year} > 0$）：
- **不同于 FLEXIBLE_1**：卖出 1/3 QLD 利润，用来**买入 QQQ**（而非保留现金）
- 目的：在确保安全缓冲后，用利润换取更稳定的 QQQ 敞口

**熊市**（$P_{qld,year} \leq 0$）：
- 同智能调整（用现金买 QLD）

**适用**：
- 需要生活支出但倾向增长的投资者
- 中等激进策略

---

## 性能指标

### 6.1 收益类指标

#### 复合年均增长率 (CAGR)

$$CAGR = \left(\frac{V_{end}}{V_{start}}\right)^{\frac{1}{n}} - 1$$

其中 $n$ 为投资年数。

**示例**：初始 $100,000，10 年后 $300,000
$$CAGR = (3. 0)^{0.1} - 1 \approx 11.6\%$$

#### 内部收益率 (IRR)

IRR 是使 NPV（净现值）为零的贴现率，通过牛顿-拉夫逊法求解：

$$NPV(r) = -Initial + \sum_{t=1}^{n} \frac{CF_t}{(1+r)^t} = 0$$

其中 $CF_t$ 包括所有定投和最终资产值。

**说明**：IRR 考虑了现金流时间，比 CAGR 更精确。

#### 年度收益率

分年计算回报率：

$$R_{year} = \frac{V_{end,year} - V_{start,year}}{V_{start,year}} \times 100\%$$

### 6.2 风险类指标

#### 最大回撤 (Maximum Drawdown, MDD)

$$MDD = \max_{t} \left(\frac{Peak_t - V_t}{Peak_t}\right) \times 100\%$$

其中 $Peak_t$ 是 $t$ 时刻之前的最高资产值。

**示例**：资产从 $100,000 跌到 $60,000
$$MDD = \frac{100,000 - 60,000}{100,000} = 40\%$$

#### Sharpe 比率

$$Sharpe = \frac{R_{annual} - R_{rf}}{\sigma_{annual}}$$

其中：
- $R_{annual}$ 是年化收益率
- $R_{rf}$ 是无风险收益率（通常 0 或现金收益）
- $\sigma_{annual}$ 是年化收益波动率

**计算步骤**：
1. 计算月度收益率：$r_t = \frac{V_t - V_{t-1}}{V_{t-1}}$
2. 计算月均值和标准差：$\mu_m, \sigma_m$
3. 年化：$R_{annual} = \mu_m \times 12$，$\sigma_{annual} = \sigma_m \times \sqrt{12}$
4. Sharpe 比率 $= \frac{R_{annual} - R_{rf}}{\sigma_{annual}}$

**理解**：数值越高，风险调整后的回报越好。

#### Ulcer 指数（痛苦指数）

$$UI = \sqrt{\frac{\sum_{t=1}^{n} D_t^2}{n}}$$

其中 $D_t$ 是第 $t$ 期的回撤百分比。

**特点**：
- 强调持续的小回撤（更"痛苦"）
- 比 MDD 更能反映真实风险体验

#### 恢复周期

$$RecoveryTime = \max(\text{连续低于前期高点的月数})$$

**含义**：从最高点恢复到新高需要的月数。

#### 投资组合 Beta

$$\beta_p = \frac{(Val_{qqq} \times \beta_{qqq}) + (Val_{qld} \times \beta_{qld})}{NetEquity}$$

其中 $\beta_{qqq} = 1, \beta_{qld} = 2$（QLD 是 2 倍杠杆）

**理解**：
- Beta = 1：与 QQQ 同步
- Beta > 1：波动性大于 QQQ（杠杆放大）
- Beta < 1：波动性小于 QQQ（现金减缓）

### 6.3 综合风险评级

| 指标 | 保守 | 标准 | 激进 | 极高 |
|------|------|------|------|------|
| 最大回撤 | < 10% | 10%-20% | 20%-40% | > 40% |
| LTV | < 30% | 30%-60% | 60%-80% | > 80% |
| 现金缓冲 | > 20% | 10%-20% | 5%-10% | < 5% |

---

## 财务事件日志

系统记录每月发生的所有交易，便于审计和分析：

```typescript
type FinancialEvent = {
  type: 'INTEREST_INC'   // 利息收入
       | 'INTEREST_EXP'   // 利息支出
       | 'DEBT_INC'       // 债务增加
       | 'TRADE'          // 股票交易
       | 'DEPOSIT'        // 定投存入
       | 'WITHDRAW'       // 生活支出
       | 'INFO'           // 信息提示（如破产）
  amount?:  number
  description:  string
}
```

**示例日志**：
```
日期: 2024-01-15
  ├─ INTEREST_INC: 现金利息 +$50
  ├─ INTEREST_EXP: 贷款利息 -$100
  ├─ DEPOSIT: 月度定投 +$1,000
  ├─ TRADE: 再平衡 - 卖出 QLD 100 股
  └─ DEBT_INC: 利息资本化 +$50
```

---

## 使用示例

### 场景：保守投资者的 30 年退休规划

**配置参数**：
```typescript
{
  initialCapital: 1000000,           // 初始 100 万
  contributionAmount:  5000,          // 月度定投 5000
  contributionIntervalMonths: 1,     // 每月执行
  qqqWeight: 60,                     // 60% QQQ
  qldWeight: 10,                     // 10% QLD
  // 现金权重 = 30%
  cashYieldAnnual: 3.5,              // 现金年化 3.5%
  leverage: {
    enabled: true,
    interestRate: 5.0,               // 贷款年化 5%
    qqqPledgeRatio: 0.7,
    qldPledgeRatio: 0.1,
    cashPledgeRatio: 0.95,
    maxLtv: 60,                      // 最大 LTV 60%
    withdrawType: 'FIXED',
    withdrawValue: 40000,            // 年支出 4 万
    inflationRate: 2.5,              // 通胀调整 2.5%
    interestType: 'MONTHLY',         // 月付利息
    ltvBasis: 'TOTAL_ASSETS'
  },
  annualExpenseAmount: 40000,
  cashCoverageYears: 15
}
```

**预期结果**：
- CAGR 6-8%（保守增长）
- 最大回撤 < 15%（可控风险）
- 30 年后资产 300-400 万（满足养老需求）

---

## 总结

CLEC 回测引擎通过 **离散时间步、多层次计算** 的设计，提供了一套完整的投资模拟框架。其灵活的参数配置和多种策略，适合从保守个人投资者到激进对冲基金的各类使用场景。

关键优势：
1. **精细的现金流控制**：月度级别的定投、利息、支出管理
2. **多维风险评估**：LTV、Beta、Sharpe 比率等综合指标
3. **策略多样性**：从被动到主动的五种投资策略
4. **完整的财务审计**：事件日志追踪每一笔交易

---

**文档版本**：v1.0  
**最后更新**：2025-12-31  
**作者**：业务架构分析师
