# 字段显隐、必录、F7 过滤与元数据排查

本文覆盖三类高频需求：

1. 按单据上的某个字段值，动态隐藏/显示字段；
2. 按条件动态必录，以及“为什么取消了必录保存还拦”；
3. 基础资料字段（F7）只允许选指定数据；
4. 没有 BOS 设计器时，如何从数据库元数据里查字段标识、必录、布局和枚举。

## 1. 动态显隐

### 1.1 表单插件写法

```csharp
public override void AfterBindData(EventArgs e)
{
    base.AfterBindData(e);
    Apply();
}

public override void DataChanged(DataChangedEventArgs e)
{
    base.DataChanged(e);
    if (e.Field == null) return;
    if (string.Equals(e.Field.Key, FLD_TYPE, StringComparison.OrdinalIgnoreCase))
    {
        Apply();
    }
}

private void Apply()
{
    string type = Convert.ToString(this.View.Model.GetValue(FLD_TYPE)).Trim();
    bool hide = string.Equals(type, "1", StringComparison.Ordinal);

    for (int i = 0; i < HIDE_FIELDS.Length; i++)
    {
        this.View.StyleManager.SetVisible(HIDE_FIELDS[i], "MY_POLICY", !hide);
    }

    this.View.UpdateView("FEntity");
}
```

要点：

- 字段 Key 从 BOS 布局取，表头/分录字段都用字段本身的 Key；
- `StyleManager.SetVisible(key, policyKey, value)` 的 `policyKey` 用固定的自定义字符串；
  同一外观重复调用会覆盖同一策略的值；
- BOS 里如果已有“实体服务规则”设置显隐，插件和规则会叠加；
  规则隐藏、插件显示时要实测合并结果；
- 分录字段隐藏后，列头一起消失，不需要逐行处理。

### 1.2 与实体服务规则的关系

表单 XML 里的 `<EntityServiceRule>` 可以做同样的事：

```xml
<EntityServiceRule>
  <PreCondition> FType = 1</PreCondition>
  <WhenTrueBusinessServices> ... ActionId=7（隐藏字段）...</WhenTrueBusinessServices>
  <WhenFalseBusinessServices> ... </WhenFalseBusinessServices>
</EntityServiceRule>
```

- 已有规则已经处理过一批字段时，先看规则清单，避免插件重复或打架；
- `ActionId=7` 通常是隐藏字段，`ActionId=93` 通常是设置字段必录；
- 规则只在前端数据模型上生效，WebAPI/导入/下推不一定经过。

## 2. 动态必录

### 2.1 分录列必录

```csharp
using Kingdee.BOS.Core.DynamicForm.PlugIn.ControlModel;

EntryGrid grid = this.View.GetControl<EntryGrid>("FEntity");
grid.SetMustInput("F_Xxx", true);    // 行索引 -1：整列生效，含新增行
```

`FieldEditor.SetMustInput(bool)` 是逐行用法；分录整列优先用 `EntryGrid`。

### 2.2 字段级必录 vs 控件级必录（最容易踩）

- BOS 字段属性里勾的“必录”是**字段级、全局生效**的：
  不管界面是否隐藏、插件怎么设置，保存时后台都按它校验；
- `EntryGrid.SetMustInput` / `FieldEditor.SetMustInput` 只改界面控件状态，
  **不能取消字段级必录**；
- 需求“某类型下必录、其他类型不必录”的标准做法：

1. 在 BOS 取消该字段的字段级必录；
2. 用实体服务规则（设置字段必录）或表单插件在需要的类型下设置必录；
3. 用校验器（`MustInputValidation` + `PreCondition`）做服务端兜底。

只取消 BOS 必录、不补规则，会变成所有类型都不必录，需要和业务确认。

### 2.3 “隐藏了字段，保存还提示必录”

按下面顺序查：

1. 字段属性里是否还勾着必录（字段级，全局）；
2. 是否有校验器（`MustInputValidation`）的 `Express` 包含该字段；
3. 是否有实体服务规则在某个条件下“设置字段必录”，切换条件后没有反向取消；
4. 插件只改控件，后台校验仍按模型/元数据执行。

## 3. 基础资料字段 F7 过滤

### 3.1 BOS 字段属性“过滤”

基础资料字段可以在 BOS 字段属性的“过滤”里写 SQL 条件，
直接用基础资料实体的列名：

```sql
FNUMBER IN (
    SELECT t1.FNUMBER
    FROM T_HR_EMPINFO t1
    INNER JOIN T_HR_EMPINFO_L t4
            ON t4.FID = t1.FID
           AND t4.FLOCALEID = 2052
    WHERE t4.FNAME IN (N'姓名1', N'姓名2')
)
```

要点：

- 名称通常在多语言表 `_L` 里（`FLOCALEID=2052` 为简体中文），主表一般只有编码；
- 有同名人员时，用编码 `FNUMBER IN ('工号1','工号2')` 精确锁定；
- 过滤条件只在 F7 选择时生效，历史数据仍可能带出已失效的值。

### 3.2 插件 BeforeF7Select

```csharp
public override void BeforeF7Select(BeforeF7SelectEventArgs e)
{
    base.BeforeF7Select(e);
    if (string.Equals(e.FieldKey, "F_Xxx", StringComparison.OrdinalIgnoreCase))
    {
        e.ListFilterParameter.Filter = "FNUMBER IN ('001','002')";
    }
}
```

## 4. 元数据排查：T_META_OBJECTTYPE

BOS 设计器不方便时，可以只读查询元数据。表单定义在
`T_META_OBJECTTYPE.FKERNELXML`（XML）。

### 4.1 找表单

```sql
USE [业务库];
GO
SELECT o.FID, l.FNAME
FROM T_META_OBJECTTYPE o
LEFT JOIN T_META_OBJECTTYPE_L l
       ON l.FID = o.FID
      AND l.FLOCALEID = 2052
WHERE l.FNAME LIKE N'%单据名称%'
ORDER BY l.FNAME, o.FID;
GO
```

标准单据通常用 FormId（如 `PRD_INSTOCK`），二开/扩展可能是 GUID，
同一名称会有多个候选，逐个查字段确认哪一个有目标字段。

### 4.2 字段定义（Key、名称、实体、列名、必录）

```sql
DECLARE @FID nvarchar(100) = N'表单标识';
DECLARE @x xml = (
    SELECT CAST(CONVERT(nvarchar(max), FKERNELXML) AS xml)
    FROM T_META_OBJECTTYPE
    WHERE FID = @FID
);

;WITH F AS
(
    SELECT DISTINCT
        f.value('(Key)[1]', 'nvarchar(200)')           AS FieldKey,
        f.value('(Name)[1]', 'nvarchar(200)')          AS 字段名称,
        f.value('(EntityKey)[1]', 'nvarchar(100)')     AS EntityKey,
        f.value('(PropertyName)[1]', 'nvarchar(200)')  AS PropertyName,
        f.value('(FieldName)[1]', 'nvarchar(200)')     AS FieldName,
        f.value('local-name(.)', 'nvarchar(100)')      AS 字段类型,
        CASE WHEN f.exist('MustInput') = 1
             THEN f.value('(MustInput)[1]', 'nvarchar(50)') END AS 必录
    FROM @x.nodes('//BusinessInfo/Elements/*[substring(local-name(), string-length(local-name()) - 4) = "Field"]') AS T(f)
    WHERE f.exist('Key') = 1
)
SELECT * FROM F
WHERE 字段名称 LIKE N'%关键词%'
ORDER BY EntityKey, FieldKey;
GO
```

### 4.3 布局外观（Visible / MustInput）

```sql
DECLARE @FID nvarchar(100) = N'表单标识';
DECLARE @x xml = (
    SELECT CAST(CONVERT(nvarchar(max), FKERNELXML) AS xml)
    FROM T_META_OBJECTTYPE
    WHERE FID = @FID
);

;WITH A AS
(
    SELECT DISTINCT
        a.value('(Key)[1]', 'nvarchar(200)')         AS FieldKey,
        a.value('(EntityKey)[1]', 'nvarchar(100)')   AS EntityKey,
        a.value('(Caption)[1]', 'nvarchar(200)')     AS 标题,
        CASE WHEN a.exist('Visible') = 1
             THEN a.value('(Visible)[1]', 'nvarchar(50)') END AS 可见,
        CASE WHEN a.exist('MustInput') = 1
             THEN a.value('(MustInput)[1]', 'nvarchar(50)') END AS 必录
    FROM @x.nodes('//LayoutInfos//*[contains(local-name(), "FieldAppearance")]') AS T(a)
    WHERE a.exist('Key') = 1
)
SELECT * FROM A
WHERE 标题 LIKE N'%关键词%'
ORDER BY EntityKey, FieldKey;
GO
```

### 4.4 实体服务规则、校验器、枚举

直接用文本搜索最省事：

```sql
DECLARE @FID nvarchar(100) = N'表单标识';
DECLARE @s nvarchar(max) = (
    SELECT CONVERT(nvarchar(max), FKERNELXML)
    FROM T_META_OBJECTTYPE
    WHERE FID = @FID
);
DECLARE @p int = CHARINDEX(N'枚举值或中文关键词', @s);

SELECT @p AS 位置,
       CASE WHEN @p > 2000 THEN SUBSTRING(@s, @p - 2000, 4000)
            WHEN @p > 0    THEN LEFT(@s, 4000)
            ELSE N'（没有找到）' END AS 上下文;
GO
```

能看到的典型内容：

- `<EntityServiceRule>`：`PreCondition` + 隐藏/必录动作；
- `<MustInputValidation>`：`PreCondition` + `Express`（哪些字段必录）；
- 下拉字段的枚举项：值 + 名称；
- 表单插件注册：`<FormPlugins><ClassName>命名空间.类名, DLL名</ClassName>`。

## 5. 保存前计算：把只依赖本单数据的存储过程搬进插件

### 5.1 问题

计算逻辑写在存储过程里，过程按 `@FID` 从表里读数据：

```sql
CREATE PROCEDURE dbo.P_Calc @FID varchar(50)
AS
BEGIN
    UPDATE e SET ... FROM dbo.T_BillEntry e WHERE e.FID = @FID;
END
```

插件在保存后调用它，所以必须先保存才有结果，未保存时 `FID=0` 无法计算。

### 5.2 判断能否搬

过程如果只用到本单分录的字段（不查历史单据、不查库存），
就可以在表单插件里用 `Model` 当前数据重算，保存前直接出结果。

需要搬的常见元素：

| 过程里 | 插件里 |
|---|---|
| `WHERE FID=@FID` | 遍历 `GetEntryRowCount("FEntity")` |
| `ORDER BY FEntryID` | 用行索引顺序 |
| 分组起点（某字段非空） | 遍历中维护当前组 |
| `SUM/MAX` | 循环累加/取大 |
| 过滤条件（如仓库内码） | `Model.GetValue` 取基础资料 `Id` 判断 |
| `UPDATE ... SET` | `Model.SetValue(fieldKey, value, row)` |
| 空值 | 统一按 0 |

### 5.3 模板

```csharp
private int CalculateFromUI()
{
    int rows = this.View.Model.GetEntryRowCount("FEntity");
    int updated = 0;

    for (int i = 0; i < rows; i++)
    {
        decimal qty = GetDec("FQty", i);
        // 按存储过程同样规则计算
        decimal result = qty * 2m;

        this.View.Model.SetValue("FResult", result, i);
        updated++;
    }

    this.View.UpdateView("FEntity");
    return updated;
}
```

注意：

- 只更新界面，不保存；用户确认后再手动保存；
- 保存后的服务端过程保留，作为最终一致口径；
- 两边公式必须一致，改了一边要同步另一边；
- 涉及跨表取数（库存、历史单据）时不要搬，仍走保存后计算。
