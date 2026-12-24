# Gurian Weather — Live Page

Ye file (`index.html`) Gurian Weather Android app ki live UI hai.
App har dafa khulne par ye page yahan se load karti hai:
https://raw.githubusercontent.com/waqarmughal865-tech/waqar/main/gurian-weather/index.html

## Changing kaise live hogi
1. `~/workspace/gurian-weather-apk/app/assets/index.html` edit karo (source).
2. Leaflet inline karke `live/index.html` dobara banao.
3. Is repo mein push karo (github push-files).
4. Waqar ko kuch nahi karna — app agli dafa khulne par nayi UI khud le legi.
   Internet na ho to app aakhri saved copy / bundled copy dikhati hai.

Marker `GURIAN-WEATHER-LIVE` page mein lazmi rakho — app isi se pehchanti hai
ke download hui file asal app page hai. `window.__gurianMode` badge ke liye hai.
