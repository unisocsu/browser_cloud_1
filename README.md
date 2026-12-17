# Cloud Browser Session

דפדפן ענן זמני על GitHub Actions: Chromium רץ על runner של Ubuntu, ומסך השולחן הווירטואלי נחשף בדפדפן דרך noVNC ומנהרת Cloudflare Quick Tunnel.

## מה ה-workflow עושה

הקובץ `.github/workflows/main.yml` (**Cloud Browser Session**, הפעלה ידנית `workflow_dispatch`):

1. מתקין על ה-runner: `xvfb`, `fluxbox`, `x11vnc`, `novnc`, `websockify`, Playwright Chromium ו-`cloudflared`.
2. מפעיל את Chromium על מסך וירטואלי (Xvfb) עם הכתובות שמוגדרות במשתנה `BROWSER_URLS`.
3. מפעיל VNC (עם סיסמה) ו-noVNC על פורט 6080.
4. פותח Cloudflare Quick Tunnel ומדפיס את כתובת ה-`https://...trycloudflare.com` בסיכום הריצה – דרכה נכנסים לשולחן ול-Chromium מכל דפדפן.
5. מגבלת זמן הריצה היא כ-350 דקות (מגבלת runner של GitHub).

## הגדרות נדרשות

| סוג | שם | תיאור |
|---|---|---|
| Secret | `VNC_PASSWORD` | סיסמת VNC באורך 6–8 תווים |
| Variable | `BROWSER_URLS` | רשימת כתובות לפתיחה בכרטיסיות Chromium |

## הפעלה

`Actions → Cloud Browser Session → Run workflow`, ואז פתיחת קישור ה-tunnel שהודפס ב-Summary והזנת סיסמת ה-VNC.

## אזהרות

- ה-runner זמני – הכול נמחק בסיום הריצה.
- כתובת ה-tunnel הציבורית אינה מוגנת ב-Cloudflare Access; ההגנה היא רק סיסמת ה-VNC.
- אין להשתמש בזה לגלישה בחשבונות רגישים.
