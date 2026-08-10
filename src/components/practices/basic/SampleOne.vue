<script setup>
import { ref } from 'vue'

const likeCount = ref(0)
const dislikeCount = ref(0)
</script>

<template>
  <div class="feedback-card">
    <div class="card-header">
      <span class="badge">Feedback</span>
      <h2>오늘 날씨는 어떤가요?</h2>
      <p class="subtitle">버튼을 눌러 여러분의 평가를 남겨주세요.</p>
    </div>

    <div class="feedback-grid">
      <!-- 좋아요 영역 -->
      <div class="feedback-box like">
        <div class="icon">👍</div>
        <div class="info">
          <span class="label">좋아요</span>
          <span class="count">{{ likeCount }}</span>
        </div>
        <button class="btn btn-like" @click="likeCount++">
          좋아요 +1
        </button>
      </div>

      <!-- 싫어요 영역 -->
      <div class="feedback-box dislike">
        <div class="icon">👎</div>
        <div class="info">
          <span class="label">싫어요</span>
          <span class="count">{{ dislikeCount }}</span>
        </div>
        <button class="btn btn-dislike" @click="dislikeCount++">
          싫어요 +1
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 카드 전체 컨테이너 */
.feedback-card {
  max-width: 480px;
  margin: 40px auto;
  padding: 32px 24px;
  background: #ffffff;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

/* 헤더 스타일링 */
.card-header {
  text-align: center;
  margin-bottom: 28px;
}

.badge {
  display: inline-block;
  padding: 4px 12px;
  background: #f0f4ff;
  color: #4f46e5;
  font-size: 12px;
  font-weight: 700;
  border-radius: 20px;
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.card-header h2 {
  margin: 0;
  font-size: 22px;
  color: #1e293b;
  font-weight: 700;
}

.subtitle {
  margin-top: 6px;
  font-size: 14px;
  color: #64748b;
}

/* 피드백 박스 레이아웃 (가로 정렬) */
.feedback-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.feedback-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 16px;
  border-radius: 16px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  transition: all 0.2s ease;
}

.feedback-box:hover {
  transform: translateY(-2px);
}

.icon {
  font-size: 28px;
  margin-bottom: 8px;
}

.info {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 16px;
}

.label {
  font-size: 13px;
  color: #64748b;
  font-weight: 500;
}

.count {
  font-size: 24px;
  font-weight: 800;
  color: #0f172a;
  margin-top: 2px;
}

/* 버튼 공통 디자인 */
.btn {
  width: 100%;
  padding: 10px 0;
  border: none;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
}

.btn:active {
  transform: scale(0.96);
}

/* 좋아요 테마 */
.feedback-box.like {
  background: #f0fdf4;
  border-color: #dcfce7;
}

.btn-like {
  background: #22c55e;
  color: white;
  box-shadow: 0 4px 12px rgba(34, 197, 94, 0.25);
}

.btn-like:hover {
  background: #16a34a;
}

/* 싫어요 테마 */
.feedback-box.dislike {
  background: #fef2f2;
  border-color: #fee2e2;
}

.btn-dislike {
  background: #ef4444;
  color: white;
  box-shadow: 0 4px 12px rgba(239, 68, 68, 0.25);
}

.btn-dislike:hover {
  background: #dc2626;
}

/* 모바일 화면 대응 */
@media (max-width: 480px) {
  .feedback-grid {
    grid-template-columns: 1fr;
  }
}
</style>
