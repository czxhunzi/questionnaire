<template>
  <div>
    <div v-for="(question, index) in questions" :key="index">
      <h3> {{ index + 1 }} {{ question.content }}</h3>
      <template v-if="question.type === '单选'">
        <el-radio-group v-model="question.selectedAnswer">
          <el-radio v-for="(option, optionIndex) in question.options" :key="optionIndex" :label="optionIndex">{{ option }}</el-radio>
        </el-radio-group>
      </template>
      <template v-else-if="question.type === '多选'">
        <el-checkbox-group v-model="question.selectedAnswers">
          <el-checkbox v-for="(option, optionIndex) in question.options" :key="optionIndex" :label="optionIndex">{{ option }}</el-checkbox>
        </el-checkbox-group>
      </template>
      <template v-else>
        <el-input v-model="question.answer" placeholder="请输入答案"></el-input>
      </template>
    </div>
    <el-button type="primary" @click="submit">提交问卷</el-button>
    <div>
      <div v-for="(chartData, index) in data" :key="index" ref="chartContainer" style="width: 400px; height: 300px;"></div>
    </div>
  </div>
</template>

<script>
import request from "../../utils/request";
import {ElMessage} from "element-plus";
import * as echarts from "echarts";

export default {
  data() {
    return {
      questions: [
        {
          content: '',
          type: '单选', // 单选、多选、填空
          options: [],
          optionsId: [],
          questionId: '',
          counts: [],
          answer: '',
          selectedAnswer: '',
          selectedAnswers: [],

        }
      ],
      surveyId: '',
      myData: [],
      data: [],

    };
  },
  created() {
    this.surveyId = this.$route.query.surveyId;
    // this.load();
    request.get('/survey/selectCondition/'+this.surveyId).then(res => {
      if(res.code == 200){
        this.questions = res.data
        console.log(this.questions);
        this.myData = this.questions.map(question => {
          return {
            value: question.counts,
            name: question.options
          };
        });

        this.data = this.myData.map(item => {
          const groupData = [];
          for (let i = 0; i < item.name.length; i++) {
            groupData.push({value: item.value[i], name: item.name[i] });
          }
          return groupData;
        });
        console.log(this.data)
        console.log(this.data[0]);
        ElMessage.success('操作成功')
        // this.renderCharts()
      }else{

      }
    })
    console.log(this.questions)
    // this.renderCharts();
    // this.try()
  },
  mounted() {
    // this.load()
    // console.log(this.questions)
    this.data.forEach((chartData, index) => {
      // 获取容器元素
      const container = this.$refs.chartContainer[index];

      // 使用容器元素初始化 echarts 图表
      const chart = echarts.init(container);

      // 配置 echarts 图表的 options
      const option = {
        series: [
          {
            name: '访问来源',
            type: 'pie',
            radius: '50%',
            data: chartData
          }
        ]
      };
      // 设置 echarts 图表的 options
      chart.setOption(option);
    });
  },
  methods: {
    submit() {
      // 处理问卷提交逻辑

      const extractedData = this.questions.map(question => {
        return {
          ids: question.optionsId,
          type: question.type,
          answer: question.answer,
          selectedAnswer: question.selectedAnswer,
          selectedAnswers: question.selectedAnswers

        };
      });
      console.log(extractedData);
      request.post('/answer/save',extractedData).then(res => {
        if(res.code == 200){
          ElMessage.success('操作成功')
        }else {

        }
      })
      console.log(this.questions);

    },
    load() {
      request.get('/survey/selectCondition/'+this.surveyId).then(res => {
        if(res.code == 200){
          this.questions = res.data
          console.log(this.questions);
           this.myData = this.questions.map(question => {
                  return {
                    value: question.counts,
                    name: question.options
                  };
                });

             this.data = this.myData.map(item => {
            const groupData = [];
            for (let i = 0; i < item.name.length; i++) {
              groupData.push({value: item.value[i], name: item.name[i] });
            }
            return groupData;
          });
          console.log(this.data)
          console.log(this.data[0]);
          ElMessage.success('操作成功')
          // this.renderCharts()
        }else{

        }
      })
    },
    renderCharts() {
      console.log(this.data)
      this.data.forEach((chartData, index) => {
        const chartContainer = this.$refs.chart[index][0];
        const chart = echarts.init(chartContainer);
        const option = {
          series: [
            {
              name: '访问来源',
              type: 'pie',
              radius: '50%',
              data: chartData
            }
          ]
        };
        chart.setOption(option);
      });
    },
    try(){
      console.log(this.data);
      console.log(this.questions);
    }
  },
};
</script>
<style>
.chart-container {
  width: 400px;
  height: 300px;
}
</style>