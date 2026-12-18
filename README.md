[index.html](https://github.com/user-attachments/files/36532098/index.html)
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>개인정보 비식별 도구</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+KR:wght@400;500;600;700&display=swap">
<style>
:root {
  /* 레이아웃: 소개 → 변환 방식·탐지 항목 → 입력/결과 2단 → 탐지 내역. 결과의 가려진 부분은 먹칠한 띠(redaction)로 보인다. */
  --bg: #f2f4f7;
  --surface: #ffffff;
  --ink: #151a21;
  --muted: #566170;
  --line: #d7dde5;
  --accent: #0b6b66;
  --accent-fg: #ffffff;
  --accent-soft: #dcefed;
  --mark-bg: #1a212b;
  --mark-fg: #eef2f6;
  --focus: #0b6b66;
  --font-body: 'IBM Plex Sans KR', 'Apple SD Gothic Neo', 'Malgun Gothic', system-ui, sans-serif;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0e1217;
    --surface: #161b22;
    --ink: #e7ebf0;
    --muted: #9aa6b5;
    --line: #2a323d;
    --accent: #4fd1c5;
    --accent-fg: #04211e;
    --accent-soft: #12312f;
    --mark-bg: #2f3947;
    --mark-fg: #f1f5f9;
    --focus: #4fd1c5;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #0e1217;
  --surface: #161b22;
  --ink: #e7ebf0;
  --muted: #9aa6b5;
  --line: #2a323d;
  --accent: #4fd1c5;
  --accent-fg: #04211e;
  --accent-soft: #12312f;
  --mark-bg: #2f3947;
  --mark-fg: #f1f5f9;
  --focus: #4fd1c5;
  color-scheme: dark;
}

* { box-sizing: border-box; }
body {
  background: var(--bg);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 15px;
  line-height: 1.6;
}
.wrap {
  max-width: 1120px;
  margin: 0 auto;
  padding-block: 28px 48px;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
  display: flex;
  flex-direction: column;
  gap: 20px;
}
header { display: flex; flex-direction: column; gap: 6px; }
.brand { display: flex; align-items: center; gap: 10px; }
.brand svg { flex: none; fill: var(--ink); }
h1 { margin: 0; font-size: 24px; line-height: 1.25; font-weight: 700; letter-spacing: -0.01em; text-wrap: balance; }
header p { margin: 0; color: var(--muted); max-width: 62ch; }
.privacy {
  display: inline-flex; align-items: center; gap: 6px; align-self: flex-start;
  margin-top: 4px; padding: 3px 10px; border-radius: 999px;
  background: var(--accent-soft); color: var(--accent); font-size: 13px; font-weight: 500;
}

.settings {
  background: var(--surface); border: 1px solid var(--line); border-radius: 8px;
  padding: 16px; display: flex; flex-direction: column; gap: 16px;
}
.row { display: flex; flex-wrap: wrap; gap: 8px 20px; align-items: flex-start; }
.label { font-size: 13px; font-weight: 600; color: var(--muted); letter-spacing: 0.02em; min-width: 5.5em; padding-top: 6px; }
.grow { flex: 1 1 320px; min-width: 0; display: flex; flex-direction: column; gap: 6px; }

fieldset.seg { border: 0; margin: 0; padding: 0; min-width: 0; display: flex; flex-direction: column; gap: 6px; flex: 1 1 320px; }
fieldset.seg legend { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
.seg-opts { display: inline-flex; flex-wrap: wrap; border: 1px solid var(--line); border-radius: 6px; overflow: hidden; align-self: flex-start; max-width: 100%; }
.seg label { position: relative; display: block; }
.seg input { position: absolute; opacity: 0; inset: 0; margin: 0; cursor: pointer; }
.seg span { display: block; padding: 7px 14px; font-size: 14px; border-right: 1px solid var(--line); }
.seg label:last-child span { border-right: 0; }
.seg input:checked + span { background: var(--ink); color: var(--bg); font-weight: 600; }
.seg input:focus-visible + span { outline: 2px solid var(--focus); outline-offset: -2px; }

.hint { margin: 0; font-size: 13px; color: var(--muted); }
.hint b { font-weight: 600; color: var(--ink); }

.chips { display: flex; flex-wrap: wrap; gap: 8px; flex: 1 1 320px; min-width: 0; }
.chip {
  font: inherit; font-size: 13px; cursor: pointer; display: inline-flex; align-items: center; gap: 8px;
  padding: 4px 6px 4px 12px; border-radius: 6px; border: 1px solid var(--line);
  background: transparent; color: var(--muted);
}
.chip[aria-pressed="true"] { background: var(--accent-soft); border-color: var(--accent); color: var(--ink); }
.chip .n {
  min-width: 2.2em; text-align: center; padding: 0 6px; border-radius: 4px; font-size: 12px;
  font-variant-numeric: tabular-nums; background: var(--bg); color: var(--muted);
}
.chip[aria-pressed="true"] .n { background: var(--accent); color: var(--accent-fg); }
.chip[aria-pressed="true"] .n.zero { background: var(--surface); color: var(--muted); }
.chip:focus-visible, .btn:focus-visible, summary:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }

details.custom summary { cursor: pointer; font-size: 14px; color: var(--accent); font-weight: 500; width: fit-content; }
details.custom textarea { margin-top: 8px; height: 76px; }

textarea, .out {
  width: 100%; font: inherit; font-size: 14.5px; line-height: 1.65; color: var(--ink);
  background: var(--surface); border: 1px solid var(--line); border-radius: 8px; padding: 12px 14px;
}
textarea { display: block; resize: vertical; }
textarea:focus-visible, .out:focus-visible { outline: 2px solid var(--focus); outline-offset: 1px; }

.panes { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
@media (max-width: 859px) { .panes { grid-template-columns: minmax(0, 1fr); } }
.pane { display: flex; flex-direction: column; gap: 8px; min-width: 0; }
.pane-h { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 8px; min-height: 36px; }
.pane-h label, .pane-h h2 { margin: 0; font-size: 15px; font-weight: 600; }
.acts { display: flex; flex-wrap: wrap; gap: 8px; }
.btn {
  font: inherit; font-size: 13.5px; cursor: pointer; padding: 6px 12px; border-radius: 6px;
  border: 1px solid var(--line); background: var(--surface); color: var(--ink);
}
.btn:hover { border-color: var(--muted); }
.btn.primary { background: var(--accent); border-color: var(--accent); color: var(--accent-fg); font-weight: 600; }
.btn.primary:hover { filter: brightness(1.06); }

#inp, .out { height: clamp(280px, 50vh, 520px); }
.out { overflow: auto; white-space: pre-wrap; overflow-wrap: anywhere; }
.out .ph { color: var(--muted); }
.out mark {
  background: var(--mark-bg); color: var(--mark-fg); border-radius: 3px; padding: 1px 5px; font-weight: 500;
  box-decoration-break: clone; -webkit-box-decoration-break: clone;
}

details.log { background: var(--surface); border: 1px solid var(--line); border-radius: 8px; padding: 12px 16px; }
details.log summary { cursor: pointer; font-weight: 600; }
.tbl { overflow-x: auto; margin-top: 12px; }
table { border-collapse: collapse; width: 100%; font-size: 13.5px; }
th, td { text-align: left; padding: 6px 12px 6px 0; border-bottom: 1px solid var(--line); vertical-align: top; overflow-wrap: anywhere; }
th { color: var(--muted); font-weight: 600; font-size: 12.5px; white-space: nowrap; }
td:first-child { white-space: nowrap; }
td.o { color: var(--muted); }

.notes { margin: 0; padding: 0; list-style: none; display: flex; flex-direction: column; gap: 4px; color: var(--muted); font-size: 13px; }

@media (prefers-reduced-motion: reduce) { * { transition: none !important; animation: none !important; } }
html{color-scheme:light}
body{margin:0}
[hidden]{display:none!important}
</style>

</head>
<body>
<div class="wrap">
  <header>
    <div class="brand">
      <svg width="30" height="22" viewBox="0 0 30 22" aria-hidden="true">
        <rect x="0" y="1" width="30" height="4" rx="1" opacity=".35"/>
        <rect x="0" y="9" width="22" height="4" rx="1"/>
        <rect x="0" y="17" width="26" height="4" rx="1" opacity=".35"/>
      </svg>
      <h1>개인정보 비식별 도구</h1>
    </div>
    <p>텍스트를 붙여넣으면 이름, 주민등록번호, 전화번호, 계좌번호 같은 개인정보를 찾아 가려 줍니다.</p>
    <span class="privacy">
      <svg width="13" height="13" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 1a3.5 3.5 0 0 0-3.5 3.5V6H3.5A1.5 1.5 0 0 0 2 7.5v6A1.5 1.5 0 0 0 3.5 15h9a1.5 1.5 0 0 0 1.5-1.5v-6A1.5 1.5 0 0 0 12.5 6h-1V4.5A3.5 3.5 0 0 0 8 1Zm2 5H6V4.5a2 2 0 1 1 4 0V6Z"/></svg>
      이 페이지 안에서만 처리하며 입력 내용을 저장하거나 전송하지 않습니다
    </span>
  </header>

  <section class="settings" aria-label="변환 설정">
    <div class="row">
      <span class="label" id="modeLabel">변환 방식</span>
      <fieldset class="seg" aria-labelledby="modeLabel">
        <legend>변환 방식</legend>
        <div class="seg-opts">
          <label><input type="radio" name="mode" value="partial" checked><span>부분 마스킹</span></label>
          <label><input type="radio" name="mode" value="tag"><span>유형 태그</span></label>
          <label><input type="radio" name="mode" value="serial"><span>일련번호 가명</span></label>
        </div>
        <p class="hint" id="modeEx"></p>
      </fieldset>
    </div>
    <div class="row">
      <span class="label" id="chipLabel">탐지 항목</span>
      <div class="chips" id="chips" role="group" aria-labelledby="chipLabel"></div>
    </div>
    <details class="custom">
      <summary>지정 단어 추가 (이름, 회사명처럼 꼭 가려야 하는 단어)</summary>
      <label for="custom" class="hint">줄바꿈이나 쉼표로 구분해 입력하세요. 입력한 단어는 모두 가려집니다.</label>
      <textarea id="custom" spellcheck="false" placeholder="예) 홍길동, 가나다상사"></textarea>
    </details>
  </section>

  <div class="panes">
    <section class="pane">
      <div class="pane-h">
        <label for="inp">원본 입력</label>
        <div class="acts">
          <button type="button" class="btn" id="btnSample">예시 불러오기</button>
          <button type="button" class="btn" id="btnClear">지우기</button>
        </div>
      </div>
      <textarea id="inp" spellcheck="false" placeholder="여기에 텍스트를 붙여넣으세요."></textarea>
      <p class="hint" id="hint"></p>
    </section>
    <section class="pane">
      <div class="pane-h">
        <h2 id="outLabel">비식별 결과</h2>
        <div class="acts">
          <button type="button" class="btn primary" id="btnCopy">결과 복사</button>
        </div>
      </div>
      <div class="out" id="out" role="region" aria-labelledby="outLabel" tabindex="0"></div>
      <p class="hint" id="status" aria-live="polite"></p>
    </section>
  </div>

  <details class="log">
    <summary id="logSummary">탐지 내역</summary>
    <div class="tbl">
      <table>
        <thead><tr><th>유형</th><th>원문</th><th>변환 결과</th></tr></thead>
        <tbody id="logBody"></tbody>
      </table>
    </div>
  </details>

  <ul class="notes">
    <li>패턴 규칙으로 찾기 때문에 놓치거나 잘못 가리는 경우가 있습니다. 외부에 공유하기 전에 결과를 한 번 확인하세요.</li>
    <li>이름은 성명, 담당자 같은 항목명 옆이나 님, 대리 같은 호칭 앞에서 찾습니다. 그 밖의 이름은 지정 단어로 추가하세요.</li>
    <li>부분 마스킹은 이메일 도메인과 주민등록번호 앞 7자리처럼 일부를 남깁니다. 완전히 가리려면 유형 태그를 쓰세요.</li>
  </ul>
</div>

<script>
// ==core-start==
const SURN = '김이박최정강조윤장임한오서신권황안송전홍고문양손배백허유남심노하곽성차주우구민류진지엄채원천방공현함변염여추도소석선설마길연위표명기반왕금옥육인맹제모탁국어은편용예봉경';
const COMPOUND = ['남궁', '황보', '제갈', '선우', '독고', '사공', '서문'];
const isSurname = s => COMPOUND.some(c => s.startsWith(c)) || SURN.includes(s[0]);
const STOP = new Set(['확인', '입력', '변경', '정보', '없음', '미상', '필수', '선택', '기재', '등록', '수정', '조회', '목록', '번호', '주소', '이메일', '연락처', '전화', '계좌', '은행', '고객', '회원', '선생', '교수', '학부모', '손님', '사용자', '이용자', '관리자', '담당', '본인', '동일', '해당', '기타', '이하', '미입력', '미기재', '상세', '내용', '한국', '우리', '정말']);

const CATS = {
  rrn:      { label: '주민·외국인등록번호', tag: '주민번호' },
  card:     { label: '카드번호', tag: '카드번호' },
  biz:      { label: '사업자등록번호', tag: '사업자번호' },
  email:    { label: '이메일', tag: '이메일' },
  phone:    { label: '전화번호', tag: '전화번호' },
  acct:     { label: '계좌번호', tag: '계좌번호' },
  passport: { label: '여권번호', tag: '여권번호' },
  plate:    { label: '차량번호', tag: '차량번호' },
  ip:       { label: 'IP 주소', tag: 'IP' },
  addr:     { label: '주소', tag: '주소' },
  birth:    { label: '생년월일', tag: '생년월일' },
  pw:       { label: '비밀번호·키', tag: '비밀정보' },
  uid:      { label: '아이디', tag: '아이디' },
  name:     { label: '이름', tag: '이름' },
  custom:   { label: '지정 단어', tag: '지정어' }
};
const ORDER = ['rrn', 'card', 'biz', 'email', 'phone', 'acct', 'passport', 'plate', 'ip', 'addr', 'birth', 'pw', 'uid', 'name'];

const digitsOf = s => s.replace(/\D/g, '');
const luhn = v => {
  const d = digitsOf(v); let sum = 0;
  for (let i = 0; i < d.length; i++) {
    let n = +d[d.length - 1 - i];
    if (i % 2) { n *= 2; if (n > 9) n -= 9; }
    sum += n;
  }
  return sum % 10 === 0;
};
const acctOk = v => { const n = digitsOf(v).length; return n >= 9 && n <= 16; };
const esc = s => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');

const NAME = '(?:(?:남궁|황보|제갈|선우|독고|사공|서문)[가-힣]{1,2}|[가-힣]{3}|[가-힣]{2})';
const NAME_HON = '(?:(?:남궁|황보|제갈|선우|독고|사공|서문)[가-힣]{1,2}|[가-힣]{3})';
const PART = '(?=$|[^가-힣]|[은는이가을를의께도와과만에입으한님])';
const NAME_LABELS = '이름|성명|성함|고객명|회원명|환자명|예금주|수취인|수신인|발신인|신청인|신청자|가입자|계약자|담당자|작성자|대표자|보호자|임차인|임대인|피보험자|학생명|학부모|받는\\s?분|보내는\\s?분';
const TITLES = '님|씨|대리|과장|차장|부장|팀장|실장|본부장|이사|상무|전무|대표|사원|주임|선임|책임|교수|박사|원장|선생|의원|의사|간호사|기사|사장';

// 위에서 아래로 우선순위. 겹치면 앞선 규칙이 이긴다.
const R = [
  { cat: 'rrn', re: /(?<!\d)\d{2}(?:0[1-9]|1[0-2])(?:0[1-9]|[12]\d|3[01])[- ]?[1-8]\d{6}(?!\d)/g },
  { cat: 'card', re: /(?<!\d)\d{4}([- ])\d{4}\1\d{4}\1\d{4}(?!\d)/g },
  { cat: 'card', re: /(?<!\d)\d{4}[- ]\d{6}[- ]\d{5}(?!\d)/g },
  { cat: 'card', re: /(?<!\d)\d{16}(?!\d)/g, ok: luhn },
  { cat: 'biz', re: /(?<![\d-])\d{3}-\d{2}-\d{5}(?![\d-])/g },
  { cat: 'email', re: /[A-Za-z0-9._%+-]+@[A-Za-z0-9-]+(?:\.[A-Za-z0-9-]+)*\.[A-Za-z]{2,}/g },
  { cat: 'phone', re: /(?<![\d-])01[016789][-. ]?\d{3,4}[-. ]?\d{4}(?![\d-])/g },
  { cat: 'phone', re: /\+82[-. ]?\(?0?\)?[-. ]?(?:1[016789]|2|[3-6][1-5]|70)[-. ]?\d{3,4}[-. ]?\d{4}(?!\d)/g },
  { cat: 'phone', re: /(?<![\d-])\(?(?:02|0[3-6][1-5]|070)\)?[-. ]?\d{3,4}[-. ]?\d{4}(?![\d-])/g },
  { cat: 'acct', grp: true, re: /(?:국민|신한|우리|하나|농협|기업|SC제일|제일|씨티|카카오뱅크|케이뱅크|토스뱅크|새마을금고|신협|우체국|수협|산업|부산|대구|광주|전북|경남|제주)(?:은행)?\s*[:：]?\s*(\d[\d-]{7,18}\d)/g, ok: acctOk },
  { cat: 'acct', grp: true, re: /(?:계좌(?:번호)?|입금(?:계좌)?|출금(?:계좌)?|환불계좌|account(?:\s?(?:no\.?|number))?)\s*[:：=]?\s*(?:[가-힣]{2,6}은행\s*)?(\d[\d-]{7,18}\d)/gi, ok: acctOk },
  { cat: 'acct', re: /(?<![\d-])\d{2,6}(?:-\d{2,8}){2,3}(?![\d-])/g, ok: acctOk },
  { cat: 'passport', re: /(?<![A-Za-z0-9])[MSRODG]\d{8}(?![A-Za-z0-9])/g },
  { cat: 'plate', re: /(?<!\d)\d{2,3}[가나다라마거너더러머버서어저고노도로모보소오조구누두루무부수우주하허호배] ?\d{4}(?!\d)/g },
  { cat: 'ip', re: /(?<![\d.])(?:(?:25[0-5]|2[0-4]\d|1?\d?\d)\.){3}(?:25[0-5]|2[0-4]\d|1?\d?\d)(?!\d)/g },
  { cat: 'addr', re: /(?:서울|부산|대구|인천|광주|대전|울산|세종|경기|강원|충북|충남|전북|전남|경북|경남|제주|충청북도|충청남도|전라북도|전라남도|경상북도|경상남도)[가-힣]*\s*[가-힣0-9]{1,10}(?:시|군|구)(?:\s*[가-힣0-9]{1,10}(?:구|읍|면))?\s*[가-힣0-9]{1,12}(?:로|길|동|읍|면|리)\s?\d+(?:-\d+)?(?:번지)?(?:\s?,?\s*(?:\d+동\s?)?\d+호)?/g },
  { cat: 'birth', grp: true, re: /(?:생년월일|생일|출생일|birth(?:\s?date)?|dob)\s*[:：=]?\s*(\d{4} ?[-./년] ?\d{1,2} ?[-./월] ?\d{1,2}(?: ?일)?|\d{6,8})/gi },
  { cat: 'pw', grp: true, re: /(?<![A-Za-z])(?:비밀번호|패스워드|암호|password|passwd|pwd|pw|token|api[_ -]?key|secret)\s*[:：=]\s*["']?([^\s"',;]{3,})/gi },
  { cat: 'uid', grp: true, re: /(?<![A-Za-z])(?:아이디|계정|로그인|user[_ -]?id|userid|user[_ -]?name|username|login|id)\s*[:：=]\s*["'(]?([A-Za-z0-9][A-Za-z0-9._@-]{2,})/gi },
  {
    cat: 'name', grp: true,
    re: new RegExp('(?:' + NAME_LABELS + ')\\s*[:：=]?\\s*(' + NAME + ')' + PART, 'g'),
    ok: (v, m) => !STOP.has(v) && (/[:：=]/.test(m[0]) || isSurname(v))
  },
  {
    cat: 'name', grp: true, at: 'start',
    re: new RegExp('(?<![가-힣])(' + NAME_HON + ')\\s?(?:' + TITLES + ')' + PART, 'g'),
    ok: v => isSurname(v) && !STOP.has(v)
  }
];

function detect(text, enabled, customWords) {
  const cand = [];
  if (customWords.length) {
    const re = new RegExp(customWords.map(esc).join('|'), 'gi');
    for (const m of text.matchAll(re)) cand.push({ start: m.index, end: m.index + m[0].length, cat: 'custom', pri: -1 });
  }
  R.forEach((rule, i) => {
    if (!enabled.has(rule.cat)) return;
    for (const m of text.matchAll(rule.re)) {
      const v = rule.grp ? m[1] : m[0];
      if (!v) continue;
      if (rule.ok && !rule.ok(v, m)) continue;
      const start = rule.at === 'start' ? m.index : m.index + m[0].length - v.length;
      cand.push({ start, end: start + v.length, cat: rule.cat, pri: i });
    }
  });
  if (enabled.has('name')) {
    const names = [...new Set(cand.filter(c => c.cat === 'name').map(c => text.slice(c.start, c.end)).filter(n => n.length >= 3))];
    if (names.length) {
      const re = new RegExp('(?<![가-힣])(?:' + names.map(esc).join('|') + ')' + PART, 'g');
      for (const m of text.matchAll(re)) cand.push({ start: m.index, end: m.index + m[0].length, cat: 'name', pri: R.length });
    }
  }
  cand.sort((a, b) => a.pri - b.pri || (b.end - b.start) - (a.end - a.start) || a.start - b.start);
  const used = new Uint8Array(text.length);
  const acc = [];
  for (const c of cand) {
    let hit = false;
    for (let i = c.start; i < c.end; i++) if (used[i]) { hit = true; break; }
    if (hit) continue;
    used.fill(1, c.start, c.end);
    acc.push(c);
  }
  return acc.sort((a, b) => a.start - b.start);
}

function keepLast(s, n) {
  let k = 0, out = '';
  for (let i = s.length - 1; i >= 0; i--) {
    const ch = s[i];
    if (/\d/.test(ch)) { out = (k < n ? ch : '*') + out; k++; } else out = ch + out;
  }
  return out;
}
const MASK = {
  rrn: s => s.replace(/\d{6}$/, '******'),
  card: s => keepLast(s, 4),
  biz: s => s.replace(/\d{5}$/, '*****'),
  email: s => { const i = s.indexOf('@'); return s.slice(0, 1) + '***' + s.slice(i); },
  phone: s => s.replace(/\d{3,4}(?=\D*\d{4}\D*$)/, m => '*'.repeat(m.length)),
  acct: s => keepLast(s, 3),
  passport: s => s[0] + '*'.repeat(s.length - 1),
  plate: s => s.slice(0, -4) + '****',
  ip: s => s.replace(/\.\d+\.\d+$/, '.*.*'),
  addr: s => { const m = s.match(/^[가-힣]+/); return (m ? m[0] : '') + ' ***'; },
  birth: s => s.replace(/\d/g, '*'),
  pw: () => '********',
  uid: s => s.length <= 3 ? s[0] + '**' : s.slice(0, 2) + '*'.repeat(s.length - 2),
  name: s => s.length <= 1 ? '*' : s.length === 2 ? s[0] + '*' : s[0] + '*'.repeat(s.length - 2) + s[s.length - 1],
  custom: s => s.length > 1 ? s[0] + '*'.repeat(s.length - 1) : '*'
};
const norm = (cat, s) =>
  ['rrn', 'card', 'biz', 'phone', 'acct', 'birth'].includes(cat) ? digitsOf(s) : cat === 'email' ? s.toLowerCase() : s.trim();

function replacement(cat, s, mode, st) {
  if (mode === 'partial') return MASK[cat](s);
  const tag = CATS[cat].tag;
  if (mode === 'tag') return '[' + tag + ']';
  const key = cat + '|' + norm(cat, s);
  if (!(key in st.map)) { st.n[cat] = (st.n[cat] || 0) + 1; st.map[key] = st.n[cat]; }
  return '[' + tag + st.map[key] + ']';
}

function transform(text, enabled, customWords, mode) {
  const spans = detect(text, enabled, customWords);
  const parts = [], rows = [], counts = {}, st = { map: {}, n: {} };
  let pos = 0, plain = '';
  for (const sp of spans) {
    if (sp.start > pos) { const t = text.slice(pos, sp.start); parts.push({ t }); plain += t; }
    const orig = text.slice(sp.start, sp.end);
    const rep = replacement(sp.cat, orig, mode, st);
    parts.push({ t: rep, cat: sp.cat });
    plain += rep;
    rows.push({ cat: sp.cat, orig, rep });
    counts[sp.cat] = (counts[sp.cat] || 0) + 1;
    pos = sp.end;
  }
  if (pos < text.length) { const t = text.slice(pos); parts.push({ t }); plain += t; }
  return { parts, plain, rows, counts };
}
// ==core-end==

const SAMPLE = [
  '[상담 기록 #2041] 2026-12-17 14:20',
  '고객명: 김민준  /  아이디: minjun_kim92',
  '연락처: 010-2345-6789, 이메일: minjun.kim@example.com',
  '본인확인: 주민등록번호 900214-1234567, 생년월일 1990-02-14',
  '환불 계좌: 신한은행 110-345-678901 (예금주 김민준)',
  '결제 카드: 4512-3456-7890-1234',
  '배송지: 서울특별시 마포구 월드컵로 240, 3동 502호',
  '처리: 담당자 박서연 대리가 확인했고, 김민준님께 문자로 재안내 예정입니다.',
  '참고: 차량 12가3456 / 접속 IP 203.0.113.45 / 비밀번호: Temp!2468'
].join('\n');

const $ = id => document.getElementById(id);
const inp = $('inp'), out = $('out'), chipsEl = $('chips'), statusEl = $('status'), hintEl = $('hint');
const enabled = new Set(ORDER);
let lastPlain = '';
let timer = null;

const modeNow = () => document.querySelector('input[name="mode"]:checked').value;
const customWords = () => $('custom').value.split(/[\n,]+/).map(s => s.trim()).filter(Boolean);

const MODE_EX = {
  partial: ['김민준', '김*준', '010-2345-6789', '010-****-6789'],
  tag: ['김민준', '[이름]', '010-2345-6789', '[전화번호]'],
  serial: ['김민준', '[이름1]', '같은 사람은 같은 번호', '[이름1] 이 반복되어도 동일']
};
function updateModeEx() {
  const e = MODE_EX[modeNow()];
  const p = $('modeEx');
  p.textContent = '';
  const m = modeNow();
  if (m === 'serial') {
    p.append('같은 값은 같은 번호를 받습니다. 예) 김민준 → ');
    const b = document.createElement('b'); b.textContent = '[이름1]'; p.append(b);
    p.append(', 다음 사람은 [이름2]. 분석용 데이터에서 동일인 관계를 유지할 때 씁니다.');
    return;
  }
  p.append('예) ' + e[0] + ' → ');
  const b1 = document.createElement('b'); b1.textContent = e[1]; p.append(b1);
  p.append(',  ' + e[2] + ' → ');
  const b2 = document.createElement('b'); b2.textContent = e[3]; p.append(b2);
}

function buildChips() {
  chipsEl.textContent = '';
  for (const k of ORDER) {
    const b = document.createElement('button');
    b.type = 'button'; b.className = 'chip'; b.dataset.k = k;
    b.setAttribute('aria-pressed', 'true');
    const l = document.createElement('span'); l.textContent = CATS[k].label;
    const n = document.createElement('span'); n.className = 'n zero'; n.textContent = '0';
    b.append(l, n);
    b.addEventListener('click', () => {
      if (enabled.has(k)) enabled.delete(k); else enabled.add(k);
      b.setAttribute('aria-pressed', enabled.has(k) ? 'true' : 'false');
      run();
    });
    chipsEl.append(b);
  }
}

function run() {
  const text = inp.value;
  const r = transform(text, enabled, customWords(), modeNow());
  lastPlain = r.plain;

  const frag = document.createDocumentFragment();
  if (!text) {
    const ph = document.createElement('span'); ph.className = 'ph';
    ph.textContent = '왼쪽에 텍스트를 입력하면 여기에 결과가 나타납니다.';
    frag.append(ph);
  } else {
    for (const p of r.parts) {
      if (p.cat) {
        const m = document.createElement('mark');
        m.textContent = p.t; m.title = CATS[p.cat].label;
        frag.append(m);
      } else frag.append(p.t);
    }
  }
  out.replaceChildren(frag);

  for (const b of chipsEl.children) {
    const k = b.dataset.k, n = b.querySelector('.n');
    if (enabled.has(k)) { const c = r.counts[k] || 0; n.textContent = String(c); n.classList.toggle('zero', c === 0); }
    else { n.textContent = '꺼짐'; n.classList.add('zero'); }
  }

  const total = r.rows.length;
  statusEl.textContent = !text ? '' : total ? '총 ' + total + '건을 비식별화했습니다.' : '탐지된 항목이 없습니다. 항목이 켜져 있는지 확인하세요.';

  $('logSummary').textContent = '탐지 내역 ' + total + '건';
  const body = $('logBody'); body.textContent = '';
  r.rows.slice(0, 300).forEach(row => {
    const tr = document.createElement('tr');
    [CATS[row.cat].label, row.orig, row.rep].forEach((v, i) => {
      const td = document.createElement('td'); td.textContent = v; if (i === 1) td.className = 'o'; tr.append(td);
    });
    body.append(tr);
  });
  if (total > 300) {
    const tr = document.createElement('tr'); const td = document.createElement('td');
    td.colSpan = 3; td.textContent = '나머지 ' + (total - 300) + '건은 표시하지 않습니다.'; tr.append(td); body.append(tr);
  }
}
const schedule = () => { clearTimeout(timer); timer = setTimeout(run, 120); };

inp.addEventListener('input', () => { hintEl.textContent = ''; schedule(); });
$('custom').addEventListener('input', schedule);
document.querySelectorAll('input[name="mode"]').forEach(r => r.addEventListener('change', () => { updateModeEx(); run(); }));

$('btnSample').addEventListener('click', () => {
  inp.value = SAMPLE; hintEl.textContent = '모두 가상의 예시 값입니다.'; run();
});
$('btnClear').addEventListener('click', () => { inp.value = ''; hintEl.textContent = ''; run(); inp.focus(); });

const btnCopy = $('btnCopy');
let copyTimer = null;
function flash(msg) {
  btnCopy.textContent = msg;
  clearTimeout(copyTimer);
  copyTimer = setTimeout(() => { btnCopy.textContent = '결과 복사'; }, 1800);
}
btnCopy.addEventListener('click', async () => {
  if (!lastPlain) { flash('복사할 내용 없음'); return; }
  try {
    await navigator.clipboard.writeText(lastPlain);
    flash('복사됨');
  } catch (e) {
    try {
      const ta = document.createElement('textarea');
      ta.value = lastPlain; ta.style.position = 'fixed'; ta.style.opacity = '0';
      document.body.append(ta); ta.select();
      const ok = document.execCommand('copy');
      ta.remove();
      if (ok) { flash('복사됨'); return; }
    } catch (e2) { /* 아래에서 직접 선택 */ }
    const range = document.createRange(); range.selectNodeContents(out);
    const sel = window.getSelection(); sel.removeAllRanges(); sel.addRange(range);
    flash('선택됨 · Ctrl+C로 복사');
  }
});

buildChips();
updateModeEx();
inp.value = SAMPLE;
hintEl.textContent = '가상의 예시 데이터입니다. 지우고 직접 붙여넣어 보세요.';
run();
</script>
</body>
</html>
