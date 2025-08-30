<template>
  <div>
    <h3>Registration Fee Payment Log</h3>
    <span
      class="demo-inline-spacing"
    >
      <el-date-picker
        v-model="date"
        type="daterange"
        range-separator="To"
        start-placeholder="Start Date"
        end-placeholder="End Date"
        unlink-panels
        style="width: 70%"
        :picker-options="pickerOptions"
      />
      <b-button
        v-ripple.400="'rgba(113, 102, 240, 0.15)'"
        variant="gradient-primary"
        :disabled="date.length < 1"
        @click="fetchFeepayments()"
      >
        <span class="align-middle">Fetch</span>
      </b-button>
    </span>
    <v-client-table
      v-model="feePayments"
      v-loading="loading"
      :columns="payment_columns"
      :options="payment_options"
    >
      <div
        slot="student"
        slot-scope="{row}"
      >
        {{ row.student.user.first_name + ' ' + row.student.user.last_name }}
      </div>
      <div
        slot="amount"
        slot-scope="{row}"
      >
        {{ currency + row.amount.toLocaleString() }}
      </div>
      <div
        slot="action"
        slot-scope="props"
      >
        <el-tag
          v-if="props.row.message === 'Approved'"
          type="success"
          effect="dark"
        >
          Approved
        </el-tag>
        <el-tag
          v-else
          type="danger"
          effect="dark"
        >
          Pending
        </el-tag>
      </div>
    </v-client-table>
  </div>
</template>

<script>
import moment from 'moment'
import {
  BButton,
} from 'bootstrap-vue'
import Ripple from 'vue-ripple-directive'
import checkPermission from '@/utils/permission'
import checkRole from '@/utils/role'
// import { VueGoodTable } from 'vue-good-table'
import Resource from '@/api/resource'

export default {
  components: {
    BButton,
  },
  directives: {
    Ripple,
  },
  data() {
    return {
      pickerOptions: {
        disabledDate(time) {
          return time.getTime() > Date.now()
        },
        shortcuts: [{
          text: 'Last week',
          onClick(picker) {
            const end = new Date()
            const start = new Date()
            start.setTime(start.getTime() - 3600 * 1000 * 24 * 7)
            picker.$emit('pick', [start, end])
          },
        }, {
          text: 'Last month',
          onClick(picker) {
            const end = new Date()
            const start = new Date()
            start.setTime(start.getTime() - 3600 * 1000 * 24 * 30)
            picker.$emit('pick', [start, end])
          },
        }, {
          text: 'Last 3 months',
          onClick(picker) {
            const end = new Date()
            const start = new Date()
            start.setTime(start.getTime() - 3600 * 1000 * 24 * 90)
            picker.$emit('pick', [start, end])
          },
        }],
      },
      isCreateClassSidebarActive: false,
      isEditClassSidebarActive: false,
      pageLength: 10,
      dir: false,
      feePayments: [],
      currency: '₦',
      payment_columns: [
        'student',
        'email',
        'receipt_no',
        'reference',
        'mode',
        'amount',
        'pay_date',
        'action',
      ],

      payment_options: {
        headings: {
          receipt_no: 'Receipt No.',
          reference: 'REF.',
          mode: 'Mode',
          pay_date: 'Date',
          amount: 'Amount',
          action: '',

          // id: 'S/N',
        },
        // pagination: {
        //   dropdown: true,
        //   chunk: 10,
        // },
        filterByColumn: true,
        sortable: [
          'pay_date',
        ],
        // filterable: false,
        filterable: [
          'receipt_no',
          'pay_date',
          'reference',
        ],
      },
      levels: [],
      sessions: [],
      terms: [],
      loading: false,
      editable_row: '',
      selected_row_index: '',
      form: {
        from: '',
        to: '',
      },

      date: [],
      today: new Date(),
    }
  },
  created() {
    // this.fetchFeepayments()
  },

  methods: {
    moment,
    checkRole,
    checkPermission,
    fetchFeepayments() {
      const app = this
      const param = app.form
      const { date } = app
      param.from = app.moment(date[0]).format('YYYY-MM-DD')
      param.to = app.moment(date[1]).format('YYYY-MM-DD')
      const approvePaymentResource = new Resource('account/fee-payments/fetch-registration-fee-payments')
      approvePaymentResource.list(param)
        .then(response => {
          app.feePayments = response.fee_payments
        })
    },
  },
}
</script>
<style lang="scss" >
@import '@core/scss/vue/libs/vue-good-table.scss';
</style>
