---
layout: page
title: RP 최적 매수금액 계산기
permalink: /calculator/
---

<style>
  /* 기본 라이트모드 색상 변수 */
  .rp-calc-container {
    --bg-card: #ffffff;
    --bg-input: #ffffff;
    --bg-result: #f8fafc;
    --bg-detail: #edf2f7;
    --border-color: #e2e8f0;
    --border-input: #cbd5e0;
    --text-title: #1a1a1a;
    --text-main: #2d3748;
    --text-label: #4a5568;
    --text-unit: #718096;
    --accent-primary: #3182ce;
    --accent-hover: #2b6cb0;
    --accent-highlight: #2b6cb0;
    --accent-danger: #e53e3e;
    --shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
    --focus-ring: rgba(49, 130, 206, 0.15);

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
    transition: background-color 0.2s, border-color 0.2s;
  }

  /* 다크모드 자동 감지 및 색상 반전 */
  @media (prefers-color-scheme: dark) {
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
      --accent-highlight: #60a5fa;
      --accent-danger: #f87171;
      --shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
      --focus-ring: rgba(59, 130, 246, 0.25);
      color-scheme: dark;
    }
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
  .rp-input-wrapper input {
    width: 100%;
    padding: 12px 40px 12px 14px;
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
  .rp-unit {
    position: absolute;
    right: 14px;
    font-size: 14px;
    color: var(--text-unit);
    pointer-events: none;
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
    background-color: var(--bg-result);
    border: 1px solid var(--border-color);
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
  .rp-result-row.highlight {
    padding-top: 12px;
    border-top: 1px dashed var(--border-input);
    font-size: 16px;
    font-weight: 700;
    color: var(--text-title);
  }
  .rp-val-primary {
    color: var(--accent-highlight);
    font-size: 18px;
  }
  .rp-val-muted {
    color: var(--accent-danger);
    font-weight: 600;
  }
  .rp-detail-box {
    margin-top: 14px;
    padding: 12px;
    background-color: var(--bg-detail);
    border: 1px solid var(--border-color);
    border-radius: 8px;
    font-size: 13px;
    color: var(--text-main);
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
      <input type="text" id="deposit" value="1,820,000" oninput="formatNumber(this)">
      <span class="rp-unit">원</span>
    </div>
  </div>

  <div class="rp-input-group">
    <label for="rate">연 이율</label>
    <div class="rp-input-wrapper">
      <input type="number" id="rate" step="0.01" value="3.25">
      <span class="rp-unit">%</span>
    </div>
  </div>

  <div class="rp-input-group">
    <label for="days">경과 날짜수</label>
    <div class="rp-input-wrapper">
      <input type="number" id="days" value="1">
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
    <div class="rp-result-row highlight">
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

