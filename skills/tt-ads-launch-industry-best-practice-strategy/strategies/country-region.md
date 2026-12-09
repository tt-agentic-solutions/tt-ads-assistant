# Brand and Web Traffic newbies: registered advertiser country to five regions

Source: TikTok Ads Manager campaign creation playbook, 2026-12-02 edition. The body below is verbatim from that source; do not edit numbers or conditions here. When a newer edition arrives, replace the whole file.

Applies to: Only with brand-and-web-traffic-newbie.md, to pick the regional budget band from the account's registered country (advertiser_info_get). Never for delivery targeting.

Read at: Stage 4, right after the newbie definition has been verified.

Precedence: trunk flow and judgment (SKILL.md, routing.md, build.md, guardrails.md) first; then the numbers and field settings in this file; then strategies/newbie-fallback.md. A number that appears in a persona card or ads-products file and also here: this file wins.

---

Use the registration-country assignments embedded below. Normalize case and match registered country codes exactly, without fuzzy matching. There are 237 codes: 154 mapped to the five regions and 83 unmapped. If registered country is missing, absent from the mapping or unmapped, do not generate a regional budget recommendation; return the field to the parent workflow.

This mapping selects the regional budget band for Brand and Web Traffic newbies. Delivery targeting still follows the advertiser’s actual service/sales markets.

| Region | Count | advertiser_country |
|---|---|---|
| NA | 2 | CA, US |
| EUI | 55 | BY, GE, KG, MD, RU, TJ, TM, UA, UZ, AD, AL, AT, BA, BE, BG, CH, CZ, DE, DK, EE, ES, FI, FO, FR, GB, GG, GI, GR, HR, HU, IE, IL, IM, IS, IT, JE, LI, LT, LU, LV, MC, ME, MK, MT, NL, NO, PL, PT, RO, RS, SE, SI, SK, SM, VA |
| METAP | 30 | AE, AM, AZ, BD, BH, DZ, EG, GH, IQ, JO, KE, KW, KZ, LB, LY, MA, MR, MU, NG, OM, PK, PS, QA, SA, SO, TN, TR, TZ, YE, ZA |
| LATAM | 46 | AG, AI, AR, AW, BB, BM, BO, BR, BS, BZ, CL, CO, CR, DM, DO, EC, GD, GF, GL, GP, GT, GY, HN, HT, JM, KN, KY, LC, MQ, MS, MX, NI, PA, PE, PM, PR, PY, SR, SV, TC, TT, UY, VC, VE, VG, VI |
| APAC | 21 | IN, JP, CN, HK, MO, TW, BN, ID, KH, LA, MM, MY, PH, SG, TH, TL, VN, KR, AU, FJ, NZ |
| Unmapped: no regional budget | 83 | AQ, AS, BL, BQ, CC, CK, CW, CX, EH, FK, FM, GQ, GU, IO, KI, MH, MP, NC, NU, PF, PG, PN, PW, RE, SB, SJ, TK, TV, UM, VU, WF, WS, XK, YT, AX, BV, GS, HM, SD, AF, AO, BF, BI, BJ, BT, BW, CD, CF, CG, CI, CM, CV, CY, DJ, ER, ET, GA, GM, GN, GW, KM, LK, LS, MG, ML, MN, MV, MW, MZ, NA, NE, NP, RW, SC, SL, SN, SS, SZ, TD, TG, UG, ZM, ZW |
