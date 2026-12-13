DESIGNX 24x7 CLIENT PORTAL - ANDROID PROJECT

Yeh Android Studio project aapki appdx.html ko Android WebView app mein chalata hai.

APK banane ke steps:
1. Android Studio install karein.
2. Is ZIP ko extract karein.
3. Android Studio mein extracted DesignX_Android_Project folder ko Open karein.
4. Gradle sync complete hone dein (internet zaroori hai; Android SDK Platform 35 install karna pad sakta hai).
5. Build > Build Bundle(s) / APK(s) > Build APK(s) par click karein.
6. APK app/build/outputs/apk/debug/app-debug.apk mein milegi.

Note:
- Is environment mein Android SDK/Gradle build tools maujood nahi the, isliye ready-made APK compile/sign nahi ho saki.
- HTML ke andar client name, package, billing aur content abhi demo/static data hain.
- Approval aur profile changes abhi isi app session ke demo actions hain; server/database se sync nahi hote.
- Browser-style notifications sirf HTML code mein enabled attempt hain; native push notifications ke liye Firebase/backend integration alag se karni hogi.
- WhatsApp support number HTML mein demo number hai; release se pehle apna official number update karein.
