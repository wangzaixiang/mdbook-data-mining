# 首次触点归因

## 定义

首次触点归因(First Touch Attribution)将100%的功劳归给用户旅程中的第一个触点。

## 原理

```
用户旅程: 搜索广告 → 社交媒体 → 邮件 → [转化]
归因结果: 搜索广告(100%) 社交媒体(0%) 邮件(0%)
```

## 优点

1. **重视获客**: 强调新用户获取的重要性
2. **简单易懂**: 逻辑清晰,易于沟通
3. **关注认知**: 重视品牌曝光和初次接触
4. **鼓励创新**: 激励探索新的获客渠道

## 缺点

1. **忽略培育**: 不重视后续的用户培育工作
2. **可能误导**: 过度投资"拉新型"渠道
3. **转化质量**: 不关注最终转化的有效性
4. **长尾效应**: 难以反映复杂的决策过程

## 适用场景

- 重视用户获取的增长阶段
- 品牌认知建设的评估
- 新产品/新市场推广
- 评估顶部漏斗渠道效果

## 实施示例

### SQL查询示例

```sql
SELECT
    first_touchpoint,
    COUNT(DISTINCT user_id) as conversions,
    SUM(revenue) as total_revenue
FROM (
    SELECT
        user_id,
        revenue,
        FIRST_VALUE(channel) OVER (
            PARTITION BY user_id
            ORDER BY timestamp
            ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
        ) as first_touchpoint
    FROM user_journey
    WHERE converted = TRUE
) t
GROUP BY first_touchpoint
ORDER BY conversions DESC;
```

### Python示例

```python
import pandas as pd

def first_touch_attribution(journey_df):
    """
    计算首次触点归因

    Parameters:
    journey_df: DataFrame with columns [user_id, timestamp, channel, converted, revenue]
    """
    # 只保留转化用户
    converted_users = journey_df[journey_df['converted'] == True]

    # 按用户和时间排序,取第一个触点
    first_touch = converted_users.sort_values(['user_id', 'timestamp']) \
        .groupby('user_id') \
        .first() \
        .reset_index()

    # 聚合结果
    attribution = first_touch.groupby('channel').agg({
        'user_id': 'count',
        'revenue': 'sum'
    }).rename(columns={'user_id': 'conversions'})

    return attribution
```

## 与最后触点的对比

| 维度 | 首次触点 | 最后触点 |
|------|---------|---------|
| 关注点 | 用户获取 | 转化促成 |
| 适用阶段 | 认知阶段 | 决策阶段 |
| 激励行为 | 拉新投入 | 转化优化 |
| 常见偏差 | 低估培育价值 | 低估获客成本 |

## 注意事项

- 需要准确识别"第一次"接触(新用户 vs 老用户)
- 考虑归因窗口的设置
- 可能高估品牌广告价值
- 建议与其他模型结合使用
