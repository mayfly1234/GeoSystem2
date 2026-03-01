<template>
  <div class="home">
    <div class="hero-section">
      <div class="text-container">
        <p class="hero-line line-1">二百里山水井陉</p>
        <p class="hero-line line-2">
          <!-- 第二段文字：此处请根据实际内容填写，例如“亿万年地质奇观” -->
          亿万年地质奇观
        </p>
        <p class="hero-line line-3">为教育与文旅插上双翼</p>
      </div>
      <div class="link-container">
        <!-- 跳转链接暂留空，后续可添加具体路由 -->
        <router-link to="/fengwu" class="nav-link">井陉风物卷</router-link>
        <router-link to="/shijian" class="nav-link">石间行吟录</router-link>
      </div>
    </div>
    <!-- 底部信息可根据需要保留或移除 -->
    <footer class="footer" v-if="false">
      <p>© 2025 井陉元宇地质科普项目</p>
    </footer>
  </div>
</template>

<script setup name="Home">
// 无需额外逻辑
</script>

<style scoped lang="scss">
.home {
  width: 100%;
  min-height: 100vh;
  background: url('@/assets/images/login-background.jpg') no-repeat center center;
  background-size: cover;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.hero-section {
  text-align: center;
  color: #fff;
  background-color: rgba(0, 0, 0, 0.5); /* 半透明遮罩增强文字可读性 */
  padding: 60px 80px;
  border-radius: 16px;
  backdrop-filter: blur(5px);
  max-width: 900px;
  width: 90%;
  margin: 0 20px;
}

.text-container {
  margin-bottom: 50px;
}

.hero-line {
  font-size: 2.5rem;
  font-weight: 500;
  line-height: 1.4;
  margin: 0.5rem 0;
  text-shadow: 2px 2px 8px rgba(0,0,0,0.6);
}

.line-1 {
  font-size: 3.2rem;
  font-weight: 700;
}

.line-2 {
  font-size: 2.2rem;
  color: #f0e68c; /* 柔和金色突出中间句 */
}

.line-3 {
  font-size: 2.5rem;
  font-style: italic;
}

.link-container {
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}

.nav-link {
  display: inline-block;
  padding: 12px 40px;
  background-color: #2ecc71;
  color: #fff;
  font-size: 1.4rem;
  font-weight: 600;
  text-decoration: none;
  border-radius: 50px;
  box-shadow: 0 6px 12px rgba(0,0,0,0.3);
  transition: all 0.3s ease;
  border: 2px solid transparent;
  min-width: 200px;
}

.nav-link:hover {
  background-color: #27ae60;
  transform: translateY(-3px);
  box-shadow: 0 12px 20px rgba(0,0,0,0.4);
  border-color: #fff;
}

/* 响应式调整 */
@media (max-width: 768px) {
  .hero-section {
    padding: 40px 20px;
  }
  .hero-line {
    font-size: 1.8rem;
  }
  .line-1 {
    font-size: 2.4rem;
  }
  .line-2 {
    font-size: 1.6rem;
  }
  .line-3 {
    font-size: 1.8rem;
  }
  .nav-link {
    font-size: 1.2rem;
    padding: 10px 25px;
    min-width: 150px;
  }
  .link-container {
    gap: 20px;
  }
}
</style>