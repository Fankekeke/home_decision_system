
<template>
  <div class="consumption-container" style="width: 100%">
    <!-- 使用 Row 和 Col 实现并排布局 -->
    <a-row :gutter="20">
      <!-- 设备列表 -->
      <a-col :span="6">
        <a-card title="设备列表" class="card">
          <a-list item-layout="horizontal" :data-source="deviceList">
            <a-list-item slot="renderItem" slot-scope="device">
              <div @click="viewDeviceHistory(device.id)" class="device-item" style="width: 100%">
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

      <!-- 历史用电信息 -->
      <a-col :span="18">
        <!-- 新增总功耗展示 -->
        <a-card v-if="totalPowerConsumption" title="设备总功耗" class="card" style="margin-bottom: 15px">
          <div class="summary-container">
            <div v-if="periodStart && periodEnd" class="time-range">
              <p>统计时间范围: {{ periodStart }} 至 {{ periodEnd }}</p>
            </div>
            <p class="total-consumption">总功耗: {{ totalPowerConsumption }} kWh</p>
          </div>
        </a-card>
        <a-card v-if="selectedDeviceHistory.length > 0" title="历史用电信息" class="card">
          <a-table
            :columns="historyColumns"
            :data-source="selectedDeviceHistory"
            :pagination="false"
            row-key="id"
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
      selectedDeviceHistory: [],
      periodStart: null, // 新增字段
      periodEnd: null, // 新增字段
      totalPowerConsumption: null, // 新增字段
      historyColumns: [
        { title: '日期', dataIndex: 'date', key: 'date' },
        { title: '用电量 (kWh)', dataIndex: 'consumption', key: 'consumption' }
      ]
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
    viewDeviceHistory (deviceId) {
      this.$get('/cos/device-info/queryDeviceElectricityHistory', {
        deviceId: deviceId
      }).then((r) => {
        const data = r.data.dailyElectricity
        this.totalPowerConsumption = r.data.totalPowerConsumption.toFixed(2)
        this.periodStart = r.data.periodStart // 赋值开始时间
        this.periodEnd = r.data.periodEnd // 赋值结束时间
        this.selectedDeviceHistory = data.map(item => ({
          date: item.date,
          consumption: item.consumption.toFixed(2)
        }))
      })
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

/* 时间范围展示 */
.time-range {
  margin-top: 15px;
  font-size: 1rem;
  color: #555;
  text-align: center;
  padding: 10px;
  background-color: #fafafa;
  border-radius: 8px;
}

.summary-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.total-consumption {
  font-size: 1.2rem;
  font-weight: 600;
  color: #1890ff; /* 蓝色突出总功耗 */
}
</style>
