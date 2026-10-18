---
title: "151 Trading Strategies"
type: source-note
status: draft
created: 2026-10-18
updated: 2026-10-18
sources: ["[[20261018_ssrn-3247865_cbcdf39c58989d19_6d5f4323a38b81f5]]"]
images: 0
img_dir: ""
confidence: high
verification: pending
tags: ["quantitative-finance", "trading-strategies", "asset-allocation", "risk-management", "derivatives"]
---

# Summary

## 60-second brief

หนังสือ "151 Trading Strategies" โดย Zura Kakushadze และ Juan Andrés Serur รวบรวมคำอธิบายเชิงคณิตศาสตร์และโครงสร้างกลยุทธ์การลงทุนกว่า 150 รูปแบบ ครอบคลุมเกือบทุกประเภทสินทรัพย์ ทั้งหุ้น ตราสารหนี้ อนุพันธ์ ออปชัน สินค้าโภคภัณฑ์ สกุลเงิน คริปโทเคอร์เรนซี และกลยุทธ์มหภาค ผู้เขียนชี้ให้เห็นว่าธรรมชาติของตลาดการเงินเป็นสิ่งที่มนุษย์สร้างขึ้นและมีความไม่เที่ยง (Transient Nature) กลยุทธ์ที่เคยทำกำไรได้ในอดีตสามารถเสื่อมค่าลงได้เมื่อโครงสร้างตลาดเปลี่ยนแปลง การทำความเข้าใจกลไกทางคณิตศาสตร์และการรวมสัญญาณ (Alpha Combinations) จึงเป็นรากฐานสำคัญของระบบบริหารพอร์ตโฟลิโอเชิงปริมาณ

## Thesis of the source

ตลาดการเงินแตกต่างจากกฎฟิสิกส์ธรรมชาติที่มีความคงที่ ตลาดมีการเปลี่ยนแปลงโครงสร้างอย่างต่อเนื่อง (เช่น การเปลี่ยนผ่านสู่ระบบอิเล็กทรอนิกส์และการเข้ามาของ HFT) ส่งผลให้กลยุทธ์การเทรดแบบเดี่ยวมีอายุการใช้งานที่จำกัด การสร้างผลตอบแทนที่ยั่งยืนจึงต้องอาศัยการกระจายกลยุทธ์ข้ามประเภทสินทรัพย์ การบริหารความเสี่ยงเชิงโครงสร้าง (ผ่าน Hedging และ Portfolio Immunization) และการนำสัญญาณการเทรดขนาดเล็กจำนวนมากมารวมพลังกัน (Signal Aggregation) พร้อมการทดสอบแบบ Out-of-Sample อย่างรัดกุม

## Key numbers to remember

- 151: จำนวนกลยุทธ์การเทรดหลักที่มีการตั้งชื่อและอธิบายโครงสร้าง (ประมาณ 160–170 กลยุทธ์เมื่อนับรวมรูปแบบย่อย) ครอบคลุม 19 หมวดหมู่สินทรัพย์
- 550+: จำนวนสูตรคณิตศาสตร์ที่ระบุไว้อย่างชัดเจนในเล่ม สำหรับคำนวณผลตอบแทน ความเสี่ยง และน้ำหนักการลงทุน
- 2,000+: จำนวนเอกสารอ้างอิงทางวิชาการ (Bibliographic References) จากงานวิจัยด้านการเงินและคณิตศาสตร์การเงิน
- 900+: จำนวนคำศัพท์เฉพาะในอภิธานศัพท์ (Glossary), คำย่อ (Acronyms) และนิยามสัญลักษณ์ทางคณิตศาสตร์
- 100%: สัดส่วนข้อมูลที่ใช้ในการคำนวณ Universe และ Risk Models ในโค้ดทดสอบย้อนหลัง (Appendix A) ที่ต้องมาจากอดีตทั้งหมด เพื่อป้องกัน Look-Ahead Bias
- 361: จำนวนหน้าของเอกสารต้นฉบับงานวิจัยฉบับสมบูรณ์ที่เผยแพร่บน SSRN

## Claim table

| Claim | Category: fact / interpretation / question | Evidence location | Verification |
|---|---|---|---|
| เอกสารนำเสนอคำอธิบายเชิงคณิตศาสตร์และสูตรคำนวณกว่า 550 สูตรสำหรับกลยุทธ์การเทรดกว่า 150 กลยุทธ์ครอบคลุมหลากหลายประเภทสินทรัพย์ | fact | Abstract, lines 38-40 | pending |
| ในเล่มบรรจุโค้ดภาษา R สำหรับการทดสอบย้อนหลังแบบ Out-of-sample พร้อมเอกสารอ้างอิงกว่า 2,000 รายการ และนิยามศัพท์กว่า 900 รายการ | fact | Abstract, lines 45-48 | pending |
| ตลาดการเงินมีความไม่เที่ยง (Transient Nature) ไม่เหมือนกฎฟิสิกส์ การเปลี่ยนแปลงโครงสร้างตลาดสามารถทำให้กลยุทธ์เดิมเสื่อมค่าลงได้เฉียบพลัน | interpretation | Section 1, lines 701-711 | pending |
| การเปลี่ยนผ่านสู่ระบบเทรดอิเล็กทรอนิกส์ของ NYSE ในปลายปี ค.ศ. 2006 และการเข้ามาของ HFT ส่งผลให้กลยุทธ์ StatArb แบบดั้งเดิมจำนวนมากหมดความสามารถในการทำกำไร | fact | Section 1, lines 705-711 | pending |
| สัญญาณเทรดจาก Data Mining / Machine Learning มักมีความบางเบา การรวมสัญญาณนับหมื่นหรือนับแสนตัวเข้าด้วยกันจะช่วยขยายสัญญาณรวมให้คุ้มค่าต้นทุนธุรกรรม | interpretation | Section 1, lines 712-719 | pending |
| กลยุทธ์การเทรดบางประเภท เช่น Hedging หรือ Statistical Arbitrage ไม่ได้ใช้หลักการ Buy low, Sell high กับสินทรัพย์เดี่ยวทุกตัว แต่เป็นการบริหารความเสี่ยงและสถิติรวมของพอร์ต | interpretation | Section 1, lines 664-677 | pending |
| การคำนวณ Trading Universe และ Risk Models ในการทดสอบย้อนหลังต้องใช้ข้อมูลย้อนหลัง 100% เพื่อป้องกันปัญหา Look-Ahead Bias | fact | Section A, lines 7857-7865 | pending |
| กลยุทธ์เชิงปริมาณที่อาศัย Machine Learning จะยังคงรักษาความได้เปรียบได้หรือไม่เมื่อมีผู้เข้าใช้สัญญาณจาก Alternative Data มากขึ้น | question | Section 1, lines 712-724 | pending |

## What changes my mind?

- หากมีหลักฐานเชิงประจักษ์ว่ากลยุทธ์เดี่ยวแบบดั้งเดิม (เช่น Moving Average หรือ Simple Momentum) สามารถสร้าง Risk-Adjusted Alpha เหนือตลาดได้ต่อเนื่องยาวนานโดยไม่ต้องปรับเปลี่ยนโมเดล
- หากต้นทุนธุรกรรมและค่า Slippage ลดลงจนเข้าใกล้ศูนย์ในทุกสินทรัพย์ ซึ่งจะทำให้ความจำเป็นในการรวมสัญญาณขนาดเล็กหมดไป

## Important excerpts

- "Unlike the laws of nature (physics), which are set in stone and do not change in time, financial markets are man-made and change essentially continuously, and at times quite dramatically. One of the consequences of this transiency is that trading strategies that may have worked well for some time, may die, sometimes quite abruptly." (Section 1, lines 701–705)
- "Many of these trading signals are so faint that they cannot be traded on their own, so one combines thousands, in fact, tens or even hundreds of thousands if not millions of such signals with nontrivial weights to amplify and enhance the overall signal such that it becomes tradable on its own and profitable after trading costs and slippage..." (Section 1, lines 715–719)

## Links

- Concepts: [[alpha-combos-and-signal-aggregation]]
- Entities: [[zura-kakushadze]], [[quantigic-solutions]]
