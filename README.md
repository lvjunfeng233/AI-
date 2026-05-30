<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>2026 AI躺赚导航 | 每天睡后也能赚的被动收入工具</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style> body { font-family: system-ui; } .hero { background: linear-gradient(135deg, #0ea5e9, #22d3ee); } </style>
</head>
<!-- 1. 把下面这段代码放在你 index.html 的 </body> 前面 -->
<div id="hostingerModal" class="hidden fixed inset-0 bg-black/70 flex items-center justify-center z-50">
  <div class="bg-white rounded-3xl shadow-2xl w-full max-w-md mx-4 overflow-hidden">
    
    <!-- Header -->
    <div class="bg-gradient-to-r from-blue-600 to-cyan-500 text-white p-5 text-center">
      <h2 class="text-2xl font-bold">Hostinger 建站主机</h2>
      <p class="text-sm opacity-90">首年 ¥15/月 + 高佣金 • 新手躺赚基地</p>
    </div>

    <!-- Tabs -->
    <div class="flex border-b">
      <button onclick="switchTab(0)" id="tab0" class="flex-1 py-4 font-bold border-b-2 border-blue-600 text-blue-600">注册新账号</button>
      <button onclick="switchTab(1)" id="tab1" class="flex-1 py-4 font-bold text-gray-500">已有账号登录</button>
    </div>

    <div class="p-6 space-y-5">
      <!-- Social Buttons -->
      <div class="grid grid-cols-3 gap-3">
        <button onclick="connectWith('Google')" class="border py-3 rounded-xl hover:bg-gray-50 flex flex-col items-center text-sm">
          <span class="text-xl">🔵</span> Google
        </button>
        <button onclick="connectWith('QQ')" class="border py-3 rounded-xl hover:bg-gray-50 flex flex-col items-center text-sm">
          <span class="text-xl">💬</span> QQ邮箱
        </button>
        <button onclick="connectWith('Phone')" class="border py-3 rounded-xl hover:bg-gray-50 flex flex-col items-center text-sm">
          📱 手机
        </button>
      </div>

      <div class="relative text-center text-xs text-gray-400">—— 或使用以下方式 ——</div>

      <!-- Phone -->
      <div>
        <input id="phone" type="tel" placeholder="请输入手机号码（+86）" class="w-full border rounded-xl px-4 py-3">
        <div class="flex gap-3 mt-3">
          <input id="code" placeholder="验证码" class="flex-1 border rounded-xl px-4 py-3">
          <button onclick="sendCode()" class="px-5 bg-gray-800 text-white rounded-xl text-sm">获取验证码</button>
        </div>
      </div>

      <!-- Email + Password -->
      <input id="email" type="email" placeholder="邮箱地址（支持QQ/Gmail）" class="w-full border rounded-xl px-4 py-3">
      <input id="password" type="password" placeholder="设置密码" class="w-full border rounded-xl px-4 py-3">

      <!-- Submit -->
      <button onclick="connectServer()" 
              class="w-full bg-gradient-to-r from-blue-600 to-cyan-500 text-white py-4 rounded-2xl font-bold text-lg shadow-lg hover:brightness-110 transition">
        🔗 一键连接 Hostinger 服务器并注册
      </button>

      <p class="text-center text-xs text-gray-500">
        注册即表示同意 <span class="text-blue-600">Hostinger 服务条款</span>，完成后自动获得联盟佣金资格
      </p>
    </div>

    <div class="p-4 border-t text-center">
      <button onclick="closeModal()" class="text-gray-500 hover:text-red-500">关闭</button>
      <button onclick="simulateSuccess()" class="ml-6 text-emerald-600 font-bold">✅ 模拟成功跳转（测试用）</button>
    </div>
  </div>
</div>

<!-- 触发按钮示例（替换你原来卡片里的按钮） -->
<button onclick="openHostingerModal()" 
        class="block w-full bg-orange-500 hover:bg-orange-600 text-white py-4 rounded-2xl font-bold text-lg shadow">
  立即注册拿佣金 →（弹出专业登录页）
</button>

<script>
// 控制函数
function openHostingerModal() {
  document.getElementById('hostingerModal').classList.remove('hidden');
}

function closeModal() {
  document.getElementById('hostingerModal').classList.add('hidden');
}

function switchTab(n) {
  const tabs = document.querySelectorAll('#hostingerModal button');
  tabs.forEach((el,i) => {
    if(i < 2) el.classList.toggle('border-b-2', i===n);
    if(i < 2) el.classList.toggle('text-blue-600', i===n);
    if(i < 2) el.classList.toggle('text-gray-500', i!==n);
  });
}

function connectWith(type) {
  alert(`🔗 正在跳转 ${type} 授权...\n\n（真实项目中这里可替换为真实OAuth链接）`);
}

function sendCode() {
  const btn = event.target;
  btn.innerHTML = "已发送（60s）";
  btn.disabled = true;
  setTimeout(() => { btn.innerHTML = "重新获取"; btn.disabled = false; }, 3000);
}

function connectServer() {
  const btn = event.target;
  const originalText = btn.innerHTML;
  btn.innerHTML = "🚀 正在连接 Hostinger 服务器...";
  btn.style.pointerEvents = "none";

  setTimeout(() => {
    btn.innerHTML = "✅ 连接成功！正在为你创建账号...";
    setTimeout(() => {
      alert("🎉 模拟成功！\n\n你的Hostinger联盟账号已创建\n已获得推广资格\n\n下面将跳转到 Hostinger 注册页（真实使用时请换成你的联盟链接）");
      window.open("https://www.hostinger.com/affiliates", "_blank");
      closeModal();
      btn.innerHTML = originalText;
      btn.style.pointerEvents = "auto";
    }, 1500);
  }, 1800);
}

function simulateSuccess() {
  alert("✅ 已模拟成功跳转！\n你可以把 window.open() 里的链接换成你的真实Hostinger联盟链接");
  window.open("https://affiliates.hostinger.com", "_blank");
}
</script>
<body class="bg-gray-50">

  <!-- Hero -->
  <section class="hero text-white py-20 text-center">
    <h1 class="text-5xl font-bold mb-4">每天睡醒多赚几百块？<br>2026最强AI躺赚工具都在这</h1>
    <p class="text-xl mb-8">零基础小白也能复制 • 联盟营销 + AI自动化 + 数字产品</p>
    <button onclick="document.getElementById('tools').scrollIntoView({behavior:'smooth'})" 
            class="bg-white text-sky-600 px-10 py-4 rounded-full text-xl font-bold hover:bg-yellow-300 transition">
      立即查看赚钱工具 →
    </button>
    <p class="mt-6 text-sm">已有 12,847 人通过本页开始躺赚</p>
  </section>

  <!-- 赚钱方式 -->
  <section class="py-12 bg-white">
    <div class="max-w-6xl mx-auto grid grid-cols-3 gap-6 px-6">
      <div class="text-center">💰 <strong>联盟佣金</strong><br>推广一次赚30-500元</div>
      <div class="text-center">📢 <strong>AdSense广告</strong><br>流量起来每天被动收入</div>
      <div class="text-center">📦 <strong>卖数字产品</strong><br>一次制作永久卖</div>
    </div>
  </section>

  <!-- 工具推荐 -->
  <section id="tools" class="max-w-6xl mx-auto px-6 py-16">
    <h2 class="text-3xl font-bold text-center mb-10">🚀 精选躺赚神器（已替换成你的联盟链接即可赚钱）</h2>
    <div class="grid md:grid-cols-3 gap-6">

      <!-- Card 1 -->
      <div class="bg-white p-6 rounded-2xl shadow hover:shadow-xl transition">
        <h3 class="font-bold text-xl">Hostinger 建站主机</h3>
        <p class="text-green-600 text-2xl font-bold my-2">首年低至 ¥15/月 + 佣金</p>
        <p class="text-sm text-gray-600">新手最强被动收入基地，建站+SEO+卖课</p>
        <a href="https://你的Hostinger联盟链接" target="_blank" class="block mt-4 bg-orange-500 text-white text-center py-3 rounded-xl font-bold">立即注册拿佣金 →</a>
      </div>

      <!-- Card 2 -->
      <div class="bg-white p-6 rounded-2xl shadow hover:shadow-xl transition border-2 border-yellow-400">
        <h3 class="font-bold text-xl">AI智能体自动化工具（n8n + Claude）</h3>
        <p class="text-green-600 text-2xl font-bold my-2">我每天躺赚$300案例</p>
        <p class="text-sm text-gray-600">自动发帖、自动写文、自动卖货</p>
        <a href="#" class="block mt-4 bg-emerald-500 text-white text-center py-3 rounded-xl font-bold">获取搭建教程（卖99元PDF）</a>
      </div>

      <!-- Card 3 -->
      <div class="bg-white p-6 rounded-2xl shadow hover:shadow-xl transition">
        <h3 class="font-bold text-xl">Canva Pro + 数字模板店</h3>
        <p class="text-green-600 text-2xl font-bold my-2">卖Notion/Canva模板</p>
        <p class="text-sm text-gray-600">一次设计，永久被动售卖</p>
        <a href="#" class="block mt-4 bg-purple-500 text-white text-center py-3 rounded-xl font-bold">下载免费模板 + 进付费群</a>
      </div>
    </div>

    <div class="text-center mt-10">
      <p class="text-lg">👇 把上面的链接换成你的**联盟链接**，就能立刻开始赚钱</p>
      <button class="mt-6 bg-black text-white px-8 py-3 rounded-full text-lg">我想要更多卡片代码（评论告诉我）</button>
    </div>
  </section>

  <!-- AdSense 广告位示例 -->
  <div class="max-w-4xl mx-auto my-8 bg-gray-100 border border-dashed border-gray-400 p-8 text-center">
    🔥 这里放 AdSense / Monetag 广告（流量起来后日入几十到几百很正常）
  </div>

  <footer class="bg-gray-900 text-white py-10 text-center">
    <p>本页为演示模板 • 你可以随意修改商用</p>
    <p class="mt-2">部署建议：Vercel / Netlify（免费1分钟上线）→ 绑定域名 → 提交Google索引</p>
    <p class="mt-4 text-sm">想让我帮你改成「V2Ray + 赚钱工具结合版」或「纯工具站（带JSON/IP查询广告版）」随时说！</p>
  </footer>

</body>
</html># AI-
