<script setup>
import { ref } from 'vue'

const dynamicUrl = 'https://www.weather.go.kr/w/index.do'
const welcomeMessage = '기온별 옷차림 안내'
</script>

<template>
  <div class="practice-section">
    <!-- 교안 형태의 제목 및 동적 링크 연결 -->
    <h3>더 자세한 정보</h3>
    <div class="link-container">
      <a :href="dynamicUrl" target="_blank" class="weather-btn">
        기상청 바로가기
      </a>
    </div>

    <br />

    <!-- 기온별 옷차림 안내 -->
    <h3>{{ welcomeMessage }}</h3>
    <ul class="outfit-list">
      <li>
        <span class="temp-label-red">28℃ 이상:</span> 민소매, 반팔, 반바지, 민소매 원피스
      </li>
      <li>
        <span class="temp-label-red">23℃ ~ 27℃:</span> 반팔, 얇은 셔츠, 반바지, 면바지
      </li>
      <li>
        <span class="temp-label-red">20℃ ~ 22℃:</span> 긴팔티, 가디건, 후드티, 청바지
      </li>
      <li>
        <span class="temp-label-red">17℃ ~ 19℃:</span> 니트, 맨투맨, 가디건, 청바지
      </li>
      <li>
        <span class="temp-label-red">4℃ 이하:</span> 패딩, 두꺼운 코트, 목도리, 기모안감
      </li>
    </ul>
  </div>
</template>

<style scoped>
.practice-section {
  font-family: sans-serif;
  color: #2c3e50;
}

/* 제목 스타일 */
h3 {
  font-size: 1.1rem;
  margin-bottom: 12px;
  color: #2c3e50;
}

/* 스크린샷 1번 모양의 연푸른색 기상청 버튼 */
.link-container {
  margin-bottom: 10px;
}

.weather-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 10px 18px;
  background-color: #eaf5ff;
  color: #2b6cb0;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
  border-radius: 10px;
  transition: all 0.2s ease;
}

.weather-btn:hover {
  background-color: #dbeafe;
  color: #1d4ed8;
}

/* 옷차림 목록 스타일 */
.outfit-list {
  list-style: none;
  padding-left: 0;
  line-height: 2.2;
}

.temp-label-red {
  color: #e74c3c;
  font-weight: bold;
  margin-right: 6px;
}
</style>
