# 课时数据发布功能规格说明

## ADDED Requirements

### Requirement: 发布课时数据
系统 SHALL 允许管理员将已导入的课时数据发布给教师查看。

#### Scenario: 成功发布课时数据
- **GIVEN** 管理员已导入某学期的课时数据
- **AND** 该学期数据尚未发布
- **WHEN** 管理员点击"发布"按钮并确认
- **THEN** 系统 SHALL 将该学期数据标记为已发布状态
- **AND** 系统 SHALL 记录发布时间
- **AND** 系统 SHALL 通知相关教师

#### Scenario: 重复发布
- **GIVEN** 某学期课时数据已发布
- **WHEN** 管理员再次尝试发布该学期数据
- **THEN** 系统 SHALL 提示"该学期数据已发布"
- **AND** 系统 SHALL 提供"重新发布"选项

### Requirement: 设置确认截止时间
系统 SHALL 允许管理员设置教师确认的截止时间。

#### Scenario: 发布时设置截止时间
- **GIVEN** 管理员正在发布课时数据
- **WHEN** 管理员设置确认截止时间并发布
- **THEN** 系统 SHALL 保存截止时间
- **AND** 系统 SHALL 在教师端显示倒计时

#### Scenario: 截止时间验证
- **GIVEN** 管理员设置截止时间
- **WHEN** 设置的截止时间早于当前时间
- **THEN** 系统 SHALL 拒绝设置
- **AND** 系统 SHALL 提示"截止时间不能早于当前时间"

### Requirement: 发布范围控制
系统 SHALL 支持按条件选择发布范围，可以发布给全部教师或指定部门。

#### Scenario: 发布给全部教师
- **GIVEN** 管理员选择"全部教师"发布范围
- **WHEN** 管理员执行发布操作
- **THEN** 系统 SHALL 向所有有课时数据的教师开放查看权限

#### Scenario: 按部门发布
- **GIVEN** 管理员选择特定部门
- **WHEN** 管理员执行发布操作
- **THEN** 系统 SHALL 仅向所选部门的教师开放查看权限

### Requirement: 发布状态管理
系统 SHALL 提供发布状态的查询和管理功能。

#### Scenario: 查询发布状态
- **GIVEN** 管理员进入发布管理页面
- **WHEN** 页面加载完成
- **THEN** 系统 SHALL 显示各学期的发布状态（未发布/已发布/已截止）
- **AND** 系统 SHALL 显示每学期的确认进度统计

#### Scenario: 撤销发布
- **GIVEN** 某学期数据已发布且尚未有教师确认
- **WHEN** 管理员点击"撤销发布"
- **THEN** 系统 SHALL 将该学期数据标记为未发布
- **AND** 系统 SHALL 关闭教师的查看权限

### Requirement: 发布后数据更新
系统 SHALL 支持在发布后更新课时数据。

#### Scenario: 更新已发布数据
- **GIVEN** 某学期数据已发布
- **WHEN** 管理员修改课时数据
- **THEN** 系统 SHALL 标记数据为"已更新"状态
- **AND** 系统 SHALL 通知已确认的教师重新确认
- **AND** 系统 SHALL 重置相关教师的确认状态
