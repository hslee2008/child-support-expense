<template>
  <div class="pa-3">
    <h1 class="text-center">관련 기관 및 자료</h1>

    <v-row>
      <!-- 면접교섭센터 -->
      <v-col cols="12" sm="6" md="4">
        <v-card
          href="https://mannam.scourt.go.kr/index.do"
          rel="noopener"
          target="_blank"
          rounded="lg"
        >
          <div class="d-flex align-center pa-3 ga-3">
            <v-avatar rounded="lg" size="48" color="teal-lighten-5">
              <v-icon color="teal-darken-2" size="30">
                mdi-account-child
              </v-icon>
            </v-avatar>

            <div class="flex-grow-1">
              <div class="text-subtitle-1 font-weight-bold">면접교섭센터</div>
              <div class="text-caption text-medium-emphasis">대한민국 법원</div>
            </div>

            <v-icon color="medium-emphasis" size="18"> mdi-open-in-new </v-icon>
          </div>

          <v-card-text class="pt-0 text-body-2">
            갈등을 줄이고 안정적으로 이행될 수 있도록 중립적 안전지대를 제공하는
            면접교섭센터입니다.
          </v-card-text>
        </v-card>
      </v-col>

      <!-- 유튜브 홍보 영상 -->
      <v-col cols="12" sm="6" md="4">
        <v-card
          href="https://www.youtube.com/watch?v=RiRtjrsgffc"
          rel="noopener"
          target="_blank"
          rounded="lg"
        >
          <div class="d-flex align-center pa-3 ga-3">
            <v-avatar rounded="lg" size="48" color="red-lighten-5">
              <v-icon color="red" size="30">mdi-youtube</v-icon>
            </v-avatar>

            <div class="flex-grow-1">
              <div class="text-subtitle-1 font-weight-bold">홍보 영상</div>
              <div class="text-caption text-medium-emphasis">YouTube</div>
            </div>

            <v-icon color="medium-emphasis" size="18"> mdi-open-in-new </v-icon>
          </div>

          <v-card-text class="pt-0 text-body-2">
            면접교섭센터의 역할과 이용 방법을 영상으로 확인할 수 있습니다.
          </v-card-text>
        </v-card>
      </v-col>

      <!-- 서울가정법원 -->
      <v-col cols="12" sm="6" md="4">
        <v-card
          href="https://slfamily.scourt.go.kr/main/new/Main.work"
          rel="noopener"
          target="_blank"
          rounded="lg"
        >
          <div class="d-flex align-center pa-3 ga-3">
            <v-avatar rounded="lg" size="48" color="blue-lighten-5">
              <v-icon color="blue-darken-2" size="30"> mdi-bank </v-icon>
            </v-avatar>

            <div class="flex-grow-1">
              <div class="text-subtitle-1 font-weight-bold">서울가정법원</div>
              <div class="text-caption text-medium-emphasis">대한민국 법원</div>
            </div>

            <v-icon color="medium-emphasis" size="18"> mdi-open-in-new </v-icon>
          </div>

          <v-card-text class="pt-0 text-body-2">
            가사·소년 사건 및 가족 관련 사법 서비스를 제공하는 법원입니다.
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </div>
</template>
