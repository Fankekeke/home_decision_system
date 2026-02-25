
<template>
  <div class="consumption-container" style="width: 100%">
    <!-- 高耗电设备 -->
    <a-card title="高耗电设备" class="card">
      <div class="content-section">
        <a-list item-layout="horizontal" :data-source="highConsumptionDevices">
          <a-list-item slot="renderItem" slot-scope="device">
            <div class="device-item">
              <!-- 左侧：图标和设备名称 -->
              <div class="left-section">
                <span class="icon">🌟</span>
                <div class="device-name">{{ device.deviceName }}</div>
              </div>

              <!-- 右侧：详细信息 -->
              <div class="right-section">
                <div class="detail-row">
                  <span class="label">总能耗:</span>
                  <span class="value">{{ device.totalConsumption.toFixed(1) }}</span>
                  <span class="unit">kWh</span>
                </div>
                <div class="detail-row">
                  <span class="label">功率:</span>
                  <span class="value">{{ device.powerRating }}</span>
                  <span class="unit">W</span>
                </div>
                <div class="detail-row">
                  <span class="label">平均运行时间:</span>
                  <span class="value">{{ device.avgRunTime.toFixed(1) }}</span>
                  <span class="unit">小时</span>
                </div>
              </div>
            </div>
          </a-list-item>
        </a-list>
      </div>
    </a-card>

    <!-- 使用模式 -->
    <a-card title="使用模式" class="card">
      <a-row :gutter="12">
        <a-col span="24">
          <div class="content-section">
            <p>用电高峰期: <strong>{{ usagePatterns.peakUsageHour }}</strong> 点</p>
            <p>平均连续运行时间: <strong>{{ usagePatterns.avgContinuousRunTime.toFixed(1) }}</strong> 小时</p>
            <p>最大连续运行时间: <strong>{{ usagePatterns.maxContinuousRunTime.toFixed(1) }}</strong> 小时</p>
            <h4>每小时使用分布:</h4>
            <a-list item-layout="horizontal" :data-source="Object.entries(usagePatterns.hourlyUsageDistribution)">
              <a-list-item slot="renderItem" slot-scope="[hour, value]">
                ⏰ {{ hour }} 点: {{ value }} 次
              </a-list-item>
            </a-list>
          </div>
        </a-col>
      </a-row>
    </a-card>

    <!-- 设备统计图表 -->
    <a-card title="设备能耗统计" class="card">
      <apexchart
        type="bar"
        height="250"
        :options="chartOptions"
        :series="series"
      ></apexchart>
    </a-card>

    <!-- 设备统计 -->
    <a-card title="设备统计" class="card">
      <a-table
        :columns="deviceColumns"
        :data-source="deviceStatistics"
        :pagination="false"
        row-key="deviceId"
      />
    </a-card>

    <!-- 维护指标 -->
    <a-card title="维护指标" class="card">
      <a-list item-layout="horizontal" :data-source="maintenanceIndicators.maintenanceIndicators">
        <a-list-item slot="renderItem" slot-scope="indicator">
          🔧 {{ indicator.deviceName }} - 使用强度: {{ indicator.usageIntensity.toFixed(1) }},
          运行变异性: {{ indicator.runtimeVariability.toFixed(1) }},
          风险等级:
          <span :class="`risk-${indicator.riskLevel.toLowerCase()}`">{{ indicator.riskLevel }}</span>
        </a-list-item>
      </a-list>
    </a-card>

    <!-- 推荐建议 -->
    <a-card title="推荐建议" class="card recommendations">
      <a-list item-layout="horizontal" :data-source="recommendations">
        <a-list-item slot="renderItem" slot-scope="rec">
          💡 {{ rec }}
        </a-list-item>
      </a-list>
    </a-card>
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
      chartOptions: {
        chart: {
          type: 'bar',
          height: 350
        },
        plotOptions: {
          bar: {
            horizontal: false
          }
        },
        xaxis: {
          categories: [] // 设备名称
        },
        yaxis: {
          title: {
            text: '总能耗 (kWh)'
          }
        },
        fill: {
          opacity: 1
        }
      },
      series: [
        {
          name: '总能耗',
          data: [] // 能耗数据
        }
      ],
      highConsumptionDevices: [],
      usagePatterns: {},
      deviceStatistics: [],
      maintenanceIndicators: {},
      recommendations: [],
      deviceColumns: [
        { title: '设备名称', dataIndex: 'deviceName', key: 'deviceName' },
        { title: '功率 (W)', dataIndex: 'powerRating', key: 'powerRating' },
        { title: '总运行时间 (小时)', dataIndex: 'totalRunTime', key: 'totalRunTime', customRender: val => val.toFixed(1) },
        { title: '平均运行时间 (小时)', dataIndex: 'avgRunTime', key: 'avgRunTime', customRender: val => val.toFixed(1) },
        { title: '最大运行时间 (小时)', dataIndex: 'maxRunTime', key: 'maxRunTime', customRender: val => val.toFixed(1) },
        { title: '最小运行时间 (小时)', dataIndex: 'minRunTime', key: 'minRunTime', customRender: val => val.toFixed(1) },
        { title: '标准差', dataIndex: 'stdDev', key: 'stdDev', customRender: val => val.toFixed(1) },
        { title: '会话次数', dataIndex: 'sessionCount', key: 'sessionCount' },
        { title: '总能耗 (kWh)', dataIndex: 'totalConsumption', key: 'totalConsumption', customRender: val => val.toFixed(1) }
      ]
    }
  },
  computed: {
    ...mapState({
      currentUser: state => state.account.user
    })
  },
  mounted () {
    this.queryElectricityRateByUser()
  },
  methods: {
    queryElectricityRateByUser () {
      this.$get('/cos/device-info/queryElectricityRateByUser', {
        userId: this.currentUser.userId
      }).then((r) => {
        const data = r.data
        this.highConsumptionDevices = data.highConsumptionDevices || []
        this.usagePatterns = data.usagePatterns || {}
        this.deviceStatistics = data.deviceStatistics || []
        this.maintenanceIndicators = data.maintenanceIndicators || {}
        this.recommendations = data.recommendations || []

        // 更新图表数据
        this.updateChartData()
      })
    },
    updateChartData () {
      const categories = this.deviceStatistics.map(device => device.deviceName)
      const energyData = this.deviceStatistics.map(device => parseFloat(device.totalConsumption.toFixed(1)))

      this.chartOptions.xaxis.categories = categories
      this.series[0].data = energyData
    }
  }
}
</script>

<style scoped>
/* 全局容器 */
.consumption-container {
  padding: 10px;
  background-color: #f5f7fa; /* 浅灰蓝背景 */
  font-family: 'Helvetica Neue', Arial, sans-serif;
}

/* 卡片样式 */
.card {
  background-color: #ffffff;
  border: 1px solid #e0e6ed; /* 细边框 */
  border-radius: 8px;
  padding: 10px;
  margin-bottom: 8px;
  transition: background-color 0.2s ease;
}

.card:hover {
  background-color: #f9fafb; /* 悬停时轻微变色 */
}

/* 标题样式 */
.card-title {
  font-size: 1.5rem; /* 更大字号 */
  font-weight: 700; /* 加粗 */
  color: #1a202c; /* 深色标题 */
  margin-bottom: 15px;
  border-bottom: 2px solid #4a90e2; /* 蓝色下划线 */
  padding-bottom: 8px;
}

/* 内容区域样式 */
.content-section {
  font-size: 0.95rem; /* 稍小字号 */
  color: #4a5568; /* 深灰正文 */
  line-height: 1.6; /* 行高优化 */
  padding: 10px 0;
}

/* 列表项样式 */
.list-style {
  list-style-type: none;
  padding: 0;
}

.list-style li {
  padding: 10px 0;
  border-bottom: 1px dashed #e0e6ed;
  font-size: 0.95rem;
  color: #4a5568;
}

.list-style li:last-child {
  border-bottom: none;
}

/* 表格样式 */
.styled-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
  font-size: 0.9rem;
}

.styled-table th,
.styled-table td {
  padding: 12px;
  text-align: center;
  border: 1px solid #e0e6ed;
}

.styled-table thead {
  background-color: #f1f5f9; /* 表头浅灰背景 */
  color: #2d3748;
  font-weight: 600;
}

.styled-table tbody tr:nth-child(even) {
  background-color: #f9fafb;
}

/* 风险等级颜色 */
.risk-high {
  color: #e53e3e; /* 红色 */
  font-weight: bold;
}

.risk-medium {
  color: #dd6b20; /* 橙色 */
  font-weight: bold;
}

.risk-low {
  color: #38a169; /* 绿色 */
  font-weight: bold;
}

.device-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 0;
}

.left-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-right: 20px;
}

.icon {
  font-size: 1.5rem;
  margin-bottom: 5px;
}

.device-name {
  font-size: 1rem;
  font-weight: 600;
  color: #1a202c;
}

.right-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.detail-row {
  display: flex;
  align-items: center;
  font-size: 0.9rem;
  color: #4a5568;
}

.label {
  margin-right: 5px;
  color: #718096;
}

.value {
  font-weight: 500;
  color: #1a202c;
}

.unit {
  margin-left: 5px;
  color: #a0aec0;
  font-size: 0.85rem;
}
</style>
