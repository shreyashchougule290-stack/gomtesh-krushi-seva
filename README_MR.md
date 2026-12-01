# गोमटेश कृषी सेवा Android प्रोजेक्ट

हा Android Studio प्रोजेक्ट WebView मध्ये स्थानिक HTML अँप चालवतो. डेटा WebView localStorage मध्ये राहतो; नेटवर्क/Play Store आवश्यक नाही. फोटो निवडण्याची सुविधा Android file chooser द्वारे आहे.

## APK तयार करण्यासाठी
1. Android Studio (नवीन आवृत्ती) संगणकावर स्थापित करा.
2. ZIP/फोल्डर उघडा: `GomteshAndroid` हा Gradle प्रोजेक्ट Android Studio मध्ये Open करा.
3. Gradle Sync पूर्ण होऊ द्या (SDK Platform 35 आणि Gradle plugin downloads लागू शकतात).
4. Build > Build Bundle(s) / APK(s) > Build APK(s) निवडा.
5. APK साधारण `app/build/outputs/apk/debug/app-debug.apk` येथे तयार होईल.
6. तो फोनमध्ये पाठवून इंस्टॉल करा. फोनवर unknown apps installation परवानगी द्यावी लागू शकते.

## लक्षात घ्या
- या वातावरणात Android SDK/Gradle build tools उपलब्ध नसल्याने APK binary येथे compile केलेली नाही; हा build करण्यास तयार source project आहे.
- डेटा फक्त या फोन/अँपच्या local storage मध्ये आहे. अँप डेटा clear/uninstall झाल्यास तो नष्ट होऊ शकतो. अँपमधील Backup वापरा.
- Debug APK हा वैयक्तिक वापरासाठी; अधिकृत release APK साठी signing आवश्यक.
