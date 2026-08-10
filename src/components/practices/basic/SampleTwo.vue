<script setup>
import { ref } from 'vue'

const city = ref('Seoul')
const temp = ref(28)
const rainChance = ref(60)
</script>

<template>
  <div class="weather-dashboard-card">
    <!-- 헤더 영역 -->
    <div class="card-header">
      <span class="location-badge">📍 CITY WEATHER</span>
      <h2>{{ city.toUpperCase() }}</h2>
    </div>

    <!-- 메인 날씨 정보 카드 (온도 & 추천 정보) -->
    <div class="weather-info-grid">
      <!-- 1. 현재 온도 -->
      <div class="info-box temp-box">
        <span class="box-label">현재 온도</span>
        <div class="main-val">{{ temp }}<span class="unit">°C</span></div>
      </div>

      <!-- 2. 행운 지수 -->
      <div class="info-box luck-box">
        <span class="box-label">오늘의 외출 행운 지수</span>
        <div class="main-val luck-score">{{ Math.ceil(Math.random() * 100) }}<span class="unit">점</span></div>
      </div>
    </div>

    <!-- 세부 가이드 (삼항 연산자 결과) -->
    <div class="recommend-list">
      <div class="recommend-item">
        <span class="item-title">👔 옷차림 추천</span>
        <span class="item-desc">{{ temp >= 25 ? '👕 반팔 차림 추천' : '🧥 긴팔 차림 추천' }}</span>
      </div>

      <div class="recommend-item">
        <span class="item-title">☔ 우산 안내</span>
        <span class="item-desc">{{ rainChance >= 50 ? '☔ 우산을 꼭 챙기세요!' : '☀️ 우산 없어도 돼요.' }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 메인 컨테이너 카드 */
.weather-dashboard-card {
  max-width: 480px;
  margin: 24px auto 0;
  padding: 24px;
  background: #ffffff;
  border-radius: 20px;
  border: 1px solid #f1f5f9;
  box-shadow: 0 8px 24px rgba(149, 157, 165, 0.08);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

/* 상단 헤더 */
.card-header {
  margin-bottom: 20px;
}

.location-badge {
  font-size: 11px;
  font-weight: 700;
  color: #3b82f6;
  background: #eff6ff;
  padding: 4px 10px;
  border-radius: 12px;
  letter-spacing: 0.5px;
}

.card-header h2 {
  margin: 8px 0 0 0;
  font-size: 26px;
  font-weight: 800;
  color: #0f172a;
  letter-spacing: 0.5px;
}

/* 주요 상단 데이터 그리드 */
.weather-info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 16px;
}

.info-box {
  padding: 16px;
  border-radius: 14px;
  background: #f8fafc;
}

.box-label {
  font-size: 12px;
  color: #64748b;
  font-weight: 600;
  display: block;
  margin-bottom: 6px;
}

.main-val {
  font-size: 28px;
  font-weight: 800;
  color: #1e293b;
}

.unit {
  font-size: 16px;
  font-weight: 600;
  margin-left: 2px;
}

.luck-score {
  color: #6366f1;
}

/* 추천 리스트 카드 */
.recommend-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.recommend-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: #f1f5f9;
  border-radius: 12px;
}

.item-title {
  font-size: 13px;
  font-weight: 600;
  color: #475569;
}

.item-desc {
  font-size: 13px;
  font-weight: 700;
  color: #0f172a;
}
</style>
