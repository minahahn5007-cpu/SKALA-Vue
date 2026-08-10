<script setup>
import { ref, computed, watch, watchEffect } from 'vue'

// 1. 가상의 백엔드 데이터 배열 (전국 주요 지역)
const weatherList = ref([
  { id: 'city_01', name: '서울', temp: 28, status: '맑음' },
  { id: 'city_02', name: '수원', temp: 24, status: '비' },
  { id: 'city_03', name: '인천', temp: 25, status: '구름' },
  { id: 'city_04', name: '춘천', temp: 23, status: '비' },
  { id: 'city_05', name: '강릉', temp: 22, status: '흐림' },
  { id: 'city_06', name: '대전', temp: 27, status: '맑음' },
  { id: 'city_07', name: '청주', temp: 26, status: '맑음' },
  { id: 'city_08', name: '대구', temp: 31, status: '맑음' },
  { id: 'city_09', name: '포항', temp: 29, status: '구름' },
  { id: 'city_10', name: '부산', temp: 26, status: '구름' },
  { id: 'city_11', name: '울산', temp: 27, status: '맑음' },
  { id: 'city_12', name: '광주', temp: 28, status: '비' },
  { id: 'city_13', name: '전주', temp: 27, status: '맑음' },
  { id: 'city_14', name: '여수', temp: 25, status: '흐림' },
  { id: 'city_15', name: '제주', temp: 29, status: '맑음' },
  { id: 'city_16', name: '서귀포', temp: 30, status: '구름' }
])

// 2. 검색어 및 알림창 제어 데이터
const searchQuery = ref('')
const selectedCityInfo = ref('도시를 검색한 뒤 카드를 클릭해보세요.')

// 3. computed: 검색어가 입력된 경우에만 필터링 (검색어 없으면 빈 배열 반환)
const filteredWeatherList = computed(() => {
  const query = searchQuery.value.trim()

  // 핵심 조건: 검색어가 비어있다면 아예 아무것도 띄우지 않음!
  if (!query) {
    return []
  }

  return weatherList.value.filter((item) => item.name.includes(query))
})

// 4. watch / watchEffect
watch(selectedCityInfo, (newInfo) => {
  console.log(`👁️‍🗨️ [watch 감지] 상태 바 문구가 업데이트되었습니다 -> "${newInfo}"`)
})

watchEffect(() => {
  console.log(`🤖 [watchEffect 자동 호출] 현재 검색어 '${searchQuery.value}'에 매칭되는 API 데이터를 필터링합니다.`)
})

// 알림 대행 함수
const showDetail = (cityName, status) => {
  window.alert(`${cityName}의 현재 날씨는 [${status}] 상태입니다.`)
}
</script>

<template>
  <div class="dashboard-wrapper">
    <!-- 검색 입력 영역 -->
    <section class="search-box">
      <h3>🔍 도시 검색</h3>
      <input
        type="text"
        :value="searchQuery"
        @input="(e) => (searchQuery = e.target.value)"
        placeholder="궁금한 도시 이름을 입력하세요 (예: 서울, 대전)"
      />
      <p>
        검색 중인 도시: <strong>{{ searchQuery || '입력 대기 중' }}</strong>
      </p>
    </section>

    <!-- 날씨 현황 목록 영역 -->
    <section class="list-box">
      <h3>🏙️ 지역별 날씨 현황</h3>

      <!-- 1) 검색어 입력 전 (초기 안내 상태) -->
      <div v-if="!searchQuery.trim()" class="empty-state placeholder">
        🔎 검색할 도시 이름을 위 입력창에 적어주세요.
      </div>

      <!-- 2) 검색 결과가 있을 때만 카드 출력 -->
      <template v-else-if="filteredWeatherList.length > 0">
        <div
          v-for="item in filteredWeatherList"
          :key="item.id"
          class="weather-card"
          @click="selectedCityInfo = `${item.name}이 선택되었습니다.`"
        >
          <div class="card-content">
            <h4>{{ item.name }} <span class="status-tag">({{ item.status }})</span></h4>
            <p class="temp-text">현재 기온 <strong>{{ item.temp }}°C</strong></p>

            <span v-if="item.temp >= 25" class="badge hot">🔥 더움 (25도 이상)</span>
            <span v-else class="badge cool">❄️ 선선함 (25도 미만)</span>
          </div>

          <button class="btn-detail" @click.stop="showDetail(item.name, item.status)">상세보기</button>
        </div>
      </template>

      <!-- 3) 검색어를 입력했지만 결과가 없을 때 -->
      <div v-else class="empty-state error">
        😭 '{{ searchQuery }}'에 대한 검색 결과가 없습니다.
      </div>
    </section>

    <!-- 상태바 -->
    <div class="status-bar">
      {{ selectedCityInfo }}
    </div>
  </div>
</template>

<style scoped>
.dashboard-wrapper {
  max-width: 480px;
  margin: 40px auto;
  padding: 28px;
  background: #f8fafc;
  border-radius: 24px;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.05);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  color: #1e293b;
}

section {
  background: #ffffff;
  border-radius: 16px;
  padding: 20px;
  margin-bottom: 20px;
  border: 1px solid #f1f5f9;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.02);
}

h3 {
  margin: 0 0 14px 0;
  font-size: 15px;
  font-weight: 700;
  color: #475569;
}

.search-box input {
  width: 100%;
  padding: 12px 16px;
  border: 1.5px solid #e2e8f0;
  border-radius: 12px;
  font-size: 14px;
  outline: none;
  box-sizing: border-box;
  transition: all 0.2s ease;
  background-color: #f8fafc;
}

.search-box input:focus {
  border-color: #6366f1;
  background-color: #ffffff;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
}

.search-box p {
  margin: 10px 0 0 4px;
  font-size: 13px;
  color: #64748b;
}

.search-box strong {
  color: #6366f1;
}

.weather-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 18px;
  margin-bottom: 12px;
  border-radius: 14px;
  background: #ffffff;
  border: 1px solid #f1f5f9;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.02);
  cursor: pointer;
  transition: all 0.2s ease;
}

.weather-card:last-child {
  margin-bottom: 0;
}

.weather-card:hover {
  transform: translateY(-2px);
  border-color: #cbd5e1;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05);
}

.card-content h4 {
  margin: 0 0 4px 0;
  font-size: 16px;
  font-weight: 700;
  color: #0f172a;
}

.status-tag {
  font-size: 13px;
  font-weight: 500;
  color: #64748b;
}

.temp-text {
  margin: 0 0 8px 0;
  font-size: 13px;
  color: #475569;
}

.badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 11px;
  font-weight: 700;
}

.badge.hot {
  background-color: #fef2f2;
  color: #ef4444;
}

.badge.cool {
  background-color: #f0f9ff;
  color: #0284c7;
}

.btn-detail {
  background: #1e293b;
  color: #ffffff;
  border: none;
  padding: 9px 15px;
  border-radius: 10px;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
}

/* 안내 문구 (빈 상태 / 오류 상태) */
.empty-state {
  text-align: center;
  padding: 30px 10px;
  font-size: 14px;
  border-radius: 12px;
}

.empty-state.placeholder {
  color: #94a3b8;
  background: #f8fafc;
  border: 1px dashed #cbd5e1;
}

.empty-state.error {
  color: #ef4444;
  background: #fef2f2;
}

.status-bar {
  background: #e0e7ff;
  color: #3730a3;
  padding: 14px 18px;
  border-radius: 14px;
  font-size: 13px;
  font-weight: 600;
  text-align: center;
  border: 1px solid #c7d2fe;
}
</style>
