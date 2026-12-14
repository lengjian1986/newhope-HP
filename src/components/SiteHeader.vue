<script setup>
import { ref, watch, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'
import { Menu, X, ArrowUpRight, ChevronDown } from 'lucide-vue-next'
import { navigation, assets, school } from '../data.js'

const open = ref(false)
const expandedMenu = ref(null)
const dismissedDesktopMenu = ref(null)
function dismissDesktopMenu(to, event) {
  if (event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return
  event.currentTarget.blur()
  dismissedDesktopMenu.value = to
}
function toggleSubmenu(to) { expandedMenu.value = expandedMenu.value === to ? null : to }
const route = useRoute()
watch(() => route.fullPath, () => { open.value = false })
watch(open, (value) => { if (!value) expandedMenu.value = null; if (typeof document !== 'undefined') document.body.classList.toggle('menu-open', value) })
onUnmounted(() => { if (typeof document !== 'undefined') document.body.classList.remove('menu-open') })
function closeOnEscape(event) { if (event.key === 'Escape') open.value = false }
</script>

<template>
  <header class="site-header" @keydown="closeOnEscape">
    <div class="header-inner">
      <RouterLink to="/" class="brand brand-with-logo" aria-label="ニューホープ日本語学校 ホーム" @click="open = false">
        <img class="brand-symbol" :src="assets.logo" alt="" width="1920" height="1920" /><span class="brand-copy"><span class="brand-jp">ニューホープ日本語学校</span>
        <span class="brand-en">{{ school.englishName }}</span></span>
      </RouterLink>
      <nav class="desktop-nav" aria-label="メインナビゲーション">
        <div v-for="item in navigation" :key="item.to" class="nav-group" :class="{ 'submenu-dismissed': dismissedDesktopMenu === item.to }" @mouseenter="dismissedDesktopMenu = null" @focusin="dismissedDesktopMenu = null">
          <RouterLink :to="item.to">{{ item.label }}</RouterLink>
          <div v-if="item.children" class="nav-submenu"><RouterLink v-for="child in item.children" :key="child.to" :to="child.to" @click="dismissDesktopMenu(item.to, $event)">{{ child.label }}</RouterLink></div>
        </div>
      </nav>
      <RouterLink to="/contact/" class="header-contact">お問い合わせ <ArrowUpRight :size="14" /></RouterLink>
      <button class="menu-toggle" :aria-expanded="open" aria-controls="mobile-navigation" :aria-label="open ? 'メニューを閉じる' : 'メニューを開く'" @click="open = !open">
        <X v-if="open" :size="26" /><Menu v-else :size="26" />
      </button>
    </div>
    <nav v-if="open" id="mobile-navigation" class="mobile-nav" aria-label="モバイルナビゲーション">
      <RouterLink to="/">ホーム <span>→</span></RouterLink>
      <template v-for="(item, index) in navigation" :key="item.to">
        <template v-if="item.children">
          <div class="mobile-nav-parent"><RouterLink :to="item.to">{{ item.label }}</RouterLink><button class="submenu-toggle" :aria-expanded="expandedMenu === item.to" :aria-controls="`mobile-submenu-${index}`" :aria-label="`${item.label}のサブメニュー`" @click="toggleSubmenu(item.to)"><ChevronDown :size="20" aria-hidden="true" /></button></div>
          <div v-if="expandedMenu === item.to" :id="`mobile-submenu-${index}`" class="mobile-submenu"><RouterLink v-for="child in item.children" :key="child.to" :to="child.to">{{ child.label }}</RouterLink></div>
        </template>
        <RouterLink v-else :to="item.to">{{ item.label }} <span>→</span></RouterLink>
      </template>
      <RouterLink to="/contact/" class="button button-primary">お問い合わせ・資料請求 <ArrowUpRight :size="16" /></RouterLink>
    </nav>
  </header>
</template>
