# 汽車險投保系統 — Table Schema 中英文對照表

版本：v1.0　　資料庫：Supabase PostgreSQL

**重要說明**：`quote_full_records` 與 `insurance_quotations` 這兩張表是在專案較早期建立的，本文件是依照應用程式程式碼中實際使用到的欄位整理而成，**並非直接從資料庫 `information_schema` 匯出的正式清單**。若欄位型別、是否有NOT NULL限制等細節需要100%精確，建議另外執行以下指令跟資料庫核對：

```sql
select column_name, data_type, is_nullable
from information_schema.columns
where table_name = 'quote_full_records';
```

以下的「費率因子」相關表格（保費計算API平台使用）則是專案後期建立，欄位結構掌握度較高。

---

## 1. `quote_full_records`（完整報價紀錄 Full Quote Records）

理賠系統查詢投保狀態、被保險人資料的**唯一資料來源**。

| 欄位名稱 (Column，依程式碼使用推斷) | 中文說明 | 備註 |
|---|---|---|
| `id` | 主鍵 | |
| `plate_no` | 車號 | 理賠系統查詢的主要索引欄位 |
| `client_name` | 客戶姓名 | 對應理賠系統的 `insured_name` |
| `gender` | 性別 | |
| `phone` | 電話 | |
| `id_number` | 身分證字號 | |
| `client_address` | 客戶地址 | |
| `client_email` | 客戶Email | |
| `vehicle_type_display` | 車種顯示文字 | |
| `brand_series` | 廠牌車系 | |
| `quotation_no` | 報價/保單單號 | |
| `coverage_items` | 投保代號及險種明細 | `jsonb`，例：`[{"code":"31","name":"第三人責任險(200萬/400萬)","amount":保費}]`，部分險種名稱內已包含保額文字 |
| `compulsory_start_date` / `compulsory_end_date` | 強制險保期起訖 | 民國格式（如 `1150825`） |
| `arbitrary_start_date` / `arbitrary_end_date` | 任意險保期起訖 | 民國格式 |
| `payment_status` | 繳費/出單狀態 | 值包含 `未出單` / `已出單`；**理賠系統受理報案的判斷依據** |
| `sign_status` | 簽署狀態 | 值包含 `待簽署` / `已簽署` |
| `otp_verified` / `mid_verified` / `card_verified` | 各項驗證是否完成 | 線上出單流程的中間驗證狀態 |

---

## 2. `insurance_quotations`（報價單 Insurance Quotations）

儲存「報價留存」與「儲存報價單」動作產生的紀錄，供後續查詢/追蹤使用；欄位與 `quote_full_records` 有相當程度重疊（歷史因素形成的兩張表並存），查詢歷史紀錄時程式邏輯會以 `quote_full_records.sign_status` 為優先依據，查不到才退回本表的 `status` 欄位。

| 欄位名稱 (Column，依程式碼使用推斷) | 中文說明 | 備註 |
|---|---|---|
| `id` | 主鍵 | |
| `plate_no` | 車號 | |
| `status` | 狀態 | 作為 `quote_full_records.sign_status` 無值時的備援欄位 |
| （其餘客戶/保單相關欄位） | 與 `quote_full_records` 相近 | 詳細清單建議直接查詢資料庫確認 |

---

## 3. 保費計算API平台 — 費率因子資料表

### `hull_rate_versions`（車體險費率版本）
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期（版本控制） |
| `hull_type` | 險型：`07丙式` 等 |
| `base_rate` | 基本費率 |
| `depreciation_rate` | 年折舊率（目前設定0.85） |

### `hull_claim_factors`
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `claim_level` | 理賠等級 |
| `factor` | 對應係數 |

### `hull_deductible_factors`
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `deductible_label` | 自負額顯示文字（如 `0`、`10%`、`20%`） |
| `factor` | 對應係數 |

### `theft_rate_versions`（竊盜險費率版本）
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `value_min` / `value_max` | 適用殘值級距（萬元） |
| `base_rate` | 基本費率 |
| `risk_factor` | 風險加減係數 |

### `rate_theft_deductible_factors`
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `deductible_label` | 自負額顯示文字 |
| `factor` | 對應係數 |

### `liability_coverage_premiums`（第三人責任險基本保費）
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `injury_coverage` | 體傷保額組合 |
| `property_coverage` | 財損保額 |
| `injury_premium` / `property_premium` | 對應基本保費 |

### `liability_claim_factors`
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `claim_level` | 理賠等級 |
| `factor` | 對應係數 |

### `excess_liability_rates`（超額責任險）
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `excess_coverage` | 超額保額上限（如 `500萬`） |
| `base_premium` | 基本保費 |
| `min_injury_required` / `min_property_required` | 投保超額險前，第三人責任險體傷/財損須達到的最低保額門檻 |

### `rate_passenger_plans`（乘客責任險方案）
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `plan_label` | 方案名稱 |
| `full_premium` | 保整車保費 |
| `driver_premium` | 僅保駕駛保費 |

### `rate_drunk_surcharge`（酒駕加費）
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `surcharge_per_count` | 每次酒駕加費金額 |

### `age_gender_factors`（從人係數，車體/竊盜/責任險共用）
| 欄位 | 說明 |
|---|---|
| `age_min` / `age_max` | 適用年齡區間 |
| `male_factor` / `female_factor` | 對應係數 |

### `brand_series_rates`（廠牌車系費率代號）
| 欄位 | 說明 |
|---|---|
| `label` | 廠牌車系顯示文字 |
| `rate_factor` | 對應費率代號係數 |

### `compulsory_rate_versions`（強制險費率版本）
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `vehicle_category` | 車種：`自用小客車` / `普通重型機車` |
| `base_premium` | 基本保費 |
| `business_fee` | 營業費用 |
| `special_fund_rate` / `stability_fund_rate` | 特別/安定基金比率 |

### `compulsory_age_gender_factors`
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `gender` | 性別 |
| `age_min` / `age_max` | 適用年齡區間 |
| `factor` | 對應係數 |

### `compulsory_violation_factors`
| 欄位 | 說明 |
|---|---|
| `effective_date` | 生效日期 |
| `level` | 肇事等級 |
| `factor` | 對應係數 |

### `api_access_tiers`（存取控制）
| 欄位 | 說明 |
|---|---|
| `coverage_key` | 險別代號 |
| `is_public` | 是否對外公開查詢 |

### `api_keys`（合作夥伴金鑰）
| 欄位 | 說明 |
|---|---|
| `key_hash` | 金鑰的SHA-256雜湊值（不存明碼） |
| `partner_name` | 合作夥伴名稱 |
| `is_active` | 是否啟用 |
| `last_used_at` | 最後使用時間 |

---

## 附錄：與理賠系統的資料關聯

理賠系統的 `claims.quotation_no` 對應本系統的 `quote_full_records.quotation_no`；理賠系統受理報案時，只查詢 `payment_status = 已出單` 的紀錄，並在受理當下擷取一份快照，之後兩邊資料不互相影響。
