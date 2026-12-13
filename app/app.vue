<template>
  <v-app>
    <v-main>
      <nuxt-page />
    </v-main>

    <v-bottom-navigation>
      <v-btn to="/">
        <v-icon>mdi-calculator</v-icon>

        <span>계산기</span>
      </v-btn>

      <v-btn to="/table">
        <v-icon>mdi-table</v-icon>

        <span>기준표</span>
      </v-btn>

      <v-btn to="/link">
        <v-icon>mdi-link</v-icon>

        <span>링크</span>
      </v-btn>
    </v-bottom-navigation>
  </v-app>
</template>
