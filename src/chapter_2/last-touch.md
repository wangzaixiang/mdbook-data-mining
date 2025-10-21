# 最后触点归因

## 定义

最后触点归因(Last Touch Attribution)将100%的功劳归给转化前的最后一个触点。

## 原理

```
用户旅程: 搜索广告 → 社交媒体 → 邮件 → [转化]
归因结果: 搜索广告(0%) 社交媒体(0%) 邮件(100%)
```

## 优点

1. **简单直观**: 容易理解和解释
2. **易于实施**: 技术要求低
3. **关注转化**: 重视直接促成转化的触点
4. **快速决策**: 无需复杂计算

## 缺点

1. **忽略早期触点**: 认知阶段的努力被忽视
2. **可能误导**: 过度投资"收割型"渠道
3. **不适合长周期**: 复杂购买决策难以准确归因
4. **鼓励短期行为**: 可能牺牲品牌建设

## 适用场景

- 转化周期短的业务(如电商促销)
- 以转化为核心KPI的场景
- 数据追踪能力有限的情况
- 需要快速决策的环境

## 实施示例

### SQL查询示例

```sql
SELECT
    last_touchpoint,
    COUNT(DISTINCT user_id) as conversions,
    SUM(revenue) as total_revenue
FROM (
    SELECT
        user_id,
        revenue,
        LAST_VALUE(channel) OVER (
            PARTITION BY user_id
            ORDER BY timestamp
            ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
        ) as last_touchpoint
    FROM user_journey
    WHERE converted = TRUE
) t
GROUP BY last_touchpoint
ORDER BY conversions DESC;
```

### Python示例

```python
import pandas as pd

def last_touch_attribution(journey_df):
    """
    计算最后触点归因

    Parameters:
    journey_df: DataFrame with columns [user_id, timestamp, channel, converted, revenue]
    """
    # 只保留转化用户
    converted_users = journey_df[journey_df['converted'] == True]

    # 按用户和时间排序,取最后一个触点
    last_touch = converted_users.sort_values(['user_id', 'timestamp']) \
        .groupby('user_id') \
        .last() \
        .reset_index()

    # 聚合结果
    attribution = last_touch.groupby('channel').agg({
        'user_id': 'count',
        'revenue': 'sum'
    }).rename(columns={'user_id': 'conversions'})

    return attribution
```

## 注意事项

- 适合作为基准模型,但不应单独使用
- 可能低估品牌广告和内容营销的价值
- 建议与其他模型结合使用,进行对比分析
