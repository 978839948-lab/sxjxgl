# 课时结果导出功能规格说明

## ADDED Requirements

### Requirement: 导出课时确认结果
系统 SHALL 支持管理员导出学期课时确认结果。

#### Scenario: 导出全部数据
- **GIVEN** 管理员已登录系统
- **AND** 当前学期存在课时数据
- **WHEN** 管理员选择"导出全部"并确认
- **THEN** 系统 SHALL 生成包含所有教师课时数据的Excel文件
- **AND** 系统 SHALL 触发文件下载

#### Scenario: 按状态筛选导出
- **GIVEN** 管理员正在查看确认状态列表
- **WHEN** 管理员选择特定状态（如"已确认"）并导出
- **THEN** 系统 SHALL 仅导出该状态下的教师数据

#### Scenario: 按部门筛选导出
- **GIVEN** 管理员正在查看确认状态列表
- **WHEN** 管理员选择特定部门并导出
- **THEN** 系统 SHALL 仅导出所选部门的教师数据

### Requirement: 导出字段自定义
系统 SHALL 允许管理员自定义导出文件的字段。

#### Scenario: 选择导出字段
- **GIVEN** 管理员正在执行导出操作
- **WHEN** 管理员进入字段选择界面
- **THEN** 系统 SHALL 显示可选字段列表
- **AND** 系统 SHALL 允许管理员勾选需要导出的字段
- **AND** 系统 SHALL 记住管理员的字段选择偏好

#### Scenario: 使用默认字段模板
- **GIVEN** 管理员正在执行导出操作
- **WHEN** 管理员选择"使用默认模板"
- **THEN** 系统 SHALL 使用预设的字段模板进行导出
- **AND** 默认模板 SHALL 包含：教师姓名、工号、部门、课时总数、确认状态、确认时间

### Requirement: 导出文件格式
系统 SHALL 支持多种导出文件格式。

#### Scenario: 导出为Excel
- **GIVEN** 管理员选择导出格式为Excel
- **WHEN** 导出操作执行
- **THEN** 系统 SHALL 生成.xlsx格式的文件
- **AND** 文件 SHALL 包含格式化的表头和合适的列宽

#### Scenario: 导出为CSV
- **GIVEN** 管理员选择导出格式为CSV
- **WHEN** 导出操作执行
- **THEN** 系统 SHALL 生成.csv格式的文件
- **AND** 文件 SHALL 使用UTF-8编码以支持中文

### Requirement: 导出数据内容
系统 SHALL 确保导出数据的完整性和准确性。

#### Scenario: 导出数据包含确认信息
- **GIVEN** 管理员执行导出操作
- **WHEN** 导出文件生成
- **THEN** 导出数据 SHALL 包含：教师基本信息、课时明细、课时汇总、确认状态、确认时间、申诉原因（如有）

#### Scenario: 申诉数据标识
- **GIVEN** 存在申诉中的课时记录
- **WHEN** 管理员导出数据
- **THEN** 导出文件 SHALL 对申诉记录进行特殊标识
- **AND** SHALL 在备注列显示申诉原因

### Requirement: 导出权限控制
系统 SHALL 对导出功能进行权限控制。

#### Scenario: 有权限管理员导出
- **GIVEN** 管理员具有课时数据导出权限
- **WHEN** 管理员尝试导出数据
- **THEN** 系统 SHALL 正常执行导出操作

#### Scenario: 无权限用户导出
- **GIVEN** 管理员不具备课时数据导出权限
- **WHEN** 管理员尝试导出数据
- **THEN** 系统 SHALL 拒绝导出请求
- **AND** 系统 SHALL 返回"权限不足"提示

### Requirement: 导出记录日志
系统 SHALL 记录所有导出操作日志。

#### Scenario: 记录导出日志
- **GIVEN** 管理员完成一次导出操作
- **WHEN** 导出成功或失败
- **THEN** 系统 SHALL 记录操作时间、操作人、导出条件、导出记录数、文件格式

### Requirement: 大数据量导出
系统 SHALL 支持大数据量的异步导出。

#### Scenario: 异步导出大文件
- **GIVEN** 导出数据量超过1000条记录
- **WHEN** 管理员执行导出操作
- **THEN** 系统 SHALL 采用异步方式处理导出
- **AND** 系统 SHALL 显示导出进度
- **AND** 导出完成后 SHALL 通知管理员下载

#### Scenario: 导出任务排队
- **GIVEN** 已有导出任务在执行中
- **WHEN** 管理员提交新的导出请求
- **THEN** 系统 SHALL 将新任务加入队列
- **AND** 系统 SHALL 显示当前排队位置
