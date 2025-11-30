<script setup lang="ts">
import { links } from '~/constants'
</script>

<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/my" />
        </ion-buttons>
        <ion-title>开发者信息</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <ion-list :inset="true">
        <ion-item lines="none">
          <div slot="start" class="inline-flex" i-ri-user-line />
          <ion-label>
            <h2>开发者</h2>
            <p>北京邮电大学谭超杰</p>
          </ion-label>
        </ion-item>

        <ion-item :href="links.yyj.blog" target="_blank">
          <div slot="start" class="inline-flex" i-ri-building-line />
          <ion-label>北京邮电大学</ion-label>
          <ion-text class="inline-flex items-center justify-center">
            <span class="inline-flex">https://www.bupt.edu.cn/</span>
          </ion-text>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>
