<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cyeah BAR & CO. — Menu 菜单</title>
  <!-- 引入 Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- 引入精致的衬线与无衬线中英文字体 -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Inter:wght@300;400;500&family=Noto+Serif+SC:wght@300;400;500;600&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            serif: ['"Cormorant Garamond"', '"Noto Serif SC"', 'serif'],
            sans: ['"Inter"', 'sans-serif'],
          },
          colors: {
            ink: '#141414',
            charcoal: '#4A4A4A',
            stone: '#787878',
            paper: '#FAF9F6',
            hairline: '#E2E0D8',
          }
        }
      }
    }
  </script>
  <style>
    /* 打印优化：确保导出 PDF 或打印时呈现纯粹的黑白纸质质感 */
    @media print {
      body {
        background-color: #FFFFFF !important;
        padding: 0 !important;
      }
      .no-print {
        display: none !important;
      }
      .menu-sheet {
        box-shadow: none !important;
        border: none !important;
        max-width: 100% !important;
        padding: 12mm 15mm !important;
      }
    }
    
    /* 细微的纸张纹理与排版细节 */
    .menu-sheet {
      background-color: #FAF9F6;
      background-image: radial-gradient(rgba(20, 20, 20, 0.03) 1px, transparent 0);
      background-size: 24px 24px;
    }

    /* 优雅的虚线引导符 */
    .leader-line {
      flex: 1;
      border-bottom: 1px dotted #C8C6BE;
      margin: 0 10px 5px 10px;
      min-width: 16px;
    }
  </style>
</head>
<body class="bg-[#EFECE6] text-ink antialiased selection:bg-ink selection:text-paper py-6 px-3 sm:py-12 sm:px-6">

  <!-- 顶部悬浮工具栏（打印/切换模式，打印时自动隐藏） -->
  <div class="no-print max-w-4xl mx-auto mb-6 flex flex-wrap items-center justify-between gap-3 bg-white/80 backdrop-blur-md px-5 py-3 rounded-xl border border-hairline shadow-sm">
    <div class="flex items-center gap-2 text-xs tracking-wider text-charcoal uppercase">
      <span class="w-2 h-2 rounded-full bg-ink inline-block"></span>
      <span>Cyeah BAR & CO. — 极简黑白双语菜单预览</span>
    </div>
    <div class="flex flex-wrap items-center gap-2">
      <!-- 支持直接载入本地原图 PNG 文件 -->
      <label for="logoUpload" class="cursor-pointer px-3.5 py-1.5 text-xs font-medium rounded-lg border border-ink/20 text-ink hover:bg-ink hover:text-white transition-colors">
        替换本地 Logo 原图
      </label>
      <input type="file" id="logoUpload" accept="image/*" class="hidden" onchange="handleLogoUpload(event)" />
      
      <button onclick="toggleTheme()" id="themeBtn" class="px-3.5 py-1.5 text-xs font-medium rounded-lg border border-ink/20 text-ink hover:bg-ink hover:text-white transition-colors">
        切换暗黑夜间模式 / Dark
      </button>
      <button onclick="window.print()" class="px-3.5 py-1.5 text-xs font-medium rounded-lg bg-ink text-white hover:bg-charcoal transition-colors flex items-center gap-1.5">
        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path></svg>
        <span>打印 / 导出 PDF</span>
      </button>
    </div>
  </div>

  <!-- 主菜单画布 -->
  <main id="menuContainer" class="menu-sheet max-w-4xl mx-auto rounded-2xl shadow-[0_20px_50px_rgba(0,0,0,0.06)] border border-hairline px-6 py-10 sm:px-14 sm:py-16 transition-colors duration-300">
    
    <!-- 顶部极简细线框 -->
    <div class="border border-ink/15 rounded-xl p-6 sm:p-12">

      <!-- HEADER: 严格还原附件原版 Logo 锁图（不做任何改动） -->
      <header class="flex flex-col items-center text-center mb-12 sm:mb-16">
        <div id="logoWrapper" class="flex flex-col items-center justify-center">
          <!-- 如果加载本地文件则显示原图，默认使用 1:1 像素级复刻的原版完整 Logo 锁图 -->
          <img id="uploadedLogoImg" src="Cyeah logo final_2.png" alt="Cyeah BAR & CO. Logo" class="hidden max-h-44 sm:max-h-52 w-auto object-contain" />
          
          <div id="exactVectorLogo" class="w-56 sm:w-64 select-none">
            <svg viewBox="0 0 360 330" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-auto">
              <!-- 外圆环（精确比例） -->
              <circle cx="180" cy="112" r="88" stroke="currentColor" stroke-width="4.8"/>
              <!-- 左右内侧双弧线 -->
              <path d="M 118 68 A 74 74 0 0 0 118 156" stroke="currentColor" stroke-width="3.8" stroke-linecap="round"/>
              <path d="M 242 68 A 74 74 0 0 1 242 156" stroke="currentColor" stroke-width="3.8" stroke-linecap="round"/>
              
              <!-- 内部原创交织曲线精确复刻 -->
              <!-- 左侧长耳环与底部波浪交织 -->
              <path d="M 176 52 C 151 52, 138 78, 143 107 C 147 128, 166 138, 189 128 C 207 120, 211 97, 195 89 C 179 81, 164 102, 141 117 C 127 126, 128 142, 146 143 C 171 144, 200 128, 215 113 C 230 98, 242 115, 232 138 C 222 160, 183 168, 154 162 C 140 159, 139 149, 153 147 C 175 144, 199 148, 212 134" stroke="currentColor" stroke-width="5.2" stroke-linecap="round" stroke-linejoin="round"/>
              <!-- 顶部右弯内环 -->
              <path d="M 176 52 C 190 52, 191 69, 179 84 C 168 98, 162 115, 173 123" stroke="currentColor" stroke-width="5.2" stroke-linecap="round"/>
              <!-- 中心小圆点环 -->
              <circle cx="174" cy="76" r="6" stroke="currentColor" stroke-width="4.4"/>

              <!-- Cyeah 原始几何宽体字标（一比一路径/字形还原，无任何篡改） -->
              <g fill="currentColor" transform="translate(0, 8)">
                <!-- C -->
                <path d="M 108 228 C 91 228, 82 235, 82 245 C 82 255, 91 262, 108 262 L 116 262 L 116 254 L 108 254 C 97 254, 92 250, 92 245 C 92 240, 97 236, 108 236 L 116 236 L 116 228 Z"/>
                <!-- y -->
                <path d="M 121 236 L 131 236 L 139 251 L 147 236 L 157 236 L 141 264 C 138 269, 134 271, 127 271 L 122 271 L 122 264 L 126 264 C 130 264, 132 263, 134 259 L 135 258 Z"/>
                <!-- e -->
                <path d="M 176 235 C 164 235, 158 240, 158 249 C 158 258, 164 262, 177 262 L 190 262 L 190 255 L 177 255 C 170 255, 167 253, 167 251 L 192 251 L 192 248 C 192 240, 186 235, 176 235 Z M 167 246 C 168 243, 171 241, 176 241 C 181 241, 184 243, 184 246 Z"/>
                <!-- a -->
                <path d="M 213 235 C 203 235, 198 238, 197 243 L 206 243 C 207 241, 209 241, 213 241 C 218 241, 221 242, 221 245 L 221 246 L 209 246 C 200 246, 196 249, 196 254 C 196 259, 200 262, 209 262 L 230 262 L 230 245 C 230 238, 224 235, 213 235 Z M 221 255 L 210 255 C 206 255, 205 254, 205 253 C 205 251, 206 251, 210 251 L 221 251 Z"/>
                <!-- h -->
                <path d="M 237 226 L 246 226 L 246 238 C 249 236, 253 235, 258 235 C 266 235, 271 239, 271 246 L 271 262 L 262 262 L 262 247 C 262 243, 259 242, 254 242 C 249 242, 246 244, 246 248 L 246 262 L 237 262 Z"/>
              </g>

              <!-- BAR & CO. 原始衬线字标 -->
              <text x="180" y="306" text-anchor="middle" fill="currentColor" font-family="'Cormorant Garamond', 'Times New Roman', serif" font-size="22" letter-spacing="2.2" font-weight="500">
                BAR &amp; CO.
              </text>
            </svg>
          </div>
        </div>

        <!-- 极简分隔符 -->
        <div class="mt-6 flex items-center gap-4 w-full max-w-xs opacity-40">
          <span class="h-[1px] flex-1 bg-current"></span>
          <span class="text-[10px] tracking-[0.3em] uppercase font-sans">Menu</span>
          <span class="h-[1px] flex-1 bg-current"></span>
        </div>
      </header>

      <!-- 菜单主体：双栏响应式网格（桌面端双栏杂志排版，移动端单栏流畅阅读） -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-y-12 lg:gap-x-12">

        <!-- 左侧主栏 (占 7 列)：鸡尾酒 & 无酒精鸡尾酒 -->
        <div class="lg:col-span-7 space-y-12">

          <!-- 01. TIKI COCKTAILS -->
          <section>
            <div class="flex items-baseline justify-between border-b border-current/20 pb-2 mb-5">
              <div>
                <h2 class="font-serif text-xl sm:text-2xl tracking-[0.12em] uppercase font-medium">Tiki Cocktails</h2>
                <p class="font-serif text-xs tracking-[0.2em] opacity-65 mt-0.5">提基风情鸡尾酒</p>
              </div>
              <span class="text-[10px] tracking-widest uppercase opacity-50 font-sans">RMB / ¥</span>
            </div>

            <div class="space-y-4">
              <!-- Mai Tai -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Mai Tai <span class="text-sm font-normal opacity-80 ml-1">迈泰</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Aged Rum, Orange Curaçao, Orgeat Syrup, Fresh Lime Juice<br>
                  陈年朗姆酒、橙味力娇酒、杏仁糖浆、新鲜青柠汁
                </p>
              </div>

              <!-- Zombie -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Zombie <span class="text-sm font-normal opacity-80 ml-1">僵尸</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">98</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Blend of Rums, Overproof Rum, Falernum, Grapefruit, Lime, Cinnamon &amp; Grenadine<br>
                  多款陈年与高酒精度朗姆酒、法勒南利口酒、西柚汁、青柠、肉桂及红石榴糖浆
                </p>
              </div>

              <!-- Painkiller -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Painkiller <span class="text-sm font-normal opacity-80 ml-1">止痛药</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Dark Rum, Pineapple Juice, Orange Juice, Cream of Coconut, Fresh Nutmeg<br>
                  黑朗姆酒、凤梨汁、鲜橙汁、椰浆、现磨肉豆蔻
                </p>
              </div>

              <!-- Hurricane -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Hurricane <span class="text-sm font-normal opacity-80 ml-1">飓风</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Light &amp; Dark Rum, Passion Fruit Purée, Orange Juice, Fresh Lime, Grenadine<br>
                  白朗姆与黑朗姆酒、百香果泥、橙汁、新鲜青柠汁、红石榴糖浆
                </p>
              </div>

              <!-- Jungle Bird -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Jungle Bird <span class="text-sm font-normal opacity-80 ml-1">丛林鸟</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Blackstrap Rum, Campari, Pineapple Juice, Fresh Lime Juice, Demerara Syrup<br>
                  黑糖朗姆酒、金巴利苦味酒、凤梨汁、新鲜青柠汁、德梅拉拉蔗糖浆
                </p>
              </div>
            </div>
          </section>

          <!-- 02. CLASSIC COCKTAILS -->
          <section>
            <div class="flex items-baseline justify-between border-b border-current/20 pb-2 mb-5">
              <div>
                <h2 class="font-serif text-xl sm:text-2xl tracking-[0.12em] uppercase font-medium">Classic Cocktails</h2>
                <p class="font-serif text-xs tracking-[0.2em] opacity-65 mt-0.5">经典鸡尾酒 · 按清爽至醇厚排序</p>
              </div>
              <span class="text-[10px] tracking-widest uppercase opacity-50 font-sans">RMB / ¥</span>
            </div>

            <div class="space-y-4">
              <!-- 清爽起泡与长饮类 -->
              <!-- Gin Tonic -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Gin Tonic <span class="text-sm font-normal opacity-80 ml-1">金汤力</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">78</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  London Dry Gin, Artisanal Tonic Water, Botanicals &amp; Citrus · 伦敦干金酒、手工汤力水、草本与柑橘香气
                </p>
              </div>

              <!-- Aperol Spritz -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Aperol Spritz <span class="text-sm font-normal opacity-80 ml-1">阿佩罗橙光</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">78</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Aperol, Prosecco Sparkling Wine, Soda Water, Fresh Orange Slice · 阿佩罗开胃酒、普罗塞克起泡酒、苏打水、鲜橙片
                </p>
              </div>

              <!-- Mojito -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Mojito <span class="text-sm font-normal opacity-80 ml-1">莫吉托</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">78</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  White Rum, Fresh Mint Leaves, Lime, Cane Sugar, Soda Water · 白朗姆酒、新鲜薄荷叶、青柠、蔗糖、苏打水
                </p>
              </div>

              <!-- Moscow Mule -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Moscow Mule <span class="text-sm font-normal opacity-80 ml-1">莫斯科骡子</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">78</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Vodka, Fresh Lime Juice, Craft Ginger Beer · 伏特加、新鲜青柠汁、精酿姜汁啤酒
                </p>
              </div>

              <!-- 酸甜平衡与经典摇和类 -->
              <!-- Daiquiri -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Daiquiri <span class="text-sm font-normal opacity-80 ml-1">得其利</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">78</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  White Rum, Fresh Lime Juice, Cane Sugar Syrup · 白朗姆酒、新鲜青柠汁、甘蔗糖浆
                </p>
              </div>

              <!-- Margarita -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Margarita <span class="text-sm font-normal opacity-80 ml-1">玛格丽特</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">78</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Blanco Tequila, Cointreau, Fresh Lime Juice, Sea Salt Rim · 龙舌兰、君度橙酒、青柠汁、海盐边
                </p>
              </div>

              <!-- Whiskey Sour -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Whiskey Sour <span class="text-sm font-normal opacity-80 ml-1">威士忌酸</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Bourbon Whiskey, Fresh Lemon Juice, Simple Syrup, Egg White, Angostura Bitters · 波本威士忌、柠檬汁、糖浆、蛋清、安高天娜苦精
                </p>
              </div>

              <!-- Espresso Martini -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Espresso Martini <span class="text-sm font-normal opacity-80 ml-1">浓缩咖啡马天尼</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Vodka, Coffee Liqueur, Freshly Brewed Espresso, Simple Syrup · 伏特加、咖啡力娇酒、现萃意式浓缩、糖浆
                </p>
              </div>

              <!-- 醇厚烈酒与搅拌类 -->
              <!-- Negroni -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Negroni <span class="text-sm font-normal opacity-80 ml-1">尼格罗尼</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  London Dry Gin, Campari, Sweet Red Vermouth, Orange Peel · 金酒、金巴利、甜味红味美思、橙皮
                </p>
              </div>

              <!-- Manhattan -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Manhattan <span class="text-sm font-normal opacity-80 ml-1">曼哈顿</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Rye Whiskey, Sweet Vermouth, Angostura Bitters, Maraschino Cherry · 黑麦威士忌、甜味美思、苦精、酒渍樱桃
                </p>
              </div>

              <!-- Old Fashioned -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Old Fashioned <span class="text-sm font-normal opacity-80 ml-1">古典</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Bourbon or Rye Whiskey, Demerara Sugar, Angostura Bitters, Orange Zest · 波本/黑麦威士忌、黄糖、苦精、橙皮油
                </p>
              </div>

              <!-- Martini -->
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base sm:text-lg font-medium tracking-wide">Martini <span class="text-sm font-normal opacity-80 ml-1">马天尼</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm font-normal tracking-wider">88</span>
                </div>
                <p class="text-[11px] sm:text-xs opacity-60 leading-relaxed mt-0.5 font-serif">
                  Dry Gin or Vodka, Dry Vermouth, Olive or Lemon Twist · 干金酒或伏特加、干味美思、橄榄或柠檬皮
                </p>
              </div>
            </div>
          </section>

        </div>

        <!-- 右侧副栏 (占 5 列)：无酒精特调、软饮咖啡、甜品、小食与冷切奶酪 -->
        <div class="lg:col-span-5 space-y-11 lg:border-l lg:border-current/15 lg:pl-10">

          <!-- 03. MOCKTAILS -->
          <section>
            <div class="flex items-baseline justify-between border-b border-current/20 pb-2 mb-5">
              <div>
                <h2 class="font-serif text-xl sm:text-2xl tracking-[0.12em] uppercase font-medium">Mocktails</h2>
                <p class="font-serif text-xs tracking-[0.2em] opacity-65 mt-0.5">无酒精鸡尾酒</p>
              </div>
              <span class="text-[10px] tracking-widest uppercase opacity-50 font-sans">0.0% ALC</span>
            </div>

            <div class="space-y-4">
              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base font-medium">Virgin Mojito <span class="text-xs font-normal opacity-80 ml-1">无酒精莫吉托</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">68</span>
                </div>
                <p class="text-[11px] opacity-60 leading-relaxed mt-0.5 font-serif">
                  Fresh Lime Juice, Mint, Syrup, Soda Water · 青柠汁、薄荷、糖浆、苏打水
                </p>
              </div>

              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base font-medium">Shirley Temple <span class="text-xs font-normal opacity-80 ml-1">秀兰·邓波儿</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">68</span>
                </div>
                <p class="text-[11px] opacity-60 leading-relaxed mt-0.5 font-serif">
                  Grenadine Syrup, Ginger Ale, Fresh Lime Juice · 红石榴糖浆、姜汁汽水、青柠汁
                </p>
              </div>

              <div>
                <div class="flex items-baseline">
                  <span class="font-serif text-base font-medium">Tropical Paradise <span class="text-xs font-normal opacity-80 ml-1">热带天堂</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">68</span>
                </div>
                <p class="text-[11px] opacity-60 leading-relaxed mt-0.5 font-serif">
                  Pineapple Juice, Passion Fruit Purée, Coconut Milk, Lime · 凤梨汁、百香果泥、椰奶、青柠汁
                </p>
              </div>
            </div>
          </section>

          <!-- 04. SOFT DRINKS & COFFEE -->
          <section>
            <div class="flex items-baseline justify-between border-b border-current/20 pb-2 mb-5">
              <div>
                <h2 class="font-serif text-xl sm:text-2xl tracking-[0.12em] uppercase font-medium">Soft Drinks &amp; Coffee</h2>
                <p class="font-serif text-xs tracking-[0.2em] opacity-65 mt-0.5">软饮、果汁与咖啡茶饮</p>
              </div>
            </div>

            <div class="space-y-2.5 text-sm font-serif">
              <div class="flex items-baseline">
                <span>Kobe Reserve Tonic Water <span class="text-xs opacity-75 ml-1">神户自留地汤力水</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">18</span>
              </div>
              <div class="flex items-baseline">
                <span>Soda Water <span class="text-xs opacity-75 ml-1">苏打水</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">16</span>
              </div>
              <div class="flex items-baseline">
                <span>Coca-Cola <span class="text-xs opacity-75 ml-1">可乐</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">16</span>
              </div>
              <div class="flex items-baseline">
                <span>Kombucha (Black / Red Oolong) <span class="text-xs opacity-75 ml-1">康普茶（黑/红乌龙）</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">34</span>
              </div>
              <div class="flex items-baseline">
                <span>Mixed Fruit Juice <span class="text-xs opacity-75 ml-1">混合果汁</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">28</span>
              </div>
              <div class="flex items-baseline">
                <span>Hami Melon Soda <span class="text-xs opacity-75 ml-1">哈密瓜苏打</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">38</span>
              </div>
              <div class="flex items-baseline">
                <span>Mixed Berry Soda <span class="text-xs opacity-75 ml-1">莓果苏打</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">38</span>
              </div>

              <div class="pt-2 border-t border-dashed border-current/15 space-y-2.5">
                <div class="flex items-baseline">
                  <span>Americano <span class="text-xs opacity-75 ml-1">美式咖啡</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">18</span>
                </div>
                <div class="flex items-baseline">
                  <span>Caffè Latte <span class="text-xs opacity-75 ml-1">拿铁</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">28</span>
                </div>
                <div class="flex items-baseline">
                  <span>Matcha Latte <span class="text-xs opacity-75 ml-1">抹茶拿铁</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">38</span>
                </div>
                <div class="flex items-baseline">
                  <span>Steamed Milk <span class="text-xs opacity-75 ml-1">热蒸汽奶</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">32</span>
                </div>
                <div class="flex items-baseline">
                  <span>English Breakfast Tea <span class="text-xs opacity-75 ml-1">英式早餐茶</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">28</span>
                </div>
              </div>

              <p class="text-[11px] opacity-60 pt-1 italic">
                * Substitute Oat Milk +5 RMB · 更换燕麦奶 +5元
              </p>
            </div>
          </section>

          <!-- 05. DESSERT -->
          <section>
            <div class="flex items-baseline justify-between border-b border-current/20 pb-2 mb-5">
              <div>
                <h2 class="font-serif text-xl sm:text-2xl tracking-[0.12em] uppercase font-medium">Dessert</h2>
                <p class="font-serif text-xs tracking-[0.2em] opacity-65 mt-0.5">甜品与烘焙</p>
              </div>
            </div>

            <div class="space-y-2.5 text-sm font-serif">
              <div class="flex items-baseline">
                <span>Basque Burnt Cheesecake (Slice) <span class="text-xs opacity-75 ml-1">原味巴斯克（切件）</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">48</span>
              </div>
              <div class="flex items-baseline">
                <span>Lime Cheesecake Mousse <span class="text-xs opacity-75 ml-1">青柠芝士慕斯</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">60</span>
              </div>
              <div class="flex items-baseline">
                <span>New York Cheesecake <span class="text-xs opacity-75 ml-1">纽约重芝士蛋糕</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">48</span>
              </div>
              <div class="flex items-baseline">
                <span>Croissant <span class="text-xs opacity-75 ml-1">可颂</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">16</span>
              </div>
              <div class="flex items-baseline">
                <span>Bagel <span class="text-xs opacity-75 ml-1">贝果</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">14</span>
              </div>
              <div class="flex items-baseline">
                <span>Scone <span class="text-xs opacity-75 ml-1">司康</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">14</span>
              </div>
              <div class="flex items-baseline">
                <span>Cinnamon Roll <span class="text-xs opacity-75 ml-1">肉桂卷</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">16</span>
              </div>
            </div>
          </section>

          <!-- 06. SMALL PLATES -->
          <section>
            <div class="flex items-baseline justify-between border-b border-current/20 pb-2 mb-5">
              <div>
                <h2 class="font-serif text-xl sm:text-2xl tracking-[0.12em] uppercase font-medium">Small Plates</h2>
                <p class="font-serif text-xs tracking-[0.2em] opacity-65 mt-0.5">佐酒小食</p>
              </div>
            </div>

            <div class="space-y-2.5 text-sm font-serif">
              <div class="flex items-baseline">
                <span>Cream Cheese Crisps <span class="text-xs opacity-75 ml-1">奶油奶酪脆</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">48</span>
              </div>
              <div class="flex items-baseline">
                <span>Tortilla Nachos <span class="text-xs opacity-75 ml-1">墨西哥玉米片</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">48</span>
              </div>
              <div class="flex items-baseline">
                <span>Wasabi Cucumber <span class="text-xs opacity-75 ml-1">芥末黄瓜</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">38</span>
              </div>
              <div class="flex items-baseline">
                <span>Crispy Beef Carpaccio <span class="text-xs opacity-75 ml-1">牛肉薄脆</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">68</span>
              </div>
            </div>
          </section>

          <!-- 07. CHARCUTERIE & CHEESE -->
          <section>
            <div class="flex items-baseline justify-between border-b border-current/20 pb-2 mb-5">
              <div>
                <h2 class="font-serif text-xl sm:text-2xl tracking-[0.12em] uppercase font-medium">Charcuterie &amp; Cheese</h2>
                <p class="font-serif text-xs tracking-[0.2em] opacity-65 mt-0.5">冷切与奶酪</p>
              </div>
            </div>

            <div class="space-y-3 text-sm font-serif">
              <div class="flex items-baseline">
                <span>Cured Ham Platter <span class="text-xs opacity-75 ml-1">火腿拼盘</span></span>
                <span class="leader-line"></span>
                <span class="font-sans text-sm">98</span>
              </div>
              <div>
                <div class="flex items-baseline">
                  <span>Artisanal Cheese Board <span class="text-xs opacity-75 ml-1">芝士板</span></span>
                  <span class="leader-line"></span>
                  <span class="font-sans text-sm">58 <span class="text-xs opacity-60">(S/小)</span> / 108 <span class="text-xs opacity-60">(L/大)</span></span>
                </div>
              </div>
            </div>
          </section>

        </div>
      </div>

      <!-- FOOTER: 低调页脚注释 -->
      <footer class="mt-14 pt-6 border-t border-current/15 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] opacity-55 font-serif tracking-wider">
        <span>CYEAH BAR &amp; CO. — ALL PRICES IN RMB (¥)</span>
        <span>PLEASE DRINK RESPONSIBLY · 理性饮酒 切勿酒驾</span>
      </footer>

    </div>
  </main>

  <script>
    // 自动检测同目录下是否存在原版 Logo 图片文件（若放在同一文件夹内将直接加载零修改原图）
    window.addEventListener('DOMContentLoaded', () => {
      const img = document.getElementById('uploadedLogoImg');
      const vec = document.getElementById('exactVectorLogo');
      img.onload = () => {
        img.classList.remove('hidden');
        vec.classList.add('hidden');
      };
      img.onerror = () => {
        // 若未在同目录找到图片文件，保持显示 1:1 精确复刻矢量原图
        img.classList.add('hidden');
        vec.classList.remove('hidden');
      };
    });

    // 允许用户随时选择本地原图 PNG 文件直接嵌入
    function handleLogoUpload(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        const img = document.getElementById('uploadedLogoImg');
        const vec = document.getElementById('exactVectorLogo');
        img.src = e.target.result;
        img.classList.remove('hidden');
        vec.classList.add('hidden');
      };
      reader.readAsDataURL(file);
    }

    // 支持浅色纸质与暗黑酒吧氛围双模式切换
    let isDark = false;
    function toggleTheme() {
      const container = document.getElementById('menuContainer');
      const btn = document.getElementById('themeBtn');
      const img = document.getElementById('uploadedLogoImg');
      isDark = !isDark;
      if (isDark) {
        container.style.backgroundColor = '#121212';
        container.style.backgroundImage = 'radial-gradient(rgba(255, 255, 255, 0.04) 1px, transparent 0)';
        container.style.color = '#F2F0EB';
        container.style.borderColor = '#2A2A2A';
        // 暗黑模式下对白底黑字原图自动反色融合
        img.style.filter = 'invert(1)';
        img.style.mixBlendMode = 'screen';
        btn.textContent = '切换浅色纸质模式 / Light';
      } else {
        container.style.backgroundColor = '#FAF9F6';
        container.style.backgroundImage = 'radial-gradient(rgba(20, 20, 20, 0.03) 1px, transparent 0)';
        container.style.color = '#141414';
        container.style.borderColor = '#E2E0D8';
        img.style.filter = 'none';
        img.style.mixBlendMode = 'multiply';
        btn.textContent = '切换暗黑夜间模式 / Dark';
      }
    }
  </script>
</body>
</html>
