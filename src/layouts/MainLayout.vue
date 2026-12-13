<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
          @click="toggleLeftDrawer"
        />

        <q-toolbar-title>
          Little Home
        </q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-drawer
      v-model="leftDrawerOpen"
      show-if-above
      bordered
      class="bg-grey-1"
    >
      <q-list>
        <q-item-label
          header
          class="text-grey-8"
        >
          Navigation
        </q-item-label>

        <EssentialLink
          v-for="link in essentialLinks"
          :key="link.title"
          v-bind="link"
        />
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
import EssentialLink from '@/components/EssentialLink.vue'

defineOptions({
  name: 'MainLayout'
})

const essentialLinks = [
  {
    title: 'Welcome',
    icon: 'home',
    link: '/'
  },
  {
    title: 'Crypto',
    icon: 'lock_open',
    link: '/crypto'
  },
  {
    title: 'Math',
    icon: 'calculate',
    link: '/math'
  },
  {
    title: 'Theater',
    icon: 'account_balance',
    link: '/theater'
  },
  {
    title: 'Recipes',
    icon: 'restaurant',
    link: '/recipes'
  }
  // {
  //   title: 'Links',
  //   icon: 'link',
  //   link: '/links'
  // }
]

const leftDrawerOpen = ref(false)

function toggleLeftDrawer () {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
