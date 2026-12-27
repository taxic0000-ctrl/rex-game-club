REX GAME CLUB — Android Offline Game 1.0.0

ဒီ Project သည် အသစ်ရေးဆွဲထားသော Offline Demo Game ဖြစ်သည်။ မူရင်း APK ၏ proprietary code, graphics, server, account သို့မဟုတ် payment system ကို ကူးယူထားခြင်းမဟုတ်ပါ။

ပါဝင်သော အင်္ဂါရပ်များ
- Android WebView app shell (portrait, fullscreen)
- REX Game Lobby နှင့် အခန်း ၄ ခန်းလုံး ကစားနိုင်ခြင်း
- Dragon Fortune: 5x3 slot, 3/4/5 match payout
- Moon Bunny: 3x3 tile reveal, pair/triple reward
- Crystal Mine: safe crystal pick, multiplier နှင့် cash-out round
- Golden Lantern: 3-reel slot, pair/triple payout
- Demo coin wallet, bet controls, daily coin reward
- Mission tracking, player statistics, local save/load
- Settings နှင့် offline အသုံးပြုနိုင်မှု

စမ်းသပ်စစ်ဆေးမှု
- JavaScript syntax validation: အောင်မြင်
- HTML asset size: ~22 KB
- Android APK compile/install test: ဒီ runtime တွင် Android SDK/Gradle နှင့် Google Maven download access မရှိသဖြင့် မလုပ်နိုင်သေးပါ။ APK ကို မထုတ်ရသေးပါ။

APK Build
- Android Studio တွင် ဒီ folder ကိုဖွင့်ပြီး Gradle Sync လုပ်ပါ။
- Build > Build Bundle(s) / APK(s) > Build APK(s) ကိုရွေးပါ။
- Output: app/build/outputs/apk/debug/app-debug.apk
- GitHub Actions workflow (.github/workflows/android-apk.yml) ကို repo သို့ push လုပ်ထားပါက GitHub Actions မှလည်း Debug APK artifact ကို build လုပ်ပေးနိုင်သည်။

အရေးကြီးသောကန့်သတ်ချက်
- Coins သည် Demo အတွက်သာဖြစ်ပြီး ငွေသားတန်ဖိုးမရှိပါ။
- Deposit, withdrawal, cash prizes, online accounts သို့မဟုတ် server မပါဝင်ပါ။
- Progress ကို ဖုန်းထဲ localStorage ဖြင့်သိမ်းသည်။ App data ဖျက်လျှင် progress ပျောက်နိုင်သည်။
- ဒါဟာ အပြည့်အဝအွန်လိုင်း Casino platform မဟုတ်ဘဲ offline playable prototype ဖြစ်သည်။
