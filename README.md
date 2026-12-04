<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>영단어 수준 진단 & 오답 분석 웹앱</title>
  <style>
    :root {
      --bg: #f4f6fb;
      --card: #ffffff;
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --primary-light: #eff6ff;
      --accent: #7c3aed;
      --success: #16a34a;
      --success-bg: #dcfce7;
      --danger: #dc2626;
      --danger-bg: #fee2e2;
      --warn: #d97706;
      --warn-bg: #fef3c7;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --radius: 14px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Malgun Gothic", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
      padding: 20px 14px 60px;
    }

    .container {
      max-width: 920px;
      margin: 0 auto;
    }

    header {
      background: linear-gradient(135deg, #1e3a8a, #2563eb);
      color: #fff;
      padding: 24px 22px;
      border-radius: var(--radius);
      margin-bottom: 18px;
      box-shadow: 0 8px 24px rgba(37, 99, 235, 0.18);
    }

    header h1 {
      font-size: 1.45rem;
      margin-bottom: 6px;
    }

    header p {
      font-size: 0.92rem;
      opacity: 0.9;
    }

    .tabs {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 8px;
      margin-bottom: 18px;
    }

    @media (max-width: 720px) {
      .tabs { grid-template-columns: repeat(2, 1fr); }
    }

    .tab-btn {
      background: var(--card);
      border: 1.5px solid var(--border);
      border-radius: 11px;
      padding: 11px 8px;
      font-size: 0.88rem;
      font-weight: 700;
      color: var(--muted);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .tab-btn:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    .tab-btn.active {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
    }

    .panel { display: none; }
    .panel.active { display: block; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      margin-bottom: 16px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
    }

    .card h2 {
      font-size: 1.15rem;
      margin-bottom: 6px;
    }

    .sub {
      font-size: 0.88rem;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 10px 16px;
      border-radius: 10px;
      border: 1.5px solid transparent;
      font-size: 0.9rem;
      font-weight: 700;
      cursor: pointer;
      transition: 0.15s;
    }

    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-dark); }
    .btn-outline { background: #fff; border-color: var(--border); color: var(--text); }
    .btn-outline:hover { border-color: var(--primary); color: var(--primary); }
    .btn-outline.active { background: var(--primary-light); border-color: var(--primary); color: var(--primary); }
    .btn-success { background: var(--success); color: #fff; }
    .btn-warn { background: var(--warn); color: #fff; }

    .row-gap {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    /* 퀴즈 영역 */
    .progress-wrap {
      background: #e2e8f0;
      height: 10px;
      border-radius: 999px;
      overflow: hidden;
      margin: 12px 0;
    }

    .progress-bar {
      height: 100%;
      background: var(--primary);
      width: 0%;
      transition: width 0.25s ease;
    }

    .quiz-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.86rem;
      color: var(--muted);
      font-weight: 600;
    }

    .q-box {
      background: #f8fafc;
      border: 1.5px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      margin: 12px 0;
    }

    .q-word {
      font-size: 1.25rem;
      font-weight: 800;
      color: #0f172a;
      margin-bottom: 6px;
    }

    .q-prompt {
      font-size: 1rem;
      margin-bottom: 14px;
    }

    .options-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    @media (max-width: 560px) {
      .options-grid { grid-template-columns: 1fr; }
    }

    .opt-btn {
      padding: 13px 14px;
      border-radius: 10px;
      border: 1.5px solid var(--border);
      background: #fff;
      font-size: 0.95rem;
      font-weight: 700;
      text-align: left;
      cursor: pointer;
      transition: 0.15s;
    }

    .opt-btn:hover:not(:disabled) {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    .opt-btn.correct {
      background: var(--success-bg);
      border-color: var(--success);
      color: #14532d;
    }

    .opt-btn.wrong {
      background: var(--danger-bg);
      border-color: var(--danger);
      color: #7f1d1d;
    }

    .feedback-box {
      margin-top: 12px;
      padding: 12px 14px;
      border-radius: 10px;
      font-size: 0.9rem;
      display: none;
    }

    .feedback-box.show { display: block; }
    .feedback-box.ok { background: var(--success-bg); color: #14532d; }
    .feedback-box.no { background: var(--danger-bg); color: #7f1d1d; }

    .wrong-item {
      padding: 10px 12px;
      border-radius: 10px;
      background: #fff7ed;
      border: 1px solid #fed7aa;
      margin-bottom: 8px;
      font-size: 0.88rem;
    }

    /* 수준 진단기 */
    .input-row {
      display: flex;
      gap: 8px;
      margin: 12px 0;
    }

    .input-row input {
      flex: 1;
      padding: 11px 14px;
      border-radius: 10px;
      border: 1.5px solid var(--border);
      font-size: 1rem;
    }

    .input-row input:focus {
      outline: none;
      border-color: var(--primary);
    }

    .diag-result {
      padding: 15px;
      border-radius: 12px;
      margin-top: 12px;
      font-weight: 600;
      display: none;
    }

    .diag-result.show { display: block; }
    .diag-result.valid { background: var(--primary-light); border: 1.5px solid #bfdbfe; color: #1e3a8a; }
    .diag-result.error { background: var(--danger-bg); border: 1.5px solid #fecaca; color: #991b1b; }
    .diag-result.quit { background: var(--warn-bg); border: 1.5px solid #fde68a; color: #92400e; }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
      margin-top: 10px;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 9px 8px;
      text-align: center;
    }

    th { background: #f8fafc; font-weight: 700; }

    /* 가장 많이 틀린 단어 */
    .highlight-banner {
      background: linear-gradient(135deg, #fef2f2, #fff1f2);
      border: 1.5px solid #fecdd3;
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 14px;
    }

    .highlight-banner .big-word {
      font-size: 1.3rem;
      font-weight: 800;
      color: var(--danger);
      margin: 4px 0;
    }

    .miss-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      margin-bottom: 8px;
      background: #fff;
    }

    .miss-row.top {
      border-color: #fda4af;
      background: #fff1f2;
    }

    .badge-top {
      background: var(--danger);
      color: #fff;
      font-size: 0.74rem;
      padding: 2px 8px;
      border-radius: 999px;
      margin-left: 6px;
    }

    .cell-toggle {
      cursor: pointer;
      font-weight: 800;
      font-size: 1rem;
      user-select: none;
      transition: 0.1s;
    }

    .cell-toggle:hover { background: #eff6ff; }
    .mark-o { color: var(--success); }
    .mark-x { color: var(--danger); }

    /* 그래프 영역 */
    .bar-chart {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
      align-items: end;
      height: 210px;
      padding: 18px 12px 10px;
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 12px;
      margin: 12px 0;
    }

    .bar-col {
      display: flex;
      flex-direction: column;
      align-items: center;
      height: 100%;
      justify-content: flex-end;
    }

    .bar-val {
      font-size: 0.84rem;
      font-weight: 800;
      margin-bottom: 6px;
      color: var(--primary-dark);
    }

    .bar-fill {
      width: 46px;
      background: linear-gradient(180deg, #3b82f6, #1d4ed8);
      border-radius: 8px 8px 0 0;
      transition: height 0.3s ease;
      min-height: 8px;
    }

    .bar-label {
      margin-top: 8px;
      font-weight: 700;
      font-size: 0.9rem;
    }

    .console-box {
      background: #0f172a;
      color: #e2e8f0;
      padding: 14px;
      border-radius: 10px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 0.84rem;
      white-space: pre-wrap;
      overflow-x: auto;
    }

    .stat-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin: 12px 0;
    }

    @media (max-width: 600px) {
      .stat-grid { grid-template-columns: 1fr; }
    }

    .stat-box {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
    }

    .stat-box .label { font-size: 0.8rem; color: var(--muted); }
    .stat-box .val { font-size: 1.15rem; font-weight: 800; margin-top: 2px; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>영단어 수준 진단 & 오답 분석 웹앱</h1>
      <p>직접 문제 풀기 · 점수별 영단어 수준 진단 · 가장 많이 틀린 단어 분석 · 학년별 성적 그래프</p>
    </header>

    <nav class="tabs">
      <button class="tab-btn active" onclick="switchTab(0)">1. 직접 문제 풀기</button>
      <button class="tab-btn" onclick="switchTab(1)">2. 수준 진단기</button>
      <button class="tab-btn" onclick="switchTab(2)">3. 많이 틀린 단어</button>
      <button class="tab-btn" onclick="switchTab(3)">4. 학년별 그래프</button>
      <button class="tab-btn" onclick="switchTab(4)">5. 통합 파이썬 코드</button>
    </nav>

    <!-- TAB 1: 직접 문제 풀기 -->
    <section class="panel active" id="panel-0">
      <div class="card">
        <h2>내가 직접 영단어 문제 풀기</h2>
        <p class="sub">문제를 풀면 즉시 해설이 나오고, 틀린 문제는 아래 오답노트에 자동으로 모입니다.</p>
        <div class="row-gap">
          <button class="btn btn-outline active" id="modeOxBtn" onclick="startQuiz('ox')">핵심 헷갈리는 영단어 O/X (5문제)</button>
          <button class="btn btn-outline" id="modeMcBtn" onclick="startQuiz('mc')">고1 필수 어휘 객관식 (5문제)</button>
        </div>

        <div class="progress-wrap">
          <div class="progress-bar" id="quizProgress"></div>
        </div>
        <div class="quiz-meta">
          <span id="quizStepText">문제 1 / 5</span>
          <span id="quizScoreText">현재 맞힌 개수: 0개</span>
        </div>

        <div id="quizBody"></div>
      </div>

      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;">
          <div>
            <h2>오답노트 모아보기 (<span id="wrongCount">0</span>개)</h2>
            <p class="sub" style="margin-bottom:0;">퀴즈에서 틀린 단어만 자동으로 저장됩니다.</p>
          </div>
          <div class="row-gap">
            <button class="btn btn-warn" id="retryWrongBtn" onclick="retryWrongQuestions()" disabled>틀린 문제만 다시 풀기</button>
            <button class="btn btn-outline" onclick="clearWrongNotes()">오답노트 비우기</button>
          </div>
        </div>
        <div id="wrongNoteList" style="margin-top:12px;">
          <p class="sub">아직 틀린 문제가 없습니다. 위에서 퀴즈를 풀어 보세요!</p>
        </div>
      </div>
    </section>

    <!-- TAB 2: 영단어 수준 진단기 -->
    <section class="panel" id="panel-1">
      <div class="card">
        <h2>영단어 수준 진단기 (0~100점 입력 검사)</h2>
        <p class="sub">점수를 입력하면 기준 점수표(RULES)와 비교해 추천 단어장을 알려 주고, 잘못된 입력도 안전하게 걸러 줍니다.</p>

        <div class="row-gap" style="margin-bottom:8px;">
          <span style="font-size:0.84rem; font-weight:700; color:var(--muted);">빠른 테스트:</span>
          <button class="btn btn-outline" onclick="testDiag('95')">95점</button>
          <button class="btn btn-outline" onclick="testDiag('78')">78점</button>
          <button class="btn btn-outline" onclick="testDiag('60')">60점</button>
          <button class="btn btn-outline" onclick="testDiag('40')">40점</button>
          <button class="btn btn-outline" onclick="testDiag('20')">20점</button>
          <button class="btn btn-outline" onclick="testDiag('abc')">"abc" 예외 테스트</button>
          <button class="btn btn-outline" onclick="testDiag('120')">120점 범위 테스트</button>
          <button class="btn btn-outline" onclick="testDiag('q')">q 종료 테스트</button>
        </div>

        <div class="input-row">
          <input type="text" id="diagInput" placeholder="0~100 사이 점수 입력 (종료 테스트: q)" onkeydown="if(event.key==='Enter') runDiag()" />
          <button class="btn btn-primary" onclick="runDiag()">진단하기</button>
        </div>

        <div class="diag-result" id="diagResult"></div>

        <h3 style="font-size:0.98rem; margin-top:18px;">기준 점수표 (RULES)</h3>
        <table>
          <thead>
            <tr>
              <th>점수 구간</th>
              <th>추천 영단어 수준</th>
              <th>학습 방향</th>
            </tr>
          </thead>
          <tbody>
            <tr><td>90점 이상</td><td>고1 심화 영단어 (다음 단계 도전 가능)</td><td>수능 기초 및 고2 확장 어휘 학습</td></tr>
            <tr><td>75 ~ 89점</td><td>고1 필수 영단어</td><td>고1 내신·모의고사 빈출 어휘 집중 암기</td></tr>
            <tr><td>55 ~ 74점</td><td>중3 핵심 영단어</td><td>다의어 및 헷갈리는 유의어·반의어 정리</td></tr>
            <tr><td>35 ~ 54점</td><td>중2 기본 영단어</td><td>기초 동사·형용사 중심 반복 암기</td></tr>
            <tr><td>34점 이하</td><td>중1 기초 영단어</td><td>가장 기본적인 일상·교과서 필수 어휘부터 시작</td></tr>
          </tbody>
        </table>
      </div>

      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center;">
          <h2>반복 진단 기록</h2>
          <button class="btn btn-outline" onclick="clearDiagHistory()">기록 지우기</button>
        </div>
        <div id="diagHistory" style="margin-top:10px;">
          <p class="sub">아직 진단 기록이 없습니다.</p>
        </div>
      </div>
    </section>

    <!-- TAB 3: 가장 많이 틀린 단어 -->
    <section class="panel" id="panel-2">
      <div class="card">
        <h2>가장 많이 틀린 영단어 찾기</h2>
        <p class="sub">친구 6명의 퀴즈 결과입니다. 아래 표의 ○ / ✗ 칸을 누르면 틀린 횟수와 1위 단어가 바로 다시 계산됩니다.</p>

        <div class="highlight-banner" id="topMissedBanner"></div>

        <div class="row-gap" style="margin-bottom:10px;">
          <button class="btn btn-outline active" id="sortOrigBtn" onclick="setMissSort('orig')">문제 순서</button>
          <button class="btn btn-outline" id="sortDescBtn" onclick="setMissSort('desc')">많이 틀린 순서</button>
          <button class="btn btn-outline" onclick="resetFriendData()">처음 결과로 되돌리기</button>
        </div>

        <div id="missedBars"></div>
      </div>

      <div class="card">
        <h2>친구들 결과표 (칸 클릭 시 ○ ↔ ✗ 변경)</h2>
        <p class="sub">개인정보 보호를 위해 실명 대신 번호(친구 1번~6번)로만 표시합니다.</p>
        <div style="overflow-x:auto;">
          <table id="friendTable"></table>
        </div>
      </div>
    </section>

    <!-- TAB 4: 학년별 성적 그래프 -->
    <section class="panel" id="panel-3">
      <div class="card">
        <h2>학년별 영단어 시험 평균 & 복습 효과 그래프</h2>
        <p class="sub">학년별 평균 점수(10점 만점)와 전날 복습 여부, 체감난이도('어려움') 응답 통계를 분석합니다.</p>

        <div class="bar-chart" id="gradeBarChart"></div>

        <div class="stat-grid" id="gradeStatGrid"></div>

        <h3 style="font-size:0.95rem; margin:12px 0 6px;">파이썬 콘솔 출력 형태 (■ 막대)</h3>
        <div class="console-box" id="consoleGraphOutput"></div>
      </div>

      <div class="card">
        <h2>새 시험 기록 추가하기</h2>
        <div class="row-gap">
          <select id="newGrade" style="padding:10px; border-radius:10px; border:1.5px solid var(--border);">
            <option value="중1">중1</option>
            <option value="중2">중2</option>
            <option value="중3">중3</option>
            <option value="고1" selected>고1</option>
          </select>
          <input type="number" id="newScore" min="0" max="10" step="0.5" placeholder="점수 (0~10)" style="width:130px; padding:10px; border-radius:10px; border:1.5px solid var(--border);" />
          <select id="newReview" style="padding:10px; border-radius:10px; border:1.5px solid var(--border);">
            <option value="O">전날 복습 O</option>
            <option value="X">전날 복습 X</option>
          </select>
          <select id="newDiff" style="padding:10px; border-radius:10px; border:1.5px solid var(--border);">
            <option value="쉬움">체감난이도: 쉬움</option>
            <option value="보통">체감난이도: 보통</option>
            <option value="어려움" selected>체감난이도: 어려움</option>
          </select>
          <button class="btn btn-primary" onclick="addGradeRecord()">기록 추가</button>
          <button class="btn btn-outline" onclick="resetGradeRecords()">초기화</button>
        </div>
      </div>
    </section>

    <!-- TAB 5: 통합 파이썬 코드 -->
    <section class="panel" id="panel-4">
      <div class="card">
        <h2>프로그램 구조 요약 (입력 → 처리 → 출력)</h2>
        <div class="stat-grid">
          <div class="stat-box">
            <div class="label">1. 입력 (INPUT)</div>
            <div class="val" style="font-size:0.95rem;">O/X 퀴즈 답안, 0~100점 시험 점수, 학년별 기록</div>
          </div>
          <div class="stat-box">
            <div class="label">2. 처리 (PROCESS)</div>
            <div class="val" style="font-size:0.95rem;">예외 입력 검사, RULES 구간 판별, 오답·평균 집계</div>
          </div>
          <div class="stat-box">
            <div class="label">3. 출력 (OUTPUT)</div>
            <div class="val" style="font-size:0.95rem;">추천 단어 수준, 최다 오답 단어, 학년별 막대 그래프</div>
          </div>
        </div>
      </div>

      <div class="card">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
          <h2>통합 Python 핵심 코드</h2>
          <button class="btn btn-primary" onclick="copyPythonCode()">파이썬 코드 복사</button>
        </div>
        <div class="console-box" id="pythonSourceCode"></div>
      </div>
    </section>
  </div>

  <script>
    /* ================= 탭 전환 ================= */
    function switchTab(idx) {
      document.querySelectorAll(".tab-btn").forEach((b, i) => b.classList.toggle("active", i === idx));
      document.querySelectorAll(".panel").forEach((p, i) => p.classList.toggle("active", i === idx));
    }

    /* ================= 1. 직접 문제 풀기 & 오답노트 ================= */
    const OX_QUESTIONS = [
      {
        id: "ox1",
        wordIdx: 0,
        word: "adopt / adapt",
        prompt: "adopt는 '입양하다, 채택하다'이고 adapt는 '적응하다, 조정하다'라는 뜻이다.",
        options: ["O (맞다)", "X (틀리다)"],
        answer: 0,
        explain: "adopt(o)는 '채택하다·입양하다', adapt(a)는 환경에 '적응하다'입니다."
      },
      {
        id: "ox2",
        wordIdx: 1,
        word: "affect / effect",
        prompt: "affect는 주로 명사로 '결과, 효과'를 뜻하고, effect는 동사로 '영향을 미치다'를 뜻한다.",
        options: ["O (맞다)", "X (틀리다)"],
        answer: 1,
        explain: "반대입니다! affect가 주로 동사('영향을 미치다'), effect가 주로 명사('효과·결과')입니다."
      },
      {
        id: "ox3",
        wordIdx: 2,
        word: "hardly",
        prompt: "hardly는 '매우 열심히'라는 뜻의 긍정 부사이다.",
        options: ["O (맞다)", "X (틀리다)"],
        answer: 1,
        explain: "hardly는 '거의 ~않다'라는 부정어입니다. '열심히'는 hard를 씁니다."
      },
      {
        id: "ox4",
        wordIdx: 3,
        word: "confirm",
        prompt: "confirm은 사실이나 예약을 '확인하다, 확정하다'라는 뜻이다.",
        options: ["O (맞다)", "X (틀리다)"],
        answer: 0,
        explain: "정답! confirm은 '확인하다·확정하다', conform은 '순응하다'입니다."
      },
      {
        id: "ox5",
        wordIdx: 4,
        word: "desert / dessert",
        prompt: "desert는 '후식(디저트)'이고, dessert는 '사막, 버리다'라는 뜻이다.",
        options: ["O (맞다)", "X (틀리다)"],
        answer: 1,
        explain: "s가 1개인 desert가 '사막·버리다', s가 2개인 dessert가 '후식'입니다."
      }
    ];

    const MC_QUESTIONS = [
      {
        id: "mc1",
        word: "reluctant",
        prompt: "다음 중 reluctant의 뜻으로 알맞은 것은?",
        options: ["기꺼이 하는", "꺼리는, 마지못해 하는", "즉각적인", "풍부한"],
        answer: 1,
        explain: "be reluctant to ~는 '~하기를 꺼리다'라는 고1 필수 표현입니다."
      },
      {
        id: "mc2",
        word: "inevitable",
        prompt: "다음 중 inevitable의 뜻으로 알맞은 것은?",
        options: ["피할 수 없는, 필연적인", "일시적인", "모호한", "자발적인"],
        answer: 0,
        explain: "inevitable은 '피할 수 없는, 필연적인'이라는 뜻입니다."
      },
      {
        id: "mc3",
        word: "distinguish",
        prompt: "distinguish A from B에서 distinguish의 뜻은?",
        options: ["방해하다", "구별하다", "유지하다", "추정하다"],
        answer: 1,
        explain: "distinguish는 '구별하다, 식별하다'라는 뜻입니다."
      },
      {
        id: "mc4",
        word: "compensate",
        prompt: "다음 중 compensate의 뜻으로 알맞은 것은?",
        options: ["보상하다, 벌충하다", "축소하다", "거절하다", "관찰하다"],
        answer: 0,
        explain: "compensate (for)는 손실이나 부족한 부분을 '보상하다, 메우다'입니다."
      },
      {
        id: "mc5",
        word: "diminish",
        prompt: "다음 중 diminish의 뜻으로 알맞은 것은?",
        options: ["증가하다", "줄어들다, 감소하다", "복잡하게 만들다", "설득하다"],
        answer: 1,
        explain: "diminish는 크기·중요성 등이 '줄어들다, 약화시키다'라는 뜻입니다."
      }
    ];

    let quizMode = "ox";
    let activeQuestions = [];
    let qIndex = 0;
    let qScore = 0;
    let qAnswered = false;
    let lastOxResults = null;
    const wrongNotesMap = new Map();

    function startQuiz(mode, customQuestions = null) {
      quizMode = mode;
      document.getElementById("modeOxBtn").classList.toggle("active", mode === "ox" && !customQuestions);
      document.getElementById("modeMcBtn").classList.toggle("active", mode === "mc" && !customQuestions);

      if (customQuestions) {
        activeQuestions = customQuestions;
      } else {
        activeQuestions = mode === "ox" ? [...OX_QUESTIONS] : [...MC_QUESTIONS];
        if (mode === "ox") lastOxResults = [true, true, true, true, true];
      }
      qIndex = 0;
      qScore = 0;
      qAnswered = false;
      renderQuestion();
    }

    function renderQuestion() {
      const total = activeQuestions.length;
      const pct = Math.round((qIndex / total) * 100);
      document.getElementById("quizProgress").style.width = pct + "%";
      document.getElementById("quizStepText").textContent = `문제 ${Math.min(qIndex + 1, total)} / ${total}`;
      document.getElementById("quizScoreText").textContent = `현재 맞힌 개수: ${qScore}개`;

      if (qIndex >= total) {
        renderQuizResult();
        return;
      }

      const q = activeQuestions[qIndex];
      qAnswered = false;

      const optionsHtml = q.options
        .map((opt, idx) => `<button class="opt-btn" id="opt-${idx}" onclick="submitAnswer(${idx})">${opt}</button>`)
        .join("");

      document.getElementById("quizBody").innerHTML = `
        <div class="q-box">
          <div class="q-word">${q.word}</div>
          <div class="q-prompt">${q.prompt}</div>
          <div class="options-grid">${optionsHtml}</div>
          <div class="feedback-box" id="qFeedback"></div>
          <div style="margin-top:12px; text-align:right;">
            <button class="btn btn-primary" id="nextQBtn" style="display:none;" onclick="nextQuestion()">다음 문제 →</button>
          </div>
        </div>
      `;
    }

    function submitAnswer(selectedIdx) {
      if (qAnswered) return;
      qAnswered = true;

      const q = activeQuestions[qIndex];
      const isCorrect = selectedIdx === q.answer;

      q.options.forEach((_, idx) => {
        const btn = document.getElementById(`opt-${idx}`);
        btn.disabled = true;
        if (idx === q.answer) btn.classList.add("correct");
        else if (idx === selectedIdx && !isCorrect) btn.classList.add("wrong");
      });

      if (isCorrect) {
        qScore++;
        wrongNotesMap.delete(q.id);
      } else {
        wrongNotesMap.set(q.id, q);
      }

      if (typeof q.wordIdx === "number" && lastOxResults) {
        lastOxResults[q.wordIdx] = isCorrect;
      }

      document.getElementById("quizScoreText").textContent = `현재 맞힌 개수: ${qScore}개`;
      const fb = document.getElementById("qFeedback");
      fb.className = `feedback-box show ${isCorrect ? "ok" : "no"}`;
      fb.innerHTML = `<strong>${isCorrect ? "정답입니다!" : "오답입니다!"}</strong> ${q.explain}`;
      document.getElementById("nextQBtn").style.display = "inline-flex";
      renderWrongNotes();
    }

    function nextQuestion() {
      qIndex++;
      renderQuestion();
    }

    function renderQuizResult() {
      const total = activeQuestions.length;
      const convertedScore = Math.round((qScore / total) * 100);
      document.getElementById("quizProgress").style.width = "100%";

      let comment = "기초 단어부터 차근차근 복습하면 금방 오릅니다!";
      if (convertedScore >= 80) comment = "아주 탄탄합니다! 헷갈리는 단어까지 잘 구분하고 있어요.";
      else if (convertedScore >= 60) comment = "기본기는 좋지만 헷갈리는 어휘 몇 개만 다시 잡으면 완벽해요.";

      const applyOxBtn =
        quizMode === "ox" && lastOxResults
          ? `<button class="btn btn-outline" onclick="applyMyOxToFriends()">내 O/X 결과를 '많이 틀린 단어' 표에 반영</button>`
          : "";

      document.getElementById("quizBody").innerHTML = `
        <div class="q-box">
          <div class="q-word">퀴즈 완료! ${total}문제 중 ${qScore}문제 정답 (${convertedScore}점)</div>
          <p style="margin:8px 0 14px;">${comment}</p>
          <div class="row-gap">
            <button class="btn btn-primary" onclick="sendQuizScoreToDiag(${convertedScore})">이 점수(${convertedScore}점)로 수준 진단하기</button>
            ${applyOxBtn}
            <button class="btn btn-outline" onclick="startQuiz('${quizMode}')">다시 풀기</button>
          </div>
        </div>
      `;
    }

    function renderWrongNotes() {
      const listEl = document.getElementById("wrongNoteList");
      const count = wrongNotesMap.size;
      document.getElementById("wrongCount").textContent = count;
      document.getElementById("retryWrongBtn").disabled = count === 0;

      if (count === 0) {
        listEl.innerHTML = `<p class="sub">틀린 문제가 없습니다.</p>`;
        return;
      }

      listEl.innerHTML = Array.from(wrongNotesMap.values())
        .map(
          (q) => `
          <div class="wrong-item">
            <strong>${q.word}</strong> — ${q.explain}
          </div>`
        )
        .join("");
    }

    function retryWrongQuestions() {
      if (wrongNotesMap.size === 0) return;
      startQuiz(quizMode, Array.from(wrongNotesMap.values()));
    }

    function clearWrongNotes() {
      wrongNotesMap.clear();
      renderWrongNotes();
    }

    function sendQuizScoreToDiag(score) {
      switchTab(1);
      document.getElementById("diagInput").value = score;
      runDiag();
    }

    /* ================= 2. 영단어 수준 진단기 ================= */
    const RULES = [
      { limit: 90, level: "고1 심화 영단어 (다음 단계 도전 가능)", desc: "고1 수준 어휘가 탄탄합니다. 수능 기초 어휘로 넘어가도 좋습니다." },
      { limit: 75, level: "고1 필수 영단어", desc: "기본기가 잡혀 있어 고1 내신·모의고사 필수 어휘를 집중 암기하면 좋습니다." },
      { limit: 55, level: "중3 핵심 영단어", desc: "중학 심화~고1 연결 구간의 핵심 다의어와 혼동 어휘를 먼저 다져 보세요." },
      { limit: 35, level: "중2 기본 영단어", desc: "기초 동사·형용사 위주로 매일 15개씩 반복 암기하는 것을 추천합니다." }
    ];
    const DEFAULT_LEVEL = { level: "중1 기초 영단어", desc: "가장 기초가 되는 교과서 기본 어휘부터 천천히 시작해 보세요." };

    const diagLogs = [];

    function recommend(score) {
      for (const rule of RULES) {
        if (score >= rule.limit) return rule;
      }
      return DEFAULT_LEVEL;
    }

    function testDiag(val) {
      document.getElementById("diagInput").value = val;
      runDiag();
    }

    function runDiag() {
      const raw = document.getElementById("diagInput").value.trim();
      const resEl = document.getElementById("diagResult");

      if (raw.toLowerCase() === "q") {
        resEl.className = "diag-result show quit";
        resEl.innerHTML = "종료 명령(q)이 입력되었습니다. 실제 파이썬에서는 while 반복문이 여기서 종료됩니다. (웹에서는 새 점수를 입력하면 계속 진단할 수 있어요!)";
        return;
      }

      const score = Number(raw);
      if (raw === "" || Number.isNaN(score) || score < 0 || score > 100) {
        resEl.className = "diag-result show error";
        resEl.innerHTML = `입력 오류 방지: "${raw || "빈칸"}"은 올바른 점수가 아닙니다. 0~100 사이의 숫자로 다시 입력해 주세요!`;
        return;
      }

      const rec = recommend(score);
      resEl.className = "diag-result show valid";
      resEl.innerHTML = `
        <div style="font-size:1.05rem; margin-bottom:4px;">${score}점 진단 결과 → <strong>${rec.level}</strong></div>
        <div style="font-size:0.88rem; font-weight:500;">${rec.desc}</div>
      `;

      diagLogs.unshift({ score, level: rec.level });
      renderDiagHistory();
    }

    function renderDiagHistory() {
      const box = document.getElementById("diagHistory");
      if (diagLogs.length === 0) {
        box.innerHTML = `<p class="sub">아직 진단 기록이 없습니다.</p>`;
        return;
      }
      box.innerHTML = diagLogs
        .map((item, i) => `<div style="padding:7px 0; border-bottom:1px solid var(--border); font-size:0.9rem;">#${diagLogs.length - i} · <strong>${item.score}점</strong> → ${item.level}</div>`)
        .join("");
    }

    function clearDiagHistory() {
      diagLogs.length = 0;
      renderDiagHistory();
    }

    /* ================= 3. 가장 많이 틀린 단어 분석 ================= */
    const WORDS_LIST = [
      "adopt / adapt",
      "affect / effect",
      "hardly (거의 ~않다)",
      "confirm (확인하다)",
      "desert / dessert"
    ];

    const INITIAL_FRIENDS = [
      { name: "친구 1번", res: [false, true, false, true, true] },
      { name: "친구 2번", res: [false, false, false, true, false] },
      { name: "친구 3번", res: [true, true, false, true, true] },
      { name: "친구 4번", res: [false, true, false, true, false] },
      { name: "친구 5번", res: [false, false, true, false, false] },
      { name: "친구 6번", res: [true, true, false, true, true] }
    ];

    let friendRows = JSON.parse(JSON.stringify(INITIAL_FRIENDS));
    let missSortMode = "orig";

    function setMissSort(mode) {
      missSortMode = mode;
      document.getElementById("sortOrigBtn").classList.toggle("active", mode === "orig");
      document.getElementById("sortDescBtn").classList.toggle("active", mode === "desc");
      renderMissedSection();
    }

    function resetFriendData() {
      friendRows = JSON.parse(JSON.stringify(INITIAL_FRIENDS));
      renderMissedSection();
    }

    function applyMyOxToFriends() {
      if (!lastOxResults) return;
      const existingIdx = friendRows.findIndex((r) => r.name === "나 (내 기록)");
      if (existingIdx >= 0) friendRows[existingIdx].res = [...lastOxResults];
      else friendRows.push({ name: "나 (내 기록)", res: [...lastOxResults] });
      switchTab(2);
      renderMissedSection();
    }

    function toggleFriendCell(rIdx, cIdx) {
      friendRows[rIdx].res[cIdx] = !friendRows[rIdx].res[cIdx];
      renderMissedSection();
    }

    function renderMissedSection() {
      const totalPeople = friendRows.length;
      const stats = WORDS_LIST.map((word, idx) => {
        const wrongCount = friendRows.reduce((acc, row) => acc + (row.res[idx] ? 0 : 1), 0);
        return { idx, word, wrongCount };
      });

      const maxWrong = Math.max(...stats.map((s) => s.wrongCount));
      const topWords = stats.filter((s) => s.wrongCount === maxWrong && maxWrong > 0);

      const banner = document.getElementById("topMissedBanner");
      if (topWords.length === 0) {
        banner.innerHTML = `<div class="big-word">틀린 단어가 없습니다!</div><div>모두 다 맞혔습니다.</div>`;
      } else {
        const names = topWords.map((w) => w.word).join(", ");
        banner.innerHTML = `
          <div style="font-size:0.84rem; font-weight:700; color:#be123c;">가장 많이 틀린 단어</div>
          <div class="big-word">${names}</div>
          <div style="font-size:0.9rem;">전체 ${totalPeople}명 중 <strong>${maxWrong}명</strong>이 틀렸어요 · 오답 복습 맨 위에 올려 둬요!</div>
        `;
      }

      const sorted = missSortMode === "desc" ? [...stats].sort((a, b) => b.wrongCount - a.wrongCount) : stats;
      document.getElementById("missedBars").innerHTML = sorted
        .map((item) => {
          const isTop = item.wrongCount === maxWrong && maxWrong > 0;
          const marks = "✗".repeat(item.wrongCount) + "●".repeat(totalPeople - item.wrongCount);
          return `
            <div class="miss-row ${isTop ? "top" : ""}">
              <div>
                <strong>${item.word}</strong>
                ${isTop ? '<span class="badge-top">가장 많이 틀림</span>' : ""}
                <div style="font-size:0.84rem; color:var(--muted); margin-top:2px;">${marks}</div>
              </div>
              <div style="font-weight:800; color:${isTop ? "var(--danger)" : "var(--text)"};">${item.wrongCount}명 틀림</div>
            </div>
          `;
        })
        .join("");

      let thead = `<thead><tr><th>응시자</th>`;
      WORDS_LIST.forEach((w, i) => {
        thead += `<th>${i + 1}번<br><span style="font-weight:500; font-size:0.76rem;">${w.split(" ")[0]}</span></th>`;
      });
      thead += `</tr></thead>`;

      let tbody = `<tbody>`;
      friendRows.forEach((row, rIdx) => {
        tbody += `<tr><th>${row.name}</th>`;
        row.res.forEach((ok, cIdx) => {
          tbody += `<td class="cell-toggle ${ok ? "mark-o" : "mark-x"}" onclick="toggleFriendCell(${rIdx}, ${cIdx})">${ok ? "○" : "✗"}</td>`;
        });
        tbody += `</tr>`;
      });

      tbody += `<tr style="background:#f8fafc; font-weight:700;"><th>틀림 합계</th>`;
      stats.forEach((s) => {
        tbody += `<td style="color:var(--danger);">${s.wrongCount}명</td>`;
      });
      tbody += `</tr></tbody>`;

      document.getElementById("friendTable").innerHTML = thead + tbody;
    }

    /* ================= 4. 학년별 성적 그래프 ================= */
    const INITIAL_RECORDS = [
      { grade: "중1", score: 9, review: "O", diff: "쉬움" },
      { grade: "중1", score: 8, review: "O", diff: "쉬움" },
      { grade: "중1", score: 9, review: "X", diff: "보통" },
      { grade: "중2", score: 8, review: "O", diff: "보통" },
      { grade: "중2", score: 7, review: "X", diff: "보통" },
      { grade: "중2", score: 7, review: "O", diff: "어려움" },
      { grade: "중3", score: 7, review: "O", diff: "보통" },
      { grade: "중3", score: 5, review: "X", diff: "어려움" },
      { grade: "중3", score: 6, review: "O", diff: "어려움" },
      { grade: "고1", score: 5, review: "O", diff: "어려움" },
      { grade: "고1", score: 3, review: "X", diff: "어려움" },
      { grade: "고1", score: 4, review: "X", diff: "어려움" }
    ];

    let gradeRecords = JSON.parse(JSON.stringify(INITIAL_RECORDS));

    function addGradeRecord() {
      const grade = document.getElementById("newGrade").value;
      const score = Number(document.getElementById("newScore").value);
      const review = document.getElementById("newReview").value;
      const diff = document.getElementById("newDiff").value;

      if (Number.isNaN(score) || score < 0 || score > 10) {
        alert("점수는 0~10 사이 숫자로 입력해 주세요!");
        return;
      }
      gradeRecords.push({ grade, score, review, diff });
      document.getElementById("newScore").value = "";
      renderGradeSection();
    }

    function resetGradeRecords() {
      gradeRecords = JSON.parse(JSON.stringify(INITIAL_RECORDS));
      renderGradeSection();
    }

    function renderGradeSection() {
      const grades = ["중1", "중2", "중3", "고1"];
      const avgs = grades.map((g) => {
        const list = gradeRecords.filter((r) => r.grade === g);
        const avg = list.length ? list.reduce((a, b) => a + b.score, 0) / list.length : 0;
        const hardCount = list.filter((r) => r.diff === "어려움").length;
        return { grade: g, avg: Number(avg.toFixed(1)), count: list.length, hardCount };
      });

      document.getElementById("gradeBarChart").innerHTML = avgs
        .map(
          (item) => `
          <div class="bar-col">
            <div class="bar-val">${item.avg}점</div>
            <div class="bar-fill" style="height:${Math.round((item.avg / 10) * 140)}px;"></div>
            <div class="bar-label">${item.grade} (${item.count}명)</div>
          </div>`
        )
        .join("");

      const revO = gradeRecords.filter((r) => r.review === "O");
      const revX = gradeRecords.filter((r) => r.review === "X");
      const avgO = revO.length ? (revO.reduce((a, b) => a + b.score, 0) / revO.length).toFixed(1) : 0;
      const avgX = revX.length ? (revX.reduce((a, b) => a + b.score, 0) / revX.length).toFixed(1) : 0;
      const hardest = [...avgs].sort((a, b) => b.hardCount - a.hardCount)[0];

      document.getElementById("gradeStatGrid").innerHTML = `
        <div class="stat-box">
          <div class="label">전날 복습 O 평균</div>
          <div class="val" style="color:var(--primary);">${avgO}점 (${revO.length}명)</div>
        </div>
        <div class="stat-box">
          <div class="label">전날 복습 X 평균</div>
          <div class="val">${avgX}점 (${revX.length}명)</div>
        </div>
        <div class="stat-box">
          <div class="label">'어려움' 최다 학년</div>
          <div class="val" style="color:var(--danger);">${hardest.grade} (${hardest.hardCount}회)</div>
        </div>
      `;

      let lines = ["[학년별 영단어 시험 평균 그래프 (10점 만점)]"];
      avgs.forEach((item) => {
        const blocks = "■".repeat(Math.round(item.avg));
        lines.push(`${item.grade} | ${blocks.padEnd(10, "□")} ${item.avg}점`);
      });
      lines.push(`\n- 전날 복습 시 평균 ${avgO}점 vs 미복습 ${avgX}점 (+${(avgO - avgX).toFixed(1)}점 차이)`);
      lines.push(`- 체감난이도 '어려움'이 가장 많이 나온 학년: ${hardest.grade} (${hardest.hardCount}회)`);
      document.getElementById("consoleGraphOutput").textContent = lines.join("\n");
    }

    /* ================= 5. 통합 파이썬 코드 ================= */
    const PYTHON_CODE = `# 영단어 수준 진단 & 오답·성적 분석 통합 프로그램

RULES = [
    (90, "고1 심화 영단어 (다음 단계 도전 가능)"),
    (75, "고1 필수 영단어"),
    (55, "중3 핵심 영단어"),
    (35, "중2 기본 영단어"),
]

def recommend(score):
    for limit, level in RULES:
        if score >= limit:
            return level
    return "중1 기초 영단어"

def ask_number(prompt):
    while True:
        raw = input(prompt).strip()
        if raw.lower() == "q":
            return None
        try:
            score = int(raw)
            if 0 <= score <= 100:
                return score
            print("0~100 사이의 숫자로 입력해 주세요!")
        except ValueError:
            print("숫자만 입력하거나 종료하려면 q를 입력하세요!")

def find_most_missed():
    words = ["adopt / adapt", "affect / effect", "hardly", "confirm", "desert / dessert"]
    results = [
        ["X", "O", "X", "O", "O"],
        ["X", "X", "X", "O", "X"],
        ["O", "O", "X", "O", "O"],
        ["X", "O", "X", "O", "X"],
        ["X", "X", "O", "X", "X"],
        ["O", "O", "X", "O", "O"],
    ]
    wrong_counts = [sum(1 for row in results if row[i] == "X") for i in range(len(words))]
    max_wrong = max(wrong_counts)
    for w, cnt in zip(words, wrong_counts):
        tag = " <- 가장 많이 틀림" if cnt == max_wrong else ""
        print(f"{w}: {cnt}명 틀림 {'✗' * cnt}{tag}")

# 실행 예시
while True:
    score = ask_number("영단어 시험 점수(0~100)를 입력하세요 (종료: q): ")
    if score is None:
        print("진단을 종료합니다.")
        break
    print(f"-> {score}점 추천 수준: {recommend(score)}\\n")`;

    function copyPythonCode() {
      navigator.clipboard.writeText(PYTHON_CODE).then(() => {
        alert("파이썬 코드가 클립보드에 복사되었습니다!");
      });
    }

    /* 초기 렌더링 */
    document.getElementById("pythonSourceCode").textContent = PYTHON_CODE;
    startQuiz("ox");
    renderMissedSection();
    renderGradeSection();
  </script>
</body>
</html>
