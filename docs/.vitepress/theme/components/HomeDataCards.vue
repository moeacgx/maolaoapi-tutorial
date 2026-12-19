<script setup>
import { onUnmounted, ref } from "vue";
import { withBase } from "vitepress";

const endpoints = [
  { label: "主用", url: "https://api.maolaoapi.cc/v1" },
  { label: "备用", url: "https://api.maolaoapi.com/v1" },
];

const tools = [
  { name: "Claude Code", icon: "claude.ico", path: "claude-code" },
  { name: "Codex CLI", icon: "codex.svg", path: "codex-cli" },
  { name: "OpenClaw", icon: "openclaw.svg", path: "openclaw" },
  { name: "CC Switch", icon: "cc-switch.png", path: "cc-switch" },
  { name: "Cherry Studio", icon: "cherry.png", path: "cherry-studio" },
  { name: "Chatbox", icon: "chatbox.ico", path: "chatbox" },
];

const topics = [
  {
    title: "新手入门",
    links: [
      { text: "创建 API Key", link: "/api-key" },
      { text: "选择接入工具", link: "/tools/choose-tool" },
      { text: "手机端接入", link: "/tools/mobile" },
      { text: "常见问题排查", link: "/tools/troubleshooting" },
    ],
  },
  {
    title: "API 与开发",
    links: [
      { text: "OpenAI 兼容接口", link: "/tools/openai-compatible" },
      { text: "异步生图任务", link: "/images-tasks" },
      { text: "TypeSafe / Jev API", link: "/typesafe-jev" },
      { text: "LangChain 与 SDK", link: "/tools/langchain-sdk" },
    ],
  },
  {
    title: "账户与计费",
    links: [
      { text: "计费与额度", link: "/billing-quota" },
      { text: "账户与订阅", link: "/account/" },
      { text: "充值余额", link: "/account/recharge" },
      { text: "订单与发票", link: "/account/orders-invoices" },
    ],
  },
];

const notice = ref(null);
let noticeTimer;

async function copyAddress(url) {
  try {
    await navigator.clipboard.writeText(url);
    notice.value = { url, text: "已复制" };
  } catch {
    notice.value = { url, text: "请选中地址手动复制" };
  }
  clearTimeout(noticeTimer);
  noticeTimer = setTimeout(() => {
    notice.value = null;
  }, 2200);
}

onUnmounted(() => clearTimeout(noticeTimer));
</script>

<template>
  <section class="ml-endpoints" aria-labelledby="api-base">
    <h2 id="api-base">OpenAI 兼容地址</h2>
    <div v-for="{ label, url } in endpoints" :key="url" class="ml-endpoint">
      <span>{{ label }}</span>
      <code>{{ url }}</code>
      <button
        type="button"
        class="ml-copy"
        :aria-label="'复制' + label + ' API 地址'"
        :title="'复制' + label + '地址'"
        @click="copyAddress(url)"
      ></button>
      <span role="status" class="ml-copy-notice">{{ notice?.url === url ? notice.text : '' }}</span>
    </div>
  </section>

  <section class="ml-tools" aria-labelledby="popular-tools">
    <div class="ml-section-heading">
      <h2 id="popular-tools">常用工具</h2>
      <a :href="withBase('/tools/')">全部工具<span class="vpi-arrow-right" aria-hidden="true"></span></a>
    </div>
    <div class="ml-tool-list">
      <a v-for="tool in tools" :key="tool.path" :href="withBase('/tools/' + tool.path)">
        <img :src="withBase('/tool-icons/' + tool.icon)" alt="" width="28" height="28" />
        {{ tool.name }}
      </a>
    </div>
  </section>

  <nav class="ml-topics" aria-label="按主题浏览文档">
    <section v-for="topic in topics" :key="topic.title">
      <h2>{{ topic.title }}</h2>
      <a v-for="item in topic.links" :key="item.link" :href="withBase(item.link)">
        {{ item.text }}
        <span class="vpi-chevron-right" aria-hidden="true"></span>
      </a>
    </section>
  </nav>
</template>
