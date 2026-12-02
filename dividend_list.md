---
layout: page
title: "목록"
permalink: /dividend_list/
---

지금까지 수령한 세후 실수령액 기준 누적 배당금 수령 목록입니다.
### 전체 수령 내역

{% assign td = "color: inherit !important; background: none !important; font-weight: normal !important; border-top: 1px solid #30363d !important; border-bottom: 1px solid #30363d !important;" %}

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
        <td style="text-align: left; {{ td }}">{% if item.account_type == "General Brokerage" %}일반 위탁{% else %}{{ item.account_type }}{% endif %}</td>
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