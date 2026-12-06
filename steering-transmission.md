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

![זווית בין הצירים בקרדן יחיד](diagrams/single-cardan-angles.svg)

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

| $\beta$ | $g_{\min}$ | $g_{\max}$ | $\varepsilon_g$ |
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
 A["הגה"] --> B["מפרק קרדן ראשון — β₁"] --> C["ציר ביניים"] --> D["מפרק קרדן שני — β₂"] --> E["פיניון המסרק"]
```

### קינמטיקה ומשוואות

![זוויות שני מפרקי הקרדן וציר הביניים](diagrams/dual-cardan-angles.svg)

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

| $\beta_1$ | $\beta_2$ | $\varepsilon_g$ |
| ---: | ---: | ---: |
| 20° | 20° | 0% |
| 30° | 30° | 0% |
| 20° | 15° | 2.79% |
| 30° | 25° | 4.65% |
| 30° | 20° | 8.51% |

**מסקנה לתכנון:** אם נוכל למקם את ציר ההגה וציר הכניסה לפיניון במקביל, ציר הביניים יחבר ביניהם בתצורת Z, וזוויות העבודה יהיו שוות ($\beta_1=\beta_2$). בתיאום מופע מתאים נקבל העברה לינארית ביחס 1:1. כדאי לבדוק אם גאומטריית השלדה ומיקום המסרק מאפשרים תצורה זו. גם אם לא ניתן להשיג שוויון מדויק, רצוי לצמצם את ההפרש בין הזוויות כדי להקטין את הסטייה.

## פתרון 3 — מפרק קרדן כפול קומפקטי (Double Cardan Joint)

![Double Cardan joint](https://upload.wikimedia.org/wikipedia/commons/8/8e/Cardan-joint_DIN808_type-D_w-arrangement_3D.png)

*מפרק כפול קומפקטי בתצורת W. האיור אינו מוכיח קיום מנגנון מרכוז. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_DIN808_type-D_w-arrangement_3D.png), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

![אנימציה של מפרק קרדן כפול](https://upload.wikimedia.org/wikipedia/commons/a/a3/Cardan-joint_DIN808_type-D_w-arrangement_3D_animated.gif)

*מפרק קרדן כפול בתנועה. מקור: [Wikimedia Commons — Silberwolf](https://commons.wikimedia.org/wiki/File:Cardan-joint_DIN808_type-D_w-arrangement_3D_animated.gif), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/), ללא שינוי.*

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["ציר כניסה"] --> B["מפרק קרדן ראשון — β/2"] --> C["מזלג מרכזי"] --> D["מפרק קרדן שני — β/2"] --> E["ציר יציאה"]
 F["מנגנון מרכוז, אם קיים"] -.-> C
```

### קינמטיקה ומשוואות

![חלוקת זווית הכיפוף בקרדן כפול](diagrams/double-cardan-angles.svg)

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

כאשר זוויות העבודה שוות ומתואמות מבחינת המופע, אי־הלינאריות של שני המפרקים מתבטלת ומתקבל $g=1$.

נסמן ב־$\Delta$ את הסטייה הזוויתית מחלוקה שווה של זווית הכיפוף הכוללת. כלומר, זווית העבודה של מפרק אחד גדלה ב־$\Delta$ ושל המפרק השני קטנה באותה מידה, כך שסכום הזוויות נשאר קבוע. כאשר $\Delta=0$, החלוקה סימטרית.

```math
\Delta=\frac{\beta_1-\beta_2}{2}
```

![המחשת שינוי זווית הסטייה דלתא בקרדן כפול](diagrams/double-cardan-delta.gif)

*המחשה סכמטית: זווית הכיפוף הכוללת קבועה (40°), בעוד ש־Δ משתנה בין 0° ל־10°. מוצגת הסטייה המרבית לפי המודל הקינמטי בתיאום מופע מתאים, ולא תנועה של מנגנון אמיתי.*

אם חלוקת הזווית אינה שווה, למשל עקב סטיית מרכוז:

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

עבור זווית כיפוף כוללת קבועה של $\beta=40^\circ$, ובהנחת תיאום מופע מתאים:

| $\Delta$ | $\beta_1$ | $\beta_2$ | $\varepsilon_g$ |
| ---: | ---: | ---: | ---: |
| 0° | 20° | 20° | 0% |
| 1° | 21° | 19° | 1.28% |
| 2° | 22° | 18° | 2.57% |
| 3° | 23° | 17° | 3.89% |
| 5° | 25° | 15° | 6.58% |
| 10° | 30° | 10° | 13.72% |

**הערה לתכנון:** כאשר זוויות העבודה שוות ($\beta_1=\beta_2$), אין סטייה מחלוקה סימטרית ($\Delta=0$) וקיים תיאום מופע מתאים בין שני המפרקים, מתקבל יחס העברה קבוע ולינארי:

```math
g=1,\qquad \varepsilon_g=0
```

---

## פתרון 4 — מפרק מהירות קבועה (Constant Velocity Joint / CV Joint)

![Rzeppa CV joint](https://upload.wikimedia.org/wikipedia/commons/d/d5/Joint_homocin%C3%A9tique_Rzeppa_3D.png)

*המחשה תלת־ממדית של מפרק רזפה המציגה את הכדורים, המסילות והצירים. מקור: [Wikimedia Commons — Anrp](https://commons.wikimedia.org/wiki/File:Joint_homocin%C3%A9tique_Rzeppa_3D.png), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), ללא שינוי.*

![אנימציה של מפרק CV עם מעטפת שקופה](https://upload.wikimedia.org/wikipedia/commons/5/57/CV-Joint-WithTransparency.gif)

*מפרק מהירות קבועה בתנועה, עם מעטפת שקופה להמחשת המבנה הפנימי. מקור: [Wikimedia Commons — MichaelFrey](https://commons.wikimedia.org/wiki/File:CV-Joint-WithTransparency.gif), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), ללא שינוי.*

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["ציר כניסה"] --> B["טבעת פנימית"] --> C["כדורים וכלוב"] --> D["טבעת חיצונית"] --> E["ציר יציאה"]
```

### קינמטיקה ומשוואות

![זווית העבודה ומישור הכדורים במפרק CV](diagrams/cv-joint-angles.svg)

**1. הגאומטריה של מישור הכדורים**

נבחר את מרכז המפרק כראשית הצירים ואת מישור הכדורים (Homokinetic Plane) כמישור $xy$. הנורמל למישור הוא בכיוון $z$ וחוצה את זווית העבודה $\beta$ בין כיווני הצירים. לכן וקטורי היחידה של ציר הכניסה וציר היציאה הם:

```math
\mathbf u_1=\begin{pmatrix}\sin(\beta/2)\\0\\\cos(\beta/2)\end{pmatrix},\qquad
\mathbf u_2=\begin{pmatrix}-\sin(\beta/2)\\0\\\cos(\beta/2)\end{pmatrix}
```

נבחר כדור אחד. מכיוון שמרכזו נמצא במישור הכדורים, וקטור המיקום שלו הוא:

```math
\mathbf r=\begin{pmatrix}x\\y\\0\end{pmatrix}
```

**2. מציאת זווית הסיבוב ביחס לכל ציר**

כדי לחשב את זווית הסיבוב סביב כל ציר, נשתמש ברכיבי ההטלה של מיקום הכדור על המישור הניצב לאותו ציר. נבחר שני וקטורי יחידה ניצבים לצירי הכניסה והיציאה בהתאמה:

```math
\mathbf e_1=\begin{pmatrix}\cos(\beta/2)\\0\\-\sin(\beta/2)\end{pmatrix},\qquad
\mathbf e_2=\begin{pmatrix}\cos(\beta/2)\\0\\\sin(\beta/2)\end{pmatrix}
```

כיוון $y$ ניצב לשני הצירים ומשותף לשתי מערכות הייחוס. נחשב את רכיבי ההטלה באמצעות מכפלה סקלרית:

```math
\mathbf r\cdot\mathbf e_1=x\cos(\beta/2),\qquad
\mathbf r\cdot\mathbf e_2=x\cos(\beta/2)
```

```math
\mathbf r\cdot\hat{\mathbf y}=y
```

קיבלנו רכיבי הטלה זהים ביחס לשני הצירים. במפרק Rzeppa אידיאלי, המסילות המתאימות של שתי הטבעות קובעות את זוויות הסיבוב לפי הזווית ההיקפית של מרכז הכדור סביב כל ציר, עד כדי היסט קבוע בבחירת האפס. לאחר בחירת אפס מתאים:

```math
\tan\theta_{\mathrm{in}}=\frac{y}{x\cos(\beta/2)},\qquad
\tan\theta_{\mathrm{out}}=\frac{y}{x\cos(\beta/2)}
```

ולכן:

```math
\tan\theta_{\mathrm{out}}=\tan\theta_{\mathrm{in}}
```

עם בחירת אפס משותף והמשך סיבוב רציף מתקבל:

```math
\boxed{\theta_{\mathrm{out}}=\theta_{\mathrm{in}}}
```

**3. חישוב יחס ההעברה**

נגזור לפי זווית הכניסה:

```math
g=\frac{d\theta_{\mathrm{out}}}{d\theta_{\mathrm{in}}}
=\frac{d\theta_{\mathrm{in}}}{d\theta_{\mathrm{in}}}=1
```

```math
\boxed{g=1,\qquad e_\theta=0,\qquad\varepsilon_g=0}
```

גורם הכיפוף $\cos(\beta/2)$ מופיע באופן זהה בשתי ההטלות. לכן, כל עוד הכדורים נשמרים במישור ההומוקינטי והמסילות מקיימות את הגאומטריה האידיאלית, מתקבלת העברה לינארית בתחום זוויות העבודה של המפרק.

| $\beta$ | $\varepsilon_g$ — Single Cardan | $\varepsilon_g$ — CV Joint |
| ---: | ---: | ---: |
| 0° | 0% | 0% |
| 10° | 1.54% | 0% |
| 15° | 3.53% | 0% |
| 20° | 6.42% | 0% |
| 25° | 10.34% | 0% |
| 30° | 15.47% | 0% |

החישוב מתייחס למודל אידיאלי של מפרק Rzeppa בעל צירים קבועים ומצטלבים, ללא חופש מכאני, בלאי או סטיות ייצור.

**חיסרון אפשרי:** חופש מכאני בין הכדורים למסילות (Backlash) עלול ליצור חופש זוויתי בהגה בעת שינוי כיוון הסיבוב. יש לבדוק את גודל החופש המכאני ואת עמידות המפרק לאורך זמן עבור הרכיב שייבחר.

---

## פתרון 5 — תמסורת גלגלי שיניים קוניים (Bevel Gear Transmission)

![הדמיית SolidWorks של זוג גלגלי שיניים קוניים](https://upload.wikimedia.org/wikipedia/commons/3/32/Engrenage_conique_concourant_14dts_mod5.svg)

*הדמיה של זוג גלגלי שיניים קוניים בעלי 14 שיניים כל אחד. מקור: [Wikimedia Commons — Cdang](https://commons.wikimedia.org/wiki/File:Engrenage_conique_concourant_14dts_mod5.svg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), ללא שינוי.*

![אנימציה תלת־ממדית של שני גלגלי שיניים קוניים](diagrams/bevel-gears-rotation.gif)

*אנימציה סכמטית של זוג גלגלי שיניים קוניים זהים (Miter Gears), יחס העברה 1:1 וזווית בין הצירים של 90°. פרופיל השיניים להמחשה בלבד, לא מודל לייצור.*

[▶ סרטון תלת־ממדי של זוג גלגלי שיניים קוניים ביחס 1:1 (Miter Gears)](https://www.youtube.com/watch?v=nXC2zgCHpLE) — Akshaya Simha.

[אנימציה נוספת של תמסורת קונית — 507 Mechanical Movements, מס׳ 25](https://507movements.com/mm_025.html).

תרשים עקרוני של שרשרת העברת התנועה (לא שרטוט גאומטרי או בקנה מידה):

```mermaid
flowchart LR
 A["ציר כניסה"] --> B["גלגל שיניים קוני — z₁"] --> C["גלגל שיניים קוני — z₂"] --> D["ציר יציאה"]
```

### קינמטיקה ומשוואות

![זוויות הצירים וחרוטי הפסיעה בגלגלי שיניים קוניים](diagrams/bevel-gears-angles.svg)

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
