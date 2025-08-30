<template>
  <div v-loading="loading">
    <el-card>
      <div slot="header">
        <b-row>
          <b-col
            cols="12"
          >
            <h4>Enter Students' Registration Fee and click UPDATE</h4>
          </b-col>
        </b-row>
      </div>
      <b-row>

        <!-- first name -->
        <b-col cols="4">
          <el-input
            v-model="registration_fee"
            placeholder="5000"
          >
            <template #prepend>
              <div>
                {{ currency }}
              </div>
            </template>
          </el-input>
        </b-col>
        <!-- submit and reset -->
        <b-col cols="5">
          <b-button
            v-ripple.400="'rgba(255, 255, 255, 0.15)'"
            type="submit"
            variant="primary"
            class="mr-1"
            @click="saveRegistrationFee()"
          >
            UPDATE
          </b-button>
        </b-col>
      </b-row>
      <div>
        <h3>Current Registration Fee is set to be {{ currency }}{{ registration_fee.toLocaleString() }}</h3>
        <img
          src="/images/logo/paystack.png"
          alt="logo"
          width="250"
          class="mx-auto"
        >
      </div>
    </el-card>
  </div>

</template>

<script>
import {
  BButton, BRow, BCol,
} from 'bootstrap-vue'
// import vSelect from 'vue-select'
// import { VueGoodTable } from 'vue-good-table'
import Ripple from 'vue-ripple-directive'
import Resource from '@/api/resource'

export default {
  components: {
    BButton,
    BRow,
    BCol,
  },
  directives: {
    Ripple,
  },
  data() {
    return {
      currency: '₦',
      registration_fee: null,
      loading: false,
      type: 'password',
    }
  },
  computed: {
    school() {
      return this.$store.getters.userData.school
    },
  },
  created() {
    this.registration_fee = this.school.registration_fee
  },
  methods: {
    saveRegistrationFee() {
      const app = this
      app.loading = true
      const saveKeyResource = new Resource('account/fee-settings/save-registration-fee')
      saveKeyResource.store({ registration_fee: app.registration_fee })
        .then(() => {
          app.$alert('Registration fee updated successfully')
          app.loading = false
        })
    },
    // toggleVisibility() {
    //   const app = this
    //   if (app.type === 'password') {
    //     app.type = 'text'
    //   } else {
    //     app.type = 'password'
    //   }
    // },
  },
}
</script>
