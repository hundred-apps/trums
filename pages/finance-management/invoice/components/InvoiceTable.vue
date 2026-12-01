<template>
  <el-row v-if="dashboard" :gutter="16">
    <el-col :xs="24" :sm="12" :md="12" class="mb-4">
      <div class="statistic-card">
        <el-statistic :value="statistic.data.value?.data.total_nominal ?? 0">
          <template #title>
            <div
              style="display: inline-flex; align-items: center"
              class="text-green-500"
            >
              Total Invoice
              <el-tooltip
                effect="dark"
                content="Number of users who logged into the product in one day"
                placement="top"
              >
                <el-icon style="margin-left: 4px" :size="12">
                  <Warning />
                </el-icon>
              </el-tooltip>
            </div>
          </template>
        </el-statistic>
      </div>
    </el-col>
    <el-col :xs="24" :sm="12" :md="12" class="mb-4">
      <div class="statistic-card">
        <el-statistic :value="statistic.data.value?.data.total_received ?? 0">
          <template #title>
            <div
              style="display: inline-flex; align-items: center"
              class="text-red-500"
            >
              Total Harus Di Bayar
              <el-tooltip
                effect="dark"
                content="Number of users who logged into the product in one month"
                placement="top"
              >
                <el-icon style="margin-left: 4px" :size="12">
                  <Warning />
                </el-icon>
              </el-tooltip>
            </div>
          </template>
        </el-statistic>
      </div>
    </el-col>
    <el-col :xs="24" :sm="12" :md="12" class="mb-4">
      <div class="statistic-card">
        <el-statistic :value="statistic.data.value?.data.total_paid ?? 0">
          <template #title>
            <div
              style="display: inline-flex; align-items: center"
              class="text-blue-500"
            >
              Telah Di Bayar
              <el-tooltip
                effect="dark"
                content="Number of users who logged into the product in one month"
                placement="top"
              >
                <el-icon style="margin-left: 4px" :size="12">
                  <Warning />
                </el-icon>
              </el-tooltip>
            </div>
          </template>
        </el-statistic>
      </div>
    </el-col>
    <el-col :xs="24" :sm="12" :md="12" class="mb-4">
      <div class="statistic-card">
        <el-statistic :value="statistic.data.value?.data.total_invoices ?? 0">
          <template #title>
            <div
              style="display: inline-flex; align-items: center"
              class="text-black-500"
            >
              Total Data Invoice
              <el-tooltip
                effect="dark"
                content="Number of users who logged into the product in one month"
                placement="top"
              >
                <el-icon style="margin-left: 4px" :size="12">
                  <Warning />
                </el-icon>
              </el-tooltip>
            </div>
          </template>
        </el-statistic>
      </div>
    </el-col>
  </el-row>
  <div class="flex items-center gap-3 my-3">
    <el-input
      v-model="request_search.keyword"
      size="default"
      placeholder="Cari invoice..."
      clearable
      style="width: 300px"
    />
    <el-dropdown v-if="mode == 'edit'" @command="handleNewInvoice">
      <el-button
        type="primary"
        v-if="canAccess('invoices-create', data?.privilege ?? [])"
      >
        Buat Invoice<el-icon class="el-icon--right"><arrow-down /></el-icon>
      </el-button>
      <template #dropdown>
        <el-dropdown-menu>
          <el-dropdown-item command="tunggal"
            >Buat Invoice Tunggal</el-dropdown-item
          >
          <el-dropdown-item command="termin"
            >Buat Invoice Termin</el-dropdown-item
          >
        </el-dropdown-menu>
      </template>
    </el-dropdown>
    <!-- <NuxtLink
      v-if="canAccess('invoices-create', data?.privilege ?? [])"
      class="el-button el-button--primary el-button--default"
      :href="
        type == 'finance' ? '/finance-management/invoice/add' : '/invoicing/add'
      "
    >
      Buat Invoice Baru
    </NuxtLink> -->
    <el-button
      size="default"
      :loading-icon="Eleme"
      :icon="Eleme"
      :loading="status === 'pending'"
      @click="refreshData"
      style="margin-left: 0px"
    >
      Muat Ulang
    </el-button>
    <el-date-picker
      v-model="exportDateRange"
      type="daterange"
      unlink-panels
      range-separator="s/d"
      start-placeholder="Tanggal Invoice Mulai"
      end-placeholder="Tanggal Invoice Akhir"
      :shortcuts="shortcutDate"
      size="default"
      style="width: 280px; max-width: 100%"
    />
    <el-button
      size="default"
      :icon="Download"
      :loading="exportLoading"
      @click="exportToExcel"
    >
      Export Excel
    </el-button>
    <el-button
      v-if="hasSelected"
      type="danger"
      :disabled="!hasSelected"
      @click="batchDelete"
    >
      Hapus yang Dipilih
    </el-button>
  </div>
  <div class="flex flex-wrap items-center gap-3 my-3">
    <el-date-picker
      v-model="ruleFormFilter.dateInvoice"
      type="daterange"
      unlink-panels
      range-separator="To"
      start-placeholder="Tanggal Invoice Mulai"
      end-placeholder="Tanggal Invoice Akhir"
      :shortcuts="shortcutDate"
      size="default"
      style="width: 220px; max-width: 100%; flex: 1 1 220px"
    />
    <el-date-picker
      v-model="ruleFormFilter.dueDateInvoice"
      type="daterange"
      unlink-panels
      range-separator="To"
      start-placeholder="Tenggat Waktu Mulai"
      end-placeholder="Tenggat Waktu Akhir"
      :shortcuts="shortcutDate"
      size="default"
      style="width: 220px; max-width: 100%; flex: 1 1 220px"
    />
    <el-button
      size="default"
      class="button-new-tag"
      :icon="Plus"
      @click="visibleFilter = true"
      >Filter</el-button
    >
    <template v-for="(tag, i) in request_search.column" :key="i">
      <el-tag
        size="large"
        @close="handleClose(key, 'column')"
        v-for="[key, value] in Object.entries(tag).filter(
          ([k, v]) => !excludeFilterView.includes(k) && !filterIsEmpty(v)
        )"
        closable
        type="info"
      >
        {{ availableColumn.findLast((value) => value.dataKey == key)?.title }}
      </el-tag>
    </template>
    <el-tag
      size="large"
      @close="handleClose(key, 'filter')"
      v-if="request_search.filter != null"
      v-for="[key, value] in Object.entries(request_search.filter).filter(
        ([k, v]) => k !== 'type' && !filterIsEmpty(v)
      )"
      closable
      type="info"
    >
      {{
        availableColumn.findLast((value) => value.dataKey == key)?.title ??
        filterLabel(key)
      }}
    </el-tag>
  </div>

  <TrumsDragScrollTable>
    <customTable
      :columns="filteredColumns"
      :data="data?.data ?? []"
      :loading="status == 'pending'"
      @sort-change="onSort"
      @selection-change="handleSelectionChange"
    />
  </TrumsDragScrollTable>
  <div class="flex justify-end mt-3">
    <el-pagination
      background
      layout="prev, pager, next, sizes, total"
      :total="data?.total_data"
      :current-page="data?.current_page"
      @current-change="handlePageChange"
      @size-change="handleSizeChange"
    />
  </div>

  <el-drawer v-model="visibleFilter" :show-close="false">
    <template #header="{ close, titleId, titleClass }">
      <h4 :id="titleId" :class="titleClass">Filter</h4>
      <el-button type="danger" @click="close">
        <el-icon class="el-icon--left"><CircleCloseFilled /></el-icon>
        Close
      </el-button>
    </template>
    <el-form
      ref="ruleFormRef"
      style="max-width: 600px"
      :model="ruleFormFilter"
      label-width="auto"
      class="demo-ruleForm"
      size="default"
      status-icon
      :label-position="labelPositionFormFilter"
    >
      <el-form-item label="INQ.Numbers" prop="inq_numbers">
        <el-input
          v-model="ruleFormFilter.inq_numbers"
          placeholder="Cari INQ.Numbers"
          clearable
        />
      </el-form-item>
      <el-form-item label="Customer" prop="customer_id">
        <el-select
          v-model="ruleFormFilter.customer_id"
          multiple
          filterable
          remote
          reserve-keyword
          placeholder="Cari Customer"
          :remote-method="remoteSearchCustomer"
          :loading="loadingFilter"
          style="width: 100%"
        >
          <el-option
            v-for="item in optionsCustomer"
            :key="item.value"
            :label="item.label"
            :value="item.value"
          />
        </el-select>
      </el-form-item>
      <el-form-item label="Invoice Total">
        <el-col :span="11">
          <el-input-number
            style="width: 100%"
            v-model="ruleFormFilter.amount_start"
            :min="1"
          />
        </el-col>
        <el-col :span="2" class="text-center">
          <span class="text-gray-500">-</span>
        </el-col>
        <el-col :span="11">
          <el-input-number
            style="width: 100%"
            v-model="ruleFormFilter.amount_end"
            :min="1"
          />
        </el-col>
      </el-form-item>
      <el-form-item label="Status" prop="status">
        <el-select
          v-model="ruleFormFilter.status"
          multiple
          collapse-tags
          placeholder="Select"
          style="width: 100%"
          :loading="loadingFilter"
        >
          <el-option
            v-for="item in paymentStatuses"
            :key="item.value"
            :label="item.label"
            :value="item.value"
          />
        </el-select>
      </el-form-item>
      <el-form-item label="Metode Pembayaran" prop="payment_method">
        <el-select
          v-model="ruleFormFilter.payment_method"
          multiple
          collapse-tags
          placeholder="Select"
          style="width: 100%"
          :loading="loadingFilter"
        >
          <el-option
            v-for="item in paymentStatuses"
            :key="item.value"
            :label="item.label"
            :value="item.value"
          />
        </el-select>
      </el-form-item>
    </el-form>
    <div class="demo-drawer__footer">
      <el-button @click="cancelFilter">Batal</el-button>
      <el-button type="primary" :loading="loading" @click="onFilter">
        {{ loading ? "Loading ..." : "Terapkan" }}
      </el-button>
    </div>
  </el-drawer>
</template>

<script lang="tsx" setup>
import { ElIcon, ElPopover, NuxtLink } from "#components";
import {
  Filter,
  Plus,
  Setting,
  SetUp,
  Eleme,
  CircleCloseFilled,
  ArrowDown,
  Warning,
  Download,
} from "@element-plus/icons-vue";
import {
  ElCheckbox,
  ElCheckboxGroup,
  ElDropdown,
  ElDropdownItem,
  ElDropdownMenu,
  ElTag,
  TableV2FixedDir,
  type CheckboxValueType,
  type FormInstance,
  type FormProps,
} from "element-plus";
import type { ColumnTable } from "~/types/ColumnTable";
import { PaymentMethod, PaymentStatus } from "~/types/finance/bill";
import type { Invoice, StatisticInvoice } from "~/types/finance/invoice";
import {
  OrderColumn,
  StatisticTable,
  type RequestSearch,
  type RequestStatistic,
} from "~/types/request_search";
import type { ResponsePagination } from "~/types/response_pagination";
import SelectionCell from "~/components/trums/table/SelectionCell.vue";
import type { BaseResponse } from "~/types/response";
import type { Contact } from "~/types/contact";
import { canAccess } from "#imports";
import customTable from "~/components/trums/table/customTable.vue";
import type { Canvassing } from "~/types/scm/canvasing";
import ExcelJS from "exceljs";

interface Props {
  paramsColumn?: Record<string, any>;
  dashboard?: boolean;
  fetchKey?: string;
  mode?: "edit" | "view";
  type?: "finance" | "invoicing";
  view?: "invoice" | "bill";
}

const { isMobile } = useDevice();

const props = withDefaults(defineProps<Props>(), {
  dashboard: true,
  mode: "edit",
  type: "finance",
  fetchKey: "fetch-invoice",
  view: "invoice",
});

interface formFilter {
  dateInvoice: string;
  dueDateInvoice: string;
  inq_numbers: string;
  customer_id: string[];
  customer_name: string[];
  amount_start: number;
  amount_end: number;
  status: string[];
  payment_method: string[];
}

interface ListItem {
  label: string;
  value: string;
}

const paymentStatuses = [
  {
    label: PaymentStatus.DRAFT.toUpperCase(),
    value: PaymentStatus.DRAFT,
  },
  {
    label: PaymentStatus.RECEIVED.toUpperCase(),
    value: PaymentStatus.RECEIVED,
  },
  {
    label: PaymentStatus.PAID.toUpperCase(),
    value: PaymentStatus.PAID,
  },
  {
    label: PaymentStatus.UNPAID.toUpperCase(),
    value: PaymentStatus.UNPAID,
  },
];
const paymentMethods = [
  {
    label: PaymentMethod.BankTransfer.toUpperCase(),
    value: PaymentMethod.BankTransfer,
  },
  {
    label: PaymentMethod.Cash.toUpperCase(),
    value: PaymentMethod.Cash,
  },
  {
    label: PaymentMethod.Giro.toUpperCase(),
    value: PaymentMethod.Giro,
  },
];

const visibleFilter = ref(false);
const loadingFilter = ref<boolean>(false);
const loading = ref<boolean>(false);
const exportDateRange = ref<[Date, Date] | "">("");
const exportLoading = ref<boolean>(false);

const popoverRef = ref();

const selectedInvoices = ref<Invoice[]>([]);

const optionsCustomer = ref<ListItem[]>([]);

const ruleFormRefFilter = ref<FormInstance>();
const ruleFormFilter = reactive<formFilter>({
  dateInvoice: "",
  dueDateInvoice: "",
  inq_numbers: "",
  customer_id: [],
  customer_name: [],
  amount_start: 0,
  amount_end: 0,
  status: [PaymentStatus.DRAFT],
  payment_method: [PaymentMethod.BankTransfer],
});

const labelPositionFormFilter = ref<FormProps["labelPosition"]>("top");

const shortcutDate = [
  {
    text: "This month",
    value: [new Date(), new Date()],
  },
  {
    text: "This year",
    value: () => {
      const end = new Date();
      const start = new Date(new Date().getFullYear(), 0);
      return [start, end];
    },
  },
  {
    text: "Last 6 months",
    value: () => {
      const end = new Date();
      const start = new Date();
      start.setMonth(start.getMonth() - 6);
      return [start, end];
    },
  },
];

const request_search = ref<RequestSearch>({
  keyword: "",
  column: [
    {
      // type: ["out"],
      // status: [],
      // payment_method: [],
      ...props.paramsColumn,
    },
  ],
  limit: "10",
  offset: "1",
  table: "invoices",
  sort: {
    column: "created_at",
    order: OrderColumn.DESC,
  },
  flag: "list",
});

type InvoiceReport = Invoice & {
  total_harga_beli: number;
  total_harga_jual: number;
  biaya_lain_lain: number;
  total_fee: number;
  tr_memo?: Canvassing;
  profit: number;
};

const invoiceReport = ref<InvoiceReport[]>([]);

const { data, status, refresh } = await useAsyncData(
  props.fetchKey,
  async () => {
    const res = await useFetchApi<ResponsePagination<Invoice[]>>(
      `/search`,
      props.fetchKey,
      "post",
      request_search.value
    );
    return res.data.value;
  }
);

const request_statistic = ref<RequestStatistic>({
  table: StatisticTable.invoices,
  type: "out",
});

const statistic = await useFetchApi<ResponsePagination<StatisticInvoice>>(
  `/statistic`,
  "invoice-statistic",
  "post",
  request_statistic.value
);

const handleClose = (tag: string, type: string) => {
  console.log("close tag", tag);
  if (type == "column") {
    for (let index = 0; index < request_search.value.column.length; index++) {
      const element = request_search.value.column[index];
      request_search.value.column[index][tag] = [];
    }
  } else {
    if (tag === "invoice_date") ruleFormFilter.dateInvoice = "";
    if (tag === "due_date") ruleFormFilter.dueDateInvoice = "";
    request_search.value.filter[tag] = null;
  }
};

const cancelFilter = () => {
  ruleFormRefFilter.value?.resetFields();
  visibleFilter.value = false;
};

const filterIsEmpty = (val: unknown) => {
  if (val == null) return true;
  if (typeof val === "string") return val.trim() === "";
  if (Array.isArray(val)) return val.length === 0;
  if (typeof val === "object") return Object.keys(val).length === 0;
  return false;
};

const filterLabel = (key: string) => {
  const map: Record<string, string> = {
    invoice_date: "Tanggal Invoice",
    due_date: "Tenggat Waktu",
    total_amount: "Total Invoice",
    inq_numbers: "INQ.Numbers",
  };
  return map[key] ?? key;
};

const excludeFilterView = ref<string[]>(["type", "reference", "reference_id"]);
const columnsSelected = ref<string[]>([
  "selection",
  "unique_code",
  "invoice_date",
  "due_date",
  "publisher",
  "customer_id",
  "sourcing_document",
  "inq_numbers",
  "total_amount",
  "status",
  "payment_method",
  "operations",
  "setup",
]);

const availableColumn = computed(() => {
  let columns: ColumnTable<InvoiceReport>[] = [
    {
      key: "unique_code",
      title: "Nomor Invoice",
      dataKey: "unique_code",
      width: 200,
      fixed: isMobile ? undefined : true,

      cellRenderer: ({ rowData: row }) => (
        <div class={"flex items-end"}>
          <NuxtLink
            href={
              props.type === "invoicing"
                ? `/invoicing/${row.unique_id}`
                : `/finance-management/invoice/${row.unique_id}`
            }
            class="text-blue-500"
          >
            {row.unique_code}
          </NuxtLink>
        </div>
      ),
    },
    // {
    //   key: "publisher",
    //   title: "Penerbit",
    //   dataKey: "publisher",
    //   fixed: isMobile ? undefined : true,
    //   cellRenderer: ({ rowData }: { rowData: Invoice }) => (
    //     <span>{rowData.vendor?.name}</span>
    //   ),
    // },
    {
      key: "customer_id",
      title: props.view == "invoice" ? "Customer" : "Vendor",
      dataKey: "customer_id",
      fixed: isMobile ? undefined : true,
      width: 300,
      class: "stay-on-top",
      cellRenderer: ({ rowData }: { rowData: InvoiceReport }) => (
        <span>
          {props.view == "invoice"
            ? rowData.customer_name
            : rowData.vendor?.name}
        </span>
      ),
    },
    {
      key: "sourcing_document",
      title: "No.PO",
      dataKey: "sourcing_document",
      width: 120,
      cellRenderer: ({ rowData }: { rowData: InvoiceReport }) => {
        // const total = row.items?.reduce((sum: any, item: { total_amount: any }) => sum + (item.total_amount || 0), 0) || 0
        return (
          <NuxtLink
            target={"_blank"}
            class={"text-blue-600 cursor-pointer"}
            href={
              rowData.data_reference
                ? `/sales/order/${rowData.data_reference.unique_id}`
                : "/error/404"
            }
          >
            {rowData.data_reference?.sourcing_document ?? ""}
          </NuxtLink>
        );
      },
    },
    {
      key: "inq_numbers",
      title: "INQ.Numbers",
      dataKey: "inq_numbers",
      width: 200,
      cellRenderer: ({ rowData }: { rowData: InvoiceReport }) => {
        const inqNumbers = getInvoiceInqNumbers(rowData);
        if (inqNumbers.length === 0) return <span>-</span>;
        return (
          <div class="flex flex-wrap gap-1">
            {inqNumbers.map((inqNumber) => (
              <ElTag key={inqNumber} size="small">
                {inqNumber}
              </ElTag>
            ))}
          </div>
        );
      },
    },
    {
      key: "invoice_date",
      title: "Tanggal Invoice",
      dataKey: "invoice_date",
      width: 170,
      sortable: true,
      cellRenderer: ({ rowData }: { rowData: InvoiceReport }) => (
        <span>
          {rowData.invoice_date == 0
            ? "-"
            : formatLocalDate(rowData.invoice_date!)}
        </span>
      ),
    },
    {
      key: "due_date",
      title: "Jatuh Tempo",
      dataKey: "due_date",
      width: 170,
      sortable: true,
      cellRenderer: ({ rowData }: { rowData: InvoiceReport }) => (
        <span>
          {rowData.due_date == 0 || rowData.due_date == null
            ? "-"
            : formatLocalDate(rowData.due_date!)}
        </span>
      ),
    },

    {
      key: "total_amount",
      title: "Total Invoice",
      dataKey: "total_amount",
      width: 150,
      sortable: true,
      cellRenderer: ({ rowData }: { rowData: InvoiceReport }) => {
        // const total = row.items?.reduce((sum: any, item: { total_amount: any }) => sum + (item.total_amount || 0), 0) || 0
        return <span>{currency(rowData.paid_amount || 0)}</span>;
      },
    },

    {
      key: "status",
      title: "Status",
      dataKey: "status",
      width: 150,
      align: "center",
      cellRenderer: ({ rowData: row }) => renderStatusTag(row.status),
      headerCellRenderer: () => (
        <div class="flex items-center justify-center">
          <span class="mr-2 text-xs">Status</span>
          <ElPopover ref={popoverRef} trigger="click" {...{ width: 200 }}>
            {{
              default: () => (
                <div class="filter-wrapper">
                  <div class="filter-group flex flex-col">
                    <ElCheckboxGroup
                      v-model={request_search.value.column[0].status}
                    >
                      <ElCheckbox
                        key={PaymentStatus.DRAFT}
                        value={PaymentStatus.DRAFT}
                        label={PaymentStatus.DRAFTVIEW}
                      />
                      <ElCheckbox
                        key={PaymentStatus.RECEIVED}
                        value={PaymentStatus.RECEIVED}
                        label={PaymentStatus.RECEIVEDVIEW}
                      />
                      <ElCheckbox
                        key={PaymentStatus.PAIDVIEW}
                        value={PaymentStatus.PAIDVIEW}
                        label={PaymentStatus.PAIDVIEW}
                      />
                      <ElCheckbox
                        key={PaymentStatus.UNPAID}
                        value={PaymentStatus.UNPAID}
                        label={PaymentStatus.UNPAIDVIEW}
                      />
                    </ElCheckboxGroup>
                  </div>
                </div>
              ),
              reference: () => (
                <ElIcon class="cursor-pointer">
                  <Filter />
                </ElIcon>
              ),
            }}
          </ElPopover>
        </div>
      ),
    },
    {
      key: "received_date",
      title: "Tanggal Diterima",
      dataKey: "received_date",
      width: 150,
      sortable: true,

      cellRenderer: ({ rowData }: { rowData: InvoiceReport }) => (
        <span>
          {rowData.received_date
            ? formatLocalDate(rowData.received_date!)
            : "-"}
        </span>
      ),
    },
    {
      key: "payment_method",
      title: "Pembayaran",
      dataKey: "payment_method",
      width: 150,
      align: "center",
      cellRenderer: ({ rowData: row }) =>
        renderPaymentMethod(row.payment_method),
      headerCellRenderer: () => (
        <div class="flex items-center justify-center">
          <span class="mr-2 text-xs">Pembayaran</span>
          <ElPopover ref={popoverRef} trigger="click" {...{ width: 200 }}>
            {{
              default: () => (
                <div class="filter-wrapper">
                  <div class="filter-group flex flex-col">
                    <ElCheckboxGroup
                      v-model={request_search.value.column[0].payment_method}
                    >
                      <ElCheckbox
                        key={PaymentMethod.BankTransfer}
                        value={PaymentMethod.BankTransfer}
                        label={PaymentMethod.BankTransfer.toUpperCase()}
                      />
                      <ElCheckbox
                        key={PaymentMethod.Giro}
                        value={PaymentMethod.Giro}
                        label={PaymentMethod.Giro.toUpperCase()}
                      />
                      <ElCheckbox
                        key={PaymentMethod.Cash}
                        value={PaymentMethod.Cash}
                        label={PaymentMethod.Cash.toUpperCase()}
                      />
                    </ElCheckboxGroup>
                  </div>
                </div>
              ),
              reference: () => (
                <ElIcon class="cursor-pointer">
                  <Filter />
                </ElIcon>
              ),
            }}
          </ElPopover>
        </div>
      ),
    },
  ];

  if (props.mode == "edit") {
    columns.push({
      key: "operations",
      title: "Aksi",
      // cellRenderer: ({ rowData }: { rowData: Invoice }) => (
      //   <>
      //     <el-button size="small" onClick={() => onEdit(rowData)}>
      //       Edit
      //     </el-button>
      //     <el-button
      //       size="small"
      //       type="danger"
      //       onClick={() => onDelete([rowData.unique_id])}
      //     >
      //       Hapus
      //     </el-button>
      //   </>
      // ),
      cellRenderer: ({ rowData }) => {
        const onCommand = (command: string) => {
          if (command === "edit") {
            onEdit(rowData);
          }
          if (command === "delete") {
            onDelete([rowData.unique_id]);
          }
        };

        return (
          <ElDropdown onCommand={onCommand} hideOnClick={false}>
            {{
              default: () => (
                <span class="cursor-pointer text-primary">
                  <ElIcon>
                    <Setting />
                  </ElIcon>
                </span>
              ),
              dropdown: () => (
                <ElDropdownMenu>
                  <ElDropdownItem command="edit">Edit</ElDropdownItem>
                  <ElDropdownItem
                    class={"text-red-600"}
                    command="delete"
                    divided
                  >
                    Delete
                  </ElDropdownItem>
                </ElDropdownMenu>
              ),
            }}
          </ElDropdown>
        );
      },
      width: 70,
      align: "center",
    });
  }

  columns.push({
    title: "Setup",
    key: "setup",
    width: 50,
    fixed: TableV2FixedDir.RIGHT,
  });
  // Add selection column
  columns.unshift({
    key: "selection",
    width: 50,
    maxWidth: 50,
    align: "center",
    fixed: true,
    cellRenderer: ({ rowData }) => {
      const onChange = (value: CheckboxValueType) => (rowData.checked = value);
      return <SelectionCell value={rowData.checked} onChange={onChange} />;
    },
    headerCellRenderer: () => {
      const _data = unref(data.value);
      const onChange = (value: CheckboxValueType) =>
        (data.value!.data = (_data?.data ?? []).map((row: any) => {
          row.checked = value;
          return row;
        }));
      const allSelected = _data?.data.every((row: any) => row.checked) ?? false;
      const containsChecked =
        _data?.data.some((row: any) => row.checked) ?? false;

      return (
        <SelectionCell
          value={allSelected}
          interminate={containsChecked && !allSelected}
          onChange={onChange}
        />
      );
    },
  });

  // Add column setup
  columns[columns.length - 1].headerCellRenderer = () => {
    return (
      <div class="flex items-center justify-center">
        <span class="mr-2 text-xs"></span>
        <ElPopover ref={popoverRef} trigger="click" {...{ width: 200 }}>
          {{
            default: () => (
              <div class="filter-wrapper">
                <div class="filter-group flex flex-col">
                  <ElCheckboxGroup v-model={columnsSelected.value}>
                    {columns
                      .filter((c) => c.key !== "selection" && c.key !== "setup")
                      .map((c) => (
                        <ElCheckbox
                          key={c.key}
                          value={c.key!.toString()}
                          label={c.title}
                        />
                      ))}
                  </ElCheckboxGroup>
                </div>
              </div>
            ),
            reference: () => (
              <ElIcon class="cursor-pointer">
                <SetUp />
              </ElIcon>
            ),
          }}
        </ElPopover>
      </div>
    );
  };
  return columns;
});

const getOptionColumn = () => {};

// Filter columns based on selection
const filteredColumns = computed(() => {
  return availableColumn.value.filter((col) =>
    columnsSelected.value.includes(col.key!.toString())
  );
});

const hasSelected = computed(() => {
  return data.value?.data.some((item) => item.checked);
});

const renderStatusTag = (status: PaymentStatus | null) => {
  console.log("status", status);
  if (!status) return <></>;

  switch (status.toLowerCase()) {
    case "draft":
      return <ElTag type="info">{status.toUpperCase()}</ElTag>;
    case "paid":
      return <ElTag type="primary">{status.toUpperCase()}</ElTag>;
    case "unpaid":
      return <ElTag type="success">{status.toUpperCase()}</ElTag>;
    case "received":
      return <ElTag type="danger">{status.toUpperCase()}</ElTag>;
    default:
      return <ElTag>{status.toUpperCase()}</ElTag>;
  }
};

const renderPaymentMethod = (method: PaymentMethod | null) => {
  if (!method) return <>-</>;

  switch (method.toLowerCase()) {
    case "transfer":
      return <ElTag type="success">{method.toUpperCase()}</ElTag>;
    case "cash":
      return <ElTag type="warning">{method.toUpperCase()}</ElTag>;
    case "credit":
      return <ElTag type="danger">{method.toUpperCase()}</ElTag>;
    default:
      return <ElTag>{method.toUpperCase()}</ElTag>;
  }
};

// Delete invoice
const onDelete = async (uniques: string[]) => {
  try {
    await ElMessageBox.confirm(
      `Apakah Anda yakin ingin menghapus invoice?`,
      "Konfirmasi Hapus",
      { type: "warning" }
    );

    const response = await useFetchApi<BaseResponse<any>>(
      "/invoice-delete",
      "delete-invoice",
      "post",
      uniques
    );
    if (response.status.value == "success") {
      ElMessage.success("Invoice berhasil dihapus");
      refreshData();
    }
  } catch (error) {
    // User canceled or error occurred
  }
};

// Batch delete
const batchDelete = async () => {
  const ids: string[] = [];
  for (let index = 0; index < (data.value?.data ?? []).length; index++) {
    const element = data.value?.data[index];
    if (element?.checked) {
      ids.push(element.unique_id);
    }
  }
  onDelete(ids);
};

const handleNewInvoice = (command: string) => {
  if (command == "tunggal") {
    window.location.href = "/finance-management/invoice/add?is_termin=0";
  } else {
    window.location.href = "/finance-management/invoice/add?is_termin=1";
  }
};

// Edit invoice
const onEdit = (invoice: Invoice) => {
  //   const uniqueId = useCookie("unique_id");
  //   uniqueId.value = invoice.unique_id;
  //   router.push(`/finance-management/invoice/add`);
  if (props.type == "finance") {
    window.location.href = `/finance-management/invoice/add?id=${invoice.unique_id}`;
  } else {
    window.location.href = `/invoicing/add?id=${invoice.unique_id}`;
  }
};

const onSort = (sortBy: { order: string; prop: string }) => {
  request_search.value.sort = {
    column: sortBy.prop,
    order:
      sortBy.order === OrderColumn.ASCENDING
        ? OrderColumn.ASC
        : OrderColumn.DESC,
  };
};

watchDebounced(
  () => request_search.value,
  () => refreshData(),
  { debounce: 500, deep: true, immediate: true }
);

watchDebounced(
  () => [ruleFormFilter.dateInvoice, ruleFormFilter.dueDateInvoice],
  () => syncDateFilter(),
  { debounce: 500, deep: true }
);

const handleSelectionChange = (selection: Invoice[]) => {
  selectedInvoices.value = selection;
};

const handlePageChange = (page: number) => {
  request_search.value.offset = `${page}`;
  refreshData();
};

// Handle page size change
const handleSizeChange = (size: number) => {
  request_search.value.limit = `${size}`;
  refreshData();
};

const remoteSearchCustomer = (query: string) => {
  if (!query) return;
  loadingFilter.value = true;
  try {
    const request_contact = { ...request_search.value };
    request_contact.column = [];
    request_contact.table = "contacts";
    request_contact.keyword = query;
    request_contact.flag = "form";

    useFetchApi<ResponsePagination<Contact>>(
      "/search",
      "search-customer",
      "post",
      request_contact
    ).then((response) => {
      if (response.status.value == "success") {
        const contacts: Contact[] = (response.data.value?.data ??
          []) as Contact[];
        if (contacts.length > 0) {
          optionsCustomer.value = contacts.map((value) => ({
            value: value.unique_id,
            label: value.name,
          }));

          console.log("option customer", optionsCustomer.value);
        }
      }
    });
  } catch (error) {
    console.error("Failed to fetch customers", error);
  } finally {
    loadingFilter.value = false;
  }
};

const hasDateRange = (value: unknown): value is [Date, Date] =>
  Array.isArray(value) && value.length === 2 && !!value[0] && !!value[1];

const syncDateFilter = () => {
  const nextFilter = { ...(request_search.value.filter || {}) };

  if (hasDateRange(ruleFormFilter.dateInvoice)) {
    nextFilter.invoice_date = {
      min: new Date(ruleFormFilter.dateInvoice[0]).getTime() / 1000,
      max: new Date(ruleFormFilter.dateInvoice[1]).getTime() / 1000,
    };
  } else {
    delete nextFilter.invoice_date;
  }

  if (hasDateRange(ruleFormFilter.dueDateInvoice)) {
    nextFilter.due_date = {
      min: new Date(ruleFormFilter.dueDateInvoice[0]).getTime() / 1000,
      max: new Date(ruleFormFilter.dueDateInvoice[1]).getTime() / 1000,
    };
  } else {
    delete nextFilter.due_date;
  }

  request_search.value.filter = Object.keys(nextFilter).length
    ? nextFilter
    : undefined;
};

const formatExportFileDate = (date: Date) => {
  const year = date.getFullYear();
  const month = `${date.getMonth() + 1}`.padStart(2, "0");
  const day = `${date.getDate()}`.padStart(2, "0");
  return `${year}-${month}-${day}`;
};

const getExportDateRange = () => {
  if (!hasDateRange(exportDateRange.value)) return null;
  const [rawStart, rawEnd] = exportDateRange.value as [Date, Date];
  const start = new Date(rawStart);
  const end = new Date(rawEnd);
  if (Number.isNaN(start.getTime()) || Number.isNaN(end.getTime())) return null;
  start.setHours(0, 0, 0, 0);
  end.setHours(23, 59, 59, 999);
  return [start, end] as [Date, Date];
};

const buildExportPayload = () => {
  const range = getExportDateRange();
  if (!range) throw new Error("Rentang tanggal export tidak valid");

  const [start, end] = range;
  const nextFilter = { ...(request_search.value.filter || {}) };
  nextFilter.invoice_date = {
    min: Math.floor(start.getTime() / 1000),
    max: Math.floor(end.getTime() / 1000),
  };

  return {
    ...request_search.value,
    filter: nextFilter,
    column: JSON.parse(JSON.stringify(request_search.value.column || [])),
    sort: request_search.value.sort
      ? { ...request_search.value.sort }
      : request_search.value.sort,
    limit: "100",
    offset: "1",
    flag: "list",
  } as RequestSearch;
};

const fetchExportInvoices = async () => {
  const rows: Invoice[] = [];
  let offset = 1;
  let totalData = Infinity;
  const exportDate = Date.now();

  while (true) {
    const payload = buildExportPayload();
    payload.offset = `${offset}`;

    const response = await useFetchApi<ResponsePagination<Invoice[]>>(
      `/search`,
      `export-invoice-${exportDate}-${offset}`,
      "post",
      payload
    );

    if (response.status.value !== "success") {
      throw new Error("Gagal mengambil data invoice untuk export");
    }

    const pageData = response.data.value?.data ?? [];
    const pageLimit = Number(response.data.value?.limit || payload.limit || 100);
    const pageTotal = Number(response.data.value?.total_data ?? 0);
    const currentPage = Number(response.data.value?.current_page || offset);

    rows.push(...pageData);
    totalData = Number.isFinite(pageTotal) ? pageTotal : rows.length;

    if (pageData.length === 0) break;
    if (currentPage * pageLimit >= totalData) break;
    if (offset > 500) break;
    offset += 1;
  }

  return rows;
};

const exportToExcel = async () => {
  if (exportLoading.value) return;

  if (!hasDateRange(exportDateRange.value)) {
    ElMessage.warning("Pilih tanggal invoice awal dan akhir terlebih dahulu");
    return;
  }

  exportLoading.value = true;
  try {
    const rows = await fetchExportInvoices();

    if (rows.length === 0) {
      ElMessage.warning("Tidak ada data invoice pada rentang tanggal tersebut");
      return;
    }

    const range = getExportDateRange();
    if (!range) {
      ElMessage.warning("Rentang tanggal export tidak valid");
      return;
    }
    const [startDate, endDate] = range;
    const workbook = new ExcelJS.Workbook();
    const worksheet = workbook.addWorksheet("Daftar Invoice", {
      views: [{ state: "frozen", ySplit: 4 }],
    });

    const headers = [
      "No",
      "No Invoice",
      "Customer/Vendor",
      "No PO",
      "INQ Numbers",
      "Tanggal Invoice",
      "Jatuh Tempo",
      "Total Invoice",
      "Status",
      "Metode Pembayaran",
      "Tanggal Diterima",
    ];

    worksheet.mergeCells(1, 1, 1, headers.length);
    const titleCell = worksheet.getCell("A1");
    titleCell.value = "DAFTAR INVOICE";
    titleCell.font = { bold: true, size: 16, color: { argb: "FFFFFFFF" } };
    titleCell.alignment = { horizontal: "center", vertical: "middle" };
    titleCell.fill = {
      type: "pattern",
      pattern: "solid",
      fgColor: { argb: "FF1F4E78" },
    };
    worksheet.getRow(1).height = 28;

    worksheet.mergeCells(2, 1, 2, headers.length);
    const periodCell = worksheet.getCell("A2");
    periodCell.value = `Periode: ${formatLocalDate(Math.floor(startDate.getTime() / 1000))} s/d ${formatLocalDate(Math.floor(endDate.getTime() / 1000))}`;
    periodCell.font = { bold: true, size: 11, color: { argb: "FF1F4E78" } };
    periodCell.alignment = { horizontal: "center", vertical: "middle" };
    periodCell.fill = {
      type: "pattern",
      pattern: "solid",
      fgColor: { argb: "FFD6DCE4" },
    };

    worksheet.mergeCells(3, 1, 3, headers.length);
    const infoCell = worksheet.getCell("A3");
    infoCell.value = `Total Data: ${rows.length} | Diekspor: ${formatLocalDate(Math.floor(Date.now() / 1000))}`;
    infoCell.font = { italic: true, size: 10, color: { argb: "FF555555" } };
    infoCell.alignment = { horizontal: "left", vertical: "middle" };

    const headerRow = worksheet.addRow(headers);
    headerRow.height = 22;
    headerRow.eachCell((cell) => {
      cell.font = { bold: true, color: { argb: "FFFFFFFF" }, size: 11 };
      cell.alignment = { horizontal: "center", vertical: "middle", wrapText: true };
      cell.fill = {
        type: "pattern",
        pattern: "solid",
        fgColor: { argb: "FF4472C4" },
      };
      cell.border = {
        top: { style: "thin", color: { argb: "FF2F5597" } },
        left: { style: "thin", color: { argb: "FF2F5597" } },
        bottom: { style: "thin", color: { argb: "FF2F5597" } },
        right: { style: "thin", color: { argb: "FF2F5597" } },
      };
    });

    const statusFill = (status: string) => {
      const s = (status || "").toLowerCase();
      if (s === "paid") return "FFC6EFCE";
      if (s === "unpaid") return "FFFFEB9C";
      if (s === "received") return "FFBDD7EE";
      if (s === "draft") return "FFEDEDED";
      return "FFFFFFFF";
    };
    const statusFont = (status: string) => {
      const s = (status || "").toLowerCase();
      if (s === "paid") return "FF006100";
      if (s === "unpaid") return "FF9C6500";
      if (s === "received") return "FF1F4E78";
      if (s === "draft") return "FF444444";
      return "FF000000";
    };

    rows.forEach((row, index) => {
      const inqNumbers = getInvoiceInqNumbers(row);
      const dataRow = worksheet.addRow([
        index + 1,
        row.unique_code || "-",
        props.view === "invoice" ? row.customer_name || "-" : row.vendor?.name || "-",
        row.data_reference?.sourcing_document || "-",
        inqNumbers.length > 0 ? inqNumbers.join("; ") : "-",
        row.invoice_date ? formatLocalDate(row.invoice_date) : "-",
        row.due_date ? formatLocalDate(row.due_date) : "-",
        Number(row.paid_amount || 0),
        (row.status || "-").toUpperCase(),
        (row.payment_method || "-").toUpperCase(),
        row.received_date ? formatLocalDate(row.received_date) : "-",
      ]);

      const zebra = index % 2 === 1 ? "FFF2F7FB" : "FFFFFFFF";
      dataRow.height = 18;
      dataRow.eachCell((cell, colNumber) => {
        cell.border = {
          top: { style: "thin", color: { argb: "FFD9D9D9" } },
          left: { style: "thin", color: { argb: "FFD9D9D9" } },
          bottom: { style: "thin", color: { argb: "FFD9D9D9" } },
          right: { style: "thin", color: { argb: "FFD9D9D9" } },
        };
        cell.fill = {
          type: "pattern",
          pattern: "solid",
          fgColor: { argb: zebra },
        };
        cell.alignment = {
          vertical: "middle",
          horizontal: colNumber === 8 ? "right" : colNumber === 1 ? "center" : "left",
          wrapText: colNumber === 3 || colNumber === 5,
        };

        if (colNumber === 8) {
          cell.numFmt = "#,##0";
        }

        if (colNumber === 9) {
          cell.fill = {
            type: "pattern",
            pattern: "solid",
            fgColor: { argb: statusFill(String(row.status || "")) },
          };
          cell.font = { bold: true, color: { argb: statusFont(String(row.status || "")) } };
          cell.alignment = { horizontal: "center", vertical: "middle" };
        }
      });
    });

    const totalRow = worksheet.addRow([
      "",
      "TOTAL",
      "",
      "",
      "",
      "",
      "",
      rows.reduce((sum, item) => sum + Number(item.paid_amount || 0), 0),
      "",
      "",
      "",
    ]);
    totalRow.height = 20;
    totalRow.eachCell((cell, colNumber) => {
      cell.font = { bold: true, color: { argb: "FF1F4E78" } };
      cell.fill = {
        type: "pattern",
        pattern: "solid",
        fgColor: { argb: "FFD9E2F3" },
      };
      cell.border = {
        top: { style: "medium", color: { argb: "FF4472C4" } },
        left: { style: "thin", color: { argb: "FF4472C4" } },
        bottom: { style: "medium", color: { argb: "FF4472C4" } },
        right: { style: "thin", color: { argb: "FF4472C4" } },
      };
      cell.alignment = {
        vertical: "middle",
        horizontal: colNumber === 8 ? "right" : "left",
      };
      if (colNumber === 8) cell.numFmt = "#,##0";
    });

    worksheet.columns = [
      { width: 6 },
      { width: 22 },
      { width: 30 },
      { width: 18 },
      { width: 24 },
      { width: 16 },
      { width: 16 },
      { width: 18 },
      { width: 14 },
      { width: 18 },
      { width: 16 },
    ];

    worksheet.autoFilter = {
      from: { row: 4, column: 1 },
      to: { row: 4, column: headers.length },
    };

    const buffer = await workbook.xlsx.writeBuffer();
    const blob = new Blob([buffer], {
      type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = `Daftar-Invoice_${formatExportFileDate(startDate)}_sd_${formatExportFileDate(endDate)}.xlsx`;
    link.click();
    URL.revokeObjectURL(url);

    ElMessage.success(`Berhasil export ${rows.length} data invoice`);
  } catch (error: any) {
    ElMessage.error(error?.message || "Gagal export data invoice");
  } finally {
    exportLoading.value = false;
  }
};

const onFilter = () => {
  loading.value = true;
  try {
    console.log("rule form", ruleFormFilter.dateInvoice);

    const nextFilter = { ...(request_search.value.filter || {}) };

    if (hasDateRange(ruleFormFilter.dateInvoice)) {
      nextFilter.invoice_date = {
        min: new Date(ruleFormFilter.dateInvoice[0]).getTime() / 1000,
        max: new Date(ruleFormFilter.dateInvoice[1]).getTime() / 1000,
      };
    } else {
      delete nextFilter.invoice_date;
    }

    if (hasDateRange(ruleFormFilter.dueDateInvoice)) {
      nextFilter.due_date = {
        min: new Date(ruleFormFilter.dueDateInvoice[0]).getTime() / 1000,
        max: new Date(ruleFormFilter.dueDateInvoice[1]).getTime() / 1000,
      };
    } else {
      delete nextFilter.due_date;
    }

    if (ruleFormFilter.amount_start > 0 || ruleFormFilter.amount_end > 0) {
      nextFilter.total_amount = {
        min: ruleFormFilter.amount_start,
        max: ruleFormFilter.amount_end,
      };
    } else {
      delete nextFilter.total_amount;
    }

    if (ruleFormFilter.inq_numbers.trim() !== "") {
      nextFilter.inq_numbers = ruleFormFilter.inq_numbers.trim();
    } else {
      delete nextFilter.inq_numbers;
    }

    request_search.value.filter = Object.keys(nextFilter).length
      ? nextFilter
      : undefined;

    request_search.value.column = [
      {
        ...props.paramsColumn,
        status: ruleFormFilter.status,
        payment_method: ruleFormFilter.payment_method,
        customer_id: ruleFormFilter.customer_id,
      },
    ];
  } catch (error: any) {
    ElMessage.error(`${error.response?.message ?? error}`);
  } finally {
    loading.value = false;
  }
};

watch(
  () => props.paramsColumn,
  (value) => console.log("param column", value),
  { deep: true, immediate: true }
);

const fetchCanvassing = async (
  unique_id: string
): Promise<Canvassing | undefined> => {
  loading.value = true;
  try {
    const response = await useFetchApi<BaseResponse<Canvassing>>(
      `/canvassing-read/${unique_id}`,
      "detail-canvassing",
      "get",
      null
    );

    if (response.status.value == "success") {
      return response.data.value?.data;
    }
  } catch (error) {
    console.log("Gagal mengambil data canvassing", error);
  }
};

const fetchCanvassingBySO = async (
  so_id: string
): Promise<Canvassing | undefined> => {
  loading.value = true;
  try {
    const request_search: RequestSearch = {
      keyword: "",
      table: "canvassing",
      column: [
        {
          reference: ["so"],
          reference_id: [so_id],
        },
      ],
      sort: null,
      offset: "1",
      limit: "1",
    };
    const response = await useFetchApi<ResponsePagination<Canvassing[]>>(
      `/search`,
      "detail-canvassing",
      "post",
      request_search
    );

    if (response.status.value == "success") {
      if ((response.data.value?.data || []).length >= 0) {
        return await fetchCanvassing(response.data.value?.data[0].unique_id!);
      }
    }
  } catch (error) {
    console.log("Gagal mengambil data canvassing", error);
  }
};

const refreshData = () => refresh();
</script>

<style scoped>
:deep(.el-row) {
  margin-bottom: 20px;
}
:global(h2#card-usage ~ .example .example-showcase) {
  background-color: var(--el-fill-color) !important;
}

:deep(.el-statistic) {
  --el-statistic-content-font-size: 28px;
}

:deep(.el-table__body .stay-on-top) {
  vertical-align: top;
}

:deep(.statistic-card) {
  height: 100%;
  padding: 20px;
  border-radius: 4px;
  background-color: var(--el-bg-color-overlay);
}

:deep(.statistic-footer) {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  font-size: 12px;
  color: var(--el-text-color-regular);
  margin-top: 16px;
}

:deep(.statistic-footer .footer-item) {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

:deep(.statistic-footer .footer-item span:last-child) {
  display: inline-flex;
  align-items: center;
  margin-left: 4px;
}

:deep(.is-guttered) {
  padding-top: 10px;
}

:deep(.green) {
  color: var(--el-color-success);
}
:deep(.red) {
  color: var(--el-color-error);
}
</style>
