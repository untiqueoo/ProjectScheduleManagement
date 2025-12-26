<template>
	<view>
		<view>
			<view class="topPic">上传图片</view>
			<view class=picUpload @click="uploadImage">
				<view class="iconText">
					<uni-icons type="cloud-upload-filled" size="60"></uni-icons>
					<view>点击上传图片</view>
				</view>
			</view>
			<view>
				<button class="saveBtn" type="primary" :disabled="saveBtn" @click="saveImage">保存图片</button>
			</view>
		</view>
		<view>------------------------------------------------</view>
		<view>
			<form @submit="onFormSubmit" @reset="onFormReset">
				<view class="fixInput">
					<view>待办：<input type="text" class="formInput" v-model="formData.title" name="title">
					</view>
					<view>时间：<uni-datetime-picker class="formInput" v-model="formData.desc" name="desc" />
					</view>
				</view>
				<view class="fixBtn">
					<button type="primary" class="btn" form-type="submit">提交</button>
					<button type="default" class="btn" form-type="reset">重置</button>
				</view>
			</form>
		</view>
		<view>-----------------------------</view>
		<view v-if="uploadFilePath.length || formContent.length">
			<view>
				<image v-for="(item,index) in uploadFilePath" :key="index" :src="item" mode="aspectFill"
					class="lookImage"></image>
			</view>
			<view>
				<uni-steps :options="list" active-color="#007AFF" :active="active" direction="column" />
				<button type="primary" size="mini" style="margin: 30px 10px; width: 100px;" @click="change"
					v-if="list.length">改变状态</button>
			</view>
		</view>
		<view><button @click="navigateWithStorage" class="btn success" type="primary">保存所有</button></view>
	</view>
</template>

<!-- 
还需修改预览时步骤条样式，
还需增加删除添加错误的待办条例，
步骤条不应该能够回滚，
步骤条走完后删除待办事务  与上一条冲突，择优选择
还需添加点击时间后调用系统时钟订闹钟，闹钟名称为待办名
照片应该具有删除特性
-->

<script setup>
	import {
		ref
	} from "vue";

	const formData = ref({
		title: "",
		desc: ""
	})
	const formContent = ref([]);
	const tempFilePath = ref([]);
	const uploadFilePath = ref([]);
	const saveBtn = ref(true);
	const showChange = ref(false)
	let active = ref(0);
	const list = ref([]);

	//提交表单
	function onFormSubmit() {
		if (formData.value.title || formData.value.desc) {
			formContent.value.push(formData.value)
		} else {
			uni.showToast({
				title: '请输入待办事务',
				icon: "error",
				duration: 2000
			});
		}
		formData.value = {
			title: "",
			desc: ""
		}
		list.value = formContent.value
		// formContent.value.forEach((item, index) => {
		// 	// list.value.push({
		// 	// 	title: item.todoText,
		// 	// 	desc: item.todoTime
		// 	// })
		// 	list.value.title = item.todoText,
		// 		list.value.desc = item.todoTime
		// })
	}

	//重置所有内容，包括图片和表单
	function onFormReset() {
		uploadFilePath.value = [];
		list.value = [];
		formContent.value = []
	}

	//上传图片
	function uploadImage() {
		uni.chooseImage({
			count: 3,
			sizeType: ['original', 'compressed'],
			sourceType: ['album', 'camera'],
			success(e) {
				saveBtn.value = e.tempFilePaths ? false : true
				tempFilePath.value = e.tempFilePaths
			}
		})
	}

	//获取图片路径
	const saveImage = () => {
		uploadFilePath.value = tempFilePath.value;
	};

	//预览图片
	// function viewImage() {
	// 	uni.previewImage({
	// 		urls: uploadFilePath.value,
	// 		success(e) {
	// 			console.log(uploadFilePath.value)
	// 		}
	// 	})
	// }

	function change() {
		if (active.value < list.value.length - 1) {
			active.value += 1
		} else {
			active.value = 0
		}
	}

	function navigateWithStorage() {
		try {
			// 保存到本地存储（供首页读取）
			// uni.setStorageSync('newSubmittedData', {
			// 	image: uploadFilePath.value,
			// 	list: list.value
			// });
			uni.setStorageSync('pageData', {
				image: uploadFilePath.value,
				list: list.value
			});
			console.log('同步存储成功！');
		} catch (err) {
			console.error('同步存储失败：', err);
		}
		uni.navigateTo({
			url: '/pages/index/index'
		})
	}
</script>

<style lang="scss">
	.topPic {
		font-size: 50rpx;
		margin-left: 30rpx;
	}

	.picUpload {
		width: 90vw;
		height: 250rpx;
		margin: 15rpx auto;
		border: 2px dashed #cbd5e0;
		transition: all 0.3s ease;
		border-radius: 15rpx;

		.iconText {
			width: 200rpx;
			margin-top: 30rpx;
			margin-left: 250rpx;


			.uni-icons {
				margin-left: 35rpx;
			}
		}
	}

	.saveBtn {
		width: 90vw;
		border-radius: 15rpx;
	}


	.fixInput {
		width: 90vw;
		margin-left: 35rpx;

		.formInput {
			width: 70vw;
			height: 50rpx;
			margin: 10rpx 0;
			border: 1px solid #ccc;
			border-radius: 15rpx;
			display: inline-block;
		}
	}

	.fixBtn {
		display: flex;
		align-items: center;
		justify-content: center;
		margin-top: 50rpx;

		.btn {
			width: 40vw;
		}
	}

	.lookImage {
		width: 32%;
		height: 180rpx;
		margin: 1% 1% 10rpx 20rpx;
		border-radius: 10rpx;
	}
</style>