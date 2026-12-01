<template>
  <TrumsWrapper>
    <el-tabs v-model="activeTab" type="border-card">
      <el-tab-pane label="Daftar Invoice" name="invoice">
        <Suspense v-if="activeTab === 'invoice'">
          <InvoiceTable
            :params-column="{ type: ['out'], status: [], payment_method: [] }"
            type="finance"
            :fetch-key="'invoice-data'"
          />
          <template #fallback>
            <div class="py-6 text-sm text-gray-500">Memuat daftar invoice...</div>
          </template>
        </Suspense>
      </el-tab-pane>
      <el-tab-pane label="Laporan Invoice" name="report">
        <Suspense v-if="activeTab === 'report'">
          <InvoiceReport
            :params-column="{ type: ['out'], status: [], payment_method: [] }"
            type="finance"
            :fetch-key="'invoice-report'"
          />
          <template #fallback>
            <div class="py-6 text-sm text-gray-500">Memuat laporan invoice...</div>
          </template>
        </Suspense>
      </el-tab-pane>
    </el-tabs>
  </TrumsWrapper>
</template>

<script lang="tsx" setup>
import InvoiceTable from "./components/InvoiceTable.vue";
import InvoiceReport from "./components/InvoiceReport.vue";

const activeTab = ref("invoice");

onMounted(() => {
  // fetchData();
});
</script>
