# רשימת קניות משפחתית — הוראות

## שלב 0: לנסות עכשיו (30 שניות)

לחיצה כפולה על `index.html`. זהו. האפליקציה עובדת מיד — כותבים למעלה
"חלב, 2 לחמים ובננות" והפריטים מסתדרים לבד לפי מדורי הסופר.

בשלב הזה הרשימה נשמרת רק על המכשיר הזה. זה מספיק כדי להתרשם ולהחליט.

---

## שלב 1: להעלות לאוויר (חינם)

כדי שהמשפחה תוכל להיכנס מהטלפון, הקובץ צריך כתובת באינטרנט.
הפרויקט הזה מתארח ב־**GitHub Pages** ישירות מה־repo הזה
(`Settings` → `Pages` → מקור: ענף `main`, תיקייה `/ (root)`).

לעדכון הקובץ אחר כך, מהתיקייה המקומית:

```bash
git add index.html && git commit -m "update" && git push
```

השינוי עולה לאוויר תוך כדקה. הנתונים לא נפגעים — הם יושבים ב־Supabase, לא בקובץ.

### להוסיף למסך הבית של הטלפון

- **אנדרואיד / Chrome:** תפריט ⋮ → `הוספה למסך הבית`
- **אייפון / Safari:** כפתור שיתוף → `הוספה למסך הבית`

זה נראה ומתנהג כמו אפליקציה רגילה — בלי שורת כתובת.

---

## שלב 2: סנכרון בין כל בני המשפחה (5 דקות, חינם)

בלי השלב הזה לכל אחד יש רשימה נפרדת. עם השלב הזה — כולם רואים את אותה רשימה,
והשינויים מופיעים אצל כולם תוך כ־4 שניות.

### 2.1 לפתוח פרויקט Supabase

1. https://supabase.com → `Start your project` → הרשמה עם Google (בלי כרטיס אשראי)
2. `New project`. שם: מה שבא לך. אזור: `Central EU (Frankfurt)` — הכי קרוב לישראל
3. לבחור סיסמה למסד הנתונים ולשמור אותה בצד (לא תצטרך אותה באפליקציה)
4. להמתין כדקה עד שהפרויקט מוכן

### 2.2 ליצור את הטבלה

בתפריט השמאלי: `SQL Editor` → `New query` → להדביק את זה → `Run`:

```sql
-- הרשימה הפעילה
create table if not exists public.items (
  id         uuid primary key,
  list_id    text not null,
  name       text not null,
  qty        numeric      default 1,
  unit       text         default '',
  category   text         default 'other',
  done       boolean      default false,
  note       text not null default '',
  emoji      text not null default '',
  added_by   text         default '',
  created_at timestamptz  default now()
);

create index if not exists items_list_idx on public.items (list_id, created_at);

alter table public.items enable row level security;
drop policy if exists "family list access" on public.items;
create policy "family list access" on public.items
  for all to anon using (true) with check (true);

-- היסטוריית קניות. זה מה שמאפשר את "הנפוצים ביותר"
create table if not exists public.item_stats (
  list_id     text not null,
  name        text not null,
  category    text not null default 'other',
  emoji       text not null default '',
  count       integer not null default 1,
  last_bought timestamptz not null default now(),
  primary key (list_id, name)
);

alter table public.item_stats enable row level security;
drop policy if exists "family stats access" on public.item_stats;
create policy "family stats access" on public.item_stats
  for all to anon using (true) with check (true);

-- "סיימתי קנייה": מתעד את מה שנקנה ואז מוחק, בפעולה אחת
create or replace function public.finish_shopping(p_list_id text)
returns integer language plpgsql as $$
declare removed integer;
begin
  insert into public.item_stats as s (list_id, name, category, emoji, count, last_bought)
  select i.list_id, i.name, max(i.category), max(i.emoji), 1, now()
    from public.items i
   where i.list_id = p_list_id and i.done
   group by i.list_id, i.name
  on conflict (list_id, name) do update
     set count = s.count + 1, last_bought = now(), category = excluded.category,
         emoji = case when excluded.emoji <> '' then excluded.emoji else s.emoji end;

  delete from public.items where list_id = p_list_id and done;
  get diagnostics removed = row_count;
  return removed;
end $$;

grant execute on function public.finish_shopping(text) to anon;
```

> **למה זה חשוב:** הגרסה הראשונה פשוט מחקה פריטים שנקנו. זה אומר שכל קנייה
> השמידה את המידע על מה אתם קונים בפועל. עכשיו המידע נשמר ב־`item_stats`,
> וזה מה שמזין את "הנפוצים ביותר" ואת ההצעות בזמן הקלדה.

### 2.3 להעתיק את שני המפתחות

`Project Settings` → `API Keys`. צריך משם שני דברים:

| מה | איפה | נראה ככה |
|---|---|---|
| **Project URL** | `Settings` → `General` | `https://abcdefgh.supabase.co` |
| **Publishable key** | לשונית `Publishable and secret API keys` | `sb_publishable_...` |

חשוב: להעתיק את המפתח שתחת **Publishable key** — לא `Secret key` ולא `service_role`.
המפתח הזה נועד לרוץ בדפדפן, ובטוח לשימוש כל עוד ה-RLS מופעל (וזה מה שה-SQL עשה).

> פרויקטים ישנים מציגים במקום זה מפתח `anon public` בסגנון `eyJhbGciOi...`.
> גם הוא עובד — האפליקציה מזהה לבד באיזה פורמט מדובר.

### 2.4 להזין באפליקציה

לפתוח את האפליקציה → ⚙️ → לפתוח את `סנכרון משפחתי` → למלא:

- **Project URL** ו־**anon public key** — מה שהעתקת
- **קוד הרשימה** — משהו שקשה לנחש, למשל `kremer-7f3k2`.
  זה מה שמחבר את כולכם לאותה רשימה
- **השם שלך** — יופיע ליד פריטים שהוספת

ללחוץ `בדיקת חיבור`. אם מופיע ✅ — `שמירה`. הנורית בראש המסך תהפוך לירוקה.

### 2.5 לצרף את המשפחה — בלי שאף אחד יקליד כלום

אחרי שהסנכרון עובד אצלכם: ⚙️ → `סנכרון משפחתי` → **📋 העתקת לינק הצטרפות**.

שולחים את הלינק בקבוצת הוואטסאפ. מי שלוחץ עליו מוגדר אוטומטית — ה־URL,
המפתח וקוד הרשימה נכנסים לבד, ונשאר לו רק לכתוב את שמו.

איך זה עובד: הפרטים מקודדים ב־`#` של הכתובת. חלק ה־`#` לא נשלח לשרת
ולא נכנס ללוגים, והאפליקציה מנקה אותו מיד אחרי הקריאה — כך שהמפתח לא
נשאר בשורת הכתובת או בצילומי מסך.

> הלינק מכיל את מפתח הגישה, אז שולחים אותו בקבוצה הפרטית — לא מפרסמים.
> זה בדיוק אותה רגישות כמו שליחת שלושת הערכים כטקסט, רק בלי ההקלדה.

---

## איך משתמשים

האפליקציה בנויה משתי לשוניות בתחתית המסך:

**📋 הרשימה שלי** — מה שלוקחים לסופר.

| פעולה | איך |
|---|---|
| הוספה בטקסט חופשי | כותבים למעלה: `חלב, 2 לחמים ובננות` |
| כמויות | `2 לחם` · `3 קג עגבניות` · `חצי קילו גבינה` · `חלב x2` |
| הסרה | `-חלב` או `בלי חלב` או `מחק חלב` |
| סימון בסופר | לוחצים על העיגול |
| שינוי כמות | כפתורי `−` / `+` בשורה. ירידה מ־1 מוחקת את הפריט |
| הערה, שם, מדור | לוחצים על שם הפריט |
| סיום קנייה | `סיימתי קנייה` — מתעד בהיסטוריה ואז מנקה |

**➕ הוספת מוצרים** — קטלוג של יותר מ־160 מוצרים נפוצים עם אמוג'י, לחיצה אחת מוסיפה.
למעלה יש חיפוש, ומעל הכול מופיע **"הנפוצים ביותר"** — מה שאתם באמת קונים, לפי ההיסטוריה.

**דברים שקורים לבד:**
- כל פריט משויך למדור בסופר, כדי שהמסלול בחנות יהיה יעיל
- תוך כדי הקלדה מוצעים מוצרים — מה שאתם קונים הרבה מופיע ראשון
- כפילויות מתאחדות — מי שיוסיף "חלב" אחרי שכבר יש "חלב 3%" יעדכן את הכמות
- אם משנים ידנית מדור של פריט, האפליקציה תזכור את זה לפעם הבאה
- בלי קליטה בסופר — הסימונים נשמרים ונשלחים כשהרשת חוזרת

---

## מה חשוב לדעת

**האם זה באמת חינם?** כן. מסלול החינם של Supabase (500MB) ושל Cloudflare Pages
מספיקים לשימוש כזה בערך פי אלף. אין צורך בכרטיס אשראי בשום שלב.

**פרויקט Supabase לא פעיל נכבה אחרי כשבוע** של אפס שימוש. שימוש משפחתי שוטף
לא מגיע לזה, ואם כן — נכנסים לדשבורד ומעירים אותו בלחיצה.

**אבטחה:** המפתח `anon` נמצא בקוד של הדף, כמו בכל אפליקציית ווב.
בפועל זה אומר שמי שיש לו גם את המפתח וגם את קוד הרשימה יכול לראות ולערוך
את הרשימה. בשביל רשימת קניות משפחתית זה בסדר גמור — רק תבחר קוד רשימה
שקשה לנחש, ואל תשמור שם משהו רגיש.

**עדכון האפליקציה:** מעלים מחדש את `index.html` לאותו מקום. הנתונים לא נפגעים —
הם יושבים ב־Supabase, לא בקובץ.

---

## אם משהו לא עובד

| תסמין | סיבה סבירה |
|---|---|
| `שגיאת חיבור` | ה־URL או המפתח לא נכונים. לוודא שאין רווח בסוף |
| `HTTP 404` | הטבלה לא נוצרה — להריץ שוב את ה־SQL משלב 2.2 |
| `HTTP 401` בכתיבה | חסרה ה־policy. להריץ שוב את שלוש השורות האחרונות של ה־SQL |
| רואים רשימות שונות | לא כולם הזינו בדיוק אותו `קוד רשימה` (רגיש לאותיות גדולות/קטנות) |
| הנורית כתומה | אין רשת. השינויים שמורים מקומית ויישלחו כשהחיבור יחזור |
