# 课时数据导入功能规格说明

## ADDED Requirements

### Requirement: 支持Excel和CSV格式导入
系统 SHALL 支持管理员上传Excel(.xlsx)或CSV格式的课时数据文件进行批量导入。

#### Scenario: 成功导入Excel文件
- **GIVEN** 管理员已登录系统且具有课时管理权限
- **WHEN** 管理员选择有效的Excel文件并点击导入
- **THEN** 系统 SHALL 解析文件并将数据保存到数据库
- **AND** 系统 SHALL 返回导入成功提示，包含导入记录数

#### Scenario: 文件格式不支持
- **GIVEN** 管理员已登录系统
- **WHEN** 管理员上传非Excel/CSV格式的文件
- **THEN** 系统 SHALL 拒绝导入
- **AND** 系统 SHALL 返回错误提示"仅支持.xlsx或.csv格式文件"

### Requirement: 导入数据字段校验
系统 SHALL 对导入的数据进行字段完整性和格式校验。

#### Scenario: 必填字段缺失
- **GIVEN** 管理员上传的Excel文件中存在必填字段为空
- **WHEN** 系统执行导入操作
- **THEN** 系统 SHALL 拒绝导入
- **AND** 系统 SHALL 返回详细的错误信息，指明缺失字段的行号和列名

#### Scenario: 数据格式错误
- **GIVEN** 管理员上传的文件中包含格式错误的数据（如课时数为非数字）
- **WHEN** 系统执行导入操作
- **THEN** 系统 SHALL 拒绝导入
- **AND** 系统 SHALL 返回格式错误的位置和期望格式

### Requirement: 导入数据预览
系统 SHALL 在正式导入前提供数据预览功能，允许管理员确认数据正确性。

#### Scenario: 预览导入数据
- **GIVEN** 管理员已上传文件
- **WHEN** 系统完成文件解析
- **THEN** 系统 SHALL 展示前10条数据的预览
- **AND** 系统 SHALL 显示数据总行数和校验通过状态

### Requirement: 重复数据处理
系统 SHALL 检测并处理重复的教师课时数据。

#### Scenario: 同一学期同一教师数据重复
- **GIVEN** 导入文件中包含已存在的教师学期课时记录
- **WHEN** 管理员选择"覆盖已有数据"选项并导入
- **THEN** 系统 SHALL 更新现有记录

#### Scenario: 跳过重复数据
- **GIVEN** 导入文件中包含已存在的教师学期课时记录
- **WHEN** 管理员选择"跳过重复"选项并导入
- **THEN** 系统 SHALL 保留现有记录，仅导入新记录

### Requirement: 导入记录日志
系统 SHALL 记录每次导入操作的详细日志。

#### Scenario: 记录导入日志
- **GIVEN** 管理员完成一次导入操作
- **WHEN** 导入成功或失败
- **THEN** 系统 SHALL 记录操作时间、操作人、文件名、导入记录数、成功/失败状态
