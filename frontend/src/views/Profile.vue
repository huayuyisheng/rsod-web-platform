<template>
  <div class="profile-page">
    <div class="page-header">
      <div class="breadcrumb">
        <span>工作台</span>
        <span class="separator">›</span>
        <span class="active">个人中心</span>
      </div>
      <h1 class="page-title">个人中心</h1>
      <p class="page-subtitle">管理您的账户信息和偏好设置</p>
    </div>

    <div class="profile-content">
      <div class="profile-card">
        <div class="avatar-section">
          <el-avatar :size="80" icon="UserFilled" />
          <div class="avatar-info">
            <h3>管理员</h3>
            <p>admin@rsod.com</p>
          </div>
        </div>
        <el-divider />
        <div class="stats-row">
          <div class="stat-item">
            <span class="stat-value">0</span>
            <span class="stat-label">总检测次数</span>
          </div>
          <div class="stat-item">
            <span class="stat-value">0</span>
            <span class="stat-label">本月检测</span>
          </div>
          <div class="stat-item">
            <span class="stat-value">0</span>
            <span class="stat-label">检测目标数</span>
          </div>
        </div>
      </div>

      <div class="info-card">
        <h3 class="card-title">账户信息</h3>
        <el-form :model="userForm" label-width="80px" label-position="left">
          <el-form-item label="用户名">
            <el-input v-model="userForm.username" disabled />
          </el-form-item>
          <el-form-item label="邮箱">
            <el-input v-model="userForm.email" disabled />
          </el-form-item>
          <el-form-item label="角色">
            <el-tag>管理员</el-tag>
          </el-form-item>
          <el-form-item label="注册时间">
            <span class="text-muted">2026-05-19</span>
          </el-form-item>
        </el-form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const userForm = ref({
  username: "admin",
  email: "admin@rsod.com",
});
</script>

<style scoped>
.profile-page {
  padding: 24px;
}

.page-header {
  margin-bottom: 24px;
}

.breadcrumb {
  font-size: 13px;
  color: #999;
  margin-bottom: 8px;
}

.breadcrumb .separator {
  margin: 0 6px;
}

.breadcrumb .active {
  color: #333;
}

.page-title {
  font-size: 22px;
  font-weight: 600;
  color: #1a1a2e;
  margin-bottom: 6px;
}

.page-subtitle {
  font-size: 14px;
  color: #666;
}

.profile-content {
  display: flex;
  gap: 20px;
}

.profile-card {
  width: 320px;
  background: #fff;
  border-radius: 8px;
  padding: 24px;
  flex-shrink: 0;
}

.avatar-section {
  display: flex;
  align-items: center;
  gap: 16px;
}

.avatar-info h3 {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 4px;
}

.avatar-info p {
  font-size: 13px;
  color: #999;
}

.stats-row {
  display: flex;
  justify-content: space-around;
}

.stat-item {
  text-align: center;
}

.stat-value {
  display: block;
  font-size: 24px;
  font-weight: 700;
  color: #4fc3f7;
}

.stat-label {
  font-size: 12px;
  color: #999;
  margin-top: 4px;
}

.info-card {
  flex: 1;
  background: #fff;
  border-radius: 8px;
  padding: 24px;
}

.card-title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 20px;
}

.text-muted {
  color: #999;
  font-size: 14px;
}
</style>