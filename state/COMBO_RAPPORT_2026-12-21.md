# COMBO-RAPPORT · regime-combinatietool · 2026-12-21

Zoekruimte: 26 condities (incl. 2de-orde: funding-acc, prijs/funding-divergentie, OBV-overeenstemming, volz-confirmatie),
alle 2- en 3-ingscombinaties per regime (4 regimes) per horizon. Selectie ALLEEN op train (eerste 60%, gepurged);
OOS = laatste 40%, zuiver validatie. BH-FDR q=0.10 over de complete familie per (tf,H,regime).

| familie | kandidaten (train) | OOS-survivors (BH) | beste survivor (OOS) | ensemble-baseline |
|---|---|---|---|---|
| 1d H1 r0 | 20 | 0 | geen | - |
| 1d H1 r1 | 39 | 0 | geen | 56.8% (n=74) |
| 1d H1 r2 | 50 | 0 | geen | 37.8% (n=119) |
| 1d H1 r3 | 15 | 0 | geen | 47.8% (n=23) |
| 1d H3 r0 | 23 | 0 | geen | - |
| 1d H3 r1 | 33 | 0 | geen | 66.1% (n=59) |
| 1d H3 r2 | 38 | 0 | geen | 46.9% (n=113) |
| 1d H3 r3 | 157 | 0 | geen | - |
| 1d H5 r0 | 11 | 0 | geen | - |
| 1d H5 r1 | 16 | 2 | di_trend+r20_mom+r5_rev: 76.2% (n=21, lo=0.585) | 42.5% (n=146) |
| 1d H5 r2 | 46 | 0 | geen | 41.3% (n=208) |
| 1d H5 r3 | 45 | 0 | geen | 35.7% (n=42) |
| 4h H12 r0 | 67 | 9 | wr_ext+above200: 79.7% (n=59, lo=0.698) | 56.2% (n=514) |
| 4h H12 r1 | 121 | 0 | geen | 45.5% (n=1976) |
| 4h H12 r2 | 150 | 0 | geen | 45.4% (n=2796) |
| 4h H12 r3 | 308 | 20 | r20_mom+atrp_high_rev: 65.4% (n=107, lo=0.576) | 47.4% (n=1086) |
| 4h H30 r0 | 51 | 0 | geen | 52.7% (n=514) |
| 4h H30 r1 | 94 | 0 | geen | 43.4% (n=1958) |
| 4h H30 r2 | 77 | 3 | macd_sign+fundz_rev+fundz_acc: 66.1% (n=174, lo=0.600) | 44.3% (n=2796) |
| 4h H30 r3 | 321 | 12 | atrp_low_mom+above200: 69.7% (n=76, lo=0.605) | 44.0% (n=1086) |

## Top-10 per familie (op OOS p-waarde; BH=ja/nee)

### 1d H1 r0
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| fundz_acc+obv_agree | 56.6% (53) | 62.5% (24) | 0.458 | 0.1103 | nee |
| r20_mom+fundz_acc+obv_agree | 56.6% (53) | 62.5% (24) | 0.458 | 0.1103 | nee |
| r5_rev+fundz_acc | 57.7% (104) | 61.5% (26) | 0.455 | 0.1197 | nee |
| ema_trend+fundz_acc+obv_agree | 58.3% (48) | 59.1% (22) | 0.418 | 0.1969 | nee |
| r20_mom+r5_rev | 59.8% (92) | 54.3% (35) | 0.406 | 0.3060 | nee |
| ema_trend+r20_mom+r5_rev | 62.0% (79) | 53.6% (28) | 0.385 | 0.3527 | nee |
| ema_trend+r5_rev | 65.0% (103) | 53.3% (30) | 0.387 | 0.3575 | nee |
| ema_trend+r5_rev+above200 | 63.6% (77) | 50.0% (22) | 0.335 | 0.5000 | nee |
| r5_rev+supertrend | 61.3% (75) | 48.3% (29) | 0.338 | 0.5737 | nee |
| ema_trend+r5_rev+supertrend | 62.0% (71) | 48.0% (25) | 0.326 | 0.5793 | nee |

### 1d H1 r1
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| r5_rev+cmf_sign+supertrend | 66.7% (30) | 59.7% (57) | 0.488 | 0.0726 | nee |
| ema_trend+r20_mom+r5_rev | 59.6% (52) | 56.3% (87) | 0.475 | 0.1191 | nee |
| ema_trend+r5_rev+cmf_sign | 60.6% (33) | 57.1% (63) | 0.468 | 0.1284 | nee |
| ema_trend+r5_rev | 56.2% (64) | 55.5% (101) | 0.473 | 0.1369 | nee |
| r5_rev+cmf_sign+above200 | 64.9% (37) | 56.5% (69) | 0.466 | 0.1393 | nee |
| r20_mom+r5_rev+supertrend | 62.2% (45) | 56.2% (73) | 0.466 | 0.1461 | nee |
| r5_rev+supertrend+above200 | 61.5% (52) | 56.9% (58) | 0.461 | 0.1468 | nee |
| r5_rev+supertrend | 60.4% (53) | 55.7% (79) | 0.465 | 0.1556 | nee |
| r5_rev+atrp_high_rev | 65.5% (55) | 57.9% (38) | 0.446 | 0.1652 | nee |
| ema_trend+r5_rev+supertrend | 60.4% (53) | 55.4% (74) | 0.459 | 0.1762 | nee |

### 1d H1 r2
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| r5_rev+wr_ext+above200 | 63.5% (52) | 63.3% (49) | 0.515 | 0.0316 | nee |
| r5_rev+rsi2_ext | 65.8% (76) | 58.7% (104) | 0.506 | 0.0388 | nee |
| wr_ext+above200 | 62.5% (56) | 60.8% (51) | 0.493 | 0.0617 | nee |
| rsi2_ext+wr_ext | 65.9% (44) | 59.0% (61) | 0.485 | 0.0795 | nee |
| r5_rev+rsi2_ext+wr_ext | 65.9% (44) | 59.0% (61) | 0.485 | 0.0795 | nee |
| r5_rev+atrp_low_mom | 56.4% (94) | 60.5% (43) | 0.479 | 0.0850 | nee |
| r20_mom+r5_rev+atrp_low_mom | 56.4% (94) | 60.5% (43) | 0.479 | 0.0850 | nee |
| r5_rev+wr_ext | 61.8% (157) | 54.3% (162) | 0.479 | 0.1357 | nee |
| macd_sign+r5_rev+cmf_sign | 65.1% (43) | 57.5% (40) | 0.446 | 0.1714 | nee |
| r5_rev+above200 | 56.9% (202) | 53.0% (202) | 0.472 | 0.1992 | nee |

### 1d H1 r3
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| macd_sign+r20_mom+streak3 | 60.0% (30) | 56.5% (23) | 0.397 | 0.2658 | nee |
| r20_mom+streak3 | 60.0% (35) | 55.2% (29) | 0.402 | 0.2887 | nee |
| r20_mom+supertrend+streak3 | 60.0% (35) | 55.2% (29) | 0.402 | 0.2887 | nee |
| macd_sign+supertrend+streak3 | 60.6% (33) | 53.6% (28) | 0.385 | 0.3527 | nee |
| obv_agree+streak3 | 61.3% (31) | 52.0% (25) | 0.362 | 0.4207 | nee |
| r20_mom+obv_agree+streak3 | 61.3% (31) | 52.0% (25) | 0.362 | 0.4207 | nee |
| obv_agree+supertrend+streak3 | 61.3% (31) | 52.0% (25) | 0.362 | 0.4207 | nee |
| macd_sign+streak3 | 60.6% (33) | 51.7% (29) | 0.370 | 0.4263 | nee |
| ema_trend+r5_rev | 58.5% (41) | 50.9% (53) | 0.399 | 0.4454 | nee |
| supertrend+streak3 | 61.5% (39) | 50.0% (36) | 0.368 | 0.5000 | nee |

### 1d H3 r0
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| ema_trend+fundz_acc+supertrend | 61.1% (72) | 57.7% (26) | 0.418 | 0.2164 | nee |
| ema_trend+fundz_acc | 60.2% (88) | 57.1% (28) | 0.418 | 0.2248 | nee |
| fundz_acc+supertrend | 57.9% (76) | 57.1% (28) | 0.418 | 0.2248 | nee |
| ema_trend+r5_rev | 61.2% (103) | 56.7% (30) | 0.418 | 0.2326 | nee |
| ema_trend+r5_rev+supertrend | 56.3% (71) | 56.0% (25) | 0.399 | 0.2743 | nee |
| ema_trend+r20_mom+fundz_acc | 58.7% (75) | 55.6% (27) | 0.400 | 0.2819 | nee |
| r20_mom+r5_rev | 56.5% (92) | 54.3% (35) | 0.406 | 0.3060 | nee |
| ema_trend+fundz_acc+above200 | 56.9% (65) | 54.2% (24) | 0.379 | 0.3415 | nee |
| r20_mom+fundz_acc+supertrend | 59.4% (69) | 53.8% (26) | 0.382 | 0.3474 | nee |
| r5_rev+supertrend | 57.3% (75) | 51.7% (29) | 0.370 | 0.4263 | nee |

### 1d H3 r1
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| r5_rev+cmf_sign+above200 | 56.8% (37) | 57.4% (68) | 0.474 | 0.1126 | nee |
| r20_mom+fundz_acc+cmf_sign | 56.8% (37) | 56.5% (69) | 0.466 | 0.1393 | nee |
| ema_trend+r20_mom+r5_rev | 57.7% (52) | 55.8% (86) | 0.470 | 0.1404 | nee |
| fundz_acc+cmf_sign+above200 | 61.8% (34) | 56.7% (60) | 0.461 | 0.1508 | nee |
| r5_rev+atrp_high_rev | 58.2% (55) | 58.3% (36) | 0.447 | 0.1587 | nee |
| r5_rev+wr_ext | 61.4% (57) | 54.0% (126) | 0.467 | 0.1865 | nee |
| r20_mom+fundz_acc+above200 | 56.8% (44) | 55.6% (63) | 0.452 | 0.1889 | nee |
| ema_trend+fundz_acc+cmf_sign | 58.8% (34) | 55.2% (58) | 0.444 | 0.2154 | nee |
| fundz_acc+cmf_sign+supertrend | 59.4% (32) | 54.7% (64) | 0.445 | 0.2266 | nee |
| di_trend+r20_mom+r5_rev | 63.6% (33) | 57.1% (21) | 0.396 | 0.2563 | nee |

### 1d H3 r2
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| macd_sign+fundz_acc+cmf_sign | 58.3% (48) | 63.0% (73) | 0.534 | 0.0131 | nee |
| macd_sign+r5_rev+cmf_sign | 60.5% (43) | 67.5% (40) | 0.545 | 0.0134 | nee |
| fundz_acc+cmf_sign | 56.0% (75) | 57.7% (97) | 0.494 | 0.0639 | nee |
| r5_rev+cmf_sign+above200 | 56.9% (58) | 57.6% (66) | 0.475 | 0.1092 | nee |
| fundz_acc+cmf_sign+supertrend | 58.3% (60) | 56.2% (80) | 0.471 | 0.1318 | nee |
| r5_rev+cmf_sign+supertrend | 57.4% (54) | 57.5% (47) | 0.455 | 0.1536 | nee |
| r20_mom+fundz_acc | 57.8% (128) | 53.9% (165) | 0.475 | 0.1558 | nee |
| fundz_acc+atrp_low_mom+above200 | 56.4% (39) | 59.3% (27) | 0.436 | 0.1680 | nee |
| r20_mom+fundz_acc+cmf_sign | 59.3% (59) | 54.6% (86) | 0.458 | 0.1942 | nee |
| fundz_acc+wr_ext | 62.5% (56) | 55.2% (58) | 0.444 | 0.2154 | nee |

### 1d H3 r3
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| macd_sign+di_trend+above200 | 62.2% (45) | 62.7% (59) | 0.520 | 0.0254 | nee |
| di_trend+cci_ext+above200 | 61.3% (31) | 63.4% (41) | 0.506 | 0.0429 | nee |
| macd_sign+di_trend | 63.5% (63) | 60.3% (68) | 0.503 | 0.0448 | nee |
| macd_sign+di_trend+supertrend | 63.5% (63) | 60.3% (68) | 0.503 | 0.0448 | nee |
| ema_stack+macd_sign+di_trend | 70.0% (40) | 60.7% (61) | 0.501 | 0.0480 | nee |
| macd_sign+obv_agree+above200 | 57.1% (49) | 59.5% (74) | 0.499 | 0.0518 | nee |
| ema_trend+macd_sign+above200 | 60.0% (55) | 59.0% (78) | 0.497 | 0.0565 | nee |
| macd_sign+supertrend | 58.5% (106) | 56.7% (134) | 0.496 | 0.0600 | nee |
| macd_sign+di_trend+r20_mom | 62.3% (61) | 59.1% (66) | 0.490 | 0.0698 | nee |
| ema_stack+macd_sign+above200 | 66.7% (45) | 58.3% (72) | 0.486 | 0.0786 | nee |

### 1d H5 r0
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| r5_rev+wr_ext | 59.5% (111) | 65.2% (23) | 0.481 | 0.0722 | nee |
| r5_rev+fundz_acc | 57.7% (104) | 61.5% (26) | 0.455 | 0.1197 | nee |
| ema_trend+fundz_acc+supertrend | 58.3% (72) | 61.5% (26) | 0.455 | 0.1197 | nee |
| ema_trend+fundz_acc | 61.4% (88) | 60.7% (28) | 0.452 | 0.1284 | nee |
| ema_trend+r20_mom+fundz_acc | 57.3% (75) | 59.3% (27) | 0.436 | 0.1680 | nee |
| fundz_acc+supertrend | 56.6% (76) | 57.1% (28) | 0.418 | 0.2248 | nee |
| ema_trend+r5_rev | 64.1% (103) | 53.3% (30) | 0.387 | 0.3575 | nee |
| ema_trend+r20_mom+r5_rev | 57.0% (79) | 50.0% (28) | 0.352 | 0.5000 | nee |
| ema_trend+r5_rev+supertrend | 57.8% (71) | 48.0% (25) | 0.326 | 0.5793 | nee |
| ema_trend+r5_rev+above200 | 58.4% (77) | 45.5% (22) | 0.295 | 0.6651 | nee |

### 1d H5 r1
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| di_trend+r20_mom+r5_rev | 57.6% (33) | 76.2% (21) | 0.585 | 0.0082 | ja |
| di_trend+r5_rev+obv_agree | 57.6% (33) | 76.2% (21) | 0.585 | 0.0082 | ja |
| ema_trend+r5_rev+cmf_sign | 57.6% (33) | 62.9% (62) | 0.525 | 0.0211 | nee |
| r5_rev+cmf_sign+above200 | 59.5% (37) | 60.3% (68) | 0.503 | 0.0448 | nee |
| macd_sign+fundz_acc | 56.5% (46) | 57.7% (78) | 0.484 | 0.0871 | nee |
| macd_sign+r5_rev | 57.4% (54) | 55.9% (102) | 0.477 | 0.1174 | nee |
| r5_rev+atrp_high_rev | 58.2% (55) | 58.8% (34) | 0.448 | 0.1517 | nee |
| ema_trend+fundz_acc | 56.6% (53) | 54.8% (84) | 0.458 | 0.1914 | nee |
| r5_rev+rsi2_ext | 69.4% (36) | 52.7% (93) | 0.442 | 0.3021 | nee |
| di_trend+r20_mom+fundz_acc | 56.7% (30) | 51.6% (31) | 0.373 | 0.4287 | nee |

### 1d H5 r2
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| macd_sign+r5_rev+fundz_acc | 62.8% (43) | 71.4% (35) | 0.577 | 0.0056 | nee |
| fundz_acc+supertrend+above200 | 56.6% (76) | 61.8% (89) | 0.531 | 0.0130 | nee |
| rsi2_ext+fundz_acc | 63.3% (30) | 66.7% (33) | 0.524 | 0.0278 | nee |
| r5_rev+rsi2_ext+fundz_acc | 63.3% (30) | 66.7% (33) | 0.524 | 0.0278 | nee |
| macd_sign+r5_rev | 56.2% (137) | 57.7% (123) | 0.503 | 0.0433 | nee |
| ema_trend+fundz_acc+cmf_sign | 56.8% (44) | 60.3% (63) | 0.499 | 0.0507 | nee |
| ema_trend+ema_stack+r5_rev | 58.3% (48) | 62.5% (40) | 0.495 | 0.0569 | nee |
| macd_sign+r5_rev+cmf_sign | 62.8% (43) | 62.5% (40) | 0.495 | 0.0569 | nee |
| ema_stack+r5_rev+obv_agree | 59.0% (39) | 63.6% (33) | 0.493 | 0.0586 | nee |
| ema_stack+r5_rev | 56.9% (51) | 61.9% (42) | 0.492 | 0.0614 | nee |

### 1d H5 r3
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| ema_stack+di_trend+above200 | 60.0% (40) | 61.8% (76) | 0.524 | 0.0195 | nee |
| ema_stack+di_trend+obv_agree | 59.0% (39) | 60.5% (76) | 0.511 | 0.0332 | nee |
| ema_stack+di_trend | 60.5% (43) | 60.3% (78) | 0.509 | 0.0350 | nee |
| ema_stack+cmf_sign | 56.1% (41) | 60.3% (78) | 0.509 | 0.0350 | nee |
| ema_stack+di_trend+r20_mom | 61.0% (41) | 60.3% (78) | 0.509 | 0.0350 | nee |
| ema_stack+di_trend+supertrend | 60.5% (43) | 60.3% (78) | 0.509 | 0.0350 | nee |
| ema_stack+r20_mom+cmf_sign | 56.1% (41) | 60.3% (78) | 0.509 | 0.0350 | nee |
| ema_stack+cmf_sign+supertrend | 56.1% (41) | 60.3% (78) | 0.509 | 0.0350 | nee |
| ema_stack+obv_agree+above200 | 56.9% (51) | 59.1% (93) | 0.506 | 0.0390 | nee |
| ema_stack+obv_agree | 56.4% (55) | 58.8% (97) | 0.504 | 0.0422 | nee |

### 4h H12 r0
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| wr_ext+above200 | 65.0% (203) | 79.7% (59) | 0.698 | 0.0000 | ja |
| r5_rev+wr_ext+above200 | 65.8% (187) | 78.6% (56) | 0.683 | 0.0000 | ja |
| atrp_high_rev+above200 | 57.7% (104) | 73.5% (68) | 0.639 | 0.0001 | ja |
| r5_rev+atrp_high_rev+above200 | 57.7% (104) | 73.5% (68) | 0.639 | 0.0001 | ja |
| rsi2_ext+wr_ext+above200 | 61.8% (68) | 78.3% (23) | 0.616 | 0.0034 | ja |
| fundz_acc+wr_ext+above200 | 62.9% (70) | 77.3% (22) | 0.601 | 0.0053 | ja |
| rsi2_ext+above200 | 59.0% (134) | 70.0% (40) | 0.571 | 0.0057 | ja |
| r5_rev+rsi2_ext+above200 | 58.7% (133) | 70.0% (40) | 0.571 | 0.0057 | ja |
| di_trend+r5_rev+above200 | 58.7% (126) | 71.9% (32) | 0.575 | 0.0067 | ja |
| r5_rev+fundz_rev+fundz_acc | 60.2% (98) | 70.8% (24) | 0.541 | 0.0206 | nee |

### 4h H12 r1
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| atrp_low_mom+cmf_sign+above200 | 56.4% (39) | 57.8% (258) | 0.526 | 0.0064 | nee |
| atrp_low_mom+above200 | 58.3% (72) | 56.1% (346) | 0.516 | 0.0120 | nee |
| r20_mom+atrp_low_mom+above200 | 58.3% (72) | 56.1% (346) | 0.516 | 0.0120 | nee |
| obv_agree+atrp_low_mom+above200 | 58.7% (63) | 56.5% (271) | 0.515 | 0.0167 | nee |
| macd_sign+r5_rev | 58.8% (342) | 54.1% (543) | 0.506 | 0.0267 | nee |
| r5_rev+atrp_low_mom | 59.5% (37) | 56.5% (177) | 0.503 | 0.0419 | nee |
| r20_mom+r5_rev+atrp_low_mom | 59.5% (37) | 56.5% (177) | 0.503 | 0.0419 | nee |
| ema_stack+macd_sign+r5_rev | 63.8% (47) | 58.0% (88) | 0.492 | 0.0678 | nee |
| rsi2_ext+wr_ext+above200 | 63.2% (38) | 58.2% (79) | 0.490 | 0.0718 | nee |
| macd_sign+r5_rev+obv_agree | 61.3% (111) | 54.5% (246) | 0.492 | 0.0804 | nee |

### 4h H12 r2
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| macd_sign+rsi2_ext+obv_agree | 58.1% (31) | 64.4% (45) | 0.522 | 0.0263 | nee |
| macd_sign+di_trend+r5_rev | 59.6% (104) | 55.6% (126) | 0.482 | 0.1062 | nee |
| macd_sign+cmf_sign+streak3 | 57.0% (235) | 53.4% (232) | 0.480 | 0.1468 | nee |
| pf_div+obv_agree | 57.9% (95) | 53.8% (171) | 0.475 | 0.1601 | nee |
| r20_mom+pf_div+obv_agree | 57.9% (95) | 53.8% (171) | 0.475 | 0.1601 | nee |
| fundz_acc+cmf_sign+squeeze_rel | 59.1% (66) | 56.4% (55) | 0.453 | 0.1726 | nee |
| fundz_rev+pf_div | 56.8% (44) | 54.9% (82) | 0.458 | 0.1885 | nee |
| r20_mom+fundz_rev+pf_div | 56.8% (44) | 54.9% (82) | 0.458 | 0.1885 | nee |
| fundz_rev+streak3 | 63.6% (33) | 56.0% (50) | 0.444 | 0.1981 | nee |
| r20_mom+rsi2_ext+fundz_acc | 60.0% (35) | 55.2% (58) | 0.444 | 0.2154 | nee |

### 4h H12 r3
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| r20_mom+atrp_high_rev | 63.9% (72) | 65.4% (107) | 0.576 | 0.0007 | ja |
| r20_mom+r5_rev+atrp_high_rev | 63.9% (72) | 65.4% (107) | 0.576 | 0.0007 | ja |
| r5_rev+atrp_low_mom | 66.7% (57) | 75.7% (37) | 0.626 | 0.0009 | ja |
| r20_mom+r5_rev+atrp_low_mom | 66.7% (57) | 75.7% (37) | 0.626 | 0.0009 | ja |
| obv_agree+atrp_low_mom | 59.0% (95) | 65.6% (93) | 0.572 | 0.0013 | ja |
| r20_mom+obv_agree+atrp_low_mom | 59.0% (95) | 65.6% (93) | 0.572 | 0.0013 | ja |
| ema_trend+atrp_high_rev | 60.0% (70) | 66.7% (81) | 0.576 | 0.0013 | ja |
| ema_trend+r5_rev+atrp_high_rev | 60.0% (70) | 66.7% (81) | 0.576 | 0.0013 | ja |
| obv_agree+atrp_low_mom+cmf_sign | 82.5% (40) | 67.1% (76) | 0.578 | 0.0014 | ja |
| r5_rev+obv_agree+atrp_low_mom | 67.4% (43) | 77.8% (27) | 0.625 | 0.0019 | ja |

### 4h H30 r0
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| r5_rev+fundz_rev | 61.5% (122) | 69.7% (33) | 0.555 | 0.0118 | nee |
| r5_rev+fundz_acc+wr_ext | 62.0% (200) | 63.2% (57) | 0.523 | 0.0235 | nee |
| wr_ext+above200 | 70.9% (203) | 62.7% (59) | 0.520 | 0.0254 | nee |
| r5_rev+wr_ext+above200 | 71.7% (187) | 62.5% (56) | 0.515 | 0.0307 | nee |
| r5_rev+rsi14_ext | 57.4% (211) | 64.3% (42) | 0.516 | 0.0320 | nee |
| r5_rev+wr_ext | 56.7% (713) | 57.0% (172) | 0.507 | 0.0336 | nee |
| fundz_acc+wr_ext+above200 | 74.3% (70) | 68.2% (22) | 0.506 | 0.0440 | nee |
| fundz_acc+wr_ext | 63.9% (216) | 60.3% (63) | 0.499 | 0.0507 | nee |
| r5_rev+fundz_rev+fundz_acc | 60.2% (98) | 66.7% (24) | 0.499 | 0.0512 | nee |
| r5_rev+rsi14_ext+wr_ext | 57.8% (192) | 61.5% (39) | 0.484 | 0.0748 | nee |

### 4h H30 r1
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| wr_ext+above200 | 65.0% (117) | 54.9% (195) | 0.490 | 0.0868 | nee |
| r5_rev+wr_ext+above200 | 65.1% (109) | 54.8% (177) | 0.486 | 0.1007 | nee |
| macd_sign+r5_rev+wr_ext | 56.8% (37) | 57.7% (52) | 0.463 | 0.1336 | nee |
| rsi2_ext+wr_ext+above200 | 68.4% (38) | 55.7% (79) | 0.465 | 0.1556 | nee |
| r5_rev+atrp_low_mom | 56.8% (37) | 53.7% (177) | 0.475 | 0.1642 | nee |
| r20_mom+r5_rev+atrp_low_mom | 56.8% (37) | 53.7% (177) | 0.475 | 0.1642 | nee |
| obv_agree+atrp_high_rev | 69.3% (62) | 54.2% (96) | 0.458 | 0.2071 | nee |
| r20_mom+obv_agree+atrp_high_rev | 69.3% (62) | 54.2% (96) | 0.458 | 0.2071 | nee |
| r5_rev+obv_agree+atrp_high_rev | 69.3% (62) | 54.2% (96) | 0.458 | 0.2071 | nee |
| r5_rev+fundz_acc+obv_agree | 68.3% (60) | 53.0% (132) | 0.459 | 0.2431 | nee |

### 4h H30 r2
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| macd_sign+fundz_rev+fundz_acc | 61.2% (129) | 66.1% (174) | 0.600 | 0.0000 | ja |
| macd_sign+fundz_rev | 56.5% (186) | 63.1% (252) | 0.580 | 0.0000 | ja |
| fundz_rev+fundz_acc | 57.1% (240) | 59.8% (338) | 0.553 | 0.0002 | ja |
| ema_trend+atrp_low_mom+squeeze_rel | 56.2% (48) | 74.1% (27) | 0.585 | 0.0062 | nee |
| di_trend+atrp_low_mom+cmf_sign | 58.6% (140) | 59.1% (154) | 0.525 | 0.0120 | nee |
| macd_sign+r5_rev+fundz_rev | 64.7% (51) | 62.5% (80) | 0.533 | 0.0127 | nee |
| fundz_rev+streak3 | 57.6% (33) | 64.0% (50) | 0.524 | 0.0239 | nee |
| fundz_rev+fundz_acc+cci_ext | 60.0% (35) | 65.7% (35) | 0.518 | 0.0315 | nee |
| di_trend+atrp_low_mom+streak3 | 57.6% (59) | 63.3% (49) | 0.515 | 0.0316 | nee |
| rsi2_ext+fundz_rev | 62.5% (40) | 61.1% (54) | 0.499 | 0.0512 | nee |

### 4h H30 r3
| combo | acc train (n) | acc OOS (n) | Wilson-lo OOS | p OOS | BH |
|---|---|---|---|---|---|
| atrp_low_mom+above200 | 56.6% (76) | 69.7% (76) | 0.605 | 0.0003 | ja |
| r20_mom+atrp_low_mom+above200 | 56.6% (76) | 69.7% (76) | 0.605 | 0.0003 | ja |
| wr_ext+above200 | 59.7% (62) | 65.7% (102) | 0.576 | 0.0008 | ja |
| supertrend+above200 | 60.9% (603) | 55.3% (780) | 0.523 | 0.0017 | ja |
| r5_rev+wr_ext+above200 | 62.7% (59) | 64.6% (99) | 0.565 | 0.0018 | ja |
| obv_agree+above200 | 62.9% (529) | 55.7% (663) | 0.525 | 0.0018 | ja |
| r20_mom+obv_agree+above200 | 62.9% (529) | 55.7% (663) | 0.525 | 0.0018 | ja |
| ema_stack+above200 | 58.5% (489) | 56.1% (556) | 0.526 | 0.0020 | ja |
| ema_stack+supertrend+above200 | 58.5% (489) | 56.1% (556) | 0.526 | 0.0020 | ja |
| ema_stack+obv_agree+above200 | 60.6% (426) | 56.6% (470) | 0.528 | 0.0021 | ja |

## Eerlijke cantates

- Selectie gebeurde uitsluitend op train; OOS-cijfers zijn validatie, geen selectie.
- BH-FDR corrigeert voor het volledige zoekruimte-permutatie-abel (2- en 3-ings, alle regimeparen).
- Een survivor = kandidaat om als signaal-kaart te overwegen, nog GEEN bewezen winst (wachttijd-ledger vereist).
- Ensembles uit REGIME_ENSEMBLES.json zijn zelf op dezelfde OOS-selecteerd (adoptie-filter) → hun acc is upward-biased; zie kolom.
