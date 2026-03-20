<script>

import {defineComponent} from "vue";
import {RouterView} from "vue-router";

export default defineComponent({
  components: {RouterView}
})
</script>

<template>

<!--  <div style="background-image: linear-gradient(to bottom,#CDECFD 0%,#ffffff 90%)">-->
<!--    &lt;!&ndash;      头部区域&ndash;&gt;-->
<!--    <div style="height: 60px;line-height: 60px;margin-bottom: 2px;display: flex">-->

<!--      <div style="width: 300px">-->
<!--        <img src="@/assets/library.png" alt="" style="width: 40px;height: 40px;position: relative;top: 10px;left: 20px">-->
<!--        <span style="margin-left: 30px;font-size: 24px">图书管理系统</span>-->
<!--      </div>-->
<!--&lt;!&ndash;      <div style="flex: 1;text-align: right;padding-right: 20px ">&ndash;&gt;-->
<!--&lt;!&ndash;        <el-dropdown>&ndash;&gt;-->
<!--&lt;!&ndash;                  <span class="el-dropdown-link" style="cursor: pointer">&ndash;&gt;-->
<!--&lt;!&ndash;                      {{admin.username}}<i class="el-icon-arrow-down el-icon&#45;&#45;right"></i>&ndash;&gt;-->
<!--&lt;!&ndash;                  </span>&ndash;&gt;-->
<!--&lt;!&ndash;          <el-dropdown-menu slot="dropdown" style="margin-top: -5px">&ndash;&gt;-->
<!--&lt;!&ndash;            <el-dropdown-item><div style="width: 50px;text-align: center" @click="logout">退出</div></el-dropdown-item>&ndash;&gt;-->
<!--&lt;!&ndash;          </el-dropdown-menu>&ndash;&gt;-->
<!--&lt;!&ndash;        </el-dropdown>&ndash;&gt;-->
<!--&lt;!&ndash;      </div>&ndash;&gt;-->
<!--    </div>-->
<!--    &lt;!&ndash;      侧边栏和主体&ndash;&gt;-->
<!--    <div style="display: flex">-->
<!--      &lt;!&ndash;        侧边导航栏&ndash;&gt;-->
<!--      <div style="width: 200px;overflow: hidden;margin-right: 2px;margin-top:12px;height: 200px;min-height: calc(100vh - 62px)">-->
<!--        &lt;!&ndash;       calc函数用来使左边铺满，并且减号必须用空格隔开&ndash;&gt;-->
<!--        <el-menu :default-active="$route.path" router class="el-menu-demo" >-->
<!--          &lt;!&ndash;          $route.path router表示路由&ndash;&gt;-->
<!--          <el-menu-item index="/">-->
<!--            <i class="el-icon-s-home"></i>-->
<!--            &lt;!&ndash;            去Element上找图标&ndash;&gt;-->
<!--            <span>首页</span>-->
<!--          </el-menu-item>-->
<!--          &lt;!&ndash;          index里面写上实际路由菜单 /菜单来自于router&ndash;&gt;-->

<!--          <el-submenu index="book">-->
<!--            <template slot="title">-->
<!--              <i class="el-icon-notebook-1"></i>-->
<!--              <span>图书管理</span>-->
<!--            </template>-->
<!--            <el-menu-item index="/addBook">图书添加</el-menu-item>-->
<!--            <el-menu-item index="/BookList">图书列表</el-menu-item>-->
<!--          </el-submenu>-->
<!--          <el-submenu index="category">-->
<!--            <template slot="title">-->
<!--              <i class="el-icon-menu"></i>-->
<!--              <span>图书分类管理</span>-->
<!--            </template>-->
<!--            <el-menu-item index="/addCategory">分类添加</el-menu-item>-->
<!--            <el-menu-item index="/CategoryList">分类列表</el-menu-item>-->
<!--          </el-submenu>-->
<!--          <el-submenu index="borrow">-->
<!--            <template slot="title">-->
<!--              <i class="el-icon-document-copy"></i>-->
<!--              <span>借书管理</span>-->
<!--            </template>-->
<!--            <el-menu-item index="/addBorrow">借书添加</el-menu-item>-->
<!--            <el-menu-item index="/BorrowList">借书列表</el-menu-item>-->
<!--          </el-submenu>-->
<!--          <el-submenu index="ret">-->
<!--            <template slot="title">-->
<!--              <i class="el-icon-document"></i>-->
<!--              <span>还书管理</span>-->
<!--            </template>-->
<!--            <el-menu-item index="/RetList">还书列表</el-menu-item>-->
<!--          </el-submenu>-->
<!--          <el-submenu index="user">-->
<!--            <template slot="title">-->
<!--              <i class="el-icon-user"></i>-->
<!--              <span>用户管理</span>-->
<!--            </template>-->
<!--            <el-menu-item index="/addUser">添加用户</el-menu-item>-->
<!--            <el-menu-item index="/userList">用户列表</el-menu-item>-->
<!--          </el-submenu>-->
<!--          <el-submenu index="admin">-->
<!--            <template slot="title">-->
<!--              <i class="el-icon-s-custom"></i>-->
<!--              <span>管理员管理</span>-->
<!--            </template>-->
<!--            <el-menu-item index="/addAdmin">管理员添加</el-menu-item>-->
<!--            <el-menu-item index="/adminList">管理员列表</el-menu-item>-->
<!--          </el-submenu>-->
<!--        </el-menu>-->
<!--      </div>-->
<!--      <div style="flex: 1;padding: 10px">-->
<!--        <RouterView />-->
<!--      </div>-->
<!--    </div>-->

<!--  </div>-->



</template>

<style scoped>

</style>