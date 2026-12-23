<script setup>
import { ref } from 'vue';
import axios from 'axios'; // 匯入 axios，才能呼叫 API

const API_BASE = import.meta.env.VITE_API_BASE;
const API_PATH = import.meta.env.VITE_API_PATH;

const isLogin = ref(false);

// 先建立登入表單資料，設定空字串(有輸入會由v-model更新)
const user = ref({
  username: '',
  password: '',
});

// 呼叫登入 API。成功：存 token、切到產品頁面；失敗：彈窗顯示錯誤訊息
const login = async (event) => {
  event.preventDefault();
  try {
    const res = await axios.post(`${API_BASE}/admin/signin`, user.value);

    // 解構賦值，在res.data裡取出Token 與到期日
    const { token, expired } = res.data;

    // 用 toUTCString 把到期時間轉成 Cookie 要的 UTC 日期格式
    const formatDate = new Date(expired).toUTCString();

    // 把token存入cookie（hexToken），設定到期時間，並讓整個網站都能讀到這個 Cookie
    document.cookie = `hexToken=${token};expires=${formatDate};path=/`;

    // 設定 Authorization
    axios.defaults.headers.common['Authorization'] = token;

    // 完成後isLogin狀態改成true
    isLogin.value = true;

    getProductList();
  } catch (error) {
    alert(error.response?.data?.message ?? '登入失敗');
  }
};

// 重新整理後，載入畫面
// 從 Cookie 找出 hexToken，並取出 hexToken= 後面的值
function getSavedToken() {
  const tokenCookie = document.cookie.split('; ').find((item) => item.startsWith('hexToken='));

  return tokenCookie?.slice('hexToken='.length);
}

// 載入畫面後，驗證登入狀態
const checkLogin = async () => {
  // 讀出 token
  const getToken = getSavedToken();

  // 檢查 cookie 是否有Token。成功：寫入Authorization；失敗：停在登入頁面
  if (getToken) {
    axios.defaults.headers.common['Authorization'] = getToken;
  } else {
    return;
  }

  try {
    // 呼叫 check API。成功：可以進入產品頁面；失敗：停在登入頁面
    await axios.post(`${API_BASE}/api/user/check`);
    isLogin.value = true;
    getProductList();
  } catch (error) {
    console.log('驗證失敗', error.response?.data ?? error.message);
  }
};

// 呼叫產品資訊 API
const products = ref([]);
const getProductList = async () => {
  try {
    const res = await axios.get(`${API_BASE}/api/${API_PATH}/admin/products/all`);
    const data = res.data;
    products.value = Object.values(data.products);
  } catch (error) {
    console.log('取得產品失敗', error.response?.data ?? error.message);
  }
};

// 目前選取的產品-右邊細節 (null 還沒選任何產品)
const detailProduct = ref(null);

checkLogin(); // 放在最下面，頁面載入時就會執行
</script>

<template>
  <!-- 登入頁面 -->
  <div v-if="!isLogin" class="login-page">
    <div class="login-card">
      <h1 class="login-title mb-4">請先登入</h1>
      <form @submit="login" id="form" class="form-signin">
        <div class="form-floating mb-3">
          <input class="form-control" id="username" v-model="user.username" type="email" placeholder="name@example.com" required autofocus />
          <label for="username">Email address</label>
        </div>
        <div class="form-floating">
          <input class="form-control" id="password" v-model="user.password" type="password" placeholder="Password" required />
          <label for="password">Password</label>
        </div>
        <button class="btn btn-lg btn-primary w-100 mt-4 login-btn" type="submit">登入</button>
      </form>
    </div>
  </div>

  <!-- 產品頁面 -->
  <div v-else class="product-page">
    <div class="container py-4">
      <div class="row g-4">
        <!-- 左邊產品列表 -->
        <div class="col-md-8">
          <div class="panel-card">
            <h2 class="panel-title">產品列表</h2>
            <div class="table-responsive">
              <table class="table table-hover align-middle product-table">
                <thead>
                  <tr class="text-nowrap">
                    <th width="180">產品名稱</th>
                    <th width="80">原價</th>
                    <th width="80">售價</th>
                    <th width="100">是否啟用</th>
                    <th width="120">查看細節</th>
                  </tr>
                </thead>
                <tbody>
                  <!-- 正在查看的那一列加上 is-active 標示 -->
                  <tr v-for="product in products" :key="product.id" :class="{ 'is-active': detailProduct?.id === product.id }">
                    <th scope="row">{{ product.title }}</th>
                    <td class="text-secondary text-decoration-line-through">{{ product.origin_price }}</td>
                    <td class="fw-bold">{{ product.price }}</td>
                    <td>
                      <span v-if="product.is_enabled" class="status-badge status-on">啟用</span>
                      <span v-else class="status-badge status-off">未啟用</span>
                    </td>
                    <td>
                      <button @click="detailProduct = product" type="button" class="btn btn-sm btn-outline-primary detail-btn">查看細節</button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
            <p class="text-start text-secondary mb-0">
              總共有 <span class="fw-bold text-primary">{{ products.length }}</span> 項產品
            </p>
          </div>
        </div>

        <!-- 右邊產品細節 -->
        <div class="col-md-4">
          <div class="panel-card">
            <h2 class="panel-title">單一產品細節</h2>
            <!-- detailProduct-按了查看細節後有值，顯示v-if內容 -->
            <template v-if="detailProduct">
              <img :src="detailProduct.imageUrl" class="main-img mb-3" alt="主圖" />
              <div class="text-start">
                <h5 class="fw-bolder">{{ detailProduct.title }}</h5>
                <p class="text-secondary">{{ detailProduct.description }}</p>
                <p>{{ detailProduct.content }}</p>
                <p>
                  <span class="detail-price">{{ detailProduct.price }}</span>
                  <span class="text-decoration-line-through text-secondary ms-2">{{ detailProduct.origin_price }}</span>
                  <span class="text-secondary"> 元 / {{ detailProduct.unit }}</span>
                </p>
              </div>
              <div class="d-flex flex-wrap gap-2">
                <template v-for="subImg in detailProduct.imagesUrl" :key="subImg">
                  <img :src="subImg" class="sub-img" alt="副圖" />
                </template>
              </div>
            </template>
            <!-- detailProduct-還是null 顯示v-else內容 -->
            <template v-else>
              <p class="text-secondary my-5">請選擇一個產品</p>
            </template>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
