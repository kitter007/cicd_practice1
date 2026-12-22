<script setup>
import { ref, computed } from 'vue'

const cats = ['ทั้งหมด', 'วัดและวัฒนธรรม', 'ธรรมชาติ', 'วิถีชุมชน']
const active = ref('ทั้งหมด')
const wave = [0, 1, 2, 3, 4, 3, 2, 1] // จังหวะขั้นบันไดของลายน้ำไหล

// ใส่รูปจริง: วางไฟล์ในโฟลเดอร์ public แล้วเพิ่ม img: '/ชื่อไฟล์.jpg'
const places = [
  { name: 'วัดภูมินทร์', area: 'อ.เมืองน่าน', cat: 'วัดและวัฒนธรรม', art: 'temple',
    text: 'ชมภาพจิตรกรรม “ปู่ม่านย่าม่าน” หรือภาพกระซิบรัก และพระประธานหันพระพักตร์ออกสี่ทิศ' },
  { name: 'วัดพระธาตุแช่แห้ง', area: 'อ.ภูเพียง', cat: 'วัดและวัฒนธรรม', art: 'chedi',
    text: 'พระธาตุสีทองคู่เมืองน่าน เป็นพระธาตุประจำปีเกิดของคนปีเถาะ' },
  { name: 'พิพิธภัณฑสถานแห่งชาติน่าน', area: 'อ.เมืองน่าน', cat: 'วัดและวัฒนธรรม', art: 'bloom',
    text: 'ถ่ายรูปใต้ซุ้มลีลาวดีหน้าหอคำเก่า บ้านของงาช้างดำคู่เมืองน่าน' },
  { name: 'ดอยเสมอดาว', area: 'อ.นาน้อย', cat: 'ธรรมชาติ', art: 'night',
    text: 'กางเต็นท์ดูดาว ตื่นเช้าชมทะเลหมอก ในอุทยานแห่งชาติศรีน่าน' },
  { name: 'บ่อเกลือสินเธาว์', area: 'อ.บ่อเกลือ', cat: 'วิถีชุมชน', art: 'salt',
    text: 'ดูการต้มเกลือจากบ่อน้ำเค็มบนภูเขา ภูมิปัญญาที่สืบต่อกันมาหลายร้อยปี' },
  { name: 'วัดภูเก็ต', area: 'อ.ปัว', cat: 'ธรรมชาติ', art: 'field',
    text: 'ระเบียงชมวิวเหนือทุ่งนาเขียว มองเห็นเทือกดอยภูคาเป็นฉากหลัง' }
]

const shown = computed(() =>
  active.value === 'ทั้งหมด' ? places : places.filter(p => p.cat === active.value)
)
</script>

<template>
  <header class="hero">
    <div class="wrap">
      <h1>น่าน</h1>
      <p class="lead">เมืองเก่าริมแม่น้ำ ดาวเต็มดอย และเกลือจากภูเขา</p>
      <p class="by">จัดทำโดย นายสุชัจจ์ รัตนวิเวธน์</p>
    </div>
  </header>

  <div class="lai" aria-hidden="true">
    <i v-for="n in 200" :key="n" :style="{ '--y': wave[n % wave.length] }"></i>
  </div>

  <main class="wrap">
    <h2>ที่เที่ยวที่ไม่ควรพลาด</h2>
    <div class="filters" role="group" aria-label="เลือกประเภทที่เที่ยว">
      <button v-for="c in cats" :key="c" type="button" :aria-pressed="active === c" @click="active = c">
        {{ c }}
      </button>
    </div>

    <div class="grid">
      <article v-for="p in shown" :key="p.name">
        <div class="art" :class="p.art" role="img" :aria-label="p.name"
             :style="p.img && { background: `url(${p.img}) center / cover` }"></div>
        <h3>{{ p.name }}</h3>
        <p class="area">{{ p.area }}</p>
        <p>{{ p.text }}</p>
      </article>
    </div>
  </main>

  <footer>จัดทำโดย นายสุชัจจ์ รัตนวิเวธน์</footer>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Anuphan:wght@300;500&family=Chonburi&display=swap');

:root {
  --indigo: #1d2747;
  --red: #a8323a;
  --gold: #e3a92b;
  --paper: #fbf7ee;
  --river: #2b6f8f;
  --leaf: #2f6b57;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body { background: var(--paper); color: var(--indigo); font: 300 1rem/1.75 'Anuphan', sans-serif; }
h1, h2, h3 { font-family: 'Chonburi', serif; font-weight: 400; }
.wrap { width: min(1080px, 100% - 40px); margin-inline: auto; }

/* ส่วนหัว */
.hero { position: relative; overflow: hidden; padding: 72px 0 40px; background: var(--indigo); color: var(--paper); }
.hero::after {
  content: ''; position: absolute; top: 48px; right: 8%;
  width: min(28vw, 260px); aspect-ratio: 1; border-radius: 50%; background: var(--gold);
  box-shadow: 0 0 0 22px #e3a92b33, 0 0 0 52px #e3a92b1a;
}
.hero .wrap { position: relative; z-index: 1; }
h1 { font-size: clamp(6rem, 22vw, 15rem); line-height: 1.2; }
.lead { font-size: clamp(1.1rem, 3vw, 1.6rem); }
.by { margin-top: 24px; color: var(--gold); font-weight: 500; }

/* ลายน้ำไหล ผ้าทอเมืองน่าน */
.lai { display: flex; height: 80px; overflow: hidden; background: var(--indigo); }
.lai i {
  flex: 0 0 14px;
  background: linear-gradient(var(--gold) 0 10px, var(--red) 0 24px, var(--paper) 0 29px, var(--river) 0 44px, #0000 0)
    0 calc(var(--y) * 9px) / 100% 44px no-repeat;
}

/* เนื้อหา */
main { padding: 56px 0 80px; }
h2 { font-size: clamp(1.7rem, 4vw, 2.5rem); }
.filters { display: flex; flex-wrap: wrap; gap: 10px; margin: 20px 0 48px; }
button {
  padding: 8px 20px; border: 2px solid var(--indigo); border-radius: 99px;
  background: transparent; color: var(--indigo);
  font: 500 0.95rem 'Anuphan', sans-serif; cursor: pointer;
}
button[aria-pressed='true'] { background: var(--indigo); color: var(--paper); }
button:focus-visible { outline: 3px solid var(--gold); outline-offset: 3px; }

.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 48px 32px; }
.art {
  height: 300px; margin-bottom: 20px;
  border-radius: 999px 999px 12px 12px;
  outline: 2px solid var(--gold); outline-offset: 7px;
  transition: transform 0.3s;
}
article:hover .art { transform: translateY(-8px); }
h3 { font-size: 1.3rem; line-height: 1.5; }
.area { color: var(--red); font-weight: 500; }
footer { padding: 32px 20px; background: var(--indigo); color: var(--paper); text-align: center; }

/* ภาพประกอบวาดด้วย CSS */
.temple {
  background:
    conic-gradient(from 135deg at 50% 0, var(--gold) 90deg, #0000 0) 50% 28% / 40% 16% no-repeat,
    conic-gradient(from 125deg at 50% 0, #f6d27a 110deg, #0000 0) 50% 46% / 66% 17% no-repeat,
    conic-gradient(from 120deg at 50% 0, var(--gold) 120deg, #0000 0) 50% 65% / 92% 18% no-repeat,
    linear-gradient(90deg, var(--paper) 0 42%, var(--indigo) 0 58%, var(--paper) 0) 50% 100% / 64% 30% no-repeat,
    var(--red);
}
.chedi {
  background:
    conic-gradient(from 165deg at 50% 0, var(--gold) 30deg, #0000 0) 50% 53% / 70% 68% no-repeat,
    linear-gradient(var(--gold) 0 0) 50% 91% / 52% 8% no-repeat,
    linear-gradient(#c9891a 0 0) 50% 100% / 68% 8% no-repeat,
    linear-gradient(var(--river), #bfe0d8);
}
.bloom {
  background:
    radial-gradient(ellipse 28% 52% at 50% 100%, #fce9a8 98%, #0000),
    radial-gradient(circle, var(--gold) 0 4px, var(--paper) 0 11px, #0000 12px) 0 0 / 58px 58px,
    radial-gradient(circle, var(--gold) 0 3px, var(--paper) 0 8px, #0000 9px) 29px 29px / 58px 58px,
    var(--leaf);
}
.night {
  background:
    radial-gradient(ellipse 85% 42% at 10% 100%, #34497a 98%, #0000),
    radial-gradient(ellipse 90% 30% at 90% 100%, #101a36 98%, #0000),
    radial-gradient(circle, #fff 0 1.5px, #0000 2px) 0 0 / 37px 43px,
    linear-gradient(#101a36, #5b5f99 60%, #f2a65a);
}
.salt {
  background:
    radial-gradient(ellipse 26% 20% at 28% 100%, #fff 98%, #0000),
    radial-gradient(ellipse 34% 32% at 68% 100%, #eef3f4 98%, #0000),
    conic-gradient(from 120deg at 50% 0, #b8863b 120deg, #0000 0) 50% 36% / 90% 25% no-repeat,
    repeating-linear-gradient(90deg, #7b4b31 0 26px, #65391f 26px 30px) bottom / 100% 48% no-repeat,
    linear-gradient(#9fc9cf, var(--paper));
}
.field {
  background:
    radial-gradient(circle at 68% 26%, #ffe08a 0 28px, #0000 29px),
    repeating-linear-gradient(168deg, #8fb04e 0 20px, #e0bd4c 20px 25px, var(--leaf) 25px 44px) bottom / 100% 48% no-repeat,
    radial-gradient(ellipse 80% 28% at 25% 54%, #46708a 98%, #0000),
    #bfe0d8;
}

@media (prefers-reduced-motion: reduce) {
  .art { transition: none; }
  article:hover .art { transform: none; }
}
</style>