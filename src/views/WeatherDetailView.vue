<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const mockDetails = {
  city_01: {
    name: '대한민국 서울특별시',
    temp: 28,
    status: '맑음',
    humidity: '55%',
    wind: '2.5m/s',
    newsTitle: '서울 폭염특보 확대… 낮 최고 35℃ 예상',
    newsContent:
      '기상청은 서울 전역에 폭염특보를 확대 발표했습니다. 낮 기온이 35℃ 안팎까지 오를 것으로 예상되며 야외 활동 시 충분한 수분 섭취와 휴식이 필요합니다.',
  },

  city_02: {
    name: '경기도 수원시 영통구',
    temp: 24,
    status: '비',
    humidity: '85%',
    wind: '4.1m/s',
    newsTitle: '경기 남부 집중호우 가능성… 안전사고 주의',
    newsContent:
      '수원을 포함한 경기 남부 지역에는 강한 비가 내릴 가능성이 있습니다. 저지대 침수와 교통 혼잡이 예상되므로 외출 시 안전에 유의하시기 바랍니다.',
  },

  city_03: {
    name: '부산광역시 해운대구',
    temp: 26,
    status: '구름',
    humidity: '65%',
    wind: '5.0m/s',
    newsTitle: '부산 해안 강풍 예보… 시설물 관리 필요',
    newsContent:
      '부산 해안 지역을 중심으로 강한 바람이 예상됩니다. 해상 활동과 해안가 시설물 안전관리에 각별한 주의가 필요합니다.',
  },
}

const cityData = ref(null)

onMounted(() => {
  const id = route.params.cityId

  if (mockDetails[id]) {
    cityData.value = mockDetails[id]
  }
})
</script>

<template>
  <div class="detail-container">
    <h3>📊 지역별 상세 기상 관측 정보</h3>

    <hr />

    <div v-if="cityData" class="info-card">
      <h4>📍 지정 지역 : {{ cityData.name }}</h4>

      <p>
        실시간 기온 :
        <strong>{{ cityData.temp }}℃</strong>
      </p>

      <p>기상 현황 : {{ cityData.status }}</p>
      <p>대기 습도 : {{ cityData.humidity }}</p>
      <p>현재 풍속 : {{ cityData.wind }}</p>

      <hr />

      <div class="news-box">
        <h4>📰 관련 기사</h4>

        <h5>{{ cityData.newsTitle }}</h5>

        <p class="news-content">
          {{ cityData.newsContent }}
        </p>
      </div>
    </div>

    <div v-else>
      <p>해당 지역의 상세 데이터 장부가 존재하지 않습니다.</p>
    </div>

    <button @click="router.push('/')" class="back-btn">
      ← 메인 대시보드로 돌아가기
    </button>
  </div>
</template>

<style scoped>
.detail-container {
  margin: 0 auto;
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.info-card {
  background: #f1f2f6;
  padding: 18px;
  border-radius: 8px;
  margin: 15px 0;
}

.info-card p {
  margin: 8px 0;
  font-size: 16px;
}

.news-box {
  margin-top: 20px;
  padding: 15px;
  background: white;
  border-left: 5px solid #4b6584;
  border-radius: 6px;
}

.news-box h4 {
  margin-bottom: 10px;
}

.news-box h5 {
  margin: 8px 0;
  color: #2c3e50;
}

.news-content {
  line-height: 1.8;
  color: #555;
}

.back-btn {
  margin-top: 20px;
  padding: 10px 18px;
  background: #2c3e50;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 15px;
}

.back-btn:hover {
  background: #1f2d3d;
}
</style>
