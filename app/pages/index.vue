<script setup>
import { computed, ref } from "vue";
import { table, ageKey, getIncomeKey } from "../data/child-support-expense";

const today = new Date();

const todayMinus19 = new Date(
  today.getFullYear() - 19,
  today.getMonth(),
  today.getDate(),
);

const birthDate = ref(today);

const parentIncome = ref({
  father: null,
  mother: null,
});

const fatherIncome = computed(() => Number(parentIncome.value.father) || 0);
const motherIncome = computed(() => Number(parentIncome.value.mother) || 0);

const parentIncomeTotal = computed(
  () => fatherIncome.value + motherIncome.value,
);

const calculateAge = (birthday) => {
  let age = today.getFullYear() - birthday.getFullYear();

  if (
    today.getMonth() < birthday.getMonth() ||
    (today.getMonth() === birthday.getMonth() &&
      today.getDate() < birthday.getDate())
  ) {
    age--;
  }

  return age;
};

const age = computed(() => calculateAge(birthDate.value));

const monthLeftTill19 = computed(() => {
  const endDate = new Date(
    birthDate.value.getFullYear() + 19,
    birthDate.value.getMonth(),
    birthDate.value.getDate(),
  );

  let months = (endDate.getFullYear() - today.getFullYear()) * 12;
  months += endDate.getMonth() - today.getMonth();
  months += (endDate.getDate() - today.getDate()) / 30;

  return Math.max(0, Number(months.toFixed(2)));
});

const resultIncome = computed(() => {
  const ageGroup = ageKey[age.value];
  const incomeKey = getIncomeKey(parentIncomeTotal.value);

  if (!ageGroup || !table[ageGroup]) return 0;

  return Number(table[ageGroup][incomeKey]?.replaceAll(",", "")) || 0;
});

const daddy = computed(() => {
  if (!resultIncome.value || !parentIncomeTotal.value) return 0;

  return resultIncome.value * (fatherIncome.value / parentIncomeTotal.value);
});

const mommy = computed(() => {
  if (!resultIncome.value || !parentIncomeTotal.value) return 0;

  return resultIncome.value * (motherIncome.value / parentIncomeTotal.value);
});

const hasIncome = computed(
  () =>
    parentIncome.value.father !== null &&
    parentIncome.value.mother !== null &&
    parentIncomeTotal.value > 0,
);

const fatherIncomeRatio = computed(() =>
  parentIncomeTotal.value
    ? (fatherIncome.value / parentIncomeTotal.value) * 100
    : 0,
);

const motherIncomeRatio = computed(() =>
  parentIncomeTotal.value
    ? (motherIncome.value / parentIncomeTotal.value) * 100
    : 0,
);

const fatherShareRatio = computed(() =>
  resultIncome.value ? (daddy.value / resultIncome.value) * 100 : 0,
);

const motherShareRatio = computed(() =>
  resultIncome.value ? (mommy.value / resultIncome.value) * 100 : 0,
);

const totalCost = computed(() => resultIncome.value * monthLeftTill19.value);
const fatherTotal = computed(() => daddy.value * monthLeftTill19.value);
const motherTotal = computed(() => mommy.value * monthLeftTill19.value);

const toReadableMoney = (money) =>
  `${Math.round(Number(money) || 0).toLocaleString("ko-KR")}원`;

const toManWon = (money) =>
  `${Math.round(Number(money) || 0).toLocaleString("ko-KR")}만 원`;

const toApproxManWon = (money) =>
  `약 ${Math.round((Number(money) || 0) / 10000).toLocaleString("ko-KR")}만 원`;

const Event = (name) => {
  if (typeof window !== "undefined" && typeof window.gtag === "function") {
    window.gtag("event", name);
  }
};
</script>

<template>
  <v-container class="py-8 py-md-12">
    <!-- Header -->
    <div class="text-center mb-8">
      <div class="d-flex flex-column align-center">
        <h1 class="text-h5 text-md-h4 font-weight-bold">자녀 양육비 계산기</h1>
      </div>
    </div>

    <!-- Input -->
    <v-card rounded="xl" border flat class="mb-6">
      <v-card-text class="pa-5 pa-md-7">
        <div class="d-flex align-center ga-3 mb-6">
          <v-avatar color="primary" variant="tonal" rounded="lg">
            <v-icon icon="mdi-tune-variant" />
          </v-avatar>

          <div>
            <div class="text-h6 font-weight-bold">계산 정보</div>
            <div class="text-caption text-medium-emphasis">
              자녀와 부모의 소득 정보를 입력하세요.
            </div>
          </div>
        </div>

        <v-row>
          <!-- Birth date -->
          <v-col cols="12">
            <div class="text-subtitle-2 font-weight-bold mb-2">
              자녀 생년월일
            </div>

            <v-date-input
              v-model="birthDate"
              label="생년월일"
              prepend-icon=""
              prepend-inner-icon="mdi-calendar"
              variant="outlined"
              density="comfortable"
              rounded="lg"
              :min="todayMinus19"
              :max="today"
              :allowed-dates="(date) => date <= today && date >= todayMinus19"
              hide-details
              @update:model-value="Event('자녀 생년월일 수정')"
            />

            <div class="d-flex flex-wrap ga-2 mt-3">
              <v-chip size="small" color="primary" variant="tonal">
                만 {{ age }}세
              </v-chip>

              <v-chip size="small" variant="tonal">
                만 19세까지 {{ monthLeftTill19 }}개월
              </v-chip>
            </div>
          </v-col>

          <v-col cols="12">
            <v-divider />
          </v-col>

          <!-- Parent income -->
          <v-col cols="12">
            <div class="d-flex justify-space-between align-center mb-3">
              <div class="text-subtitle-2 font-weight-bold">부모 월 소득</div>

              <span class="text-caption text-medium-emphasis">
                세전 · 만 원
              </span>
            </div>

            <v-row dense>
              <v-col cols="12" sm="6">
                <v-number-input
                  v-model="parentIncome.father"
                  label="부 월 소득"
                  placeholder="0"
                  suffix="만 원"
                  prepend-inner-icon="mdi-account-outline"
                  variant="outlined"
                  density="comfortable"
                  rounded="lg"
                  control-variant="hidden"
                  :min="0"
                  :precision="0"
                  hide-details
                  @update:model-value="Event('부 소득 수정')"
                />
              </v-col>

              <v-col cols="12" sm="6">
                <v-number-input
                  v-model="parentIncome.mother"
                  label="모 월 소득"
                  placeholder="0"
                  suffix="만 원"
                  prepend-inner-icon="mdi-account-outline"
                  variant="outlined"
                  density="comfortable"
                  rounded="lg"
                  control-variant="hidden"
                  :min="0"
                  :precision="0"
                  hide-details
                  @update:model-value="Event('모 소득 수정')"
                />
              </v-col>
            </v-row>

            <div class="text-caption text-medium-emphasis mt-3">
              근로·사업·임대소득, 이자수입, 연금 및 정부보조금 등을 합산한 월
              세전 순수입을 입력하세요.
            </div>
          </v-col>

          <!-- Total income -->
          <v-col cols="12">
            <v-card color="surface-variant" variant="tonal" rounded="lg">
              <v-card-text
                class="d-flex align-center justify-space-between py-4"
              >
                <div>
                  <div class="text-caption text-medium-emphasis">
                    부모 합산 월 소득
                  </div>

                  <div class="text-h5 font-weight-bold mt-1">
                    {{ toManWon(parentIncomeTotal) }}
                  </div>
                </div>

                <v-icon icon="mdi-wallet-outline" size="32" color="primary" />
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-card-text>
    </v-card>

    <!-- Results -->
    <template v-if="hasIncome">
      <v-card rounded="xl" border flat>
        <!-- Monthly total -->
        <v-card-text class="pa-5 pa-md-7">
          <div class="d-flex align-center ga-2 mb-4">
            <v-icon icon="mdi-calculator-variant-outline" color="primary" />

            <span class="text-body-2 font-weight-medium"> 월 예상 양육비 </span>
          </div>

          <div class="text-h3 text-md-h2 font-weight-bold mb-2">
            {{ toReadableMoney(resultIncome) }}
          </div>

          <div class="text-body-2 text-medium-emphasis">
            자녀 만 {{ age }}세 · 부모 합산 월 소득
            {{ toManWon(parentIncomeTotal) }} 기준
          </div>
        </v-card-text>

        <v-divider />

        <!-- Monthly parent distribution -->
        <v-card-text class="pa-5 pa-md-7">
          <div class="text-subtitle-1 font-weight-bold mb-5">
            부모별 월 부담액
          </div>

          <!-- Combined progress bar -->
          <div
            class="d-flex overflow-hidden rounded-pill mb-5"
            style="height: 12px"
          >
            <div
              class="bg-primary"
              :style="{ width: `${fatherShareRatio}%` }"
            />

            <div class="bg-error" :style="{ width: `${motherShareRatio}%` }" />
          </div>

          <!-- Father -->
          <div class="mb-5">
            <div class="d-flex justify-space-between align-center mb-2">
              <div class="d-flex align-center ga-2">
                <v-avatar color="primary" size="10" />
                <span class="font-weight-medium">부</span>
                <span class="text-caption text-medium-emphasis">
                  {{ fatherShareRatio.toFixed(1) }}%
                </span>
              </div>

              <span class="text-subtitle-1 font-weight-bold">
                {{ toReadableMoney(daddy) }}
              </span>
            </div>

            <div class="text-caption text-medium-emphasis">
              월 소득 {{ toManWon(fatherIncome) }} · 소득 비율
              {{ fatherIncomeRatio.toFixed(1) }}%
            </div>
          </div>

          <!-- Mother -->
          <div>
            <div class="d-flex justify-space-between align-center mb-2">
              <div class="d-flex align-center ga-2">
                <v-avatar color="error" size="10" />
                <span class="font-weight-medium">모</span>
                <span class="text-caption text-medium-emphasis">
                  {{ motherShareRatio.toFixed(1) }}%
                </span>
              </div>

              <span class="text-subtitle-1 font-weight-bold">
                {{ toReadableMoney(mommy) }}
              </span>
            </div>

            <div class="text-caption text-medium-emphasis">
              월 소득 {{ toManWon(motherIncome) }} · 소득 비율
              {{ motherIncomeRatio.toFixed(1) }}%
            </div>
          </div>
        </v-card-text>

        <v-divider />

        <!-- Total forecast -->
        <v-card-text class="pa-5 pa-md-7">
          <div class="d-flex align-center ga-2 mb-2">
            <v-icon icon="mdi-calendar-clock-outline" color="primary" />

            <span class="text-subtitle-1 font-weight-bold">
              만 19세까지 예상 부담액
            </span>
          </div>

          <div class="text-caption text-medium-emphasis mb-5">
            남은 {{ monthLeftTill19 }}개월 동안의 예상 금액입니다.
          </div>

          <div class="text-h4 text-md-h3 font-weight-bold mb-5">
            {{ toReadableMoney(totalCost) }}
          </div>

          <v-card color="surface-variant" variant="tonal" rounded="lg">
            <v-card-text class="pa-4">
              <div class="d-flex justify-space-between align-center mb-3">
                <div class="d-flex align-center ga-2">
                  <v-avatar color="primary" size="9" />
                  <span class="text-body-2">부 예상 부담액</span>
                </div>

                <span class="font-weight-bold">
                  {{ toReadableMoney(fatherTotal) }}
                </span>
              </div>

              <div class="d-flex justify-space-between align-center">
                <div class="d-flex align-center ga-2">
                  <v-avatar color="error" size="9" />
                  <span class="text-body-2">모 예상 부담액</span>
                </div>

                <span class="font-weight-bold">
                  {{ toReadableMoney(motherTotal) }}
                </span>
              </div>
            </v-card-text>
          </v-card>
        </v-card-text>
      </v-card>

      <!-- Disclaimer -->
      <div class="text-caption text-medium-emphasis px-1 mt-4">
        본 계산 결과는 입력한 정보를 바탕으로 산출한 참고용 예상 금액이며, 실제
        양육비는 자녀 수, 부모의 재산 및 양육 환경 등 여러 사정에 따라 달라질 수
        있습니다.
      </div>
    </template>
  </v-container>
</template>
