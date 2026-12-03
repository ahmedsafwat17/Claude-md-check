# دليل رفع المشروع على GitHub (للمبتدئين، من الصفر)

المشروع اسمه `claudemd-check`. أداة صغيرة بتفحص ملف `CLAUDE.md`. الدليل ده بيوريك إزاي تعمل حساب GitHub وترفع المشروع باسمك.

**مهم قبل ما تبدأ:** المشروع ده بداية (نسخة 0.1.0) واتكتب بمساعدة AI، وده مكتوب بصراحة في الـ README. سيبه زي ما هو. ولو هتقدم في أي برنامج، اكتب الحقيقة: إن المشروع جديد وإنه بدأ بمساعدة AI، وإنت اللي هتكمل عليه وتطوره. متكتبش تاريخ أو شغل مش بتاعك.

---

## الخطوة 1: اعمل حساب GitHub
1. افتح https://github.com/signup
2. اكتب إيميلك، وباسورد قوي، واسم مستخدم (username). الاسم ده هيظهر في اللينك بتاعك، فاختار اسم محترم.
3. كمّل التحقق (كود بيجيلك على الإيميل).
4. فعّل التحقق بخطوتين (2FA) من Settings > Password and authentication. ده يحمي حسابك.

## الخطوة 2: اعمل Repository جديد
1. اضغط علامة **+** فوق على اليمين، واختار **New repository**.
2. في **Repository name** اكتب: `claudemd-check`
3. في Description اكتب: `A small linter for CLAUDE.md files`
4. اختار **Public**.
5. **متعلمش** علامة على Add a README أو .gitignore أو license (إحنا عندنا دول جاهزين).
6. اضغط **Create repository**.

## الخطوة 3: جهّز الملفات
1. فك الضغط عن ملف الـ zip في فولدر على جهازك.
2. افتح ملف `LICENSE` واكتب اسمك مكان `YOUR NAME HERE`.
3. افتح `README.md` وغيّر `YOUR-USERNAME` لاسم المستخدم بتاعك.
4. (اختياري) جرّب المشروع: لازم يكون Python متسطب (python.org). افتح Terminal جوه الفولدر واكتب:
   ```
   python -m unittest discover -s tests -v
   python -m claudemd_check examples/CLAUDE.md
   ```
   لازم تشوف الاختبارات بتعدي (OK).

## الخطوة 4أ: الطريقة الأسهل (من المتصفح، من غير أوامر)
1. في صفحة الـ repository الجديد اضغط **uploading an existing file**.
2. افتح الفولدر على جهازك، وحدد **كل** اللي جواه (الفولدرات `claudemd_check` و`tests` و`examples` و`.github` والملفات).
   - لو فولدر `.github` مش ظاهر، فعّل Show hidden files في جهازك. لو لسه مش راضي يترفع، اعمله بعدين من **Add file > Create new file**: اكتب في الاسم `.github/workflows/tests.yml` وانسخ محتوى الملف.
3. اسحبهم وسيبهم في الصفحة.
4. تحت في **Commit changes** اكتب رسالة: `Initial commit` واضغط **Commit changes**.

## الخطوة 4ب: الطريقة بالأوامر (لما تتعود)
1. نزّل Git من https://git-scm.com/downloads وثبّته.
2. افتح Terminal جوه الفولدر واكتب:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/claudemd-check.git
   git push -u origin main
   ```
   (غيّر YOUR-USERNAME لاسمك). هيطلب منك تسجيل دخول GitHub من المتصفح.

## الخطوة 5: اتأكد إنه اترفع
1. حدّث الصفحة. المفروض تشوف الملفات والـ README معروض تحت.
2. اضغط تاب **Actions**. الاختبارات هتشتغل لوحدها وتظهر علامة صح خضرا.
3. من **About** (الترس على اليمين) ضيف Topics زي: `claude`, `claude-code`, `linter`, `python`.

## الخطوة 6: كمّل عليه (ده اللي بيخلي المشروع بتاعك فعلًا)
- افتح Issues وسجّل أفكار: check جديد، دعم لملفات CLAUDE.md متداخلة، pre-commit hook.
- اعمل كل تغيير صغير في commit برسالة واضحة. التاريخ الحقيقي للشغل بيتبني كده مع الوقت.
- ارد على أي issue أو pull request من الناس.

## ملاحظة عن التقديم في أي برنامج
اقرأ شروط البرنامج بنفسك من صفحته الرسمية، واكتب إجاباتك بنفسك وبصراحة. اذكر إن المشروع جديد وإنه بدأ بمساعدة AI. لو الشروط بتطلب مشروع له مستخدمين أو تاريخ شغل أطول، يبقى المشروع محتاج وقت قبل التقديم، وده عادي.
