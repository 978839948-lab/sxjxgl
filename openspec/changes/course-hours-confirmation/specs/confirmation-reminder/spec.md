# 催办提醒功能规格说明

## ADDED Requirements

### Requirement: 手动催办
系统 SHALL 允许管理员对未确认的教师进行手动催办。

#### Scenario: 单个教师催办
- **GIVEN** 管理员正在查看确认状态列表
- **AND** 某教师状态为"待确认"
- **WHEN** 管理员点击该教师的"催办"按钮
- **THEN** 系统 SHALL 向该教师发送催办通知
- **AND** 系统 SHALL 记录催办操作日志
- **AND** 系统 SHALL 显示催办成功提示

#### Scenario: 批量催办
- **GIVEN** 管理员正在查看确认状态列表
- **AND** 已勾选多个待确认教师
- **WHEN** 管理员点击"批量催办"按钮
- **THEN** 系统 SHALL 向所有选中教师发送催办通知
- **AND** 系统 SHALL 记录批量催办操作日志

#### Scenario: 催办频率限制
- **GIVEN** 管理员在24小时内已催办过某教师
- **WHEN** 管理员再次尝试催办该教师
- **THEN** 系统 SHALL 提示"24小时内已催办过该教师"
- **AND** 系统 SHALL 询问是否继续催办

### Requirement: 自动催办
系统 SHALL 支持设置自动催办规则，系统根据规则自动发送提醒。

#### Scenario: 配置自动催办规则
- **GIVEN** 管理员具有系统配置权限
- **WHEN** 管理员设置自动催办规则（如截止前3天、1天自动提醒）
- **THEN** 系统 SHALL 保存自动催办配置
- **AND** 系统 SHALL 按配置时间自动执行催办

#### Scenario: 自动催办执行
- **GIVEN** 自动催办规则已配置
- **AND** 到达配置的催办时间点
- **AND** 存在未确认的教师
- **WHEN** 系统定时任务触发
- **THEN** 系统 SHALL 自动向未确认教师发送提醒通知
- **AND** 系统 SHALL 记录自动催办日志

### Requirement: 通知渠道
系统 SHALL 支持多种通知渠道进行催办提醒。

#### Scenario: 系统内消息通知
- **GIVEN** 系统执行催办操作
- **WHEN** 通知发送时
- **THEN** 系统 SHALL 在教师的系统消息中心生成催办消息
- **AND** 消息 SHALL 包含截止时间提醒和确认链接

#### Scenario: 邮件通知
- **GIVEN** 系统执行催办操作
- **AND** 教师邮箱配置有效
- **WHEN** 通知发送时
- **THEN** 系统 SHALL 向教师邮箱发送催办邮件
- **AND** 邮件 SHALL 包含课时数据摘要和确认链接

#### Scenario: 短信通知
- **GIVEN** 系统执行催办操作
- **AND** 教师手机号配置有效
- **AND** 短信服务已启用
- **WHEN** 通知发送时
- **THEN** 系统 SHALL 向教师手机发送催办短信
- **AND** 短信 SHALL 包含简洁的提醒信息和系统链接

### Requirement: 催办内容定制
系统 SHALL 允许管理员自定义催办通知的内容。

#### Scenario: 编辑催办模板
- **GIVEN** 管理员进入通知模板配置页面
- **WHEN** 管理员编辑催办通知模板
- **THEN** 系统 SHALL 保存模板内容
- **AND** 系统 SHALL 支持变量插入（如教师姓名、截止时间、学期名称）

#### Scenario: 预览催办效果
- **GIVEN** 管理员正在编辑催办模板
- **WHEN** 管理员点击"预览"按钮
- **THEN** 系统 SHALL 使用真实数据渲染预览效果

### Requirement: 催办记录查询
系统 SHALL 记录所有催办操作并提供查询功能。

#### Scenario: 查看催办记录
- **GIVEN** 管理员进入催办记录页面
- **WHEN** 页面加载完成
- **THEN** 系统 SHALL 显示历史催办记录列表
- **AND** 每条记录 SHALL 包含：催办时间、催办对象、催办方式、催办结果

#### Scenario: 催办效果统计
- **GIVEN** 管理员进入催办记录页面
- **WHEN** 管理员选择统计视图
- **THEN** 系统 SHALL 显示催办效果统计
- **AND** 统计 SHALL 包含：催办次数、催办后确认转化率
