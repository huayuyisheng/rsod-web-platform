<template>
  <div class="target-page">
    <div class="page-header">
      <div class="breadcrumb">
        <span>工作台</span>
        <span class="separator">›</span>
        <span class="active">目标库</span>
      </div>
      <h1 class="page-title">检测目标库</h1>
      <p class="page-subtitle">管理可检测的目标类别信息</p>
    </div>

    <div class="target-grid" v-loading="loading">
      <div v-for="target in targets" :key="target.id" class="target-card">
        <div class="target-icon">
          <el-icon :size="28"><Aim /></el-icon>
        </div>
        <div class="target-info">
          <h4>{{ target.chinese_name }}</h4>
          <p class="target-name-en">{{ target.name }}</p>
          <p class="target-desc" v-if="target.description">{{ target.description }}</p>
        </div>
        <el-tag size="small" type="info">ID: {{ target.id }}</el-tag>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { ElMessage } from "element-plus";
import { Aim } from "@element-plus/icons-vue";
import { getTargetList } from "../api/detection";

const targets = ref([]);
const loading = ref(false);

const fetchTargets = async () => {
  loading.value = true;
  try {
    const response = await getTargetList();
    if (response.success) {
      targets.value = response.data;
    }
  } catch (error) {
    ElMessage.error("获取目标列表失败");
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchTargets();
});
</script>

<style scoped>
.target-page {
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

.target-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 16px;
}

.target-card {
  background: #fff;
  border-radius: 8px;
  padding: 20px;
  display: flex;
  align-items: flex-start;
  gap: 14px;
  transition: box-shadow 0.2s;
}

.target-card:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
}

.target-icon {
  width: 48px;
  height: 48px;
  border-radius: 10px;
  background: rgba(79, 195, 247, 0.1);
  color: #4fc3f7;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.target-info {
  flex: 1;
  min-width: 0;
}

.target-info h4 {
  font-size: 15px;
  font-weight: 600;
  color: #333;
  margin-bottom: 2px;
}

.target-name-en {
  font-size: 12px;
  color: #999;
  margin-bottom: 6px;
}

.target-desc {
  font-size: 12px;
  color: #666;
  line-height: 1.4;
}
</style>