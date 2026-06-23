<template>
  <el-dialog
    v-model="visible"
    title="加签"
    width="520px"
    :close-on-click-modal="false"
    class="add-sign-dialog"
  >
    <el-form
      ref="formRef"
      :model="form"
      :rules="rules"
      label-width="100px"
      class="add-sign-form"
    >
      <!-- 处理意见 -->
      <el-form-item label="处理意见:">
        <el-input
          v-model="form.comment"
          type="textarea"
          :rows="3"
          placeholder="请输入处理意见"
          resize="none"
        />
      </el-form-item>

      <!-- 加签方式 -->
      <el-form-item label="加签方式:" required>
        <el-radio-group v-model="form.signType">
          <el-radio label="after">在我之后</el-radio>
          <el-radio label="before">在我之前</el-radio>
        </el-radio-group>
      </el-form-item>

      <!-- 多人审批方式 -->
      <el-form-item label="多人审批方式:" required>
        <el-radio-group v-model="form.approvalType">
          <el-radio label="or">或签</el-radio>
          <el-radio label="and">会签</el-radio>
          <el-radio label="sequential">序签</el-radio>
        </el-radio-group>
        <div class="approval-type-tip">
          <template v-if="form.approvalType === 'or'">
            <el-icon><Info-Filled /></el-icon>
            <span>任意一人审批通过即可</span>
          </template>
          <template v-if="form.approvalType === 'and'">
            <el-icon><Info-Filled /></el-icon>
            <span>所有审批人都需通过</span>
          </template>
          <template v-if="form.approvalType === 'sequential'">
            <el-icon><Info-Filled /></el-icon>
            <span>按顺序依次审批，可拖拽调整顺序</span>
          </template>
        </div>
      </el-form-item>

      <!-- 审批人 -->
      <el-form-item label="审批人:" prop="approvers" required>
        <div class="approver-wrapper">
          <el-select
            v-model="form.approvers"
            multiple
            collapse-tags
            collapse-tags-tooltip
            placeholder="请选择审批人"
            class="approver-select"
            @change="handleApproverChange"
          >
            <el-option
              v-for="user in userList"
              :key="user.id"
              :label="user.name"
              :value="user.id"
            >
              <div class="user-option">
                <span class="user-name">{{ user.name }}</span>
                <span class="user-id">{{ user.id }}</span>
              </div>
            </el-option>
          </el-select>

          <!-- 序签时的审批顺序展示 -->
          <div
            v-if="form.approvalType === 'sequential' && form.approvers.length > 0"
            class="sequential-approvers"
          >
            <div class="sequential-header">
              <span class="sequential-title">审批顺序</span>
              <span class="sequential-hint">拖拽调整顺序</span>
            </div>
            <draggable
              v-model="orderedApprovers"
              item-key="id"
              handle=".drag-handle"
              class="approver-list"
              @end="handleDragEnd"
            >
              <template #item="{ element, index }">
                <div class="approver-item">
                  <div class="drag-handle">
                    <el-icon><Rank /></el-icon>
                  </div>
                  <div class="approver-order">{{ index + 1 }}</div>
                  <div class="approver-info">
                    <span class="approver-name">{{ element.name }}</span>
                    <span class="approver-id">{{ element.id }}</span>
                  </div>
                  <div class="approver-arrow" v-if="index < orderedApprovers.length - 1">
                    <el-icon><Arrow-Right /></el-icon>
                  </div>
                </div>
              </template>
            </draggable>
          </div>
        </div>
      </el-form-item>
    </el-form>

    <template #footer>
      <div class="dialog-footer">
        <el-button type="primary" @click="handleConfirm" :loading="loading">
          确定
        </el-button>
        <el-button @click="handleCancel">取消</el-button>
      </div>
    </template>
  </el-dialog>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { InfoFilled, Rank, ArrowRight } from '@element-plus/icons-vue'
import draggable from 'vuedraggable'

const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['update:modelValue', 'confirm'])

const visible = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
})

const formRef = ref(null)
const loading = ref(false)

// 表单数据
const form = ref({
  comment: '',
  signType: 'after',
  approvalType: 'or',
  approvers: []
})

// 排序后的审批人列表
const orderedApprovers = ref([])

// 用户列表（模拟数据）
const userList = ref([
  { id: '10203002', name: '张三' },
  { id: '10203003', name: '李四' },
  { id: '10203004', name: '王五' },
  { id: '10203005', name: '赵六' },
  { id: '10203006', name: '钱七' }
])

// 表单校验规则
const rules = {
  approvers: [
    { required: true, message: '请选择审批人', trigger: 'change' },
    {
      validator: (rule, value, callback) => {
        if (value.length === 0) {
          callback(new Error('至少选择一个审批人'))
        } else if (form.value.approvalType === 'sequential' && value.length < 2) {
          callback(new Error('序签模式至少需要两个审批人'))
        } else {
          callback()
        }
      },
      trigger: 'change'
    }
  ]
}

// 监听审批人选择变化
const handleApproverChange = (val) => {
  // 更新排序列表
  orderedApprovers.value = val.map(id => {
    return userList.value.find(user => user.id === id)
  }).filter(Boolean)
}

// 监听审批方式变化
watch(() => form.value.approvalType, (newVal) => {
  if (newVal === 'sequential' && form.value.approvers.length > 0) {
    // 切换到序签时，确保排序列表是最新的
    handleApproverChange(form.value.approvers)
  }
})

// 拖拽结束
const handleDragEnd = () => {
  // 更新表单中的审批人顺序
  form.value.approvers = orderedApprovers.value.map(item => item.id)
  ElMessage.success('审批顺序已更新')
}

// 确定
const handleConfirm = async () => {
  const valid = await formRef.value.validate().catch(() => false)
  if (!valid) return

  loading.value = true
  try {
    const submitData = {
      ...form.value,
      approverOrder: form.value.approvalType === 'sequential'
        ? orderedApprovers.value.map(item => ({ id: item.id, name: item.name }))
        : undefined
    }
    emit('confirm', submitData)
    visible.value = false
    ElMessage.success('加签成功')
  } finally {
    loading.value = false
  }
}

// 取消
const handleCancel = () => {
  visible.value = false
  resetForm()
}

// 重置表单
const resetForm = () => {
  form.value = {
    comment: '',
    signType: 'after',
    approvalType: 'or',
    approvers: []
  }
  orderedApprovers.value = []
  formRef.value?.resetFields()
}

// 打开弹窗时重置
watch(visible, (val) => {
  if (val) {
    resetForm()
  }
})
</script>

<style scoped>
.add-sign-dialog :deep(.el-dialog__body) {
  padding: 20px 30px 10px;
}

.add-sign-form :deep(.el-form-item) {
  margin-bottom: 20px;
}

.add-sign-form :deep(.el-form-item__label) {
  color: #606266;
  font-weight: 500;
}

/* 审批方式提示 */
.approval-type-tip {
  margin-top: 8px;
  font-size: 12px;
  color: #909399;
  display: flex;
  align-items: center;
  gap: 4px;
}

.approval-type-tip .el-icon {
  font-size: 14px;
  color: #409eff;
}

/* 审批人选择器 */
.approver-wrapper {
  width: 100%;
}

.approver-select {
  width: 100%;
}

.user-option {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 8px;
}

.user-id {
  color: #909399;
  font-size: 12px;
}

/* 序签审批人列表 */
.sequential-approvers {
  margin-top: 16px;
  padding: 16px;
  background: #f5f7fa;
  border-radius: 8px;
  border: 1px solid #e4e7ed;
}

.sequential-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.sequential-title {
  font-size: 14px;
  font-weight: 600;
  color: #303133;
}

.sequential-hint {
  font-size: 12px;
  color: #909399;
}

.approver-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.approver-item {
  display: flex;
  align-items: center;
  padding: 12px;
  background: #fff;
  border-radius: 6px;
  border: 1px solid #dcdfe6;
  transition: all 0.2s;
  position: relative;
}

.approver-item:hover {
  border-color: #409eff;
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.1);
}

.drag-handle {
  cursor: move;
  color: #c0c4cc;
  margin-right: 12px;
  padding: 4px;
  border-radius: 4px;
  transition: all 0.2s;
}

.drag-handle:hover {
  color: #409eff;
  background: #ecf5ff;
}

.approver-order {
  width: 24px;
  height: 24px;
  background: linear-gradient(135deg, #409eff 0%, #66b1ff 100%);
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 600;
  margin-right: 12px;
  flex-shrink: 0;
}

.approver-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.approver-name {
  font-size: 14px;
  color: #303133;
  font-weight: 500;
}

.approver-id {
  font-size: 12px;
  color: #909399;
}

.approver-arrow {
  position: absolute;
  bottom: -16px;
  left: 50%;
  transform: translateX(-50%);
  color: #c0c4cc;
  z-index: 1;
}

.approver-arrow .el-icon {
  font-size: 16px;
}

/* 拖拽时的样式 */
.sortable-ghost {
  opacity: 0.5;
  background: #ecf5ff !important;
  border: 1px dashed #409eff !important;
}

.sortable-drag {
  opacity: 0.8;
  transform: rotate(2deg);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

/* 对话框底部 */
.dialog-footer {
  display: flex;
  justify-content: center;
  gap: 16px;
  padding-top: 10px;
}

.dialog-footer .el-button {
  min-width: 88px;
  padding: 10px 20px;
}

.dialog-footer .el-button--primary {
  background: linear-gradient(135deg, #409eff 0%, #66b1ff 100%);
  border: none;
}

.dialog-footer .el-button--primary:hover {
  background: linear-gradient(135deg, #66b1ff 0%, #409eff 100%);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(64, 158, 255, 0.3);
}
</style>
