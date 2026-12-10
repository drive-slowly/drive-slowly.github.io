---
layout: page
title: RP 최적 매수금액 계산기
permalink: /calculator/
---

<style>
  /* 페이지 전체 배경 어둡게 고정 */
  body {
    background-color: #0f172a !important;
    color: #e2e8f0;
  }

  /* 다크모드 고정 변수 */
  .rp-calc-container {
    --bg-card: #1e293b;
    --bg-input: #0f172a;
    --bg-result: #162032;
    --bg-detail: #0f172a;
    --border-color: #334155;
    --border-input: #475569;
    --text-title: #f8fafc;
    --text-main: #e2e8f0;
    --text-label: #cbd5e1;
    --text-unit: #94a3b8;
    --accent-primary: #3b82f6;
    --accent-hover: #2563eb;
    --accent-highlight: #7dd3fc;
    --accent-danger: #f87171;
    --shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
    --focus-ring: rgba(59, 130, 246, 0.25);
    color-scheme: dark;

    background: var(--bg-card);
    padding: 28px;
    border-radius: 16px;
    box-shadow: var(--shadow);
    border: 1px solid var(--border-color);
    width: 100%;
    max-width: 440px;
    margin: 20px auto;
    box-sizing: border-box;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    color: var(--text-main);
  }

  .rp-calc-container h3 {
    margin-top: 0;
    margin-bottom: 20px;
    font-size: 20px;
    color: var(--text-title);
    text-align: center;
  }
  .rp-input-group {
    margin-bottom: 16px;
  }
  .rp-input-group label {
    display: block;
    font-size: 14px;
    font-weight: 600;
    color: var(--text-label);
    margin-bottom: 6px;
  }
  .rp-input-wrapper {
    position: relative;
    display: flex;
    align-items: center;
  }
  /* X 버튼 공간 확보를 위해 오른쪽 여백(padding-right)을 64px로 늘림 */
  .rp-input-wrapper input {
    width: 100%;
    padding: 12px 64px 12px 14px;
    font-size: 16px;
    border: 1px solid var(--border-input);
    border-radius: 8px;
    box-sizing: border-box;
    text-align: right;
    font-weight: 600;
    color: var(--text-main);
    background: var(--bg-input);
  }
  .rp-input-wrapper input:focus {
    outline: none;
    border-color: var(--accent-primary);
    box-shadow: 0 0 0 3px var(--focus-ring);
  }
  /* number 타입 기본 화살표(스피너) 숨김 처리 (깔끔한 UI 유지) */
  .rp-input-wrapper input::-webkit-outer-spin-button,
  .rp-input-wrapper input::-webkit-inner-spin-button {
    -webkit-appearance: none;
    margin: 0;
  }
  .rp-input-wrapper input[type=number] {
    -moz-appearance: textfield;
  }

  /* X 삭제 버튼 스타일 */
  .rp-clear-btn {
    position: absolute;
    right: 36px; /* 단위('원', '%', '일') 바로 왼쪽에 배치 */
    width: 20px;
    height: 20px;
    border-radius: 50%;
    border: none;
    background-color: #334155;
    color: #cbd5e1;
    font-size: 13px;
    line-height: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    padding: 0;
    transition: background-color 0.15s, color 0.15s;
  }
  .rp-clear-btn:hover {
    background-color: #475569;
    color: #ffffff;
  }

  .rp-unit {
    position: absolute;
    right: 14px;
    font-size: 14px;
    color: var(--text-unit);
    pointer-events: none;
  }

    /* 금액 빠른 추가 버튼 그룹 */
  .rp-quick-btns {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 6px;
    margin-top: 8px;
  }
  .rp-quick-btn {
    padding: 7px 4px;
    font-size: 12px;
    font-weight: 600;
    color: var(--text-label);
    background-color: var(--bg-input);
    border: 1px solid var(--border-color);
    border-radius: 6px;
    cursor: pointer;
    transition: background-color 0.15s, border-color 0.15s, color 0.15s;
  }
  .rp-quick-btn:hover {
    background-color: #26354d;
    border-color: var(--border-input);
    color: #ffffff;
  }
  .rp-quick-btn:active {
    transform: scale(0.97);
  }
  .rp-quick-btn.reset {
    color: var(--accent-danger);
  }
  .rp-quick-btn.reset:hover {
    background-color: rgba(248, 113, 113, 0.12);
    border-color: rgba(248, 113, 113, 0.4);
  }
  .rp-calc-btn {
    width: 100%;
    padding: 14px;
    font-size: 16px;
    font-weight: 700;
    color: #ffffff;
    background-color: var(--accent-primary);
    border: none;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 8px;
    transition: background-color 0.2s;
  }
  .rp-calc-btn:hover {
    background-color: var(--accent-hover);
  }
  .rp-result-box {
    margin-top: 24px;
    padding: 20px;
    background-color: var(--bg-result) !important;
    border: 1px solid var(--border-color) !important;
    border-radius: 12px;
    display: none;
  }
  .rp-result-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    font-size: 14px;
    color: var(--text-label);
  }
  .rp-result-row strong {
    color: var(--text-title);
  }
  .rp-result-row:last-child {
    margin-bottom: 0;
  }
  /* Jekyll .highlight 클래스 충돌 방지 */
  .rp-result-row.rp-highlight {
    padding-top: 12px;
    border-top: 1px dashed var(--border-input);
    font-size: 16px;
    font-weight: 700;
    color: var(--text-title);
    background-color: transparent !important;
  }
  .rp-val-primary {
    color: var(--accent-highlight);
    font-size: 18px;
    font-weight: 600;
  }
  .rp-val-muted {
    color: var(--accent-danger);
    font-weight: 600;
  }
  .rp-detail-box {
    margin-top: 14px;
    padding: 12px;
    background-color: var(--bg-detail) !important;
    border: 1px solid var(--border-color) !important;
    border-radius: 8px;
    font-size: 13px;
    color: var(--text-main) !important;
    line-height: 1.6;
  }
  .rp-detail-box strong {
    color: var(--text-title);
  }
</style>

<div class="rp-calc-container">
  <h3>RP 최적 매수금액 계산기</h3>

  <div class="rp-input-group">
    <label for="deposit">예수금</label>
    <div class="rp-input-wrapper">
      <input type="text" id="deposit" inputmode="numeric" value="2,000,000" oninput="formatNumber(this); toggleClearBtn('deposit')">
      <button type="button" class="rp-clear-btn" id="clear-deposit" onclick="clearInput('deposit')" aria-label="예수금 지우기">×</button>
      <span class="rp-unit">원</span>
    </div>
  </div>
    <!-- 금액 빠른 추가 버튼 -->
    <div class="rp-quick-btns">
      <button type="button" class="rp-quick-btn" onclick="addDeposit(100000)">+10만</button>
      <button type="button" class="rp-quick-btn" onclick="addDeposit(500000)">+50만</button>
      <button type="button" class="rp-quick-btn" onclick="addDeposit(1000000)">+100만</button>
      <button type="button" class="rp-quick-btn" onclick="addDeposit(5000000)">+500만</button>
      <button type="button" class="rp-quick-btn reset" onclick="clearInput('deposit')">초기화</button>
    </div>
  
  <div class="rp-input-group">
    <label for="rate">연 이율</label>
    <div class="rp-input-wrapper">
      <input type="number" id="rate" inputmode="decimal" step="0.01" value="3.25" oninput="toggleClearBtn('rate')">
      <button type="button" class="rp-clear-btn" id="clear-rate" onclick="clearInput('rate')" aria-label="연 이율 지우기">×</button>
      <span class="rp-unit">%</span>
    </div>
  </div>

  <div class="rp-input-group">
    <label for="days">경과 날짜수</label>
    <div class="rp-input-wrapper">
      <input type="number" id="days" inputmode="numeric" value="1" oninput="toggleClearBtn('days')">
      <button type="button" class="rp-clear-btn" id="clear-days" onclick="clearInput('days')" aria-label="경과 날짜수 지우기">×</button>
      <span class="rp-unit">일</span>
    </div>
  </div>

  <button class="rp-calc-btn" onclick="calculateRP()">계산하기</button>

  <div class="rp-result-box" id="resultBox">
    <div class="rp-result-row">
      <span>71원 기준 최소 원금</span>
      <strong id="min71Principal">-</strong>
    </div>
    <div class="rp-result-row">
      <span>71원 수령 가능 횟수</span>
      <strong id="count71">-</strong>
    </div>
    <div class="rp-result-row">
      <span>잔여 예수금 최대 정수 이자</span>
      <strong id="remInterest">-</strong>
    </div>
    <div class="rp-result-row rp-highlight">
      <span>최종 RP 매수금액</span>
      <span class="rp-val-primary" id="finalPurchase">-</span>
    </div>
    <div class="rp-result-row">
      <span>이자 미발생 자투리 금액</span>
      <span class="rp-val-muted" id="leftover">-</span>
    </div>

    <div class="rp-detail-box" id="breakdown"></div>
  </div>
</div>

<script>
  function formatNumber(input) {
    let val = input.value.replace(/[^0-9]/g, '');
    input.value = val ? Number(val).toLocaleString('ko-KR') : '';
  }

  // 입력값 유무에 따라 X 버튼 표시/숨김
  function toggleClearBtn(inputId) {
    const input = document.getElementById(inputId);
    const btn = document.getElementById('clear-' + inputId);
    if (btn) {
      btn.style.display = input.value.length > 0 ? 'flex' : 'none';
    }
  }

  // X 버튼 클릭 시 입력창 비우고 포커스 이동
  function clearInput(inputId) {
    const input = document.getElementById(inputId);
    input.value = '';
    toggleClearBtn(inputId);
    input.focus();
  }

  // 예수금 빠른 단위 추가 함수
  function addDeposit(amount) {
    const input = document.getElementById('deposit');
    const current = Number(input.value.replace(/[^0-9]/g, '')) || 0;
    input.value = (current + amount).toLocaleString('ko-KR');
    toggleClearBtn('deposit');
  }

  function calculateRP() {
    const deposit = Number(document.getElementById('deposit').value.replace(/,/g, ''));
    const ratePercent = Number(document.getElementById('rate').value);
    const days = Number(document.getElementById('days').value);

    if (!deposit || deposit <= 0 || !ratePercent || ratePercent <= 0 || !days || days <= 0) {
      alert('예수금, 이율, 날짜수를 모두 올바르게 입력해 주세요.');
      return;
    }

    const periodRate = (ratePercent / 100) * (days / 365);

    let min71 = Math.ceil(71 / periodRate);
    if (min71 * periodRate <= 71) {
      min71 += 1;
    }

    const count71 = Math.floor(deposit / min71);
    const remainderDeposit = deposit % min71;
    const remMaxInterest = Math.floor(remainderDeposit * periodRate + 1e-12);

    let remPurchase = 0;
    if (remMaxInterest > 0) {
      remPurchase = Math.ceil(remMaxInterest / periodRate - 1e-12);
    }

    const mainPurchase = min71 * count71;
    const finalPurchase = mainPurchase + remPurchase;
    const leftover = deposit - finalPurchase;
    const totalExpectedInterest = (71 * count71) + remMaxInterest;

    document.getElementById('min71Principal').textContent = min71.toLocaleString('ko-KR') + ' 원';
    document.getElementById('count71').textContent = count71.toLocaleString('ko-KR') + ' 회';
    document.getElementById('remInterest').textContent = remMaxInterest.toLocaleString('ko-KR') + ' 원';
    document.getElementById('finalPurchase').textContent = finalPurchase.toLocaleString('ko-KR') + ' 원';
    document.getElementById('leftover').textContent = leftover.toLocaleString('ko-KR') + ' 원';

    let guideHTML = `<strong>[분할 매수 요약]</strong><br>`;
    if (count71 > 0) {
      guideHTML += `• ${min71.toLocaleString('ko-KR')}원 × ${count71}건 = ${mainPurchase.toLocaleString('ko-KR')}원 (이자 ${71 * count71}원)<br>`;
    }
    if (remPurchase > 0) {
      guideHTML += `• 잔여 매수 1건 = ${remPurchase.toLocaleString('ko-KR')}원 (이자 ${remMaxInterest}원)<br>`;
    }
    guideHTML += `• 예상 세전 총 이자: <strong>${totalExpectedInterest.toLocaleString('ko-KR')}원</strong>`;

    document.getElementById('breakdown').innerHTML = guideHTML;
    document.getElementById('resultBox').style.display = 'block';
  }
</script>
