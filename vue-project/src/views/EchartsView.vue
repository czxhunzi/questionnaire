<template>
  <div>
    <div v-for="(chartData, index) in nestedData" :key="index" ref="chartContainer" style="width: 400px; height: 300px;"></div>
  </div>
</template>

<script>
// 导入 echarts 库
import * as echarts from 'echarts';

export default {
  data() {
    return {
      nestedData: [
        [
          { name: 'A', value: 10 },
          { name: 'B', value: 20 },
          { name: 'C', value: 30 }
        ],
        [
          { name: 'X', value: 15 },
          { name: 'Y', value: 25 },
          { name: 'Z', value: 35 }
        ]
      ]
    };
  },
  mounted() {
    // 遍历嵌套数组的每个子数组
    this.nestedData.forEach((chartData, index) => {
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
  }
};
</script>