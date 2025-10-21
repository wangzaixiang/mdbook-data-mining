# 时间衰减归因

## 定义

时间衰减归因(Time Decay Attribution)根据触点与转化的时间距离分配权重,越接近转化的触点获得越多的功劳。

## 原理

使用指数衰减函数计算权重:

```
权重 = e^(-λ × 时间距离)
```

其中λ是衰减系数,决定衰减速度。

### 示例

```
用户旅程(距转化天数):
- 搜索广告(30天前) → 权重: 10%
- 社交媒体(15天前) → 权重: 20%
- 邮件(5天前)      → 权重: 70%
```

## 优点

1. **时间敏感**: 反映触点的时效性
2. **符合直觉**: 最近的接触通常更重要
3. **平滑过渡**: 避免单触点模型的极端性
4. **可调节**: 通过衰减系数调整模型行为

## 缺点

1. **低估早期**: 可能忽视重要的早期触点
2. **参数依赖**: 衰减系数的选择影响结果
3. **品牌忽视**: 不利于长期品牌建设评估
4. **计算复杂**: 相比简单模型需要更多计算

## 衰减函数类型

### 1. 指数衰减(最常用)

```python
def exponential_decay(days_before_conversion, half_life=7):
    """
    指数衰减函数

    Parameters:
    days_before_conversion: 距离转化的天数
    half_life: 半衰期(天),权重降为50%所需的时间
    """
    import numpy as np
    lambda_val = np.log(2) / half_life
    return np.exp(-lambda_val * days_before_conversion)
```

### 2. 线性衰减

```python
def linear_decay(days_before_conversion, max_days=30):
    """
    线性衰减函数

    Parameters:
    days_before_conversion: 距离转化的天数
    max_days: 最大回溯天数
    """
    return max(0, 1 - days_before_conversion / max_days)
```

### 3. 多项式衰减

```python
def polynomial_decay(days_before_conversion, degree=2, max_days=30):
    """
    多项式衰减函数

    Parameters:
    days_before_conversion: 距离转化的天数
    degree: 多项式阶数
    max_days: 最大回溯天数
    """
    normalized = min(days_before_conversion / max_days, 1.0)
    return (1 - normalized) ** degree
```

## 实施示例

### SQL查询示例(Google Analytics风格)

```sql
WITH touchpoint_weights AS (
    SELECT
        user_id,
        channel,
        revenue,
        conversion_time,
        touchpoint_time,
        -- 计算时间差(天)
        DATEDIFF(conversion_time, touchpoint_time) as days_before,
        -- 指数衰减,半衰期7天
        EXP(-LN(2) * DATEDIFF(conversion_time, touchpoint_time) / 7.0) as weight
    FROM user_journey
    WHERE converted = TRUE
),
normalized_weights AS (
    SELECT
        user_id,
        channel,
        revenue,
        weight,
        -- 归一化权重
        weight / SUM(weight) OVER (PARTITION BY user_id) as normalized_weight
    FROM touchpoint_weights
)
SELECT
    channel,
    COUNT(DISTINCT user_id) as user_count,
    SUM(normalized_weight) as attributed_conversions,
    SUM(revenue * normalized_weight) as attributed_revenue
FROM normalized_weights
GROUP BY channel
ORDER BY attributed_revenue DESC;
```

### Python完整实现

```python
import pandas as pd
import numpy as np

class TimeDecayAttribution:
    def __init__(self, half_life_days=7, decay_type='exponential'):
        """
        时间衰减归因模型

        Parameters:
        half_life_days: 半衰期(天)
        decay_type: 衰减类型 ('exponential', 'linear', 'polynomial')
        """
        self.half_life = half_life_days
        self.decay_type = decay_type

    def calculate_weight(self, days_before):
        """计算衰减权重"""
        if self.decay_type == 'exponential':
            lambda_val = np.log(2) / self.half_life
            return np.exp(-lambda_val * days_before)
        elif self.decay_type == 'linear':
            return np.maximum(0, 1 - days_before / (self.half_life * 2))
        elif self.decay_type == 'polynomial':
            normalized = np.minimum(days_before / (self.half_life * 2), 1.0)
            return (1 - normalized) ** 2
        else:
            raise ValueError(f"Unknown decay type: {self.decay_type}")

    def attribute(self, journey_df):
        """
        执行时间衰减归因

        Parameters:
        journey_df: DataFrame with columns
            [user_id, timestamp, channel, converted, revenue, conversion_time]
        """
        # 只保留转化用户
        converted = journey_df[journey_df['converted'] == True].copy()

        # 计算时间差(天)
        converted['days_before'] = (
            pd.to_datetime(converted['conversion_time']) -
            pd.to_datetime(converted['timestamp'])
        ).dt.total_seconds() / (24 * 3600)

        # 计算原始权重
        converted['raw_weight'] = converted['days_before'].apply(self.calculate_weight)

        # 按用户归一化权重
        weight_sums = converted.groupby('user_id')['raw_weight'].sum()
        converted = converted.merge(
            weight_sums.rename('total_weight'),
            left_on='user_id',
            right_index=True
        )
        converted['normalized_weight'] = converted['raw_weight'] / converted['total_weight']

        # 计算归因收入
        converted['attributed_revenue'] = converted['revenue'] * converted['normalized_weight']

        # 聚合结果
        attribution = converted.groupby('channel').agg({
            'user_id': 'nunique',
            'normalized_weight': 'sum',
            'attributed_revenue': 'sum'
        }).rename(columns={
            'user_id': 'unique_users',
            'normalized_weight': 'attributed_conversions'
        })

        return attribution

# 使用示例
model = TimeDecayAttribution(half_life_days=7, decay_type='exponential')
result = model.attribute(journey_df)
```

## 半衰期选择指南

| 业务类型 | 建议半衰期 | 说明 |
|---------|----------|------|
| 快消电商 | 3-7天 | 决策周期短 |
| 标准电商 | 7-14天 | 中等决策周期 |
| SaaS产品 | 14-30天 | 较长考察期 |
| B2B销售 | 30-60天 | 长决策周期 |
| 奢侈品 | 30-90天 | 超长考虑期 |

## 可视化权重分布

```python
import matplotlib.pyplot as plt

def plot_decay_curve(half_life=7, max_days=30):
    """绘制衰减曲线"""
    days = np.arange(0, max_days + 1)
    lambda_val = np.log(2) / half_life
    weights = np.exp(-lambda_val * days)

    plt.figure(figsize=(10, 6))
    plt.plot(days, weights, linewidth=2)
    plt.xlabel('Days Before Conversion')
    plt.ylabel('Attribution Weight')
    plt.title(f'Time Decay Attribution (Half-life: {half_life} days)')
    plt.grid(True, alpha=0.3)
    plt.axhline(y=0.5, color='r', linestyle='--', label=f'Half-life ({half_life} days)')
    plt.legend()
    plt.show()
```

## 最佳实践

1. **根据业务调整**: 选择符合实际决策周期的半衰期
2. **敏感性分析**: 测试不同参数对结果的影响
3. **对比验证**: 与其他模型结果对比
4. **定期校准**: 根据业务变化调整参数

## 注意事项

- 衰减系数的选择很关键,建议基于数据分析确定
- 可能不适合有明确阶段性的用户旅程
- 对于品牌建设类活动可能低估价值
