<template>
	<view class="main">
		<view>
			<view>
				<view class="loopOut">
					<view>
						<image v-for="(item,index) in image" :key="index" :src="item" mode="aspectFill"
							class="lookImage">
						</image>
					</view>
					<view>
						<uni-steps :options="list" active-color="#007AFF" :active="active" direction="column" />
						<button type="primary" size="mini" style="margin: 30px 10px; width: 100px;" @click="change"
							v-if="list.length">改变状态</button>
					</view>
				</view>
				<!-- <button type="primary" @click="clearData">submit</button> -->
			</view>
		</view>
	</view>
	<view class="foot">
		<view class="icon">
			<navigator url="../inputTest/inputTest" hover-class="navigator-hover">
				<uni-icons type="plusempty" size="50"></uni-icons>
			</navigator>
		</view>
	</view>
</template>

<script lang="ts" setup>
	import { ref } from "vue"
	import { onLoad, onShow } from "@dcloudio/uni-app"

	let dataList = []
	let image = []
	let list = []
	let active = ref(0);

	// onLoad(() => {
	// 	// 页面加载时从本地存储恢复数据
	// 	loadData();
	// 	console.log("no")
	// })

	// onShow(() => {
	// 	// 页面显示时检查是否有新数据
	// 	checkNewData();
	// 	console.log("yes")
	// })

	// // 从本地存储加载数据
	// function loadData() {
	// 	try {
	// 		const storedData = uni.getStorageSync('receivedDataList');
	// 		if (storedData) {
	// 			dataList = storedData;
	// 		}
	// 	} catch (error) {
	// 		console.error('加载数据失败:', error);
	// 	}
	// }


	// // 检查新数据
	// function checkNewData() {
	// 	try {
	// 		const newData = uni.getStorageSync('newSubmittedData');
	// 		if (newData) {
	// 			// 将新数据添加到列表开头
	// 			dataList.unshift(newData);
	// 			// 保存到本地存储
	// 			saveData();
	// 			// 清除临时数据
	// 			uni.removeStorageSync('newSubmittedData');
	// 		}
	// 	} catch (error) {
	// 		console.error('检查新数据失败:', error);
	// 	}
	// }

	// // 保存数据到本地存储
	// function saveData() {
	// 	try {
	// 		uni.setStorageSync('receivedDataList', dataList);
	// 		console.log("保存本地成功", dataList)
	// 	} catch (error) {
	// 		console.error('保存数据失败:', error);
	// 	}
	// }

	// // 清空数据
	// function clearData() {
	// 	uni.showModal({
	// 		title: '确认清空',
	// 		content: '确定要清空所有接收的数据吗？',
	// 		success: (res) => {
	// 			if (res.confirm) {
	// 				dataList = [];
	// 				saveData();
	// 			}
	// 		}
	// 	});
	// }

	try {
		const data = uni.getStorageSync('pageData');
		image = data.image
		list = data.list
		console.log(data)
	} catch (err) {
		console.error('同步获取失败：', err);
	}

	function change() {
		if (active.value < list.length - 1) {
			active.value += 1
		} else {
			active.value = 0
		}
	}
</script>

<style lang="scss" scoped>
	* {
		padding: 0;
		margin: 0;
		border: none;
		box-sizing: border-box;
	}

	.foot {
		width: 100vw;
		height: 200rpx;
		background-color: greenyellow;
		position: fixed;
		bottom: 0;


		.icon {
			width: 150rpx;
			height: 150rpx;
			background-color: palevioletred;
			margin: 0 auto;
			border-radius: 50%;
			display: flex;
			align-items: center;
			justify-content: center;
		}
	}

	.loopOut {
		border-bottom: 1px solid #ccc;
		margin: 15rpx;
	}

	.lookImage {
		width: 32%;
		height: 180rpx;
		margin: 1% 1% 10rpx 20rpx;
		border-radius: 10rpx;
	}
</style>