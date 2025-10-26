# Business Profile API - מערכת חיפוש פרופיל עסקי

## סקירה כללית

פרויקט זה הוא API מבוסס Node.js + Express שמספק שירות חיפוש ועיבוד מידע על עסקים. המערכת משלבת שני שירותי AI חזקים:

1. **Tavily API** - לחיפוש מידע עדכני באינטרנט
2. **Claude AI (Anthropic)** - לניתוח וחילוץ מידע מובנה

## תכונות עיקריות

- ✅ חיפוש אוטומטי של מידע עסקי באינטרנט
- ✅ ניתוח חכם של תוצאות החיפוש
- ✅ החזרת JSON מובנה עם כל פרטי העסק
- ✅ תמיכה מלאה בעברית
- ✅ API RESTful פשוט לשימוש
- ✅ לוגים מפורטים למעקב אחר התהליך

## ארכיטקטורה

### Backend Stack
- **Node.js + TypeScript** - סביבת הרצה ושפת תכנות מודרנית עם type safety
- **Express.js** - framework לשרת HTTP
- **Zod** - ולידציה מקיפה של נתונים
- **Axios** - ביצוע בקשות HTTP ל-APIs חיצוניים
- **Anthropic SDK** - אינטגרציה עם Claude AI

### External Services
- **Tavily API** - חיפוש מידע באינטרנט (מפתח API נדרש)
- **Anthropic Claude API** - עיבוד שפה טבעית ואקסטרקציה של מידע (מפתח API נדרש)

### מבנה קבצים

```
├── server/
│   ├── index.ts                          # Entry point - הגדרת שרת Express
│   ├── routes.ts                         # API routes - הגדרת כל הנתיבים
│   ├── services/
│   │   └── businessProfileService.ts     # Business logic - חיפוש ועיבוד
│   └── vite.ts                          # Vite configuration
├── shared/
│   └── schema.ts                         # TypeScript types & Zod schemas
├── client/                               # Frontend (לא בשימוש במצב API-only)
├── README.md                             # תיעוד משתמש
└── replit.md                            # מסמך זה
```

## תהליך העבודה (Flow)

1. **קבלת בקשה** - המשתמש שולח GET request ל-`/api/get-profile` עם פרמטרים: name, city, category
2. **ולידציה** - הפרמטרים עוברים ולידציה דרך Zod schema
3. **חיפוש Tavily כפול**:
   - חיפוש כללי: חיפוש רגיל על שם העסק, עיר וקטגוריה
   - חיפוש ממוקד: חיפוש ספציפי באתרים רשמיים ורשתות חברתיות (Facebook, Instagram, TikTok, LinkedIn, YouTube)
   - שני החיפושים מתבצעים בו-זמנית (parallel) לביצועים מהירים
4. **מיזוג תוצאות** - המערכת ממזגת את תוצאות שני החיפושים למערך אחד
5. **ניתוח Claude** - כל התוצאות הממוזגות נשלחות ל-Claude AI לניתוח וחילוץ מידע מובנה
6. **פרסור JSON** - המערכת מחלצת JSON מתשובת Claude
7. **החזרת תוצאות** - המידע המובנה מוחזר ללקוח + נדפס למסוף

## משתני סביבה (Environment Variables)

המערכת דורשת שני מפתחות API:

- `ANTHROPIC_API_KEY` - מפתח לשירות Claude AI
- `TAVILY_API_KEY` - מפתח לשירות Tavily Search

שני המפתחות מוגדרים ב-Replit Secrets ונגישים דרך `process.env`.

## API Endpoints

### GET /api/get-profile
חיפוש פרופיל עסק מלא.

**Query Parameters:**
- `name` (string, required) - שם העסק
- `city` (string, required) - עיר
- `category` (string, required) - קטגוריית העסק

**Response:**
```json
{
  "success": true,
  "data": {
    "name": "string",
    "address": "string | null",
    "city": "string | null",
    "category": "string | null",
    "phone": "string | null",
    "email": "string | null",
    "website": "string | null",
    "socialMedia": {
      "facebook": "string | null",
      "instagram": "string | null",
      "tiktok": "string | null",
      "twitter": "string | null",
      "linkedin": "string | null",
      "youtube": "string | null"
    },
    "description": "string | null",
    "services": ["string"] | null,
    "openingHours": "string | null",
    "rating": "number (0-5) | null",
    "reviewsCount": "number | null",
    "confidence": "high" | "medium" | "low"
  },
  "timestamp": "ISO 8601 string"
}
```

### GET /api/health
בדיקת תקינות השרת.

**Response:**
```json
{
  "status": "ok",
  "message": "Business Profile API is running",
  "timestamp": "ISO 8601 string",
  "endpoints": {
    "GET /api/get-profile": "description",
    "GET /api/health": "description"
  }
}
```

## דוגמאות שימוש

### דפדפן
```
https://[your-repl].replit.dev/api/get-profile?name=מאפיית%20השוקולד&city=ירושלים&category=מאפייה
```

### cURL
```bash
curl "https://[your-repl].replit.dev/api/get-profile?name=מאפיית%20השוקולד&city=ירושלים&category=מאפייה"
```

### JavaScript
```javascript
const url = new URL('https://[your-repl].replit.dev/api/get-profile');
url.searchParams.append('name', 'מאפיית השוקולד');
url.searchParams.append('city', 'ירושלים');
url.searchParams.append('category', 'מאפייה');

const response = await fetch(url);
const data = await response.json();
console.log(data);
```

## פיצ'רים טכניים

### חיפוש כפול מקביל
- שני חיפושי Tavily מתבצעים בו-זמנית (Promise.all)
- חיפוש 1: חיפוש כללי על העסק
- חיפוש 2: חיפוש ממוקד באתרים רשמיים ורשתות חברתיות
- מיזוג חכם של כל התוצאות לפני שליחה ל-Claude

### Type Safety
- שימוש ב-TypeScript לכל הקוד
- Zod schemas לולידציה runtime
- Shared types בין frontend ו-backend

### Error Handling
- Validation errors עם הודעות ברורות
- Try-catch blocks בכל פונקציה אסינכרונית
- Status codes מתאימים (400, 500)
- Logging מפורט לכל שגיאה

### Logging
- כל בקשה מתועדת עם timestamp
- לוגים בעברית לקריאות
- הדפסת JSON תוצאות למסוף
- מעקב אחר שלבי התהליך

### Security
- Environment variables למפתחות API
- Input validation עם Zod
- No sensitive data in responses

## פיתוח עתידי (Next Steps)

רעיונות לשיפורים עתידיים:
1. **Cache** - שמירת תוצאות לזמן קצוב למניעת חיפושים כפולים
2. **Rate Limiting** - הגבלת מספר בקשות למשתמש
3. **Batch Processing** - עיבוד מספר עסקים בבת אחת
4. **Database** - שמירת תוצאות היסטוריות
5. **Web UI** - ממשק גרפי לשימוש נוח יותר
6. **Webhooks** - התראות על עדכוני מידע
7. **Multi-language Support** - תמיכה בשפות נוספות

## Notes

- השרת רץ על פורט 5000 (ברירת מחדל)
- Workflow "Start application" מריץ את `npm run dev`
- התמיכה בעברית מלאה בכל הקוד והתגובות
- הקוד כולל הערות מפורטות בעברית

## עדכונים אחרונים

### 26 אוקטובר 2025 - שיפורי UI ו-Prompt
- **עיצוב מחודש**: ממשק משתמש מודרני עם תמיכה מלאה ב-RTL
  - פונט Assistant עברי נקי וברור
  - כפתורים עגולים ורווחים מתאימים
  - רקע גרדיאנט כחול-טורקיז
  - כפתור ראשי טורקיז (#14B8A6)
  - רשתות חברתיות עם כפתורים צבעוניים ממותגים
  - עיצוב responsive למובייל

- **Prompt משופר ל-Claude**: 
  - תיאור עשיר ומפורט (3-5 משפטים)
  - דרישה מפורשת לסיפור על העסק, מומחיות, סוג לקוחות, אזור פעילות וייחוד
  - סגנון שיווקי וידידותי תוך שמירה על אמינות

## Created
26 אוקטובר 2025

## Technologies
Node.js, TypeScript, Express, Tavily API, Anthropic Claude AI, Zod, Axios, TailwindCSS, React
