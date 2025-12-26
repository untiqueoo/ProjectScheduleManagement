<template>
	<view class="container">
		<view class="header">
			<text class="title">数据提交</text>
			<text class="subtitle">填写表单并提交数据</text>
		</view>

		<view class="form-container">
			<view class="input-group">
				<text class="label">姓名 *</text>
				<input v-model="formData.name" class="input" placeholder="请输入姓名" />
			</view>

			<view class="input-group">
				<text class="label">邮箱 *</text>
				<input v-model="formData.email" class="input" placeholder="请输入邮箱" type="email" />
			</view>

			<view class="input-group">
				<text class="label">备注</text>
				<textarea v-model="formData.remark" class="textarea" placeholder="请输入备注信息" />
			</view>

			<button @click="submitData" class="submit-btn" :disabled="isSubmitting">
				{{ isSubmitting ? '提交中...' : '提交数据' }}
			</button>
		</view>

		<view class="success-message" v-if="showSuccess">
			<text class="success-text">数据提交成功！</text>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				formData: {
					name: '',
					email: '',
					remark: ''
				},
				isSubmitting: false,
				showSuccess: false
			}
		},

		methods: {
			// 提交数据
			submitData() {
				// 表单验证
				if (!this.formData.name || !this.formData.email) {
					uni.showToast({
						title: '请填写必填项',
						icon: 'none'
					});
					return;
				}

				// 邮箱格式验证
				const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
				if (!emailRegex.test(this.formData.email)) {
					uni.showToast({
						title: '邮箱格式不正确',
						icon: 'none'
					});
					return;
				}

				this.isSubmitting = true;

				// 模拟提交延迟
				setTimeout(() => {
					try {
						// 创建数据对象
						const dataToSubmit = {
							...this.formData,
							timestamp: new Date().getTime()
						};

						// 保存到本地存储（供首页读取）
						uni.setStorageSync('x', dataToSubmit);

						// 显示成功消息
						this.showSuccess = true;

						// 重置表单
						this.formData = {
							name: '',
							email: '',
							remark: ''
						};

						// 3秒后隐藏成功消息
						setTimeout(() => {
							this.showSuccess = false;
						}, 3000);

						// 提示用户
						uni.showToast({
							title: '提交成功',
							icon: 'success'
						});

					} catch (error) {
						console.error('提交数据失败:', error);
						uni.showToast({
							title: '提交失败',
							icon: 'none'
						});
					} finally {
						this.isSubmitting = false;
					}
				}, 1000);
			}
		}
	}
</script>

<style scoped>
	.container {
		padding: 20rpx;
		background-color: #f5f5f5;
		min-height: 100vh;
	}

	.header {
		background: linear-gradient(45deg, #2196F3, #03A9F4);
		border-radius: 20rpx;
		padding: 40rpx;
		margin-bottom: 30rpx;
		box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.1);
	}

	.title {
		font-size: 36rpx;
		font-weight: bold;
		color: white;
		display: block;
		text-align: center;
		margin-bottom: 10rpx;
	}

	.subtitle {
		font-size: 28rpx;
		color: rgba(255, 255, 255, 0.9);
		display: block;
		text-align: center;
	}

	.form-container {
		background: white;
		border-radius: 20rpx;
		padding: 40rpx;
		box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.1);
	}

	.input-group {
		margin-bottom: 30rpx;
	}

	.label {
		display: block;
		font-size: 28rpx;
		color: #333;
		margin-bottom: 15rpx;
		font-weight: bold;
	}

	.input {
		width: 100%;
		height: 80rpx;
		border: 2rpx solid #e0e0e0;
		border-radius: 10rpx;
		padding: 0 20rpx;
		font-size: 28rpx;
	}

	.textarea {
		width: 100%;
		height: 200rpx;
		border: 2rpx solid #e0e0e0;
		border-radius: 10rpx;
		padding: 20rpx;
		font-size: 28rpx;
		font-family: inherit;
	}

	.submit-btn {
		background: linear-gradient(45deg, #4CAF50, #8BC34A);
		color: white;
		border: none;
		border-radius: 10rpx;
		height: 80rpx;
		width: 100%;
		font-size: 30rpx;
		font-weight: bold;
		margin-top: 20rpx;
	}

	.submit-btn[disabled] {
		background: #cccccc;
	}

	.success-message {
		margin-top: 30rpx;
		padding: 30rpx;
		background: #e8f5e9;
		border-radius: 10rpx;
		text-align: center;
	}

	.success-text {
		color: #4CAF50;
		font-size: 28rpx;
		font-weight: bold;
	}
</style>