# Bike Earnings Manager

## चलाने का तरीका
1. ZIP extract करें।
2. `index.html` को ब्राउज़र में खोलकर लोकल इस्तेमाल कर सकते हैं। PIN, डेटा और रिकॉर्ड उसी ब्राउज़र में सेव होते हैं।
3. PWA install और offline app shell के लिए फ़ोल्डर को HTTPS hosting पर deploy करें (GitHub Pages, Netlify या अपनी HTTPS hosting)। `index.html`, `manifest.json`, `sw.js`, `icon.svg` एक ही फ़ोल्डर में रहने चाहिए।
4. Android Chrome में hosted URL खोलें → ⋮ → Install app / Add to Home screen.

## ज़रूरी बातें
- कोई बैंक API कनेक्शन नहीं है; बैंक बैलेंस मैन्युअल है। पासवर्ड, UPI PIN या OTP न डालें।
- कमाई/खर्च/बैंक रिकॉर्ड browser localStorage में रहते हैं। यह इस डिवाइस/ब्राउज़र के लिए local-first ऐप है; cloud sync या multi-device sync नहीं है।
- PIN SHA-256 hash के रूप में सेव होता है, लेकिन यह server-side account security या encrypted financial vault का विकल्प नहीं है। डिवाइस लॉक रखें और JSON backup सुरक्षित जगह रखें। PIN भूलने पर browser data clear करने से पहले backup लें; PIN reset का कोई server recovery नहीं है।
- CSV export Excel में खुलता है। PDF बटन browser print dialog खोलता है; वहाँ Save as PDF चुनें।
- बैंक बैलेंस = ओपनिंग बैलेंस + जमा − निकासी। कमाई और बैंक बैलेंस अलग-अलग रखे जाते हैं।
- Demo/sample records नहीं जोड़े गए हैं।

## जाँच
- कमाई/खर्च/बैंक फॉर्म में सकारात्मक राशि और तारीख validate होती है।
- weekly report सोमवार से रविवार, monthly report कैलेंडर माह पर आधारित है।
- JSON backup/restore, CSV export और print-to-PDF शामिल हैं।
- offline cache केवल app shell के लिए है; स्थानीय रिकॉर्ड offline सेव होते हैं। कोई cloud synchronization इस build में नहीं है।
