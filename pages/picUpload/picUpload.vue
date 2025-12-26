<template>
	<view class="container">
		<view class="header">
			<text class="title">数据接收中心</text>
			<text class="subtitle">已接收 {{ dataList.length }} 条数据</text>
		</view>

		<view class="content">
			<view v-if="dataList.length === 0" class="empty-state">
				<text class="empty-text">暂无数据</text>
			</view>

			<scroll-view v-else class="data-list" scroll-y>
				<view v-for="(item, index) in dataList" :key="index" class="data-item">
					<view class="item-header">
						<text class="item-title">数据项 #{{ index + 1 }}</text>
						<text class="item-time">{{ formatTime(item.timestamp) }}</text>
					</view>
					<view class="item-content">
						<text class="item-text">姓名: {{ item.name }}</text>
						<text class="item-text">邮箱: {{ item.email }}</text>
						<text class="item-text">备注: {{ item.remark || '无' }}</text>
					</view>
				</view>
			</scroll-view>
		</view>

		<view class="footer">
			<button @click="clearData" class="clear-btn">清空数据</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				dataList: []
			}
		},

		onLoad() {
			// 页面加载时从本地存储恢复数据
			this.loadData();
		},

		onShow() {
			// 页面显示时检查是否有新数据
			this.checkNewData();
		},

		methods: {
			// 从本地存储加载数据
			loadData() {
				try {
					const storedData = uni.getStorageSync('y');
					if (storedData) {
						this.dataList = storedData;
					}
				} catch (error) {
					console.error('加载数据失败:', error);
				}
			},

			// 检查新数据
			checkNewData() {
				try {
					const newData = uni.getStorageSync('x');
					if (newData) {
						// 将新数据添加到列表开头
						this.dataList.unshift(newData);
						// 保存到本地存储
						this.saveData();
						console.log(this.dataList)
						// 清除临时数据
						uni.removeStorageSync('x');
					}
				} catch (error) {
					console.error('检查新数据失败:', error);
				}
			},

			// 保存数据到本地存储
			saveData() {
				try {
					uni.setStorageSync('y', this.dataList);
				} catch (error) {
					console.error('保存数据失败:', error);
				}
			},

			// 清空数据
			clearData() {
				uni.showModal({
					title: '确认清空',
					content: '确定要清空所有接收的数据吗？',
					success: (res) => {
						if (res.confirm) {
							this.dataList = [];
							this.saveData();
						}
					}
				});
			},

			// 格式化时间
			formatTime(timestamp) {
				const date = new Date(timestamp);
				return `${date.getFullYear()}-${(date.getMonth() + 1).toString().padStart(2, '0')}-${date.getDate().toString().padStart(2, '0')} ${date.getHours().toString().padStart(2, '0')}:${date.getMinutes().toString().padStart(2, '0')}:${date.getSeconds().toString().padStart(2, '0')}`;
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
		background: linear-gradient(45deg, #4CAF50, #8BC34A);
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

	.content {
		background: white;
		border-radius: 20rpx;
		padding: 30rpx;
		margin-bottom: 30rpx;
		box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.1);
		min-height: 600rpx;
	}

	.empty-state {
		display: flex;
		align-items: center;
		justify-content: center;
		height: 500rpx;
	}

	.empty-text {
		font-size: 32rpx;
		color: #999;
	}

	.data-list {
		max-height: 600rpx;
	}

	.data-item {
		padding: 30rpx;
		border-bottom: 2rpx solid #f0f0f0;
	}

	.data-item:last-child {
		border-bottom: none;
	}

	.item-header {
		display: flex;
		justify-content: space-between;
		margin-bottom: 20rpx;
	}

	.item-title {
		font-weight: bold;
		color: #333;
		font-size: 30rpx;
	}

	.item-time {
		color: #999;
		font-size: 24rpx;
	}

	.item-content {
		display: flex;
		flex-direction: column;
		gap: 10rpx;
	}

	.item-text {
		color: #666;
		font-size: 28rpx;
	}

	.footer {
		display: flex;
		justify-content: center;
	}

	.clear-btn {
		background: linear-gradient(45deg, #FF9800, #FFC107);
		color: white;
		border: none;
		border-radius: 10rpx;
		height: 80rpx;
		width: 80%;
		font-size: 30rpx;
		font-weight: bold;
	}
</style>