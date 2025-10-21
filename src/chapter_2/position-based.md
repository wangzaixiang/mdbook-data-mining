# 位置型归因(U型归因)

## 定义

位置型归因(Position-Based Attribution),也称U型归因或浴缸型归因,给予首次触点和最后触点更高的权重,其余触点平分剩余权重。

## 原理

典型的权重分配(40-20-40模式):
- 首次触点: 40%
- 最后触点: 40%
- 中间触点: 平分剩余20%

```
用户旅程: A → B → C → D → [转化]
归因结果: A(40%) B(10%) C(10%) D(40%)
```

## 优点

1. **平衡视角**: 同时重视获客和转化
2. **符合实践**: 反映营销漏斗的关键阶段
3. **灵活可调**: 可以调整首末触点的权重比例
4. **兼顾全局**: 也考虑中间培育过程

## 缺点

1. **中间触点价值**: 可能低估中间阶段的重要性
2. **主观性**: 权重分配比例的选择较主观
3. **路径差异**: 不同长度路径的处理不够精细
4. **固定模式**: 无法自适应不同业务场景

## 常见权重模式

### 1. 标准U型(40-20-40)
```python
def standard_u_shape(n_touchpoints):
    """标准U型: 首末各40%,中间平分20%"""
    if n_touchpoints == 1:
        return [1.0]
    elif n_touchpoints == 2:
        return [0.5, 0.5]
    else:
        middle_weight = 0.2 / (n_touchpoints - 2)
        weights = [0.4] + [middle_weight] * (n_touchpoints - 2) + [0.4]
        return weights
```

### 2. 强调型U型(50-0-50)
```python
def strong_u_shape(n_touchpoints):
    """强调首末: 首末各50%,中间0%"""
    if n_touchpoints == 1:
        return [1.0]
    elif n_touchpoints == 2:
        return [0.5, 0.5]
    else:
        weights = [0.5] + [0.0] * (n_touchpoints - 2) + [0.5]
        return weights
```

### 3. 平衡型U型(30-40-30)
```python
def balanced_u_shape(n_touchpoints):
    """平衡型: 首末各30%,中间平分40%"""
    if n_touchpoints == 1:
        return [1.0]
    elif n_touchpoints == 2:
        return [0.5, 0.5]
    else:
        middle_weight = 0.4 / (n_touchpoints - 2)
        weights = [0.3] + [middle_weight] * (n_touchpoints - 2) + [0.3]
        return weights
```

## 实施示例

### SQL查询示例

```sql
WITH user_touchpoints AS (
    SELECT
        user_id,
        channel,
        revenue,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY timestamp) as position,
        COUNT(*) OVER (PARTITION BY user_id) as total_positions
    FROM user_journey
    WHERE converted = TRUE
),
weighted_touchpoints AS (
    SELECT
        user_id,
        channel,
        revenue,
        position,
        total_positions,
        CASE
            -- 单触点:100%
            WHEN total_positions = 1 THEN 1.0
            -- 双触点:各50%
            WHEN total_positions = 2 THEN 0.5
            -- 多触点:首末40%,中间平分20%
            WHEN position = 1 THEN 0.4
            WHEN position = total_positions THEN 0.4
            ELSE 0.2 / (total_positions - 2)
        END as weight
    FROM user_touchpoints
)
SELECT
    channel,
    COUNT(DISTINCT user_id) as user_count,
    SUM(weight) as attributed_conversions,
    SUM(revenue * weight) as attributed_revenue
FROM weighted_touchpoints
GROUP BY channel
ORDER BY attributed_revenue DESC;
```

### Python完整实现

```python
import pandas as pd
import numpy as np

class PositionBasedAttribution:
    def __init__(self, first_weight=0.4, last_weight=0.4):
        """
        位置型归因模型

        Parameters:
        first_weight: 首次触点权重(默认0.4)
        last_weight: 最后触点权重(默认0.4)
        中间触点权重 = 1 - first_weight - last_weight
        """
        if first_weight + last_weight > 1.0:
            raise ValueError("first_weight + last_weight 不能超过 1.0")

        self.first_weight = first_weight
        self.last_weight = last_weight
        self.middle_weight = 1.0 - first_weight - last_weight

    def calculate_weights(self, n_touchpoints):
        """计算各位置的权重"""
        if n_touchpoints == 1:
            return np.array([1.0])
        elif n_touchpoints == 2:
            return np.array([0.5, 0.5])
        else:
            middle_each = self.middle_weight / (n_touchpoints - 2)
            weights = np.array(
                [self.first_weight] +
                [middle_each] * (n_touchpoints - 2) +
                [self.last_weight]
            )
            return weights

    def attribute(self, journey_df):
        """
        执行位置型归因

        Parameters:
        journey_df: DataFrame with columns [user_id, timestamp, channel, converted, revenue]
        """
        # 只保留转化用户
        converted = journey_df[journey_df['converted'] == True].copy()

        # 按用户和时间排序,添加位置信息
        converted = converted.sort_values(['user_id', 'timestamp'])
        converted['position'] = converted.groupby('user_id').cumcount() + 1
        converted['total_positions'] = converted.groupby('user_id')['user_id'].transform('count')

        # 计算权重
        def get_weight(row):
            weights = self.calculate_weights(row['total_positions'])
            return weights[row['position'] - 1]

        converted['weight'] = converted.apply(get_weight, axis=1)

        # 计算归因
        converted['attributed_revenue'] = converted['revenue'] * converted['weight']

        # 聚合结果
        attribution = converted.groupby('channel').agg({
            'user_id': 'nunique',
            'weight': 'sum',
            'attributed_revenue': 'sum'
        }).rename(columns={
            'user_id': 'unique_users',
            'weight': 'attributed_conversions'
        })

        return attribution

    def get_user_attribution(self, journey_df, user_id):
        """获取单个用户的归因详情"""
        user_data = journey_df[
            (journey_df['user_id'] == user_id) &
            (journey_df['converted'] == True)
        ].copy().sort_values('timestamp')

        n = len(user_data)
        if n == 0:
            return None

        weights = self.calculate_weights(n)
        user_data['weight'] = weights
        user_data['attributed_revenue'] = user_data['revenue'] * weights

        return user_data[['timestamp', 'channel', 'weight', 'attributed_revenue']]

# 使用示例
model = PositionBasedAttribution(first_weight=0.4, last_weight=0.4)
result = model.attribute(journey_df)

# 查看单个用户的归因
user_detail = model.get_user_attribution(journey_df, 'user_123')
```

## 变体: W型归因

W型归因在U型基础上,额外强调中间的关键转化点(如首次互动):

```python
class WShapeAttribution:
    """W型归因: 首次、关键互动、最后 各30%, 其余平分10%"""

    def calculate_weights(self, n_touchpoints, key_position=None):
        """
        Parameters:
        n_touchpoints: 触点总数
        key_position: 关键触点位置(如首次转化、关键互动等)
        """
        if n_touchpoints == 1:
            return np.array([1.0])
        elif n_touchpoints == 2:
            return np.array([0.5, 0.5])
        elif n_touchpoints == 3:
            return np.array([0.3, 0.4, 0.3])
        else:
            # 如果没有指定关键位置,默认使用中间位置
            if key_position is None:
                key_position = n_touchpoints // 2

            # 除了首、关键、末三个位置,其余平分10%
            remaining_positions = n_touchpoints - 3
            other_weight = 0.1 / remaining_positions if remaining_positions > 0 else 0

            weights = np.array([other_weight] * n_touchpoints)
            weights[0] = 0.3  # 首次
            weights[key_position] = 0.3  # 关键
            weights[-1] = 0.3  # 最后

            return weights
```

## 权重配置建议

| 业务场景 | 首次权重 | 最后权重 | 中间权重 | 说明 |
|---------|---------|---------|---------|------|
| 重视获客 | 50% | 30% | 20% | 强调新客获取 |
| 标准配置 | 40% | 40% | 20% | 平衡首末 |
| 重视转化 | 30% | 50% | 20% | 强调最终转化 |
| 重视培育 | 30% | 30% | 40% | 重视中间过程 |

## 最佳实践

1. **业务对齐**: 根据营销策略调整权重
2. **路径分析**: 分析典型用户路径确定关键触点
3. **A/B测试**: 不同权重配置的效果对比
4. **定期审视**: 随业务发展调整模型参数

## 注意事项

- 权重分配需要基于业务理解,避免过于主观
- 对于路径很短(1-2个触点)的情况需要特殊处理
- 可以考虑结合时间衰减等因素进行改进
- 建议与数据驱动模型对比验证
