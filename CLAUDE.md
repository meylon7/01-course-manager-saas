# CLAUDE.md — StudioClass (ניהול קורסים ותלמידים)

## מה הפרויקט
SaaS לניהול קורסים של סטודיו: מנהל מפרסם קורסים ושיעורים, תלמידים נרשמים וצופים בתכנים שלהם בלבד. **spec.md הוא מקור האמת** — עובדים milestone אחד בכל פעם, לפי הסדר, ולא מערבבים.

## סטאק (לא סוטים בלי לעדכן קובץ זה)
- Next.js (App Router) + TypeScript
- Supabase — DB, Auth, RLS
- Tailwind CSS
- טסטים: Vitest + Playwright; מוקים ל-HTTP עם MSW
- דיפלוי: Vercel

## סקילים מחייבים בפרויקט הזה
- `database-design` — לפני כל טבלה או שינוי סכמה. מידול בשפה פשוטה ואישור מול המשתמש קודם. כאן נמצא ה-M:N המרכזי (enrollments).
- `backend-api-design` — כל route / server action: ולידציה בגבול, שכבת service, הרשאות ברמת האובייקט.
- `app-security` — auth, תפקידים (admin/student), IDOR. ביקורת מלאה (review mode) לפני דיפלוי.
- `testing-strategy` — auth trio על כל endpoint מוגן; טסטים הם חלק מ-done.
- `ship-and-deploy` — משמעת env vars מהיום הראשון; צ'קליסט השקה ב-M4.

## סדר עבודה מחייב לכל milestone
1. קרא את ה-milestone ב-spec.md וצטט את ה-acceptance criteria שלו.
2. מידול נתונים בשפה פשוטה → אישור המשתמש → מיגרציה + RLS.
3. בקאנד (ולידציה, service, הרשאות) → UI → טסטים.
4. הרץ את כל הטסטים והצג פלט אמיתי. אל תדווח "עובד" בלי הדגמה.

## כללי ברזל
- ה-service-role key של Supabase לעולם לא בקוד שנגיש ללקוח.
- RLS מופעל על **כל** טבלה לפני שכותבים שאילתות אליה.
- כל שליפה של משאב בבעלות משתמש כוללת את פילטר הבעלות בשאילתה עצמה (IDOR).
- תפקיד (role) נגזר מהסשן בלבד — לעולם לא משדה שהלקוח שלח.
- server actions מוולדים ומאובטחים כמו כל endpoint — "זה נקרא רק מה-UI שלי" הוא לא טיעון.

## פקודות
```bash
npm run dev          # פיתוח
supabase start       # DB מקומי
supabase migration new <name>   # כל שינוי סכמה = קובץ מיגרציה
npm test             # Vitest
npm run test:e2e     # Playwright
npm run build        # חייב לעבור נקי לפני כל דיפלוי
```

## Definition of Done ל-milestone
- כל acceptance criteria הודגמו בפועל (פלט טסטים / צילום התנהגות)
- auth trio קיים על כל endpoint חדש (owner 200 / זר 404 / אנונימי 401)
- מיגרציות בקבצים וב-git; RLS על כל טבלה חדשה
- `npm run build` נקי; אין סודות בצד לקוח
- דיווח קצר: מה נבנה, מה נבדק, מה במפורש לא כוסה
