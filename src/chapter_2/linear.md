# 线性归因

## 定义

线性归因(Linear Attribution)将功劳平均分配给用户旅程中的所有触点。

## 原理

```
用户旅程: 搜索广告 → 社交媒体 → 邮件 → [转化]
归因结果: 搜索广告(33.3%) 社交媒体(33.3%) 邮件(33.3%)
```

每个触点获得的权重 = 1 / 触点总数

## 优点

1. **公平性**: 承认每个触点的贡献
2. **全局视角**: 考虑完整的客户旅程
3. **平衡考量**: 避免过度偏向某个阶段
4. **简单实施**: 计算逻辑简单

## 缺点

1. **忽略差异**: 不区分触点的实际重要性
2. **可能稀释**: 关键触点的价值被平均化
3. **不够精准**: 可能不符合实际转化机制
4. **激励不明**: 难以指导具体优化方向

## 适用场景

- 转化周期适中的业务
- 各触点都有价值的场景
- 作为多触点归因的起点
- 团队协作型的营销策略

## 实施示例

### SQL查询示例

```sql
WITH user_touchpoints AS (
    SELECT
        user_id,
        channel,
        revenue,
        COUNT(*) OVER (PARTITION BY user_id) as total_touchpoints
    FROM user_journey
    WHERE converted = TRUE
)
SELECT
    channel,
    COUNT(DISTINCT user_id) as user_count,
    SUM(revenue / total_touchpoints) as attributed_revenue,
    SUM(1.0 / total_touchpoints) as attributed_conversions
FROM user_touchpoints
GROUP BY channel
ORDER BY attributed_revenue DESC;
```

### Python示例

```python
import pandas as pd

def linear_attribution(journey_df):
    """
    计算线性归因

    Parameters:
    journey_df: DataFrame with columns [user_id, timestamp, channel, converted, revenue]
    """
    # 只保留转化用户
    converted_users = journey_df[journey_df['converted'] == True].copy()

    # 计算每个用户的触点总数
    touchpoint_counts = converted_users.groupby('user_id').size().reset_index(name='total_touchpoints')

    # 合并回原数据
    converted_users = converted_users.merge(touchpoint_counts, on='user_id')

    # 计算每个触点的权重
    converted_users['weight'] = 1.0 / converted_users['total_touchpoints']
    converted_users['attributed_revenue'] = converted_users['revenue'] * converted_users['weight']

    # 聚合结果
    attribution = converted_users.groupby('channel').agg({
        'user_id': 'nunique',
        'weight': 'sum',
        'attributed_revenue': 'sum'
    }).rename(columns={
        'user_id': 'unique_users',
        'weight': 'attributed_conversions'
    })

    return attribution

# 使用示例
# result = linear_attribution(journey_df)
# print(result)
```

## 变体: 加权线性归因

可以在线性基础上引入简单权重:

```python
def weighted_linear_attribution(journey_df, channel_weights):
    """
    加权线性归因

    Parameters:
    journey_df: 用户旅程数据
    channel_weights: dict, 各渠道的权重系数,如 {'search': 1.5, 'social': 1.0, 'email': 1.2}
    """
    converted_users = journey_df[journey_df['converted'] == True].copy()

    # 应用渠道权重
    converted_users['channel_weight'] = converted_users['channel'].map(channel_weights)

    # 计算每个用户的权重总和
    weight_sums = converted_users.groupby('user_id')['channel_weight'].sum().reset_index(name='total_weight')

    converted_users = converted_users.merge(weight_sums, on='user_id')

    # 计算归因
    converted_users['attribution'] = converted_users['channel_weight'] / converted_users['total_weight']
    converted_users['attributed_revenue'] = converted_users['revenue'] * converted_users['attribution']

    # 聚合
    attribution = converted_users.groupby('channel').agg({
        'user_id': 'nunique',
        'attribution': 'sum',
        'attributed_revenue': 'sum'
    })

    return attribution
```

## 最佳实践

1. **作为基准**: 线性归因适合作为多触点归因的基准模型
2. **对比分析**: 与其他模型结果对比,理解差异
3. **去重处理**: 同一渠道多次触点可能需要去重
4. **窗口设置**: 合理设置归因窗口,避免过长或过短

## 注意事项

- 简单但可能不准确,建议与更复杂的模型结合使用
- 适合作为探索性分析的起点
- 对于路径很长的用户旅程,可能稀释关键触点的价值
