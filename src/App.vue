<template>
  <div class="portfolio-page">
    <header class="nav">
      <div class="brand">
        <div class="brand-logo">Y</div>
        <span>Frontend Portfolio</span>
      </div>

      <nav class="nav-links">
        <a href="#services">服务</a>
        <a href="#projects">作品</a>
        <a href="#skills">技术栈</a>
        <a href="#price">报价</a>
        <a href="#contact">联系</a>
      </nav>
    </header>

    <main>
      <section class="hero-section">
        <div class="hero-bg hero-bg-one"></div>
        <div class="hero-bg hero-bg-two"></div>

        <div class="hero-content">
          <div class="tag">Vue3 / uniapp / 小程序 / 后台管理系统</div>

          <h1>
            我可以帮你快速开发
            <span>小程序、后台管理系统和企业官网</span>
          </h1>

          <p>
            专注前端页面开发、Vue 后台管理系统、uniapp 小程序、H5
            页面、接口联调和项目交付。
            适合本地商家、创业项目、中小企业和外包团队。
          </p>

          <div class="hero-actions">
            <a href="#projects" class="primary-btn">查看作品</a>
            <a href="#contact" class="ghost-btn">联系我</a>
          </div>

          <div class="hero-stats">
            <div>
              <strong>2+</strong>
              <span>完整作品</span>
            </div>
            <div>
              <strong>Vue3</strong>
              <span>主力技术栈</span>
            </div>
            <div>
              <strong>uniapp</strong>
              <span>小程序开发</span>
            </div>
          </div>
        </div>

        <div class="hero-card">
          <div class="browser-bar">
            <i></i>
            <i></i>
            <i></i>
          </div>

          <div class="hero-project-shot">
            <img :src="adminDashboard" alt="智慧门店后台管理系统截图" />
          </div>
        </div>
      </section>

      <section id="services" class="section">
        <div class="section-head">
          <span>Services</span>
          <h2>我能做什么</h2>
          <p>围绕前端交付，提供从页面开发、接口联调到上线部署的完整支持。</p>
        </div>

        <div class="service-grid">
          <div
            v-for="item in services"
            :key="item.title"
            class="glass-card service-card"
          >
            <div class="icon">{{ item.icon }}</div>
            <h3>{{ item.title }}</h3>
            <p>{{ item.desc }}</p>
          </div>
        </div>
      </section>

      <section id="projects" class="section">
        <div class="section-head">
          <span>Projects</span>
          <h2>作品展示</h2>
          <p>
            目前已完成后台管理系统和小程序端两个配套作品，可展示完整业务闭环。
          </p>
        </div>

        <div class="project-list">
          <article
            v-for="project in projects"
            :key="project.name"
            class="project-card glass-card"
          >
            <div class="project-cover" :class="project.type">
              <div class="project-carousel">
                <div
                  :ref="(el) => setCarouselRef(el, project.type)"
                  class="project-scroll"
                  @scroll="handleCarouselScroll($event, project)"
                >
                  <div
                    v-for="image in project.images"
                    :key="image"
                    class="project-image-wrap"
                  >
                    <img :src="image" :alt="project.name" />
                  </div>
                </div>

                <button
                  v-if="project.images.length > 1"
                  class="carousel-btn prev"
                  @click="prevImage(project)"
                >
                  ‹
                </button>

                <button
                  v-if="project.images.length > 1"
                  class="carousel-btn next"
                  @click="nextImage(project)"
                >
                  ›
                </button>

                <div v-if="project.images.length > 1" class="carousel-dots">
                  <span
                    v-for="(image, index) in project.images"
                    :key="image"
                    :class="{
                      active: currentImageIndex[project.type] === index,
                    }"
                    @click="setImage(project, index)"
                  ></span>
                </div>
              </div>
            </div>

            <div class="project-info">
              <div class="project-tags">
                <span v-for="tag in project.tags" :key="tag">{{ tag }}</span>
              </div>

              <h3>{{ project.name }}</h3>
              <p>{{ project.desc }}</p>

              <ul>
                <li v-for="point in project.points" :key="point">
                  {{ point }}
                </li>
              </ul>

              <div class="project-actions">
                <a
                  v-if="project.demo"
                  :href="project.demo"
                  target="_blank"
                  class="small-primary"
                >
                  在线演示
                </a>
                <a
                  v-if="project.repo"
                  :href="project.repo"
                  target="_blank"
                  class="small-ghost"
                >
                  代码仓库
                </a>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section id="skills" class="section">
        <div class="section-head">
          <span>Skills</span>
          <h2>技术栈</h2>
          <p>主攻前端和小程序开发，能独立完成常见业务页面与交互逻辑。</p>
        </div>

        <div class="skill-wrap">
          <div v-for="skill in skills" :key="skill" class="skill-pill">
            {{ skill }}
          </div>
        </div>
      </section>

      <section class="section process-section">
        <div class="section-head">
          <span>Workflow</span>
          <h2>服务流程</h2>
          <p>需求先拆清楚，再报价和开发，避免后期反复改需求。</p>
        </div>

        <div class="process-grid">
          <div
            v-for="(item, index) in process"
            :key="item.title"
            class="process-card glass-card"
          >
            <strong>0{{ index + 1 }}</strong>
            <h3>{{ item.title }}</h3>
            <p>{{ item.desc }}</p>
          </div>
        </div>
      </section>

      <section id="price" class="section">
        <div class="section-head">
          <span>Price</span>
          <h2>报价参考</h2>
          <p>
            以下为起步参考价，具体价格需要根据功能复杂度、页面数量和接口情况评估。
          </p>
        </div>

        <div class="price-grid">
          <div
            v-for="item in prices"
            :key="item.title"
            class="price-card glass-card"
          >
            <h3>{{ item.title }}</h3>
            <div class="price-text">{{ item.price }}</div>
            <p>{{ item.desc }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="section contact-section">
        <div class="contact-card">
          <div>
            <span>Contact</span>
            <h2>有项目需求，可以先发我评估</h2>
            <p>
              你可以把需求、参考页面、功能清单、接口情况发给我，我会帮你拆功能、估工期和报价。
            </p>
          </div>

          <div class="contact-box">
            <div>
              <label>微信</label>
              <!-- 这里填写你的微信号 -->
              <strong>wxid_llejb0g0aam822</strong>
            </div>
            <div>
              <label>可接方向</label>
              <strong>小程序 / 后台 / H5 / 官网</strong>
            </div>
            <div>
              <label>合作方式</label>
              <strong>按项目报价 / 按页面报价 / 远程协作</strong>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <span>© 2026 Frontend Portfolio</span>
      <span>Vue3 + Vite</span>
    </footer>
  </div>
</template>

<script setup>
import { ref } from "vue";

import adminDashboard from "./assets/projects/admin-dashboard.png";
import adminUser from "./assets/projects/admin-user.png";
import adminOrder from "./assets/projects/admin-order.png";

import miniHome from "./assets/projects/mini-home.png";
import miniService from "./assets/projects/mini-service.png";
import miniBooking from "./assets/projects/mini-booking.png";

const currentImageIndex = ref({
  admin: 0,
  mini: 0,
});

const carouselRefs = ref({});

const setCarouselRef = (el, type) => {
  if (el) {
    carouselRefs.value[type] = el;
  }
};

const scrollToImage = (project, index) => {
  const el = carouselRefs.value[project.type];
  if (!el) return;

  const width = el.clientWidth;

  el.scrollTo({
    left: width * index,
    behavior: "smooth",
  });

  currentImageIndex.value[project.type] = index;
};

const prevImage = (project) => {
  const total = project.images.length;
  const current = currentImageIndex.value[project.type];
  const next = (current - 1 + total) % total;

  scrollToImage(project, next);
};

const nextImage = (project) => {
  const total = project.images.length;
  const current = currentImageIndex.value[project.type];
  const next = (current + 1) % total;

  scrollToImage(project, next);
};

const setImage = (project, index) => {
  scrollToImage(project, index);
};

const handleCarouselScroll = (event, project) => {
  const el = event.target;
  const index = Math.round(el.scrollLeft / el.clientWidth);

  currentImageIndex.value[project.type] = index;
};

const services = [
  {
    icon: "🧩",
    title: "Vue 后台管理系统",
    desc: "可开发数据看板、用户管理、订单管理、商品管理、角色权限、系统设置等后台模块。",
  },
  {
    icon: "📱",
    title: "uniapp 小程序",
    desc: "可开发预约、点单、门店展示、个人中心、订单列表、详情页等小程序页面。",
  },
  {
    icon: "🌐",
    title: "企业官网 / H5",
    desc: "可开发企业官网、落地页、活动页、品牌展示页，支持响应式适配。",
  },
  {
    icon: "🔌",
    title: "接口联调 / 改 Bug",
    desc: "可根据接口文档完成页面联调，也可以处理现有项目样式、交互和报错问题。",
  },
];

const projects = [
  {
    name: "SmartStore Admin 智慧门店后台管理系统",
    type: "admin",
    images: [adminDashboard, adminUser, adminOrder],
    tags: ["Vue3", "Element Plus", "Pinia", "后台管理"],
    demo: "https://smart-store-admin-git-main-xunpeis-projects.vercel.app", //这里填写你的 Vercel 演示地址
    repo: "https://github.com/xunpei/smart-store-admin", //这里填写你的 GitHub 或 Gitee 地址
    desc: "面向本地生活服务门店的后台管理系统，包含登录、数据看板、用户、商品、订单、预约、角色权限和系统设置等模块。",
    points: [
      "完整登录流程、路由守卫和退出登录",
      "用户、商品、订单、预约模块具备增删改查交互",
      "角色权限树、系统设置、分页、表单校验等真实后台细节",
    ],
  },
  {
    name: "PetCare Mini 萌宠预约小程序",
    type: "mini",
    images: [miniHome, miniService, miniBooking],
    tags: ["uniapp", "Vue3", "小程序", "预约系统"],
    demo: "",
    repo: "https://github.com/xunpei/pet-care-mini", //这里填写你的 GitHub 或 Gitee 地址
    desc: "面向宠物店和本地服务门店的预约小程序，包含首页、服务列表、服务详情、预约下单、我的预约、个人中心和门店信息。",
    points: [
      "完整的服务展示到预约下单业务流程",
      "手机号校验、时间限制、本地缓存模拟数据流转",
      "预约列表、详情、取消预约和个人中心统计同步",
    ],
  },
];

const skills = [
  "Vue3",
  "Vite",
  "JavaScript",
  "HTML5",
  "CSS3 / SCSS",
  "Element Plus",
  "Pinia",
  "Vue Router",
  "uniapp",
  "微信小程序",
  "接口联调",
  "响应式布局",
  "Git",
  "Vercel 部署",
];

const process = [
  {
    title: "沟通需求",
    desc: "先明确项目类型、页面数量、功能范围、是否已有设计图和接口。",
  },
  {
    title: "评估报价",
    desc: "根据功能复杂度、交付周期和是否需要联调，给出工期和报价。",
  },
  {
    title: "开发交付",
    desc: "按模块开发页面和交互，过程中可阶段性确认效果。",
  },
  {
    title: "验收维护",
    desc: "交付源码、运行说明和基础文档，可提供后续修改维护。",
  },
];

const prices = [
  {
    title: "页面修改 / Bug 修复",
    price: "¥300 起",
    desc: "适合现有项目样式调整、简单功能修改、报错处理。",
  },
  {
    title: "H5 / 企业官网",
    price: "¥800 起",
    desc: "适合企业展示页、活动页、落地页、响应式官网。",
  },
  {
    title: "小程序页面开发",
    price: "¥1500 起",
    desc: "适合门店展示、预约、列表、详情、个人中心等页面。",
  },
  {
    title: "后台管理系统",
    price: "¥3000 起",
    desc: "适合用户管理、订单管理、商品管理、数据看板等后台模块。",
  },
];
</script>

<style scoped>
.portfolio-page {
  min-height: 100vh;
  background:
    radial-gradient(
      circle at 12% 10%,
      rgba(37, 99, 235, 0.24),
      transparent 28%
    ),
    radial-gradient(
      circle at 88% 18%,
      rgba(124, 58, 237, 0.24),
      transparent 26%
    ),
    #070b18;
  color: #ffffff;
}

.nav {
  position: sticky;
  top: 0;
  z-index: 99;
  height: 72px;
  padding: 0 7vw;
  display: flex;
  align-items: center;
  justify-content: space-between;
  backdrop-filter: blur(18px);
  background: rgba(7, 11, 24, 0.72);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 800;
}

.brand-logo {
  width: 38px;
  height: 38px;
  border-radius: 14px;
  background: linear-gradient(135deg, #2563eb, #7c3aed);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 12px 28px rgba(37, 99, 235, 0.35);
}

.nav-links {
  display: flex;
  gap: 28px;
  color: #a7b0c0;
  font-size: 14px;
}

.nav-links a:hover {
  color: #ffffff;
}

.hero-section {
  position: relative;
  min-height: calc(100vh - 72px);
  padding: 90px 7vw 70px;
  display: grid;
  grid-template-columns: minmax(0, 1.05fr) minmax(420px, 0.95fr);
  gap: 54px;
  align-items: center;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  border-radius: 50%;
  filter: blur(4px);
  opacity: 0.8;
}

.hero-bg-one {
  width: 280px;
  height: 280px;
  left: -80px;
  bottom: 80px;
  background: rgba(37, 99, 235, 0.18);
}

.hero-bg-two {
  width: 260px;
  height: 260px;
  right: 10vw;
  top: 80px;
  background: rgba(124, 58, 237, 0.16);
}

.hero-content {
  position: relative;
  z-index: 2;
}

.tag {
  width: fit-content;
  padding: 10px 16px;
  border-radius: 999px;
  color: #bfdbfe;
  background: rgba(37, 99, 235, 0.14);
  border: 1px solid rgba(96, 165, 250, 0.28);
  font-size: 14px;
}

.hero-content h1 {
  margin: 24px 0 0;
  max-width: 760px;
  font-size: clamp(42px, 5.2vw, 76px);
  line-height: 1.08;
  letter-spacing: -2px;
}

.hero-content h1 span {
  display: block;
  background: linear-gradient(135deg, #60a5fa, #c084fc);
  -webkit-background-clip: text;
  color: transparent;
}

.hero-content p {
  max-width: 680px;
  margin: 24px 0 0;
  color: #a7b0c0;
  font-size: 18px;
  line-height: 1.8;
}

.hero-actions {
  margin-top: 34px;
  display: flex;
  gap: 16px;
}

.primary-btn,
.ghost-btn,
.small-primary,
.small-ghost {
  border-radius: 999px;
  font-weight: 800;
  transition: 0.2s;
}

.primary-btn {
  padding: 15px 24px;
  background: linear-gradient(135deg, #2563eb, #7c3aed);
  box-shadow: 0 18px 36px rgba(37, 99, 235, 0.28);
}

.ghost-btn {
  padding: 14px 24px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #dbeafe;
}

.primary-btn:hover,
.ghost-btn:hover,
.small-primary:hover,
.small-ghost:hover {
  transform: translateY(-2px);
}

.hero-stats {
  margin-top: 46px;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 150px));
  gap: 18px;
}

.hero-stats div {
  padding: 18px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.09);
}

.hero-stats strong {
  display: block;
  font-size: 24px;
}

.hero-stats span {
  display: block;
  margin-top: 6px;
  color: #94a3b8;
  font-size: 13px;
}

.hero-card {
  position: relative;
  z-index: 2;
  border-radius: 30px;
  padding: 18px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 30px 90px rgba(0, 0, 0, 0.34);
  backdrop-filter: blur(18px);
}

.browser-bar {
  height: 38px;
  display: flex;
  align-items: center;
  gap: 8px;
  padding-left: 8px;
}

.browser-bar i {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  background: #475569;
}

.hero-project-shot {
  border-radius: 22px;
  overflow: hidden;
  background: #0f172a;
}

.hero-project-shot img {
  display: block;
  width: 100%;
  height: 430px;
  object-fit: cover;
  object-position: top left;
}

.section {
  padding: 92px 7vw;
}

.section-head {
  max-width: 720px;
  margin-bottom: 38px;
}

.section-head span,
.contact-card span {
  color: #60a5fa;
  font-weight: 900;
  letter-spacing: 1px;
  text-transform: uppercase;
  font-size: 13px;
}

.section-head h2,
.contact-card h2 {
  margin: 10px 0 0;
  font-size: clamp(32px, 4vw, 48px);
  letter-spacing: -1px;
}

.section-head p,
.contact-card p {
  margin: 14px 0 0;
  color: #94a3b8;
  line-height: 1.8;
  font-size: 16px;
}

.service-grid,
.price-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.glass-card {
  background: rgba(255, 255, 255, 0.065);
  border: 1px solid rgba(255, 255, 255, 0.105);
  box-shadow: 0 24px 70px rgba(0, 0, 0, 0.22);
  backdrop-filter: blur(16px);
}

.service-card {
  padding: 26px;
  border-radius: 26px;
}

.icon {
  width: 54px;
  height: 54px;
  border-radius: 18px;
  background: rgba(37, 99, 235, 0.16);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 26px;
}

.service-card h3,
.process-card h3,
.price-card h3 {
  margin: 20px 0 0;
  font-size: 20px;
}

.service-card p,
.process-card p,
.price-card p {
  color: #94a3b8;
  line-height: 1.7;
  font-size: 15px;
}

.project-list {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.project-card {
  border-radius: 30px;
  overflow: hidden;
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
}

.project-cover {
  min-height: 380px;
  padding: 34px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.project-cover.admin {
  background: linear-gradient(
    135deg,
    rgba(37, 99, 235, 0.32),
    rgba(124, 58, 237, 0.26)
  );
}

.project-cover.mini {
  background: linear-gradient(
    135deg,
    rgba(249, 115, 22, 0.3),
    rgba(251, 191, 36, 0.22)
  );
}

.carousel-btn:hover {
  background: rgba(37, 99, 235, 0.78);
  transform: translateY(-50%) scale(1.06);
}

.project-carousel {
  position: relative;
  width: 100%;
  max-width: 540px;
}

.project-scroll {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  border-radius: 24px;
  box-shadow: 0 26px 80px rgba(0, 0, 0, 0.28);
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.project-scroll::-webkit-scrollbar {
  display: none;
}

.project-image-wrap {
  flex: 0 0 100%;
  scroll-snap-align: center;
  overflow: hidden;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.16);
}

.project-image-wrap img {
  display: block;
  width: 100%;
  height: 320px;
  object-fit: cover;
  object-position: top left;
  user-select: none;
  -webkit-user-drag: none;
}

.project-cover.mini .project-carousel {
  max-width: 280px;
}

.project-cover.mini .project-image-wrap img {
  height: 540px;
  object-fit: cover;
  object-position: top center;
}

.carousel-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 34px;
  height: 54px;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 999px;
  cursor: pointer;
  color: #ffffff;
  font-size: 26px;
  line-height: 1;
  background: rgba(15, 23, 42, 0.38);
  backdrop-filter: blur(14px);
  transition: 0.2s;
}

.carousel-btn:hover {
  background: rgba(37, 99, 235, 0.78);
  transform: translateY(-50%) scale(1.06);
}

.carousel-btn.prev {
  left: 12px;
}

.carousel-btn.next {
  right: 12px;
}

.carousel-dots {
  position: absolute;
  left: 50%;
  bottom: -26px;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
}

.carousel-dots span {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  cursor: pointer;
  background: rgba(255, 255, 255, 0.35);
  transition: 0.2s;
}

.carousel-dots span.active {
  width: 24px;
  background: #60a5fa;
}

.project-carousel:hover .carousel-btn {
  opacity: 1;
}

.carousel-btn.prev {
  left: 12px;
}

.carousel-btn.next {
  right: 12px;
}

.carousel-dots span {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  cursor: pointer;
  background: rgba(255, 255, 255, 0.35);
  transition: 0.2s;
}

.carousel-dots span.active {
  width: 24px;
  background: #60a5fa;
}

.project-cover.mini .project-image-wrap {
  max-width: 260px;
}

.project-cover.mini .project-image-wrap img {
  height: 520px;
  object-fit: cover;
}

.project-info {
  padding: 38px;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.project-tags span,
.skill-pill {
  padding: 8px 12px;
  border-radius: 999px;
  color: #bfdbfe;
  background: rgba(37, 99, 235, 0.16);
  border: 1px solid rgba(96, 165, 250, 0.2);
  font-size: 13px;
}

.project-info h3 {
  margin: 22px 0 0;
  font-size: 28px;
}

.project-info p {
  color: #94a3b8;
  line-height: 1.8;
}

.project-info ul {
  padding-left: 18px;
  color: #cbd5e1;
  line-height: 1.8;
}

.project-actions {
  display: flex;
  gap: 12px;
  margin-top: 26px;
}

.small-primary,
.small-ghost {
  padding: 11px 16px;
  font-size: 14px;
}

.small-primary {
  background: linear-gradient(135deg, #2563eb, #7c3aed);
}

.small-ghost {
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #dbeafe;
}

.skill-wrap {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
}

.skill-pill {
  font-weight: 800;
  color: #dbeafe;
  background: rgba(255, 255, 255, 0.06);
}

.process-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.process-card {
  padding: 26px;
  border-radius: 26px;
}

.process-card strong {
  color: #60a5fa;
  font-size: 24px;
}

.price-card {
  padding: 26px;
  border-radius: 26px;
}

.price-text {
  margin-top: 18px;
  font-size: 34px;
  font-weight: 900;
  background: linear-gradient(135deg, #60a5fa, #c084fc);
  -webkit-background-clip: text;
  color: transparent;
}

.contact-section {
  padding-bottom: 60px;
}

.contact-card {
  border-radius: 34px;
  padding: 46px;
  background:
    radial-gradient(
      circle at 82% 20%,
      rgba(255, 255, 255, 0.16),
      transparent 26%
    ),
    linear-gradient(135deg, rgba(37, 99, 235, 0.42), rgba(124, 58, 237, 0.34));
  border: 1px solid rgba(255, 255, 255, 0.14);
  display: grid;
  grid-template-columns: 1fr 420px;
  gap: 32px;
  align-items: center;
}

.contact-box {
  padding: 24px;
  border-radius: 24px;
  background: rgba(7, 11, 24, 0.36);
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.contact-box label {
  display: block;
  color: #bfdbfe;
  font-size: 13px;
  margin-bottom: 6px;
}

.contact-box strong {
  font-size: 16px;
}

.footer {
  padding: 26px 7vw 42px;
  display: flex;
  justify-content: space-between;
  color: #64748b;
  font-size: 14px;
}

@media (max-width: 1080px) {
  .hero-section,
  .project-card,
  .contact-card {
    grid-template-columns: 1fr;
  }

  .service-grid,
  .price-grid,
  .process-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .hero-card {
    max-width: 760px;
  }
}

@media (max-width: 720px) {
  .nav {
    padding: 0 20px;
  }

  .nav-links {
    display: none;
  }

  .hero-section {
    padding: 60px 20px;
  }

  .section {
    padding: 64px 20px;
  }

  .service-grid,
  .price-grid,
  .process-grid {
    grid-template-columns: 1fr;
  }

  .hero-stats {
    grid-template-columns: 1fr;
  }

  .project-cover {
    min-height: 280px;
    padding: 22px;
  }

  .project-info {
    padding: 26px;
  }

  .contact-card {
    padding: 28px;
  }

  .contact-box {
    width: 100%;
  }

  .footer {
    flex-direction: column;
    gap: 10px;
    padding: 24px 20px 36px;
  }

  .carousel-btn.prev {
    left: 10px;
  }

  .carousel-btn.next {
    right: 10px;
  }

  .hero-project-shot img {
    height: 260px;
  }

  .carousel-btn {
    display: none;
  }

  .carousel-dots {
    bottom: -24px;
  }
  .project-carousel {
    max-width: 100%;
  }

  .project-image-wrap img {
    height: 220px;
  }

  .project-cover.mini .project-carousel {
    max-width: 220px;
  }

  .project-cover.mini .project-image-wrap img {
    height: 430px;
  }
}
</style>
