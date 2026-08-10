<script setup>
import { ref } from 'vue'

import WeatherMockup from './components/exercise/WeatherMockup.vue'
import UnitToggler from './components/exercise/UnitToggler.vue'
import SampleOne from './components/practices/basic/SampleOne.vue'
import SampleTwo from './components/practices/basic/SampleTwo.vue'
import VueBind from './components/practices/basic/VueBind.vue'
import WeatherComposition from './components/exercise/WeatherComposition.vue'

// 검색 도시
const searchCity = ref('SEOUL')

// 로그인 팝업
const showLogin = ref(false)

// 회원가입 팝업
const showSignup = ref(false)

// 로그인 정보
const login = ref({
  id: '',
  password: ''
})

// 회원가입 정보
const signup = ref({
  id: '',
  email: '',
  password: ''
})

// 로그인 버튼
const loginUser = () => {
  alert(`${login.value.id}님 로그인 완료!`)

  login.value = {
    id: '',
    password: ''
  }

  showLogin.value = false
}

// 회원가입 버튼
const signupUser = () => {
  alert(`${signup.value.id}님 회원가입이 완료되었습니다!`)

  signup.value = {
    id: '',
    email: '',
    password: ''
  }

  showSignup.value = false
}
</script>



<template>

  <header class="main-header">
  <div class="logo">
    ☁️ Skala 날씨
  </div>

  <nav class="menu">
  </nav>

  <div class="login-box">
    <button
      class="login-btn"
      @click="showLogin = true"
    >
      로그인
    </button>

    <button
      class="join-btn"
      @click="showSignup = true"
    >
      회원가입
    </button>
  </div>
</header>

  <div class="app-container">
    <h1>⛅ 지역별 날씨 </h1>
    <hr />
    <WeatherMockup />
  </div>

  <div class="app-container">
    <h1>⛅ 오늘의 날씨</h1>
    <hr />
    <SampleTwo :city="searchCity" />
    <WeatherComposition />
    <SampleOne />
  </div>

  <div class="app-container">
    <h1>⛅ 참고자료</h1>
    <hr />
    <VueBind />
  </div>

  <div class="app-container">
    <h1>⛅ 날씨 안전</h1>
    <hr />
    <div class="dashboard-wrapper">
      <nav class="navigation-bar">
        <RouterLink to="/" class="nav-item">🌦️ 관련 기사</RouterLink>
        <span class="divider">|</span>
        <RouterLink to="/about" class="nav-item">ℹ️ 주의 할 점</RouterLink>
        <UnitToggler />
      </nav>
      <main>
        <RouterView />
      </main>
    </div>
  </div>

  <!-- 로그인 -->
<div v-if="showLogin" class="modal">

  <div class="popup">
    <h2>로그인</h2>

    <input
      v-model="login.id"
      placeholder="아이디"
    />

    <input
      type="password"
      v-model="login.password"
      placeholder="비밀번호"
    />

    <button @click="loginUser">로그인</button>

    <button @click="showLogin = false">취소</button>
  </div>
</div>

  <!-- 회원가입 -->
  <div v-if="showSignup" class="modal">
    <div class="popup">
      <h2>회원가입</h2>

      <input
        v-model="signup.id"
        placeholder="아이디"
      />

      <input
        v-model="signup.email"
        placeholder="이메일"
      />

      <input
        type="password"
        v-model="signup.password"
        placeholder="비밀번호"
      />

      <button @click="signupUser">
        회원가입
      </button>

      <button @click="showSignup=false">
        취소
      </button>
    </div>
  </div>

</template>

<style>
/* ⚠️ 외부 스타일 파일(예: 버튼 디자인 뭉치)을 이 방 안으로 쏙 가리켜 가져옵니다 */
@import '@/assets/exercise.css';

.main-header{
  width:100%;
  height:75px;
  background:white;
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:0 50px;
  box-shadow:0 2px 10px rgba(0,0,0,.08);
  position:sticky;
  top:0;
  z-index:100;
}

.logo{
  font-size:30px;
  font-weight:bold;
  color:#2c3e50;
}

.menu{
  display:flex;
  gap:35px;
}

.menu a{
  text-decoration:none;
  color:#555;
  font-weight:600;
}

.menu a:hover{
  color:#4a90e2;
}

.login-box{
  display:flex;
  gap:10px;
}

.login-btn{
  padding:8px 18px;
  border:1px solid #4a90e2;
  background:white;
  color:#4a90e2;
  border-radius:8px;
  cursor:pointer;
}

.join-btn{
  padding:8px 18px;
  border:none;
  background:#4a90e2;
  color:white;
  border-radius:8px;
  cursor:pointer;
}

.modal{
  position:fixed;
  inset:0;
  background:rgba(0,0,0,.45);

  display:flex;
  justify-content:center;
  align-items:center;

  z-index:9999;
}

.popup{
  width:350px;
  background:white;
  border-radius:12px;
  padding:25px;

  display:flex;
  flex-direction:column;
  gap:12px;
}

.popup input{
  padding:10px;
  border:1px solid #ddd;
  border-radius:6px;
}

.popup button{
  padding:10px;
  border:none;
  border-radius:6px;
  cursor:pointer;
  background:#4b6584;
  color:white;
}

.popup button:last-child{
  background:#999;
}

</style>

