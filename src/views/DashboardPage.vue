<template>
  <div class="app-shell">
    <header class="app-header">
      <h1>金价告警控制台</h1>
      <p>首页展示分时与 K 线趋势，叠加当前阈值标线与历史告警打点，支持最近 6 小时到 15 分钟快速切换。</p>
    </header>
    <main class="app-content">
      <el-card class="section-card kline-card">
        <div class="section-head">
          <div class="kline-head-title">
            <p class="section-title">金价趋势图</p>
            <el-radio-group v-model="klineState.chartType" size="small" class="kline-type-group">
              <el-radio-button label="area">分时</el-radio-button>
              <el-radio-button label="candlestick">K线</el-radio-button>
            </el-radio-group>
          </div>
          <div class="inline-actions kline-actions">
            <el-radio-group
              v-model="klineState.range"
              class="kline-range-group"
              @change="handleRangeChange"
            >
              <el-radio-button v-for="item in klineRanges" :key="item.value" :label="item.value">
                {{ item.label }}
              </el-radio-button>
            </el-radio-group>
            <el-button
              type="primary"
              class="kline-refresh-btn"
              :loading="klineState.loading"
              @click="handleFetchKline"
            >
              刷新图表
            </el-button>
          </div>
        </div>
        <div class="kline-summary">
          <span>最新价：{{ klineState.latestPrice }}</span>
          <span>币种：{{ klineState.latestSymbol }}</span>
          <span>最新时间：{{ klineState.latestTime }}</span>
          <span>样本数：{{ klineState.windowData.length }}</span>
          <span v-if="activeThresholdNumber != null" class="kline-summary-threshold">
            监控阈值：{{ formatThreshold(activeThresholdNumber) }}
          </span>
        </div>
        <div class="chart-wrapper">
          <GoldPriceChart
            :chart-type="klineState.chartType"
            :points="klineState.windowData"
            :candles="klineState.candles"
            :bucket-minutes="activeBucketMinutes"
            :threshold="activeThresholdNumber"
            :alerts="klineState.alerts"
            :is-phone-viewport="isPhoneViewport"
          />
        </div>
      </el-card>

      <div
        class="mobile-tab-swipe-zone"
        @touchstart.passive="handleTabTouchStart"
        @touchmove.passive="handleTabTouchMove"
        @touchend="handleTabTouchEnd"
        @touchcancel="resetTabTouchState"
      >
        <el-tabs v-model="activeTab" type="border-card">
          <el-tab-pane label="智能对话" name="ai-chat">
            <el-card class="section-card ai-chat-card">
              <div class="ai-chat-layout">
                <aside class="ai-chat-sidebar">
                  <div class="ai-chat-sidebar-head">
                    <p class="section-title">对话列表</p>
                    <el-button size="small" type="primary" plain :disabled="aiChatState.sending" @click="handleCreateAiChatSession">
                      新对话
                    </el-button>
                  </div>
                  <div v-loading="aiChatState.sessionsLoading" class="ai-chat-session-list">
                    <el-empty
                      v-if="!aiChatState.sessions.length"
                      description="暂无历史对话"
                      :image-size="72"
                    />
                    <div
                      v-for="session in aiChatState.sessions"
                      :key="session.sessionId"
                      role="button"
                      tabindex="0"
                      class="ai-chat-session-item"
                      :class="{
                        'is-active': session.sessionId === aiChatState.activeSessionId,
                        'is-disabled': aiChatState.sending,
                      }"
                      @click="handleSelectAiChatSession(session.sessionId)"
                      @keydown.enter.prevent="handleSelectAiChatSession(session.sessionId)"
                    >
                      <div class="ai-chat-session-head">
                        <span class="ai-chat-session-title">{{ session.title || '未命名对话' }}</span>
                        <div class="ai-chat-session-ops" @click.stop>
                          <el-button
                            type="primary"
                            link
                            size="small"
                            :disabled="aiChatState.sending"
                            @click="handleRenameAiChatSession(session)"
                          >
                            重命名
                          </el-button>
                          <el-button
                            type="danger"
                            link
                            size="small"
                            :disabled="aiChatState.sending"
                            @click="handleDeleteAiChatSession(session)"
                          >
                            删除
                          </el-button>
                        </div>
                      </div>
                      <span class="ai-chat-session-time">{{ formatDateTimeValue(session.updatedAt) }}</span>
                    </div>
                  </div>
                </aside>

                <section class="ai-chat-panel">
                  <div class="ai-chat-panel-head">
                    <p class="section-title">智能对话</p>
                    <el-button
                      size="small"
                      :loading="aiChatState.sessionsLoading"
                      @click="handleFetchAiChatSessions"
                    >
                      刷新对话
                    </el-button>
                  </div>
                  <div ref="aiChatMessagesRef" v-loading="aiChatState.messagesLoading" class="ai-chat-messages">
                    <el-empty
                      v-if="!aiChatState.messages.length"
                      description="选择对话或直接输入问题"
                      :image-size="90"
                    />
                    <div
                      v-for="message in aiChatState.messages"
                      :key="message.id"
                      class="ai-chat-message"
                      :class="`is-${message.role}`"
                    >
                      <div class="ai-chat-bubble">
                        <div class="ai-chat-role">{{ formatAiChatRole(message.role) }}</div>
                        <div class="ai-chat-content" v-html="renderAiChatMarkdown(message.content)" />
                        <div v-if="message.streaming" class="ai-chat-streaming-line">
                          <span v-if="message.streaming" class="ai-chat-cursor" />
                        </div>
                        <div class="ai-chat-message-time">{{ formatDateTimeValue(message.createdAt) }}</div>
                      </div>
                    </div>
                  </div>
                  <div class="ai-chat-composer">
                    <el-input
                      v-model="aiChatState.input"
                      type="textarea"
                      maxlength="4000"
                      show-word-limit
                      :autosize="{ minRows: 2, maxRows: 5 }"
                      :disabled="aiChatState.sending"
                      placeholder="输入要咨询的黄金行情问题"
                      @keydown="handleAiChatKeydown"
                    />
                    <div class="ai-chat-actions">
                      <el-button v-if="aiChatState.sending" @click="handleStopAiChat">
                        停止
                      </el-button>
                      <el-button
                        type="primary"
                        :loading="aiChatState.sending"
                        :disabled="!canSendAiChat"
                        @click="handleSendAiChat"
                      >
                        发送
                      </el-button>
                    </div>
                  </div>
                </section>
              </div>
            </el-card>
          </el-tab-pane>

          <el-tab-pane label="价格快照" name="price">
          <el-card class="section-card">
            <p class="section-title">最新价格抓取</p>
            <div class="inline-actions">
              <el-button type="primary" :loading="priceState.loading" @click="handleFetchPrice">
                立即抓取
              </el-button>
              <span v-if="priceState.result" class="value-label">
                状态：{{ priceState.result.status || '-' }}
              </span>
            </div>
            <el-divider />
            <el-descriptions :column="1" border>
              <el-descriptions-item label="抓取时间">
                {{ formatDateTimeValue(priceState.result?.fetchedAt) }}
              </el-descriptions-item>
              <el-descriptions-item label="价格">
                {{ formatPrice(priceState.result?.price) }}
              </el-descriptions-item>
              <el-descriptions-item label="币种">
                {{ priceState.result?.symbol || '-' }}
              </el-descriptions-item>
            </el-descriptions>
          </el-card>
        </el-tab-pane>

        <el-tab-pane label="阈值配置" name="threshold">
          <el-card class="section-card">
            <p class="section-title">当前阈值</p>
            <p class="threshold-value">{{ formatThreshold(thresholdState.info?.threshold) }}</p>
            <div class="inline-actions">
              <el-button :loading="thresholdState.loading" @click="handleGetThreshold">
                刷新阈值
              </el-button>
              <el-tag
                v-if="thresholdState.info"
                class="status-tag"
                :type="thresholdState.info.status === 'ok' ? 'success' : 'info'"
              >
                {{ thresholdState.info.status }}
              </el-tag>
            </div>
          </el-card>

          <el-card class="section-card">
            <p class="section-title">设置阈值</p>
            <div class="inline-actions">
              <el-input
                v-model="thresholdState.value"
                placeholder="请输入大于 0 的阈值，例如 3500.50（保存时截断为两位小数）"
                inputmode="decimal"
                style="max-width: 320px"
              />
              <el-button type="primary" :loading="thresholdState.saving" @click="handleSetThreshold">
                保存阈值
              </el-button>
              <el-button type="danger" :loading="thresholdState.clearing" @click="handleClearThreshold">
                清空阈值
              </el-button>
            </div>
          </el-card>
        </el-tab-pane>

        <el-tab-pane label="告警历史" name="alerts">
          <el-card class="section-card">
            <p class="section-title">告警查询</p>
            <div class="inline-actions alert-filter-actions">
              <el-button
                v-for="level in filterAlertLevels"
                :key="level"
                size="small"
                :type="isAlertLevelSelected(level) ? 'primary' : 'default'"
                :plain="!isAlertLevelSelected(level)"
                :disabled="alertState.loading"
                @click="toggleAlertLevel(level)"
              >
                {{ level }}
              </el-button>
              <el-radio-group
                v-model="alertState.query.direction"
                size="small"
                class="alert-direction-group"
                :disabled="alertState.loading"
                @change="handleAlertDirectionChange"
              >
                <el-radio-button label="">全部方向</el-radio-button>
                <el-radio-button label="UP">上涨</el-radio-button>
                <el-radio-button label="DOWN">下跌</el-radio-button>
              </el-radio-group>
            </div>
            <el-divider />
            <el-table stripe :data="alertState.records" style="width: 100%">
              <el-table-column prop="alertLevel" label="等级" width="110" />
              <el-table-column prop="windowMinutes" label="窗口(分钟)" width="110">
                <template #default="{ row }">
                  {{ row.windowMinutes != null && row.windowMinutes > 0 ? `${row.windowMinutes}m` : '-' }}
                </template>
              </el-table-column>
              <el-table-column prop="alertTimeBeijing" label="告警时间(北京)" min-width="200">
                <template #default="{ row }">
                  {{ formatDateTimeValue(row.alertTimeBeijing) }}
                </template>
              </el-table-column>
              <el-table-column prop="alertTimeUtc" label="告警时间(UTC)" min-width="200">
                <template #default="{ row }">
                  {{ formatDateTimeValue(row.alertTimeUtc) }}
                </template>
              </el-table-column>
              <el-table-column prop="thresholdPercent" label="阈值%" width="120" />
              <el-table-column prop="changePercent" label="涨跌幅%" width="120" />
              <el-table-column prop="baselinePrice" label="基准价" width="120">
                <template #default="{ row }">
                  {{ formatPrice(row.baselinePrice) }}
                </template>
              </el-table-column>
              <el-table-column prop="latestPrice" label="最新价" width="120">
                <template #default="{ row }">
                  {{ formatPrice(row.latestPrice) }}
                </template>
              </el-table-column>
            </el-table>
            <el-divider />
            <el-pagination
              :current-page="alertState.query.pageNum"
              :page-size="alertState.query.pageSize"
              :page-sizes="[10, 20, 50, 100]"
              :total="alertState.total"
              layout="total, sizes, prev, pager, next"
              @current-change="handleAlertPageChange"
              @size-change="handleAlertSizeChange"
            />
          </el-card>
        </el-tab-pane>

        <el-tab-pane label="报警等级配置" name="alert-level-config">
          <el-card class="section-card">
            <div class="section-head">
              <p class="section-title">等级列表</p>
              <div class="inline-actions">
                <el-button :loading="alertLevelState.loading" @click="handleFetchAlertLevels">
                  刷新列表
                </el-button>
                <el-button type="primary" @click="handleOpenAlertLevelCreateDialog">
                  新增等级
                </el-button>
              </div>
            </div>

            <el-table stripe v-loading="alertLevelState.loading" :data="alertLevelState.records" style="width: 100%">
              <el-table-column prop="levelName" label="等级编码" width="120" />
              <el-table-column prop="levelRank" label="等级序号" width="120" />
              <el-table-column prop="thresholdPercent" label="阈值%" width="120">
                <template #default="{ row }">
                  {{ formatAlertThreshold(row.thresholdPercent) }}
                </template>
              </el-table-column>
              <el-table-column prop="windowMinutes" label="统计窗口(分钟)" width="140" />
              <el-table-column prop="cooldownMinutes" label="冷却时间(分钟)" width="140" />
              <el-table-column prop="protectedLevel" label="系统内置" width="120">
                <template #default="{ row }">
                  <el-tag :type="row.protectedLevel ? 'warning' : 'info'">
                    {{ row.protectedLevel ? '是' : '否' }}
                  </el-tag>
                </template>
              </el-table-column>
              <el-table-column label="操作" width="200" fixed="right">
                <template #default="{ row }">
                  <div class="recipient-row-actions">
                    <el-button type="primary" link @click="handleOpenAlertLevelEditDialog(row.levelName)">
                      编辑
                    </el-button>
                    <el-button
                      type="danger"
                      link
                      :disabled="row.protectedLevel"
                      @click="handleDeleteAlertLevel(row)"
                    >
                      删除
                    </el-button>
                  </div>
                </template>
              </el-table-column>
            </el-table>
            <div class="recipient-total">共 {{ alertLevelState.total }} 条</div>
          </el-card>
        </el-tab-pane>

        <el-tab-pane label="收件人管理" name="recipients">
          <el-card class="section-card">
            <div class="section-head">
              <p class="section-title">收件人列表</p>
              <div class="inline-actions">
                <el-button :loading="recipientState.loading" @click="handleFetchRecipients">
                  刷新列表
                </el-button>
                <el-button type="primary" @click="handleOpenRecipientCreateDialog">
                  新增收件人
                </el-button>
              </div>
            </div>

            <el-table stripe v-loading="recipientState.loading" :data="recipientState.records" style="width: 100%">
              <el-table-column prop="id" label="ID" width="100" />
              <el-table-column prop="email" label="邮箱" min-width="260" />
              <el-table-column prop="enabled" label="启用" width="120">
                <template #default="{ row }">
                  <el-tag :type="row.enabled ? 'success' : 'info'">
                    {{ row.enabled ? '是' : '否' }}
                  </el-tag>
                </template>
              </el-table-column>
              <el-table-column prop="createdAt" label="创建时间" min-width="190">
                <template #default="{ row }">
                  {{ formatDateTimeValue(row.createdAt) }}
                </template>
              </el-table-column>
              <el-table-column prop="updatedAt" label="更新时间" min-width="190">
                <template #default="{ row }">
                  {{ formatDateTimeValue(row.updatedAt) }}
                </template>
              </el-table-column>
              <el-table-column label="操作" width="180" fixed="right">
                <template #default="{ row }">
                  <div class="recipient-row-actions">
                    <el-button type="primary" link @click="handleOpenRecipientEditDialog(row.id)">
                      编辑
                    </el-button>
                    <el-button type="danger" link @click="handleDeleteRecipient(row)">
                      删除
                    </el-button>
                  </div>
                </template>
              </el-table-column>
            </el-table>
            <div class="recipient-total">共 {{ recipientState.total }} 条</div>
          </el-card>
        </el-tab-pane>

          <el-tab-pane label="测试邮件" name="test-email">
            <el-card class="section-card">
              <p class="section-title">触发测试邮件</p>
              <div class="inline-actions">
                <el-button type="primary" :loading="emailState.loading" @click="handleSendEmail">
                  发送测试邮件
                </el-button>
                <span class="value-label">{{ emailState.message }}</span>
              </div>
            </el-card>
          </el-tab-pane>
        </el-tabs>
      </div>

      <el-dialog
        v-model="recipientState.dialogVisible"
        :title="recipientState.mode === 'create' ? '新增收件人' : '编辑收件人'"
        width="420px"
        @closed="resetRecipientForm"
      >
        <el-form ref="recipientFormRef" :model="recipientState.form" :rules="recipientRules" label-width="76px">
          <el-form-item label="邮箱" prop="email">
            <el-input
              v-model="recipientState.form.email"
              placeholder="请输入邮箱地址"
              maxlength="320"
              clearable
            />
          </el-form-item>
          <el-form-item label="启用" prop="enabled">
            <el-switch v-model="recipientState.form.enabled" />
          </el-form-item>
        </el-form>
        <template #footer>
          <div class="inline-actions recipient-dialog-footer">
            <el-button @click="recipientState.dialogVisible = false">取消</el-button>
            <el-button type="primary" :loading="recipientState.submitting" @click="handleSubmitRecipient">
              保存
            </el-button>
          </div>
        </template>
      </el-dialog>

      <el-dialog
        v-model="alertLevelState.dialogVisible"
        :title="alertLevelState.mode === 'create' ? '新增报警等级' : '编辑报警等级'"
        width="460px"
        @closed="resetAlertLevelForm"
      >
        <el-form
          ref="alertLevelFormRef"
          :model="alertLevelState.form"
          :rules="alertLevelRules"
          class="alert-level-form"
          label-width="110px"
        >
          <el-form-item label="等级编码" prop="levelName">
            <el-input
              v-model="alertLevelState.form.levelName"
              placeholder="请输入等级编码，例如 P6"
              maxlength="16"
              :disabled="alertLevelState.mode === 'edit'"
              clearable
            />
          </el-form-item>
          <el-form-item label="阈值百分比" prop="thresholdPercent">
            <el-input
              v-model="alertLevelState.form.thresholdPercent"
              placeholder="请输入 0.01~10.00，最多两位小数，例如 0.20"
              inputmode="decimal"
              clearable
            />
          </el-form-item>
          <el-form-item label="统计窗口(分钟)" prop="windowMinutes">
            <el-input-number
              v-model="alertLevelState.form.windowMinutes"
              :min="1"
              :step="1"
              controls-position="right"
            />
          </el-form-item>
          <el-form-item label="冷却时间(分钟)" prop="cooldownMinutes">
            <el-input-number
              v-model="alertLevelState.form.cooldownMinutes"
              :min="0"
              :step="1"
              controls-position="right"
            />
          </el-form-item>
        </el-form>
        <template #footer>
          <div class="inline-actions recipient-dialog-footer">
            <el-button @click="alertLevelState.dialogVisible = false">取消</el-button>
            <el-button type="primary" :loading="alertLevelState.submitting" @click="handleSubmitAlertLevel">
              保存
            </el-button>
          </div>
        </template>
      </el-dialog>
    </main>
  </div>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';
import MarkdownIt from 'markdown-it';
import GoldPriceChart from '../components/GoldPriceChart.vue';
import { isAuthErrorNotified } from '../api/client';
import { formatDateTimeValue } from '../utils/dateTime';
import {
  createAlertLevel,
  clearThreshold,
  createMailRecipient,
  deleteAiChatSession,
  deleteAlertLevel,
  deleteMailRecipient,
  fetchAiChatMessages,
  fetchAiChatSessions,
  fetchAlertLevels,
  fetchAlertList,
  fetchHistory,
  fetchMailRecipients,
  fetchPrice,
  getAlertLevel,
  getMailRecipient,
  getThreshold,
  renameAiChatSession,
  sendTestEmail,
  setThreshold,
  streamAiChat,
  updateAlertLevel,
  updateMailRecipient,
} from '../api';

const markdownRenderer = new MarkdownIt({
  html: false,
  linkify: true,
  breaks: true,
});

const defaultLinkOpenRenderer =
  markdownRenderer.renderer.rules.link_open ||
  ((tokens, idx, options, env, self) => self.renderToken(tokens, idx, options));

markdownRenderer.renderer.rules.link_open = (tokens, idx, options, env, self) => {
  const token = tokens[idx];
  const targetIndex = token.attrIndex('target');
  if (targetIndex < 0) {
    token.attrPush(['target', '_blank']);
  } else {
    token.attrs[targetIndex][1] = '_blank';
  }
  const relIndex = token.attrIndex('rel');
  if (relIndex < 0) {
    token.attrPush(['rel', 'noopener noreferrer']);
  } else {
    token.attrs[relIndex][1] = 'noopener noreferrer';
  }
  return defaultLinkOpenRenderer(tokens, idx, options, env, self);
};

const activeTab = ref('ai-chat');
const tabOrder = ['ai-chat', 'price', 'threshold', 'alerts', 'alert-level-config', 'recipients', 'test-email'];
const MOBILE_TAB_SWIPE_MIN_DISTANCE = 56;
const MOBILE_TAB_MAX_VERTICAL_DRIFT = 40;
const MOBILE_TAB_HORIZONTAL_RATIO = 1.2;
const alertLevels = ['INFO_LEVEL', 'MINOR_LEVEL', 'MODERATE_LEVEL', 'MAJOR_LEVEL', 'CRITICAL_LEVEL'];
const defaultAlertLevels = ['MAJOR_LEVEL', 'CRITICAL_LEVEL'];
const NON_NEGATIVE_NUMBER_PATTERN = /^(?:\d+\.?\d*|\.\d+)$/;
const ALERT_LEVEL_NAME_PATTERN = /^P([1-9][0-9]{0,3})$/i;
const ALERT_LEVEL_THRESHOLD_PATTERN = /^(?:10(?:\.0{1,2})?|[0-9](?:\.\d{1,2})?)$/;
const AI_CHAT_TYPE_INTERVAL_MS = 24;

const klineRanges = [
  { label: '最近6小时', value: '6h', minutes: 360, bucketMinutes: 15, length: 1000, defaultChartType: 'candlestick' },
  { label: '最近2小时', value: '2h', minutes: 120, bucketMinutes: 5, length: 1000, defaultChartType: 'candlestick' },
  { label: '最近1小时', value: '1h', minutes: 60, bucketMinutes: 2, length: 700, defaultChartType: 'candlestick' },
  { label: '最近30分钟', value: '30m', minutes: 30, bucketMinutes: 1, length: 400, defaultChartType: 'area' },
  { label: '最近15分钟', value: '15m', minutes: 15, bucketMinutes: 1, length: 250, defaultChartType: 'area' },
];
const klineRangeMap = Object.fromEntries(klineRanges.map((item) => [item.value, item]));

const klineState = reactive({
  loading: false,
  range: '2h',
  chartType: 'candlestick',
  rawData: [],
  windowData: [],
  candles: [],
  alerts: [],
  latestPrice: '-',
  latestSymbol: '-',
  latestTime: '-',
});

const activeBucketMinutes = computed(() => (klineRangeMap[klineState.range] || klineRanges[1]).bucketMinutes);

const activeThresholdNumber = computed(() => {
  const num = Number(thresholdState.info?.threshold);
  return Number.isFinite(num) && num > 0 ? num : null;
});

const priceState = reactive({
  loading: false,
  result: null,
});

const aiChatMessagesRef = ref();
const aiChatState = reactive({
  sessionsLoading: false,
  messagesLoading: false,
  sending: false,
  activeSessionId: '',
  sessions: [],
  messages: [],
  total: 0,
  input: '',
});

const canSendAiChat = computed(
  () => !aiChatState.sending && String(aiChatState.input || '').trim().length > 0,
);

const thresholdState = reactive({
  loading: false,
  saving: false,
  clearing: false,
  info: null,
  value: '',
});

const alertState = reactive({
  loading: false,
  query: {
    pageNum: 1,
    pageSize: 20,
    alertLevels: [...defaultAlertLevels],
    direction: '',
  },
  records: [],
  total: 0,
});

const emailState = reactive({
  loading: false,
  message: '',
});

const EMAIL_PATTERN = /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,63}$/;
const recipientFormRef = ref();
const alertLevelFormRef = ref();
const recipientState = reactive({
  loading: false,
  submitting: false,
  dialogVisible: false,
  mode: 'create',
  records: [],
  total: 0,
  form: {
    id: null,
    email: '',
    enabled: true,
  },
});

const alertLevelState = reactive({
  loading: false,
  submitting: false,
  dialogVisible: false,
  mode: 'create',
  records: [],
  total: 0,
  form: {
    levelName: '',
    thresholdPercent: '',
    windowMinutes: 1,
    cooldownMinutes: 0,
  },
});

const filterAlertLevels = computed(() => {
  const customLevels = (alertLevelState.records || [])
    .filter((item) => !item.protectedLevel && item.levelName)
    .map((item) => String(item.levelName).trim().toUpperCase());
  return [...alertLevels, ...customLevels.filter((level) => !alertLevels.includes(level))];
});

const recipientRules = {
  email: [
    { required: true, message: '请输入邮箱地址', trigger: 'blur' },
    {
      validator: (_, value, callback) => {
        const normalized = String(value || '').trim().toLowerCase();
        if (!normalized) {
          callback(new Error('请输入邮箱地址'));
          return;
        }
        if (normalized.length > 320) {
          callback(new Error('邮箱长度不能超过 320'));
          return;
        }
        if (!EMAIL_PATTERN.test(normalized)) {
          callback(new Error('邮箱格式不正确'));
          return;
        }
        callback();
      },
      trigger: 'blur',
    },
  ],
};

const validatePositiveInteger = (_, value, callback) => {
  if (value === '' || value === null || value === undefined) {
    callback(new Error('请输入大于 0 的整数'));
    return;
  }
  if (!Number.isInteger(value) || value <= 0) {
    callback(new Error('统计窗口必须为大于 0 的整数'));
    return;
  }
  callback();
};

const validateNonNegativeInteger = (_, value, callback) => {
  if (value === '' || value === null || value === undefined) {
    callback(new Error('请输入非负整数'));
    return;
  }
  if (!Number.isInteger(value) || value < 0) {
    callback(new Error('请输入非负整数'));
    return;
  }
  callback();
};

const alertLevelRules = {
  levelName: [
    { required: true, message: '请输入等级编码', trigger: 'blur' },
    {
      validator: (_, value, callback) => {
        const normalized = String(value || '').trim().toUpperCase();
        if (!normalized) {
          callback(new Error('请输入等级编码'));
          return;
        }
        const match = normalized.match(ALERT_LEVEL_NAME_PATTERN);
        if (!match) {
          callback(new Error('等级编码格式错误，应为 P1~P9999，例如 P6'));
          return;
        }
        const rank = Number.parseInt(match[1], 10);
        if (alertLevelState.mode === 'create' && rank <= 5) {
          callback(new Error('P1~P5 为内置等级，新增等级仅支持 P6~P9999'));
          return;
        }
        callback();
      },
      trigger: 'blur',
    },
  ],
  thresholdPercent: [
    { required: true, message: '请输入阈值百分比', trigger: 'blur' },
    {
      validator: (_, value, callback) => {
        const normalized = String(value || '').trim();
        if (!normalized) {
          callback(new Error('请输入阈值百分比'));
          return;
        }
        if (!ALERT_LEVEL_THRESHOLD_PATTERN.test(normalized) || Number(normalized) <= 0 || Number(normalized) > 10) {
          callback(new Error('请输入 0.01~10.00 且最多两位小数的正数'));
          return;
        }
        callback();
      },
      trigger: 'blur',
    },
  ],
  windowMinutes: [{ validator: validatePositiveInteger, trigger: 'change' }],
  cooldownMinutes: [{ validator: validateNonNegativeInteger, trigger: 'change' }],
};

const isPhoneViewport = ref(false);
const tabTouchState = reactive({
  tracking: false,
  blocked: false,
  startX: 0,
  startY: 0,
  deltaX: 0,
  deltaY: 0,
});

const resetTabTouchState = () => {
  tabTouchState.tracking = false;
  tabTouchState.blocked = false;
  tabTouchState.startX = 0;
  tabTouchState.startY = 0;
  tabTouchState.deltaX = 0;
  tabTouchState.deltaY = 0;
};

const moveTabByOffset = (offset) => {
  if (!offset) {
    return;
  }
  const currentIndex = tabOrder.indexOf(activeTab.value);
  if (currentIndex < 0) {
    return;
  }
  const nextIndex = Math.min(Math.max(currentIndex + offset, 0), tabOrder.length - 1);
  if (nextIndex === currentIndex) {
    return;
  }
  activeTab.value = tabOrder[nextIndex];
};

const shouldBlockTabSwipe = (target) => {
  if (!(target instanceof Element)) {
    return false;
  }
  return Boolean(
    target.closest(
      'input, textarea, select, button, a, .ai-chat-card, .el-input, .el-input-number, .el-select, .el-switch, .el-slider, .el-radio-group, .el-checkbox-group, .el-pagination, .el-table, .el-dialog',
    ),
  );
};

const handleTabTouchStart = (event) => {
  resetTabTouchState();
  if (!isPhoneViewport.value || event.touches.length !== 1) {
    return;
  }
  if (shouldBlockTabSwipe(event.target)) {
    tabTouchState.blocked = true;
    return;
  }
  const touch = event.touches[0];
  tabTouchState.startX = touch.clientX;
  tabTouchState.startY = touch.clientY;
  tabTouchState.tracking = true;
};

const handleTabTouchMove = (event) => {
  if (!tabTouchState.tracking || tabTouchState.blocked || event.touches.length !== 1) {
    return;
  }
  const touch = event.touches[0];
  tabTouchState.deltaX = touch.clientX - tabTouchState.startX;
  tabTouchState.deltaY = touch.clientY - tabTouchState.startY;
};

const handleTabTouchEnd = () => {
  if (!tabTouchState.tracking || tabTouchState.blocked) {
    resetTabTouchState();
    return;
  }

  const absX = Math.abs(tabTouchState.deltaX);
  const absY = Math.abs(tabTouchState.deltaY);
  const horizontalRatio = absX / Math.max(absY, 1);
  const isTabSwipe =
    absX >= MOBILE_TAB_SWIPE_MIN_DISTANCE &&
    absY <= MOBILE_TAB_MAX_VERTICAL_DRIFT &&
    horizontalRatio >= MOBILE_TAB_HORIZONTAL_RATIO;

  if (isTabSwipe) {
    moveTabByOffset(tabTouchState.deltaX < 0 ? 1 : -1);
  }
  resetTabTouchState();
};

const getRangeConfig = () => klineRangeMap[klineState.range] || klineRanges[1];

const normalizeHistory = (rows) =>
  (rows || [])
    .map((item) => {
      const timestamp = Date.parse(item.fetchedAt);
      const price = Number(item.price);
      if (!Number.isFinite(timestamp) || !Number.isFinite(price)) {
        return null;
      }
      return {
        timestamp,
        price,
        symbol: item.symbol || '-',
      };
    })
    .filter(Boolean)
    .sort((a, b) => a.timestamp - b.timestamp);

const buildCandles = (points, startMs, bucketMinutes) => {
  if (!points.length) {
    return [];
  }
  const bucketMs = bucketMinutes * 60 * 1000;
  const groups = new Map();

  points.forEach((point) => {
    const offset = Math.floor((point.timestamp - startMs) / bucketMs);
    if (offset < 0) {
      return;
    }
    if (!groups.has(offset)) {
      groups.set(offset, []);
    }
    groups.get(offset).push(point);
  });

  const offsets = [...groups.keys()].sort((a, b) => a - b);
  if (!offsets.length) {
    return [];
  }

  const firstOffset = offsets[0];
  const lastOffset = offsets[offsets.length - 1];
  const candles = [];
  let previousClose = null;

  for (let offset = firstOffset; offset <= lastOffset; offset += 1) {
    const group = groups.get(offset);
    if (group && group.length) {
      const sorted = group.sort((a, b) => a.timestamp - b.timestamp);
      const prices = sorted.map((item) => item.price);
      const candle = {
        time: startMs + offset * bucketMs,
        open: prices[0],
        close: prices[prices.length - 1],
        high: Math.max(...prices),
        low: Math.min(...prices),
      };
      candles.push(candle);
      previousClose = candle.close;
      continue;
    }

    if (previousClose == null) {
      continue;
    }

    candles.push({
      time: startMs + offset * bucketMs,
      open: previousClose,
      close: previousClose,
      high: previousClose,
      low: previousClose,
    });
  }

  return candles;
};

const applyKlineWindow = () => {
  if (!klineState.rawData.length) {
    klineState.windowData = [];
    klineState.candles = [];
    klineState.latestPrice = '-';
    klineState.latestSymbol = '-';
    klineState.latestTime = '-';
    return;
  }

  const config = getRangeConfig();
  const latestTimestamp = klineState.rawData[klineState.rawData.length - 1].timestamp;
  const windowStart = latestTimestamp - config.minutes * 60 * 1000;
  const windowData = klineState.rawData.filter((point) => point.timestamp >= windowStart);

  klineState.windowData = windowData;
  klineState.candles = buildCandles(windowData, windowStart, config.bucketMinutes);

  const latest = windowData[windowData.length - 1];
  if (latest) {
    klineState.latestPrice = formatPrice(latest.price);
    klineState.latestSymbol = latest.symbol;
    klineState.latestTime = formatDateTimeValue(latest.timestamp);
  } else {
    klineState.latestPrice = '-';
    klineState.latestSymbol = '-';
    klineState.latestTime = '-';
  }
};

const handleFetchPrice = async ({ silent = false } = {}) => {
  priceState.loading = true;
  try {
    const { data } = await fetchPrice();
    priceState.result = data;
    if (!silent) {
      ElMessage.success('价格已更新');
    }
  } catch (error) {
    showErrorMessage('抓取失败', error);
  } finally {
    priceState.loading = false;
  }
};

const handleFetchChartAlerts = async () => {
  try {
    const { data } = await fetchAlertList({
      pageNum: 1,
      pageSize: 50,
      alertLevels: [],
      directions: [],
    });
    klineState.alerts = Array.isArray(data?.records) ? data.records : [];
  } catch {
    // 告警打点为辅助展示，静默降级不影响主行情图渲染
  }
};

const handleFetchKline = async ({ silent = false } = {}) => {
  klineState.loading = true;
  try {
    const config = getRangeConfig();
    const [{ data }] = await Promise.all([
      fetchHistory(config.length),
      handleFetchChartAlerts(),
    ]);
    klineState.rawData = normalizeHistory(data);
    applyKlineWindow();
    if (!priceState.result && Array.isArray(data) && data.length > 0) {
      const latestSnapshot = data[0];
      priceState.result = {
        status: 'cached',
        fetchedAt: latestSnapshot.fetchedAt,
        price: latestSnapshot.price,
        symbol: latestSnapshot.symbol,
      };
    }
    if (!silent) {
      ElMessage.success('行情图表数据已更新');
    }
  } catch (error) {
    showErrorMessage('加载失败', error);
  } finally {
    klineState.loading = false;
  }
};

const handleRangeChange = () => {
  const config = getRangeConfig();
  klineState.chartType = config.defaultChartType || 'candlestick';
  applyKlineWindow();
  void handleFetchKline({ silent: true });
};

let aiChatAbortController = null;
const aiChatTypewriterStates = new Map();

const createLocalAiChatMessage = (role, content, extra = {}) => ({
  id: extra.id || `${role}-${Date.now()}-${Math.random().toString(36).slice(2)}`,
  role,
  content,
  createdAt: extra.createdAt || new Date().toISOString(),
  streaming: Boolean(extra.streaming),
  model: extra.model,
  finishReason: extra.finishReason,
  usage: extra.usage,
  finalContent: extra.finalContent || '',
});

const resolveAiChatTypewriterState = (message) => {
  const id = message?.id;
  if (!id) {
    return null;
  }
  let state = aiChatTypewriterStates.get(id);
  if (!state) {
    state = {
      buffer: [],
      timer: null,
      resolvers: [],
    };
    aiChatTypewriterStates.set(id, state);
  }
  return state;
};

const resolveAiChatTypewriterWaiters = (message, state) => {
  const resolvers = state.resolvers.splice(0);
  resolvers.forEach((resolve) => resolve());
  aiChatTypewriterStates.delete(message.id);
};

const scheduleAiChatTypewriter = (message, state) => {
  if (!message?.id || state.timer || !state.buffer.length) {
    return;
  }
  state.timer = window.setTimeout(() => {
    state.timer = null;
    const nextText = state.buffer.shift();
    if (nextText) {
      message.content += nextText;
      void scrollAiChatToBottom();
    }
    if (state.buffer.length) {
      scheduleAiChatTypewriter(message, state);
      return;
    }
    resolveAiChatTypewriterWaiters(message, state);
  }, AI_CHAT_TYPE_INTERVAL_MS);
};

const queueAiChatTypewriterText = (message, text) => {
  const chars = Array.from(String(text || ''));
  if (!chars.length) {
    return;
  }
  const state = resolveAiChatTypewriterState(message);
  if (!state) {
    return;
  }
  state.buffer.push(...chars);
  scheduleAiChatTypewriter(message, state);
};

const waitForAiChatTypewriter = (message) => {
  const state = message?.id ? aiChatTypewriterStates.get(message.id) : null;
  if (!state || (!state.timer && !state.buffer.length)) {
    return Promise.resolve();
  }
  return new Promise((resolve) => {
    state.resolvers.push(resolve);
  });
};

const clearAiChatTypewriter = (message, { flush = false } = {}) => {
  const state = message?.id ? aiChatTypewriterStates.get(message.id) : null;
  if (!state) {
    return;
  }
  if (state.timer) {
    window.clearTimeout(state.timer);
    state.timer = null;
  }
  if (flush && state.buffer.length) {
    message.content += state.buffer.join('');
  }
  state.buffer = [];
  resolveAiChatTypewriterWaiters(message, state);
};

const clearAllAiChatTypewriters = () => {
  aiChatTypewriterStates.forEach((state) => {
    if (state.timer) {
      window.clearTimeout(state.timer);
    }
    state.resolvers.splice(0).forEach((resolve) => resolve());
  });
  aiChatTypewriterStates.clear();
};

const normalizeAiChatSessions = (records) =>
  (records || [])
    .map((item) => ({
      sessionId: String(item.sessionId || '').trim(),
      title: String(item.title || '').trim(),
      createdAt: item.createdAt,
      updatedAt: item.updatedAt,
    }))
    .filter((item) => item.sessionId);

const normalizeAiChatMessages = (records) =>
  (records || [])
    .map((item) => createLocalAiChatMessage(
      String(item.role || '').trim().toLowerCase() || 'assistant',
      String(item.content || ''),
      {
        id: item.id || `${item.role || 'message'}-${item.createdAt || Date.now()}`,
        createdAt: item.createdAt,
        model: item.model,
        finishReason: item.finishReason,
        usage: {
          promptTokens: item.promptTokens,
          completionTokens: item.completionTokens,
          totalTokens: item.totalTokens,
        },
      },
    ));

const scrollAiChatToBottom = async () => {
  await nextTick();
  const target = aiChatMessagesRef.value;
  if (!target) {
    return;
  }
  target.scrollTop = target.scrollHeight;
};

const upsertAiChatSession = (session) => {
  const sessionId = String(session?.sessionId || '').trim();
  if (!sessionId) {
    return;
  }
  const nextSession = {
    sessionId,
    title: String(session?.title || '').trim() || '新对话',
    createdAt: session?.createdAt || new Date().toISOString(),
    updatedAt: session?.updatedAt || new Date().toISOString(),
  };
  const currentIndex = aiChatState.sessions.findIndex((item) => item.sessionId === sessionId);
  if (currentIndex >= 0) {
    aiChatState.sessions.splice(currentIndex, 1);
  }
  aiChatState.sessions.unshift(nextSession);
};

const handleFetchAiChatSessions = async ({ silent = false, selectFirst = false } = {}) => {
  aiChatState.sessionsLoading = true;
  try {
    const { data } = await fetchAiChatSessions({ pageNum: 1, pageSize: 50 });
    aiChatState.sessions = normalizeAiChatSessions(data.records);
    aiChatState.total = Number(data.total || aiChatState.sessions.length || 0);

    const activeStillExists = aiChatState.sessions.some((item) => item.sessionId === aiChatState.activeSessionId);
    if (!activeStillExists && aiChatState.activeSessionId) {
      aiChatState.activeSessionId = '';
      aiChatState.messages = [];
    }
    if (selectFirst && !aiChatState.activeSessionId && aiChatState.sessions.length) {
      await handleSelectAiChatSession(aiChatState.sessions[0].sessionId);
    }
  } catch (error) {
    if (!silent) {
      showErrorMessage('读取对话失败', error);
    }
  } finally {
    aiChatState.sessionsLoading = false;
  }
};

const handleFetchAiChatMessages = async (sessionId, { silent = false } = {}) => {
  const normalizedSessionId = String(sessionId || '').trim();
  if (!normalizedSessionId) {
    aiChatState.messages = [];
    return;
  }

  aiChatState.messagesLoading = true;
  try {
    const { data } = await fetchAiChatMessages(normalizedSessionId, { pageNum: 1, pageSize: 100 });
    aiChatState.messages = normalizeAiChatMessages(data.records);
    await scrollAiChatToBottom();
  } catch (error) {
    if (!silent) {
      showErrorMessage('读取消息失败', error);
    }
  } finally {
    aiChatState.messagesLoading = false;
  }
};

const handleCreateAiChatSession = () => {
  if (aiChatState.sending) {
    return;
  }
  aiChatState.activeSessionId = '';
  aiChatState.messages = [];
  aiChatState.input = '';
};

const handleSelectAiChatSession = async (sessionId) => {
  const normalizedSessionId = String(sessionId || '').trim();
  if (!normalizedSessionId || normalizedSessionId === aiChatState.activeSessionId || aiChatState.sending) {
    return;
  }
  aiChatState.activeSessionId = normalizedSessionId;
  await handleFetchAiChatMessages(normalizedSessionId);
};

const handleRenameAiChatSession = async (session) => {
  if (aiChatState.sending || !session?.sessionId) {
    return;
  }
  let inputTitle;
  try {
    const { value } = await ElMessageBox.prompt('请输入新的对话标题（最多 120 字）', '重命名对话', {
      confirmButtonText: '保存',
      cancelButtonText: '取消',
      inputValue: session.title || '',
      inputValidator: (val) => {
        const trimmed = String(val || '').trim();
        if (!trimmed) {
          return '标题不能为空';
        }
        if (trimmed.length > 120) {
          return '标题长度不能超过 120';
        }
        return true;
      },
    });
    inputTitle = String(value || '').trim();
  } catch {
    return;
  }

  try {
    await renameAiChatSession(session.sessionId, inputTitle);
    ElMessage.success('对话标题已更新');
    await handleFetchAiChatSessions({ silent: true });
  } catch (error) {
    showErrorMessage('重命名失败', error);
  }
};

const handleDeleteAiChatSession = async (session) => {
  if (aiChatState.sending || !session?.sessionId) {
    return;
  }
  try {
    await ElMessageBox.confirm(
      `确认删除对话「${session.title || '未命名对话'}」吗？删除后消息将一并清空。`,
      '删除对话',
      {
        type: 'warning',
        confirmButtonText: '删除',
        cancelButtonText: '取消',
      },
    );
  } catch {
    return;
  }

  try {
    await deleteAiChatSession(session.sessionId);
    if (aiChatState.activeSessionId === session.sessionId) {
      aiChatState.activeSessionId = '';
      aiChatState.messages = [];
    }
    ElMessage.success('对话已删除');
    await handleFetchAiChatSessions({ silent: true, selectFirst: true });
  } catch (error) {
    showErrorMessage('删除失败', error);
  }
};

const removeLocalAiChatSession = (sessionId) => {
  if (!sessionId) {
    return;
  }
  const index = aiChatState.sessions.findIndex((item) => item.sessionId === sessionId);
  if (index >= 0) {
    aiChatState.sessions.splice(index, 1);
  }
  if (aiChatState.activeSessionId === sessionId) {
    aiChatState.activeSessionId = '';
  }
};

const formatAiChatRole = (role) => {
  const normalized = String(role || '').trim().toLowerCase();
  if (normalized === 'user') {
    return '我';
  }
  return 'AI';
};

const renderAiChatMarkdown = (content) => markdownRenderer.render(String(content || ''));

const handleAiChatStreamEvent = (event, assistantMessage, userText, onSessionCreated) => {
  const data = event?.data && typeof event.data === 'object' ? event.data : {};
  if (event?.event === 'session') {
    const sessionId = String(data.sessionId || '').trim();
    if (sessionId) {
      onSessionCreated?.(sessionId);
      aiChatState.activeSessionId = sessionId;
      upsertAiChatSession({
        sessionId,
        title: userText.length > 40 ? userText.slice(0, 40) : userText,
      });
    }
    return;
  }
  if (event?.event === 'delta') {
    queueAiChatTypewriterText(assistantMessage, data.content);
    return;
  }
  if (event?.event === 'done') {
    assistantMessage.finalContent = String(data.message || '');
    assistantMessage.finishReason = data.finishReason;
    assistantMessage.usage = data.usage;
  }
};

const handleSendAiChat = async () => {
  const userText = String(aiChatState.input || '').trim();
  if (!userText) {
    ElMessage.warning('请输入问题');
    return;
  }
  if (aiChatState.sending) {
    return;
  }

  const requestSessionId = aiChatState.activeSessionId;
  const wasNewSession = !requestSessionId;
  let createdSessionId = '';
  const userMessage = createLocalAiChatMessage('user', userText);
  const assistantMessage = createLocalAiChatMessage('assistant', '', { streaming: true });
  aiChatState.input = '';
  aiChatState.messages.push(userMessage, assistantMessage);
  await scrollAiChatToBottom();

  aiChatState.sending = true;
  aiChatAbortController = new AbortController();
  try {
    await streamAiChat({
      sessionId: requestSessionId,
      message: userText,
      signal: aiChatAbortController.signal,
      onEvent: (event) => handleAiChatStreamEvent(
        event,
        assistantMessage,
        userText,
        (sessionId) => {
          createdSessionId = sessionId;
        },
      ),
    });
    await waitForAiChatTypewriter(assistantMessage);
    if (assistantMessage.finalContent && assistantMessage.content !== assistantMessage.finalContent) {
      assistantMessage.content = assistantMessage.finalContent;
    }
    if (!assistantMessage.content) {
      assistantMessage.content = '（无响应内容）';
    }
    await handleFetchAiChatSessions({ silent: true });
  } catch (error) {
    // 首轮新对话失败或中断时，后端不会落库空会话，前端同步回滚临时会话避免后续 404
    if (wasNewSession && createdSessionId) {
      removeLocalAiChatSession(createdSessionId);
    }
    if (error?.name === 'AbortError') {
      clearAiChatTypewriter(assistantMessage);
      assistantMessage.content = assistantMessage.content || '（已停止）';
      ElMessage.info('已停止生成');
    } else {
      clearAiChatTypewriter(assistantMessage, { flush: true });
      assistantMessage.content = assistantMessage.content || `请求失败：${resolveError(error)}`;
      showErrorMessage('对话失败', error);
    }
  } finally {
    clearAiChatTypewriter(assistantMessage, { flush: true });
    assistantMessage.streaming = false;
    aiChatAbortController = null;
    aiChatState.sending = false;
    await scrollAiChatToBottom();
  }
};

const handleStopAiChat = () => {
  aiChatAbortController?.abort();
};

const handleAiChatKeydown = (event) => {
  if (event.key !== 'Enter' || event.shiftKey || event.ctrlKey || event.metaKey || event.altKey) {
    return;
  }
  event.preventDefault();
  void handleSendAiChat();
};

const handleGetThreshold = async ({ silent = false } = {}) => {
  thresholdState.loading = true;
  try {
    const { data } = await getThreshold();
    thresholdState.info = data;
    thresholdState.value = data?.threshold == null ? '' : formatThreshold(data.threshold);
  } catch (error) {
    if (!silent) {
      showErrorMessage('读取失败', error);
    }
  } finally {
    thresholdState.loading = false;
  }
};

const normalizeThresholdForSubmit = (value) => {
  const normalized = String(value ?? '').trim();
  if (!normalized || !NON_NEGATIVE_NUMBER_PATTERN.test(normalized)) {
    return '';
  }

  const [integerPartRaw = '0', decimalPartRaw = ''] = normalized.split('.');
  const integerPart = integerPartRaw === '' ? '0' : String(Number.parseInt(integerPartRaw, 10));
  const decimalPart = `${decimalPartRaw}00`.slice(0, 2);
  return `${integerPart}.${decimalPart}`;
};

const handleSetThreshold = async () => {
  const thresholdValue = String(thresholdState.value ?? '').trim();
  if (!thresholdValue) {
    ElMessage.warning('请先输入阈值');
    return;
  }
  const normalizedThreshold = normalizeThresholdForSubmit(thresholdValue);
  if (!normalizedThreshold || Number(normalizedThreshold) <= 0) {
    ElMessage.warning('请输入大于 0 的数字，例如 3500、3500.5 或 3500.12');
    return;
  }

  thresholdState.saving = true;
  try {
    const { data } = await setThreshold(normalizedThreshold);
    thresholdState.info = data;
    thresholdState.value = normalizedThreshold;
    ElMessage.success('阈值已更新');
  } catch (error) {
    showErrorMessage('保存失败', error);
  } finally {
    thresholdState.saving = false;
  }
};

const handleClearThreshold = async () => {
  thresholdState.clearing = true;
  try {
    const { data } = await clearThreshold();
    thresholdState.info = { status: data.status, threshold: null };
    thresholdState.value = '';
    ElMessage.success('阈值已清空');
  } catch (error) {
    showErrorMessage('清空失败', error);
  } finally {
    thresholdState.clearing = false;
  }
};

const handleFetchAlerts = async ({ silent = false } = {}) => {
  alertState.loading = true;
  try {
    const selectedLevels = alertState.query.alertLevels || [];
    if (!selectedLevels.length) {
      alertState.records = [];
      alertState.total = 0;
      return;
    }
    const { data } = await fetchAlertList({
      pageNum: alertState.query.pageNum,
      pageSize: alertState.query.pageSize,
      alertLevels: selectedLevels,
      directions: alertState.query.direction ? [alertState.query.direction] : [],
    });
    alertState.records = data.records || [];
    alertState.total = Number(data.total || 0);
  } catch (error) {
    if (!silent) {
      showErrorMessage('查询失败', error);
    }
  } finally {
    alertState.loading = false;
  }
};

const isAlertLevelSelected = (level) => alertState.query.alertLevels.includes(level);

const toggleAlertLevel = (level) => {
  const selected = alertState.query.alertLevels;
  const nextSelected = selected.includes(level)
    ? selected.filter((item) => item !== level)
    : [...selected, level];

  alertState.query.alertLevels = filterAlertLevels.value.filter((item) => nextSelected.includes(item));
  alertState.query.pageNum = 1;
  handleFetchAlerts();
};

const handleAlertDirectionChange = () => {
  alertState.query.pageNum = 1;
  handleFetchAlerts();
};

const handleAlertPageChange = (page) => {
  alertState.query.pageNum = page;
  handleFetchAlerts();
};

const handleAlertSizeChange = (size) => {
  alertState.query.pageSize = size;
  alertState.query.pageNum = 1;
  handleFetchAlerts();
};

const normalizeAlertLevelName = (value) => String(value || '').trim().toUpperCase();

const formatAlertThreshold = (value) => {
  const threshold = Number(value);
  if (!Number.isFinite(threshold)) {
    return '-';
  }
  return threshold.toFixed(2);
};

const normalizeAlertThresholdForSubmit = (value) => Number(String(value || '').trim()).toFixed(2);

const resetAlertLevelForm = () => {
  alertLevelState.form.levelName = '';
  alertLevelState.form.thresholdPercent = '';
  alertLevelState.form.windowMinutes = 1;
  alertLevelState.form.cooldownMinutes = 0;
  alertLevelFormRef.value?.clearValidate();
};

const handleFetchAlertLevels = async ({ silent = false } = {}) => {
  alertLevelState.loading = true;
  try {
    const { data } = await fetchAlertLevels();
    alertLevelState.records = data.records || [];
    alertLevelState.total = Number(data.total || alertLevelState.records.length || 0);
  } catch (error) {
    if (!silent) {
      showErrorMessage('查询失败', error);
    }
  } finally {
    alertLevelState.loading = false;
  }
};

const handleOpenAlertLevelCreateDialog = () => {
  alertLevelState.mode = 'create';
  alertLevelState.dialogVisible = true;
  resetAlertLevelForm();
};

const handleOpenAlertLevelEditDialog = async (levelName) => {
  alertLevelState.submitting = true;
  try {
    const { data } = await getAlertLevel(levelName);
    const record = data.record || {};
    alertLevelState.mode = 'edit';
    alertLevelState.form.levelName = normalizeAlertLevelName(record.levelName || levelName);
    alertLevelState.form.thresholdPercent = formatAlertThreshold(record.thresholdPercent);
    alertLevelState.form.windowMinutes = Number(record.windowMinutes || 0);
    alertLevelState.form.cooldownMinutes = Number(record.cooldownMinutes || 0);
    alertLevelState.dialogVisible = true;
    alertLevelFormRef.value?.clearValidate();
  } catch (error) {
    showErrorMessage('读取失败', error);
  } finally {
    alertLevelState.submitting = false;
  }
};

const handleSubmitAlertLevel = async () => {
  const formEl = alertLevelFormRef.value;
  if (!formEl) {
    return;
  }
  try {
    await formEl.validate();
  } catch {
    return;
  }

  alertLevelState.submitting = true;
  const levelName = normalizeAlertLevelName(alertLevelState.form.levelName);
  const payload = {
    thresholdPercent: normalizeAlertThresholdForSubmit(alertLevelState.form.thresholdPercent),
    window: Number(alertLevelState.form.windowMinutes),
    cooldown: Number(alertLevelState.form.cooldownMinutes),
  };

  try {
    if (alertLevelState.mode === 'create') {
      await createAlertLevel({
        levelName,
        ...payload,
      });
      ElMessage.success('报警等级已创建');
    } else {
      await updateAlertLevel(levelName, payload);
      ElMessage.success('报警等级已更新');
    }
    alertLevelState.dialogVisible = false;
    resetAlertLevelForm();
    await handleFetchAlertLevels({ silent: true });
  } catch (error) {
    showErrorMessage('保存失败', error);
  } finally {
    alertLevelState.submitting = false;
  }
};

const handleDeleteAlertLevel = async (row) => {
  if (row.protectedLevel) {
    ElMessage.warning('系统内置等级不允许删除');
    return;
  }
  try {
    await ElMessageBox.confirm(
      `确认删除报警等级 ${row.levelName} 吗？`,
      '删除确认',
      {
        type: 'warning',
        confirmButtonText: '删除',
        cancelButtonText: '取消',
      },
    );
  } catch {
    return;
  }

  alertLevelState.loading = true;
  try {
    await deleteAlertLevel(row.levelName);
    ElMessage.success('报警等级已删除');
    await handleFetchAlertLevels({ silent: true });
  } catch (error) {
    showErrorMessage('删除失败', error);
  } finally {
    alertLevelState.loading = false;
  }
};

const handleSendEmail = async () => {
  emailState.loading = true;
  try {
    const { data } = await sendTestEmail();
    if (typeof data === 'string') {
      emailState.message = data;
    } else {
      const baseText = data?.message || '测试邮件已触发';
      const detailParts = [];
      if (data?.level) {
        detailParts.push(`等级 ${data.level}`);
      }
      if (data?.baselinePrice != null && data?.latestPrice != null) {
        detailParts.push(`价格 ${formatPrice(data.baselinePrice)} -> ${formatPrice(data.latestPrice)}`);
      }
      emailState.message = detailParts.length ? `${baseText}（${detailParts.join('，')}）` : baseText;
    }
    ElMessage.success('测试邮件已触发');
  } catch (error) {
    showErrorMessage('发送失败', error);
  } finally {
    emailState.loading = false;
  }
};

const resetRecipientForm = () => {
  recipientState.form.id = null;
  recipientState.form.email = '';
  recipientState.form.enabled = true;
  recipientFormRef.value?.clearValidate();
};

const handleFetchRecipients = async ({ silent = false } = {}) => {
  recipientState.loading = true;
  try {
    const { data } = await fetchMailRecipients();
    recipientState.records = data.records || [];
    recipientState.total = Number(data.total || recipientState.records.length || 0);
  } catch (error) {
    if (!silent) {
      showErrorMessage('查询失败', error);
    }
  } finally {
    recipientState.loading = false;
  }
};

const handleOpenRecipientCreateDialog = () => {
  recipientState.mode = 'create';
  recipientState.dialogVisible = true;
  resetRecipientForm();
};

const handleOpenRecipientEditDialog = async (id) => {
  recipientState.submitting = true;
  try {
    const { data } = await getMailRecipient(id);
    const record = data.record || {};
    recipientState.mode = 'edit';
    recipientState.form.id = record.id || id;
    recipientState.form.email = record.email || '';
    recipientState.form.enabled = Boolean(record.enabled);
    recipientState.dialogVisible = true;
    recipientFormRef.value?.clearValidate();
  } catch (error) {
    showErrorMessage('读取失败', error);
  } finally {
    recipientState.submitting = false;
  }
};

const normalizeRecipientEmail = (value) => String(value || '').trim().toLowerCase();

const handleSubmitRecipient = async () => {
  const formEl = recipientFormRef.value;
  if (!formEl) {
    return;
  }
  try {
    await formEl.validate();
  } catch {
    return;
  }

  recipientState.submitting = true;
  const payload = {
    email: normalizeRecipientEmail(recipientState.form.email),
    enabled: Boolean(recipientState.form.enabled),
  };

  try {
    if (recipientState.mode === 'create') {
      await createMailRecipient(payload);
      ElMessage.success('收件人已创建');
    } else {
      await updateMailRecipient(recipientState.form.id, payload);
      ElMessage.success('收件人已更新');
    }
    recipientState.dialogVisible = false;
    resetRecipientForm();
    await handleFetchRecipients({ silent: true });
  } catch (error) {
    showErrorMessage('保存失败', error);
  } finally {
    recipientState.submitting = false;
  }
};

const handleDeleteRecipient = async (row) => {
  try {
    await ElMessageBox.confirm(
      `确认删除收件人 ${row.email} 吗？`,
      '删除确认',
      {
        type: 'warning',
        confirmButtonText: '删除',
        cancelButtonText: '取消',
      },
    );
  } catch {
    return;
  }

  recipientState.loading = true;
  try {
    await deleteMailRecipient(row.id);
    ElMessage.success('收件人已删除');
    await handleFetchRecipients({ silent: true });
  } catch (error) {
    showErrorMessage('删除失败', error);
  } finally {
    recipientState.loading = false;
  }
};

const resolveError = (error) => {
  if (!error) {
    return '未知错误';
  }
  if (error.response?.data?.message) {
    return error.response.data.message;
  }
  if (error.response?.data) {
    return JSON.stringify(error.response.data);
  }
  return error.message || String(error);
};

const showErrorMessage = (title, error) => {
  if (isAuthErrorNotified(error)) {
    return;
  }
  ElMessage.error(`${title}：${resolveError(error)}`);
};

const formatPrice = (value) => {
  const price = Number(value);
  if (!Number.isFinite(price)) {
    return '-';
  }
  return price.toFixed(2);
};

const formatThreshold = (value) => formatPrice(value);

const updateViewportFlag = () => {
  if (typeof window === 'undefined') {
    return;
  }
  isPhoneViewport.value = window.innerWidth <= 430;
};

onMounted(() => {
  updateViewportFlag();
  window.addEventListener('resize', updateViewportFlag);
  Promise.allSettled([
    handleFetchAiChatSessions({ silent: true, selectFirst: true }),
    handleFetchKline({ silent: true }),
    handleGetThreshold({ silent: true }),
    handleFetchAlerts({ silent: true }),
    handleFetchAlertLevels({ silent: true }),
    handleFetchRecipients({ silent: true }),
  ]);
});

onBeforeUnmount(() => {
  if (typeof window === 'undefined') {
    return;
  }
  window.removeEventListener('resize', updateViewportFlag);
  aiChatAbortController?.abort();
  clearAllAiChatTypewriters();
});
</script>

