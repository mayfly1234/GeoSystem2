<template>
  <div class="shijian-container">
    <h1 class="page-title">石间行吟录</h1>
    <p class="subtitle">探索井陉地质遗迹，聆听岩石的故事</p>

    <div class="modules">
      <!-- 生物遗迹模块 -->
      <div class="module-card" @click="goToDetail('bio')">
        <div class="card-image">
          <img src="/assets/geo/占位图片.jpg" alt="生物遗迹" />
        </div>
        <h2>生物遗迹</h2>
        <p>约20亿年前的后生动物潜穴化石，全球罕见</p>
        <span class="more">查看详情 →</span>
      </div>

      <!-- 嶂石岩地貌模块 -->
      <div class="module-card" @click="goToDetail('zhang')">
        <div class="card-image">
          <img src="/assets/geo/占位图片.jpg" alt="嶂石岩地貌" />
        </div>
        <h2>嶂石岩地貌</h2>
        <p>丹崖长墙、Ω形套谷，历经18亿年塑造</p>
        <span class="more">查看详情 →</span>
      </div>
    </div>
  </div>
</template>

<script setup name="Shijian">
import { useRouter } from 'vue-router'

const router = useRouter()

const goToDetail = (type) => {
  if (type === 'bio') {
    router.push('/bio-remains')
  } else if (type === 'zhang') {
    router.push('/zhangshiyan')
  }
}
</script>

<style scoped lang="scss">
.shijian-container {
  max-width: 1000px;
  margin: 40px auto;
  padding: 20px;
  text-align: center;
}
.page-title {
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 10px;
}
.subtitle {
  font-size: 1.2rem;
  color: #7f8c8d;
  margin-bottom: 40px;
}
.modules {
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}
.module-card {
  width: 300px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
  padding: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 24px rgba(0,0,0,0.15);
  }
  .card-image {
    width: 100%;
    height: 180px;
    overflow: hidden;
    border-radius: 8px;
    margin-bottom: 15px;
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
  }
  h2 {
    font-size: 1.5rem;
    color: #2ecc71;
    margin-bottom: 10px;
  }
  p {
    color: #34495e;
    line-height: 1.6;
    margin-bottom: 15px;
  }
  .more {
    color: #3498db;
    font-weight: 600;
    transition: color 0.3s;
  }
  &:hover .more {
    color: #2ecc71;
  }
}
</style>