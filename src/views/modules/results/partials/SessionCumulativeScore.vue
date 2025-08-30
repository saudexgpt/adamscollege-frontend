/* eslint-disable space-before-blocks */
<template>
  <div class="demo-wrap">
    <div
      v-if="fetchData.result_settings.display_logo_for_result_background==='yes'"
    >

      <img
        v-if="fetchData.result_settings.logo !== null"
        align="center"
        class="demo-bg"
        :src="baseServerUrl +'storage/'+fetchData.result_settings.logo"
        alt=""
      >
      <img
        v-else
        align="center"
        class="demo-bg"
        :src="baseServerUrl +'storage/'+school.logo"
        alt=""
      >
    </div>
    <div class="demo-content">
      <el-row :gutter="5">
        <el-col
          :span="19"
        >
          <div
            v-if="publishedResults.length > 0"
          >

            <table
              class="resultTable table-bordered"
            >
              <thead>
                <tr>
                  <th rowspan="2">
                    <div class="padded">
                      SUBJECTS
                    </div>
                  </th>
                  <th :colspan="calculateDynamicColumn()">
                    <div
                      class="padded"
                      align="center"
                    >
                      Current Term
                    </div>
                  </th>
                  <th colspan="6">
                    <div
                      class="padded"
                      align="center"
                    >
                      Sessional Cummulative Assessment
                    </div>
                  </th>
                </tr>
                <tr>
                  <th
                    v-if="fetchData.result_settings.display_exam_score_only_for_full_term === 'no'"
                    class="verticalHeader solid-border"
                  >
                    <!-- <div><span>Test Score ({{ 100 - fetchData.result_settings.exam }}%)</span></div> -->
                    <div><span>Test Score</span></div>
                  </th>

                  <th
                    class="verticalHeader solid-border"
                  >
                    <!-- <div><span>Examination Score ({{ fetchData.result_settings.exam }}%)</span></div> -->
                    <div><span>Examination Score</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_exam_score_only_for_full_term === 'no'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Total (100%)</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_grade === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Grade</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_highest_score === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Highest Score (%)</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_lowest_score === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Lowest Score (%)</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_student_subject_average === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Subject Average (%)</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_student_subject_position === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Position</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_midterm_assessment_on_result_sheet === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Mid-Term Assessment</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_cummulative_score_on_result_sheet === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Total Score (%)</span></div>
                  </th>
                  <th
                    v-if="fetchData.result_settings.display_cummulative_score_on_result_sheet === 'yes'"
                    class="verticalHeader solid-border"
                  >
                    <div><span>Grade</span></div>
                  </th>
                  <th>
                    <div class="padded">
                      Remarks
                    </div>
                  </th>
                  <th
                    class="verticalHeader solid-border"
                  >
                    <div><span>1st Term (100)</span></div>
                  </th>
                  <th
                    class="verticalHeader solid-border"
                  >
                    <div><span>2nd Term (100)</span></div>
                  </th>
                  <th
                    class="verticalHeader solid-border"
                  >
                    <div><span>3rd Term (100)</span></div>
                  </th>
                  <th
                    class="verticalHeader solid-border"
                  >
                    <div><span>Max Attainable Score</span></div>
                  </th>
                  <th
                    class="verticalHeader solid-border"
                  >
                    <div><span>Cummulative Total</span></div>
                  </th>
                  <th
                    class="verticalHeader solid-border"
                  >
                    <div><span>Cummulative Average (%)</span></div>
                  </th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="(student_result, index) in publishedResults"
                  :key="index"
                >
                  <template v-if="student_result.total">
                    <td class="align-left">
                      <small> {{ student_result.subject_teacher.subject.name }}</small>
                    </td>
                    <!-- <td>{{ student_result.mid_term / 10 }}</td>
          <td>{{ student_result.ca1 }}</td>
          <td>{{ student_result.ca2 }}</td>
          <td>{{ student_result.ca3 }}</td> -->
                    <td v-if="fetchData.result_settings.display_exam_score_only_for_full_term === 'no'">
                      <strong>{{ (student_result.total) ? student_result.test : '' }}</strong>
                    </td>
                    <td><strong>{{ student_result.exam }}</strong></td>
                    <!-- <td
                    :style="'background:'+student_result.color+'; color: #000;'"
                  >{{ student_result.total }}</td>
                  <td
                    v-if="fetchData.result_settings.display_grade === 'yes'"
                    :style="'background:'+student_result.color+'; color: #000;'"
                  >
                    {{ student_result.result_grade }}
                  </td> -->
                    <td v-if="fetchData.result_settings.display_exam_score_only_for_full_term === 'no'">
                      <strong>{{ student_result.total }}</strong>
                    </td>
                    <td v-if="fetchData.result_settings.display_grade === 'yes'">
                      <strong>{{ student_result.result_grade }}</strong>
                    </td>
                    <td v-if="fetchData.result_settings.display_highest_score === 'yes'">
                      {{ (student_result.total) ? student_result.subject_highest_score : '' }}
                    </td>
                    <td v-if="fetchData.result_settings.display_lowest_score === 'yes'">
                      {{ (student_result.total) ? student_result.subject_lowest_score : '' }}
                    </td>
                    <td v-if="fetchData.result_settings.display_student_subject_average === 'yes'">
                      {{ (student_result.total) ? student_result.subject_class_average : '' }}
                    </td>
                    <td v-if="fetchData.result_settings.display_student_subject_position === 'yes'">
                      {{ (student_result.total) ? student_result.position : '' }}
                    </td>
                    <td v-if="fetchData.result_settings.display_midterm_assessment_on_result_sheet === 'yes'">
                      {{ (student_result.mid_term) ? student_result.mid_term : '' }}
                    </td>
                    <td v-if="fetchData.result_settings.display_cummulative_score_on_result_sheet === 'yes'">
                      {{ (student_result.cummulative_score) ? student_result.cummulative_score : '' }}
                    </td>
                    <td v-if="fetchData.result_settings.display_cummulative_score_on_result_sheet === 'yes'">
                      {{ (student_result.cummulative_grade) ? student_result.cummulative_grade : '' }}
                    </td>
                    <td class="align-left">
                      <small>{{ (student_result.remark != 'Undefined') ? student_result.remark : '' }}</small>
                    </td>
                    <td>
                      {{ (student_result.first_term_total) ? student_result.first_term_total : '' }}
                    </td>
                    <td>
                      {{ (student_result.second_term_total) ? student_result.second_term_total : '' }}
                    </td>
                    <td>
                      {{ (student_result.third_term_total) ? student_result.third_term_total : '' }}
                    </td>
                    <td>
                      {{ (student_result.max_score) ? student_result.max_score : '' }}
                    </td>
                    <td>
                      {{ (student_result.cumulative_total) ? student_result.cumulative_total : '' }}
                    </td>
                    <td>
                      {{ (student_result.cumulative_average) ? student_result.cumulative_average : '' }}
                    </td>
                  <!--<td>{{student_result.comments}}</td>-->
                  </template>
                </tr>
                <!-- <tr>
                <th>Class Attendance</th>
                <th colspan="9">
                  <el-progress
                    :text-inside="true"
                    :stroke-width="20"
                    :percentage="parseInt(fetchData.student_in_class.class_attendance)"
                  />
                </th>
              </tr> -->
              </tbody>
            </table>
            <table
              class="resultTable table-bordered"
            >
              <tbody>

                <tr v-if="fetchData.result_settings.display_class_average_score === 'yes'">
                  <td
                    rowspan="2"
                    colspan="4"
                  >
                    <strong>Average Performance</strong>
                  </td>
                  <td colspan="2">
                    <strong>Learner Average</strong>
                  </td>
                  <td colspan="2">
                    <strong>Learner GPA</strong>
                  </td>
                  <td colspan="2">
                    <strong>Class Average</strong>
                  </td>
                </tr>
                <tr v-if="fetchData.result_settings.display_class_average_score === 'yes'">
                  <td colspan="2">
                    {{ fetchData.student_average }}
                  </td>
                  <td colspan="2">
                    {{ calculateGPA(fetchData.student_average) }}
                  </td>
                  <td colspan="2">
                    {{ fetchData.class_average }}
                  </td>
                </tr>
                <tr v-if="fetchData.student_remark.house_parent_remark !== null && fetchData.student_remark.house_parent_remark !== ''">
                  <td>House Parent's Remark:</td>
                  <td colspan="9">
                    <div>
                      {{ fetchData.student_remark.house_parent_remark }}
                    </div>
                  </td>
                </tr>
                <tr>
                  <td><strong>{{ fetchData.result_settings.class_teacher_remark_label }}:</strong></td>
                  <td colspan="8">
                    <div v-if="fetchData.student_remark">
                      {{ fetchData.student_remark.class_teacher_remark }}
                    </div>
                  </td>
                  <td rowspan="2">
                    <img
                      :src="baseServerUrl +'storage/'+fetchData.result_settings.head_teacher_stamp"
                      alt="HEAD TEACHER STAMP"
                      class="img-polaroid"
                      width="150"
                    >
                  </td>
                </tr>
                <tr>
                  <td><strong>{{ fetchData.result_settings.head_teacher_remark_label }}</strong></td>
                  <td colspan="8">
                    <div v-if="fetchData.student_remark">
                      {{ fetchData.student_remark.head_teacher_remark }}
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </el-col>
        <el-col
          :span="5"
        >
          <div v-if="fetchData.result_settings.display_student_behovior_and_skill_rating === 'yes'">
            <table
              class="table-bordered keyTable"
            >
              <thead>
                <tr role="row">
                  <th rowspan="2">
                    BEHAVIOURS
                  </th>

                  <th colspan="5">
                    RATINGS
                  </th>

                </tr>
                <tr>
                  <th
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    {{ index }}
                  </th>

                </tr>
              </thead>
              <tbody>

                <tr>
                  <td>Attentiveness</td>

                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.attentiveness == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Calmness</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.calmness == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Honesty</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.honesty == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Neatness</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.neatness == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Punctuality</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.punctuality == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Perseverance</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.perseverance == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>

              </tbody>
              <thead>
                <tr role="row">
                  <th rowspan="2">
                    SKILLS
                  </th>

                  <th colspan="5">
                    RATINGS
                  </th>

                </tr>
                <tr>
                  <th
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    {{ index }}
                  </th>

                </tr>
              </thead>
              <tbody>

                <tr>
                  <td>Leadership</td>

                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.leadership == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Initiative</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.initiative == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Art Works</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.art_works == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Spoken English</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.spoken_english == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Sports</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.sports == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Handling of Tools</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.tools_handling == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>

              </tbody>
              <thead>
                <tr>
                  <th
                    colspan="6"
                    align="center"
                  >
                    BEHAVIOURS & SKILLS KEY
                  </th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="(rating, index) in sortedRatings"
                  :key="index"
                >
                  <td>{{ rating[0] }}</td>
                  <td colspan="5">
                    {{ rating[1] }}
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
          <div>
            <table
              class="table-bordered keyTable"
            >
              <thead>
                <tr role="row">
                  <th colspan="6">
                    GRADE KEY
                  </th>
                </tr>
                <tr>
                  <th>
                    Description
                  </th>
                  <th>Grade</th>
                  <th colspan="3">
                    Range
                  </th>
                  <th>Point</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="(grade, index) in fetchData.grades"
                  :key="index"
                >
                  <td>
                    {{ grade.interpretation }}
                  </td>
                  <td>
                    {{ grade.grade }}
                  </td>
                  <!-- <td :style="'background:'+grade.color_code+'; color: #000;'">
                    {{ grade.grade }}
                  </td> -->
                  <td colspan="3">
                    {{ grade.lower_limit + '-' + grade.upper_limit }}
                  </td>
                  <td>{{ grade.grade_point }}</td>
                </tr>

              </tbody>
            </table>
          </div>
        </el-col>
      </el-row>
      <!-- <el-row :gutter="5">

        <el-col
          v-if="fetchData.result_settings.display_student_behovior_and_skill_rating === 'yes'"
          :xs="6"
        >
          <div>
            <table
              class="table-bordered table-striped keyTable"
            >
              <thead>
                <tr role="row">
                  <th>
                    BEHAVIOURS
                  </th>

                  <th colspan="5">
                    RATINGS
                  </th>

                </tr>
                <tr>
                  <th />
                  <th
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    {{ index }}
                  </th>

                </tr>
              </thead>
              <tbody>

                <tr>
                  <td>Attentiveness</td>

                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.attentiveness == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Calmness</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.calmness == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Honesty</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.honesty == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Neatness</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.neatness == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Punctuality</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.punctuality == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Perseverance</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.behavior && fetchData.behavior.perseverance == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>

              </tbody>
            </table>
          </div>
        </el-col>
        <el-col
          v-if="fetchData.result_settings.display_student_behovior_and_skill_rating === 'yes'"
          :md="5"
          :sm="5"
          :xs="5"
        >
          <div>
            <table
              class="table-bordered table-striped keyTable"
            >
              <thead>
                <tr role="row">
                  <th>
                    SKILLS
                  </th>

                  <th colspan="5">
                    RATINGS
                  </th>

                </tr>
                <tr>
                  <th />
                  <th
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    {{ index }}
                  </th>

                </tr>
              </thead>
              <tbody>

                <tr>
                  <td>Leadership</td>

                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.leadership == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Initiative</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.initiative == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Art Works</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.art_works == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Spoken English</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.spoken_english == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Sports</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.sports == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>
                <tr>
                  <td>Handling of Tools</td>
                  <td
                    v-for="(rating, index) in fetchData.ratings"
                    :key="index"
                  >
                    <span v-if="fetchData.skill && fetchData.skill.tools_handling == index">
                      <feather-icon icon="CheckIcon" />
                    </span>
                    <span v-else />
                  </td>

                </tr>

              </tbody>
            </table>
          </div>
        </el-col>
        <el-col
          v-if="fetchData.result_settings.display_student_behovior_and_skill_rating === 'yes'"
          :md="5"
          :sm="5"
          :xs="5"
        >
          <div>
            <table
              class="table-bordered table-striped keyTable"
            >
              <thead>
                <tr>
                  <th
                    colspan="2"
                    align="center"
                  >
                    BEHAVIOURS & SKILLS KEY
                  </th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="(rating, index) in sortedRatings"
                  :key="index"
                >
                  <td>{{ rating[0] }}</td>
                  <td>{{ rating[1] }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </el-col>
        <el-col
          v-if="fetchData.result_settings.display_grade === 'yes'"
          :md="9"
          :sm="9"
          :xs="9"
        >
          <div>
            <table
              class="table-bordered table-striped keyTable"
            >
              <thead>
                <tr role="row">
                  <th colspan="4">
                    Grade Key
                  </th>
                </tr>
                <tr>
                  <th>Grade</th>
                  <th>Description</th>
                  <th>Range(%)</th>
                  <th>Point</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="(grade, index) in fetchData.grades"
                  :key="index"
                >
                  <td :style="'background:'+grade.color_code+'; color: #000;'">
                    {{ grade.grade }}
                  </td>
                  <td>{{ grade.interpretation }}</td>
                  <td>{{ grade.lower_limit + '-' + grade.upper_limit }}</td>
                  <td>{{ grade.grade_point }}</td>
                </tr>

              </tbody>
            </table>
          </div>
        </el-col>
      </el-row> -->
    </div>
  </div>
</template>
<script>
export default {
  components: {
  },
  props: {
    publishedResults: {
      type: Array,
      default: () => ([]),
    },
    fetchData: {
      type: Object,
      default: () => ({}),
    },
  },
  data() {
    return {}
  },
  computed: {
    baseServerUrl() {
      return this.$store.getters.baseServerUrl
    },
    school() {
      return this.$store.getters.userData.school
    },
    sortedRatings() {
      const list = this.fetchData.ratings
      return Object.entries(list).sort((a, b) => b - a)
    },
  },
  methods: {
    calculateGPA(score) {
      const { grades } = this.fetchData
      let gpa = 0
      grades.forEach(grade => {
        if (score <= grade.upper_limit && score >= grade.lower_limit) {
          gpa = grade.grade_point
        }
      })
      return gpa
    },
    calculateDynamicColumn() {
      const app = this
      const resultSettings = app.fetchData.result_settings
      let columnCount = 2
      if (resultSettings.display_exam_score_only_for_full_term === 'no') {
        columnCount += 2
      }
      if (resultSettings.display_grade === 'yes') {
        columnCount += 1
      }
      if (resultSettings.display_highest_score === 'yes') {
        columnCount += 1
      }
      if (resultSettings.display_lowest_score === 'yes') {
        columnCount += 1
      }
      if (resultSettings.display_student_subject_average === 'yes') {
        columnCount += 1
      }
      if (resultSettings.display_student_subject_position === 'yes') {
        columnCount += 1
      }
      if (resultSettings.display_midterm_assessment_on_result_sheet === 'yes') {
        columnCount += 1
      }
      if (resultSettings.display_cummulative_score_on_result_sheet === 'yes') {
        columnCount += 2
      }
      return columnCount
    },
  },
}
</script>
<style scoped>
.table thead th, .table tfoot th {
    vertical-align: bottom;
    text-transform: uppercase;
    font-size: 0.8rem;
    letter-spacing: 0.5px;
}
.verticalHeader {
  font-size: 0.7rem;
}
.table th, [dir] .table td {
  padding: 0.5rem 0.5rem;
  color: #000;
}
.sticky-header {
  position: sticky;
}
.keyTable th, .keyTable td{
  padding: 2px !important;
  font-size: 10px;
}
</style>
