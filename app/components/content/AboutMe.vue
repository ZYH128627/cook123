<script lang="ts" setup>
import { VueAboutMe } from 'vue-about-me'
import 'vue-about-me/style.css'

const color = useColorMode()
const isDark = computed(() => color.value === 'dark')

const copyright = {
  name: '食用手册',
  repo: 'YunYouJun/cook',
  color: '#0078E7',
  iconUrl: 'https://sponsors.yunyoujun.cn',
  author: '北京邮电大学谭超杰',
  authorUrl: 'https://www.bupt.edu.cn/',
}

const links = [
  {
    type: 'blog',
    label: '北京邮电大学',
    href: 'https://www.bupt.edu.cn/',
  },
  {
    type: 'mail',
    label: '联系开发者：谭超杰',
    href: 'mailto:example@bupt.edu.cn',
  },
]
</script>

<template>
  <VueAboutMe :is-dark="isDark" :copyright="copyright" :links="links" />
</template>
