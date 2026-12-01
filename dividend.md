---
layout: page
title: "배당 현황"
permalink: /dividend/
---

지금까지 수령한 세후 실수령액 기준 누적 배당 현황입니다.

{% assign total_usd = 0 %}
{% assign total_krw = 0 %}

{% for item in site.data.dividends %}
  {% if item.currency == "USD" %}
    {% assign total_usd = total_usd | plus: item.net_received %}
  {% else %}
    {% assign total_krw = total_krw | plus: item.net_received %}
  {% endif %}
{% endfor %}

{% assign usd_cents = total_usd | times: 100 | round %}
{% assign usd_int = usd_cents | divided_by: 100 %}
{% assign usd_dec = usd_cents | modulo: 100 | plus: 100 | slice: 1, 2 %}

### 1. 총 누적 배당금 (세후)
* **🇺🇸 미화 (USD):** **${{ usd_int }}.{{ usd_dec }}**
* **🇰🇷 원화 (KRW):** **{% if total_krw >= 1000000 %}{{ total_krw | divided_by: 1000000 | floor }},{{ total_krw | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ total_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% elsif total_krw >= 1000 %}{{ total_krw | divided_by: 1000 | floor }},{{ total_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% else %}{{ total_krw }}{% endif %}원**

---

### 2. 월별 배당금 집계 (세후)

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

      {% assign m_usd_cents = m_usd | times: 100 | round %}
      {% assign m_usd_int = m_usd_cents | divided_by: 100 %}
      {% assign m_usd_dec = m_usd_cents | modulo: 100 | plus: 100 | slice: 1, 2 %}

      <tr style="background: none !important;">
        <td style="text-align: left; color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;">{{ m }}</td>
        <td style="text-align: right; color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;">{% if m_usd > 0 %}${{ m_usd_int }}.{{ m_usd_dec }}{% else %}-{% endif %}</td>
        <td style="text-align: right; color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;">{% if m_krw >= 1000000 %}{{ m_krw | divided_by: 1000000 | floor }},{{ m_krw | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ m_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif m_krw >= 1000 %}{{ m_krw | divided_by: 1000 | floor }},{{ m_krw | modulo: 1000 | plus: 1000 | slice: 1, 3 }}원{% elsif m_krw > 0 %}{{ m_krw }}원{% else %}-{% endif %}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>

---

### 3. 전체 수령 내역

<table>
  <thead>
    <tr>
      <th style="text-align: left;">지급일</th>
      <th style="text-align: left;">종목명</th>
      <th style="text-align: left;">증권사</th>
      <th style="text-align: right;">세후 수령액</th>
    </tr>
  </thead>
  <tbody>
    {% for item in site.data.dividends %}
      {% assign row_cents = item.net_received | times: 100 | round %}
      {% assign row_int = row_cents | divided_by: 100 %}
      {% assign row_dec = row_cents | modulo: 100 | plus: 100 | slice: 1, 2 %}

      <tr style="background: none !important;">
        <td style="text-align: left; color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;">{{ item.payment_date }}</td>
        <td style="text-align: left; color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;">{{ item.name }}</td>
        <td style="text-align: left; color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;">{{ item.securities }}</td>
        <td style="text-align: right; color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;">
          {% if item.currency == "USD" %}
            <strong>${{ row_int }}.{{ row_dec }}</strong>
          {% else %}
            <strong>{% if item.net_received >= 1000000 %}{{ item.net_received | divided_by: 1000000 | floor }},{{ item.net_received | modulo: 1000000 | divided_by: 1000 | floor | plus: 1000 | slice: 1, 3 }},{{ item.net_received | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% elsif item.net_received >= 1000 %}{{ item.net_received | divided_by: 1000 | floor }},{{ item.net_received | modulo: 1000 | plus: 1000 | slice: 1, 3 }}{% else %}{{ item.net_received }}{% endif %}원</strong>
          {% endif %}
        </td>
      </tr>
    {% endfor %}
  </tbody>
</table>