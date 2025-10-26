# Business Profile API - מערכת חיפוש פרופיל עסקי

סקריפט Node.js עם שרת Express שמחפש מידע על עסקים באינטרנט ומעבד אותו באמצעות בינה מלאכותית.

## 🎯 מה המערכת עושה?

המערכת מקבלת פרטי עסק (שם, עיר, קטגוריה) ומבצעת:
1. **חיפוש כפול באינטרנט** דרך Tavily API:
   - חיפוש כללי על שם העסק, עיר וקטגוריה
   - חיפוש ממוקד באתרים רשמיים ורשתות חברתיות
   - שני החיפושים מתבצעים במקביל לביצועים מהירים
2. **מיזוג תוצאות** - איחוד כל התוצאות ממקורות שונים
3. **ניתוח חכם** של התוצאות דרך Claude AI (Anthropic)
4. **החזרת JSON מובנה** עם כל פרטי העסק:
   - שם, כתובת, עיר, קטגוריה
   - טלפון, אימייל, אתר רשמי
   - רשתות חברתיות (Facebook, Instagram, TikTok, Twitter, LinkedIn, YouTube)
   - תיאור, שירותים, שעות פתיחה
   - דירוג וביקורות
   - רמת ביטחון במידע

## ⚡ תכונות מיוחדות

- ✅ **עיצוב מודרני RTL** - ממשק משתמש יפהפה עם תמיכה מלאה בעברית
- ✅ **פונט Assistant** - פונט עברי נקי וברור לקריאה נעימה
- ✅ **תיאורים עשירים** - Claude מחזיר תיאור עסקי מפורט (3-5 משפטים) עם סיפור, מומחיות ויתרונות
- ✅ **כפתורי רשתות חברתיות ממותגים** - כפתורים צבעוניים לכל פלטפורמה
- ✅ **גרדיאנטים מרגיעים** - רקע כחול-טורקיז עם צבעים מודרניים
- ✅ **Responsive** - מותאם למובייל וטאבלט

## 📋 דרישות מקדימות

- Node.js גרסה 18 ומעלה
- מפתח API של Tavily (https://tavily.com)
- מפתח API של Anthropic (https://console.anthropic.com)

## 🚀 התקנה והפעלה

### 1. התקנת חבילות
```bash
npm install
```

### 2. הגדרת משתני סביבה
הוסף את המפתחות הבאים ב-Replit Secrets או בקובץ `.env`:
```
ANTHROPIC_API_KEY=your_anthropic_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

### 3. הפעלת השרת
```bash
npm run dev
```

השרת יעלה על פורט 5000 ויהיה זמין בכתובת:
```
https://your-repl-url.replit.dev
```

## 📡 שימוש ב-API

### Endpoint: GET /api/get-profile

**פרמטרים (Query Parameters):**
- `name` - שם העסק (חובה)
- `city` - עיר (חובה)
- `category` - קטגוריית העסק (חובה)

### דוגמאות שימוש

#### 1. דוגמה בדפדפן
```
https://your-repl-url.replit.dev/api/get-profile?name=מאפיית השוקולד&city=ירושלים&category=מאפייה
```

#### 2. דוגמה עם cURL
```bash
curl "https://your-repl-url.replit.dev/api/get-profile?name=מאפיית%20השוקולד&city=ירושלים&category=מאפייה"
```

#### 3. דוגמה עם JavaScript (fetch)
```javascript
const response = await fetch(
  'https://your-repl-url.replit.dev/api/get-profile?' + 
  new URLSearchParams({
    name: 'מאפיית השוקולד',
    city: 'ירושלים',
    category: 'מאפייה'
  })
);

const data = await response.json();
console.log(data);
```

#### 4. דוגמה עם Python
```python
import requests

params = {
    'name': 'מאפיית השוקולד',
    'city': 'ירושלים',
    'category': 'מאפייה'
}

response = requests.get(
    'https://your-repl-url.replit.dev/api/get-profile',
    params=params
)

print(response.json())
```

### תשובה לדוגמה
```json
{
  "success": true,
  "data": {
    "name": "מאפיית השוקולד",
    "address": "רחוב הרצל 45, ירושלים",
    "city": "ירושלים",
    "category": "מאפייה",
    "phone": "02-6234567",
    "email": "info@bakery.co.il",
    "website": "https://chocolatebakery.co.il",
    "socialMedia": {
      "facebook": "https://facebook.com/chocolatebakery",
      "instagram": "https://instagram.com/chocolatebakery",
      "tiktok": null,
      "twitter": null,
      "linkedin": null,
      "youtube": "https://youtube.com/@chocolatebakery"
    },
    "description": "מאפייה משפחתית המתמחה במאפים טריים ועוגות מיוחדות",
    "services": ["לחמים", "עוגות", "פיתות", "מאפים מתוקים"],
    "openingHours": "א'-ה' 6:00-20:00, ו' 6:00-15:00",
    "rating": 4.5,
    "reviewsCount": 127,
    "confidence": "high"
  },
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

## 🔍 Endpoints נוספים

### בדיקת תקינות השרת
```
GET /api/health
```

מחזיר מידע על סטטוס השרת והנתיבים הזמינים.

## 🏗️ מבנה הפרויקט

```
├── server/
│   ├── index.ts                          # נקודת הכניסה לשרת
│   ├── routes.ts                         # הגדרת נתיבי API
│   └── services/
│       └── businessProfileService.ts     # לוגיקת החיפוש והעיבוד
├── shared/
│   └── schema.ts                         # הגדרות TypeScript וסכמות Zod
└── README.md                             # מסמך זה
```

## 🔧 טיפולוגיה טכנית

### טכנולוגיות בשימוש:
- **Node.js + TypeScript** - סביבת הרצה ושפת תכנות
- **Express.js** - שרת HTTP
- **Tavily API** - חיפוש מידע באינטרנט
- **Anthropic Claude API** - ניתוח וחילוץ מידע בעזרת AI
- **Zod** - ולידציה של נתונים
- **Axios** - בקשות HTTP

### תהליך העבודה:
1. קבלת בקשה עם פרטי עסק
2. חיפוש באינטרנט דרך Tavily API (עד 5 תוצאות)
3. שליחת התוצאות ל-Claude AI לניתוח
4. חילוץ JSON מובנה מתשובת Claude
5. החזרת התוצאות ללקוח + הדפסה למסוף

## 📝 הערות חשובות

- השרת רץ על פורט 5000 (ברירת מחדל)
- כל הקוד כולל הערות בעברית להבנה קלה
- התמיכה בעברית מלאה - הן בחיפושים והן בתוצאות
- המערכת מדפיסה לוגים מפורטים למסוף עבור כל חיפוש
- רמת הביטחון (confidence) מסומנת לכל תוצאה

## 🛡️ טיפול בשגיאות

המערכת כוללת טיפול מקיף בשגיאות:
- ולידציה של פרמטרי קלט
- טיפול בכשלים בחיפוש Tavily
- טיפול בכשלים בניתוח Claude
- הודעות שגיאה ברורות בעברית

## 📞 תמיכה

לשאלות או בעיות, אנא פנה למפתח הפרויקט.

---

**נבנה עם ❤️ באמצעות Replit**
