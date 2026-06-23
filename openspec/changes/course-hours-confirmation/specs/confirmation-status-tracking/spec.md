# 确认状态追踪功能规格说明

## ADDED Requirements

### Requirement: 实时状态统计
系统 SHALL 提供实时的教师确认状态统计功能。

#### Scenario: 查看整体统计
- **GIVEN** 管理员已登录系统
- **WHEN** 管理员进入确认状态看板
- **THEN** 系统 SHALL 显示当前学期的统计概览
- **AND** 系统 SHALL 显示待确认人数、已确认人数、申诉中人数
- **AND** 系统 SHALL 显示确认率百分比

#### Scenario: 多学期统计
- **GIVEN** 存在多个学期的发布数据
- **WHEN** 管理员切换学期选择器
- **THEN** 系统 SHALL 实时加载并显示所选学期的统计信息

### Requirement: 明细状态列表
系统 SHALL 提供教师确认状态的明细列表。

#### Scenario: 查看明细列表
- **GIVEN** 管理员正在查看状态看板
- **WHEN** 页面加载完成
- **THEN** 系统 SHALL 显示教师列表，包含：教师姓名、部门、课时总数、确认状态、确认时间

#### Scenario: 列表筛选
- **GIVEN** 管理员正在查看明细列表
- **WHEN** 管理员选择筛选条件（状态/部门）
- **THEN** 系统 SHALL 根据条件过滤列表数据

#### Scenario: 列表排序
- **GIVEN** 管理员正在查看明细列表
- **WHEN** 管理员点击表头排序
- **THEN** 系统 SHALL 按所选字段进行升序/降序排列

#### Scenario: 列表搜索
- **GIVEN** 管理员正在查看明细列表
- **WHEN** 管理员输入教师姓名或工号进行搜索
- **THEN** 系统 SHALL 实时过滤匹配的记录

### Requirement: 状态变更记录
系统 SHALL 记录每位教师的状态变更历史。

#### Scenario: 查看状态变更历史
- **GIVEN** 管理员正在查看教师明细
- **WHEN** 管理员点击某教师的"查看详情"
- **THEN** 系统 SHALL 显示该教师的状态变更时间线
- **AND** 系统 SHALL 显示每次变更的操作人和操作类型

### Requirement: 确认进度可视化
系统 SHALL 提供确认进度的可视化展示。

#### Scenario: 查看确认进度图表
- **GIVEN** 管理员进入确认状态看板
- **WHEN** 页面加载完成
- **THEN** 系统 SHALL 以饼图或柱状图展示确认状态分布
- **AND** 系统 SHALL 以趋势图展示确认进度随时间变化

#### Scenario: 部门对比分析
- **GIVEN** 管理员进入确认状态看板
- **WHEN** 管理员选择"部门对比"视图
- **THEN** 系统 SHALL 以图表形式展示各部门的确认率对比

### Requirement: 异常状态预警
系统 SHALL 对异常确认状态进行预警提示。

#### Scenario: 即将到期预警
- **GIVEN** 确认截止时间临近（小于3天）
- **AND** 存在未确认的教师
- **WHEN** 管理员查看看板
- **THEN** 系统 SHALL 在页面顶部显示预警提示
- **AND** 系统 SHALL 显示剩余未确认人数和截止时间

#### Scenario: 超时未确认标识
- **GIVEN** 确认截止时间已过
- **AND** 存在仍未确认的教师
- **WHEN** 管理员查看明细列表
- **THEN** 系统 SHALL 在状态列显示"已超时"标识
- **AND** 系统 SHALL 将该类记录置顶显示
