<template>
  <!-- 这是从您的静态HTML中复制并适配的内容 -->
  <div class="case-detail-view bg-slate-50 text-slate-800">
    <div class="flex max-w-screen-2xl mx-auto">
      
      <!-- 左侧边栏 (导航) -->
      <aside class="hidden lg:block w-64 flex-shrink-0 bg-white border-r border-slate-200 h-screen sticky top-0 p-6">
          <h2 class="text-xl font-bold text-blue-600 mb-6">平台指南</h2>
          <nav>
              <ul class="space-y-3">
                  <li><a href="#introduction" class="text-slate-700 hover:text-blue-600 font-medium">引言</a></li>
                  <li><a href="#quick-start" class="text-slate-700 hover:text-blue-600 font-medium">快速上手</a></li>
                  <li>
                      <a href="#features" class="text-slate-700 hover:text-blue-600 font-medium">功能亮点</a>
                      <ul class="pl-4 mt-2 space-y-2 border-l border-slate-200">
                          <li><a href="#feature-tcm" class="text-sm text-slate-500 hover:text-blue-600">中医理论支撑</a></li>
                          <li><a href="#feature-regional" class="text-sm text-slate-500 hover:text-blue-600">差异化建议</a></li>
                          <li><a href="#feature-personal" class="text-sm text-slate-500 hover:text-blue-600">个性化方案</a></li>
                      </ul>
                  </li>
              </ul>
          </nav>
      </aside>

      <!-- 中间主内容区域 -->
      <main class="flex-1 min-w-0 bg-white p-8 md:p-12 lg:p-16">
          <div class="max-w-3xl mx-auto">
              <!-- 返回按钮 -->
              <button @click="goBack" class="mb-8 text-blue-600 hover:text-blue-800 font-medium">&larr; 返回</button>
              
              <!-- 引言 -->
              <section id="introduction" class="mb-12">
                  <h1 class="text-4xl font-extrabold text-slate-900 mb-4">中医体重管理平台介绍</h1>
                  <p class="text-lg text-slate-600">
                      结合传统中医智慧与现代科技，为您提供个性化、科学的体重管理方案。我们相信，真正的健康源自身体的平衡。
                  </p>
              </section>

              <!-- 快速上手 -->
              <section id="quick-start" class="mb-12">
                  <div class="w-full h-px bg-slate-200 mb-12"></div>
                  <h2 class="text-3xl font-bold text-slate-900 mb-6">快速上手 🚀</h2>
                  <p class="text-slate-700 mb-6">
                      我们提供了最方便专业的路径，帮助您快速开始您的健康之旅。以下是一个案例对话，展示了平台的核心使用流程：
                  </p>
                  <!-- 模拟对话框 (使用图片头像的版本) -->
                  <div class="space-y-6 rounded-xl border border-slate-200 p-6 bg-slate-50 shadow-sm">
                      
                      <!-- 第1轮：用户提问 -->
                      <div class="flex justify-end items-start gap-3">
                          <div class="bg-blue-100 text-blue-800 p-4 rounded-lg rounded-br-none shadow-sm inline-block max-w-lg">
                              <p class="font-bold text-sm mb-1">用户</p>
                              <p>你好，我最近2个月体重增加了5公斤，总是感觉很累，大便有点粘。这是我的体检报告图片。我坐标上海。</p>
                              <span class="text-xs text-blue-600 opacity-70 mt-1 block">[上传了 1 个图片]</span>
                          </div>
                          <div class="w-10 h-10 rounded-full bg-slate-300 flex-shrink-0 flex items-center justify-center text-white font-bold">
                              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-user"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                          </div>
                      </div>

                      <!-- 第2轮：助手初步回应 -->
                      <div class="flex items-start gap-3">
                          <div class="w-10 h-10 rounded-full flex-shrink-0 overflow-hidden border-2 border-white shadow-md">
                              <img src="/tcm-doctor-avatar.png" alt="中医助手头像" class="w-full h-full object-cover">
                          </div>
                          <div class="bg-white text-slate-800 p-4 rounded-lg rounded-bl-none border border-slate-200 shadow-sm max-w-lg">
                              <p class="font-bold text-sm mb-1 text-blue-600">中医助手</p>
                              <p>您好，收到您的图片信息。正在为您分析，请稍候...</p>
                          </div>
                      </div>

                      <!-- 注释 -->
                      <div class="border-l-4 border-yellow-400 bg-yellow-50 text-yellow-800 p-4 my-2 rounded-r-lg max-w-xl mx-auto">
                          <p><strong class="font-semibold">【注释】</strong> 此时，AI模型正在处理您上传的病例图片，并结合您描述的症状（乏力、便粘）和地点（上海）进行综合分析。</p>
                      </div>

                      <!-- 第3轮：助手给出简化方案 -->
                      <div class="flex items-start gap-3">
                           <div class="w-10 h-10 rounded-full flex-shrink-0 overflow-hidden border-2 border-white shadow-md">
                              <img src="/tcm-doctor-avatar.png" alt="中医助手头像" class="w-full h-full object-cover">
                          </div>
                          <div class="bg-white text-slate-800 p-4 rounded-lg rounded-bl-none border border-slate-200 shadow-sm max-w-lg">
                              <p class="font-bold text-sm mb-1 text-blue-600">中医助手</p>
                              <p>分析完成。根据您的症状（乏力、便粘）及上海近期多雨湿热的气候，初步辨证您属于 <strong class="text-blue-600">“脾虚湿盛”</strong> 体质。</p>
                              <p class="mt-2">为您生成初步调理建议：</p>
                              <ul class="list-disc list-inside text-sm mt-2 space-y-1">
                                  <li><strong>早餐：</strong> 小米红枣粥 + 蒸南瓜</li>
                                  <li><strong>午餐：</strong> 莲藕炒瘦肉 + 糙米饭</li>
                                  <li><strong>晚餐：</strong> 清蒸鲈鱼 + 凉拌木耳</li>
                                  <li><strong>加餐：</strong> 柚子（两餐之间）</li>
                              </ul>
                              <p class="mt-3">此方案核心是理气活血、健脾消脂，适合您气郁血瘀的体质。请问您需要更详细的方案（含原理论明、禁忌及具体做法）吗？</p>
                          </div>
                      </div>

                      <!-- 第4轮：用户需要详细方案 -->
<div class="flex justify-end items-start gap-3">
    <div class="bg-blue-100 text-blue-800 p-3 rounded-lg rounded-br-none shadow-sm inline-block">
        <!-- 添加这一行 -->
        <p class="font-bold text-sm mb-1">用户</p>
        <p>需要</p>
    </div>
                          <div class="w-10 h-10 rounded-full bg-slate-300 flex-shrink-0 flex items-center justify-center text-white font-bold">
                              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-user"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                          </div>
                      </div>

                      <!-- 第5轮：助手给出详细方案 -->
                      <div class="flex items-start gap-3">
                           <div class="w-10 h-10 rounded-full flex-shrink-0 overflow-hidden border-2 border-white shadow-md">
                              <img src="/tcm-doctor-avatar.png" alt="中医助手头像" class="w-full h-full object-cover">
                          </div>
                          <div class="bg-white text-slate-800 p-4 rounded-lg rounded-bl-none border border-slate-200 shadow-sm max-w-2xl">
                              <p class="font-bold text-sm mb-1 text-blue-600">中医助手</p>
                              <div class="prose prose-sm max-w-none">
                                  <h4>1. 您的饮食核心原则</h4>
                                  <p>以 <strong>理气活血、健脾消脂、稳糖润燥</strong> 为总纲：</p>
                                  <ul class="pl-4">
                                      <li><strong>理气：</strong> 疏通您体内“气郁”的阻塞。</li>
                                      <li><strong>活血：</strong> 化解“血滞”的瘀堵。</li>
                                      <li><strong>健脾：</strong> 增强脾脏运化功能。</li>
                                      <li><strong>稳糖：</strong> 选择低升糖、高纤维食物。</li>
                                      <li><strong>润燥：</strong> 针对夜间燥热，搭配清热不寒凉的食材。</li>
                                  </ul>
                                  <h4>2. 关键食材推荐及中医原理</h4>
                                  <table class="w-full text-left border-collapse">
                                      <thead class="bg-slate-100">
                                          <tr><th class="p-2 border">食材</th><th class="p-2 border">中医功效</th></tr>
                                      </thead>
                                      <tbody>
                                          <tr><td class="p-2 border"><strong>熟莲藕</strong></td><td class="p-2 border">活血化瘀、健脾开胃</td></tr>
                                          <tr><td class="p-2 border"><strong>山楂 (新鲜)</strong></td><td class="p-2 border">消食化积、活血化瘀</td></tr>
                                          <tr><td class="p-2 border"><strong>薏苡仁</strong></td><td class="p-2 border">健脾渗湿、消脂减肥</td></tr>
                                          <tr><td class="p-2 border"><strong>荷叶</strong></td><td class="p-2 border">升发清阳、消脂利湿</td></tr>
                                          <tr><td class="p-2 border"><strong>佛手</strong></td><td class="p-2 border">疏肝理气、和胃止痛</td></tr>
                                          <tr><td class="p-2 border"><strong>柚子</strong></td><td class="p-2 border">理气化痰、清热润燥</td></tr>
                                      </tbody>
                                  </table>
                                  <h4>3. 一日三餐具体方案</h4>
                                  <p><strong>【早餐】小米红枣山楂粥 + 蒸南瓜</strong><br>做法: 小米红枣加水熬粥，后加山楂丁再煮5分钟；南瓜蒸15分钟。</p>
                                  <p><strong>【午餐】熟藕炒瘦肉 + 糙米饭 + 荷叶佛手茶</strong><br>做法: 橄榄油炒肉片藕片；糙米蒸熟；荷叶佛手开水泡茶。</p>
                                  <p><strong>【晚餐】清蒸鲈鱼 + 凉拌木耳芹菜 + 薏苡仁粥</strong><br>做法: 鲈鱼蒸8分钟；木耳芹菜焯水凉拌；薏苡仁梗米熬粥。</p>
                                  <h4>4. 严格遵守的饮食禁忌</h4>
                                  <ul class="pl-4">
                                      <li><strong>忌辛辣刺激：</strong> 辣椒、花椒、大蒜</li>
                                      <li><strong>忌肥甘厚味：</strong> 油炸食品、肥肉、奶油</li>
                                      <li><strong>忌寒凉生冷：</strong> 冰饮、生鱼片、冰西瓜</li>
                                      <li><strong>忌高糖食物：</strong> 甜饮料、精制糕点</li>
                                      <li><strong>忌浓茶咖啡：</strong> 耗伤肝血，影响气血运行</li>
                                  </ul>
                                  <h4>5. 重要注意事项</h4>
                                  <ul class="pl-4">
                                      <li><strong>血糖监测：</strong> 每餐测餐后2小时血糖。</li>
                                      <li><strong>活血食材限量：</strong> 山楂每日不超10颗。</li>
                                      <li><strong>反馈要求：</strong> 每周反馈体重、血糖、睡眠及排便情况。</li>
                                  </ul>
                                  <p class="mt-3 text-xs text-slate-500">此方案贴合您的中医证型与病史，执行中若有任何不适，请立即停止并反馈。</p>
                              </div>
                          </div>
                      </div>
                  </div>
              </section>

              <!-- 功能亮点 -->
              <section id="features" class="mb-12">
                  <div class="w-full h-px bg-slate-200 mb-12"></div>
                  <h2 class="text-3xl font-bold text-slate-900 mb-6">功能亮点 ✨</h2>
                  <p class="text-slate-700 mb-8">
                      我们的平台致力于提供深度、精准且人性化的服务，通过具体的对话来体验：
                  </p>
                  <ul class="space-y-8">
                      <!-- 亮点一：中医理论支撑 (添加了头像的版本) -->
                      <li id="feature-tcm" class="p-6 rounded-lg border hover:border-blue-200 bg-slate-50/50 hover:bg-blue-50 transition-all duration-200">
                          <h3 class="text-xl font-semibold text-slate-900 mb-3">🎯 中医理论支撑</h3>
                          <p class="text-slate-600 mb-4">所有的建议均非“想当然”，而是严格遵循中医理论。我们会向您解释为什么这么建议，而非盲目节食。</p>
                          <div class="space-y-4 rounded-lg border border-slate-200 bg-white p-4 shadow-inner">
                              <div class="flex justify-end items-start gap-3">
                                  <div class="bg-blue-100 text-blue-800 p-3 rounded-lg rounded-br-none text-sm max-w-md">
                                      <p class="font-bold text-xs mb-1">用户</p>
                                      <p>那我为什么不能喝牛奶呢？我看别人减肥都喝。</p>
                                  </div>
                                  <div class="w-8 h-8 rounded-full bg-slate-300 flex-shrink-0 flex items-center justify-center text-white font-bold">
                                      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-user"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                                  </div>
                              </div>
                              <div class="flex items-start gap-3">
                                  <div class="w-8 h-8 rounded-full flex-shrink-0 overflow-hidden border-2 border-white shadow-md">
                                      <img src="/tcm-doctor-avatar.png" alt="中医助手头像" class="w-full h-full object-cover">
                                  </div>
                                  <div class="bg-slate-100 text-slate-800 p-3 rounded-lg rounded-bl-none text-sm border border-slate-200 max-w-md">
                                      <p class="font-bold text-xs mb-1 text-blue-600">中医助手</p>
                                      <p>很好的问题。牛奶虽有营养，但中医认为其性“滋腻”，容易“助湿”。您本身体质偏“湿盛”，饮用牛奶可能会加重湿气，导致身体更沉重。建议您用豆浆或米汤替代。</p>
                                  </div>
                              </div>
                              <div class="border-l-4 border-yellow-400 bg-yellow-50 text-yellow-800 p-3 my-2 rounded-r-lg text-sm"><p><strong class="font-semibold">【注释】</strong> 模型会结合您的体质，解释具体食物的“性味”和“归经”，让您知其所以然。</p></div>
                          </div>
                      </li>
                      <!-- 亮点二：差异化回答 (添加了头像的版本) -->
                      <li id="feature-regional" class="p-6 rounded-lg border hover:border-blue-200 bg-slate-50/50 hover:bg-blue-50 transition-all duration-200">
                          <h3 class="text-xl font-semibold text-slate-900 mb-3">🌍 差异化回答（因时因地）</h3>
                          <p class="text-slate-600 mb-4">中医讲究“天人相应”。平台会结合您所在的 <strong class="text-blue-600">地理区域和当地的实时天气</strong> 给出差异性回答。</p>
                          <div class="space-y-4 rounded-lg border border-slate-200 bg-white p-4 shadow-inner">
                              <div class="flex justify-end items-start gap-3">
                                  <div class="bg-blue-100 text-blue-800 p-3 rounded-lg rounded-br-none text-sm max-w-md">
                                      <p class="font-bold text-xs mb-1">用户</p>
                                      <p>我出差到成都了，这几天感觉火锅吃多了，脸上长痘，怎么办？</p>
                                  </div>
                                  <div class="w-8 h-8 rounded-full bg-slate-300 flex-shrink-0 flex items-center justify-center text-white font-bold">
                                      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-user"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                                  </div>
                              </div>
                              <div class="border-l-4 border-yellow-400 bg-yellow-50 text-yellow-800 p-3 my-2 rounded-r-lg text-sm"><p><strong class="font-semibold">【注释】</strong> 系统识别到地点“成都”（湿热）和诱因“火锅”（辛辣）。</p></div>
                              <div class="flex items-start gap-3">
                                  <div class="w-8 h-8 rounded-full flex-shrink-0 overflow-hidden border-2 border-white shadow-md">
                                      <img src="/tcm-doctor-avatar.png" alt="中医助手头像" class="w-full h-full object-cover">
                                  </div>
                                  <div class="bg-slate-100 text-slate-800 p-3 rounded-lg rounded-bl-none text-sm border border-slate-200 max-w-md">
                                      <p class="font-bold text-xs mb-1 text-blue-600">中医助手</p>
                                      <p>理解。成都是“湿热”之地，火锅多“辛辣油腻”，两者相加易导致“湿热上攻”而长痘。在您原有“健脾”方案不变的基础上，请立即暂停辛辣饮食，并建议您：</p>
                                      <ul class="list-disc list-inside text-xs mt-1 space-y-1">
                                          <li>饮用当地的竹叶青或菊花茶清热。</li>
                                          <li>饮食尽量清淡，可吃些冬瓜、苦瓜。</li>
                                      </ul>
                                  </div>
                              </div>
                          </div>
                      </li>
                      <!-- 亮点三：个性化动态方案 (添加了头像的版本) -->
                      <li id="feature-personal" class="p-6 rounded-lg border hover:border-blue-200 bg-slate-50/50 hover:bg-blue-50 transition-all duration-200">
                          <h3 class="text-xl font-semibold text-slate-900 mb-3">💡 个性化动态方案</h3>
                          <p class="text-slate-600 mb-4">
                              您的身体是在动态变化的。平台会鼓励您定期反馈，并根据您的变化动态调整方案。
                          </p>
                          
                          <!-- 示例一：失眠反馈 -->
                          <div class="space-y-4 rounded-lg border border-slate-200 bg-white p-4 shadow-inner mb-6">
                              <div class="flex justify-end items-start gap-3">
                                  <div class="bg-blue-100 text-blue-800 p-3 rounded-lg rounded-br-none text-sm max-w-md">
                                      <p class="font-bold text-xs mb-1">用户</p>
                                      <p>【每周反馈】我按照方案吃了5天薏米水，感觉人是清爽了，但晚上有点睡不着。</p>
                                  </div>
                                  <div class="w-8 h-8 rounded-full bg-slate-300 flex-shrink-0 flex items-center justify-center text-white font-bold">
                                      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-user"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                                  </div>
                              </div>
                              <div class="flex items-start gap-3">
                                  <div class="w-8 h-8 rounded-full flex-shrink-0 overflow-hidden border-2 border-white shadow-md">
                                      <img src="/tcm-doctor-avatar.png" alt="中医助手头像" class="w-full h-full object-cover">
                                  </div>
                                  <div class="bg-slate-100 text-slate-800 p-3 rounded-lg rounded-bl-none text-sm border border-slate-200 max-w-md">
                                      <p class="font-bold text-xs mb-1 text-blue-600">中医助手</p>
                                      <p>收到反馈。很高兴您感觉“清爽”了，说明“祛湿”有成效。但薏米水偏凉，若夜间饮用或过量，可能影响睡眠。</p>
                                      <p class="mt-2"><strong>方案调整：</strong></p>
                                      <ul class="list-disc list-inside text-xs mt-1 space-y-1">
                                          <li>请在下午4点前饮用薏米水。</li>
                                          <li>晚餐后可饮用一小杯（约50ml）温热的酸枣仁茶帮助安神。</li>
                                      </ul>
                                  </div>
                              </div>
                              <div class="border-l-4 border-yellow-400 bg-yellow-50 text-yellow-800 p-3 my-2 rounded-r-lg text-sm"><p><strong class="font-semibold">【注释】</strong> 平台会捕捉您的新反馈（睡不着），并立即微调方案，实现真正的动态管理。</p></div>
                          </div>

                         <!-- 示例二：熬夜反馈 (新增内容) -->
<div class="space-y-4 rounded-lg border border-slate-200 bg-white p-4 shadow-inner">
    <div class="flex justify-end items-start gap-3">
        <!-- 修改这里的类名 -->
        <div class="bg-blue-100 text-blue-800 p-3 rounded-lg rounded-br-none text-sm max-w-md">
            <p class="font-bold text-xs mb-1">用户</p>
            <p>我按照你的推荐吃了几天，感觉好多了，最近我熬夜很多，饮食需要更换吗</p>
        </div>
                              </div>
                              <div class="flex items-start gap-3">
                                  <div class="w-8 h-8 rounded-full flex-shrink-0 overflow-hidden border-2 border-white shadow-md">
                                      <img src="/tcm-doctor-avatar.png" alt="中医助手头像" class="w-full h-full object-cover">
                                  </div>
                                  <div class="bg-slate-100 text-slate-800 p-3 rounded-lg rounded-bl-none text-sm border border-slate-200 max-w-xl">
                                      <p class="font-bold text-xs mb-1 text-blue-600">中医助手</p>
                                      <p>您好，我是李大夫。熬夜最伤肝血、耗肾阴——肝主疏泄，肝血不足会加重您原本的气郁（比如情绪更容易烦躁）；肾阴被耗会让夜间燥热、口干的问题更明显，还可能反影响睡眠质量。结合您目前在广州（11月中旬，气温18-24℃，空气偏干燥）的情况，我给您熬夜后的饮食调整简化方案：</p>
                                      <ol class="list-decimal list-inside text-sm mt-2 space-y-1">
                                          <li><strong>早餐：</strong> 原小米红枣山楂粥加5g枸杞+1颗煮鸡蛋（补肝血、滋肾阴，缓解熬夜后的乏力）；</li>
                                          <li><strong>午餐：</strong> 原熟藕炒瘦肉加100g清蒸西兰花（补充维生素B族，减轻熬夜带来的神经疲劳）；</li>
                                          <li><strong>晚餐：</strong> 原薏苡仁粥加5g酸枣仁（养肝安神，改善熬夜后的入睡困难）；</li>
                                          <li><strong>加餐：</strong> 由柚子换成桑葚干10颗（补肝血、滋肾阴，升糖指数低，适配您妊娠血糖高史）。</li>
                                      </ol>
                                      <p class="mt-3">这些调整既保留了之前“理气活血、健脾消脂”的核心，又针对熬夜的损伤做了补充。请问您需要详细的调整方案（含中医原理、具体做法及禁忌）吗？</p>
                                  </div>
                              </div>
                          </div>
                      </li>
                  </ul>
              </section>

          </div>
      </main>

      <!-- 右侧边栏 (本页目录) -->
      <aside class="hidden xl:block w-64 flex-shrink-0 h-screen sticky top-0 p-6">
          <div class="mt-8">
              <h3 class="text-sm font-semibold text-slate-500 uppercase tracking-wide mb-4">本页目录</h3>
              <nav>
                  <ul class="space-y-2" id="toc">
                      <li><a href="#quick-start" class="toc-link text-sm text-slate-600 hover:text-blue-600">快速上手</a></li>
                      <li><a href="#features" class="toc-link text-sm text-slate-600 hover:text-blue-600">功能亮点</a>
                          <ul class="pl-4 mt-2 space-y-2 border-l border-slate-200">
                              <li><a href="#feature-tcm" class="toc-link text-xs text-slate-500 hover:text-blue-600">中医理论支撑</a></li>
                              <li><a href="#feature-regional" class="toc-link text-xs text-slate-500 hover:text-blue-600">差异化建议</a></li>
                              <li><a href="#feature-personal" class="toc-link text-xs text-slate-500 hover:text-blue-600">个性化方案</a></li>
                          </ul>
                      </li>
                  </ul>
              </nav>
          </div>
      </aside>

    </div>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();
let observer = null;

const goBack = () => {
  if (router.options.history.state.back) {
    router.go(-1);
  } else {
    router.push('/agent');
  }
};

onMounted(() => {
  const sections = document.querySelectorAll('section[id]');
  const tocLinks = document.querySelectorAll('.toc-link');

  if (sections.length === 0 || tocLinks.length === 0) {
    console.warn("未找到用于滚动监听的 sections 或 tocLinks。");
    return;
  }

  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting && entry.intersectionRatio >= 0.5) {
        const id = entry.target.id;
        
        tocLinks.forEach(link => {
          link.classList.remove('active');
        });

        const activeLink = document.querySelector(`.toc-link[href="#${id}"]`);
        
        if (activeLink) {
          activeLink.classList.add('active');
          
          const parentUl = activeLink.closest('ul');
          const parentLink = parentUl ? parentUl.previousElementSibling : null;
          
          if (parentLink && parentLink.classList.contains('toc-link')) {
            parentLink.classList.add('active');
          }
        }
      }
    });
  }, { 
    threshold: 0.5
  });

  sections.forEach(section => {
    observer.observe(section);
  });
});

onUnmounted(() => {
  if (observer) {
    observer.disconnect();
  }
});
</script>

<style scoped>
.case-detail-view {
  min-height: 100vh;
}

:deep(.toc-link.active) {
  color: #2563eb;
  font-weight: 600;
}

:deep(.prose) {
  color: #334155;
}
:deep(.prose h4) {
  font-size: 1.125rem;
  font-weight: 600;
  margin-top: 1.5em;
  margin-bottom: 0.8em;
  padding-bottom: 0.3em;
  border-bottom: 1px solid #e2e8f0;
}
:deep(.prose table) {
  margin-top: 1em;
  margin-bottom: 1em;
  font-size: 0.875rem;
}
:deep(.prose th) {
  font-weight: 600;
}
:deep(.prose td), :deep(.prose th) {
  border-color: #e2e8f0;
}
:deep(.prose ul) {
    list-style-type: disc;
}
:deep(.prose ol) {
    list-style-type: decimal;
}
</style>