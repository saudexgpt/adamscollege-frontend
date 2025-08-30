<template>
  <el-card>
    <div slot="header">
      <b-row>
        <b-col
          cols="7"
        >
          <h3>
            List of Parents/Guardians
          </h3>
        </b-col>
        <b-col
          cols="5"
        >
          <span class="pull-right">
            <b-button
              v-ripple.400="'rgba(113, 102, 240, 0.15)'"
              variant="gradient-primary"
              size="sm"
              @click="isCreateClassSidebarActive = true"
            >
              <feather-icon
                icon="FilePlusIcon"
                class="mr-50"
              />
              <span class="align-middle">Add</span>
            </b-button>
          </span>
        </b-col>
      </b-row>
    </div>
    <div>
      <!-- <div
        v-if="level !== ''"
        class="demo-spacing-0"
      >
        <b-alert
          variant="primary"
          show
        >
          <div class="alert-body">
            <span><strong align="center">Students in {{ level.level }}</strong></span>
          </div>
        </b-alert>
      </div> -->
      <v-client-table
        v-model="guardians"
        v-loading="loading"
        :columns="columns"
        :options="options"
      >
        <div
          slot="wards"
          slot-scope="props"
        >
          {{ props.row.guardian_students.length }}
        </div>
        <div
          slot="phone1"
          slot-scope="props"
        >
          {{ props.row.user.phone1 + '|' + props.row.user.phone2 }}
        </div>
        <div
          slot="action"
          slot-scope="props"
        >
          <b-dropdown
            v-ripple.400="'rgba(255, 255, 255, 0.15)'"
            class="mx-1"
            right
            text="Action"
            variant="primary"
          >
            <b-dropdown-item>
              <router-link
                :to="{name: 'guardiansDetails', params: {id: props.row.id}}"
              >
                <span><feather-icon icon="EyeIcon" /> View Details</span>
              </router-link>
            </b-dropdown-item>
            <b-dropdown-item
              v-if="checkPermission(['can update user profile'])"
              @click="editThisRow(props.row)"
            >
              <span><feather-icon icon="Edit2Icon" /> Edit</span>
            </b-dropdown-item>
            <b-dropdown-item
              v-if="checkPermission(['can reset user password'])"
              @click="resetPassword(props.row.user)"
            >
              <span><feather-icon icon="UnlockIcon" /> Reset Password</span>
            </b-dropdown-item>
            <b-dropdown-item
              v-if="checkPermission(['can login as any user'])"
              @click="loginAsUser(props.row.user)"
            >
              <span v-b-tooltip.hover.right="'Login as ' + props.row.user.first_name"><feather-icon icon="KeyIcon" /> Login</span>
            </b-dropdown-item>
            <b-dropdown-item
              v-if="checkPermission(['can update user profile'])"
              @click="showAddStudentDialog(props.row)"
            >
              <span><feather-icon icon="PlusIcon" /> Add Children</span>
            </b-dropdown-item>
          </b-dropdown>
        </div>
      </v-client-table>

    </div>
    <el-dialog
      :title="`Add Children to Parent`"
      :visible.sync="dialogVisible"
    >
      <el-select
        v-model="selected_children"
        multiple
        filterable
        collapse-tags
        placeholder="Select Children"
        style="width: 100%"
      >
        <el-option
          v-for="student in students"
          :key="student.id"
          :label="`${student.user.first_name} ${student.user.last_name}`"
          :value="student.id"
        />
      </el-select>
      <el-button
        type="primary"
        @click="addChildrenToParent()"
      >
        Submit
      </el-button>
    </el-dialog>
    <create-parent
      v-if="isCreateClassSidebarActive"
      v-model="isCreateClassSidebarActive"
      @save="fetchGuardians"
    />
    <edit-parent
      v-if="isEditClassSidebarActive"
      v-model="isEditClassSidebarActive"
      :edit-data="editable_row"
      @update="fetchGuardians"
    />
  </el-card>
</template>

<script>
import {
  BButton, BRow, BCol, VBTooltip, BDropdown, BDropdownItem,
} from 'bootstrap-vue'
// import { VueGoodTable } from 'vue-good-table'
import Ripple from 'vue-ripple-directive'
import Resource from '@/api/resource'
import checkPermission from '@/utils/permission'
import CreateParent from './Create.vue'
import EditParent from './Edit.vue'

export default {
  components: {
    // VueGoodTable,
    CreateParent,
    EditParent,
    BButton,
    BDropdown,
    BDropdownItem,
    // BAlert,
    // BPagination,
    // BFormGroup,
    // BFormInput,
    // BFormSelect,
    BRow,
    BCol,
  },
  directives: {
    'b-tooltip': VBTooltip,
    Ripple,
  },
  data() {
    return {
      isCreateClassSidebarActive: false,
      isEditClassSidebarActive: false,
      dialogVisible: false,
      pageLength: 10,
      dir: false,
      columns: [
        'action',
        'user.username',
        'user.last_name',
        'user.first_name',
        'user.email',
        'phone1',
        // 'user.gender',
        'wards',
      ],

      options: {
        headings: {
          'user.username': 'ID',
          'user.last_name': 'Surname',
          'user.first_name': 'Other Names',
          'user.email': 'Email',
          phone1: 'Phone',
          // 'user.gender': 'Gender',
          wards: 'No. of Wards',
          action: '',

          // id: 'S/N',
        },

        // rowAttributesCallback(row) {
        //   if (row.student.studentship_status === 'left') {
        //     return { style: 'background: #d83b3beb; color: #000000' }
        //   }
        //   if (row.student.studentship_status === 'suspended') {
        //     return { style: 'background: #dfbe5d; color: #000000' }
        //   }
        //   // if (row.student.studentship_status === 'graduated') {
        //   //   return { style: 'background: #6610f2; color: #ffffff' }
        //   // }
        //   return { style: 'background: #36c15ecf; color: #000000' }
        // },
        // pagination: {
        //   dropdown: true,
        //   chunk: 10,
        // },
        // filterByColumn: true,
        sortable: [
          'user.username',
          'user.last_name',
          'user.first_name',
          'user.email',
          'user.phone1',
        ],
        // filterable: false,
        filterable: [
          'user.username',
          'user.last_name',
          'user.first_name',
          'user.email',
          'user.phone',
          'user.phone1',
          'user.phone2',
        ],
      },
      guardians: [],
      students: [],
      loading: false,
      editable_row: '',
      selected_row_index: '',
      selected_parent: '',
      selected_children: [],
    }
  },
  created() {
    this.fetchChildrenList()
    this.fetchGuardians()
  },
  methods: {
    checkPermission,
    fetchGuardians(load = true) {
      const app = this
      app.isCreateClassSidebarActive = false
      app.loading = load
      const fetchGuardianResource = new Resource('user-setup/guardians')
      fetchGuardianResource.list()
        .then(response => {
          app.guardians = response.guardians
          app.loading = false
        })
    },
    fetchChildrenList() {
      const app = this
      // app.loading = true
      const fetchStudentsResource = new Resource('user-setup/fetch-students-only-list')
      fetchStudentsResource.list()
        .then(response => {
          app.students = response.students
          app.loading = false
        })
    },
    showAddStudentDialog(selectedParent) {
      this.selected_parent = selectedParent
      this.dialogVisible = true
    },
    addChildrenToParent() {
      const app = this
      // app.loading = true
      app.dialogVisible = false
      const fetchStudentsResource = new Resource('user-setup/add-children-to-parent')
      fetchStudentsResource.update(app.selected_parent.id, { student_ids: app.selected_children })
        .then(() => {
          app.fetchGuardians(false)
          app.loading = false
          app.$message('Action Successfull')
        })
    },
    async loginAsUser(user) {
      await this.$store.dispatch('user/loginAsUser', { user_id: user.id })
      // this.$router.push('/login').catch(() => {})
      window.location = '/'
    },
    resetPassword(user) {
      const app = this
      const param = {
        user_id: user.id,
      }
      app.$confirm(`This will change the password for ${user.username}. Do you want to continue?`, 'Confirm Action', {
        confirmButtonText: 'Yes',
        cancelButtonText: 'No',
        type: 'warning',
      }).then(() => {
        app.loading = true
        const resetPasswordResource = new Resource('user-setup/admin-reset/password')
        resetPasswordResource.list(param)
          .then(() => {
            app.$alert(`Password for ${user.username} has been reset to: password `, 'Password Reset', {
              confirmButtonText: 'OK',
            })
            app.loading = false
          })
      }).catch(() => {
        // this.$message({
        //   type: 'info',
        //   message: 'Delete canceled',
        // })
      })
    },
    editThisRow(value) {
      // console.log(props)
      const app = this
      app.editable_row = value
      app.isEditClassSidebarActive = true
    },
  },
}
</script>
<style lang="scss" >
@import '@core/scss/vue/libs/vue-good-table.scss';
</style>
