<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const handleGoHome = () => {
  router.push('/')
}
</script>

<template>
  <div>
  <h3>ℹ️ 주의 할 점</h3>
    <hr />

    <div class="description-box">
      <p>본 앱은 각 <strong>계절별 기상 특성</strong>에 따른 실시간 안전 관리 지침 및 대응 요령을 제공하는 기상 관측 대시보드 시스템입니다.</p>
      <ul>
        <li><strong>봄철:</strong> 건조한 날씨로 인한 산불 예방 및 황사·미세먼지 대비 마스크 착용</li>
        <li><strong>여름철:</strong> 폭염 특보 시 야외활동 자제, 집중호우 및 태풍 대비 저지대 침수 주의</li>
        <li><strong>가을철:</strong> 급격한 일교차에 따른 건강 관리 및 태풍 북상에 대비한 시설물 점검</li>
        <li><strong>겨울철:</strong> 대설 및 한파 대비 수도관 동파 방지, 빙판길 안전운전 및 보행자 낙상사고 주의</li>
      </ul>
    </div>

    <button @click="handleGoHome" class="home-btn">대시보드 홈으로 이동</button>
  </div>
</template>

<style scoped>
.description-box {
  background-color: #f8f9fa;
  padding: 12px;
  border-radius: 6px;
  line-height: 1.5;
  font-size: 14px;
}

ul {
  padding-left: 20px;
  margin: 8px 0 0 0;
}

li {
  margin-bottom: 6px;
  color: #555;
}

code {
  background-color: #ffeaa7;
  padding: 2px 4px;
  border-radius: 4px;
  color: #d63031;
}

.home-btn {
  width: 100%;
  margin-top: 15px;
  padding: 10px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
}
</style>
