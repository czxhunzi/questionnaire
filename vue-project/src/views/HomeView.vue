<script>//上面最好不带set up，用vue2.0的语法
import { ref, reactive } from "vue";
import request from "../../utils/request";
import {ElMessage} from "element-plus";
export default {
  name: 'HomeView',
  data() {
    return {
      tableData: [],
      total: 0,
      params: {//中文意思为参数
        pageNum: 1,
        pageSize: 2,
        name: '',
      },
      form: {},
      dialogFormVisible: false,
      value:'',
      // value是实际选中的值，label是标签上我们看到的值
      options: []
    }
  },
  created() {
    this.load()

  },
  methods: {

    Add() {
      this.form = {};
      this.dialogFormVisible = true;
    },

    remove(row) {
      // 1表示一行
      request.delete('/user/remove/' + row.id).then(res => {
        console.log(res);
        // console.log(pageNum+pageSize);
        ElMessage.success("删除成功")
        this.load();
      })

    },

    handle(row) {
      this.dialogFormVisible = true;
      request.get('/user/selectById/' + row.id).then(res => {
        console.log(res);
        // console.log(pageNum+pageSize);
        this.form = res.data

      })

    },

    load() {
      request.get('/user/selectPage',{params: this.params}).then(res => {
        this.tableData = res.data.records
        this.total = res.data.total
        this.try()
      })
    },
    handleSizeChange(pageSize) {
      this.pageSize = pageSize;
      this.load()
    },

    handleCurrentChange(pageNum) {
      this.params.pageNum = pageNum;
      this.load();

    },

    save() {
      request.post('/user/saveOrUpdate', this.form).then(res => {
        if (res.code === '200') {
          ElMessage.success('操作成功')
          this.dialogFormVisible = false;
          this.load();
        } else {
          ElMessage.error(res.msg)
        }
      })
    },
    try(){
      console.log(this.tableData)
    }

  }
}
</script>

<template>
  <div>
    <el-input style="width: 300px" v-model="params.name"></el-input>
    <el-button type="primary" @click="Add">新增数据</el-button>
    <el-button type="primary" @click="load">查询数据</el-button>

    <div>
      <el-table :data="tableData" style="width: 100%">
        <el-table-column prop="id" label="Id" width="180" align="center" />
        <el-table-column prop="name" label="Name" width="180" align="center" />
        <el-table-column prop="password" label="Password" width="180" align="center" />
        <el-table-column fixed="right" label="Operations" width="120">
          <template #default="scope">
            <!-- #default带的是当前行对象 -->
            <el-button
              link
              type="primary"
              size="small"
              @click="handle(scope.row)"
              >编辑</el-button
            >
            <el-button
              link
              type="danger"
              size="small"
              @click="remove(scope.row)"
              >删除</el-button
            >
          </template>
        </el-table-column>
      </el-table>
    </div>
    <div>
      <el-pagination background layout="prev, pager, next"
                     :current-page="params.pageNum"
                     :page-size="params.pageSize"
                     @size-change="handleSizeChange"
                     @current-change="handleCurrentChange"
                     :total="total " />
    </div>
    <el-dialog v-model="dialogFormVisible" title="信息修改">
      <el-form :model="form">
        <el-form-item label="Name" :label-width="120">
          <el-input v-model="form.name" autocomplete="off" />
        </el-form-item>
        <el-form-item label="Password" :label-width="120">
          <el-input v-model="form.password" autocomplete="off" />
        </el-form-item>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogFormVisible = false">Cancel</el-button>
          <el-button type="primary" @click="save"> Confirm </el-button>
        </span>
      </template>
    </el-dialog>
<!--    <el-select v-model="value" class="m-2" placeholder="Select" size="large">-->
<!--      <el-option-->
<!--          v-for="item in options"-->
<!--          :key="item.id"-->
<!--          :label="item.name"-->
<!--          :value="item.id"-->
<!--      />-->
<!--    </el-select>-->
  </div>
</template>
