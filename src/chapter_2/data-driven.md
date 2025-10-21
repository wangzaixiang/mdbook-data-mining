# 数据驱动归因

## 定义

数据驱动归因(Data-Driven Attribution, DDA),也称算法归因或机器学习归因,通过分析实际转化数据,自动学习各触点的真实贡献,而非使用预设的规则。

## 核心思想

基于对照组分析,比较包含和不包含特定触点的用户路径,评估该触点对转化的实际影响。

```
有触点A的路径转化率: 5%
无触点A的路径转化率: 2%
→ 触点A的增量贡献: 3%
```

## 主要方法

### 1. 马尔可夫链模型

详见专门章节 [马尔可夫链模型](../chapter_4/markov-chain.md)

基本原理:
- 将用户旅程建模为状态转移过程
- 计算移除某个触点对转化概率的影响
- 根据影响大小分配权重

### 2. Shapley值方法

详见专门章节 [Shapley值方法](../chapter_4/shapley-value.md)

基本原理:
- 来自博弈论的公平分配方法
- 考虑所有可能的触点组合
- 计算每个触点的边际贡献

### 3. 逻辑回归

逻辑回归通过统计建模,评估各渠道对转化的影响程度。

#### 核心思路

将用户旅程转换为特征向量,用逻辑回归预测转化概率:
```
P(转化) = sigmoid(β₀ + β₁×has_search + β₂×has_social + β₃×has_email + ...)
```

其中系数 β 反映了各渠道对转化的影响大小。

#### 数据示例

假设我们有如下用户旅程数据:

**原始数据 (journey_df)**:
```
user_id | timestamp  | channel | converted
--------|------------|---------|----------
user_1  | 2024-01-01 | search  | False
user_1  | 2024-01-03 | social  | False
user_1  | 2024-01-05 | email   | True
user_2  | 2024-01-02 | social  | False
user_2  | 2024-01-04 | email   | True
user_3  | 2024-01-01 | search  | False
user_3  | 2024-01-02 | direct  | False
user_4  | 2024-01-03 | social  | False
user_5  | 2024-01-01 | search  | False
user_5  | 2024-01-06 | email   | True
```

#### 特征工程转换

代码将每个用户的旅程转换为特征向量:

**转换后的特征数据 (user_features)**:
```
user_id | has_search | has_social | has_email | has_direct | converted
--------|------------|------------|-----------|------------|----------
user_1  |     1      |     1      |     1     |     0      |    1
user_2  |     0      |     1      |     1     |     0      |    1
user_3  |     1      |     0      |     0     |     1      |    0
user_4  |     0      |     1      |     0     |     0      |    0
user_5  |     1      |     0      |     1     |     0      |    1
```

#### X 和 y 的含义

**X (特征矩阵)** - 每个用户接触过哪些渠道:
```python
X = user_features.drop('converted', axis=1)

# 结果:
   has_search  has_social  has_email  has_direct
0           1           1          1           0
1           0           1          1           0
2           1           0          0           1
3           0           1          0           0
4           1           0          1           0
```

**y (目标变量)** - 用户是否转化:
```python
y = user_features['converted']

# 结果:
0    1  # user_1 转化了
1    1  # user_2 转化了
2    0  # user_3 没转化
3    0  # user_4 没转化
4    1  # user_5 转化了
```

#### 模型训练与解释

逻辑回归学习到的系数示例:
```
渠道         系数(β)    解释
has_search   0.5      接触搜索渠道,转化对数几率增加0.5
has_social  -0.2      社交渠道对转化影响较小甚至负面
has_email    1.8      邮件渠道对转化影响最大
has_direct  -0.3      直接访问对转化影响较小
```

系数越大(绝对值),说明该渠道对转化的影响越大。

#### 完整实现代码

```python
import pandas as pd
import numpy as np
from sklearn.linear_model import LogisticRegression

def logistic_regression_attribution(journey_df):
    """
    使用逻辑回归进行归因

    Parameters:
    journey_df: DataFrame with columns [user_id, timestamp, channel, converted]

    Returns:
    attribution_scores: DataFrame with channel importance scores
    """
    # 构造特征:每个渠道是否出现
    channels = journey_df['channel'].unique()
    user_features = pd.DataFrame()

    for channel in channels:
        # 对每个用户,检查是否接触过该渠道
        user_features[f'has_{channel}'] = (
            journey_df.groupby('user_id')['channel']
            .apply(lambda x: int(channel in x.values))
        )

    # 目标变量:用户是否转化(取最大值,因为可能有多条记录)
    user_features['converted'] = (
        journey_df.groupby('user_id')['converted'].max()
    )

    # 训练模型
    X = user_features.drop('converted', axis=1)  # 特征:渠道出现情况
    y = user_features['converted']                # 目标:是否转化

    model = LogisticRegression()
    model.fit(X, y)

    # 系数代表各渠道的重要性
    # 正系数:促进转化
    # 负系数:抑制转化(或相关性较弱)
    attribution_scores = pd.DataFrame({
        'channel': [c.replace('has_', '') for c in X.columns],
        'coefficient': model.coef_[0],
        'importance': np.abs(model.coef_[0])  # 绝对值表示影响强度
    })

    return attribution_scores.sort_values('importance', ascending=False)

# 完整使用示例
if __name__ == '__main__':
    # 示例数据
    journey_data = pd.DataFrame({
        'user_id': ['user_1', 'user_1', 'user_1',
                    'user_2', 'user_2',
                    'user_3', 'user_3',
                    'user_4',
                    'user_5', 'user_5'],
        'timestamp': pd.to_datetime([
            '2024-01-01', '2024-01-03', '2024-01-05',
            '2024-01-02', '2024-01-04',
            '2024-01-01', '2024-01-02',
            '2024-01-03',
            '2024-01-01', '2024-01-06'
        ]),
        'channel': ['search', 'social', 'email',
                   'social', 'email',
                   'search', 'direct',
                   'social',
                   'search', 'email'],
        'converted': [False, False, True,
                     False, True,
                     False, False,
                     False,
                     False, True]
    })

    # 执行归因分析
    scores = logistic_regression_attribution(journey_data)

    print("渠道归因重要性:")
    print(scores)

    # 输出示例:
    #   channel  coefficient  importance
    # 0   email         1.79        1.79
    # 1  search         0.51        0.51
    # 2  social        -0.18        0.18
    # 3  direct        -0.31        0.31
```

#### 优缺点

**优点**:
- 可解释性强:系数直接反映影响
- 考虑渠道组合效应
- 可以处理多个渠道同时存在的情况

**缺点**:
- 假设渠道独立影响(实际可能有交互)
- 不考虑触点顺序和时间
- 需要足够的转化样本

#### 改进方向

可以添加更多特征:
```python
# 添加交互特征
user_features['search_and_email'] = user_features['has_search'] * user_features['has_email']

# 添加触点数量
user_features['touchpoint_count'] = journey_df.groupby('user_id').size()

# 添加时间跨度
user_features['journey_days'] = (
    journey_df.groupby('user_id')['timestamp'].apply(lambda x: (x.max() - x.min()).days)
)
```

### 4. 生存分析

详见专门章节 [生存分析](../chapter_4/survival-analysis.md)

适用于分析时间相关的转化:
- 考虑转化时间
- 评估加速转化的因素
- Cox比例风险模型

## 优点

1. **客观性**: 基于实际数据,减少主观假设
2. **准确性**: 能发现隐藏的模式和关系
3. **适应性**: 自动适应业务变化
4. **可解释**: 提供数据支持的归因理由

## 缺点

1. **数据要求**: 需要大量高质量数据
2. **计算复杂**: 算法复杂,计算成本高
3. **黑箱性**: 某些模型难以解释
4. **延迟性**: 需要时间收集足够数据
5. **技术门槛**: 实施和维护需要专业技能

## 简化的数据驱动归因实现

```python
import pandas as pd
import numpy as np
from itertools import combinations

class SimpleDataDrivenAttribution:
    """简化的数据驱动归因 - 基于转化率提升"""

    def __init__(self, min_sample_size=100):
        self.min_sample_size = min_sample_size
        self.channel_impact = {}

    def calculate_conversion_lift(self, journey_df):
        """计算各渠道的转化率提升"""
        overall_cvr = journey_df.groupby('user_id')['converted'].max().mean()

        channels = journey_df['channel'].unique()
        channel_stats = {}

        for channel in channels:
            # 用户是否接触过该渠道
            user_channel = journey_df[journey_df['channel'] == channel]['user_id'].unique()

            # 接触该渠道的用户转化率
            with_channel = journey_df[
                journey_df['user_id'].isin(user_channel)
            ].groupby('user_id')['converted'].max()

            # 未接触该渠道的用户转化率
            without_channel = journey_df[
                ~journey_df['user_id'].isin(user_channel)
            ].groupby('user_id')['converted'].max()

            if len(with_channel) >= self.min_sample_size:
                cvr_with = with_channel.mean()
                cvr_without = without_channel.mean() if len(without_channel) > 0 else overall_cvr

                # 转化率提升
                lift = cvr_with - cvr_without
                relative_lift = (cvr_with / cvr_without - 1) if cvr_without > 0 else 0

                channel_stats[channel] = {
                    'cvr_with': cvr_with,
                    'cvr_without': cvr_without,
                    'absolute_lift': lift,
                    'relative_lift': relative_lift,
                    'sample_size': len(with_channel)
                }

        return pd.DataFrame(channel_stats).T

    def attribute(self, journey_df):
        """执行归因"""
        # 计算各渠道影响力
        impact_df = self.calculate_conversion_lift(journey_df)

        # 使用相对提升作为权重基础
        impact_df['raw_weight'] = impact_df['relative_lift'].clip(lower=0)

        # 按用户路径分配权重
        converted = journey_df[journey_df['converted'] == True].copy()

        # 获取每个用户的渠道权重
        user_weights = []
        for user_id in converted['user_id'].unique():
            user_channels = converted[converted['user_id'] == user_id]['channel'].unique()
            user_revenue = converted[converted['user_id'] == user_id]['revenue'].iloc[0]

            # 获取这些渠道的权重
            weights = impact_df.loc[user_channels, 'raw_weight'].values
            total_weight = weights.sum()

            if total_weight > 0:
                normalized_weights = weights / total_weight
            else:
                normalized_weights = np.ones(len(weights)) / len(weights)

            for channel, weight in zip(user_channels, normalized_weights):
                user_weights.append({
                    'user_id': user_id,
                    'channel': channel,
                    'weight': weight,
                    'attributed_revenue': user_revenue * weight
                })

        weights_df = pd.DataFrame(user_weights)

        # 聚合
        attribution = weights_df.groupby('channel').agg({
            'user_id': 'nunique',
            'weight': 'sum',
            'attributed_revenue': 'sum'
        }).rename(columns={
            'user_id': 'unique_users',
            'weight': 'attributed_conversions'
        })

        return attribution, impact_df

# 使用示例
model = SimpleDataDrivenAttribution(min_sample_size=50)
attribution, impact = model.attribute(journey_df)

print("归因结果:")
print(attribution)
print("\n渠道影响力:")
print(impact)
```

## Google Analytics 4 的数据驱动归因

GA4使用的数据驱动归因方法:

1. **对比路径**: 比较包含和不包含特定渠道的路径
2. **增量计算**: 计算每个渠道带来的增量转化
3. **归一化**: 将增量转化分配为归因权重
4. **机器学习**: 使用更复杂的模型识别模式

## 数据要求

要有效实施数据驱动归因,需要:

| 要求 | 最低标准 | 推荐标准 |
|------|---------|---------|
| 转化数量 | 每月300+ | 每月1000+ |
| 路径数量 | 每渠道100+ | 每渠道500+ |
| 数据周期 | 3个月 | 6个月以上 |
| 渠道数量 | 3+ | 5-10个 |
| 数据质量 | 完整追踪 | 跨设备追踪 |

## 最佳实践

1. **充分数据**: 确保有足够的转化数据
2. **数据质量**: 保证追踪准确性和完整性
3. **对比验证**: 与规则模型对比,验证合理性
4. **持续优化**: 定期重新训练模型
5. **可解释性**: 保留模型可解释性,便于业务理解
6. **增量测试**: 通过实验验证归因结果

## 选择建议

| 条件 | 建议 |
|------|------|
| 数据充足,技术能力强 | 使用数据驱动归因 |
| 数据有限,快速启动 | 从规则模型开始 |
| 过渡阶段 | 规则模型 + 简化数据驱动 |
| 持续优化 | 多模型对比,逐步过渡 |

## 注意事项

- 需要持续的数据收集和模型训练
- 模型结果应该定期审查和验证
- 不要过度依赖单一模型,建议多模型对比
- 注意数据偏差和样本选择偏差的影响
