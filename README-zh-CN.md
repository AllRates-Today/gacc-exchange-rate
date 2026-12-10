# 中国海关汇率（计征汇率）API：gacc-exchange-rate

[English](./README.md) | 简体中文

适用于 Node.js 和 TypeScript 的**中国海关计征汇率**客户端：把进出口货物的外币价值折算成人民币、计征关税和进口环节税所用的月度官方汇率，涵盖美元、欧元、日元、港元、英镑等 25 种货币。零依赖，自带类型定义。

## 获取 API 密钥

在 [allratestoday.com/zh/register/](https://allratestoday.com/zh/register/) 注册即可获取免费 API 密钥，无需信用卡。最新汇率适用于所有套餐，历史数据需要付费套餐。

## 安装

```bash
npm install gacc-exchange-rate
```

需要 Node.js 18 或以上版本；也可在 Bun、Deno 和边缘运行时中使用。

## 用法

```js
import { getRate, getLatestRates, getRatesForDate, getHistory } from 'gacc-exchange-rate';

const apiKey = 'art_live_...';

// 最新美元兑人民币汇率
const pair = await getRate('USD', 'CNY', { apiKey });
console.log(pair.rate, pair.rate_date);

// 完整的最新汇率表
const table = await getLatestRates({ apiKey });

// 指定日期的汇率（付费套餐）
const day = await getRatesForDate('2026-06-30', { apiKey, source: 'USD', target: 'CNY' });

// 时间序列（付费套餐）
const series = await getHistory(
  { source: 'USD', target: 'CNY', from: '2026-01-01', to: '2026-11-01' },
  { apiKey }
);
```

不使用 SDK 时可直接调用 REST API：

```bash
curl "https://allratestoday.com/api/v1/central-bank/gacc/latest?source=USD&target=CNY" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## 返回字段

| 字段 | 含义 |
|---|---|
| `rate` | 每 1 单位 `source` 兑 `target` |
| `rate_date` | 汇率表日期 |
| `rate_type` | 汇率类型（此处为 `customs`） |
| `derived` | `true` 表示由汇率表推算（倒数或交叉汇率） |

## 数据说明

根据海关总署令第 272 号第十三条（自 2024 年 12 月 1 日起施行），计征汇率采用上一个月第三个星期三的人民币汇率中间价；该星期三不是交易日的，采用下一个交易日的中间价。AllRatesToday 对官方中间价应用该规则，以适用月份的第一天为日期，数据可追溯至 2006 年。

如汇率大幅波动后海关总署另行公布一次性汇率，此处不会反映；正式申报前请以海关总署公告为准。

需要每日中间价时，请使用 [pboc-exchange-rate](https://github.com/AllRates-Today/pboc-exchange-rate/blob/main/README-zh-CN.md)。

当前汇率表见[中国海关汇率页面](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)。AllRatesToday 与该机构没有隶属关系。

## 相关链接

- [AllRatesToday 中文官网](https://allratestoday.com/zh/)
- [汇率 API](https://allratestoday.com/zh/exchange-rate-api/) · [API 文档](https://allratestoday.com/zh/docs/) · [套餐与价格](https://allratestoday.com/zh/pricing/)
- [央行官方汇率 API](https://allratestoday.com/zh/central-bank-rates-api/) · [中国人民银行人民币汇率中间价](https://allratestoday.com/zh/central-bank-rates-api/pboc/) · [国家外汇管理局折算率](https://allratestoday.com/zh/central-bank-rates-api/safe/)
- [税务与海关汇率 API](https://allratestoday.com/zh/tax-authority-rates-api/) · [中国海关计征汇率](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)
- [中国内地银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/cn/) · [香港银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/hk/)

## 许可证

MIT，见 [LICENSE](./LICENSE)。
