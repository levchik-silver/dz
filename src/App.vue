<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const navLinks = ['Главная', 'Традиции', 'Подарки', 'Галерея', 'Пожелания']
const activeLink = ref('Главная')


const now = ref(new Date())
let timerId = null
onMounted(() => {
  timerId = setInterval(() => (now.value = new Date()), 1000)
})
onBeforeUnmount(() => clearInterval(timerId))

const diff = computed(() => {
  const target = new Date(2027, 0, 1, 0, 0, 0)
  let s = Math.max(0, Math.floor((target - now.value) / 1000))
  const days = Math.floor(s / 86400); s %= 86400
  const hours = Math.floor(s / 3600); s %= 3600
  const minutes = Math.floor(s / 60)
  const seconds = s % 60
  return [
    { value: days, label: 'Дней' },
    { value: hours, label: 'Часов' },
    { value: minutes, label: 'Минут' },
    { value: seconds, label: 'Секунд' },
  ].map(t => ({ ...t, value: String(t.value).padStart(2, '0') }))
})


const traditions = [
  {
    title: 'Украшение ёлки',
    text: 'Создаём атмосферу праздника',
   
    img: 'https://masterpiecer-images.s3.yandex.net/3993bccfb7a311efbc892652804b2160:1'
  },
  {
    title: 'Праздничный стол',
    text: 'Любимые блюда на Новый год',
   
    img: 'https://i.pinimg.com/originals/e2/ac/48/e2ac48d564f2ebef2e2378687dc60630.jpg?nii=t'
  },
  {
    title: 'Новогодние развлечения',
    text: 'Игры, фильмы и весёлые идеи',
   
    img: 'https://cdnn1.img.sputnik.tj/img/07e9/0c/0a/1073682135_414:0:2462:2048_1920x0_80_0_0_daae834689ffd5b1c8c314fe16f3870e.jpg'
  },
]

const gifts = [
  {
    title: 'Для дома',
    text: 'Уют и тепло',
   
    img: 'https://goods-photos.static1-sima-land.com/items/4379225/2/1600.jpg?v=1635148509'
  },
  {
    title: 'Гаджеты',
    text: 'Современные подарки',
    
    img: 'https://avatars.mds.yandex.net/get-mpic/12841286/2a000001967e4f4ee646592cce2191e3bb50/orig'
  },
  {
    title: 'Своими руками',
    text: 'Подарки с душой',
   
    img: 'https://ir.ozone.ru/s3/multimedia-p/6844233625.jpg'
  },
  {
    title: 'Для близких',
    text: 'Приятные сюрпризы',
    // Флакон духов и декор — как на макете
    img: 'https://ir.ozone.ru/s3/multimedia-m/c600/6236304814.jpg'
  },
]

const gallery = [
  'https://i.pinimg.com/originals/7d/78/9e/7d789e1149c81d4d1ca0e2efcb5d560e.jpg?nii=t',
  'https://i.pinimg.com/originals/5e/30/00/5e30002d9d3d4a2d819c10eee793ed49.jpg',
  'https://i.pinimg.com/474x/8b/b5/ea/8bb5ea750bcfc32a1412b862d2dc4d66.jpg?nii=t',
  'https://i.pinimg.com/736x/70/98/a4/7098a43cb22746d5cc390c04121c202e.jpg',
  'https://i.pinimg.com/originals/02/d5/00/02d50099379ead47f9151bb475148e50.jpg?nii=t',
  'https://i.pinimg.com/originals/22/c5/fe/22c5fef67c95b73cebf46bc55f043e51.jpg?nii=t',
  'https://i.pinimg.com/originals/3e/e2/9a/3ee29acfb530a751736414291729524e.jpg?nii=t',
  'https://avatars.mds.yandex.net/i?id=a98f2b73d78c60fa595c10e0dbf99250_l-4405396-images-thumbs&n=13',
  'https://i.pinimg.com/736x/e1/b2/82/e1b2821889b86822974f2f6e02b538f7.jpg',
  'https://i.pinimg.com/736x/7f/1e/0a/7f1e0a57a7f00ccf7822082615cdd0f4.jpg',
]
const galleryStart = ref(0)
const visibleCount = 5
const pages = computed(() => Math.max(1, gallery.length - visibleCount + 1))
const visibleGallery = computed(() => {
  const visibleGallery = computed(() => {
  const out = []
  for (let i = 0; i < visibleCount; i++) out.push(gallery[(galleryStart.value + i) % gallery.length])
  return out
})
})
const move = dir => {
  galleryStart.value = (galleryStart.value + dir + pages.value) % pages.value
}


const wishes = [
  'Пусть 2027 год принесёт яркие события, счастье и исполнение самых заветных желаний!',
  'Желаю, чтобы каждый день нового года был наполнен теплом, улыбками близких и удачей!',
  'Пусть в новом году всё задуманное сбудется, а дом всегда будет полон уюта и смеха!',
  'Здоровья, вдохновения и смелых мечтаний! Новый год — время новых возможностей!',
  'Желаю, чтобы 2027 стал годом, когда всё сложилось именно так, как вы хотите!',
  'Пусть все твои планы и цели реализуются легко и успешно.',
  'В 2027 году пусть твои близкие всегда будут рядом и поддерживают во всех начинаниях.',
  'Желаю, чтобы в твоей жизни было больше ярких моментов и незабываемых впечатлений.',
  'Желаю, чтобы 2027 год стал годом новых открытий и достижений!',
  'Пусть каждый день будет наполнен радостью и позитивом.'
]
const wish = ref(wishes)
const newWish = () => {
  wish.value = wishes[Math.floor(Math.random() * wishes.length)]
}


const goTo = id => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="page">

    <header class="header">
      <div class="container header-inner">
        <a class="logo" href="#" @click.prevent="goTo('hero')">
          <span class="logo-icon">🎄</span> Новый год
        </a>
        <nav class="nav">
          <a
            v-for="link in navLinks"
            :key="link"
            href="#"
            :class="{ active: activeLink === link }"
            @click.prevent="activeLink = link; goTo(link.toLowerCase())"
          >{{ link }}</a>
        </nav>
        <div class="header-actions">
          <button class="icon-btn" aria-label="Поиск">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
          </button>
          <button class="btn-gift">🎁 Подарки</button>
        </div>
      </div>
    </header>


    <section id="главная" class="hero">
      <div class="container hero-content">
        <p class="hero-eyebrow"><span class="line"></span> С НАСТУПАЮЩИМ!</p>
        <h1 class="hero-title">Новый год —
время новых
возможностей</h1>
        <p class="hero-text">Пусть 2027 год принесёт яркие события,
счастье, успех и исполнение желаний!</p>
        <div class="hero-buttons">
          <button class="btn-red" @click="goTo('пожелания')">Загадать желание →</button>
        </div>
      </div>
    </section>


    <section class="countdown" :style="{ backgroundImage: `url(\${gallery})` }">
      <div class="countdown-overlay">
        <div class="container">
          <h2 class="countdown-title">До Нового года 2027 осталось</h2>
          <div class="countdown-row">
            <span class="flake">❄</span>
            <div v-for="t in diff" :key="t.label" class="time-box">
              <div class="time-value">{{ t.value }}</div>
              <div class="time-label">{{ t.label }}</div>
            </div>
            <span class="flake">❄</span>
          </div>
        </div>
      </div>
    </section>

    <section id="традиции" class="section container">
      <h2 class="section-title">Новогодние традиции</h2>
      <p class="section-sub">Идеи, которые создают праздничное настроение</p>
      <div class="cards-3">
        <article v-for="t in traditions" :key="t.title" class="card dark">
          <img :src="t.img" :alt="t.title" loading="lazy">
          <div class="card-overlay">
            <div>
              <h3>{{ t.title }}</h3>
              <p>{{ t.text }}</p>
            </div>
            <span class="arrow">→</span>
          </div>
        </article>
      </div>
    </section>


    <section id="подарки" class="section container">
      <h2 class="section-title">Идеи подарков</h2>
      <p class="section-sub">Подборка универсальных подарков для родных и друзей</p>
      <div class="cards-4">
        <article v-for="g in gifts" :key="g.title" class="card light">
          <img :src="g.img" :alt="g.title" loading="lazy">
          <div class="card-body">
            <div>
              <h3>{{ g.title }}</h3>
              <p>{{ g.text }}</p>
            </div>
            <span class="arrow">→</span>
          </div>
        </article>
      </div>
    </section>


    <section id="галерея" class="section container">
      <h2 class="section-title">Зимняя галерея</h2>
      <p class="section-sub">Атмосферные кадры зимы и новогоднего настроения</p>
      <div class="gallery">
        <button class="gal-btn" aria-label="Назад" @click="move(-1)">‹</button>
        <div class="gallery-track">
          <img v-for="(src, i) in visibleGallery" :key="src + i" :src="src" alt="Зимний кадр" loading="lazy">
        </div>
        <button class="gal-btn" aria-label="Вперёд" @click="move(1)">›</button>
      </div>
      <div class="dots">
        <span v-for="p in pages" :key="p" class="dot" :class="{ on: p - 1 === galleryStart }" />
      </div>
    </section>


    <section id="пожелания" class="section container">
      <div class="wish-banner">
        <img class="wish-img" src="https://avatars.mds.yandex.net/i?id=99e2e6b3f378fe5e361d2d86ce7affb1_l-16455430-images-thumbs&n=13" alt="Подарок">
        <div class="wish-content">
          <h2>Новогоднее пожелание</h2>
          <p class="wish-sub">Получи своё уникальное пожелание на 2027 год</p>
          <p class="wish-text">{{ wish }}</p>
          <button class="btn-white" @click="newWish">✨ Сгенерировать пожелание</button>
        </div>
        <span class="wish-flake big">❄</span>
        <span class="wish-flake small">❄</span>
      </div>
    </section>


    <footer class="footer">
      <div class="container footer-grid">
        <div>
          <p class="logo footer-logo"><span class="logo-icon">🎄</span> Новый год</p>
          <p class="footer-text">Тематический сайт о празднике,
 традициях и новогоднем настроении.</p>
        </div>
        <div>
          <h4>Навигация</h4>
          <a v-for="l in ['Главная', 'Традиции', 'Подарки']" :key="l" href="#" @click.prevent="goTo(l.toLowerCase())">{{ l }}</a>
        </div>
        <div>
          <h4>Разделы</h4>
          <a v-for="l in ['Галерея', 'Пожелания', 'О проекте']" :key="l" href="#" @click.prevent="goTo(l.toLowerCase())">{{ l }}</a>
        </div>
        <div>
          <h4>Мы в соцсетях</h4>
          <div class="socials">
            <a href="#" aria-label="ВКонтакте">VK</a>
            <a href="#" aria-label="Telegram">✈</a>
            <a href="#" aria-label="YouTube">▶</a>
          </div>
        </div>
      </div>
      <div class="container footer-bottom">
        <span>© 2026 Новый год. Все права защищены.</span>
        <span>С наступающим 2027 годом! ❄</span>
      </div>
    </footer>
  </div>
</template>

<style scoped>

* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Segoe UI', Roboto, Arial, sans-serif; }
img { display: block; width: 100%; height: 100%; object-fit: cover; }
button { font: inherit; cursor: pointer; border: none; }
a { text-decoration: none; color: inherit; }
.container { max-width: 1180px; margin: 0 auto; padding: 0 20px; }
.page { color: #22262b; background: #f5f5f2; }


.header { position: sticky; top: 0; z-index: 50; background: #1d1f24; color: #fff; }
.header-inner { display: flex; align-items: center; justify-content: space-between; height: 60px; }
.logo { font-size: 18px; font-weight: 700; display: flex; align-items: center; gap: 8px; }
.nav { display: flex; gap: 28px; }
.nav a { font-size: 14px; color: #cfd2d8; padding: 6px 0; border-bottom: 2px solid transparent; transition: .2s; }
.nav a:hover, .nav a.active { color: #fff; border-color: #c22a3a; }
.header-actions { display: flex; align-items: center; gap: 12px; }
.icon-btn { background: none; color: #fff; display: grid; place-items: center; padding: 6px; }
.btn-gift { background: #b8243a; color: #fff; font-size: 14px; padding: 9px 18px; border-radius: 8px; transition: .2s; }
.btn-gift:hover { background: #d33149; }


.hero {
  min-height: 440px; display: flex; align-items: center;
  background:
    linear-gradient(90deg, rgba(18,24,34,.88) 0%, rgba(18,24,34,.55) 45%, rgba(18,24,34,.15) 100%),
    url('https://i.pinimg.com/originals/d1/fe/77/d1fe7719ebdc8e0743918e954ba85fea.jpg') center/cover;
  color: #fff;
}
.hero-content { padding: 70px 20px; }
.hero-eyebrow { display: flex; align-items: center; gap: 12px; font-size: 12px; letter-spacing: 2px; color: #e3b7bd; margin-bottom: 18px; }
.hero-eyebrow .line { width: 44px; height: 2px; background: #c22a3a; }
.hero-title { font-size: 44px; line-height: 1.15; margin-bottom: 18px; }
.hero-text { color: #cfd2d8; margin-bottom: 28px; line-height: 1.6; }
.hero-buttons { display: flex; gap: 14px; flex-wrap: wrap; }
.btn-red { background: #b8243a; color: #fff; padding: 13px 26px; border-radius: 8px; font-size: 15px; transition: .2s; }
.btn-red:hover { background: #d33149; }
.btn-outline { background: rgba(255,255,255,.08); color: #fff; padding: 13px 26px; border-radius: 8px; font-size: 15px; border: 1px solid rgba(255,255,255,.35); transition: .2s; }
.btn-outline:hover { background: rgba(255,255,255,.18); }


.countdown { background: url('https://images.unsplash.com/photo-1481444984036-c45a43b59b3a?w=1600&q=80') center/cover; }
.countdown-overlay { background: rgba(238,242,246,.88); padding: 42px 0 50px; }
.countdown-title { text-align: center; font-size: 26px; margin-bottom: 26px; font-family: Georgia, 'Times New Roman', serif; }
.countdown-row { display: flex; justify-content: center; align-items: center; gap: 22px; flex-wrap: wrap; }
.flake { color: #c22a3a; font-size: 20px; }
.time-box { background: rgba(255,255,255,.85); border-radius: 12px; padding: 18px 28px; text-align: center; min-width: 96px; box-shadow: 0 4px 14px rgba(30,40,60,.08); }
.time-value { font-family: Georgia, serif; font-size: 34px; font-weight: 700; color: #b8243a; }
.time-label { font-size: 13px; color: #6b7077; margin-top: 4px; }


.section { padding: 52px 20px 20px; }
.section-title { text-align: center; font-family: Georgia, serif; font-size: 30px; margin-bottom: 6px; }
.section-sub { text-align: center; color: #6b7077; margin-bottom: 30px; font-size: 15px; }


.cards-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
.cards-4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; }
.card { border-radius: 14px; overflow: hidden; position: relative; min-height: 220px; transition: transform .25s, box-shadow .25s; }
.card:hover { transform: translateY(-4px); box-shadow: 0 12px 26px rgba(20,25,35,.18); }
.card.dark::after { content: ''; position: absolute; inset: 0; background: linear-gradient(180deg, transparent 30%, rgba(10,14,20,.85)); }
.card-overlay, .card-body { position: absolute; left: 0; right: 0; bottom: 0; display: flex; justify-content: space-between; align-items: flex-end; padding: 16px; z-index: 1; }
.card.dark h3, .card.dark p { color: #fff; }
.card.dark h3 { font-size: 18px; margin-bottom: 4px; }
.card.dark p, .card-body p { font-size: 13px; color: #6b7077; }
.card-body h3 { font-size: 16px; margin-bottom: 4px; }
.arrow { width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center; flex-shrink: 0; transition: .2s; }
.card.dark .arrow { border: 1px solid rgba(255,255,255,.6); color: #fff; }
.card.light { background: #fff; box-shadow: 0 4px 14px rgba(30,40,60,.08); }
.card.light .arrow { border: 1px solid #d6d9de; color: #444; }
.card.light:hover .arrow, .card.dark:hover .arrow { background: #b8243a; border-color: #b8243a; color: #fff; }
.card.light img { height: 170px; }
.card-body { position: static; padding: 14px 16px; }


.gallery { display: flex; align-items: center; gap: 12px; }
.gallery-track { display: grid; grid-template-columns: repeat(5, 1fr); gap: 14px; flex: 1; }
.gallery-track img { height: 170px; border-radius: 12px; transition: transform .25s; }
.gallery-track img:hover {

transform: scale(1.03); }
.gal-btn { width: 38px; height: 38px; border-radius: 50%; background: #fff; color: #444; border: 1px solid #dfe2e6; font-size: 20px; flex-shrink: 0; transition: .2s; }
.gal-btn:hover { background: #b8243a; color: #fff; border-color: #b8243a; }
.dots { display: flex; justify-content: center; gap: 8px; margin-top: 20px; }
.dot { width: 8px; height: 8px; border-radius: 50%; background: #cfd2d8; }
.dot.on { background: #b8243a; }


.wish-banner { position: relative; border-radius: 18px; overflow: hidden; background: linear-gradient(100deg, #7a1220, #b8243a); color: #fff; display: flex; align-items: center; min-height: 230px; padding-left: 40%; }
.wish-img { position: absolute; left: 0; top: 0; bottom: 0; width: 40%; object-fit: cover; -webkit-mask-image: linear-gradient(90deg, #000 70%, transparent); mask-image: linear-gradient(90deg, #000 70%, transparent); }
.wish-content { position: relative; z-index: 1; padding: 34px; max-width: 520px; }
.wish-content h2 { font-family: Georgia, serif; font-size: 28px; margin-bottom: 6px; }
.wish-sub { color: #f2d4d8; margin-bottom: 12px; }
.wish-text { margin-bottom: 20px; font-size: 15px; line-height: 1.5; min-height: 44px; }
.btn-white { background: #fff; color: #7a1220; font-weight: 600; padding: 12px 24px; border-radius: 8px; font-size: 15px; transition: .2s; }
.btn-white:hover { background: #f6e7e9; }
.wish-flake { position: absolute; color: rgba(255,255,255,.35); }
.wish-flake.big { right: 40px; top: 30px; font-size: 56px; }
.wish-flake.small { right: 120px; bottom: 30px; font-size: 28px; }


.footer { background: #1d1f24; color: #cfd2d8; margin-top: 50px; }
.footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 30px; padding: 44px 20px; }
.footer-logo { color: #fff; margin-bottom: 12px; }
.footer-text { font-size: 14px; line-height: 1.6; }
.footer h4 { color: #fff; font-size: 14px; margin-bottom: 14px; }
.footer a { display: block; font-size: 14px; margin-bottom: 10px; transition: .2s; }
.footer a:hover { color: #fff; }
.socials { display: flex; gap: 10px; }
.socials a { width: 36px; height: 36px; border-radius: 50%; background: #2c2f36; display: grid !important; place-items: center; margin: 0; font-size: 13px; }
.socials a:hover { background: #b8243a; }
.footer-bottom { display: flex; justify-content: space-between; gap: 16px; flex-wrap: wrap; padding: 18px 20px; border-top: 1px solid #2c2f36; font-size: 13px; color: #8b9098; }


</style>