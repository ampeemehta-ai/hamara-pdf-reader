हमारा PDF Reader — हिंदी + English (संस्करण 1.0)

इस पैकेज में:
- हिंदी और English OCR: दोनों साथ, या अलग-अलग चुनने का विकल्प
- PDF पेज देखना, पूरे PDF का OCR, टेक्स्ट संपादन और सुधार
- OCR प्रगति उसी ब्राउज़र/डिवाइस में सुरक्षित रखना
- TXT और JSON बैकअप/रीस्टोर
- हिंदी और Indian English आवाज़ें: केवल वही आवाज़ें दिखेंगी जो Windows/ब्राउज़र में उपलब्ध हों
- मिश्रित टेक्स्ट में भाषा पहचानकर उपयुक्त आवाज़ चुनने का प्रयास
- Microsoft Edge Read Aloud के लिए Reading HTML बनाना
- सामान्य 35 पेज का listening session (अधिकतम 50 पेज)
- PWA install support और अलग cache/database नाम, ताकि पुराना हिंदी ऐप प्रभावित न हो

महत्वपूर्ण सीमाएँ:
1. ऐप में कोई paid API, subscription, payment card या cloud billing नहीं है।
2. पहली बार OCR के लिए इंटरनेट आवश्यक है; PDF.js, Tesseract.js और भाषा डेटा CDN से आते हैं।
3. हिंदी/Indian English voice availability Windows, Edge और डिवाइस पर निर्भर है। ऐप आवाज़ें बनाता या डाउनलोड नहीं करता; उपलब्ध system voices ही दिखाता है।
4. यदि Indian English voice उपलब्ध नहीं है, तो Edge Read Aloud के Voice options में उपलब्ध en-IN आवाज़ जाँचें। अन्य English voice भारतीय accent की न भी हो सकती है।
5. Edge Read Aloud को Reader सीधे नियंत्रित नहीं कर सकता। Reader चुने हुए OCR पेजों का HTML बनाता है; Edge में Ctrl+Shift+U या मेनू > Read aloud चलाएँ।
6. OCR परिणाम को मूल PDF से मिलाकर जाँचें। AI proofreading इस संस्करण में शामिल नहीं है।

इंस्टॉल:
- इस फोल्डर को HTTPS वेबसाइट पर होस्ट करें या localhost पर चलाएँ।
- Windows: Microsoft Edge में HTTPS URL खोलें और Install app चुनें।
- Android: Chrome में HTTPS URL खोलें और Install app / Add to Home screen चुनें।

डेटा:
- OCR टेक्स्ट IndexedDB में इसी डिवाइस और ब्राउज़र प्रोफाइल में सुरक्षित रहता है।
- डिवाइस बदलने से पहले JSON backup डाउनलोड करें।
- पुराने हिंदी ऐप का डेटा अलग database में रहेगा; यह ऐप उसे नहीं बदलता।


संस्करण 1.1 में स्कैन-सुधार OCR विकल्प जोड़ा गया है। हल्के/धुंधले स्कैन पर यह grayscale और automatic thresholding से OCR प्रति तैयार करता है। सामान्य OCR विकल्प तुलना के लिए उपलब्ध है। मूल PDF अपरिवर्तित रहती है।


संस्करण 1.2 में सुधार:
- OCR अब मूल पेज और साफ की हुई प्रति दोनों पर कोशिश करता है; अधिक confidence वाला परिणाम चुनता है।
- हिंदी OCR सुधार शब्द-संग्रह: उपयोगकर्ता गलत और सही शब्द की जोड़ी सिखा सकता है। अगली OCR प्रक्रिया में वही सटीक शब्द अपने आप सुधरेंगे।
- व्यक्तिगत सुधार इसी डिवाइस के ब्राउज़र में सुरक्षित रहते हैं।
- मूल OCR टेक्स्ट भी रिकॉर्ड में रखा जाता है; आवाज़, PDF और 35–50 पेज की सीमा पहले जैसी है।
