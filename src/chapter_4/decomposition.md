# 成分分析

## 什么是成分分析

成分分析(Decomposition Analysis)是将一个复合指标分解为多个组成部分,以识别各部分对整体变化的贡献。这是归因分析中最直观和常用的方法之一。

## 核心原理

### 加法分解

将指标表示为各成分之和:
```
Total = Component₁ + Component₂ + ... + Componentₙ
```

### 乘法分解

将指标表示为各成分之积:
```
Total = Factor₁ × Factor₂ × ... × Factorₙ
```

## 常见应用场景

### 1. 收入分解

最常见的收入分解公式:

```
收入 = 流量 × 转化率 × 客单价
```

分析收入变化:
```
ΔRevenue = Δ(Traffic × CVR × AOV)
```

### 2. 时间序列分解

将时间序列分解为:
- **趋势(Trend)**: 长期变化方向
- **季节性(Seasonality)**: 周期性波动
- **周期性(Cycle)**: 非固定周期波动
- **随机性(Random)**: 不可预测的波动

```
Y(t) = Trend(t) + Seasonal(t) + Cycle(t) + Random(t)  # 加法模型
Y(t) = Trend(t) × Seasonal(t) × Cycle(t) × Random(t)  # 乘法模型
```

### 3. 增长分解

将增长分解为不同来源:
```
Total Growth = New Users + Retained Users + Resurrected Users - Churned Users
```

## 乘法分解方法

### 完全分解法

对于 `Metric = A × B × C`,当从 (A₀, B₀, C₀) 变化到 (A₁, B₁, C₁):

```
Total Change = Effect_A + Effect_B + Effect_C + Interaction Terms
```

这会产生交互项,通常有三种处理方式:

### 1. Laspeyres分解(基期权重)

使用基期值作为权重:
```
Effect_A = (A₁ - A₀) × B₀ × C₀
Effect_B = A₀ × (B₁ - B₀) × C₀
Effect_C = A₀ × B₀ × (C₁ - C₀)
```

### 2. Paasche分解(当期权重)

使用当期值作为权重:
```
Effect_A = (A₁ - A₀) × B₁ × C₁
Effect_B = A₁ × (B₁ - B₀) × C₁
Effect_C = A₁ × B₁ × (C₁ - C₀)
```

### 3. Logarithmic分解(对数分解)

对两边取对数:
```
ln(Metric) = ln(A) + ln(B) + ln(C)

Δln(Metric) ≈ Δ(Metric)/Metric = ΔA/A + ΔB/B + ΔC/C
```

这种方法将乘法关系转为加法,各成分贡献率直接相加为100%。

## Python实现

### 收入分解示例

```python
import pandas as pd
import numpy as np

class RevenueDecomposition:
    """收入成分分解"""

    def __init__(self, df, dimensions=['traffic', 'cvr', 'aov']):
        """
        Parameters:
        df: DataFrame with time series data
        dimensions: 收入组成维度
        """
        self.df = df
        self.dimensions = dimensions

    def multiplicative_decomposition(self, period_0, period_1):
        """
        乘法分解: Revenue = Traffic × CVR × AOV

        Parameters:
        period_0: 基期
        period_1: 当期
        """
        base = self.df.loc[period_0]
        current = self.df.loc[period_1]

        base_revenue = base['traffic'] * base['cvr'] * base['aov']
        current_revenue = current['traffic'] * current['cvr'] * current['aov']
        total_change = current_revenue - base_revenue

        # Laspeyres分解
        effects = {}
        effects['traffic'] = (current['traffic'] - base['traffic']) * base['cvr'] * base['aov']
        effects['cvr'] = base['traffic'] * (current['cvr'] - base['cvr']) * base['aov']
        effects['aov'] = base['traffic'] * base['cvr'] * (current['aov'] - base['aov'])

        # 交互项
        interaction = total_change - sum(effects.values())
        effects['interaction'] = interaction

        # 计算贡献率
        contributions = {k: v / total_change * 100 if total_change != 0 else 0
                        for k, v in effects.items()}

        return {
            'base_revenue': base_revenue,
            'current_revenue': current_revenue,
            'total_change': total_change,
            'absolute_effects': effects,
            'percentage_contributions': contributions
        }

    def logarithmic_decomposition(self, period_0, period_1):
        """对数分解法(更准确的处理交互项)"""
        base = self.df.loc[period_0]
        current = self.df.loc[period_1]

        # 计算各维度的增长率
        growth_rates = {}
        for dim in self.dimensions:
            if base[dim] != 0:
                growth_rates[dim] = (current[dim] - base[dim]) / base[dim]
            else:
                growth_rates[dim] = 0

        # 总增长率
        base_revenue = base['traffic'] * base['cvr'] * base['aov']
        current_revenue = current['traffic'] * current['cvr'] * current['aov']

        if base_revenue != 0:
            total_growth = (current_revenue - base_revenue) / base_revenue
        else:
            total_growth = 0

        # 对数分解:各成分贡献率
        log_contributions = {}
        total_log_change = np.log(current_revenue / base_revenue) if base_revenue > 0 else 0

        for dim in self.dimensions:
            if base[dim] > 0 and current[dim] > 0:
                log_change = np.log(current[dim] / base[dim])
                log_contributions[dim] = log_change / total_log_change if total_log_change != 0 else 0
            else:
                log_contributions[dim] = 0

        return {
            'total_growth_rate': total_growth,
            'dimension_growth_rates': growth_rates,
            'contribution_percentages': {k: v * 100 for k, v in log_contributions.items()}
        }

# 使用示例
data = pd.DataFrame({
    'period': ['2024-01', '2024-02'],
    'traffic': [100000, 120000],
    'cvr': [0.02, 0.025],
    'aov': [50, 48]
}).set_index('period')

decomp = RevenueDecomposition(data)

# 方法1: Laspeyres分解
result1 = decomp.multiplicative_decomposition('2024-01', '2024-02')
print("=== Laspeyres分解 ===")
print(f"基期收入: ${result1['base_revenue']:,.2f}")
print(f"当期收入: ${result1['current_revenue']:,.2f}")
print(f"总变化: ${result1['total_change']:,.2f}")
print("\\n各因素贡献:")
for factor, contribution in result1['percentage_contributions'].items():
    abs_effect = result1['absolute_effects'][factor]
    print(f"  {factor}: ${abs_effect:,.2f} ({contribution:.1f}%)")

# 方法2: 对数分解
result2 = decomp.logarithmic_decomposition('2024-01', '2024-02')
print("\\n=== 对数分解 ===")
print(f"总增长率: {result2['total_growth_rate']:.2%}")
print("\\n各因素贡献率:")
for factor, rate in result2['dimension_growth_rates'].items():
    contribution = result2['contribution_percentages'][factor]
    print(f"  {factor}: 增长{rate:.2%}, 贡献{contribution:.1f}%")
```

### 时间序列分解

```python
from statsmodels.tsa.seasonal import seasonal_decompose
import matplotlib.pyplot as plt

def time_series_decomposition(data, period=12, model='additive'):
    """
    时间序列分解

    Parameters:
    data: 时间序列数据
    period: 季节周期
    model: 'additive' 或 'multiplicative'
    """
    # 执行分解
    result = seasonal_decompose(data, model=model, period=period)

    # 可视化
    fig, axes = plt.subplots(4, 1, figsize=(12, 10))

    data.plot(ax=axes[0], title='Original')
    result.trend.plot(ax=axes[1], title='Trend')
    result.seasonal.plot(ax=axes[2], title='Seasonal')
    result.resid.plot(ax=axes[3], title='Residual')

    plt.tight_layout()
    plt.show()

    return result

# 使用示例
# ts_data = pd.Series(..., index=pd.date_range(...))
# decomposition = time_series_decomposition(ts_data, period=7)  # 周周期
```

## Mix-Rate-Volume分解

在业务分析中常用的三因素分解:

```python
def mix_rate_volume_decomposition(df, base_period, current_period,
                                   category_col, volume_col, rate_col):
    """
    Mix-Rate-Volume分解

    例如销售额 = Sum(产品销量 × 产品价格)
    分解为:
    - Volume效应: 总销量变化
    - Mix效应: 产品结构变化
    - Rate效应: 价格变化
    """
    base = df[df['period'] == base_period].copy()
    current = df[df['period'] == current_period].copy()

    # 计算基期和当期的总值
    base['value'] = base[volume_col] * base[rate_col]
    current['value'] = current[volume_col] * current[rate_col]

    base_total = base['value'].sum()
    current_total = current['value'].sum()
    total_change = current_total - base_total

    # 合并数据
    merged = pd.merge(
        base[[category_col, volume_col, rate_col, 'value']],
        current[[category_col, volume_col, rate_col, 'value']],
        on=category_col,
        suffixes=('_base', '_current'),
        how='outer'
    ).fillna(0)

    # Volume效应
    base_total_volume = merged[volume_col + '_base'].sum()
    current_total_volume = merged[volume_col + '_current'].sum()

    if base_total_volume > 0:
        volume_effect = (current_total_volume / base_total_volume - 1) * base_total
    else:
        volume_effect = 0

    # Mix效应
    merged['base_mix'] = merged[volume_col + '_base'] / base_total_volume if base_total_volume > 0 else 0
    merged['current_mix'] = merged[volume_col + '_current'] / current_total_volume if current_total_volume > 0 else 0

    mix_effect = sum(
        (merged['current_mix'] - merged['base_mix']) *
        merged[rate_col + '_base'] *
        current_total_volume
    )

    # Rate效应
    rate_effect = sum(
        (merged[rate_col + '_current'] - merged[rate_col + '_base']) *
        merged[volume_col + '_current']
    )

    return {
        'total_change': total_change,
        'volume_effect': volume_effect,
        'mix_effect': mix_effect,
        'rate_effect': rate_effect,
        'volume_pct': volume_effect / total_change * 100 if total_change != 0 else 0,
        'mix_pct': mix_effect / total_change * 100 if total_change != 0 else 0,
        'rate_pct': rate_effect / total_change * 100 if total_change != 0 else 0
    }
```

## 最佳实践

1. **选择合适的分解方法**
   - 加法关系用加法分解
   - 乘法关系考虑对数分解(避免交互项问题)

2. **验证完整性**
   - 确保所有成分之和/积等于总体
   - 检查是否有遗漏的因素

3. **时间粒度**
   - 选择合适的对比期间(同比/环比)
   - 考虑季节性影响

4. **可视化呈现**
   - 使用瀑布图展示各成分贡献
   - 时间序列图展示趋势变化

5. **业务解释**
   - 不仅计算数字,更要解释原因
   - 连接分析结果与业务行动

## 扩展阅读

- 瀑布图(Waterfall Chart)可视化
- 帕累托分析(Pareto Analysis)
- 结构方程模型(SEM)
