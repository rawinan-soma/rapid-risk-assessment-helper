# เครื่องมือที่มีอยู่แล้วสำหรับ QIRA / rapid risk assessment

ตรวจเมื่อ 2026-12-31 รายงานข้อเท็จจริงและช่องว่าง ไม่ได้เสนอว่าควรสร้างหรือใช้ของเดิม

## สรุป

- **พบ 1 ระบบในไทยที่ต้องตรวจต่อ:** WHO ระบุว่า QIRA ถูกรวมเข้าใน **Smart DCIR** ระบบเฝ้าระวังและรายงานของกระทรวงสาธารณสุข นำร่องด้วยเหตุน้ำท่วม แล้วขยายไปเครือข่าย SAT ([WHO Thailand, 9 มิ.ย. 2026](https://www.who.int/thailand/news/feature-stories/detail/strengthening-risk-assessment-of-health-emergencies-in-thailand)) หน้านี้ไม่บอกวิธีทำงาน และไม่กล่าวถึง PM2.5 หรือสารเคมี
- เครื่องมืออื่นของ WHO, ECDC และ CDC ที่ตรวจเป็นเอกสารหรือวิธีการ ไม่พบหน้าจอถามตอบสาธารณะ
- เครื่องมือทั่วไปน่าจะทำผังแตกแขนงได้ แต่มีช่องว่างเรื่องการเก็บคำตอบหรือการพิมพ์สรุป

## ก. เครื่องมือเฉพาะทาง

| เครื่องมือ | รูปแบบ | ความเข้ากันได้ |
|---|---|---|
| WHO QIRA | [ผัง .docx](https://www.who.int/publications/m/item/quick-and-immediate-risk-assessment-(qira)-algorithm-for-potential-adaptation-for-use-in-member-states-or-other-areas), [แบบบันทึกผล .docx](https://www.who.int/publications/m/item/quick-and-immediate-risk-assessment-(qira)-algorithm--results-recording-form) | ผู้ใช้เดินผังเอง [คู่มือ](https://iris.who.int/server/api/core/bitstreams/7559a5ef-115f-4043-a3ea-3a4b060cc8fc/content)ครอบคลุมภัยเคมี และให้ปรับหรือแปลได้โดยไม่แสวงกำไร |
| WHO MS-RRA | [.docx](https://www.who.int/publications/m/item/member-state-rapid-risk-assessment-tool) | ประเมินเชิงลึก ไม่ใช่ผังสั้น |
| JRA OT | [คู่มือและแม่แบบ](https://www.who.int/initiatives/tripartite-zoonosis-guide/joint-risk-assessment-operational-tool) | เน้นโรคจากสัตว์สู่คน |
| ECDC | [PDF](https://ecdc.europa.eu/sites/default/files/documents/operational-tool-rapid-risk-assessment-methodolgy-ecdc-2019.pdf) | มีผัง แต่ใช้กับโรคติดต่อ |
| CDC CFA | [วิธีการ](https://www.cdc.gov/cfa-qualitative-assessments/php/about/risk-assessment-methods.html) | ผู้เชี่ยวชาญตัดสิน ไม่พบเครื่องมือสาธารณะ |
| กรมควบคุมโรค | [SOP SAT04-RRA](https://ddc.moph.go.th/uploads/ckeditor2/ddce/files/02%20SOP-DDCE-SAT04-RRA.pdf) | เปิดอ่านไม่ได้ รู้เพียงชื่อจากผลค้นหา |

## ข. เครื่องมือทั่วไป

† คืออนุมานจากเอกสาร ยังไม่ได้ทดลองสร้าง

| เกณฑ์ | Google Forms | Microsoft Forms | KoboToolbox | REDCap |
|---|---|---|---|---|
| 3 คำตอบจนได้ระดับ | [แตกแขนงได้](https://support.google.com/docs/answer/141062?hl=en) ทำปลายทางต่อระดับ† | [แตกแขนงไปข้างหน้าได้](https://support.microsoft.com/en-gb/forms/use-branching-logic-in-microsoft-forms) ทำปลายทางต่อระดับ† | [มี skip logic และสูตร](https://support.kobotoolbox.org/form_logic.html) | น่าจะได้ (ผลค้นหาเท่านั้น) |
| ภาษาไทย | ไม่ได้ตรวจ | [รองรับ](https://support.microsoft.com/office/languages-supported-by-microsoft-forms-c17498cb-cbf6-4178-ae83-bd24934398ac) | [รองรับอักษรที่ไม่ใช่ละติน](https://support.kobotoolbox.org/language_xls.html) ไม่ระบุชื่อไทย | ไม่ได้ยืนยัน |
| เกณฑ์ต่อคำถาม | คำอธิบาย† | ข้อความคำถาม [สูงสุด 4,000 ตัวอักษร](https://support.microsoft.com/en-us/forms/form-question-response-and-character-limits-in-microsoft-forms) | [hint](https://support.kobotoolbox.org/language_xls.html) | ไม่ได้ตรวจ |
| ไม่เก็บคำตอบ | [เก็บเมื่อส่ง](https://support.google.com/docs/answer/139706?hl=en) | [เก็บในสหรัฐฯ หรือยุโรป](https://learn.microsoft.com/th-th/microsoft-forms/set-up-microsoft-forms) | เก็บเมื่อส่ง แต่มี[โหมด view only](https://support.kobotoolbox.org/data_through_webforms.html) | ออกแบบมาเพื่อเก็บ† |
| พิมพ์สรุป | [ส่งสำเนา](https://support.google.com/docs/answer/139706?hl=en)เมื่อเก็บอีเมล | [PDF](https://support.microsoft.com/en-us/Forms/print-or-download-a-receipt-of-responses) เฉพาะคนในองค์กรและบันทึกชื่อ | [Print](https://support.kobotoolbox.org/data_through_webforms.html) ออกทุกคำถาม ไม่ตามเส้นทาง | [PDF](https://kb.wisc.edu/121171) |
| ไม่ต้อง login | หน้าช่วยเหลือ[ว่าต้อง sign in](https://support.google.com/docs/answer/2839588?hl=en-en) | [เปิดให้คนนอกได้](https://learn.microsoft.com/th-th/microsoft-forms/set-up-microsoft-forms) | [ตั้งได้](https://support.kobotoolbox.org/data_through_webforms.html) | ไม่ได้ตรวจ |
| ค่าใช้จ่าย | ไม่ได้ตรวจ | [ฟรีกับบัญชีส่วนตัว](https://learn.microsoft.com/th-th/microsoft-forms/set-up-microsoft-forms) | [ฟรีสำหรับหน่วยงานรัฐที่เข้าเกณฑ์](https://www.kobotoolbox.org/pricing) | [ไม่มีค่า license](https://projectredcap.org/about/faq/) แต่ต้องตั้งเซิร์ฟเวอร์เอง |

**Twine** เป็นตัวสร้างเรื่องแบบแตกแขนง ไม่ใช่ฟอร์ม เป็น[โอเพนซอร์ส](https://twinery.org/) มี[เงื่อนไขและตัวแปร](https://twinery.org/reference/en/print.html) และได้[ไฟล์ HTML](https://twinery.org/reference/en/publishing/publishing.html) ที่ไม่ต้องส่งคำตอบไปที่ใด† แต่ต้องทำหน้าสรุปเอง†

ช่องว่างร่วม:

- คำถาม 5.2 ในผัง QIRA อยู่หลายเส้นทางและให้ระดับต่างกัน Google และ Microsoft Forms จึงต้องทำคำถามนี้ซ้ำ†
- สามชุดคำถามต้องทำซ้ำสามชุด เมื่อแก้ผังต้องแก้ทุกชุด†
- ไม่พบฟอร์มใดที่เอกสารยืนยันว่าพิมพ์สรุปตามเส้นทางได้โดยไม่เก็บคำตอบ

## ที่ยังไม่แน่ใจ

1. **Smart DCIR:** ทีมใช้ได้หรือไม่ ถามทีละข้อหรือไม่ เก็บอะไร และเพิ่ม 3 ชุดคำถามได้หรือไม่ มีแหล่งเดียวคือข่าว WHO ไม่พบคู่มือสาธารณะ ต้องถามผู้ดูแลระบบ
2. หน้าเว็บอ่านผ่านตัวสรุป และหลายหน้าเป็นสำเนาเก่า มีเพียงผัง แบบบันทึกผล และคู่มือ QIRA ที่เปิดไฟล์จริง (คู่มืออ่านบางส่วน)
3. Google Forms: การบังคับ sign in อาจขึ้นกับการตั้งค่า และไม่ได้ตรวจว่าเก็บร่างที่ยังไม่ส่งหรือไม่
4. การไม่พบไม่ได้แปลว่าไม่มี ระบบภายในอาจไม่ปรากฏในการค้นหา
