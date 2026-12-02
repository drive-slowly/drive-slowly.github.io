---
layout: page
title: "배당 현황"
permalink: /dividend/
---

지금까지 수령한 세후 실수령액 기준 누적 배당 현황입니다.

{% assign total_usd = 0 %}
{% assign total_krw = 0 %}
{% assign gen_usd = 0 %}
{% assign gen_krw = 0 %}
{% assign isa_krw = 0 %}
{% assign pen_krw = 0 %}

{% for item in site.data.dividends %}
  {% if item.currency == "USD" %}
    {% assign total_usd = total_usd | plus: item.net_received %}
    {% if item.account_type == "일반" or item.account_type == "General Brokerage" %}
      {% assign gen_usd = gen_usd | plus: item.net_received %}
    {% endif %}
  {% else %}
    {% assign total_krw = total_krw | plus: item.net_received %}
    {% if item.account_type == "일반" or item.account_type == "General Brokerage" %}
      {% assign gen_krw = gen_krw | plus: item.net_received %}
    {% elsif item.account_type == "ISA" %}
      {% assign isa_krw = isa_krw | plus: item.net_received %}
    {% elsif item.account_type == "연금저축" %}
      {% assign pen_krw = pen_krw | plus: item.net_received %}
    {% endif %}
  {% endif %}
{% endfor %}

{% assign usd_c = total_usd | times: 100 | round %}
{% assign gen_c = gen_usd | times: 100 | round %}
{% assign td = "color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;" %}

### 1. 총 누적 배당금 (세후)
* **🇺🇸 미화 (USD):** **${{ usd_c | divided_by: 100 }}.{{ usd_c | modulo: 100 | plus: 100 | slice: 1, 2 }}**
* **🇰🇷 원화 (KRW):** **{% if total_krw >= 1000000 %}{{ total_krw | divided_by: 1000000 | floor }},{{ total_krw | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ total_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% elsif total_krw >= 1000 %}{{ total_krw | divided_by: 1000 | floor }},{{ total_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% else %}{{ total_krw }}{% endif %}원**

---

### 2. 계좌별 누적 배당금 (세후)

<table>
  <thead>
    <tr>
      <th style="text-align: left;">계좌구분</th>
      <th style="text-align: right;">미화 (USD)</th>
      <th style="text-align: right;">원화 (KRW)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background: none !important;">
      <td style="text-align: left; {{ td }}">일반</td>
      <td style="text-align: right; {{ td }}">{% if gen_usd > 0 %}${{ gen_c | divided_by: 100 }}.{{ gen_c | modulo: 100 | plus: 100 | slice: 1, 2 }}{% else %}-{% endif %}</td>
      <td style="text-align: right; {{ td }}">{% if gen_krw >= 1000000 %}{{ gen_krw | divided_by: 1000000 | floor }},{{ gen_krw | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ gen_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif gen_krw >= 1000 %}{{ gen_krw | divided_by: 1000 | floor }},{{ gen_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif gen_krw > 0 %}{{ gen_krw }}원{% else %}0원{% endif %}</td>
    </tr>
    <tr style="background: none !important;">
      <td style="text-align: left; {{ td }}">ISA</td>
      <td style="text-align: right; {{ td }}">-</td>
      <td style="text-align: right; {{ td }}">{% if isa_krw >= 1000000 %}{{ isa_krw | divided_by: 1000000 | floor }},{{ isa_krw | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ isa_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif isa_krw >= 1000 %}{{ isa_krw | divided_by: 1000 | floor }},{{ isa_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif isa_krw > 0 %}{{ isa_krw }}원{% else %}0원{% endif %}</td>
    </tr>
    <tr style="background: none !important;">
      <td style="text-align: left; {{ td }}">연금저축</td>
      <td style="text-align: right; {{ td }}">-</td>
      <td style="text-align: right; {{ td }}">{% if pen_krw >= 1000000 %}{{ pen_krw | divided_by: 1000000 | floor }},{{ pen_krw | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ pen_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif pen_krw >= 1000 %}{{ pen_krw | divided_by: 1000 | floor }},{{ pen_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif pen_krw > 0 %}{{ pen_krw }}원{% else %}0원{% endif %}</td>
    </tr>
  </tbody>
</table>

---

### 3. 월별 배당금 집계 (세후)

<table>
  <thead>
    <tr>
      <th style="text-align: left;">지급월</th>
      <th style="text-align: right;">미화 (USD)</th>
      <th style="text-align: right;">원화 (KRW)</th>
    </tr>
  </thead>
  <tbody>
    {% assign months = "" | split: "" %}
    {% for item in site.data.dividends %}
      {% assign ym = item.payment_date | slice: 0, 7 %}
      {% unless months contains ym %}
        {% assign months = months | push: ym %}
      {% endunless %}
    {% endfor %}

    {% for m in months %}
      {% assign m_usd = 0 %}
      {% assign m_krw = 0 %}
      {% for item in site.data.dividends %}
        {% assign ym = item.payment_date | slice: 0, 7 %}
        {% if ym == m %}
          {% if item.currency == "USD" %}
            {% assign m_usd = m_usd | plus: item.net_received %}
          {% else %}
            {% assign m_krw = m_krw | plus: item.net_received %}
          {% endif %}
        {% endif %}
      {% endfor %}
      {% assign m_c = m_usd | times: 100 | round %}

      <tr style="background: none !important;">
        <td style="text-align: left; {{ td }}">{{ m }}</td>
        <td style="text-align: right; {{ td }}">{% if m_usd > 0 %}${{ m_c | divided_by: 100 }}.{{ m_c | modulo: 100 | plus: 100 | slice: 1, 2 }}{% else %}-{% endif %}</td>
        <td style="text-align: right; {{ td }}">{% if m_krw >= 1000000 %}{{ m_krw | divided_by: 1000000 | floor }},{{ m_krw | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ m_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif m_krw >= 1000 %}{{ m_krw | divided_by: 1000 | floor }},{{ m_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif m_krw > 0 %}{{ m_krw }}원{% else %}-{% endif %}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>

---

### 📊 월별 배당금 추이 그래프

<div style="position: relative; height: 320px; width: 100%; margin-bottom: 30px; background: #161b22; padding: 15px; border-radius: 8px; border: 1px solid #30363d; box-sizing: border-box;">
  <canvas id="dividendChart"></canvas>
</div>

<script src="https://jsdelivr.net"></script>
<script>
  document.addEventListener("DOMContentLoaded", function() {
    {% assign raw_months = "" | split: "" %}
    {% for item in site.data.dividends %}
      {% assign ym = item.payment_date | slice: 0, 7 %}
      {% unless raw_months contains ym %}
        {% assign raw_months = raw_months | push: ym %}
      {% endunless %}
    {% endfor %}
    {% assign sorted_months = raw_months | sort %}

    const labels = [{% for m in sorted_months %}"{{ m }}"{% unless forloop.last %}, {% endunless %}{% endfor %}];
    const krwData = [
      {% for m in sorted_months %}
        {% assign m_krw = 0 %}
        {% for item in site.data.dividends %}
          {% assign ym = item.payment_date | slice: 0, 7 %}
          {% if ym == m and item.currency != "USD" %}
            {% assign m_krw = m_krw | plus: item.net_received %}
          {% endif %}
        {% endfor %}
        {{ m_krw }}{% unless forloop.last %}, {% endunless %}
      {% endfor %}
    ];
    const usdData = [
      {% for m in sorted_months %}
        {% assign m_usd = 0 %}
        {% for item in site.data.dividends %}
          {% assign ym = item.payment_date | slice: 0, 7 %}
          {% if ym == m and item.currency == "USD" %}
            {% assign m_usd = m_usd | plus: item.net_received %}
          {% endif %}
        {% endfor %}
        {{ m_usd | round: 2 }}{% unless forloop.last %}, {% endunless %}
      {% endfor %}
    ];

    const ctx = document.getElementById('dividendChart').getContext('2d');
    new Chart(ctx, {
      type: 'bar',
      data: {
        labels: labels,
        datasets: [
          {
            label: '원화 (KRW)',
            data: krwData,
            backgroundColor: 'rgba(88, 166, 255, 0.75)',
            borderColor: '#58a6ff',
            borderWidth: 1,
            borderRadius: 4,
            yAxisID: 'y'
          },
          {
            label: '미화 (USD)',
            data: usdData,
            backgroundColor: 'rgba(63, 185, 80, 0.75)',
            borderColor: '#3fb950',
            borderWidth: 1,
            borderRadius: 4,
            yAxisID: 'y1'
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { labels: { color: '#c9d1d9' } },
          tooltip: {
            callbacks: {
              label: function(context) {
                let label = context.dataset.label || '';
                if (label) label += ': ';
                if (context.dataset.yAxisID === 'y') {
                  label += context.parsed.y.toLocaleString() + '원';
                } else {
                  label += '$' + context.parsed.y.toFixed(2);
                }
                return label;
              }
            }
          }
        },
        scales: {
          x: {
            ticks: { color: '#8b949e' },
            grid: { color: 'rgba(48, 54, 61, 0.4)' }
          },
          y: {
            type: 'linear',
            position: 'left',
            ticks: {
              color: '#58a6ff',
              callback: value => value.toLocaleString() + '원'
            },
            grid: { color: 'rgba(48, 54, 61, 0.4)' }
          },
          y1: {
            type: 'linear',
            position: 'right',
            ticks: {
              color: '#3fb950',
              callback: value => '$' + value
            },
            grid: { drawOnChartArea: false }
          }
        }
      }
    });
  });
</script>
---
### 4. 전체 수령 내역

<table>
  <thead>
    <tr>
      <th style="text-align: left;">지급일</th>
      <th style="text-align: left;">계좌</th>
      <th style="text-align: left;">종목명</th>
      <th style="text-align: left;">증권사</th>
      <th style="text-align: right;">세후 수령액</th>
    </tr>
  </thead>
  <tbody>
    {% for item in site.data.dividends %}
      {% assign r_c = item.net_received | times: 100 | round %}
      <tr style="background: none !important;">
        <td style="text-align: left; {{ td }}">{{ item.payment_date }}</td>
        <td style="text-align: left; {{ td }}">{% if item.account_type == "General Brokerage" %}일반{% else %}{{ item.account_type }}{% endif %}</td>
        <td style="text-align: left; {{ td }}">{{ item.name }}</td>
        <td style="text-align: left; {{ td }}">{{ item.securities }}</td>
        <td style="text-align: right; {{ td }}">
          {% if item.currency == "USD" %}
            <strong>${{ r_c | divided_by: 100 }}.{{ r_c | modulo: 100 | plus: 100 | slice: 1, 2 }}</strong>
          {% else %}
            <strong>{% if item.net_received >= 1000000 %}{{ item.net_received | divided_by: 1000000 | floor }},{{ item.net_received | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ item.net_received | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% elsif item.net_received >= 1000 %}{{ item.net_received | divided_by: 1000 | floor }},{{ item.net_received | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% else %}{{ item.net_received }}{% endif %}원</strong>
          {% endif %}
        </td>
      </tr>
    {% endfor %}
  </tbody>
</table>
