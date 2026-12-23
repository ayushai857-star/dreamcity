# FUN0AI DREAM CITY — Setup

## 1. GitHub पर डालें (phone से)
1. Zip को Files app में Extract करें।
2. Chrome में github.com खोलें, account बनाएँ / login करें।
3. ऊपर + > New repository. नाम `dreamcity`, **Public** चुनें, Create.
4. खुले page पर "uploading an existing file" दबाएँ।
5. "choose your files" दबाकर extract हुई **सारी files** चुनें (लंबा दबाकर select all), फिर "Commit changes"।
6. Repository की Settings > Pages > Source: "Deploy from a branch", Branch: `main`, `/ (root)`, Save.
7. 2–5 मिनट बाद link: `https://USERNAME.github.io/dreamcity/city.html` और `.../admin.html`

Netlify की ज़रूरत नहीं। जब तक database नहीं जुड़ा, यह DEMO MODE है।

## 2. Database (Supabase free plan)
1. https://supabase.com पर project बनाएँ।
2. SQL Editor में `supabase.sql` का पूरा text paste करके Run करें।
3. Authentication > Users > Add user: अपना email और password डालें ("Auto Confirm User" चुनें)।
4. SQL Editor में चलाएँ (अपनी values डालकर):
   `insert into public.admins (user_id, username) select id, 'आपका_username' from auth.users where email = 'आपका@email.com';`
5. Authentication की sign-in settings में **Allow new users to sign up** बंद करें।
6. Authentication > URL Configuration: Site URL = `https://USERNAME.github.io/dreamcity/`, Redirect URL में `https://USERNAME.github.io/dreamcity/admin.html` जोड़ें।
7. Project का URL और publishable (या anon) key `config.js` में डालें। **secret / service_role key कभी नहीं।**
8. GitHub में `config.js` खोलें > ✏️ > values डालें > Commit changes।

## 3. आपके दो लिंक
- Admin (सिर्फ़ आपका): `https://USERNAME.github.io/dreamcity/admin.html`
- Public (सबके लिए): `https://USERNAME.github.io/dreamcity/city.html`

दोनों `config.js` वाले एक ही database से जुड़े हैं।

## Controls
Phone: joystick से चलें, swipe से camera, pinch से zoom, घर पर tap से owner।
Computer: WASD / arrows, Shift से तेज़, mouse drag और wheel।

## Free plan की सीमाएँ
- GitHub Pages और Supabase के free plans की usage limits हैं और वे बदल सकती हैं।
- Supabase free project कुछ दिन इस्तेमाल न होने पर pause हो सकता है; dashboard से restore करें।
- Supabase का built-in email (password reset) बहुत कम संख्या में emails भेजता है।
- Three.js और Supabase library jsDelivr CDN से load होती हैं।

## अभी की सीमाएँ
- 80 plots (65–80 VIP), एक बार में 1000 तक members।
- 3D models code से बने हैं, photo जैसे realistic नहीं।
