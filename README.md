<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>اختبار اللغة الإنجليزية التجريبي | الصف الأول الإعدادي - جمهورية مصر العربية</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Cairo', 'Inter', sans-serif;
      background-color: #f4f7fb;
      color: #1e293b;
    }
    .ltr {
      direction: ltr;
      text-align: left;
      font-family: 'Inter', sans-serif;
    }
    .option-btn {
      transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .option-btn:hover:not(:disabled) {
      transform: translateY(-1px);
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.3s ease-out forwards;
    }
    @media print {
      .no-print { display: none !important; }
      body { background: #fff; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Academic Header -->
  <header class="bg-gradient-to-l from-slate-900 via-blue-950 to-slate-900 text-white shadow-lg border-b-4 border-amber-400 no-print">
    <div class="max-w-4xl mx-auto px-4 py-5 flex flex-col sm:flex-row items-center justify-between gap-4">
      <div class="flex items-center gap-3 text-center sm:text-right">
        <div class="w-12 h-12 rounded-2xl bg-amber-400/20 border border-amber-400/40 flex items-center justify-center text-2xl shrink-0">
          🎓
        </div>
        <div>
          <span class="inline-block text-xs font-bold tracking-wide uppercase bg-amber-400 text-slate-950 px-2.5 py-0.5 rounded-full mb-1">
            جمهورية مصر العربية • المرحلة الإعدادية
          </span>
          <h1 class="text-lg sm:text-2xl font-extrabold leading-tight">
            الاختبار التجريبي المتميز في اللغة الإنجليزية
          </h1>
          <p class="text-xs sm:text-sm text-blue-200">
            الصف الأول الإعدادي • شامل الأزمنة الـ 12 وقاعدة IF والكلام غير المباشر وأقسام الكلام (50 سؤالاً)
          </p>
        </div>
      </div>

      <!-- Live Score Badge -->
      <div id="header-stats" class="hidden flex items-center gap-3 bg-white/10 backdrop-blur-sm px-4 py-2 rounded-2xl border border-white/15">
        <div class="text-center">
          <div class="text-[11px] text-blue-200">الدرجة الحالية</div>
          <div class="text-lg font-extrabold text-amber-400">
            <span id="score-display">0</span> / <span id="total-display">50</span>
          </div>
        </div>
        <div class="h-8 w-px bg-white/20"></div>
        <div class="text-center">
          <div class="text-[11px] text-blue-200">تمت الإجابة</div>
          <div class="text-lg font-extrabold text-white">
            <span id="answered-display">0</span> / 50
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-4xl w-full mx-auto px-4 py-6 sm:py-8">

    <!-- Welcome / Student Name Card -->
    <section id="welcome-screen" class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-10 text-center animate-fade-in">
      <div class="w-16 h-16 mx-auto mb-4 rounded-2xl bg-blue-50 text-blue-700 flex items-center justify-center text-3xl shadow-inner">
        📝
      </div>
      <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-2">
        أهلاً بك يا بطل في الاختبار الشامل!
      </h2>
      <p class="text-slate-600 max-w-xl mx-auto text-sm sm:text-base mb-6 leading-relaxed">
        هذا الاختبار مصمم خصيصاً لطلاب <strong class="text-blue-800">الصف الأول الإعدادي</strong> لتدريبك على أهم قواعد اللغة الإنجليزية بأسلوب تفاعلي مع تصحيح فوري وشرح مبسط لكل سؤال.
      </p>

      <!-- Topics Overview Grid -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 max-w-2xl mx-auto mb-8 text-right">
        <div class="bg-slate-50 border border-slate-200/70 p-3 rounded-2xl">
          <div class="text-blue-700 font-bold text-sm">الأزمنة الـ 12</div>
          <div class="text-xs text-slate-500 mt-0.5">All 12 Tenses</div>
        </div>
        <div class="bg-slate-50 border border-slate-200/70 p-3 rounded-2xl">
          <div class="text-emerald-700 font-bold text-sm">قاعدة IF</div>
          <div class="text-xs text-slate-500 mt-0.5">0, 1st, 2nd & 3rd</div>
        </div>
        <div class="bg-slate-50 border border-slate-200/70 p-3 rounded-2xl">
          <div class="text-purple-700 font-bold text-sm">المباشر وغير المباشر</div>
          <div class="text-xs text-slate-500 mt-0.5">Direct & Indirect</div>
        </div>
        <div class="bg-slate-50 border border-slate-200/70 p-3 rounded-2xl">
          <div class="text-amber-700 font-bold text-sm">أقسام الكلام</div>
          <div class="text-xs text-slate-500 mt-0.5">Parts of Speech</div>
        </div>
      </div>

      <!-- Student Info Form -->
      <div class="max-w-md mx-auto space-y-4">
        <div class="text-right">
          <label for="student-name" class="block text-sm font-bold text-slate-700 mb-1.5">
            اكتب اسمك الثلاثي (ليظهر في شهادة التقدير النهائية):
          </label>
          <input
            type="text"
            id="student-name"
            placeholder="مثال: أحمد محمد محمود"
            class="w-full px-4 py-3.5 rounded-2xl border-2 border-slate-200 focus:border-blue-600 focus:outline-none text-slate-900 font-semibold transition"
          />
        </div>

        <button
          id="start-btn"
          class="w-full py-4 px-6 rounded-2xl bg-blue-700 hover:bg-blue-800 active:scale-[0.99] text-white font-extrabold text-lg shadow-md shadow-blue-700/20 transition cursor-pointer"
        >
          ابدأ الاختبار الآن (50 سؤالاً) 🚀
        </button>
      </div>
    </section>

    <!-- Quiz Workspace -->
    <section id="quiz-screen" class="hidden space-y-5">

      <!-- Sticky Progress & Filter Controls -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sticky top-2 z-20 no-print">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
          <div class="text-xs sm:text-sm font-bold text-slate-700">
            الطالب: <span id="display-student-name" class="text-blue-700">طالب متميز</span>
          </div>
          <div class="text-xs font-bold text-slate-500">
            نسبة الإنجاز: <span id="progress-percent" class="text-blue-700">0%</span>
          </div>
        </div>

        <!-- Progress Bar -->
        <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden mb-3.5">
          <div id="progress-bar" class="h-full bg-gradient-to-l from-blue-600 to-emerald-500 rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>

        <!-- Topic Filter Pills -->
        <div class="flex items-center gap-1.5 overflow-x-auto pb-1" id="topic-filters">
          <button data-filter="all" class="filter-btn active px-3 py-1.5 rounded-xl text-xs font-bold bg-blue-700 text-white whitespace-nowrap cursor-pointer">
            الكل (50)
          </button>
          <button data-filter="tenses" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 whitespace-nowrap cursor-pointer">
            الأزمنة الـ 12 (24)
          </button>
          <button data-filter="conditionals" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 whitespace-nowrap cursor-pointer">
            قاعدة IF (10)
          </button>
          <button data-filter="speech" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 whitespace-nowrap cursor-pointer">
            المباشر وغير المباشر (7)
          </button>
          <button data-filter="pos" class="filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 whitespace-nowrap cursor-pointer">
            أقسام الكلام (9)
          </button>
          <button data-filter="mistakes" id="filter-mistakes-btn" class="hidden filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-rose-100 text-rose-700 hover:bg-rose-200 whitespace-nowrap cursor-pointer">
            مراجعة الأخطاء فقط (<span id="mistakes-count">0</span>)
          </button>
        </div>
      </div>

      <!-- Questions Container -->
      <div id="questions-list" class="space-y-4"></div>

      <!-- Finish / Certificate Action Bar -->
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 text-center space-y-3 no-print">
        <p class="text-sm text-slate-600 font-semibold">
          هل انتهيت من الإجابة على الأسئلة؟ اضغط لعرض نتيجتك النهائية وشهادة التقدير.
        </p>
        <div class="flex flex-wrap items-center justify-center gap-3">
          <button
            id="finish-exam-btn"
            class="px-7 py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-base shadow-md shadow-emerald-600/20 transition cursor-pointer"
          >
            عرض النتيجة النهائية والشهادة 🏆
          </button>
          <button
            id="reset-top-btn"
            class="px-5 py-3.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm transition cursor-pointer"
          >
            إعادة الاختبار من البداية ↻
          </button>
        </div>
      </div>
    </section>

    <!-- Certificate & Final Summary Modal / Section -->
    <section id="result-screen" class="hidden animate-fade-in space-y-6">
      <div class="bg-white rounded-3xl shadow-md border-2 border-amber-400 p-6 sm:p-10 text-center relative overflow-hidden">
        <div class="inline-block px-4 py-1 rounded-full bg-amber-100 text-amber-900 font-extrabold text-xs mb-3">
          شهادة اجتياز الاختبار التجريبي • الصف الأول الإعدادي
        </div>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-1">
          مبارك لك يا <span id="cert-student-name" class="text-blue-700">طالبنا المتميز</span>!
        </h2>
        <p id="cert-grade-label" class="text-base sm:text-lg font-bold text-emerald-700 mb-6">
          تقدير: ممتاز مع مرتبة الشرف
        </p>

        <!-- Score Circle / Cards -->
        <div class="grid grid-cols-3 gap-3 max-w-lg mx-auto mb-6">
          <div class="bg-blue-50 border border-blue-200 rounded-2xl p-4">
            <div class="text-xs text-blue-700 font-bold">الدرجة النهائية</div>
            <div class="text-2xl sm:text-3xl font-extrabold text-blue-900 mt-1">
              <span id="cert-score">0</span><span class="text-base font-bold text-blue-600">/50</span>
            </div>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4">
            <div class="text-xs text-emerald-700 font-bold">النسبة المئوية</div>
            <div class="text-2xl sm:text-3xl font-extrabold text-emerald-800 mt-1" id="cert-percent">
              0%
            </div>
          </div>
          <div class="bg-rose-50 border border-rose-200 rounded-2xl p-4">
            <div class="text-xs text-rose-700 font-bold">إجابات خاطئة</div>
            <div class="text-2xl sm:text-3xl font-extrabold text-rose-800 mt-1" id="cert-wrong">
              0
            </div>
          </div>
        </div>

        <!-- Topic Breakdown -->
        <div id="topic-breakdown" class="max-w-xl mx-auto bg-slate-50 rounded-2xl p-4 border border-slate-200 text-right mb-6 space-y-2">
          <div class="text-xs font-extrabold text-slate-700 mb-2">تحليل الأداء حسب القواعد:</div>
          <div id="breakdown-rows" class="space-y-2 text-xs sm:text-sm"></div>
        </div>

        <!-- Action Buttons -->
        <div class="flex flex-wrap items-center justify-center gap-3 no-print">
          <button
            id="review-mistakes-btn"
            class="px-5 py-3 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm shadow transition cursor-pointer"
          >
            مراجعة الأسئلة الخاطئة 🔍
          </button>
          <button
            id="back-to-questions-btn"
            class="px-5 py-3 rounded-2xl bg-blue-700 hover:bg-blue-800 text-white font-bold text-sm shadow transition cursor-pointer"
          >
            العودة لجميع الأسئلة 📋
          </button>
          <button
            onclick="window.print()"
            class="px-5 py-3 rounded-2xl bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-sm shadow transition cursor-pointer"
          >
            طباعة الشهادة / حفظ PDF 🖨️
          </button>
          <button
            id="retake-exam-btn"
            class="px-5 py-3 rounded-2xl bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-sm transition cursor-pointer"
          >
            إعادة الاختبار ↻
          </button>
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="text-center text-xs text-slate-500 py-5 border-t border-slate-200 bg-white no-print">
    تم إعداد هذا الاختبار التفاعلي لطلاب الصف الأول الإعدادي • جمهورية مصر العربية 🇪🇬
  </footer>

  <script>
    // Complete 50 Questions Database (Preserving all 50 questions with bilingual explanations & hints)
    const QUESTIONS = [
      {
        id: 1,
        topic: "tenses",
        topicLabel: "Present Simple • المضارع البسيط",
        question: "My brother usually _______ his homework before dinner.",
        options: ["finish", "finishes", "is finishing", "finished"],
        answer: "finishes",
        hint: "كلمة usually تدل على العادة المتكررة، والفاعل مفرد (My brother).",
        rationale: "نستخدم زمن المضارع البسيط (Present Simple) للتعبير عن العادات اليومية مع كلمة usually، ونضيف -es للفعل لأن الفاعل مفرد غائب (My brother = He)."
      },
      {
        id: 2,
        topic: "tenses",
        topicLabel: "Present Continuous • المضارع المستمر",
        question: "Listen! The birds _______ sweetly in the garden right now.",
        options: ["sing", "sang", "are singing", "have sung"],
        answer: "are singing",
        hint: "كلمة Listen! و right now تدلان على حدث يقع الآن لحظة الكلام.",
        rationale: "نستخدم المضارع المستمر (am/is/are + V-ing) لأن الحدث مستمر الآن وقت الكلام كما تدل كلمات (Listen! / right now)."
      },
      {
        id: 3,
        topic: "tenses",
        topicLabel: "Present Perfect • المضارع التام",
        question: "We _______ in Cairo since 2018.",
        options: ["lived", "live", "have lived", "are living"],
        answer: "have lived",
        hint: "كلمة since متبوعة بسنة (2018) من علامات المضارع التام.",
        rationale: "نستخدم المضارع التام (have/has + P.P.) مع كلمة since للتعبير عن حدث بدأ في الماضي (2018) وما زال مستمراً حتى الآن."
      },
      {
        id: 4,
        topic: "tenses",
        topicLabel: "Present Perfect Continuous • المضارع التام المستمر",
        question: "They _______ for the bus for forty minutes, and it still hasn't arrived.",
        options: ["waited", "have been waiting", "are waiting", "had waited"],
        answer: "have been waiting",
        hint: "الحدث بدأ منذ 40 دقيقة وما زال مستمراً حتى هذه اللحظة.",
        rationale: "نستخدم المضارع التام المستمر (have/has been + V-ing) للتركيز على استمرارية الفعل لفترة زمنية (for forty minutes) حتى الحاضر."
      },
      {
        id: 5,
        topic: "tenses",
        topicLabel: "Past Simple • الماضي البسيط",
        question: "Yesterday, Salma _______ a wonderful story at school.",
        options: ["writes", "has written", "wrote", "was writing"],
        answer: "wrote",
        hint: "كلمة Yesterday تدل على حدث انتهى في الماضي.",
        rationale: "نستخدم التصريف الثاني للفعل (Past Simple: wrote) لوجود كلمة Yesterday الدالة على الماضي البسيط."
      },
      {
        id: 6,
        topic: "tenses",
        topicLabel: "Past Continuous • الماضي المستمر",
        question: "While I _______ home, it started to rain heavily.",
        options: ["walked", "was walking", "am walking", "have walked"],
        answer: "was walking",
        hint: "بعد While يأتي حدث كان مستمراً في الماضي عندما قطعه حدث آخر.",
        rationale: "نستخدم الماضي المستمر (was/were + V-ing) بعد While للتعبير عن حدث كان مستمراً في الماضي وقطعه حدث قصير في الماضي البسيط (started)."
      },
      {
        id: 7,
        topic: "tenses",
        topicLabel: "Past Perfect • الماضي التام",
        question: "By the time the train arrived, we _______ our tickets.",
        options: ["buy", "have bought", "had bought", "were buying"],
        answer: "had bought",
        hint: "شراء التذاكر تم أولاً قبل وصول القطار في الماضي.",
        rationale: "نستخدم الماضي التام (had + P.P.) للتعبير عن الحدث الأقدم الذي تم قبل حدث آخر في الماضي البسيط (arrived) بعد رابط By the time."
      },
      {
        id: 8,
        topic: "tenses",
        topicLabel: "Past Perfect Continuous • الماضي التام المستمر",
        question: "He was exhausted because he _______ in the sun for three hours.",
        options: ["worked", "has been working", "had been working", "is working"],
        answer: "had been working",
        hint: "سبب التعب في الماضي هو استمرار العمل تحت الشمس لمدة ثلاث ساعات قبله.",
        rationale: "نستخدم الماضي التام المستمر (had been + V-ing) لبيان استمرار فعل في الماضي لفترة زمنية (for three hours) قبل نتيجة في الماضي (was exhausted)."
      },
      {
        id: 9,
        topic: "tenses",
        topicLabel: "Future Simple • المستقبل البسيط",
        question: "I think Egypt _______ many new smart cities in the coming years.",
        options: ["builds", "will build", "built", "has built"],
        answer: "will build",
        hint: "عبارة I think تدل على التنبؤ في المستقبل بدون دليل مادي.",
        rationale: "نستخدم المستقبل البسيط (will + inf.) للتعبير عن التنبؤات المستقبلية بعد أفعال مثل think و expect."
      },
      {
        id: 10,
        topic: "tenses",
        topicLabel: "Future Continuous • المستقبل المستمر",
        question: "This time tomorrow, the students _______ their science exam.",
        options: ["will take", "will be taking", "took", "have taken"],
        answer: "will be taking",
        hint: "عبارة This time tomorrow تحدد وقتاً معيناً في المستقبل سيكون الحدث مستمراً فيه.",
        rationale: "نستخدم المستقبل المستمر (will be + V-ing) للتعبير عن حدث سيكون مستمراً في وقت محدد في المستقبل (This time tomorrow)."
      },
      {
        id: 11,
        topic: "tenses",
        topicLabel: "Future Perfect • المستقبل التام",
        question: "By next Friday, we _______ all the units of the English book.",
        options: ["will finish", "will have finished", "finished", "are finishing"],
        answer: "will have finished",
        hint: "كلمة By متبوعة بوقت في المستقبل تعني (بحلول ذلك الوقت سيكون الحدث قد اكتمل).",
        rationale: "نستخدم المستقبل التام (will have + P.P.) مع (By + وقت مستقبلي) للتعبير عن حدث سيكتمل قبل حلول وقت معين في المستقبل."
      },
      {
        id: 12,
        topic: "tenses",
        topicLabel: "Future Perfect Continuous • المستقبل التام المستمر",
        question: "By November, Omar _______ at this school for ten years.",
        options: ["will study", "will have been studying", "studied", "has studied"],
        answer: "will have been studying",
        hint: "يوجد هنا نقطة زمنية مستقبلية (By November) مع مدة استمرار (for ten years).",
        rationale: "نستخدم المستقبل التام المستمر (will have been + V-ing) لبيان مدة استمرار الحدث حتى نقطة زمنية معينة في المستقبل."
      },
      {
        id: 13,
        topic: "conditionals",
        topicLabel: "Zero Conditional • الحالة الصفرية لـ IF",
        question: "If you heat ice, it _______ into water.",
        options: ["turned", "will turn", "turns", "would turn"],
        answer: "turns",
        hint: "ذوبان الثلج بالتسخين حقيقة علمية ثابتة دائماً.",
        rationale: "الحالة الصفرية (Zero Conditional): للتعبير عن الحقائق العلمية نستخدم مضارع بسيط في جملة الشرط (heat) ومضارع بسيط في جواب الشرط (turns)."
      },
      {
        id: 14,
        topic: "conditionals",
        topicLabel: "First Conditional • الحالة الأولى لـ IF",
        question: "If it rains tomorrow, we _______ the picnic.",
        options: ["cancel", "will cancel", "cancelled", "would cancel"],
        answer: "will cancel",
        hint: "فعل الشرط مضارع بسيط (rains) والحدث محتمل الوقوع غداً.",
        rationale: "الحالة الأولى (First Conditional): تعبر عن احتمال في المستقبل؛ إذا جاء بعد If مضارع بسيط (rains)، يكون جواب الشرط (will + المصدر)."
      },
      {
        id: 15,
        topic: "conditionals",
        topicLabel: "Second Conditional • الحالة الثانية لـ IF",
        question: "If I _______ taller, I would join the basketball team.",
        options: ["am", "was", "were", "had been"],
        answer: "were",
        hint: "جواب الشرط يحتوي على (would + join)، وفي التخيل نستخدم were مع جميع الضمائر.",
        rationale: "الحالة الثانية (Second Conditional): تعبر عن موقف تخيلي غير حقيقي في الحاضر؛ نستخدم ماضي بسيط بعد If (وتُفضل were مع I/he/she/it) مع (would + inf.)."
      },
      {
        id: 16,
        topic: "conditionals",
        topicLabel: "Third Conditional • الحالة الثالثة لـ IF",
        question: "If she had revised her lessons well, she _______ the final test.",
        options: ["will pass", "would pass", "would have passed", "passed"],
        answer: "would have passed",
        hint: "فعل الشرط ماضي تام (had revised)، مما يدل على استحالة تغيير الماضي.",
        rationale: "الحالة الثالثة (Third Conditional): إذا جاء بعد If ماضي تام (had + P.P.)، يكون جواب الشرط (would have + P.P.)."
      },
      {
        id: 17,
        topic: "speech",
        topicLabel: "Indirect Statement • الجملة الخبرية غير المباشرة",
        question: "Direct: Ali said, \"I am reading a new book.\"\nIndirect: Ali said that he _______ a new book.",
        options: ["is reading", "was reading", "reads", "has read"],
        answer: "was reading",
        hint: "فعل القول في الماضي (said)، فيتحول المضارع المستمر (am reading) إلى ماضي مستمر.",
        rationale: "عند التحويل من مباشر إلى غير مباشر وفعل القول في الماضي (said)، نرجع خطوة للماضي فيتحول المضارع المستمر إلى ماضي مستمر (was reading)."
      },
      {
        id: 18,
        topic: "speech",
        topicLabel: "Indirect Statement • الجملة الخبرية غير المباشرة",
        question: "Direct: Mona said, \"I visited Aswan last winter.\"\nIndirect: Mona said that she _______ Aswan the winter before.",
        options: ["visits", "was visiting", "had visited", "will visit"],
        answer: "had visited",
        hint: "الماضي البسيط (visited) يتحول في غير المباشر إلى ماضي تام.",
        rationale: "عندما يكون فعل القول ماضياً (said)، يتحول زمن الماضي البسيط (visited) إلى الماضي التام (had + P.P. = had visited)."
      },
      {
        id: 19,
        topic: "speech",
        topicLabel: "Indirect Imperative • الجملة الأمرية غير المباشرة",
        question: "Direct: The teacher said, \"Open your notebooks, boys.\"\nIndirect: The teacher told the boys _______ their notebooks.",
        options: ["open", "opening", "to open", "opened"],
        answer: "to open",
        hint: "الجملة الأمرية المثبتة تُربط بـ (to + المصدر).",
        rationale: "في الجملة الأمرية المثبتة في الكلام غير المباشر، نحذف علامات التنصيص ونربط بـ (to + المصدر = to open)."
      },
      {
        id: 20,
        topic: "speech",
        topicLabel: "Indirect Yes/No Question • السؤال بـ هل غير المباشر",
        question: "Direct: \"Do you like science?\" Hoda asked me.\nIndirect: Hoda asked me _______ I liked science.",
        options: ["that", "if", "what", "to"],
        answer: "if",
        hint: "السؤال المباشر يبدأ بفعل مساعد (Do)، وليس بأداة استفهام.",
        rationale: "عند تحويل سؤال يبدأ بفعل مساعد (Yes/No question) إلى غير مباشر، نربط بكلمة (if) أو (whether)."
      },
      {
        id: 21,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"The Nile River flows through Egypt,\" what part of speech is the word \"Nile\"?",
        options: ["Verb", "Proper noun", "Adverb", "Preposition"],
        answer: "Proper noun",
        hint: "كلمة Nile هي اسم علم لنهر محدد وتبدأ بحرف كبير.",
        rationale: "كلمة Nile اسم علم (Proper noun) لأنها تشير إلى اسم مكان/نهر محدد وتُكتب دائماً بحرف كبير (Capital letter)."
      },
      {
        id: 22,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"She gave him a helpful tip,\" what part of speech is the word \"him\"?",
        options: ["Noun", "Adjective", "Pronoun", "Conjunction"],
        answer: "Pronoun",
        hint: "كلمة him تحل محل اسم مفعول مذكر.",
        rationale: "كلمة him هي ضمير مفعول (Object Pronoun) يحل محل الاسم المذكر المفرد."
      },
      {
        id: 23,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"The curious student asked a smart question,\" what part of speech is \"curious\"?",
        options: ["Adjective", "Adverb", "Verb", "Interjection"],
        answer: "Adjective",
        hint: "كلمة curious تصف الاسم الذي بعدها (student).",
        rationale: "كلمة curious (فضولي/محب للاستطلاع) هي صفة (Adjective) لأنها تصف الاسم (student)."
      },
      {
        id: 24,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"The runner crossed the finish line quickly,\" what part of speech is \"quickly\"?",
        options: ["Adjective", "Noun", "Adverb", "Preposition"],
        answer: "Adverb",
        hint: "كلمة quickly تصف طريقة حدوث الفعل (crossed) وتنتهي بـ -ly.",
        rationale: "كلمة quickly (بسرعة) هي ظرف/حال (Adverb) لأنها تصف الفعل (crossed) وتوضح كيفية حدوثه."
      },
      {
        id: 25,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"We walked across the bridge at sunset,\" what part of speech is \"across\"?",
        options: ["Conjunction", "Preposition", "Pronoun", "Verb"],
        answer: "Preposition",
        hint: "كلمة across تربط الفعل بالمكان (the bridge).",
        rationale: "كلمة across (عبر) هي حرف جر (Preposition) يوضح العلاقة المكانية بين الفعل والاسم."
      },
      {
        id: 26,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"I wanted to go out, but it was raining,\" what part of speech is \"but\"?",
        options: ["Preposition", "Interjection", "Conjunction", "Adverb"],
        answer: "Conjunction",
        hint: "كلمة but تربط بين جملتين متناقضتين.",
        rationale: "كلمة but (لكن) هي أداة ربط (Conjunction) تُستخدم لربط جملتين بينهما تناقض."
      },
      {
        id: 27,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"Wow! That robot can solve puzzles fast,\" what part of speech is \"Wow!\"?",
        options: ["Interjection", "Adjective", "Noun", "Conjunction"],
        answer: "Interjection",
        hint: "كلمة Wow! تعبر عن الدهشة المفاجئة وتُتبع بعلامة تعجب.",
        rationale: "كلمة Wow! هي صيغة تعجب (Interjection) تُستخدم للتعبير عن الدهشة أو الشعور المفاجئ."
      },
      {
        id: 28,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"The library opens at eight o'clock every morning,\" what part of speech is \"opens\"?",
        options: ["Noun", "Verb", "Adjective", "Adverb"],
        answer: "Verb",
        hint: "كلمة opens تعبر عن الحدث الذي تقوم به المكتبة.",
        rationale: "كلمة opens (تفتح) هي فعل (Verb) يدل على الحدث الأساسي في الجملة."
      },
      {
        id: 29,
        topic: "conditionals",
        topicLabel: "Zero Conditional (Passive) • الحالة الصفرية مبني للمجهول",
        question: "If water _______ to 100°C, it boils.",
        options: ["heats", "is heated", "will heat", "heated"],
        answer: "is heated",
        hint: "الماء لا يُسخِّن نفسه بل يُسخَّن (مبني للمجهول في المضارع البسيط).",
        rationale: "هذه حقيقة علمية (حالة صفرية)، والفاعل (water) مفعول به في المعنى، لذا نستخدم المضارع البسيط المبني للمجهول (is heated)."
      },
      {
        id: 30,
        topic: "conditionals",
        topicLabel: "Third Conditional • الحالة الثالثة لـ IF",
        question: "If I had studied harder for the exam, I _______ a higher mark.",
        options: ["will get", "would get", "would have got", "got"],
        answer: "would have got",
        hint: "فعل الشرط ماضي تام (had studied)، فما جواب الشرط في الحالة الثالثة؟",
        rationale: "الحالة الثالثة لـ If: مع الماضي التام (had studied) نستخدم (would have + P.P. = would have got) للتعبير عن الندم في الماضي."
      },
      {
        id: 31,
        topic: "speech",
        topicLabel: "Indirect Statement • الجملة الخبرية غير المباشرة",
        question: "Direct: Ramy said, \"I will help you with your project.\"\nIndirect: Ramy said that he _______ me with my project.",
        options: ["will help", "would help", "helps", "is helping"],
        answer: "would help",
        hint: "الفعل المساعد will يتحول إلى ماضيه عند وجود فعل قول ماضٍ (said).",
        rationale: "في الكلام غير المباشر، تتحول كلمة (will) إلى (would) لأن فعل القول (said) في الزمن الماضي."
      },
      {
        id: 32,
        topic: "speech",
        topicLabel: "Indirect Negative Imperative • الأمر المنفي غير المباشر",
        question: "Direct: \"Don't make noise in the library,\" the librarian said.\nIndirect: The librarian told us _______ noise in the library.",
        options: ["to not make", "not to make", "don't make", "not make"],
        answer: "not to make",
        hint: "الأمر المنفي الذي يبدأ بـ Don't يُربط بـ (not to + المصدر).",
        rationale: "عند تحويل الأمر المنفي (Don't + inf.) إلى غير مباشر، نستخدم الصيغة (not to + المصدر = not to make)."
      },
      {
        id: 33,
        topic: "tenses",
        topicLabel: "Present Simple • المضارع البسيط",
        question: "The Nile _______ northwards into the Mediterranean Sea.",
        options: ["flow", "flows", "is flowing", "flowed"],
        answer: "flows",
        hint: "جريان نهر النيل شمالاً حقيقة جغرافية ثابتة.",
        rationale: "نستخدم المضارع البسيط (flows) للتعبير عن الحقائق الجغرافية والعلمية الثابتة، ونضيف -s لأن الفاعل (The Nile) مفرد."
      },
      {
        id: 34,
        topic: "tenses",
        topicLabel: "Present Continuous • المضارع المستمر",
        question: "Look! Kareem _______ his bicycle without holding the handlebars.",
        options: ["rides", "rode", "is riding", "has ridden"],
        answer: "is riding",
        hint: "كلمة Look! تلفت الانتباه لشيء يحدث الآن أمام أعيننا.",
        rationale: "كلمة Look! من الكلمات الدالة على المضارع المستمر (is riding) لأن الفعل يقع أثناء لحظة الكلام."
      },
      {
        id: 35,
        topic: "tenses",
        topicLabel: "Present Perfect • المضارع التام",
        question: "Have you ever _______ a camel in the desert?",
        options: ["ride", "rode", "ridden", "riding"],
        answer: "ridden",
        hint: "بعد Have و ever نحتاج إلى التصريف الثالث (P.P.) من الفعل ride.",
        rationale: "يتكون المضارع التام في السؤال من (Have/Has + الفاعل + ever + التصريف الثالث)، والتصريف الثالث من ride هو ridden."
      },
      {
        id: 36,
        topic: "tenses",
        topicLabel: "Present Perfect Continuous • المضارع التام المستمر",
        question: "How long _______ English at this institute?",
        options: ["do you learn", "have you been learning", "did you learn", "are you learning"],
        answer: "have you been learning",
        hint: "أداة الاستفهام How long تسأل عن مدة استمرار تعلم الإنجليزية حتى الآن.",
        rationale: "نستخدم المضارع التام المستمر (have you been learning) مع How long للسؤال عن مدة حدث بدأ في الماضي وما زال مستمراً."
      },
      {
        id: 37,
        topic: "tenses",
        topicLabel: "Past Simple Question • سؤال الماضي البسيط",
        question: "When did the ancient Egyptians _______ the Rosetta Stone?",
        options: ["carved", "carve", "carving", "carves"],
        answer: "carve",
        hint: "وجود الفعل المساعد did في السؤال يعيد الفعل الأساسي إلى المصدر.",
        rationale: "في سؤال الماضي البسيط مع (did)، يأتي الفعل الأساسي دائماً في صيغة المصدر بدون إضافات (carve)."
      },
      {
        id: 38,
        topic: "tenses",
        topicLabel: "Past Continuous • الماضي المستمر",
        question: "At 9 p.m. last night, my parents _______ the news on television.",
        options: ["watched", "watch", "were watching", "have watched"],
        answer: "were watching",
        hint: "تحديد ساعة معينة في الماضي (At 9 p.m. last night) يدل على الاستمرار وقتها.",
        rationale: "نستخدم الماضي المستمر (were watching) عند تحديد وقت دقيق في الماضي كان الفعل مستمراً خلاله."
      },
      {
        id: 39,
        topic: "tenses",
        topicLabel: "Past Perfect • الماضي التام",
        question: "Amira couldn't enter the hall because she _______ her invitation card at home.",
        options: ["leaves", "has left", "had left", "was leaving"],
        answer: "had left",
        hint: "نسيان الدعوة في المنزل حدث أولاً قبل أن تُمنع من الدخول.",
        rationale: "نستخدم الماضي التام (had left) بعد because لبيان السبب الأقدم الذي وقع قبل حدث الماضي البسيط (couldn't enter)."
      },
      {
        id: 40,
        topic: "tenses",
        topicLabel: "Past Perfect Continuous • الماضي التام المستمر",
        question: "Before the match was postponed, the players _______ hard for two weeks.",
        options: ["trained", "have been training", "had been training", "are training"],
        answer: "had been training",
        hint: "التدريب استمر لمدة أسبوعين (for two weeks) قبل تأجيل المباراة في الماضي.",
        rationale: "نستخدم الماضي التام المستمر (had been training) للتأكيد على طول مدة استمرار الحدث الأول قبل وقوع الحدث الثاني في الماضي."
      },
      {
        id: 41,
        topic: "tenses",
        topicLabel: "Future Simple (Quick Offer) • المستقبل البسيط (عرض المساعدة)",
        question: "Don't carry that heavy box alone; I _______ you.",
        options: ["help", "am helping", "will help", "helped"],
        answer: "will help",
        hint: "هذا عرض مساعدة سريع وقرار فوري لحظة الكلام.",
        rationale: "نستخدم (will + المصدر) للتعبير عن القرارات السريعة وعرض المساعدة الفوري (Quick offers)."
      },
      {
        id: 42,
        topic: "tenses",
        topicLabel: "Future Continuous • المستقبل المستمر",
        question: "At ten o'clock tomorrow morning, we _______ the museum tour.",
        options: ["start", "will be starting", "started", "have started"],
        answer: "will be starting",
        hint: "تحديد الساعة العاشرة صباح الغد يدل على حدث سيكون جارياً في تلك اللحظة.",
        rationale: "نستخدم المستقبل المستمر (will be starting) لوصف حدث سيكون قيد التنفيذ في وقت محدد مستقبلاً."
      },
      {
        id: 43,
        topic: "tenses",
        topicLabel: "Future Perfect • المستقبل التام",
        question: "By the end of this month, the builders _______ the new bridge.",
        options: ["will complete", "will have completed", "completed", "complete"],
        answer: "will have completed",
        hint: "عبارة By the end of this month تعني اكتمال البناء قبل نهاية الشهر.",
        rationale: "نستخدم المستقبل التام (will have completed) لأن بناء الجسر سيكتمل وينتهي قبل حلول نهاية الشهر."
      },
      {
        id: 44,
        topic: "tenses",
        topicLabel: "Future Perfect Continuous • المستقبل التام المستمر",
        question: "By next June, Dr. Samir _______ research on renewable energy for fifteen years.",
        options: ["will do", "will have been doing", "did", "has done"],
        answer: "will have been doing",
        hint: "تجمع الجملة بين (By next June) ومدة الاستمرار (for fifteen years).",
        rationale: "نستخدم المستقبل التام المستمر (will have been doing) لقياس مدة استمرار العمل حتى نقطة زمنية مستقبلية."
      },
      {
        id: 45,
        topic: "conditionals",
        topicLabel: "Zero Conditional • الحالة الصفرية لـ IF",
        question: "If you mix red and blue paint, you _______ purple.",
        options: ["got", "will get", "get", "would get"],
        answer: "get",
        hint: "خلط اللون الأحمر بالأزرق يعطي اللون البنفسجي دائماً (حقيقة ثابتة).",
        rationale: "في الحالة الصفرية (Zero Conditional)، نستخدم المضارع البسيط في كلا الجملتين (mix / get) لأن النتيجة ثابتة دائماً."
      },
      {
        id: 46,
        topic: "conditionals",
        topicLabel: "First Conditional • الحالة الأولى لـ IF",
        question: "If they buy tickets early, they _______ the best seats.",
        options: ["get", "will get", "got", "would get"],
        answer: "will get",
        hint: "فعل الشرط مضارع بسيط (buy) والنتيجة محتملة في المستقبل.",
        rationale: "الحالة الأولى (First Conditional): مع المضارع البسيط (buy) بعد If، نستخدم (will get) في جواب الشرط."
      },
      {
        id: 47,
        topic: "conditionals",
        topicLabel: "Second Conditional • الحالة الثانية لـ IF",
        question: "If she knew the answer, she _______ us right away.",
        options: ["will tell", "tells", "would tell", "would have told"],
        answer: "would tell",
        hint: "الفعل knew هو التصريف الثاني (ماضي بسيط)، فما جواب الشرط المناسب؟",
        rationale: "الحالة الثانية (Second Conditional): بما أن فعل الشرط ماضٍ بسيط (knew)، يكون جواب الشرط (would + المصدر = would tell)."
      },
      {
        id: 48,
        topic: "conditionals",
        topicLabel: "Third Conditional • الحالة الثالثة لـ IF",
        question: "If we had taken a taxi, we _______ the train on time.",
        options: ["will catch", "would catch", "would have caught", "caught"],
        answer: "would have caught",
        hint: "فعل الشرط ماضي تام (had taken)، مما يشير للحالة الثالثة.",
        rationale: "الحالة الثالثة (Third Conditional): مع الماضي التام (had taken) بعد If، نستخدم (would have + P.P. = would have caught)."
      },
      {
        id: 49,
        topic: "speech",
        topicLabel: "Indirect Wh-Question • السؤال بأداة استفهام غير المباشر",
        question: "Direct: \"Where do you live?\" Tariq asked me.\nIndirect: Tariq asked me where _______.",
        options: ["do I live", "did I live", "I lived", "I live"],
        answer: "I lived",
        hint: "في السؤال غير المباشر نقدم الفاعل على الفعل ونحول الزمن للماضي ونحذف do.",
        rationale: "عند تحويل السؤال بأداة استفهام (Where) إلى غير مباشر، يصبح ترتيب الجملة خبرية (فاعل + فعل ماضٍ: I lived) دون استخدام فعل مساعد للسؤال."
      },
      {
        id: 50,
        topic: "pos",
        topicLabel: "Parts of Speech • أقسام الكلام",
        question: "In the sentence \"The small boy ran home happily,\" what part of speech is \"small\"?",
        options: ["Adverb", "Adjective", "Noun", "Verb"],
        answer: "Adjective",
        hint: "كلمة small تسبق الاسم (boy) وتصف حجمه.",
        rationale: "كلمة small (صغير) هي صفة (Adjective) لأنها تصف الاسم (boy)."
      }
    ];

    // State Management
    const state = {
      studentName: "",
      answers: {}, // { questionId: selectedOption }
      currentFilter: "all"
    };

    // DOM Elements
    const welcomeScreen = document.getElementById("welcome-screen");
    const quizScreen = document.getElementById("quiz-screen");
    const resultScreen = document.getElementById("result-screen");
    const headerStats = document.getElementById("header-stats");
    const questionsList = document.getElementById("questions-list");
    const studentNameInput = document.getElementById("student-name");
    const displayStudentName = document.getElementById("display-student-name");
    const scoreDisplay = document.getElementById("score-display");
    const answeredDisplay = document.getElementById("answered-display");
    const progressBar = document.getElementById("progress-bar");
    const progressPercent = document.getElementById("progress-percent");
    const filterMistakesBtn = document.getElementById("filter-mistakes-btn");
    const mistakesCountEl = document.getElementById("mistakes-count");

    // Start Exam
    document.getElementById("start-btn").addEventListener("click", () => {
      const rawName = studentNameInput.value.trim();
      state.studentName = rawName || "طالب متميز";
      displayStudentName.textContent = state.studentName;

      welcomeScreen.classList.add("hidden");
      quizScreen.classList.remove("hidden");
      headerStats.classList.remove("hidden");

      renderQuestions();
      updateStats();
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    // Allow Enter key on name input
    studentNameInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        document.getElementById("start-btn").click();
      }
    });

    // Filter Buttons
    document.querySelectorAll(".filter-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        const filter = btn.getAttribute("data-filter");
        setFilter(filter);
      });
    });

    function setFilter(filter) {
      state.currentFilter = filter;
      document.querySelectorAll(".filter-btn").forEach((b) => {
        const isActive = b.getAttribute("data-filter") === filter;
        if (isActive) {
          b.className = "filter-btn active px-3 py-1.5 rounded-xl text-xs font-bold bg-blue-700 text-white whitespace-nowrap cursor-pointer";
        } else if (b.id === "filter-mistakes-btn") {
          b.className = "filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-rose-100 text-rose-700 hover:bg-rose-200 whitespace-nowrap cursor-pointer";
        } else {
          b.className = "filter-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 whitespace-nowrap cursor-pointer";
        }
      });
      renderQuestions();
    }

    // Render Questions based on current filter
    function renderQuestions() {
      questionsList.innerHTML = "";

      const filtered = QUESTIONS.filter((q) => {
        if (state.currentFilter === "all") return true;
        if (state.currentFilter === "mistakes") {
          const userAns = state.answers[q.id];
          return userAns !== undefined && userAns !== q.answer;
        }
        return q.topic === state.currentFilter;
      });

      if (filtered.length === 0) {
        questionsList.innerHTML = `
          <div class="bg-white rounded-3xl p-8 text-center border border-slate-200">
            <div class="text-3xl mb-2">🎉</div>
            <p class="font-bold text-slate-800">لا توجد أخطاء لعرضها في هذا القسم!</p>
          </div>
        `;
        return;
      }

      filtered.forEach((q) => {
        const userAns = state.answers[q.id];
        const isAnswered = userAns !== undefined;
        const isCorrect = isAnswered && userAns === q.answer;

        const card = document.createElement("div");
        card.id = `q-card-${q.id}`;
        card.className = `bg-white rounded-3xl shadow-sm border transition-all p-5 sm:p-6 ${
          isAnswered
            ? isCorrect
              ? "border-emerald-300 bg-emerald-50/20"
              : "border-rose-300 bg-rose-50/20"
            : "border-slate-200/90"
        }`;

        // Header Row (Question Number + Topic Tag + Hint Button)
        const headerRow = document.createElement("div");
        headerRow.className = "flex flex-wrap items-center justify-between gap-2 mb-3";
        headerRow.innerHTML = `
          <div class="flex items-center gap-2">
            <span class="w-8 h-8 rounded-xl bg-blue-900 text-white font-extrabold text-sm flex items-center justify-center shrink-0">
              ${q.id}
            </span>
            <span class="text-xs font-bold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600">
              ${q.topicLabel}
            </span>
          </div>
          <button
            type="button"
            class="hint-toggle-btn text-xs font-bold text-amber-700 bg-amber-50 hover:bg-amber-100 border border-amber-200 px-3 py-1.5 rounded-xl transition cursor-pointer no-print"
            data-qid="${q.id}"
          >
            💡 تلميح
          </button>
        `;

        // Hint Box (Hidden by default)
        const hintBox = document.createElement("div");
        hintBox.id = `hint-box-${q.id}`;
        hintBox.className = "hidden mb-3 p-3 rounded-2xl bg-amber-50 border border-amber-200 text-xs sm:text-sm text-amber-950 font-semibold";
        hintBox.innerHTML = `💡 <strong>تلميح:</strong> ${q.hint}`;

        // Question Text (LTR English)
        const questionText = document.createElement("div");
        questionText.className = "ltr text-base sm:text-lg font-bold text-slate-900 mb-4 leading-relaxed whitespace-pre-line";
        questionText.textContent = q.question;

        // Options Grid (LTR English)
        const optionsGrid = document.createElement("div");
        optionsGrid.className = "ltr grid grid-cols-1 sm:grid-cols-2 gap-2.5";

        const letters = ["A", "B", "C", "D"];
        q.options.forEach((opt, idx) => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.disabled = isAnswered;

          let btnStyle = "bg-slate-50 hover:bg-blue-50 border-slate-200 text-slate-800";
          let badgeStyle = "bg-white border-slate-300 text-slate-600";
          let statusIcon = "";

          if (isAnswered) {
            if (opt === q.answer) {
              btnStyle = "bg-emerald-100 border-emerald-500 text-emerald-950 font-bold ring-2 ring-emerald-500/30";
              badgeStyle = "bg-emerald-600 border-emerald-600 text-white";
              statusIcon = "✅";
            } else if (opt === userAns && userAns !== q.answer) {
              btnStyle = "bg-rose-100 border-rose-500 text-rose-950 font-bold ring-2 ring-rose-500/30";
              badgeStyle = "bg-rose-600 border-rose-600 text-white";
              statusIcon = "❌";
            } else {
              btnStyle = "bg-slate-50 border-slate-200 text-slate-400 opacity-75";
            }
          }

          btn.className = `option-btn w-full flex items-center justify-between px-4 py-3 rounded-2xl border-2 text-sm sm:text-base cursor-pointer disabled:cursor-default ${btnStyle}`;
          btn.innerHTML = `
            <span class="flex items-center gap-3">
              <span class="w-7 h-7 rounded-lg border text-xs font-extrabold flex items-center justify-center shrink-0 ${badgeStyle}">
                ${letters[idx]}
              </span>
              <span>${opt}</span>
            </span>
            <span class="text-base">${statusIcon}</span>
          `;

          btn.addEventListener("click", () => handleSelectOption(q.id, opt));
          optionsGrid.appendChild(btn);
        });

        card.appendChild(headerRow);
        card.appendChild(hintBox);
        card.appendChild(questionText);
        card.appendChild(optionsGrid);

        // Immediate Explanation Box when answered
        if (isAnswered) {
          const feedbackBox = document.createElement("div");
          feedbackBox.className = `mt-4 p-4 rounded-2xl border text-xs sm:text-sm leading-relaxed animate-fade-in ${
            isCorrect
              ? "bg-emerald-50/90 border-emerald-200 text-emerald-950"
              : "bg-rose-50/90 border-rose-200 text-rose-950"
          }`;
          feedbackBox.innerHTML = `
            <div class="font-extrabold mb-1 flex items-center gap-1.5">
              <span>${isCorrect ? "🎉 أحسنت! إجابة صحيحة." : `⚠️ إجابة غير صحيحة. الإجابة الصحيحة هي: <span class="ltr inline-block bg-emerald-200/80 text-emerald-950 px-2 py-0.5 rounded font-bold">${q.answer}</span>`}</span>
            </div>
            <div class="text-slate-700 font-medium">
              <strong>القاعدة والتفسير:</strong> ${q.rationale}
            </div>
          `;
          card.appendChild(feedbackBox);
        }

        questionsList.appendChild(card);
      });

      // Attach hint listeners
      document.querySelectorAll(".hint-toggle-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          const qid = btn.getAttribute("data-qid");
          const box = document.getElementById(`hint-box-${qid}`);
          if (box) box.classList.toggle("hidden");
        });
      });
    }

    // Handle Answer Click
    function handleSelectOption(questionId, selectedOption) {
      if (state.answers[questionId] !== undefined) return;
      state.answers[questionId] = selectedOption;
      updateStats();
      renderQuestions();
    }

    // Update Header Score, Progress Bar & Mistake Counter
    function updateStats() {
      const answeredIds = Object.keys(state.answers);
      const answeredCount = answeredIds.length;
      let correctCount = 0;
      let wrongCount = 0;

      answeredIds.forEach((id) => {
        const q = QUESTIONS.find((item) => item.id === Number(id));
        if (q && state.answers[id] === q.answer) {
          correctCount++;
        } else {
          wrongCount++;
        }
      });

      scoreDisplay.textContent = correctCount;
      answeredDisplay.textContent = answeredCount;

      const percent = Math.round((answeredCount / QUESTIONS.length) * 100);
      progressBar.style.width = `${percent}%`;
      progressPercent.textContent = `${percent}%`;

      if (wrongCount > 0) {
        filterMistakesBtn.classList.remove("hidden");
        mistakesCountEl.textContent = wrongCount;
      } else {
        filterMistakesBtn.classList.add("hidden");
      }
    }

    // Show Final Result & Certificate
    document.getElementById("finish-exam-btn").addEventListener("click", () => {
      let score = 0;
      let wrong = 0;
      const topicStats = {
        tenses: { label: "الأزمنة الـ 12 (All 12 Tenses)", total: 0, correct: 0 },
        conditionals: { label: "قاعدة IF (Conditionals)", total: 0, correct: 0 },
        speech: { label: "المباشر وغير المباشر (Direct & Indirect)", total: 0, correct: 0 },
        pos: { label: "أقسام الكلام (Parts of Speech)", total: 0, correct: 0 }
      };

      QUESTIONS.forEach((q) => {
        topicStats[q.topic].total++;
        const userAns = state.answers[q.id];
        if (userAns === q.answer) {
          score++;
          topicStats[q.topic].correct++;
        } else if (userAns !== undefined) {
          wrong++;
        }
      });

      const pct = Math.round((score / QUESTIONS.length) * 100);
      document.getElementById("cert-student-name").textContent = state.studentName;
      document.getElementById("cert-score").textContent = score;
      document.getElementById("cert-percent").textContent = `${pct}%`;
      document.getElementById("cert-wrong").textContent = wrong;

      let gradeLabel = "تقدير: يحتاج إلى مزيد من المراجعة 💪";
      if (pct >= 90) gradeLabel = "تقدير: ممتاز مع مرتبة الشرف 🌟";
      else if (pct >= 80) gradeLabel = "تقدير: جيد جداً 👏";
      else if (pct >= 65) gradeLabel = "تقدير: جيد 👍";
      else if (pct >= 50) gradeLabel = "تقدير: مقبول 📘";
      document.getElementById("cert-grade-label").textContent = gradeLabel;

      const breakdownRows = document.getElementById("breakdown-rows");
      breakdownRows.innerHTML = Object.values(topicStats)
        .map((t) => {
          const tPct = Math.round((t.correct / t.total) * 100);
          return `
            <div class="flex items-center justify-between bg-white px-3 py-2 rounded-xl border border-slate-200/80">
              <span class="font-bold text-slate-800">${t.label}</span>
              <span class="font-extrabold text-blue-700">${t.correct} / ${t.total} (${tPct}%)</span>
            </div>
          `;
        })
        .join("");

      const reviewMistakesBtn = document.getElementById("review-mistakes-btn");
      if (wrong === 0) {
        reviewMistakesBtn.classList.add("hidden");
      } else {
        reviewMistakesBtn.classList.remove("hidden");
      }

      quizScreen.classList.add("hidden");
      resultScreen.classList.remove("hidden");
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    // Review Mistakes from Result Screen
    document.getElementById("review-mistakes-btn").addEventListener("click", () => {
      resultScreen.classList.add("hidden");
      quizScreen.classList.remove("hidden");
      setFilter("mistakes");
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    // Back to All Questions from Result Screen
    document.getElementById("back-to-questions-btn").addEventListener("click", () => {
      resultScreen.classList.add("hidden");
      quizScreen.classList.remove("hidden");
      setFilter("all");
      window.scrollTo({ top: 0, behavior: "smooth" });
    });

    // Reset / Retake Exam
    function resetExam() {
      state.answers = {};
      state.currentFilter = "all";
      updateStats();
      setFilter("all");
      resultScreen.classList.add("hidden");
      quizScreen.classList.remove("hidden");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    document.getElementById("retake-exam-btn").addEventListener("click", resetExam);
    document.getElementById("reset-top-btn").addEventListener("click", resetExam);
  </script>
</body>
</html>
