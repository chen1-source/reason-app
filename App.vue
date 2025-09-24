<script setup>
import { ref } from 'vue'

const value = ref('')
const list = ref([
  { value: '白嫖', isCompleted: true },
  { value: '学习', isCompleted: false },
  { value: '工作', isCompleted: false },
])

function add() {
  list.value.push({
    value: value.value,
    isCompleted: false,
  })

  value.value = ''
}

function del(index) {
  list.value.splice(index, 1)
}
</script>
 <template>
  <div class="reason-app">
    <div class="title">升华</div>

    <div class="reason-form">
      <input
        v-model="value"
        type="text"
        class="reason-input"
        placeholder="Add a reason"
      />
      <div @click="add" class="reason-button">补充</div>
    </div>

    <div
      v-for="(item, index) in list"
      :class="[item.isCompleted ? 'completed' : 'item']"
    >
      <div>
        <input v-model="item.isCompleted" type="checkbox" />
        <span class="name">{{ item.value }}</span>
      </div>

      <div @click="del(index)" class="del">del</div>
    </div>
  </div>
</template>

<style scoped>
.reason-app {
  margin-top: 40px;
  margin-left: 1%;
  padding-top: 30px;
  width: 98%;
  height: 500px;
  background: linear-gradient(
    to right,
    red,rgb(125, 199, 28));
  border-radius: 5px;
}

.title {
  text-align: center;
  font-size: 200px;
  font-style: oblique;
  font-family: kaiti;
  font-weight: bolder;
}

.reason-form {
  display: flex;
  margin: 20px 0 30px 20px;
}

.reason-button {
  width: 100px;
  height: 52px;
  border-radius: 0 20px 20px 0;

  text-align: center;
  background:red;
  color: #fff;
  line-height: 52px;
  cursor: pointer;
  font-size: 14px;
}

.reason-input {
  padding: 0px 15px 0px 15px;
  border-radius: 20px 0 0 20px;
  border: 1px solid #dfe1e5;
  outline: none;
  width: 60%;
  height: 50px;
}

.item {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 80%;
  height: 50px;
  margin: 8px auto;
  padding: 16px;
  border-radius: 20px;
  box-shadow: rgba(149, 157, 165, 0.2) 0px 8px 20px;
}

.del {
  color: red;
}

.completed {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 80%;
  height: 50px;
  margin: 8px auto;
  padding: 16px;
  border-radius: 20px;
  box-shadow: rgba(149, 157, 165, 0.2) 0px 8px 20px;
  text-decoration: line-through;
  }
</style>
 
