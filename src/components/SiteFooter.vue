<script setup>
import PrivacyLink from './PrivacyLink.vue'
import { ArrowRight, ArrowUp } from 'lucide-vue-next'
import { navigation, school, assets } from '../data.js'
</script>

<template>
  <footer class="site-footer">
    <div class="container footer-inner">
      <div class="footer-heading">
        <RouterLink to="/" class="brand footer-brand" aria-label="ニューホープ日本語学校 ホーム"><img class="footer-logo" :src="assets.logoFull" alt="NEW HOPE JAPANESE LANGUAGE SCHOOL — Learn Japanese, Build Your Future" width="1212" height="1297" loading="lazy" /></RouterLink>
        <a class="back-to-top" href="#main" aria-label="ページの先頭へ"><ArrowUp :size="19" /></a>
      </div>
      <address class="footer-address"><span>{{ school.address }}</span><a :href="school.phoneHref">TEL {{ school.phone }}</a><a :href="`mailto:${school.email}`">{{ school.email }}</a></address>
      <p>受付時間：{{ school.receptionHours }} ／ 定休日：{{ school.closedDays }}</p>
      <nav aria-label="フッターナビゲーション" class="footer-nav">
        <RouterLink v-for="item in navigation" :key="item.to" :to="item.to">{{ item.label }}</RouterLink>
        <RouterLink to="/about/teachers/">教師紹介</RouterLink><RouterLink to="/about/access/">アクセス</RouterLink>
      </nav>
      <RouterLink class="button button-primary footer-cta" to="/contact/">お問い合わせ・資料請求 <ArrowRight :size="16" /></RouterLink>
      <div class="footer-bottom"><PrivacyLink>プライバシーポリシー</PrivacyLink><small>© {{ school.englishName }}</small></div>
    </div>
  </footer>
</template>
