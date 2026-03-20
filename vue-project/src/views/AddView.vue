<template>
  <div>
    <h2>问卷调查</h2>
    <div v-for="(question, questionIndex) in questions" :key="questionIndex" class="question">
      <h3>问题 {{ questionIndex + 1 }}</h3>
      <el-form :model="question" :rules="questionRules">
        <el-form-item label="问题内容：" prop="content">
          <el-input v-model="question.content"></el-input>
        </el-form-item>
        <el-form-item label="问题类型：" prop="type">
          <el-select v-model="question.type">
            <el-option label="单选" value="single"></el-option>
            <el-option label="多选" value="multiple"></el-option>
            <el-option label="填空" value="text"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item v-if="question.type !== 'text'" label="选项：" prop="options">
          <div v-for="(option, optionIndex) in question.options" :key="optionIndex">
            <el-input v-if="option.value !== '其他'" v-model="option.value"></el-input>
            <el-input v-else v-model="question.otherOption"></el-input>
            <el-button @click="removeOption(question, optionIndex)" v-if="question.options.length > 1">删除选项</el-button>
          </div>
          <el-button @click="addOption(question)" v-if="question.type !== 'text'">新增选项</el-button>
        </el-form-item>
      </el-form>
      <div class="btn-group">
        <el-button @click="removeQuestion(questionIndex)">删除问题</el-button>
      </div>
    </div>
    <el-button type="primary" @click="addQuestion">新增问题</el-button>
    <el-button type="success" @click="submitAnswers">提交</el-button>
  </div>

</template>

<script>
export default {
  data() {
    return {
      questions: [
        {
          content: '',
          type: 'single',
          options: [
            { value: '' },
            { value: '其他' }
          ],
          otherOption: ''
        }
      ],
      questionRules: {
        content: [
          { required: true, message: '请输入问题内容', trigger: 'blur' }
        ],
        type: [
          { required: true, message: '请选择问题类型', trigger: 'change' }
        ],
        options: [
          { required: true, message: '请添加选项', trigger: 'change', type: 'array' }
        ]
      }
    };
  },
  methods: {
    addOption(question) {
      question.options.splice(-1, 0, { value: '' });
    },
    removeQuestion(questionIndex) {
      this.questions.splice(questionIndex, 1);
    },
    removeOption(question, optionIndex) {
      if (question.options.length > 1) {
        question.options.splice(optionIndex, 1);
      }
    },
    addQuestion() {
      this.questions.push({
        content: '',
        type: 'single',
        options: [
          { value: '' },
          { value: '其他' }
        ],
        otherOption: ''
      });
    },
    submitAnswers() {
      // 校验表单数据
      this.$refs.form.validate((valid) => {
        if (valid) {
          // 收集用户的答案
          const answers = this.questions.map(question => {
            const questionData = {
              content: question.content,
              answer: []
            };
            if (question.type === 'text') {
              questionData.answer.push(question.otherOption);
            } else {
              questionData.answer = question.options
                  .filter(option => option.value !== '其他')
                  .map(option => option.value);
              if (question.options.some(option => option.value === '其他') && question.otherOption) {
                questionData.answer.push(question.otherOption);
              }
            }
            return questionData;
          });
          // 在这里你可以进一步处理提交的答案，例如发送到服务器或展示在界面上
          console.log(answers);
        } else {
          this.$message.error('表单校验失败，请检查输入');
        }
      });
    }
  }
};
</script>

<style>
.question {
  margin-bottom: 20px;
}

.btn-group {
  margin-top: 10px;
}
</style>