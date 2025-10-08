<template>
  <div class="container">
    <!-- 价格区域 -->
    <div class="price">
      <img :src="phoneProperties.colors[phone.color].img" alt="手机图片"/>
      <span class="y-price"><span class="yen">¥</span>{{ phone.price - phone.discount }}</span>
      <span class="s-price">省¥{{ phone.discount }}</span>
    </div>
    
    <!-- 配送信息 -->
    <div class="delivery">
      <span class="location-icon">📍</span>
      <span>
        <span class="address">{{ address[0] }}</span><br/>
        <span>包邮 &nbsp;&nbsp; 可选运费险 &nbsp;&nbsp; 现货 &nbsp;&nbsp; 付款后48小时发货</span>
      </span>
    </div>
    
    <!-- 主要属性区域 -->
    <div class="goods-properties">
      <!-- 购买方式 -->
      <div>
        <h3>购买方式</h3>
        <span :class="{ active: buyWayFlag === 1 }" @click="changeBuyWay(1)">
          {{ buyWays[0] }}
        </span>
        <span :class="{ active: buyWayFlag === 2 }" @click="changeBuyWay(2)">
          {{ buyWays[1] }}
        </span>
      </div>
      
      <!-- 机身颜色 -->
      <div class="phone-color">
        <h3>机身颜色</h3>
        <div :class="{ active: colorFlag === 1 }" @click="changePhoneColor(1)">
          <img :src="phoneProperties.colors[0].img" alt="颜色1"/>
          <p>{{ phoneProperties.colors[0].title }}</p >
        </div>
        <div :class="{ active: colorFlag === 2 }" @click="changePhoneColor(2)">
          <img :src="phoneProperties.colors[1].img" alt="颜色2"/>
          <p>{{ phoneProperties.colors[1].title }}</p >
        </div>
        <div :class="{ active: colorFlag === 3 }" @click="changePhoneColor(3)">
          <img :src="phoneProperties.colors[2].img" alt="颜色3"/>
          <p>{{ phoneProperties.colors[2].title }}</p >
        </div>
      </div>
      
      <!-- 存储容量 -->
      <div>
        <h3>存储容量</h3>
        <span :class="{ active: storageFlag === 1 }" @click="changeStorage(1)">
          {{ phoneProperties.storage[0] }}
        </span>
        <span :class="{ active: storageFlag === 2 }" @click="changeStorage(2)">
          {{ phoneProperties.storage[1] }}
        </span>
      </div>
    </div>
    
    <!-- 购买区域 -->
    <div class="buy">
      <p>
        <span>小计 ¥{{ phone.price }},</span> 
        <span class="discount">共减 ¥{{ phone.discount }}</span>
      </p >
      <button class="btn" @click="buy">
        立即支付 <span class="yen">¥</span>{{ phone.price - phone.discount }}元
      </button>
    </div>
  </div>
</template>

<script>
import { reactive, toRefs } from "vue"
// 导入本地图片
import img1 from "./assets/01.png"
import img2 from "./assets/02.png"
import img3 from "./assets/03.png"
import positionImg from "./assets/position.png"

export default {
  name: 'App',
  setup() {
    const data = reactive({
      user: "张三", // 用户名
      phone: { // 商品信息
        price: 4488, // 原价
        discount: 550, // 折扣
        color: 0, // 颜色索引
        capacity: 0 // 存储容量索引
      },
      phoneProperties: { // 商品属性信息
        colors: [ // 颜色属性
          { title: "曜金黑", img: img1 },
          { title: "雪域白", img: img2 },
          { title: "可可茶金", img: img3 }
        ],
        storage: ["8 + 128GB", "8 + 256GB"] // 存储属性
      },
      buyWays: ["立即购买", "以旧换新"], // 购买方式
      address: ["增城区广州松田职业学院信息工程学院"], // 地址信息
      buyWayFlag: 1, // 购买方式标志
      colorFlag: 1, // 颜色标志
      storageFlag: 1 // 存储容量标志
    })

    // 修改购买方式
    const changeBuyWay = function(value) {
      data.buyWayFlag = value
    }

    // 修改手机颜色
    const changePhoneColor = function(value) {
      data.colorFlag = value
      data.phone.color = data.colorFlag - 1
    }

    // 修改存储容量
    const changeStorage = function(value) {
      data.storageFlag = value
      data.phone.capacity = data.storageFlag - 1
    }

    // 立即支付功能
    const buy = function() {
      let str = `购买方式：${data.buyWays[data.buyWayFlag - 1]},
颜色：${data.phoneProperties.colors[data.phone.color].title},
存储容量：${data.phoneProperties.storage[data.phone.capacity]},
价格：${data.phone.price - data.phone.discount}元,
用户姓名：${data.user},
配送地址：${data.address[0]}`
      alert(str)
    }

    return {
      ...toRefs(data),
      changeBuyWay,
      changePhoneColor,
      changeStorage,
      buy
    }
  }
}
</script>

<style scoped>
.container {
  width: 396px;
  margin: 20px auto;
  border: 1px solid #ccc;
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
  text-align: left;
  padding: 8px;
}

.container>.price>img {
  width: 8%;
  vertical-align: middle;
  padding-left: 8px;
}

.container>.price>.y-price {
  color: rgb(192, 52, 52);
  font-size: 1.2rem;
}

.yen {
  font-size: 0.8rem;
}

.container>.price>.s-price {
  background-color: rgb(192, 52, 52);
  color: #fff;
  border-radius: 15px;
  padding: 0 10px;
  margin-left: 10px;
}

.container>.delivery {
  margin-top: 16px;
}

.container>.delivery>img {
  vertical-align: top;
}

.container>.delivery>span {
  margin-left: 10px;
  display: inline-block;
}

.container>.delivery .address {
  font-weight: bold;
}

.goods-properties {
  border-radius: 5px;
  margin-top: 16px;
}

.goods-properties span {
  display: inline-block;
  padding: 5px 10px;
  background-color: #eee;
  border-radius: 5px;
  margin-right: 10px;
  cursor: pointer;
}

.goods-properties span.active {
  color: rgb(232, 52, 52);
  border: 1px solid rgb(192, 52, 52);
  background-color: #fff;
  font-weight: bold;
}

.goods-properties .phone-color {
  padding: 8px 0;
}

.goods-properties .phone-color>div {
  width: 124px;
  display: inline-block;
  text-align: center;
  margin-right: 3px;
  border-radius: 8px;
  border: 1px solid #ccc;
  padding: 12px 0;
  cursor: pointer;
}

.goods-properties .phone-color>div:last-child {
  margin-right: 0;
}

.goods-properties .phone-color>div>img {
  width: 120px;
}

.goods-properties .phone-color p {
  margin: 0;
  padding: 10px 0;
}

.goods-properties .phone-color div.active {
  border: 1px solid rgb(192, 52, 52);
  border-radius: 5px;
  background-color: rgb(243, 238, 244);
}

.buy {
  font-weight: bold;
  margin-top: 20px;
}

.buy>p>span.discount {
  color: rgb(192, 52, 52);
  padding-left: 12px;
}

.buy>.btn {
  display: inline-block;
  width: 100%;
  background-color: rgb(192, 52, 52);
  padding: 8px 0;
  border-radius: 20px;
  color: #fff;
  font-size: 1.1rem;
  border: none;
  cursor: pointer;
  margin-top: 10px;
}

.delivery {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin: 16px 0;
  padding: 12px;
  background: #f5f5f5;
  border-radius: 8px;
}

.delivery {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin: 16px 0;
  padding: 12px;
  background: #f5f5f5;
  border-radius: 8px;
}

.location-icon {
  font-size: 20px;
  flex-shrink: 0; /* 防止图标被压缩 */
  margin-top: 2px; /* 微调垂直对齐 */
}

.delivery span:last-child {
  flex: 1;
}
</style>