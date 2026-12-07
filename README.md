# راغیر شجرہ (Ragheer Shajra)

اردو، RTL خاندانی شجرہ ایپ۔ ایک ہی فائل (`index.html`)، کوئی سرور یا انسٹالیشن نہیں۔

## GitHub Pages پر چلانے کے مراحل
1. GitHub پر نئی Repository بنائیں (مثلاً `ragheer-shajra`).
2. `index.html` اور `README.md` اپ لوڈ کریں (Add file → Upload files).
3. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
4. ایک دو منٹ بعد لنک بن جائے گا: `https://<آپ-کا-نام>.github.io/ragheer-shajra/`

## اہم باتیں
- ڈیٹا ہر ڈیوائس/براؤزر کے IndexedDB میں محفوظ رہتا ہے (ایپ بند کرنے سے ضائع نہیں ہوتا)۔
- **ترتیبات ← مکمل بیک اپ** سے باقاعدگی سے بیک اپ لیں؛ دوسری ڈیوائس پر وہی فائل "بحال" کریں۔
- PIN صرف ڈیوائس پر بنیادی لاک ہے۔
- مشترکہ آن لائن ڈیٹا (کئی لوگ ایک ساتھ) کے لیے اگلے مرحلے میں Firebase/Supabase جوڑا جا سکتا ہے۔
