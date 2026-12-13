<template>
  <v-img lazy-src="/table/table-1.png" src="/table/table-1.png">
    <template v-slot:placeholder>
      <v-row class="fill-height align-center justify-center">
        <v-progress-circular
          color="grey-lighten-5"
          indeterminate
        ></v-progress-circular>
      </v-row>
    </template>
  </v-img>

  <v-img lazy-src="/table/table-1.png" src="/table/table-2.png">
    <template v-slot:placeholder>
      <v-row class="fill-height align-center justify-center">
        <v-progress-circular
          color="grey-lighten-5"
          indeterminate
        ></v-progress-circular>
      </v-row>
    </template>
  </v-img>
</template>
