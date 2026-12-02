<script setup>
import { ArrowLeft } from 'lucide-vue-next'
import PageHeading from '../components/PageHeading.vue'
import { assets, teachers } from '../data.js'
</script>

<template>
  <PageHeading title="教師紹介" eyebrow="OUR TEACHERS" description="一人ひとりの学びと未来に寄り添う、教師たちをご紹介します。" />
  <section class="section"><div class="container teacher-details">
    <p class="image-note">※ 現在の写真はAI生成のイメージです。未掲載の氏名・経歴などは準備中です。</p>
    <article v-for="(teacher, i) in teachers" :key="teacher.role" class="teacher-detail">
      <div class="teacher-detail-portrait"><img :src="assets.teachers[i]" :alt="`${teacher.role}のイメージ（AI生成）`" width="786" height="620" loading="lazy" /><p class="teacher-role">{{ teacher.role }}</p></div>
      <div class="teacher-detail-copy"><p class="eyebrow">{{ String(i + 1).padStart(2, '0') }} / TEACHER PROFILE</p><h2>{{ teacher.name || '氏名：正式情報を掲載予定' }}</h2>
        <dl class="teacher-detail-facts"><div><dt>担当分野</dt><dd>{{ teacher.focus }}</dd></div><div><dt>経歴・資格</dt><dd class="preserve-lines">{{ teacher.biography || '正式情報を準備中です。' }}</dd></div><div><dt>皆さんへのメッセージ</dt><dd class="teacher-detail-message preserve-lines">{{ teacher.fullMessage || teacher.message }}</dd></div></dl>
      </div>
    </article>
    <RouterLink to="/about/teachers/" class="text-link"><ArrowLeft :size="16" />教師の紹介一覧に戻る</RouterLink>
  </div></section>
</template>
