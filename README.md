# Morning Desk

An independent Windows desktop app for creating documents in Morning (Green Invoice). The interface is available in English and Hebrew.

**[Download Morning Desk for Windows 10 and 11 (64-bit)](https://github.com/eitaneav/morning-desk/releases/latest/download/MorningDesk-Setup.exe)**

## First run

1. Run **MorningDesk-Setup.exe** and open **Morning Desk**. The installer runs under your Windows account. Python is included. If prompted, install Microsoft's [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/#download).
2. Enter the Morning API key and API secret for the business that will issue documents. Select **Verify and save**. Credentials are stored in Windows Credential Manager for this user. Keep them private.
3. Select the document type, add the client and items, and review the amount. Prices are in shekels and include VAT. **Download preview PDF** requests a preview from Morning.
4. Select **Review document** to check the details locally. **Issue document** creates a real signed document in the connected business account. If the outcome is uncertain, check Morning before trying again.

## Updates and privacy

At startup, the installed app checks GitHub for a signed release notice. You can also check under **Settings**. When you choose **Install update**, the app verifies the download and opens the installer. Finish any draft first. Your account stays connected after updating.

The installer has no Windows publisher certificate, so Windows may display an unknown-publisher warning. Use the download link from this repository. The update signature is separate from Windows publisher verification.

Use **Settings → Forget account** before uninstalling if you want to remove the saved credentials. Do not post credentials or customer information in GitHub issues.

## הוראות התקנה

1. הורידו את [קובץ ההתקנה ל־Windows](https://github.com/eitaneav/morning-desk/releases/latest/download/MorningDesk-Setup.exe), הפעילו אותו ופתחו את Morning Desk.
2. בחרו **עברית**, הזינו את מפתח ה־API והסוד של העסק במורנינג ולחצו על **אימות ושמירה**. אין לשתף את המפתחות.
3. מלאו את פרטי המסמך ובחרו **בדיקת המסמך**. לחיצה על **הפקת המסמך** תיצור מסמך אמיתי בחשבון העסק.
4. היישום בודק עדכונים בפתיחה. כשיש גרסה חדשה, בחרו **הגדרות** ואז **התקנת עדכון**. פרטי החשבון יישמרו.
