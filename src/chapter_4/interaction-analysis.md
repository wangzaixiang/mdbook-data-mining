# 组合因子分析与交互效应

## 什么是组合因子分析

组合因子分析（Combinatorial Factor Analysis）是指分析**多个因素组合**对结果的影响，特别关注因素之间的**交互效应**（Interaction Effect）。

### 核心概念

**交互效应**：两个或多个因素的组合对结果的影响，**不等于**各因素单独影响的简单相加。

```
例子：员工离职分析

客服部整体离职率: 25%
男性整体离职率: 18%

简单预期: 客服部男性 ≈ (25% + 18%) / 2 = 21.5%
实际情况: 客服部男性离职率 = 42%  ← 交互效应！

额外影响 = 42% - 21.5% = 20.5%
```

这说明"部门"和"性别"之间存在**正向交互作用**（协同效应）。

### 主效应 vs 交互效应

```
主效应（Main Effect）：
  单个因素对结果的独立影响

  例如：
  - 客服部相比其他部门，离职率高10%
  - 男性相比女性，离职率高5%

交互效应（Interaction Effect）：
  因素组合产生的额外影响

  例如：
  - 客服部的男性，在主效应基础上，额外增加20%离职率

总效应 = 主效应A + 主效应B + 交互效应AB
```

## 为什么需要组合分析

### 1. 单因素分析的局限

只看单一因素可能**误导决策**：

```
案例：营销渠道评估

单因素分析:
  渠道A转化率: 3.5%
  渠道B转化率: 2.8%
  结论: 渠道A更好 → 增加A的预算

但加入"用户类型"维度后:

              新用户    老用户
渠道A          5.2%     1.8%
渠道B          2.0%     4.5%

真实洞察:
  - 渠道A擅长获取新用户
  - 渠道B擅长激活老用户

正确策略:
  - 新用户获取 → 用渠道A
  - 老用户唤醒 → 用渠道B

如果只看整体，会错失渠道B的价值！
```

### 2. Simpson's Paradox（辛普森悖论）

整体趋势与分组趋势**完全相反**的现象。

```
经典案例：两家医院的治疗成功率

整体成功率:
  医院A: 85% (850/1000)
  医院B: 90% (900/1000)
  结论: 医院B更好？

按病情严重程度分组:

           轻症                  重症
医院A   95% (855/900)       40% (40/100)
医院B   87% (870/1000)      60% (30/50)

发现:
  - 轻症：医院A (95%) > 医院B (87%)
  - 重症：医院A (40%) < 医院B (60%)

真相:
  - 医院A接收更多轻症患者(90%)，所以整体高
  - 医院B接收更多重症患者(95%)，反而整体低
  - 但医院B在重症治疗上更强！

启示: 必须分组分析，避免Simpson's Paradox
```

### 3. 协同效应与抵消效应

**协同效应（Synergy）**：1 + 1 > 2

```
员工离职案例:

因素A: 长期未晋升 → 离职率 +15%
因素B: 高加班     → 离职率 +12%

组合AB: 长期未晋升 + 高加班 → 离职率 +45%  ← 不是27%！

协同效应 = 45% - (15% + 12%) = +18%

解释: 既得不到晋升回报，又要高强度加班，双重打击
```

**抵消效应（Offsetting）**：1 + 1 < 2

```
员工留任案例:

因素A: 高薪资     → 离职率 -20%
因素B: 长通勤距离 → 离职率 +15%

组合AB: 高薪资 + 长通勤 → 离职率 -8%  ← 不是-5%

抵消效应 = -8% - (-20% + 15%) = -3%

解释: 高薪资部分抵消了长通勤的负面影响
```

## 辛普森悖论的深入理解

### 数学本质

辛普森悖论源于**加权平均**的性质：

```
整体比例 = Σ(分组比例 × 分组权重)

当分组权重不同时，整体趋势可能与各分组趋势相反
```

### 实际案例：大学录取率

```
某大学两个学院的录取情况:

整体录取率:
  男性: 45% (450/1000)
  女性: 30% (300/1000)
  结论: 对女性有歧视？

按学院分组:

工程学院（录取率低，男生多申请）:
  男性申请: 800人，录取率 40% (320/800)
  女性申请: 200人，录取率 50% (100/200) ← 女性更高！

文学院（录取率高，女生多申请）:
  男性申请: 200人，录取率 65% (130/200)
  女性申请: 800人，录取率 25% (200/800) ← 女性更低！

发现:
  - 工程学院整体难考(42%)，但女性录取率(50%)高于男性(40%)
  - 文学院整体好考(33%)，但女性录取率(25%)低于男性(65%)

整体数据被"申请分布"扭曲:
  - 女性更多申请文学院(难度高)
  - 男性更多申请工程学院(相对容易)
```

### 避免Simpson's Paradox的方法

1. **分层分析**：不要只看整体，要按关键维度分组
2. **标准化**：控制混淆变量的影响
3. **因果推断**：理解变量间的因果关系
4. **可视化**：用图表展示分组趋势

## 主要分析方法

### 方法选择指南

| 方法 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| 交叉分组 | 维度少(≤3) | 简单直观 | 组合爆炸 |
| 交互项回归 | 验证假设 | 统计严谨 | 需手动指定 |
| 决策树 | 探索发现 | 自动发现 | 可能过拟合 |
| 关联规则 | 模式挖掘 | 找频繁模式 | 只看离职组 |
| 子群发现 | 找异常组合 | 专门找异常 | 计算复杂 |
| ANOVA | 验证显著性 | 统计检验 | 维度受限 |

---

## 方法1: 交叉分组分析

### 基本原理

对所有维度组合进行穷举，计算每个组合的目标指标。

### Python实现

```python
import pandas as pd
import numpy as np
from itertools import combinations

def cross_group_analysis(df, dimensions, target='churned', min_size=30):
    """
    交叉分组分析：找出所有维度组合的离职率

    Parameters:
    - df: 数据框
    - dimensions: 要分析的维度列表 ['department', 'gender', 'age_group']
    - target: 目标变量（离职=1）
    - min_size: 最小样本量（过滤小样本组合）

    Returns:
    - DataFrame: 包含所有组合的分析结果
    """

    overall_rate = df[target].mean()
    results = []

    # 1. 单维度分析
    print("分析单维度...")
    for dim in dimensions:
        grouped = df.groupby(dim).agg({
            'employee_id': 'count',
            target: 'mean'
        }).rename(columns={'employee_id': 'count', target: 'churn_rate'})

        for idx, row in grouped.iterrows():
            if row['count'] >= min_size:
                results.append({
                    'dimension_count': 1,
                    'dimensions': dim,
                    'combination': f"{dim}={idx}",
                    'count': row['count'],
                    'churn_rate': row['churn_rate'],
                    'vs_overall': row['churn_rate'] - overall_rate,
                    'relative_risk': row['churn_rate'] / overall_rate if overall_rate > 0 else 0
                })

    # 2. 二维组合
    print("分析二维组合...")
    for dim1, dim2 in combinations(dimensions, 2):
        grouped = df.groupby([dim1, dim2]).agg({
            'employee_id': 'count',
            target: 'mean'
        }).rename(columns={'employee_id': 'count', target: 'churn_rate'})

        for idx, row in grouped.iterrows():
            if row['count'] >= min_size:
                results.append({
                    'dimension_count': 2,
                    'dimensions': f"{dim1} × {dim2}",
                    'combination': f"{dim1}={idx[0]}, {dim2}={idx[1]}",
                    'count': row['count'],
                    'churn_rate': row['churn_rate'],
                    'vs_overall': row['churn_rate'] - overall_rate,
                    'relative_risk': row['churn_rate'] / overall_rate if overall_rate > 0 else 0
                })

    # 3. 三维组合（可选）
    if len(dimensions) >= 3:
        print("分析三维组合...")
        for dim1, dim2, dim3 in combinations(dimensions, 3):
            grouped = df.groupby([dim1, dim2, dim3]).agg({
                'employee_id': 'count',
                target: 'mean'
            }).rename(columns={'employee_id': 'count', target: 'churn_rate'})

            for idx, row in grouped.iterrows():
                if row['count'] >= min_size:
                    results.append({
                        'dimension_count': 3,
                        'dimensions': f"{dim1} × {dim2} × {dim3}",
                        'combination': f"{dim1}={idx[0]}, {dim2}={idx[1]}, {dim3}={idx[2]}",
                        'count': row['count'],
                        'churn_rate': row['churn_rate'],
                        'vs_overall': row['churn_rate'] - overall_rate,
                        'relative_risk': row['churn_rate'] / overall_rate if overall_rate > 0 else 0
                    })

    results_df = pd.DataFrame(results)

    # 按相对风险排序
    results_df = results_df.sort_values('relative_risk', ascending=False)

    return results_df

# 使用示例
if __name__ == '__main__':
    # 模拟数据
    np.random.seed(42)
    n = 1000

    employee_df = pd.DataFrame({
        'employee_id': range(n),
        'department': np.random.choice(['销售', '客服', '研发', '财务'], n, p=[0.25, 0.2, 0.35, 0.2]),
        'gender': np.random.choice(['男', '女'], n, p=[0.6, 0.4]),
        'age_group': np.random.choice(['20-25', '26-30', '31-35', '36+'], n, p=[0.2, 0.3, 0.3, 0.2]),
        'job_level': np.random.choice(['基层', '主管', '经理'], n, p=[0.6, 0.3, 0.1])
    })

    # 生成离职标签（模拟交互效应）
    def generate_churn(row):
        base_prob = 0.15

        # 主效应
        if row['department'] == '客服':
            base_prob += 0.10
        if row['department'] == '销售':
            base_prob += 0.08
        if row['gender'] == '男':
            base_prob += 0.03
        if row['age_group'] == '20-25':
            base_prob += 0.05
        if row['job_level'] == '基层':
            base_prob += 0.08

        # 交互效应
        if row['department'] == '客服' and row['gender'] == '男':
            base_prob += 0.15  # 强交互效应
        if row['department'] == '销售' and row['age_group'] == '20-25':
            base_prob += 0.12

        return np.random.random() < base_prob

    employee_df['churned'] = employee_df.apply(generate_churn, axis=1).astype(int)

    # 执行分析
    dimensions = ['department', 'gender', 'age_group', 'job_level']
    analysis_results = cross_group_analysis(employee_df, dimensions, min_size=20)

    print("\n" + "=" * 100)
    print("高风险组合（离职率最高）")
    print("=" * 100)
    print(analysis_results.head(10).to_string(index=False))

    print("\n" + "=" * 100)
    print("低风险组合（离职率最低）")
    print("=" * 100)
    print(analysis_results.tail(10).to_string(index=False))
```

### 可视化：热力图

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_interaction_heatmap(df, dim1, dim2, target='churned'):
    """
    绘制二维交互效应热力图
    """
    # 计算交叉组合的离职率
    pivot_table = df.pivot_table(
        values=target,
        index=dim1,
        columns=dim2,
        aggfunc='mean'
    ) * 100  # 转为百分比

    # 计算样本量
    count_table = df.pivot_table(
        values=target,
        index=dim1,
        columns=dim2,
        aggfunc='count'
    )

    # 绘图
    fig, ax = plt.subplots(figsize=(10, 6))

    sns.heatmap(
        pivot_table,
        annot=True,
        fmt='.1f',
        cmap='RdYlGn_r',  # 红-黄-绿反转（红色=高风险）
        vmin=0,
        vmax=pivot_table.max().max(),
        cbar_kws={'label': '离职率 (%)'},
        ax=ax
    )

    # 添加样本量注释
    for i in range(len(pivot_table.index)):
        for j in range(len(pivot_table.columns)):
            count = count_table.iloc[i, j]
            if not np.isnan(count):
                ax.text(j + 0.5, i + 0.7, f'n={int(count)}',
                       ha='center', va='center', fontsize=8, color='gray')

    ax.set_title(f'{dim1} × {dim2} 交互效应热力图', fontsize=14, pad=20)
    ax.set_xlabel(dim2, fontsize=12)
    ax.set_ylabel(dim1, fontsize=12)

    plt.tight_layout()
    plt.show()

# 使用
plot_interaction_heatmap(employee_df, 'department', 'gender')
```

---

## 方法2: 交互项回归分析

### 理论基础

在回归模型中加入**交互项**，验证交互效应是否统计显著。

```
基础模型（无交互项）:
  Y = β₀ + β₁×X₁ + β₂×X₂ + ε

交互模型（有交互项）:
  Y = β₀ + β₁×X₁ + β₂×X₂ + β₃×(X₁×X₂) + ε
                                  ↑
                              交互项系数

解读:
  - β₃ > 0 且显著 → 正向交互效应（协同）
  - β₃ < 0 且显著 → 负向交互效应（抵消）
  - β₃ 不显著     → 无交互效应
```

### Python实现

```python
import statsmodels.api as sm
from statsmodels.formula.api import logit
import pandas as pd

def interaction_regression_analysis(df, target='churned'):
    """
    逻辑回归 + 交互项分析
    """

    # 准备数据（需要数值化）
    df_encoded = pd.get_dummies(df,
                                columns=['department', 'gender', 'age_group', 'job_level'],
                                drop_first=True)

    # 模型1：基准模型（无交互项）
    formula_base = f"""
        {target} ~ department_客服 + department_研发 + department_财务 +
                   gender_男 +
                   age_group_26_30 + age_group_31_35 + age_group_36_ +
                   job_level_主管 + job_level_经理
    """

    print("=" * 80)
    print("模型1: 基准模型（无交互项）")
    print("=" * 80)
    model_base = logit(formula_base, data=df_encoded).fit(disp=0)
    print(model_base.summary())

    # 模型2：加入交互项
    formula_interaction = f"""
        {target} ~ department_客服 + department_研发 + department_财务 +
                   gender_男 +
                   age_group_26_30 + age_group_31_35 + age_group_36_ +
                   job_level_主管 + job_level_经理 +
                   department_客服:gender_男 +
                   department_销售:age_group_20_25
    """

    print("\n" + "=" * 80)
    print("模型2: 交互效应模型")
    print("=" * 80)
    model_interaction = logit(formula_interaction, data=df_encoded).fit(disp=0)
    print(model_interaction.summary())

    # 似然比检验：交互项是否显著改善模型
    lr_statistic = -2 * (model_base.llf - model_interaction.llf)
    df_diff = len(model_interaction.params) - len(model_base.params)

    from scipy.stats import chi2
    p_value = 1 - chi2.cdf(lr_statistic, df=df_diff)

    print("\n" + "=" * 80)
    print("似然比检验（交互项是否显著改善模型）")
    print("=" * 80)
    print(f"LR统计量: {lr_statistic:.2f}")
    print(f"自由度: {df_diff}")
    print(f"p值: {p_value:.4f}")

    if p_value < 0.05:
        print("✓ 结论: 交互效应显著！交互模型更好。")
    else:
        print("✗ 结论: 交互效应不显著，基准模型即可。")

    # 提取交互项系数
    interaction_terms = [param for param in model_interaction.params.index
                        if ':' in param]

    if interaction_terms:
        print("\n" + "=" * 80)
        print("交互项详细解读")
        print("=" * 80)

        for term in interaction_terms:
            coef = model_interaction.params[term]
            pval = model_interaction.pvalues[term]
            odds_ratio = np.exp(coef)

            significance = "***" if pval < 0.001 else "**" if pval < 0.01 else "*" if pval < 0.05 else ""

            print(f"\n{term}:")
            print(f"  系数: {coef:.3f} {significance}")
            print(f"  p值: {pval:.4f}")
            print(f"  优势比(OR): {odds_ratio:.3f}")

            if pval < 0.05:
                if coef > 0:
                    print(f"  解读: 这个组合使离职风险额外增加 {(odds_ratio-1)*100:.1f}%")
                else:
                    print(f"  解读: 这个组合使离职风险降低 {(1-odds_ratio)*100:.1f}%")

    return model_base, model_interaction

# 使用
model_base, model_inter = interaction_regression_analysis(employee_df)
```

### 交互效应的可视化

```python
def plot_interaction_effect(df, var1, var2, target='churned'):
    """
    可视化交互效应
    """
    import matplotlib.pyplot as plt

    # 计算不同组合下的离职率
    interaction_data = df.groupby([var1, var2])[target].agg(['mean', 'count']).reset_index()

    fig, ax = plt.subplots(figsize=(10, 6))

    # 为var1的每个值画一条线
    for val in df[var1].unique():
        subset = interaction_data[interaction_data[var1] == val]
        ax.plot(subset[var2], subset['mean'] * 100,
               marker='o', label=f'{var1}={val}', linewidth=2)

    ax.set_xlabel(var2, fontsize=12)
    ax.set_ylabel('离职率 (%)', fontsize=12)
    ax.set_title(f'{var1} × {var2} 交互效应图', fontsize=14)
    ax.legend()
    ax.grid(alpha=0.3)

    # 如果线条不平行，说明有交互效应
    plt.tight_layout()
    plt.show()

    print("解读:")
    print("- 如果线条平行 → 无交互效应")
    print("- 如果线条相交或不平行 → 有交互效应")

# 使用
plot_interaction_effect(employee_df, 'department', 'gender')
```

---

## 方法3: 决策树自动发现

### 原理

决策树通过递归分割，**自动**找出最能区分离职/留任的特征组合。

### Python实现

```python
from sklearn.tree import DecisionTreeClassifier, export_text, plot_tree
import matplotlib.pyplot as plt

def decision_tree_combination_discovery(df, features, target='churned',
                                       max_depth=4, min_samples_leaf=50):
    """
    用决策树自动发现高风险组合

    Parameters:
    - df: 数据框
    - features: 特征列表
    - max_depth: 最大深度
    - min_samples_leaf: 叶节点最小样本量
    """

    # 准备数据
    X = pd.get_dummies(df[features], drop_first=True)
    y = df[target]

    # 训练决策树
    dt = DecisionTreeClassifier(
        max_depth=max_depth,
        min_samples_leaf=min_samples_leaf,
        min_samples_split=100,
        criterion='gini',
        random_state=42
    )
    dt.fit(X, y)

    # 可视化决策树
    plt.figure(figsize=(20, 12))
    plot_tree(dt,
             feature_names=X.columns,
             class_names=['留任', '离职'],
             filled=True,
             fontsize=10,
             proportion=True,
             rounded=True)
    plt.title('离职风险决策树（自动发现组合因素）', fontsize=16, pad=20)
    plt.tight_layout()
    plt.show()

    # 文本规则
    tree_rules = export_text(dt, feature_names=list(X.columns))
    print("=" * 80)
    print("决策树规则（文本格式）")
    print("=" * 80)
    print(tree_rules)

    # 提取高风险路径
    from sklearn.tree import _tree

    def extract_decision_paths(tree, feature_names, class_names):
        """提取决策路径"""
        tree_ = tree.tree_
        feature_name = [
            feature_names[i] if i != _tree.TREE_UNDEFINED else "undefined"
            for i in tree_.feature
        ]

        paths = []

        def recurse(node, path, depth):
            if tree_.feature[node] != _tree.TREE_UNDEFINED:
                name = feature_name[node]
                threshold = tree_.threshold[node]

                # 左子树 (<=)
                recurse(tree_.children_left[node],
                       path + [(name, '<=', threshold)], depth + 1)
                # 右子树 (>)
                recurse(tree_.children_right[node],
                       path + [(name, '>', threshold)], depth + 1)
            else:
                # 叶节点
                samples = tree_.n_node_samples[node]
                class_counts = tree_.value[node][0]
                churn_rate = class_counts[1] / class_counts.sum()
                predicted_class = class_names[np.argmax(class_counts)]

                paths.append({
                    'path': path,
                    'samples': samples,
                    'churn_count': int(class_counts[1]),
                    'retain_count': int(class_counts[0]),
                    'churn_rate': churn_rate,
                    'predicted': predicted_class,
                    'depth': depth
                })

        recurse(0, [], 0)
        return paths

    paths = extract_decision_paths(dt, list(X.columns), ['留任', '离职'])
    paths_df = pd.DataFrame(paths)
    paths_df = paths_df.sort_values('churn_rate', ascending=False)

    print("\n" + "=" * 80)
    print("高风险路径Top 5（决策树自动发现的组合）")
    print("=" * 80)

    for idx, row in paths_df.head(5).iterrows():
        print(f"\n【路径 {idx + 1}】")
        print(f"  样本量: {row['samples']} 人")
        print(f"  离职人数: {row['churn_count']} 人")
        print(f"  离职率: {row['churn_rate']:.1%}")
        print(f"  预测: {row['predicted']}")
        print(f"  决策路径:")
        for feat, op, val in row['path']:
            # 美化输出
            if op == '<=':
                condition = f"{feat} ≤ {val:.2f}"
            else:
                condition = f"{feat} > {val:.2f}"
            print(f"    └─ {condition}")

    # 特征重要性
    feature_importance = pd.DataFrame({
        'feature': X.columns,
        'importance': dt.feature_importances_
    }).sort_values('importance', ascending=False)

    print("\n" + "=" * 80)
    print("特征重要性（决策树视角）")
    print("=" * 80)
    print(feature_importance.head(10).to_string(index=False))

    return dt, paths_df, feature_importance

# 使用
features = ['department', 'gender', 'age_group', 'job_level']
dt_model, leaf_paths, feat_importance = decision_tree_combination_discovery(
    employee_df, features, max_depth=4, min_samples_leaf=30
)
```

---

## 方法4: 关联规则挖掘

### 原理

找出在**离职员工**中**频繁出现**的特征组合。

核心指标：
- **支持度（Support）**：组合出现的频率
- **置信度（Confidence）**：组合→离职的概率
- **提升度（Lift）**：相对随机情况的提升倍数

### Python实现

```python
from mlxtend.frequent_patterns import apriori, association_rules
from mlxtend.preprocessing import TransactionEncoder

def association_rule_analysis(df, target='churned', min_support=0.05):
    """
    关联规则挖掘：找出与离职强关联的特征组合

    Parameters:
    - df: 数据框
    - target: 目标变量
    - min_support: 最小支持度
    """

    # 只分析离职员工
    churned_df = df[df[target] == 1].copy()

    print(f"离职员工数量: {len(churned_df)}")
    print(f"离职率: {len(churned_df) / len(df):.1%}\n")

    # 构造事务数据（每个员工是一个事务，特征是项目）
    transactions = []

    for _, row in churned_df.iterrows():
        transaction = []

        # 添加分类特征
        transaction.append(f"部门_{row['department']}")
        transaction.append(f"性别_{row['gender']}")
        transaction.append(f"年龄_{row['age_group']}")
        transaction.append(f"职级_{row['job_level']}")

        transactions.append(transaction)

    # 转换为one-hot格式
    te = TransactionEncoder()
    te_ary = te.fit(transactions).transform(transactions)
    df_encoded = pd.DataFrame(te_ary, columns=te.columns_)

    # Apriori算法找频繁项集
    print("=" * 80)
    print("频繁项集挖掘（Apriori算法）")
    print("=" * 80)

    frequent_itemsets = apriori(df_encoded, min_support=min_support, use_colnames=True)
    frequent_itemsets['length'] = frequent_itemsets['itemsets'].apply(len)

    # 只看组合（长度>=2）
    combinations = frequent_itemsets[frequent_itemsets['length'] >= 2].copy()
    combinations = combinations.sort_values('support', ascending=False)

    print(f"\n发现 {len(combinations)} 个频繁组合模式\n")

    print("Top 10 频繁组合:")
    print("-" * 80)
    for idx, row in combinations.head(10).iterrows():
        items = ', '.join(list(row['itemsets']))
        count = int(row['support'] * len(churned_df))
        print(f"{idx+1}. {items}")
        print(f"   支持度: {row['support']:.1%} ({count}人)")
        print()

    # 生成关联规则（如果有足够的组合）
    if len(combinations) > 0:
        print("=" * 80)
        print("关联规则分析")
        print("=" * 80)

        try:
            rules = association_rules(frequent_itemsets,
                                     metric="confidence",
                                     min_threshold=0.3)

            if len(rules) > 0:
                rules['antecedent_len'] = rules['antecedents'].apply(len)
                rules = rules[rules['antecedent_len'] >= 1]
                rules = rules.sort_values(['confidence', 'lift'], ascending=False)

                print(f"\n发现 {len(rules)} 条关联规则\n")

                for idx, row in rules.head(5).iterrows():
                    antecedents = ', '.join(list(row['antecedents']))
                    consequents = ', '.join(list(row['consequents']))

                    print(f"规则 {idx+1}:")
                    print(f"  {antecedents} → {consequents}")
                    print(f"  支持度: {row['support']:.1%}")
                    print(f"  置信度: {row['confidence']:.1%}")
                    print(f"  提升度: {row['lift']:.2f}")
                    print()
        except Exception as e:
            print(f"关联规则生成失败: {e}")

    return frequent_itemsets, combinations

# 使用
frequent_items, combo_patterns = association_rule_analysis(
    employee_df, min_support=0.05
)
```

---

## 实战案例：员工离职组合因子分析

### 完整分析流程

```python
class EmployeeAttritionCombinationAnalysis:
    """员工离职组合因子分析完整框架"""

    def __init__(self, df, dimensions, target='churned'):
        self.df = df
        self.dimensions = dimensions
        self.target = target
        self.overall_rate = df[target].mean()
        self.results = {}

    def run_full_analysis(self):
        """执行完整的组合因子分析"""

        print("=" * 100)
        print(" " * 30 + "员工离职组合因子分析报告")
        print("=" * 100)
        print(f"\n数据概况:")
        print(f"  总员工数: {len(self.df)}")
        print(f"  离职人数: {self.df[self.target].sum()}")
        print(f"  整体离职率: {self.overall_rate:.1%}")
        print(f"  分析维度: {', '.join(self.dimensions)}\n")

        # 1. 交叉分组分析
        print("\n" + "▶" * 40)
        print("【步骤1】交叉分组分析 - 穷举所有组合")
        print("▶" * 40)
        self.results['cross_group'] = cross_group_analysis(
            self.df, self.dimensions, self.target, min_size=30
        )
        print("\nTop 5 高风险组合:")
        print(self.results['cross_group'].head(5)[
            ['combination', 'count', 'churn_rate', 'relative_risk']
        ].to_string(index=False))

        # 2. 决策树发现
        print("\n" + "▶" * 40)
        print("【步骤2】决策树路径发现 - 自动识别")
        print("▶" * 40)
        dt_model, leaf_paths, feat_imp = decision_tree_combination_discovery(
            self.df, self.dimensions, max_depth=4, min_samples_leaf=30
        )
        self.results['decision_tree'] = (dt_model, leaf_paths, feat_imp)

        # 3. 交互项回归
        print("\n" + "▶" * 40)
        print("【步骤3】交互项回归 - 统计验证")
        print("▶" * 40)
        model_base, model_inter = interaction_regression_analysis(self.df, self.target)
        self.results['regression'] = (model_base, model_inter)

        # 4. 关联规则
        print("\n" + "▶" * 40)
        print("【步骤4】关联规则挖掘 - 频繁模式")
        print("▶" * 40)
        freq_items, combos = association_rule_analysis(self.df, self.target)
        self.results['association'] = (freq_items, combos)

        # 5. 综合洞察
        print("\n" + "=" * 100)
        print(" " * 35 + "综合洞察与建议")
        print("=" * 100)
        self.generate_insights()

        return self.results

    def generate_insights(self):
        """生成综合洞察"""

        cross_results = self.results['cross_group']

        # 最高风险组合
        top_risk = cross_results.iloc[0]
        print(f"\n【关键发现1】最高风险组合")
        print(f"  组合: {top_risk['combination']}")
        print(f"  离职率: {top_risk['churn_rate']:.1%} (整体: {self.overall_rate:.1%})")
        print(f"  风险比: {top_risk['relative_risk']:.2f}x")
        print(f"  影响人数: {top_risk['count']} 人")
        print(f"  预计离职: {int(top_risk['count'] * top_risk['churn_rate'])} 人")

        # 识别协同效应
        print(f"\n【关键发现2】协同效应识别")

        # 找出二维组合中风险比最高的
        two_dim = cross_results[cross_results['dimension_count'] == 2]
        if len(two_dim) > 0:
            top_synergy = two_dim.iloc[0]

            # 提取单独维度的风险
            dims = top_synergy['dimensions'].split(' × ')
            single_risks = []

            for dim in dims:
                single_dim_results = cross_results[cross_results['dimensions'] == dim]
                if len(single_dim_results) > 0:
                    # 找这个维度下风险最高的值
                    single_risks.append(single_dim_results['churn_rate'].max())

            if len(single_risks) == 2:
                expected = np.mean(single_risks)
                actual = top_synergy['churn_rate']
                synergy = actual - expected

                print(f"  组合: {top_synergy['combination']}")
                print(f"  预期离职率: {expected:.1%} (单独维度平均)")
                print(f"  实际离职率: {actual:.1%}")
                print(f"  协同效应: +{synergy:.1%}")

                if synergy > 0.05:
                    print(f"  ⚠️  强协同效应！组合风险显著高于单独影响")

        # 行动建议
        print(f"\n【行动建议】")

        for i, (idx, row) in enumerate(cross_results.head(3).iterrows(), 1):
            affected_count = row['count']
            expected_churn = int(affected_count * row['churn_rate'])
            potential_save = int(affected_count * (row['churn_rate'] - self.overall_rate))

            print(f"\n  {i}. 针对 '{row['combination']}'")
            print(f"     当前状态: {affected_count}人，预计{expected_churn}人离职")
            print(f"     改进目标: 若降低到平均水平，可挽留{potential_save}人")
            print(f"     优先级: {'🔴 高' if row['relative_risk'] > 2.5 else '🟡 中' if row['relative_risk'] > 1.5 else '🟢 低'}")

# 执行完整分析
dimensions = ['department', 'gender', 'age_group', 'job_level']
analyzer = EmployeeAttritionCombinationAnalysis(employee_df, dimensions)
all_results = analyzer.run_full_analysis()
```

---

## 常见陷阱与最佳实践

### 1. 组合爆炸问题

**问题**：维度太多，组合数指数增长

```
3个维度，每个5个值: 5³ = 125 个组合
5个维度，每个5个值: 5⁵ = 3,125 个组合
10个维度，每个5个值: 5¹⁰ = 9,765,625 个组合！
```

**解决方案**：
1. **限制维度数量**：优先选3-5个最重要维度
2. **限制组合深度**：通常分析2-3层组合即可
3. **使用决策树**：自动剪枝，只保留重要组合
4. **最小样本量过滤**：剔除样本量<30的组合

### 2. 样本量不足

**问题**：小样本的统计不可靠

```
组合A: 3人，离职率100%  ← 不可信！
组合B: 200人，离职率35% ← 可信
```

**解决方案**：
```python
# 设置最小样本量阈值
min_sample_size = max(30, len(df) * 0.03)  # 至少30人或3%

# 计算置信区间
from scipy import stats

def calculate_confidence_interval(count, churn_count, confidence=0.95):
    """计算离职率的置信区间"""
    rate = churn_count / count
    se = np.sqrt(rate * (1 - rate) / count)
    z = stats.norm.ppf((1 + confidence) / 2)

    ci_lower = max(0, rate - z * se)
    ci_upper = min(1, rate + z * se)

    return ci_lower, ci_upper

# 只报告置信区间窄的组合
```

### 3. 多重比较问题

**问题**：检验次数多，偶然显著的概率增加

```
假设显著性水平α=0.05（5%假阳性）

检验1次:  偶然显著概率 = 5%
检验20次: 至少1次偶然显著 ≈ 64%
检验100次: 至少1次偶然显著 ≈ 99.4%
```

**解决方案**：Bonferroni校正

```python
def bonferroni_correction(p_values, alpha=0.05):
    """Bonferroni多重检验校正"""
    n_tests = len(p_values)
    adjusted_alpha = alpha / n_tests

    print(f"原始显著性水平: {alpha}")
    print(f"检验次数: {n_tests}")
    print(f"校正后显著性水平: {adjusted_alpha:.4f}")

    significant = p_values < adjusted_alpha
    return significant, adjusted_alpha
```

### 4. 因果 vs 相关

**问题**：组合分析发现相关性，不代表因果关系

```
发现: "夏季入职 × 销售部" 离职率高

可能原因:
  1. 夏季招聘质量差（因果）
  2. 夏季业绩压力大（因果）
  3. 夏季招的都是应届生（混淆变量）
```

**解决方案**：
1. 控制混淆变量（回归分析）
2. A/B测试验证
3. 因果推断方法（PSM、DID等）

### 5. 过拟合风险

**问题**：在训练数据上完美，但新数据上失效

**解决方案**：
```python
from sklearn.model_selection import train_test_split

# 分训练集和验证集
train_df, test_df = train_test_split(df, test_size=0.3, random_state=42)

# 在训练集上发现组合
high_risk_combos = find_combinations(train_df)

# 在测试集上验证
validate_combinations(test_df, high_risk_combos)
```

### 6. 业务可解释性

**问题**：统计显著但业务上无意义

```
统计发现: "姓氏=李 × 星座=天蝎座" 离职率高

但是: 这没有业务解释！可能是偶然
```

**解决方案**：
1. 只分析有业务意义的维度
2. 发现后要解释"为什么"
3. 与业务专家讨论验证

---

## 工具函数库

### 完整工具包

```python
class CombinationAnalysisToolkit:
    """组合因子分析工具包"""

    @staticmethod
    def calculate_interaction_effect(df, var1, var2, target):
        """
        计算交互效应大小

        Returns:
        - interaction_strength: 交互效应强度
        - is_synergy: 是否为协同效应
        """
        overall_rate = df[target].mean()

        # 主效应
        main_effect_1 = df.groupby(var1)[target].mean().mean() - overall_rate
        main_effect_2 = df.groupby(var2)[target].mean().mean() - overall_rate

        # 交互效应
        combo_rates = df.groupby([var1, var2])[target].mean()
        expected = main_effect_1 + main_effect_2 + overall_rate
        actual = combo_rates.mean()

        interaction_strength = actual - expected
        is_synergy = interaction_strength > 0

        return {
            'interaction_strength': interaction_strength,
            'is_synergy': is_synergy,
            'main_effect_1': main_effect_1,
            'main_effect_2': main_effect_2,
            'expected_combo_rate': expected,
            'actual_combo_rate': actual
        }

    @staticmethod
    def detect_simpsons_paradox(df, var1, var2, target):
        """
        检测Simpson's Paradox

        Returns:
        - has_paradox: 是否存在悖论
        - details: 详细信息
        """
        # 整体趋势
        overall_corr = df[[var1, target]].corr().iloc[0, 1]

        # 分组趋势
        group_corrs = []
        for group in df[var2].unique():
            subset = df[df[var2] == group]
            if len(subset) > 10:
                corr = subset[[var1, target]].corr().iloc[0, 1]
                group_corrs.append(corr)

        avg_group_corr = np.mean(group_corrs)

        # 判断是否反转
        has_paradox = (overall_corr > 0 and avg_group_corr < 0) or \
                     (overall_corr < 0 and avg_group_corr > 0)

        return {
            'has_paradox': has_paradox,
            'overall_correlation': overall_corr,
            'average_group_correlation': avg_group_corr,
            'group_correlations': group_corrs
        }

    @staticmethod
    def rank_combinations_by_actionability(combinations_df,
                                          min_size=50,
                                          min_lift=1.5):
        """
        按可操作性对组合排序

        考虑因素:
        1. 影响人数（样本量）
        2. 风险程度（lift）
        3. 统计可靠性（置信区间）
        """
        # 过滤
        filtered = combinations_df[
            (combinations_df['count'] >= min_size) &
            (combinations_df['relative_risk'] >= min_lift)
        ].copy()

        # 计算可操作性得分
        # = 归一化(样本量) × 归一化(风险比) × 归一化(绝对差异)

        from sklearn.preprocessing import MinMaxScaler
        scaler = MinMaxScaler()

        filtered['size_score'] = scaler.fit_transform(
            filtered[['count']]
        )
        filtered['risk_score'] = scaler.fit_transform(
            filtered[['relative_risk']]
        )
        filtered['impact_score'] = scaler.fit_transform(
            filtered[['vs_overall']].abs()
        )

        filtered['actionability_score'] = (
            filtered['size_score'] * 0.4 +
            filtered['risk_score'] * 0.4 +
            filtered['impact_score'] * 0.2
        )

        filtered = filtered.sort_values('actionability_score', ascending=False)

        return filtered

# 使用示例
toolkit = CombinationAnalysisToolkit()

# 检测交互效应
interaction = toolkit.calculate_interaction_effect(
    employee_df, 'department', 'gender', 'churned'
)
print(f"交互效应强度: {interaction['interaction_strength']:.1%}")
print(f"协同效应: {'是' if interaction['is_synergy'] else '否'}")

# 检测Simpson's Paradox
paradox = toolkit.detect_simpsons_paradox(
    employee_df, 'salary', 'department', 'churned'
)
if paradox['has_paradox']:
    print("⚠️ 检测到Simpson's Paradox!")

# 按可操作性排序
actionable = toolkit.rank_combinations_by_actionability(
    analysis_results, min_size=50, min_lift=1.5
)
print(actionable[['combination', 'actionability_score']].head())
```

---

## 本章小结

### 核心要点

1. **交互效应无处不在**
   - 组合影响 ≠ 单独影响之和
   - 协同效应：1+1>2
   - 抵消效应：1+1<2

2. **Simpson's Paradox警示**
   - 整体趋势可能与分组趋势相反
   - 必须分层分析
   - 避免被平均值误导

3. **方法选择**
   - 探索阶段：决策树、交叉分组
   - 验证阶段：交互项回归、ANOVA
   - 模式挖掘：关联规则、子群发现

4. **实战要点**
   - 控制样本量（最小30人）
   - 多重检验校正
   - 业务可解释性优先
   - 因果 vs 相关

### 与其他章节的联系

- **第2章-归因模型**: 数据驱动归因可以加入交互项
- **第4章-回归分析**: 扩展为带交互项的回归
- **第6章-实战案例**: 零售、营销场景的组合分析
- **第7章-机器学习**: 决策树、SHAP值的交互效应

### 延伸阅读

- 多因素方差分析（ANOVA）
- 调节效应与中介效应
- 因果森林（Causal Forest）
- SHAP交互值（SHAP Interaction Values）
