<template>
  <div class="lw-chart-shell" :class="{ 'is-phone': isPhoneViewport }">
    <div v-if="hasData" class="lw-chart-hud">
      <template v-if="hudState.mode === 'candlestick'">
        <span class="lw-hud-time">{{ hudState.time }}</span>
        <span class="lw-hud-item">开 <b>{{ hudState.open }}</b></span>
        <span class="lw-hud-item">高 <b>{{ hudState.high }}</b></span>
        <span class="lw-hud-item">低 <b>{{ hudState.low }}</b></span>
        <span class="lw-hud-item">收 <b>{{ hudState.close }}</b></span>
        <span class="lw-hud-change" :class="hudState.changeClass">{{ hudState.changeText }}</span>
      </template>
      <template v-else>
        <span class="lw-hud-time">{{ hudState.time }}</span>
        <span class="lw-hud-item">价格 <b>{{ hudState.price }}</b></span>
        <span class="lw-hud-change" :class="hudState.changeClass">{{ hudState.changeText }}</span>
      </template>
      <span v-if="hudState.alertBadge" class="lw-hud-alert" :class="hudState.alertBadgeClass">
        {{ hudState.alertBadge }}
      </span>
    </div>
    <div v-if="hasData" ref="chartContainerRef" class="lw-chart-canvas" />
    <el-empty v-else description="当前时间窗口暂无可用历史数据" />
  </div>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue';
import {
  AreaSeries,
  CandlestickSeries,
  ColorType,
  CrosshairMode,
  LineStyle,
  createChart,
  createSeriesMarkers,
} from 'lightweight-charts';
import { formatDateTimeValue } from '../utils/dateTime';

const props = defineProps({
  chartType: {
    type: String,
    default: 'candlestick',
  },
  points: {
    type: Array,
    default: () => [],
  },
  candles: {
    type: Array,
    default: () => [],
  },
  bucketMinutes: {
    type: Number,
    default: 5,
  },
  threshold: {
    type: Number,
    default: null,
  },
  alerts: {
    type: Array,
    default: () => [],
  },
  isPhoneViewport: {
    type: Boolean,
    default: false,
  },
});

const chartContainerRef = ref(null);

const hudState = reactive({
  mode: 'candlestick',
  time: '-',
  open: '-',
  high: '-',
  low: '-',
  close: '-',
  price: '-',
  changeText: '-',
  changeClass: '',
  alertBadge: '',
  alertBadgeClass: '',
});

const isCandlestickMode = computed(() => props.chartType === 'candlestick');

const normalizedAreaData = computed(() => {
  const bySecond = new Map();
  (props.points || []).forEach((item) => {
    const ms = Number(item?.timestamp);
    const price = Number(item?.price);
    if (!Number.isFinite(ms) || !Number.isFinite(price)) {
      return;
    }
    const sec = Math.floor(ms / 1000);
    bySecond.set(sec, price);
  });
  return [...bySecond.entries()]
    .sort((a, b) => a[0] - b[0])
    .map(([time, value]) => ({ time, value }));
});

const normalizedCandleData = computed(() => {
  const bySecond = new Map();
  (props.candles || []).forEach((item) => {
    const ms = Number(item?.time);
    const open = Number(item?.open);
    const high = Number(item?.high);
    const low = Number(item?.low);
    const close = Number(item?.close);
    if (![ms, open, high, low, close].every(Number.isFinite)) {
      return;
    }
    const sec = Math.floor(ms / 1000);
    bySecond.set(sec, { time: sec, open, high, low, close });
  });
  return [...bySecond.values()].sort((a, b) => a.time - b.time);
});

const activeSeriesData = computed(() =>
  isCandlestickMode.value ? normalizedCandleData.value : normalizedAreaData.value,
);

const hasData = computed(() => activeSeriesData.value.length > 0);

const formatPrice = (value) => {
  const num = Number(value);
  return Number.isFinite(num) ? num.toFixed(2) : '-';
};

const formatTickTime = (unixSeconds) => {
  const date = new Date(Number(unixSeconds) * 1000);
  if (Number.isNaN(date.getTime())) {
    return '';
  }
  const hh = String(date.getHours()).padStart(2, '0');
  const mm = String(date.getMinutes()).padStart(2, '0');
  return `${hh}:${mm}`;
};

const formatCrosshairTime = (unixSeconds) => formatDateTimeValue(Number(unixSeconds) * 1000);

const resolveAlertTimestampSec = (alert) => {
  if (!alert) {
    return NaN;
  }
  const raw = alert.alertTimeUtc || alert.alertTimeBeijing;
  if (!raw) {
    return NaN;
  }
  const parsed = Date.parse(String(raw));
  return Number.isFinite(parsed) ? Math.floor(parsed / 1000) : NaN;
};

const findNearestBarTime = (barTimes, targetSec, maxDiffSec) => {
  if (!barTimes.length) {
    return null;
  }
  let lo = 0;
  let hi = barTimes.length - 1;
  while (lo < hi) {
    const mid = (lo + hi) >> 1;
    if (barTimes[mid] < targetSec) {
      lo = mid + 1;
    } else {
      hi = mid;
    }
  }
  let bestTime = barTimes[lo];
  let bestDiff = Math.abs(bestTime - targetSec);
  if (lo > 0) {
    const prevDiff = Math.abs(barTimes[lo - 1] - targetSec);
    if (prevDiff < bestDiff) {
      bestTime = barTimes[lo - 1];
      bestDiff = prevDiff;
    }
  }
  return bestDiff <= maxDiffSec ? bestTime : null;
};

let chart = null;
let activeSeries = null;
let activeSeriesType = '';
let thresholdPriceLine = null;
let markersPlugin = null;
let resizeObserver = null;
let alertByBarTime = new Map();

const computeAlertMarkers = (barData) => {
  alertByBarTime = new Map();
  if (!barData.length || !Array.isArray(props.alerts) || !props.alerts.length) {
    return [];
  }
  const barTimes = barData.map((item) => item.time);
  const minTime = barTimes[0];
  const maxTime = barTimes[barTimes.length - 1];
  const maxSnapSec = Math.max(90, Math.round(props.bucketMinutes * 60));

  props.alerts.forEach((alert) => {
    const alertSec = resolveAlertTimestampSec(alert);
    if (!Number.isFinite(alertSec)) {
      return;
    }
    if (alertSec < minTime - maxSnapSec || alertSec > maxTime + maxSnapSec) {
      return;
    }
    const snappedTime = findNearestBarTime(barTimes, alertSec, maxSnapSec);
    if (snappedTime == null) {
      return;
    }
    const absChange = Math.abs(Number(alert.changePercent || 0));
    const existing = alertByBarTime.get(snappedTime);
    if (!existing || absChange > Math.abs(Number(existing.changePercent || 0))) {
      alertByBarTime.set(snappedTime, alert);
    }
  });

  return [...alertByBarTime.entries()]
    .sort((a, b) => a[0] - b[0])
    .map(([time, alert]) => {
      const changeNum = Number(alert.changePercent || 0);
      const isUp = changeNum >= 0;
      const sign = isUp ? '+' : '';
      const changeStr = Number.isFinite(changeNum) ? `${sign}${changeNum.toFixed(2)}%` : '';
      const level = String(alert.alertLevel || 'ALERT').trim();
      return {
        time,
        position: isUp ? 'belowBar' : 'aboveBar',
        color: isUp ? '#22c55e' : '#ef4444',
        shape: isUp ? 'arrowUp' : 'arrowDown',
        text: changeStr ? `${level} ${changeStr}` : level,
      };
    });
};

const applyAlertBadgeToHud = (barTime) => {
  const alert = barTime != null ? alertByBarTime.get(barTime) : null;
  if (!alert) {
    hudState.alertBadge = '';
    hudState.alertBadgeClass = '';
    return;
  }
  const changeNum = Number(alert.changePercent || 0);
  const isUp = changeNum >= 0;
  const sign = isUp ? '+' : '';
  const windowText = alert.windowMinutes > 0 ? ` · ${alert.windowMinutes}m` : '';
  hudState.alertBadge = `告警 ${alert.alertLevel || ''} ${sign}${changeNum.toFixed(2)}%${windowText}`.trim();
  hudState.alertBadgeClass = isUp ? 'is-up' : 'is-down';
};

const updateHudForPoint = (datum) => {
  const data = activeSeriesData.value;
  if (!datum || !data.length) {
    hudState.time = '-';
    hudState.open = '-';
    hudState.high = '-';
    hudState.low = '-';
    hudState.close = '-';
    hudState.price = '-';
    hudState.changeText = '-';
    hudState.changeClass = '';
    hudState.alertBadge = '';
    hudState.alertBadgeClass = '';
    return;
  }

  hudState.time = formatCrosshairTime(datum.time);
  applyAlertBadgeToHud(datum.time);

  if (isCandlestickMode.value) {
    hudState.mode = 'candlestick';
    hudState.open = formatPrice(datum.open);
    hudState.high = formatPrice(datum.high);
    hudState.low = formatPrice(datum.low);
    hudState.close = formatPrice(datum.close);
    const change = datum.open > 0 ? ((datum.close - datum.open) / datum.open) * 100 : 0;
    hudState.changeText = `${change >= 0 ? '+' : ''}${change.toFixed(2)}%`;
    hudState.changeClass = change >= 0 ? 'is-up' : 'is-down';
    return;
  }

  hudState.mode = 'area';
  hudState.price = formatPrice(datum.value);
  const baseline = data[0]?.value;
  const change = baseline > 0 ? ((datum.value - baseline) / baseline) * 100 : 0;
  hudState.changeText = `区间 ${change >= 0 ? '+' : ''}${change.toFixed(2)}%`;
  hudState.changeClass = change >= 0 ? 'is-up' : 'is-down';
};

const updateHudToLatest = () => {
  const data = activeSeriesData.value;
  updateHudForPoint(data.length ? data[data.length - 1] : null);
};

const syncThresholdPriceLine = () => {
  if (!activeSeries) {
    return;
  }
  if (thresholdPriceLine) {
    activeSeries.removePriceLine(thresholdPriceLine);
    thresholdPriceLine = null;
  }
  const threshold = Number(props.threshold);
  if (!Number.isFinite(threshold) || threshold <= 0) {
    return;
  }
  thresholdPriceLine = activeSeries.createPriceLine({
    price: threshold,
    color: '#f59e0b',
    lineWidth: 1,
    lineStyle: LineStyle.Dashed,
    axisLabelVisible: true,
    title: '阈值',
  });
};

const syncMarkers = () => {
  if (!activeSeries) {
    return;
  }
  const markers = computeAlertMarkers(activeSeriesData.value);
  if (!markersPlugin) {
    markersPlugin = createSeriesMarkers(activeSeries, markers);
  } else {
    markersPlugin.setMarkers(markers);
  }
};

const disposeSeries = () => {
  if (markersPlugin) {
    markersPlugin.detach();
    markersPlugin = null;
  }
  if (thresholdPriceLine && activeSeries) {
    activeSeries.removePriceLine(thresholdPriceLine);
    thresholdPriceLine = null;
  }
  if (activeSeries && chart) {
    chart.removeSeries(activeSeries);
    activeSeries = null;
  }
  activeSeriesType = '';
};

const ensureSeries = () => {
  if (!chart) {
    return;
  }
  const desiredType = isCandlestickMode.value ? 'candlestick' : 'area';
  if (activeSeries && activeSeriesType === desiredType) {
    return;
  }
  disposeSeries();
  if (desiredType === 'candlestick') {
    activeSeries = chart.addSeries(CandlestickSeries, {
      upColor: '#22c55e',
      downColor: '#ef4444',
      borderVisible: false,
      wickUpColor: '#22c55e',
      wickDownColor: '#ef4444',
      priceLineColor: '#f8d568',
      priceLineWidth: 1,
      priceLineStyle: LineStyle.Dashed,
      priceFormat: {
        type: 'price',
        precision: 2,
        minMove: 0.01,
      },
    });
  } else {
    activeSeries = chart.addSeries(AreaSeries, {
      lineColor: '#facc15',
      lineWidth: 2,
      topColor: 'rgba(250, 204, 21, 0.32)',
      bottomColor: 'rgba(250, 204, 21, 0.02)',
      crosshairMarkerVisible: true,
      crosshairMarkerRadius: 4,
      crosshairMarkerBorderColor: '#fef08a',
      crosshairMarkerBackgroundColor: '#d4af37',
      priceLineColor: '#f8d568',
      priceLineWidth: 1,
      priceLineStyle: LineStyle.Dashed,
      priceFormat: {
        type: 'price',
        precision: 2,
        minMove: 0.01,
      },
    });
  }
  activeSeriesType = desiredType;
};

const disposeChart = () => {
  disposeSeries();
  if (resizeObserver) {
    resizeObserver.disconnect();
    resizeObserver = null;
  }
  if (chart) {
    chart.remove();
    chart = null;
  }
};

const getChartHeight = () => {
  const containerHeight = chartContainerRef.value?.clientHeight;
  if (containerHeight && containerHeight > 0) {
    return containerHeight;
  }
  return props.isPhoneViewport ? 320 : 420;
};

const ensureChart = () => {
  const container = chartContainerRef.value;
  if (!container) {
    return null;
  }
  if (chart) {
    return chart;
  }
  chart = createChart(container, {
    width: Math.max(container.clientWidth || 320, 280),
    height: getChartHeight(),
    layout: {
      background: { type: ColorType.Solid, color: 'transparent' },
      textColor: '#94a3b8',
      fontFamily: '"Helvetica Neue", "PingFang SC", "Microsoft YaHei", Arial, sans-serif',
      fontSize: props.isPhoneViewport ? 11 : 12,
      attributionLogo: false,
    },
    grid: {
      vertLines: { color: 'rgba(71, 85, 105, 0.22)' },
      horzLines: { color: 'rgba(71, 85, 105, 0.30)' },
    },
    crosshair: {
      mode: CrosshairMode.Normal,
      vertLine: {
        color: 'rgba(248, 213, 104, 0.45)',
        labelBackgroundColor: '#243249',
      },
      horzLine: {
        color: 'rgba(248, 213, 104, 0.45)',
        labelBackgroundColor: '#243249',
      },
    },
    rightPriceScale: {
      borderColor: 'rgba(71, 85, 105, 0.5)',
      scaleMargins: {
        top: 0.14,
        bottom: 0.12,
      },
    },
    timeScale: {
      borderColor: 'rgba(71, 85, 105, 0.5)',
      timeVisible: true,
      secondsVisible: false,
      rightOffset: 4,
      barSpacing: props.isPhoneViewport ? 8 : 11,
      tickMarkFormatter: (time) => formatTickTime(time),
    },
    localization: {
      timeFormatter: (time) => formatCrosshairTime(time),
    },
    handleScroll: {
      mouseWheel: true,
      pressedMouseMove: true,
      horzTouchDrag: true,
      vertTouchDrag: false,
    },
    handleScale: {
      axisPressedMouseMove: true,
      mouseWheel: true,
      pinch: true,
    },
  });

  chart.subscribeCrosshairMove((param) => {
    if (!activeSeries || !param || !param.time || !param.seriesData) {
      updateHudToLatest();
      return;
    }
    const point = param.seriesData.get(activeSeries);
    if (!point) {
      updateHudToLatest();
      return;
    }
    updateHudForPoint({ ...point, time: param.time });
  });

  if (typeof ResizeObserver !== 'undefined') {
    resizeObserver = new ResizeObserver(() => {
      if (!chart || !chartContainerRef.value) {
        return;
      }
      const nextWidth = chartContainerRef.value.clientWidth;
      if (nextWidth > 0) {
        chart.applyOptions({
          width: nextWidth,
          height: getChartHeight(),
        });
      }
    });
    resizeObserver.observe(container);
  }
  return chart;
};

const renderAll = async () => {
  if (!hasData.value) {
    disposeChart();
    updateHudForPoint(null);
    return;
  }
  await nextTick();
  if (!ensureChart()) {
    return;
  }
  ensureSeries();
  if (!activeSeries) {
    return;
  }
  activeSeries.setData(activeSeriesData.value);
  syncThresholdPriceLine();
  syncMarkers();
  chart.timeScale().fitContent();
  updateHudToLatest();
};

watch(
  [() => props.chartType, () => props.points, () => props.candles, () => props.bucketMinutes],
  () => {
    void renderAll();
  },
  { flush: 'post' },
);

watch(
  () => props.threshold,
  () => {
    syncThresholdPriceLine();
  },
);

watch(
  () => props.alerts,
  () => {
    syncMarkers();
    updateHudToLatest();
  },
  { deep: true },
);

watch(
  () => props.isPhoneViewport,
  () => {
    if (!chart || !chartContainerRef.value) {
      return;
    }
    chart.applyOptions({
      width: Math.max(chartContainerRef.value.clientWidth || 320, 280),
      height: getChartHeight(),
      layout: {
        fontSize: props.isPhoneViewport ? 11 : 12,
      },
    });
  },
);

onMounted(() => {
  void renderAll();
});

onBeforeUnmount(() => {
  disposeChart();
});
</script>
