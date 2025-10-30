<script setup>
// ตัวอย่างการใช้ (ref , reactive)

// import { ref, reactive } from 'vue'

// ใช้ ref
// const count = ref(0)
// count.value++ แปลว่าบวกเพิ่มที่ละ

// ใช้ reactive
// const user = reactive({
//   name: 'Alice',
//   age: 20
// })
// user.age++

// สรุปสุดท้าย
// ใช้ ref() ถ้ามี “ค่าตัวเดียว”
// ใช้ reactive() ถ้ามี “หลายค่าภายใน object หรือ array”

// ฟังก์ชัน computed สร้างผลลัพธ์ที่คำนวณอัตโนมัติ จากตัวแปร reactive (เช่น ref หรือ reactive)

// รวมคำโดยการนำ ชื่อนาม+สกุล โดยอัตโนมัติ
import { computed, initCustomFormatter, ref } from "vue";

const username = ref("");
const lastname = ref("");
const fullname = computed(() => {
  return username.value + " " + lastname.value;
});

//  ฟังก์ชันcomputed สร้างผลลัพธ์ที่คำนวณอัตโนมัติ เช่น บวก, ลบ, คูณ, หาร  (+, -, *, /)
const x = ref(5);
const y = ref(10);
const z = ref(10);
function increase() {
  z.value++;
}
// บวก
const total = computed(() => {
  return x.value + y.value;
});

// ลบ
const total1 = computed(() => {
  return x.value - y.value;
});

// คูณ
const total2 = computed(() => {
  return x.value * y.value;
});

// หาร
const total3 = computed(() => {
  return x.value / y.value;
});
</script>

<template>
  <div>
    <div>
      <h1>ฟอร์มกรอกข้อมูล</h1>
      <input type="text" v-model="username" placeholder="กรอกชื่อของคุณ" />
      <p>ค่าที่กรอก: {{ username }}</p>
    </div>
    <div>
      <input type="text" v-model="lastname" placeholder="กรอกนามสกุลของคุณ" />
      <p>ค่าที่กรอก: {{ lastname }}</p>
    </div>
    <div>
      <p>ชื่อจริง+นามสกุล: {{ fullname }}</p>
    </div>
    <div>
      <input type="number" v-model="x" />
      <p>ค่าที่กรอก: {{ x }}</p>
    </div>
    <div>
      <input type="number" v-model="y" />
      <p>ค่าที่กรอก: {{ y }}</p>
    </div>
    <div>
      <p>ผลบวก: {{ total }}</p>
    </div>
    <div>
      <p>ผลลบ{{ total1 }}</p>
    </div>
    <div>
      <p>ผลคูณ{{ total2 }}</p>
    </div>

    <div>
      <p>ผลหาร{{ total3 }}</p>
    </div>
  </div>
  <div>
    <p>ค่าแสดงผล:{{ z }}</p>
    <button @click="increase">เพิ่มค่า</button>
  </div>
</template>

<style scoped></style>
