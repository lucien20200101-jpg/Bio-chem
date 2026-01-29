<template>
  <div class="page">
    <header class="site-header">
      <div class="brand">
        <span class="brand-mark">β</span>
        <div>
          <h1>生化平台</h1>
          <p>面向科研与工业的代谢数据中枢</p>
        </div>
      </div>
      <nav class="nav">
        <button type="button">概览</button>
        <button type="button">通路图谱</button>
        <button type="button">酶学分析</button>
        <button type="button">样本管理</button>
        <button type="button">报告中心</button>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div>
          <p class="badge">全程中文界面</p>
          <h2>把代谢网络、酶学动力学与实验数据统一到一张工作台</h2>
          <p class="subtitle">
            统一管理 ATP、NADH、FADH2 与 TCA 流量，支持 pH、Km、Vmax 关键参数追踪。
          </p>
          <div class="actions">
            <button type="button" class="primary">进入工作台</button>
            <button type="button" class="secondary">查看演示</button>
          </div>
        </div>
        <div class="card">
          <h3>实验摘要</h3>
          <ul>
            <li>葡萄糖摄取速率提升 18%</li>
            <li>β氧化通量稳定在目标区间</li>
            <li>CoA/ATP 比值达到预设阈值</li>
          </ul>
          <div class="pill">数据已同步</div>
        </div>
      </section>

      <section class="grid">
        <article class="panel">
          <h3>通路洞察</h3>
          <p>可视化比对代谢通路，定位瓶颈与反馈调控。</p>
          <button type="button">打开通路视图</button>
        </article>
        <article class="panel">
          <h3>动力学参数库</h3>
          <p>集中管理 Km、Vmax 与抑制剂参数，支持版本追踪。</p>
          <button type="button">管理参数库</button>
        </article>
        <article class="panel">
          <h3>样本与批次</h3>
          <p>按实验批次自动归档，支持多维筛选与追溯。</p>
          <button type="button">进入样本区</button>
        </article>
        <article class="panel">
          <h3>结果报告</h3>
          <p>一键生成中文报告，支持导出与分享。</p>
          <button type="button">生成报告</button>
        </article>
      </section>

      <section class="status">
        <div>
          <h3>系统状态</h3>
          <p>所有数据管道运行正常，尚无异常提示。</p>
        </div>
        <button type="button" class="secondary">查看监控</button>
      </section>
    </main>

    <footer class="site-footer">
      <p>遵循中国网络环境要求：无外部字体、无外部图片 CDN、无第三方脚本。</p>
      <p>© 2024 生化平台</p>
    </footer>
  </div>
</template>

<style scoped>
:global(body) {
  margin: 0;
  font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans CJK SC", sans-serif;
  background: #0f172a;
  color: #e2e8f0;
}

.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.site-header {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
  justify-content: space-between;
  align-items: center;
  padding: 2rem 4vw;
  background: #0b1120;
  border-bottom: 1px solid #1e293b;
}

.brand {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.brand-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 3rem;
  height: 3rem;
  border-radius: 16px;
  background: #1d4ed8;
  color: #fff;
  font-size: 1.5rem;
  font-weight: 700;
}

.brand h1 {
  margin: 0;
  font-size: 1.5rem;
}

.brand p {
  margin: 0.2rem 0 0;
  color: #cbd5f5;
}

.nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.nav button {
  background: #111827;
  color: #e2e8f0;
  border: 1px solid #334155;
  border-radius: 999px;
  padding: 0.5rem 1rem;
  cursor: pointer;
}

main {
  flex: 1;
  padding: 2rem 4vw 3rem;
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

.hero {
  display: grid;
  gap: 2rem;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  align-items: center;
}

.badge {
  display: inline-flex;
  background: #1e293b;
  padding: 0.3rem 0.75rem;
  border-radius: 999px;
  color: #93c5fd;
  font-weight: 600;
}

.hero h2 {
  font-size: 2.2rem;
  margin: 1rem 0 0.75rem;
}

.subtitle {
  color: #cbd5f5;
  line-height: 1.7;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-top: 1.5rem;
}

.primary,
.secondary {
  border-radius: 0.75rem;
  padding: 0.75rem 1.5rem;
  border: none;
  cursor: pointer;
}

.primary {
  background: #2563eb;
  color: #fff;
}

.secondary {
  background: #1e293b;
  color: #e2e8f0;
}

.card {
  background: #111827;
  padding: 1.5rem;
  border-radius: 1.25rem;
  border: 1px solid #1f2a44;
}

.card h3 {
  margin-top: 0;
}

.card ul {
  padding-left: 1.2rem;
  color: #cbd5f5;
}

.pill {
  margin-top: 1.5rem;
  display: inline-flex;
  padding: 0.35rem 0.9rem;
  border-radius: 999px;
  background: #0f172a;
  border: 1px solid #334155;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.panel {
  background: #0b1324;
  border-radius: 1rem;
  padding: 1.5rem;
  border: 1px solid #1e293b;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.panel button {
  align-self: flex-start;
  background: transparent;
  color: #93c5fd;
  border: 1px solid #334155;
  border-radius: 999px;
  padding: 0.4rem 0.9rem;
  cursor: pointer;
}

.status {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem 2rem;
  border-radius: 1rem;
  background: #0b1120;
  border: 1px solid #1e293b;
}

.site-footer {
  text-align: center;
  padding: 2rem 4vw;
  color: #94a3b8;
  border-top: 1px solid #1e293b;
}

@media (max-width: 768px) {
  .site-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .hero h2 {
    font-size: 1.8rem;
  }
}
</style>
