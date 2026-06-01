# איפיון פרויקט גמר בזוגות — Zeeker Israel App

## פרטי ההגשה

**שם הפרויקט:** Zeeker Israel App  
**סוג עבודה:** עבודה בזוגות  
**תאריך הגשה אחרון:** 19.06.2026  
**אופן ההגשה:** קישור ל-GitHub Repository  
**עיצוב:** יש לעבוד לפי קובץ ה-Figma המצורף  
**קישור ל-Figma:**  
https://www.figma.com/design/HdMXsioU0xVymPMsPpQVLX/%D7%94%D7%92%D7%A9%D7%AA-%D7%A4%D7%A8%D7%95%D7%99%D7%99%D7%A7%D7%98-%D7%A1%D7%9E%D7%A1%D7%98%D7%A8?node-id=0-1&t=whVTA0iwNqvOsKSe-1

---

## מטרת הפרויקט

עליכם לפתח אפליקציית Web מלאה עבור **Zeeker Israel**.

האפליקציה צריכה לדמות מערכת אמיתית של חברה בתחום הרכב / השירותים, שבה משתמש יכול:

1. לצפות בעמודי מידע לפי העיצוב ב-Figma.
2. להירשם ולהתחבר למערכת.
3. לצפות ברשימת רכבים / שירותים.
4. לראות פרטים מלאים על רכב / שירות.
5. להעלות מסמכים אישיים.
6. לצפות במיקומים על גבי מפה.
7. לשלוח פנייה דרך טופס יצירת קשר.
8. לקבל חיווי ברור על פעולות שבוצעו בהצלחה או נכשלו.

הדגש בפרויקט הוא לא רק שהמערכת “תעבוד”, אלא שהיא תהיה בנויה בצורה מסודרת, מחולקת לקומפוננטות, מחוברת לשרת, למסד נתונים ולשירותים חיצוניים.

---

## טכנולוגיות חובה

יש להשתמש בכל הטכנולוגיות הבאות:

| תחום | טכנולוגיה נדרשת | שימוש בפרויקט |
|---|---|---|
| צד לקוח | React | בניית כל המסכים והקומפוננטות |
| עיצוב רספונסיבי | ספריית עיצוב לבחירה | התאמה למובייל, טאבלט ודסקטופ |
| צד שרת | Node.js + Express | בניית API וניהול לוגיקה בצד שרת |
| מסד נתונים | MongoDB | שמירת משתמשים, רכבים, פניות ומסמכים |
| אימות משתמשים | Firebase Authentication | הרשמה, התחברות והתנתקות |
| העלאת קבצים | Firebase Storage | העלאת מסמכים וקבלת קישור לקובץ |
| מפות | Google Maps API | הצגת מיקומים על מפה |
| שליחת מייל | NodeMailer | שליחת מייל לאחר יצירת פנייה |
| ניהול קוד | GitHub | ניהול גרסאות והגשה |

---

## ספריית עיצוב רספונסיבי

יש לבחור **ספריית עיצוב אחת לפחות** מתוך האפשרויות הבאות:

- Bootstrap
- Material UI
- Tailwind CSS
- Chakra UI
- Ant Design

האתר חייב לעבוד בצורה תקינה ב:

- Mobile
- Tablet
- Desktop

שימו לב:  
אין חובה להעתיק את ה-Figma בצורה מושלמת ברמת פיקסל, אבל יש לשמור על מבנה, צבעים, קומפוזיציה וחוויית משתמש קרובה ככל האפשר לעיצוב.

---

# חלק א׳ — צד לקוח React

## מבנה עמודים נדרש

האפליקציה צריכה לכלול לפחות את העמודים הבאים:

```txt
/
├── Home Page
├── Login Page
├── Register Page
├── Vehicles / Services Page
├── Vehicle / Service Details Page
├── Upload Documents Page
├── Contact Page
└── Map / Locations Section
```

אפשר לבנות עמוד מפה נפרד או לשלב את המפה בתוך עמוד הבית / עמוד יצירת קשר / עמוד פרטים.

---

## 1. עמוד בית

עמוד הבית צריך להיות מבוסס על ה-Figma.

חובה לכלול:

- Header / Navbar
- לוגו או שם המערכת
- קישורי ניווט
- Hero Section
- טקסט שיווקי קצר
- כפתורי פעולה
- אזור המציג שירותים / יתרונות / רכבים
- Footer

דוגמאות לכפתורי פעולה:

- צפייה ברכבים
- התחברות
- יצירת קשר
- העלאת מסמכים

---

## 2. הרשמה והתחברות

יש לממש הרשמה והתחברות באמצעות **Firebase Authentication**.

חובה לכלול:

### עמוד הרשמה

שדות חובה:

- שם מלא
- אימייל
- סיסמה
- טלפון

לאחר הרשמה מוצלחת:

1. המשתמש נוצר ב-Firebase Authentication.
2. נשמר מסמך משתמש גם ב-MongoDB.
3. המשתמש מועבר לעמוד הבית או לעמוד אישי.

### עמוד התחברות

שדות חובה:

- אימייל
- סיסמה

לאחר התחברות מוצלחת:

- יש לשמור את מצב המשתמש המחובר ב-React.
- יש לאפשר למשתמש לגשת לעמודים פרטיים.
- יש להציג כפתור התנתקות.

### דרישות נוספות

- הצגת הודעת שגיאה במקרה של פרטים לא תקינים.
- הצגת Loading בזמן התחברות / הרשמה.
- הגנה על עמוד העלאת מסמכים כך שרק משתמש מחובר יוכל לגשת אליו.

---

## 3. עמוד רכבים / שירותים

יש להציג רשימת רכבים או שירותים מתוך MongoDB.

כל כרטיס צריך לכלול:

- תמונה
- שם הרכב / השירות
- קטגוריה
- מחיר או טווח מחיר
- תיאור קצר
- כפתור “לפרטים נוספים”

דוגמה לכרטיס:

```txt
שם: Zeeker 001
קטגוריה: Electric Vehicle
מחיר: 250,000
תיאור: רכב חשמלי מתקדם עם טווח נסיעה גבוה
כפתור: לפרטים נוספים
```

חובה למשוך את הנתונים מהשרת ולא לכתוב את כל הנתונים ישירות בתוך הקומפוננטה.

---

## 4. עמוד פרטים

כאשר לוחצים על פריט מתוך הרשימה, המשתמש יועבר לעמוד פרטים.

עמוד הפרטים צריך לכלול:

- תמונה גדולה
- שם הרכב / השירות
- תיאור מלא
- מחיר
- קטגוריה
- מאפיינים טכניים
- מיקום רלוונטי במפה, אם קיים
- כפתור יצירת קשר

דוגמה לנתונים:

```txt
שם: Zeeker 001
תיאור: רכב חשמלי פרימיום עם עיצוב מתקדם
מחיר: 250,000
קטגוריה: Electric
טווח נסיעה: 600km
מיקום סניף: תל אביב
```

---

## 5. עמוד העלאת מסמכים

עמוד זה יהיה זמין רק למשתמשים מחוברים.

המשתמש יוכל להעלות מסמכים למערכת.

דוגמאות למסמכים:

- צילום תעודת זהות
- רישיון נהיגה
- מסמך בקשה
- מסמך אחר

תהליך ההעלאה:

1. המשתמש בוחר קובץ מהמחשב.
2. הקובץ מועלה ל-Firebase Storage.
3. מתקבל URL של הקובץ.
4. ה-URL נשמר ב-MongoDB יחד עם פרטי המשתמש.
5. המשתמש רואה רשימת מסמכים שהעלה.

חובה לשמור ב-MongoDB:

- מזהה משתמש
- שם הקובץ
- סוג הקובץ
- קישור לקובץ
- תאריך העלאה

---

## 6. עמוד יצירת קשר

יש לבנות טופס יצירת קשר.

שדות חובה:

- שם מלא
- אימייל
- טלפון
- נושא הפנייה
- הודעה

לאחר שליחת הטופס:

1. הנתונים נשלחים לשרת Node.js.
2. הנתונים נשמרים ב-MongoDB.
3. נשלח מייל באמצעות NodeMailer.
4. המשתמש מקבל הודעת הצלחה.

דוגמה להודעת הצלחה:

```txt
הפנייה נשלחה בהצלחה. נציג יחזור אליך בהקדם.
```

דוגמה להודעת שגיאה:

```txt
אירעה שגיאה בשליחת הפנייה. נסו שוב מאוחר יותר.
```

---

# חלק ב׳ — צד שרת Node.js

## דרישות Backend

יש לבנות שרת באמצעות:

- Node.js
- Express
- MongoDB
- Mongoose
- Dotenv
- Cors
- NodeMailer

השרת צריך לכלול:

- חיבור ל-MongoDB
- Routes מסודרים
- Controllers מסודרים
- Models מסודרים
- קובץ `.env`
- טיפול בסיסי בשגיאות
- החזרת תשובות JSON ל-Frontend

---

## מבנה תיקיות מומלץ לשרת

```txt
server/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   ├── vehicleController.js
│   ├── contactController.js
│   └── documentController.js
│
├── models/
│   ├── User.js
│   ├── Vehicle.js
│   ├── Contact.js
│   └── Document.js
│
├── routes/
│   ├── authRoutes.js
│   ├── vehicleRoutes.js
│   ├── contactRoutes.js
│   └── documentRoutes.js
│
├── .env
├── .env.example
├── server.js
└── package.json
```

---

## API נדרש

יש לבנות API בסיסי לפי המבנה הבא:

### Users

| Method | URL | תיאור |
|---|---|---|
| POST | `/api/users` | יצירת משתמש חדש אחרי הרשמה |
| GET | `/api/users/:firebaseUid` | קבלת משתמש לפי Firebase UID |

---

### Vehicles / Services

| Method | URL | תיאור |
|---|---|---|
| GET | `/api/vehicles` | קבלת כל הרכבים / שירותים |
| GET | `/api/vehicles/:id` | קבלת פריט לפי ID |
| POST | `/api/vehicles` | הוספת פריט חדש — אופציונלי / בונוס |
| PUT | `/api/vehicles/:id` | עריכת פריט — אופציונלי / בונוס |
| DELETE | `/api/vehicles/:id` | מחיקת פריט — אופציונלי / בונוס |

---

### Contacts

| Method | URL | תיאור |
|---|---|---|
| POST | `/api/contacts` | שליחת פנייה ושמירה ב-MongoDB |
| GET | `/api/contacts` | קבלת כל הפניות — בונוס למנהל |

---

### Documents

| Method | URL | תיאור |
|---|---|---|
| POST | `/api/documents` | שמירת פרטי מסמך אחרי העלאה ל-Firebase Storage |
| GET | `/api/documents/:userId` | קבלת מסמכים לפי משתמש |

---

# חלק ג׳ — MongoDB

## Collections חובה

יש ליצור לפחות 4 Collections:

1. Users
2. Vehicles / Services
3. Contacts
4. Documents

---

## User Model

```js
{
  firebaseUid: {
    type: String,
    required: true,
    unique: true
  },
  fullName: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true
  },
  phone: {
    type: String
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
}
```

---

## Vehicle / Service Model

```js
{
  name: {
    type: String,
    required: true
  },
  description: {
    type: String,
    required: true
  },
  shortDescription: {
    type: String
  },
  imageUrl: {
    type: String
  },
  price: {
    type: Number
  },
  category: {
    type: String
  },
  features: [String],
  location: {
    name: String,
    address: String,
    lat: Number,
    lng: Number
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
}
```

---

## Contact Model

```js
{
  fullName: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true
  },
  phone: {
    type: String
  },
  subject: {
    type: String,
    required: true
  },
  message: {
    type: String,
    required: true
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
}
```

---

## Document Model

```js
{
  userId: {
    type: String,
    required: true
  },
  fileName: {
    type: String,
    required: true
  },
  fileUrl: {
    type: String,
    required: true
  },
  fileType: {
    type: String
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
}
```

---

# חלק ד׳ — Firebase

## Firebase Authentication

יש להשתמש ב-Firebase Authentication עבור:

- הרשמה
- התחברות
- התנתקות
- שמירת מצב משתמש מחובר
- הגנה על עמודים פרטיים

אין לנהל סיסמאות ב-MongoDB.

MongoDB שומר רק פרטי משתמש משלימים, לדוגמה:

- שם מלא
- אימייל
- טלפון
- Firebase UID

---

## Firebase Storage

יש להשתמש ב-Firebase Storage עבור קבצים בלבד.

הקבצים עצמם לא נשמרים ב-MongoDB.

MongoDB שומר רק את פרטי הקובץ:

- שם הקובץ
- קישור לקובץ
- סוג הקובץ
- מזהה המשתמש
- תאריך העלאה

---

# חלק ה׳ — Google Maps API

יש לשלב מפה באפליקציה באמצעות Google Maps API.

דרישות חובה:

- הצגת מפה באחד העמודים.
- הצגת לפחות 3 מיקומים.
- לכל מיקום צריך להיות Marker.
- בלחיצה על Marker יוצג מידע קצר.
- לפחות מיקום אחד צריך להגיע מתוך נתונים שנשמרו במערכת או מתוך מערך נתונים מסודר.

דוגמה למיקומים:

```js
[
  {
    name: "Zeeker Tel Aviv",
    address: "Tel Aviv, Israel",
    lat: 32.0853,
    lng: 34.7818
  },
  {
    name: "Zeeker Jerusalem",
    address: "Jerusalem, Israel",
    lat: 31.7683,
    lng: 35.2137
  },
  {
    name: "Zeeker Haifa",
    address: "Haifa, Israel",
    lat: 32.7940,
    lng: 34.9896
  }
]
```

---

# חלק ו׳ — NodeMailer

יש להשתמש ב-NodeMailer לשליחת מייל לאחר מילוי טופס יצירת קשר.

המייל צריך לכלול:

- שם מלא
- אימייל
- טלפון
- נושא
- הודעה

דוגמה לתוכן מייל:

```txt
פנייה חדשה התקבלה דרך האתר:

שם: ישראל ישראלי
אימייל: israel@example.com
טלפון: 050-0000000
נושא: התעניינות ברכב
הודעה: אשמח לקבל פרטים נוספים.
```

ניתן לשלוח את המייל לכתובת בדיקה של אחד מחברי הצוות.

---

# חלק ז׳ — מבנה פרויקט GitHub

יש להגיש Repository אחד הכולל גם Client וגם Server.

מבנה מומלץ:

```txt
zeeker-israel-app/
│
├── client/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── .env.example
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── README.md
└── .gitignore
```

---

## קובץ .gitignore חובה

יש לוודא שהקבצים הבאים לא עולים ל-GitHub:

```txt
node_modules
.env
.DS_Store
dist
build
```

---

## קובץ .env.example חובה

במקום להעלות `.env`, יש להעלות קובץ `.env.example`.

דוגמה:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
EMAIL_USER=your_email
EMAIL_PASS=your_email_password
```

בצד לקוח:

```env
VITE_FIREBASE_API_KEY=your_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_key
```

---

# חלק ח׳ — README להגשה

חובה להוסיף קובץ README מסודר.

ה-README צריך לכלול:

```md
# Zeeker Israel App

## Students
- Student 1 Name
- Student 2 Name

## Project Description
Short description of the project.

## Technologies
- React
- Node.js
- Express
- MongoDB
- Firebase Authentication
- Firebase Storage
- Google Maps API
- NodeMailer

## Main Features
- User registration and login
- Vehicles / services display
- Vehicle / service details page
- File upload
- Contact form
- Email sending
- Google Maps integration

## How to Run the Project

### Client
cd client
npm install
npm run dev

### Server
cd server
npm install
npm run dev

## Environment Variables
Create .env files based on the .env.example files.

## GitHub Contributions
Student 1: explain what this student built.
Student 2: explain what this student built.
```

---

# חלק ט׳ — דרישות מינימום להגשה

כדי שהפרויקט ייחשב כהגשה תקינה, חובה שיהיו בו כל הדברים הבאים:

- [ ] Repository מסודר ב-GitHub
- [ ] חלוקה ל-client ו-server
- [ ] React בצד לקוח
- [ ] עיצוב שמתבסס על Figma
- [ ] ספריית עיצוב רספונסיבי
- [ ] הרשמה והתחברות עם Firebase Authentication
- [ ] העלאת קובץ ל-Firebase Storage
- [ ] שמירת נתונים ב-MongoDB
- [ ] Backend ב-Node.js + Express
- [ ] טופס יצירת קשר
- [ ] שליחת מייל באמצעות NodeMailer
- [ ] Google Maps API עם לפחות 3 מיקומים
- [ ] README ברור
- [ ] קובץ .env.example
- [ ] אין העלאה של .env ל-GitHub

---

# חלק י׳ — בונוסים

ניתן לקבל בונוס על אחד או יותר מהדברים הבאים:

- Dashboard למנהל
- הוספת רכבים דרך המערכת
- עריכת רכבים
- מחיקת רכבים
- חיפוש רכבים
- סינון לפי קטגוריה / מחיר
- שמירת פניות לפי סטטוס
- עמוד פרופיל משתמש
- עיצוב מתקדם ומדויק מאוד לפי Figma
- Loading states
- Toast notifications
- Protected Routes בצורה מלאה
- Deploy ל-Vercel / Render
- כתיבת קוד נקי במיוחד
- שימוש נכון בקומפוננטות חוזרות

---

# חלק י״א — חלוקת עבודה מומלצת בזוג

העבודה היא בזוגות, ולכן חשוב לחלק משימות בצורה ברורה.

## סטודנט/ית א׳ — Frontend

אחריות מומלצת:

- בניית קומפוננטות React
- עיצוב לפי Figma
- עמוד בית
- עמוד רכבים
- עמוד פרטים
- רספונסיביות
- חיבור ל-API מהשרת

## סטודנט/ית ב׳ — Backend + Integrations

אחריות מומלצת:

- הקמת שרת Node.js
- חיבור ל-MongoDB
- בניית Routes ו-Controllers
- חיבור Firebase Authentication
- חיבור Firebase Storage
- חיבור NodeMailer
- חיבור Google Maps API

## חשוב

שני בני הזוג חייבים להבין את כל הפרויקט, גם אם חילקתם משימות.

כל סטודנט חייב לבצע קומיטים ל-GitHub.

---

# חלק י״ב — קריטריונים לציון

| קריטריון | ניקוד |
|---|---:|
| התאמה לעיצוב Figma | 15 |
| React, קומפוננטות וסדר קוד בצד לקוח | 15 |
| רספונסיביות | 10 |
| Firebase Authentication | 10 |
| Firebase Storage | 10 |
| Node.js + Express | 15 |
| MongoDB ומודלים | 10 |
| Google Maps API | 5 |
| NodeMailer | 5 |
| GitHub, README, .env.example וסדר הגשה | 5 |
| **סה״כ** | **100** |

---

# חלק י״ג — מה מגישים בפועל

ביום ההגשה יש להגיש:

1. קישור ל-GitHub Repository.
2. README מסודר.
3. צילום מסך או סרטון קצר של המערכת.
4. פירוט קצר מי עשה מה בזוג.
5. לוודא שהפרויקט רץ מקומית לפי הוראות ה-README.

---

# חלק י״ד — דגשים חשובים

- אין להעלות מפתחות API ל-GitHub.
- אין להעלות קובץ `.env`.
- יש להשתמש ב-Git לאורך כל העבודה ולא רק ביום האחרון.
- כל סטודנט בזוג חייב לבצע קומיטים.
- יש להקפיד על שמות קבצים ברורים.
- יש להפריד בין Client ל-Server.
- יש להחזיר תשובות ברורות מהשרת.
- יש להציג הודעות שגיאה והצלחה למשתמש.
- עדיף להגיש מערכת קטנה שעובדת טוב מאשר מערכת גדולה שלא רצה.

---

# חלק ט״ו — סדר עבודה מומלץ

## שלב 1 — הקמת פרויקט

- יצירת Repository ב-GitHub
- יצירת תיקיות client ו-server
- התקנת React
- התקנת Express
- חיבור ראשוני ל-MongoDB
- התקנות רלוונטיות לכלל המודלים

## שלב 2 — בניית עיצוב 

- התאמה ראשונית ל-Figma

## שלב 3 — Authentication

- חיבור Firebase
- הרשמה
- התחברות
- התנתקות


## שלב 4 — Vehicles / Services

- יצירת Model ב-MongoDB
- יצירת API
- הצגת רשימה ב-React
- עמוד פרטים

## שלב 5 — File Upload

- בחירת קובץ
- העלאה ל-Firebase Storage


## שלב 6 — Contact + Email

- בניית טופס יצירת קשר
- שמירה ב-MongoDB
- שליחת מייל עם NodeMailer
- הודעת הצלחה / שגיאה

## שלב 7 — Maps

- חיבור Google Maps API
- הצגת מפה
- הוספת לפחות 3 Markers
- הצגת מידע בלחיצה על Marker

## שלב 8 — סיום והגשה

- בדיקת רספונסיביות
- בדיקת התחברות והרשמה
- בדיקת העלאת קבצים
- בדיקת שליחת מייל
- ניקוי קוד
- כתיבת README
- בדיקה שאין `.env` ב-GitHub
- הגשת קישור ל-Repository

---

## בהצלחה!
