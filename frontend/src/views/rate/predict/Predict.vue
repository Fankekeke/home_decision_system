
<template>
  <div class="consumption-container" style="width: 100%">
    <!-- 使用 Row 和 Col 实现并排布局 -->
    <a-row :gutter="20">
      <!-- 设备列表 -->
      <a-col :span="6">
        <a-card title="设备列表" class="card">
          <a-list item-layout="horizontal" :data-source="deviceList">
            <a-list-item slot="renderItem" slot-scope="device">
              <div @click="queryDeviceElectricityFuture(device.id)" class="device-item" style="width: 100%">
                <div class="device-info">
                  <div class="device-name">🌟 {{ device.name }}</div>
                  <div class="device-power">功率: {{ device.power }} W</div>
                  <div class="device-status">
                    状态:
                    <span :class="device.onlineFlag === '1' ? 'status-online' : 'status-offline'">
                      {{ device.onlineFlag === '1' ? '在线' : '离线' }}
                    </span>
                  </div>
                  <div class="device-last-open">上次开关时间: {{ device.lastOpenDate }}</div>
                </div>
              </div>
            </a-list-item>
          </a-list>
        </a-card>
      </a-col>

      <a-col :span="18">
        <a-card v-if="futurePredictions.length > 0" title="未来用电预测" class="card">
          <div class="summary-container">
            <div v-if="predictionPeriod" class="prediction-period">
              <p>预测周期: {{ predictionPeriod }}</p>
            </div>
            <div class="chart-container">
              <apexchart
                ref="chart"
                type="line"
                height="250"
                :options="chartOptions"
                :series="chartSeries"
              ></apexchart>
            </div>
          </div>
          <a-table
            :columns="predictionColumns"
            :data-source="futurePredictions"
            :pagination="false"
            :scroll="{ x: 1500 }"
          row-key="day1"
          />
        </a-card>
      </a-col>
    </a-row>
  </div>
</template>

<script>
import { mapState } from 'vuex'
import { Card, List, Table } from 'ant-design-vue'

export default {
  name: 'Consumption',
  components: {
    ACard: Card,
    AList: List,
    AListItem: List.Item,
    ATable: Table
  },
  data () {
    return {
      deviceList: [],
      futurePredictions: [],
      predictionPeriod: '',
      predictionColumns: Array.from({ length: 30 }, (_, i) => ({
        title: `第${i + 1}天`,
        dataIndex: `day${i + 1}`,
        width: 150,
        key: `day${i + 1}`
      })),
      chartOptions: {
        chart: {
          type: 'line',
          height: 350
        },
        xaxis: {
          categories: Array.from({ length: 30 }, (_, i) => `第${i + 1}天`)
        },
        yaxis: {
          title: {
            text: '预测用电量 (kWh)'
          }
        }
      },
      chartSeries: [{
        name: '预测用电量',
        data: []
      }]
    }
  },
  computed: {
    ...mapState({
      currentUser: state => state.account.user
    })
  },
  mounted () {
    this.queryDeviceListByUser()
  },
  methods: {
    queryDeviceListByUser () {
      this.$get('/cos/device-info/queryDeviceList', {
        userId: this.currentUser.userId
      }).then((r) => {
        const data = r.data.data
        this.deviceList = data // 将设备列表保存到组件数据中
      })
    },

    queryDeviceElectricityFuture(deviceId) {
      this.$get('/cos/device-info/queryDeviceElectricityFuture', {
        deviceId: deviceId
      }).then((r) => {
        const data = r.data;
        const predictions = {};
        const chartData = data.futurePredictions.map(value => parseFloat(value.toFixed(2)));
        data.futurePredictions.forEach((value, index) => {
          predictions[`day${index + 1}`] = value.toFixed(2);
        });

        this.futurePredictions = [predictions];
        this.predictionPeriod = data.predictionPeriod;

        // 替换整个 chartSeries 数组以触发响应式更新
        this.chartSeries = [{
          name: '预测用电量',
          data: chartData
        }];

        // 手动刷新图表（可选）
        this.$nextTick(() => {
          if (this.$refs.chart) {
            this.$refs.chart.updateSeries([{
              name: '预测用电量',
              data: chartData
            }]);
          }
        });
      });
    }
  }
}
</script>

<style scoped>

/* 整体容器 */
.consumption-container {
  padding: 30px;
  background-color: #f0f2f5; /* 更浅的背景色 */
}

/* 卡片样式 */
.card {
  margin-bottom: 20px;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05); /* 更轻的阴影 */
  border: none; /* 移除边框，增强平面感 */
  transition: all 0.3s ease; /* 悬停动画 */
}

.card:hover {
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.1); /* 悬停时加深阴影 */
}

/* 设备列表项 */
.device-item {
  cursor: pointer;
  padding: 15px;
  border-bottom: 1px solid #e8e8e8; /* 更细的分割线 */
  transition: background-color 0.2s ease;
}

.device-item:hover {
  background-color: #f9f9f9; /* 悬停背景色 */
}

/* 设备信息 */
.device-info {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.device-name {
  font-weight: 600;
  font-size: 1.1rem;
  color: #333;
}

.device-power,
.device-last-open {
  font-size: 0.95rem;
  color: #666;
}

/* 状态标签 */
.status-online {
  color: #52c41a; /* 绿色 */
  font-weight: 600;
}

.status-offline {
  color: #ff4d4f; /* 红色 */
  font-weight: 600;
}

/* 预测周期展示 */
.prediction-period {
  margin-bottom: 15px;
  font-size: 1rem;
  color: #555;
  text-align: center;
  padding: 10px;
  background-color: #fafafa;
  border-radius: 8px;
}

/* 图表容器 */
.apexcharts-container {
  margin-top: 20px;
}

.summary-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.chart-container {
  width: 80%;
}

/* 设备列表项 */
.device-item {
  cursor: pointer;
  padding: 15px;
  border-bottom: 1px solid #e8e8e8; /* 更细的分割线 */
  transition: all 0.3s ease; /* 平滑过渡效果 */
  border-radius: 8px; /* 轻微圆角 */
}

.device-item:hover {
  background-color: #f0f8ff; /* 悬停背景色 */
  transform: translateY(-2px); /* 轻微上移效果 */
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08); /* 悬停阴影 */
}

/* 设备信息 */
.device-info {
  display: flex;
  flex-direction: column;
  gap: 10px; /* 增大间距 */
}

.device-name {
  font-weight: 600;
  font-size: 1.2rem;
  color: #2c3e50; /* 深灰色标题 */
}

.device-power,
.device-last-open {
  font-size: 0.95rem;
  color: #7f8c8d; /* 浅灰色副文本 */
}

/* 状态标签 */
.status-online {
  color: #27ae60; /* 绿色 */
  font-weight: 600;
  position: relative;
  padding-left: 10px;
}

.status-online::before {
  content: "●"; /* 在线状态图标 */
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  margin-right: 10px;
  color: #27ae60;
}

.status-offline {
  color: #e74c3c; /* 红色 */
  font-weight: 600;
  position: relative;
  padding-left: 10px;
}

.status-offline::before {
  content: "●"; /* 离线状态图标 */
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  margin-right: 10px;
  color: #e74c3c;
}
</style>
