<template>
  <b-row class="mx-0">
    <b-col
      md="12"
      class="budget-wrapper"
    >

      <h4 class="card-title mb-50 mb-sm-0">
        Revenue Report
      </h4>
      <hr>
      <div class="d-flex">
        <span>Pick Year</span>
      </div>
      <div class="d-flex">
        <el-date-picker
          v-model="params.year"
          type="year"
          value-format="yyyy"
          placeholder="Pick a year"
          @input="loadChart()"
        />
        <!-- <el-select
          v-model="params.sess_id"
          placeholder="Select a Session"
          @input="loadChart()"
        >
          <el-option

            v-for="(session, index) in sessions"
            :key="index"
            :label="session.name"
            :value="session.id"
          />
        </el-select> -->
      </div>
    </b-col>
    <b-col
      md="7"
      class="budget-wrapper"
    >

      <!-- chart -->
      <highcharts
        :options="revenueReport"
      />
      <!-- <vue-apex-charts
        id="revenue-report-chart"
        type="bar"
        :height="350"
        :options="revenueReport.chartOptions"
        :series="revenueReport.series"
      /> -->
      <!-- <hr>
        <div class="d-flex">
          <span>Total Income:</span>
          <span class="font-weight-bolder mr-25">&nbsp;{{ currency + total_income.toLocaleString() }}</span>
        </div>
        <div class="d-flex ">
          <span>Total Expenditure:</span>
          <span class="font-weight-bolder mr-25">&nbsp;{{ currency + total_expenses.toLocaleString() }}</span>
        </div>
        <hr>
        <div class="d-flex ">
          <h2
            v-if="profit >= 0"
            class="mb-25"
          >
            Profit: {{ currency + profit.toLocaleString() }}
          </h2>
          <h2
            v-else
            class="mb-25"
          >
            Loses: {{ currency + parseFloat(profit).toLocaleString() }}
          </h2>
        </div> -->
    </b-col>
    <b-col
      md="5"
      class="budget-wrapper"
    >
      <vue-apex-charts
        :options="earningsChart.chartOptions"
        :series="earningsChart.series"
      />
    </b-col>
  </b-row>
</template>
<script>
import {
  BRow, BCol,
} from 'bootstrap-vue'
import VueApexCharts from 'vue-apexcharts'
import { $themeColors } from '@themeConfig'
import Ripple from 'vue-ripple-directive'
// import EcommerceEarningsChart from '@/views/dashboard/ecommerce/EcommerceEarningsChart.vue'

import Resource from '@/api/resource'

export default {
  components: {
    VueApexCharts,
    BRow,
    BCol,
    // BButton,
    // EcommerceEarningsChart,
  },
  directives: {
    Ripple,
  },
  props: {
    sessions: {
      type: Array,
      required: true,
    },
  },
  data() {
    return {
      params: {
        category: 'finance',
        sess_id: '',
        year: '',

      },
      revenueReport: {
        chart: {
          type: 'column',
          inverted: false,
          options3d: {
            enabled: false,
            alpha: 0,
            beta: 0,
            depth: 100,
            viewDistance: 25,
          },
          // scrollablePlotArea: {
          //   minWidth: 900,
          //   scrollPositionX: 1,
          // },
          events: {
          },
        },
        title: {
          text: 'Income vs Expenditure',
        },
        subtitle: {
          text: 'Monthly Report',
        },
        xAxis: {
          categories: ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'],
          labels: {
            skew3d: false,
            style: {
              fontSize: '14px',
            },
          },
          title: {
            text: 'Months',
          },
          min: 0,
          max: undefined,
          scrollbar: {
            enabled: false,
          },
        },
        yAxis: {
          min: 0,
          title: {
            text: 'Amount (₦)',
          },
          stackLabels: {
            enabled: false,
            style: {
              fontWeight: 'bold',
              color: 'gray',
            },
          },
        },
        plotOptions: {
          column: {
            stacking: 'normal',
            dataLabels: {
              enabled: false,
              // rotation: 180,
            },
            // borderRadius: 7,
          },
        },
        colors: [$themeColors.success, $themeColors.danger],
        series: [

        ],
        drilldown: {
          allowPointDrilldown: false,
          series: [],
        },

        // colors: ['#063', '#910000'],
        credits: {
          enabled: false,
        },
      },
      earningsChart: {
        chartOptions: {
          chart: {
            type: 'donut',
            toolbar: {
              show: false,
            },
          },
          dataLabels: {
            enabled: true,
          },
          legend: {
            show: true,
            position: 'bottom',
            formatter(val, opts) {
              return `${val}: ₦${opts.w.globals.series[opts.seriesIndex].toLocaleString()}`
            },
          },
          // comparedResult: [2, -3, 8],
          labels: ['Income', 'Expenditure'],
          stroke: { width: 0 },
          colors: [$themeColors.success, $themeColors.danger],
          grid: {
            padding: {
              right: -20,
              bottom: -8,
              left: -20,
            },
          },
          plotOptions: {
            pie: {
              startAngle: 0,
              donut: {
                labels: {
                  show: true,
                  name: {
                    show: true,
                    offsetY: 15,
                  },
                  value: {
                    offsetY: -15,
                    formatter(val) {
                      // eslint-disable-next-line radix
                      return `₦${parseInt(val).toLocaleString()}`
                    },
                  },
                  total: {
                    show: true,
                    offsetY: 15,
                    label: 'Profit',
                    formatter(w) {
                      return `₦${(w.globals.seriesTotals.reduce((a, b) => b - a, 0) * -1).toLocaleString()}`
                    },
                  },
                },
              },
            },
          },
        },
        series: [0, 0],
      },

      profit: 0,
      total_income: 0,
      total_expenses: 0,
      currency: '',
      load: false,
    }
  },
  created() {
    this.params.sess_id = this.sessions[0].id
    this.loadChart()
  },
  methods: {
    loadChart() {
      const app = this
      app.load = true

      const chartDataFetch = new Resource('report/display-chart')
      chartDataFetch.list(this.params).then(data => {
        app.revenueReport.series = data.bar_chart_series
        app.earningsChart.series = data.pie_chart_series
        app.profit = data.profit
        app.total_income = data.total_income
        app.total_expenses = data.total_expenses
        app.currency = data.currency

        app.load = false
      }).catch(error => {
        console.log(error)
        app.load = false
      })
    },
    loadDebtors() {
      const app = this
      app.load = true

      const chartDataFetch = new Resource('report/display-chart')
      chartDataFetch.list(this.params).then(data => {
        app.revenueReport.series = data.bar_chart_series
        app.earningsChart.series = data.pie_chart_series
        app.profit = data.profit
        app.total_income = data.total_income
        app.total_expenses = data.total_expenses
        app.currency = data.currency

        app.load = false
      }).catch(error => {
        console.log(error)
        app.load = false
      })
    },
  },
}
</script>
