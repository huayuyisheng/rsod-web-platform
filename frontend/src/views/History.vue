<template>
  <div class="history-page">
    <div class="page-header">
      <div class="breadcrumb">
        <span>工作台</span>
        <span class="separator">›</span>
        <span class="active">历史记录</span>
      </div>
      <h1 class="page-title">检测历史记录</h1>
      <p class="page-subtitle">查看和管理所有的检测任务记录</p>
    </div>

    <div class="filter-bar">
      <el-date-picker
        v-model="dateRange"
        type="daterange"
        range-separator="至"
        start-placeholder="开始日期"
        end-placeholder="结束日期"
        style="width: 260px"
      />
      <el-select v-model="selectedModel" placeholder="选择模型" style="width: 150px">
        <el-option label="全部模型" value="" />
        <el-option label="pest-v1" value="pest-v1" />
        <el-option label="pest-v2" value="pest-v2" />
      </el-select>
      <el-button type="primary" @click="fetchHistory">
        <el-icon><Search /></el-icon>
        查询
      </el-button>
    </div>

    <div class="history-table">
      <el-table :data="historyList" stripe style="width: 100%" v-loading="loading">
        <el-table-column prop="id" label="任务ID" width="280" />
        <el-table-column label="原始图片" width="120">
          <template #default="{ row }">
            <el-image
              :src="row.image_url"
              style="width: 60px; height: 60px; border-radius: 4px"
              fit="cover"
              preview-teleported
            />
          </template>
        </el-table-column>
        <el-table-column label="检测结果" width="120">
          <template #default="{ row }">
            <el-image
              :src="row.result_image_url"
              style="width: 60px; height: 60px; border-radius: 4px"
              fit="cover"
              preview-teleported
            />
          </template>
        </el-table-column>
        <el-table-column prop="total_objects" label="检测目标数" width="110" />
        <el-table-column prop="model_name" label="模型" width="100" />
        <el-table-column label="创建时间" width="180">
          <template #default="{ row }">
            {{ new Date(row.created_at).toLocaleString() }}
          </template>
        </el-table-column>
        <el-table-column label="操作" width="150">
          <template #default="{ row }">
            <el-button size="small" type="primary" link @click="viewDetail(row)">查看详情</el-button>
            <el-button size="small" type="danger" link @click="deleteItem(row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <div class="pagination">
      <el-pagination
        v-model:current-page="currentPage"
        v-model:page-size="pageSize"
        :total="total"
        :page-sizes="[10, 20, 50]"
        layout="total, sizes, prev, pager, next"
        @size-change="fetchHistory"
        @current-change="fetchHistory"
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { ElMessage, ElMessageBox } from "element-plus";
import { Search } from "@element-plus/icons-vue";

const dateRange = ref([]);
const selectedModel = ref("");
const historyList = ref([]);
const loading = ref(false);
const currentPage = ref(1);
const pageSize = ref(10);
const total = ref(0);

const fetchHistory = async () => {
  loading.value = true;
  try {
    // Day3 will replace with real API call
    historyList.value = [];
    total.value = 0;
  } catch (error) {
    ElMessage.error("获取历史记录失败");
  } finally {
    loading.value = false;
  }
};

const viewDetail = (row) => {
  ElMessage.info(`查看任务 ${row.id} 的详情 - 功能开发中`);
};

const deleteItem = async (row) => {
  try {
    await ElMessageBox.confirm("确认删除该检测记录？", "提示", {
      confirmButtonText: "确定",
      cancelButtonText: "取消",
      type: "warning",
    });
    ElMessage.success("删除成功");
    fetchHistory();
  } catch {
    // user cancelled
  }
};
</script>

<style scoped>
.history-page {
  padding: 24px;
}

.page-header {
  margin-bottom: 20px;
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

.filter-bar {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
  align-items: center;
}

.history-table {
  background: #fff;
  border-radius: 8px;
  padding: 4px;
}

.pagination {
  display: flex;
  justify-content: flex-end;
  margin-top: 16px;
}
</style>