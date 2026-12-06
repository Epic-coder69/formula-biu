# סקירת פתרונות להעברת תנועה במערכת ההיגוי (Steering Transmission)

### המערכת הכללית וגבולות המחקר (System Overview)

![Steering system overview — research scope highlighted](steering-system-overview.svg)

*איור בשביל להבין את הבעיה, אין כאן קנה מידה וכדומה, רק חשוב על מנת שנבין בדיוק את המטרה שלנו*

## 2. הגדרת הבעיה והמדדים

- $\theta_{\mathrm{in}}$ — זווית ההגה.
- $\theta_{\mathrm{out}}$ — זווית ציר הכניסה למסרק.
- $\beta$ — זווית עבודה (Operating Angle) בין צירים.
- $\omega=\dot{\theta}$ — מהירות זוויתית (Angular Velocity).
- $T$ — מומנט (Torque).
- $g$ — יחס העברה זוויתי רגעי, המוגדר כאן כיציאה חלקי כניסה. אין לבלבל אותו עם יחס ההיגוי הכולל של הרכב.

```math
g(\theta_{\mathrm{in}})=\frac{d\theta_{\mathrm{out}}}{d\theta_{\mathrm{in}}}
=\frac{\omega_{\mathrm{out}}}{\omega_{\mathrm{in}}}
```

עבור העברה אידיאלית ביחס 1:1, לאחר בחירת נקודות אפס וכיווני סיבוב מתאימים:

```math
\theta_{\mathrm{out}}=\theta_{\mathrm{in}},\qquad g=1
```

מדדי השוואה:

```math
e_\theta=\theta_{\mathrm{out}}-\theta_{\mathrm{in}},
\qquad
\varepsilon_g=100\max_{\theta\in I}|g(\theta)-1|
```

כאשר $\varepsilon_g$ מציג לנו את הסטייה ביחס ההעברה, והמשוואה בשמאל של $e_\theta$ מייצגת לנו את ההבדל בין זווית הכניסה לזווית היציאה.


### טווח סיבוב ההגה (Lock-to-Lock)

טווח הסיבוב הכולל של ההגה בין העצירה השמאלית לעצירה הימנית נקרא Lock-to-Lock. ההגה אינו מוגבל בהכרח לסיבוב של 360°: ברכב פרטי הוא יכול לבצע מספר סיבובים, ואילו ברכב פורמולה ניתן לתכנן טווח קטן משמעותית.

לדוגמה, אם טווח הסיבוב הכולל הוא 240° והעצירות סימטריות ביחס למרכז, תחום סיבוב ההגה יהיה:

```math
I=[-120^\circ,120^\circ]
```

זהו טווח להמחשה בלבד; טווח הסיבוב המתוכנן לרכב שלנו עדיין לא אומת.

חשוב להבדיל בין יחס ההעברה שאנו חוקרים, מההגה לפיניון, לבין יחס ההיגוי הכולל (Steering Ratio), בין ההגה לגלגלים. אם $\delta$ היא זווית הפניית אחד הגלגלים הקדמיים ביחס למצב הישר, ניתן להגדיר יחס היגוי רגעי:

```math
i_s=\frac{d\theta_{\mathrm{in}}}{d\delta}
```

לדוגמה, ביחס היגוי קבוע של 12:1, סיבוב ההגה ב-360° יגרום להפניית הגלגל ב-30°. הפיניון, המסרק וגאומטריית מוטות הקישור וזרועות ההיגוי מאפשרים את ההבדל בין זוויות אלו. בפועל יחס ההיגוי עשוי להשתנות, וזוויות שני הגלגלים אינן בהכרח שוות.

**המשמעות למחקר:** אנו רוצים יחס של 1:1 בין ההגה לפיניון, ולא בין ההגה לגלגלים. את הסטייה ביחס ההעברה יש לבחון בתחום הסיבוב האמיתי של ההגה. בקרדן יחיד יחס ההעברה חוזר על עצמו כל 180°, ולכן טווח סיבוב של 180° ומעלה כולל את ערכי הקיצון התאורטיים של יחס ההעברה. בטווח קטן יותר יש להביא בחשבון גם את מופע ההתקנה של המפרק (Phasing), כלומר את האוריינטציה שלו כאשר ההגה במרכז.

---

## פתרון 1 — מפרק קרדן יחיד (Single Cardan / Hooke Universal Joint)

![Single Cardan joint](https://upload.wikimedia.org/wikipedia/commons/6/66/Cardan-joint_DIN808_type-E_3D.png)

*מודל תלת־ממדי של מפרק יחיד: שני מזלגות ומצלב במרכז. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_DIN808_type-E_3D.png), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

![אנימציה של מפרק קרדן יחיד מסתובב](https://upload.wikimedia.org/wikipedia/commons/a/aa/Cardan-joint_DIN808_type-E_3D_animated.gif)

*אותו סוג מפרק בתנועה. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_DIN808_type-E_3D_animated.gif), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["הגה"] --> B["ציר כניסה"] --> C["מפרק קרדן יחיד — β"] --> D["פיניון המסרק"]
```

### קינמטיקה ומשוואות

**1. הקשר בין זווית הכניסה לזווית היציאה**

בהנחת צירים קשיחים, זווית עבודה קבועה וראשית זוויות מתאימה, הקשר הגאומטרי במפרק קרדן יחיד הוא:

```math
\tan\theta_{\mathrm{out}}=\cos\beta\tan\theta_{\mathrm{in}}
```

כאשר זווית העבודה בין הצירים היא אפס, מתקבלת העברה של 1:1 (עם בחירת אפס והמשך סיבוב רציף). כאשר קיימת זווית בין הצירים, הקשר בין זוויות הסיבוב אינו לינארי.

**2. חישוב יחס ההעברה הרגעי**

כדי להבין כיצד סיבוב ההגה משפיע על סיבוב הפיניון, נגזור את המשוואה לפי זווית הכניסה, כאשר זווית העבודה קבועה:

```math
\frac{1}{\cos^2\theta_{\mathrm{out}}}
\frac{d\theta_{\mathrm{out}}}{d\theta_{\mathrm{in}}}
=\frac{\cos\beta}{\cos^2\theta_{\mathrm{in}}}
```

נבודד את יחס ההעברה:

```math
g=\frac{d\theta_{\mathrm{out}}}{d\theta_{\mathrm{in}}}
=\cos\beta\frac{\cos^2\theta_{\mathrm{out}}}{\cos^2\theta_{\mathrm{in}}}
```

כדי לבטא את יחס ההעברה באמצעות זווית הכניסה בלבד, נשתמש במשוואת המוצא ובזהות הטריגונומטרית:

```math
\cos^2\theta_{\mathrm{out}}
=\frac{1}{1+\tan^2\theta_{\mathrm{out}}}
=\frac{1}{1+\cos^2\beta\tan^2\theta_{\mathrm{in}}}
```

לאחר הצבה ופישוט נקבל:

```math
g(\theta_{\mathrm{in}})=
\frac{\cos\beta}{\cos^2\theta_{\mathrm{in}}+\cos^2\beta\sin^2\theta_{\mathrm{in}}}
=\frac{\cos\beta}{1-\sin^2\beta\sin^2\theta_{\mathrm{in}}}
```

הביטוי האחרון תקף גם בנקודות שבהן הטנגנס אינו מוגדר, באמצעות המשך רציף, עבור זווית עבודה קטנה מ-90°.

**כאן נמצאת הבעיה:** זווית העבודה קבועה, אך זווית סיבוב ההגה משתנה. לכן יחס ההעברה משתנה ואינו נשאר 1. ציר היציאה מסתובב לסירוגין לאט יותר ומהר יותר מציר הכניסה, והדפוס חוזר פעמיים בכל סיבוב מלא.

**3. חישוב הסטייה ביחס ההעברה**

כדי לכמת את אי-הלינאריות, נחשב את יחס ההעברה המינימלי והמקסימלי לאורך מחזור מלא. הערך של סינוס בריבוע של זווית הכניסה נע בין 0 ל-1. הצבת ערכי הקצה נותנת:

```math
g_{\min}=\cos\beta,\qquad
g_{\max}=\frac{1}{\cos\beta}
```

הסטייה המרבית באחוזים מהיחס הרצוי של 1:1 היא:

```math
\varepsilon_g=100\max(1-g_{\min},g_{\max}-1)
=100\left(\frac{1}{\cos\beta}-1\right)
```

מכאן ניתן לחשב את השפעת זווית העבודה על הלינאריות:

| זווית עבודה | יחס מינימלי | יחס מקסימלי | סטייה מרבית מהיחס 1 |
| --- | ---: | ---: | ---: |
| 0° | 1.0000 | 1.0000 | 0% |
| 5° | 0.9962 | 1.0038 | 0.38% |
| 10° | 0.9848 | 1.0154 | 1.54% |
| 15° | 0.9659 | 1.0353 | 3.53% |
| 20° | 0.9397 | 1.0642 | 6.42% |
| 25° | 0.9063 | 1.1034 | 10.34% |
| 30° | 0.8660 | 1.1547 | 15.47% |
| 35° | 0.8192 | 1.2208 | 22.08% |

לדוגמה, בזווית עבודה של 30° יחס ההעברה משתנה בין 0.8660 ל-1.1547, והסטייה המרבית מהיחס הרצוי היא 15.47%.

**4. ההבדל בין זווית הכניסה לזווית היציאה**

בנוסף לסטייה ביחס ההעברה, ניתן לחשב את ההפרש המרבי בין זוויות הסיבוב עצמן לאורך מחזור מלא:

```math
\max|e_\theta|=\arctan\left(
\frac{1-\cos\beta}{2\sqrt{\cos\beta}}
\right)
```

לדוגמה, בזווית עבודה של 30°, סיבוב ההגה מ-0° ל-10° גורם לסיבוב הפיניון בכ-8.68°. לעומת זאת, סיבוב ההגה מ-90° ל-100° גורם לסיבוב הפיניון בכ-11.51°. אותה תוספת של 10° בהגה נותנת תוצאה שונה בפיניון.

**5. מהי זווית העבודה המרבית המותרת לפי דרישת הלינאריות?**

אם נגדיר סטייה יחסית מרבית מותרת $s$ (למשל 0.01 עבור 1%), נוכל לדרוש:

```math
\frac{1}{\cos\beta}-1\le s
```

נבודד את זווית העבודה:

```math
\beta_{\max}=\arccos\left(\frac{1}{1+s}\right)
```

| סבילות לדוגמה | זווית מרבית לפי קינמטיקה |
| --- | ---: |
| 1% | 8.07° |
| 3% | 13.86° |
| 5% | 17.75° |

הערכים בטבלה הם דוגמאות המבוססות על הסטייה לאורך מחזור מלא. טרם נקבעה דרישת סטייה מרבית על ידי הצוות. מדובר במגבלה קינמטית ולא במגבלת העבודה המכאנית של רכיב מסחרי.

## פתרון 2 — שני מפרקי קרדן נפרדים (Dual Cardan / Two U-Joints)

![Dual Cardan joints](https://upload.wikimedia.org/wikipedia/commons/b/bb/Cardan-joint_intermediate-shaft_3D.png)

*שני מפרקים נפרדים עם ציר ביניים בתצורת Z. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_intermediate-shaft_3D.png), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

![אנימציה של שני מפרקי קרדן וציר ביניים](https://upload.wikimedia.org/wikipedia/commons/1/15/Cardan-joint_intermediate-shaft_3D_animated.gif)

*שני מפרקי קרדן בתנועה. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_intermediate-shaft_3D_animated.gif), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["Steering wheel"] --> B["UJ1 — β1"] --> C["Intermediate shaft"] --> D["UJ2 — β2"] --> E["Rack pinion"]
```

### מבנה ועקרון פעולה

שני מפרקים מחוברים באמצעות ציר ביניים (Intermediate Shaft). המפרק הראשון יוצר שינוי ביחס ההעברה; המפרק השני יכול לבטל שינוי זה כאשר זוויות העבודה ותיאום המופע (Phasing) מתאימים.

סכמה עקרונית: הגה — ציר כניסה — UJ1 — ציר ביניים — UJ2 — ציר יציאה — מסרק.

### קינמטיקה ומשוואות

בתצורה מישורית, עם בחירת ראשית זוויות מתאימה ותיאום מופע מבטל:

```math
\tan\theta_m=\cos\beta_1\tan\theta_{\mathrm{in}},
\qquad
\tan\theta_{\mathrm{out}}=\frac{\tan\theta_m}{\cos\beta_2}
```

כאשר $\theta_m$ היא זווית ציר הביניים. לכן:

```math
\tan\theta_{\mathrm{out}}=k\tan\theta_{\mathrm{in}},
\qquad k=\frac{\cos\beta_1}{\cos\beta_2}
```

```math
g=\frac{k}{\cos^2\theta_{\mathrm{in}}+k^2\sin^2\theta_{\mathrm{in}}}
```

אם $\beta_1=\beta_2$, אז $k=1$ ולכן, לאחר בחירת האפס והמשך רציף:

```math
\theta_{\mathrm{out}}=\theta_{\mathrm{in}},\qquad
g=1,\qquad e_\theta=0
```

כאשר זוויות העבודה אינן שוות, אך המופע עדיין מתאים:

```math
g_{\min}=\min(k,k^{-1}),\qquad
g_{\max}=\max(k,k^{-1})
```

```math
\varepsilon_g=100[\max(k,k^{-1})-1]
```

| זווית ראשונה | זווית שנייה | סטייה מרבית תאורטית |
| ---: | ---: | ---: |
| 20° | 20° | 0% |
| 30° | 30° | 0% |
| 20° | 15° | 2.79% |
| 30° | 25° | 4.65% |
| 30° | 20° | 8.51% |

### השפעת תיאום המופע

אפשר להגדיר פונקציית העברה רציפה של מפרק יחיד:

```math
F_\beta(t)=\mathrm{unwrap}[\mathrm{atan2}(\cos\beta\sin t,\cos t)]
```

ולהציג מודל מישורי שבו $\phi$ היא סטיית המופע מהסידור המבטל (לא הזווית הפיזית בין המזלגות ללא הגדרת ייחוס):

```math
\theta_{\mathrm{out}}=F_{\beta_2}^{-1}(F_{\beta_1}(\theta_{\mathrm{in}})+\phi)-F_{\beta_2}^{-1}(\phi)
```

```math
g=\frac{F'_{\beta_1}(\theta_{\mathrm{in}})}{F'_{\beta_2}(F_{\beta_2}^{-1}(F_{\beta_1}(\theta_{\mathrm{in}})+\phi))}
```

כאשר $\phi=0$ וזוויות העבודה שוות, הביטול מלא. גם כשיחס הכניסה ליציאה קבוע, ציר הביניים עצמו עדיין מסתובב באופן לא אחיד. בתצורה תלת־ממדית יש לחשב גם את מישורי הכיפוף והכיוון היחסי של המזלגות; שוויון זוויות בלבד אינו מספיק.

## פתרון 3 — מפרק קרדן כפול קומפקטי (Double Cardan Joint)

![Double Cardan joint](https://upload.wikimedia.org/wikipedia/commons/8/8e/Cardan-joint_DIN808_type-D_w-arrangement_3D.png)

*מפרק כפול קומפקטי בתצורת W. האיור אינו מוכיח קיום מנגנון מרכוז. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_DIN808_type-D_w-arrangement_3D.png), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

![אנימציה של מפרק קרדן כפול](https://upload.wikimedia.org/wikipedia/commons/a/a3/Cardan-joint_DIN808_type-D_w-arrangement_3D_animated.gif)

*מפרק קרדן כפול בתנועה. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_DIN808_type-D_w-arrangement_3D_animated.gif), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["Input shaft"] --> B["UJ1 — β/2"] --> C["Center yoke"] --> D["UJ2 — β/2"] --> E["Output shaft"]
 F["Centering mechanism, if present"] -.-> C
```

### מבנה ועקרון פעולה

שני מפרקי קרדן סמוכים המחוברים במזלג מרכזי. במפרק כפול הומוקינטי עם מנגנון מרכוז (Centering Mechanism), מנגנון זה מסייע לשמור על חלוקה שווה של זווית הכיפוף. לא כל מוצר הנמכר בשם Double U-Joint כולל מרכוז או מבטיח מהירות קבועה; יש לאמת זאת במפרט.

### קינמטיקה ומשוואות

כאשר זווית הכיפוף הכוללת $\beta$ מתחלקת באופן סימטרי במישור אחד:

```math
\beta_1=\beta_2=\frac{\beta}{2}
```

מכאן, בתיאום מופע מתאים:

```math
k=\frac{\cos(\beta/2)}{\cos(\beta/2)}=1
```

```math
g=1,\qquad \theta_{\mathrm{out}}=\theta_{\mathrm{in}}
```

אם חלוקת הזווית אינה שווה, למשל עקב סטיית מרכוז $\Delta$:

```math
\beta_1=\frac{\beta}{2}+\Delta,\quad
\beta_2=\frac{\beta}{2}-\Delta
```

```math
k=\frac{\cos(\beta/2+\Delta)}{\cos(\beta/2-\Delta)}
```

לסטיית מרכוז קטנה ברדיאנים מתקבל בקירוב:

```math
\varepsilon_g\simeq200|\Delta|\tan(\beta/2)\%
```

לדוגמה, עבור כיפוף כולל של 40°, וזוויות משנה 22° ו־18°, סטיית יחס ההעברה המרבית היא כ־2.57%, גם כאשר המופע נכון.

### מוצרים ומקורות

- [Borgeson 223449 — Aluminum Double Steering Universal Joint](https://www.borgeson.com/product/Aluminum-3-4-36-X-3-4DD-223449.html): חיבור 3/4-36 ל־3/4 DD; היצרן מפרסם זווית כוללת עד 70°. אין בדף שאומת הוכחה שהמוצר מבטיח העברה הומוקינטית או כולל מרכוז מתאים.
- [JTEKT — Constant Velocity Joint for Steering](https://www.machine.jtekt.co.jp/english/product/join/): מציגה פתרונות היגוי בטווחים 0–48° ו־48–62°, תוך שימוש בטכנולוגיות CV וקרדן כפול.
- [SDP/SI — Universal Joint Characteristics](https://sdp-si.com/Catalogs/D757-Couplings-Universal-Joints3.php).

עלות, מסה ומידות מלאות: טרם אומתו למכלול הומוקינטי ספציפי.

**מסקנה:** מועמד טוב כאשר דרושה זווית גדולה ומרחב צירי מוגבל, בתנאי שמוודאים בפועל את חלוקת הזוויות והלינאריות.

---

## פתרון 4 — מפרק מהירות קבועה (Constant Velocity Joint / CV Joint)

![Rzeppa CV joint](https://upload.wikimedia.org/wikipedia/commons/d/d5/Joint_homocin%C3%A9tique_Rzeppa_3D.png)

*המחשה תלת־ממדית של מפרק רזפה המציגה את הכדורים, המסילות והצירים. מקור: [Wikimedia Commons — Anrp](https://commons.wikimedia.org/wiki/File:Joint_homocin%C3%A9tique_Rzeppa_3D.png), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), ללא שינוי.*

![אנימציה של מפרק CV עם מעטפת שקופה](https://upload.wikimedia.org/wikipedia/commons/5/57/CV-Joint-WithTransparency.gif)

*מפרק מהירות קבועה בתנועה, עם מעטפת שקופה להמחשת המבנה הפנימי. מקור: [Wikimedia Commons — MichaelFrey](https://commons.wikimedia.org/wiki/File:CV-Joint-WithTransparency.gif), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), ללא שינוי.*

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["Input shaft"] --> B["Inner race"] --> C["Balls and cage"] --> D["Outer race"] --> E["Output shaft"]
```

### מבנה ועקרון פעולה

מפרק הומוקינטי (Homokinetic Joint) מעביר סיבוב ביחס רגעי 1:1 בין שני צירים הנמצאים בזווית. במפרק כדורי מסוג Rzeppa, לדוגמה, מסילות בטבעת הפנימית והחיצונית וכלוב (Cage) מנחים את הכדורים למישור ההומוקינטי החוצה את הזווית בין המישורים הניצבים לצירי הסיבוב. כך מתקבלת סימטריה קינמטית בין צד הכניסה לצד היציאה.

יש להעדיף במחקר רכיבי CV ייעודיים להיגוי (Constant Velocity Steering Joint / CSJ), ולא להניח שמפרק מציר הנעה מתאים אוטומטית.

### קינמטיקה ומשוואות

נייצג את צירי הכניסה והיציאה בווקטורי יחידה $\mathbf u_1,\mathbf u_2$ המכוונים באותו מובן לאורך שרשרת התנועה:

```math
\cos\beta=\mathbf u_1\cdot\mathbf u_2
```

בגאומטריה הכדורית האידיאלית, המישור ההומוקינטי עובר דרך מרכז המפרק וניצב לחוצה הזווית של כיווני הצירים:

```math
\mathbf n=\frac{\mathbf u_1+\mathbf u_2}{\|\mathbf u_1+\mathbf u_2\|},
\qquad
\mathbf n\cdot(\mathbf r_i-\mathbf r_0)=0
```

כאשר $\mathbf r_i$ הוא מרכז כדור ו־$\mathbf r_0$ מרכז המפרק. הזווית בין נורמל המישור לכל ציר היא $\beta/2$. עבור גאומטריית המסילות האידיאלית מתקבלת העברה סימטרית:

```math
\theta_{\mathrm{out}}=\theta_{\mathrm{in}}+C,\qquad
g=1,\qquad \varepsilon_g=0
```

כאשר $C$ הוא היסט קבוע של ראשית הזווית; ניתן לאפס אותו בהרכבה. התוצאה היא קשר קינמטי אידיאלי, לא הבטחה לאפס חיכוך או שגיאה במוצר אמיתי.

למשל, בזווית התקנה 30°, מפרק CV אידיאלי אינו יוצר את סטיית ה־15.47% של קרדן יחיד.

---

## פתרון 5 — תמסורת גלגלי שיניים קוניים (Bevel Gear Transmission)

![Bevel gear transmission](https://upload.wikimedia.org/wikipedia/commons/1/16/Bevel_gear.jpg)

*צילום של זוג גלגלי שיניים קוניים ביישום תעשייתי, להמחשת שינוי כיוון הציר בלבד. מקור: [Wikimedia Commons — Audrius Meskauskas (Audriusa)](https://commons.wikimedia.org/wiki/File:Bevel_gear.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), ללא שינוי.*

[▶ סרטון תלת־ממדי של זוג גלגלי שיניים קוניים ביחס 1:1 (Miter Gears)](https://www.youtube.com/watch?v=nXC2zgCHpLE) — Akshaya Simha.

[אנימציה נוספת של תמסורת קונית — 507 Mechanical Movements, מס׳ 25](https://507movements.com/mm_025.html).

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["Input shaft"] --> B["Bevel gear — z1"] --> C["Bevel gear — z2"] --> D["Output shaft"]
```

### מבנה ועקרון פעולה

שני גלגלי שיניים קוניים מעבירים תנועה בין צירים מצטלבים בזווית קבועה. תמסורת Miter Gears היא מקרה פרטי עם צירים ב־90° ויחס 1:1. בניגוד למפרק קרדן, התמסורת מבוססת על מספר השיניים וגאומטריית המגע ולא על מצלב.

### קינמטיקה ומשוואות

נסמן $z_1,z_2$ כמספר השיניים, $r_1,r_2$ כרדיוסי הפסיעה באותו מרחק מהקודקוד, $\Sigma$ כזווית בין הצירים, ו־$\delta_1,\delta_2$ כזוויות חרוטי הפסיעה (Pitch Cone Angles).

במודל אידיאלי של גלגלי שיניים מצומדים:

```math
|\omega_1|r_1=|\omega_2|r_2
```

```math
|g|=\frac{|\omega_2|}{|\omega_1|}=\frac{z_1}{z_2}
```

```math
\theta_{\mathrm{out}}=\pm\frac{z_1}{z_2}\theta_{\mathrm{in}}+C
```

הסימן תלוי בהגדרת כיווני הצירים. אם $z_1=z_2$, יחס ההעברה בערכו המוחלט הוא 1:1, ללא שינוי מחזורי קינמטי כמו בקרדן.

```math
\delta_1+\delta_2=\Sigma,\qquad
\frac{\sin\delta_1}{\sin\delta_2}=\frac{z_1}{z_2}
```

במקרה של זוג 1:1:

```math
\delta_1=\delta_2=\frac{\Sigma}{2}
```

בזווית צירים 90° מתקבל $\delta_1=\delta_2=45^\circ$.

### עומסי מיסבים וחופש בין שיניים

הכוח המשיק במגע, בקירוב ברדיוס הפסיעה הממוצע $r_m$, הוא:

```math
F_t=\frac{|T|}{r_m}
```

לגלגל שיניים קוני ישר עם זווית לחץ $\alpha$, רכיבי הכוח הנוספים בגודל מקורב:

```math
F_r=F_t\tan\alpha\cos\delta,\qquad
F_a=F_t\tan\alpha\sin\delta
```

המיסבים צריכים לשאת עומסים רדיאליים וציריים. אם $j_t$ הוא החופש המשיק בין השיניים ברדיוס פסיעה מתאים, החופש הזוויתי המקורב בעת היפוך כיוון הוא:

```math
\Delta\theta_{\mathrm{backlash}}\simeq\frac{j_t}{r_m}
```

אין בכך לומר שהתמסורת לא לינארית בקינמטיקה האידיאלית, אלא שבפועל חופש בין השיניים, שגיאת תמסורת וגמישות יכולים לפגוע בדיוק ההיגוי.

## 3. השוואת הפתרונות

| פתרון | לינאריות אידיאלית | תנאים גאומטריים | תמיכות והתקנה | דוגמת מגבלת זווית מוצר | שיקול מרכזי |
| --- | --- | --- | --- | --- | --- |
| קרדן יחיד | לא מלאה כאשר $\beta\ne0$ | צירים מצטלבים | תמיכת צירים לפי עומסים | Borgeson: עד 35° | פשוט, אך מוגבל על ידי סטייה מותרת |
| שני קרדנים נפרדים | מלאה בתנאים מתאימים | זוויות שוות ומופע מבטל | ציר ביניים ותמיכות לפי תצורה | תלוי בכל מפרק | גמישות באריזה, רגישות לגאומטריה |
| קרדן כפול | מלאה בתנאים מתאימים | חלוקה שווה ומופע מבטל | לבדוק מרכוז ותמיכות | Borgeson Double: עד 70° בסך הכול, ללא הוכחת CV | קומפקטיות מול מורכבות |
| CV להיגוי | מלאה במודל אידיאלי | צירים נפגשים במרכז המפרק | לבדוק קיבוע צירים וחופש | NTN: עד 48° | פתרון ייעודי ללא תיאום מופע |
| גלגלי שיניים קוניים | יחס קבוע; 1:1 עם שיניים שוות | זווית קבועה וצירים מצטלבים | בית תמסורת ומיסבים | זוג Miter לדוגמה: 90° | דיוק, משקל וחופש בין שיניים |

המגבלות המסחריות בטבלה הן דוגמאות לדגמים או סדרות, ולא דירוג זווית גורף לכל משפחה. העלות הכוללת, משקל המערכת וההתאמה לרכב אינם ידועים עד בחירת דגמים ותצורה. אין כרגע בסיס לדירוג מספרי של המחיר, המסה או האמינות.
