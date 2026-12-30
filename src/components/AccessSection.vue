<script setup>
import { assets, school } from '../data.js'
const mapEmbedUrl = `https://maps.google.com/maps?q=${encodeURIComponent(school.address)}&z=17&output=embed&hl=ja`
const steps = [
  { title: '最寄り駅の出口', description: '［正式な出口番号と進行方向を掲載予定］' },
  { title: '駅前から学校のある通りへ', description: '［交差点・路辺の目印と道順を掲載予定］' },
  {
    title: '学校の入口に到着', description: '［建物名・入口・受付の場所を掲載予定］',
    alt: 'ニューホープ日本語学校の看板と正面入口', width: 1448, height: 1086, position: 'center bottom',
  },
]
</script>
<template>
  <section id="access" class="section pale-section">
    <div class="container"><p class="eyebrow">ACCESS</p><h2>学校までの道のり</h2><p class="section-intro">はじめての方にも、安心してお越しいただけるように。最寄り駅から学校までの道順をご案内します。</p>
      <div class="access-information"><div><h3>{{ school.name }}</h3><p class="school-english-name">{{ school.englishName }}</p><dl class="access-address"><div><dt>所在地</dt><dd>{{ school.address }}</dd></div><div v-for="station in school.stations" :key="station.station"><dt>{{ station.walk }}</dt><dd>{{ station.line }}「{{ station.station }}」</dd></div><div><dt>TEL</dt><dd><a :href="school.phoneHref">{{ school.phone }}</a></dd></div><div><dt>Email</dt><dd><a :href="`mailto:${school.email}`">{{ school.email }}</a></dd></div></dl></div>
        <div class="access-map"><iframe :src="mapEmbedUrl" :title="`${school.name}の所在地：${school.address}`" loading="lazy" referrerpolicy="no-referrer-when-downgrade" allowfullscreen></iframe></div>
      </div>
      <h3 class="route-heading">駅から学校まで｜写真で見るアクセス</h3>
      <div class="route-grid">
        <article v-for="(step, i) in steps" :key="step.title">
          <img :src="assets.route[i]" :alt="step.alt || `${step.title}の示意写真（実際の経路ではありません）`"
            loading="lazy" :width="step.width || 792" :height="step.height || 500" :style="{ objectPosition: step.position }" />
          <h4><span>{{ String(i + 1).padStart(2, '0') }}</span>{{ step.title }}</h4>
          <p>{{ step.description }}</p>
        </article>
      </div>
      <p class="image-note">※ 01・02の写真はイメージです。実際の駅出口・曲がり角の写真に差し替え予定です。</p>
    </div>
  </section>
</template>
