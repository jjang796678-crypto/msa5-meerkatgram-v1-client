<script setup>
import { RouterLink, useRouter } from 'vue-router';

const router = useRouter();   // 뷰 라우터에서 지원하는 함수 

const redirectLogin = () => {
  // 기존 URL을 히스토리 스택에 추가하고 해당 URL로 이동 
  router.push('/login');      // useRouter.push('/login'); 와 같은 코드 
}

const redirectSignup = () => {
  router.push('/sign-up');
}

</script>

<template>
  <header class="header">
    <RouterLink class="logo" to="/">Meerkatgram</RouterLink>
    <div class="header-actions">
      <button 
        class="btn btn-small btn-outline"
        @click="redirectLogin()"
        >로그인</button>

      <button 
        class="btn"
        @click="redirectSignup()"
        >회원가입</button>
    </div>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: var(--width-wide);
  margin: 0 auto;
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--color-border);
}
.logo {
  font-size: 22px;
  font-weight: 800;
  text-decoration: none;
  letter-spacing: -0.02em;
}
.header-actions {
  display: flex;
  gap: var(--space-2);
}
</style>
