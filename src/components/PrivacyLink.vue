<script setup>
const pdfUrl = `${import.meta.env.BASE_URL}privacy-policy.pdf`
</script>

<template>
  <a :href="pdfUrl" type="application/pdf" target="_blank" rel="noopener noreferrer" title="PDFを新しいタブで開く"><slot /></a>
</template>
