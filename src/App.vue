<script setup>
import { ref } from 'vue'
import axios from 'axios'

const file = ref(null)
const apiKey = ref('')
const asrContent = ref('')
const uploading = ref(false)
const uploadProgress = ref(0)
const uploadText = ref('')
const error = ref('')
const showApiKey = ref(false)

const ASR_API_BASE_URL = 'https://api.siliconflow.cn/v1'
const ASR_MODEL_NAME = 'FunAudioLLM/SenseVoiceSmall'

const handleFileChange = (e) => {
  const selectedFile = e.target.files[0]
  if (!selectedFile) {
    file.value = null
    return
  }
  if (!selectedFile.type.startsWith('audio/')) {
    error.value = '请选择有效的音频文件'
    uploadText.value = ''
    file.value = null
    e.target.value = null
    return
  }
  file.value = selectedFile
  error.value = ''
  uploadText.value = ''
  asrContent.value = ''
  uploadProgress.value = 0
}

const uploadFile = async () => {
  if (!file.value) {
    error.value = '请先选择一个音频文件。'
    return
  }

  uploadText.value = '转换中...'
  uploading.value = true
  uploadProgress.value = 0
  error.value = ''
  asrContent.value = ''
  let responseObj = null

  const formData = new FormData()
  formData.append('file', file.value)

  try {
    responseObj = await axios.post(`${ASR_API_BASE_URL}/audio/transcriptions`, formData, {
      headers: {
        'Content-Type': 'multipart/form-data',
        'Authorization': `Bearer ${apiKey.value}`
      },
      params: {
        model: ASR_MODEL_NAME
      },
      onUploadProgress: (progressEvent) => {
        if (progressEvent.total) {
          uploadProgress.value = Math.round(
            (progressEvent.loaded * 100) / progressEvent.total
          )
        }
      }
    })

    if (responseObj.status === 200) {
      uploadText.value = '转换完成'
      asrContent.value = filterEmojis(responseObj.data.text)
    } else {
      error.value = `上传失败: 服务返回状态码 ${responseObj.status}`
      uploadText.value = '转换失败'
    }
  } catch (err) {
    console.error('ASR Upload Error:', err)
    error.value = '上传失败: ' + (err.response?.data?.error?.message || err.response?.data?.message || err.message || '未知错误')
    uploadText.value = '转换失败'
  } finally {
    uploading.value = false
    if (uploadProgress.value < 100 && !error.value && responseObj?.status === 200) {
      uploadProgress.value = 100
    }
  }
}

const filterEmojis = (text) => {
  const emojiRegex = /[\u{1F600}-\u{1F64F}]|[\u{1F300}-\u{1F5FF}]|[\u{1F680}-\u{1F6FF}]|[\u{1F700}-\u{1F77F}]|[\u{1F780}-\u{1F7FF}]|[\u{1F800}-\u{1F8FF}]|[\u{1F900}-\u{1F9FF}]|[\u{1FA00}-\u{1FA6F}]|[\u{1FA70}-\u{1FAFF}]|[\u{2600}-\u{26FF}]|[\u{2700}-\u{27BF}]/gu
  return text.replace(emojiRegex, '')
}

const getStatusClass = () => {
  if (error.value) return 'error'
  if (uploadText.value === '转换完成') return 'success'
  return 'processing'
}

const getStatusIcon = () => {
  if (error.value) return '❌'
  if (uploadText.value === '转换完成') return '✅'
  return '⏳'
}

const toggleApiKeyVisibility = () => {
  showApiKey.value = !showApiKey.value
}

const formatFileSize = (bytes) => {
  if (bytes === 0) return '0 B'

  const k = 1024
  const sizes = ['B', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))

  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}

const copyResult = async () => {
  try {
    await navigator.clipboard.writeText(asrContent.value)
    alert('已复制到剪贴板')
  } catch (err) {
    console.error('复制失败:', err)
  }
}
</script>

<template>
  <div id="app">
    <div class="container">
      <div class="header">
        <div class="logo">
          <div class="logo-icon">🎙️</div>
          <h1 class="title">语音转文字</h1>
        </div>
        <p class="subtitle">智能语音识别 · 硅基流动 API</p>
      </div>

      <div class="card">
        <div class="form-group">
          <label class="label">
            <span class="label-icon">🔑</span>
            硅基流动APIKEY
          </label>
          <div class="input-wrapper">
            <input :type="showApiKey ? 'text' : 'password'" v-model="apiKey" placeholder="请输入硅基流动 API Key"
              class="input-field" />
            <button @click="toggleApiKeyVisibility" class="toggle-btn" type="button">
              {{ showApiKey ? '🙈' : '👁️' }}
            </button>
          </div>
        </div>

        <div class="form-group">
          <label class="label">
            <span class="label-icon">📁</span>
            上传音频文件
          </label>
          <div class="file-upload-area">
            <input type="file" accept="audio/*" @change="handleFileChange" class="file-input" id="file-input" />
            <label for="file-input" class="file-label">
              <div class="file-icon">📤</div>
              <div v-if="!file" class="file-text">
                <div class="file-main">点击选择音频文件</div>
                <div class="file-sub">支持 MP3、WAV、M4A 等格式</div>
              </div>
              <div v-else class="file-text">
                <div class="file-main">{{ file.name }}</div>
                <div class="file-sub">{{ formatFileSize(file.size) }}</div>
              </div>
            </label>
          </div>
        </div>

        <button @click="uploadFile" :disabled="!file || uploading" class="upload-btn" :class="{ 'loading': uploading }">
          <span v-if="!uploading">🚀 开始转录</span>
          <span v-else>⏳ 转录中...</span>
        </button>

        <div v-if="uploading && uploadProgress !== 100" class="progress-container">
          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: uploadProgress + '%' }"></div>
          </div>
          <div class="progress-text">上传中... {{ uploadProgress }}%</div>
        </div>

        <div v-if="uploadText" class="status-message" :class="getStatusClass()">
          <span class="status-icon">{{ getStatusIcon() }}</span>
          {{ uploadText }}
        </div>

        <div v-if="error && !uploadText" class="error-message">
          <span class="error-icon">❌</span>
          {{ error }}
        </div>
      </div>

      <div class="card result-card">
        <div class="result-header">
          <h3 class="result-title">
            <span class="result-icon">📝</span>
            语音转文字结果
          </h3>
          <div v-if="asrContent" class="result-actions">
            <button @click="copyResult" class="copy-btn">📋 复制</button>
          </div>
        </div>
        <div class="result-content" :class="{ 'empty': !asrContent }">
          {{ asrContent || '请先上传音频以生成文字' }}
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

#app {
  min-height: 100vh;
  background: #f2f2f7;
  font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text', 'Helvetica Neue', sans-serif;
  padding: 2rem 1rem;
}

.container {
  max-width: 600px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 3rem;
}

.logo {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 0.5rem;
}

.logo-icon {
  font-size: 3rem;
}

.title {
  color: #1c1c1e;
  font-size: 2.5rem;
  font-weight: 600;
  margin: 0;
  letter-spacing: -0.02em;
}

.subtitle {
  color: #8e8e93;
  font-size: 1rem;
  margin: 0;
  font-weight: 400;
}

.card {
  background: white;
  border-radius: 16px;
  padding: 24px;
  margin-bottom: 20px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 0.5px solid #d1d1d6;
}

.form-group {
  margin-bottom: 24px;
}

.label {
  display: flex;
  align-items: center;
  font-weight: 500;
  color: #1c1c1e;
  margin-bottom: 8px;
  font-size: 15px;
}

.label-icon {
  margin-right: 8px;
  font-size: 16px;
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-field {
  width: 100%;
  padding: 12px 50px 12px 16px;
  border: 1px solid #d1d1d6;
  border-radius: 10px;
  font-size: 16px;
  transition: all 0.2s ease;
  background: #ffffff;
  box-sizing: border-box;
}

.input-field:focus {
  outline: none;
  border-color: #007aff;
  box-shadow: 0 0 0 3px rgba(0, 122, 255, 0.1);
}

.toggle-btn {
  position: absolute;
  right: 12px;
  background: none;
  border: none;
  font-size: 16px;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: all 0.2s ease;
}

.toggle-btn:hover {
  background: #f2f2f7;
}

.toggle-btn:active {
  transform: scale(0.95);
}

.file-upload-area {
  position: relative;
}

.file-input {
  display: none;
}

.file-label {
  display: flex;
  align-items: center;
  padding: 20px;
  border: 1px dashed #d1d1d6;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s ease;
  background: #f9f9f9;
}

.file-label:hover {
  border-color: #007aff;
  background: #f0f8ff;
}

.file-icon {
  font-size: 24px;
  margin-right: 16px;
  color: #8e8e93;
}

.file-text {
  flex: 1;
}

.file-main {
  font-weight: 500;
  color: #1c1c1e;
  margin-bottom: 4px;
  font-size: 15px;
}

.file-sub {
  font-size: 13px;
  color: #8e8e93;
}

.upload-btn {
  width: 100%;
  padding: 14px 24px;
  background: #007aff;
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  margin-top: 12px;
}

.upload-btn:hover:not(:disabled) {
  background: #0056b3;
}

.upload-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.upload-btn.loading {
  animation: pulse 2s infinite;
}

@keyframes pulse {

  0%,
  100% {
    opacity: 0.4;
  }

  50% {
    opacity: 1;
  }
}

.progress-container {
  margin-top: 16px;
}

.progress-bar {
  width: 100%;
  height: 4px;
  background: #e5e5ea;
  border-radius: 2px;
  overflow: hidden;
  margin-bottom: 8px;
}

.progress-fill {
  height: 100%;
  background: #007aff;
  transition: width 0.3s ease;
  border-radius: 2px;
}

.progress-text {
  text-align: center;
  font-size: 14px;
  font-weight: 400;
  color: #8e8e93;
}

.status-message {
  display: flex;
  align-items: center;
  padding: 12px 16px;
  border-radius: 8px;
  margin-top: 16px;
  font-weight: 400;
  font-size: 15px;
}

.status-message.success {
  background: #d1f2eb;
  color: #00796b;
}

.status-message.error {
  background: #ffebee;
  color: #d32f2f;
}

.status-message.processing {
  background: #e3f2fd;
  color: #1976d2;
}

.status-icon {
  margin-right: 8px;
}

.error-message {
  display: flex;
  align-items: center;
  padding: 12px 16px;
  background: #ffebee;
  color: #d32f2f;
  border-radius: 8px;
  margin-top: 16px;
  font-weight: 400;
  font-size: 15px;
}

.error-icon {
  margin-right: 8px;
}

.result-card {
  background: white;
  border-radius: 16px;
  padding: 0;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 0.5px solid #d1d1d6;
}

.result-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  border-bottom: 0.5px solid #d1d1d6;
  background: #f9f9f9;
}

.result-title {
  display: flex;
  align-items: center;
  color: #1c1c1e;
  font-size: 17px;
  font-weight: 500;
  margin: 0;
}

.result-icon {
  margin-right: 8px;
  font-size: 18px;
}

.result-actions {
  display: flex;
  gap: 8px;
}

.copy-btn {
  padding: 8px 16px;
  background: #f2f2f7;
  color: #007aff;
  border: 1px solid #d1d1d6;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.copy-btn:hover {
  background: #e5e5ea;
}

.result-content {
  padding: 20px 24px;
  background: #ffffff;
  min-height: 120px;
  max-height: 300px;
  overflow-y: auto;
  font-size: 15px;
  line-height: 1.6;
  white-space: pre-wrap;
  color: #1c1c1e;
}

.result-content.empty {
  color: #8e8e93;
  font-style: normal;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Responsive Design */
@media (max-width: 768px) {
  #app {
    padding: 16px;
  }

  .title {
    font-size: 28px;
  }

  .logo-icon {
    font-size: 48px;
  }

  .card {
    padding: 20px;
    margin-bottom: 16px;
  }

  .file-label {
    padding: 16px;
  }

  .file-icon {
    font-size: 20px;
  }

  .result-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
    padding: 16px 20px;
  }

  .result-content {
    padding: 16px 20px;
  }

  .result-actions {
    width: 100%;
  }

  .copy-btn {
    flex: 1;
    text-align: center;
  }
}
</style>
