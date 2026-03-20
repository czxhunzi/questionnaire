<template>
  <div>
    <h2>调查问卷页面</h2>

    <div v-for="(question, index) in questions" :key="index">
<!--      :key="index" 是 Vue 中的绑定键（Binding Key）的用法。在 Vue 的 v-for 指令中，每个项都需要一个唯一的键（key）来帮助 Vue 识别和跟踪列表中的每个元素的身份。:key 是一种用于绑定键的特殊语法-->
      <h3>问题 {{ index + 1 }}</h3>
      <label>问题内容：</label>
      <input v-model="question.content" type="text">
      <select v-model="question.type">
        <option value="单选">单选</option>
        <option value="多选">多选</option>
        <option value="填空">填空</option>
      </select>
      <button @click="addOption(index)" v-if="question.type !== '填空'">添加选项</button>
      <button @click="removeQuestion(index)">移除问题</button>

      <div v-if="question.type === '单选' || question.type === '多选'">
        <h4>选项</h4>
        <ul>
          <li v-for="(option, optionIndex) in question.options" :key="optionIndex">
            <input v-model="question.options[optionIndex]" type="text">
            <button @click="removeOption(index, optionIndex)">移除选项</button>
          </li>
        </ul>
      </div>
      <div v-if="question.type === '填空'">
        <h4>填空答案</h4>
        <input v-model="question.area" type="text">
      </div>
    </div>

    <button @click="addQuestion">添加问题</button>

    <button @click="submitQuestionnaire">提交问卷</button>
  </div>
</template>

<script>
import request from "../../utils/request";
import {ElMessage} from "element-plus";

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
        }
      ],
      surveyId: '',
    };
  },
  created() {
    this.surveyId = this.$route.query.surveyId;
    this.load()

  },
  methods: {
    addQuestion() {
      this.questions.push({
        content: '',
        type: '单选',
        options: [],
        optionsId: [],
        questionId: '',
      });
    },
    removeQuestion(index) {
      this.questions.splice(index, 1);
    },
    addOption(questionIndex) {
      this.questions[questionIndex].options.push('');
    },
    removeOption(questionIndex, optionIndex) {
      this.questions[questionIndex].options.splice(optionIndex, 1);
    },
    submitQuestionnaire() {
      console.log(this.questions);
      const extractedData = this.questions.map(question => {
        return {
          id: question.questionId,
          content: question.content,
          type: question.type,
          surveyId: this.surveyId,
        };
      });
      console.log(extractedData);
      request.post('/question/saveLot',extractedData).then(res => {
        if (res.code === '200') {
          ElMessage.success('操作成功')
          const data = res.data;
          console.log(data);
          data.forEach((value, index) => {
            this.questions[index].questionId = value;
          })
          const optionData = this.questions.map(question => {
            return {
              optionsId: question.optionsId,
              surveyId: this.surveyId,
              questionId: question.questionId,
              options: question.options,
            }
          })
          console.log(optionData);
          request.post('/choice/saveLot',optionData).then(res => {
            if(res.code == 200){
              ElMessage.success('操作成功')
            }else {

            }
          })
        } else {
          ElMessage.error(res.msg)
        }
      })
    },
    load() {
          request.get('/survey/selectByIdDetail/'+this.surveyId).then(res => {
           if(res.code == 200){
             this.questions = res.data
             ElMessage.success('操作成功')
           }else{

           }
          })
        },
  }
};
</script>