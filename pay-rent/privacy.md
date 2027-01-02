---
title: Privacy policy
permalink: /pay-rent/privacy/
---

# Apparens — Privacy Policy

Effective: 2026-12-29

Apparens is a personal app for tracking utility meter readings and monthly bills. It is local-first: you do not need an account, and your data stays on your phone unless you choose to sign in and turn on synchronization (see **Account and synchronization**).

## Data that stays on your phone

Properties, meters, readings, meter photos, tariffs, bills, payments and reminders are stored only on your device. The app does not upload them, except the recognition samples described below if you allow it, and the data synchronized to your account if you sign in and turn on synchronization. Otherwise they leave the phone only when you choose to: when you share an exported bill (PDF or image) or a backup file through the system share menu, they go to the app and recipient you pick.

**Finding your address on the map.** This happens only when you tap **Find on the map** in your home's details. The map is OpenStreetMap: map tiles for the area on screen are downloaded from the OpenStreetMap Foundation's tile server (`tile.openstreetmap.org`), which sees which part of the map you view and your IP address. If you allow location access, the app reads your position once to open the map there; it never tracks location in the background. When you confirm the pin, its coordinates are sent to your phone's built-in geocoder (on most Android phones it is provided by Google) to look up the street, house, city and region. The coordinates are not stored or sent anywhere else; only the address and region you keep are saved on the phone, like the rest of your data.

Meter photos are recognized on the device (Google ML Kit on-device text recognition). Photos are not sent to Google or anyone else for recognition.

## Account and synchronization (optional)

The app works fully without an account. If you want your data on several phones, you can sign in in **More → Account and sync** with a one-time code sent to your email address, or with your Google account, and turn on **Synchronize**. Builds without a server address do not show this item.

**What the server stores.** The developer's server (in Germany, EU) keeps:
- your email address, the language of the app and how you sign in (email, Google); for Google, the account ID Google gives the app and the verified email address; the app never gets your Google password;
- the list of phones signed in to the account: the platform (Android), the app version, the version of the app's database, the date of sign-in and of last use; a hash of the session's refresh token (not the token itself);
- while a sign-in or deletion code is valid (10 minutes), a hash of that code, not the code;
- the synchronized data: properties (name, address, region, city, area, number of residents, currency, your role), meters (type, unit, serial number, supplier and the personal account number and link you entered, submission days), readings (value, date, source and note), tariffs, bills with their lines, payments, reminders and records of readings you submitted to a supplier. **Meter photos are not uploaded in this version**: they stay on the phone.

Nothing is sent before you sign in and turn synchronization on. Synchronization is used only to keep your data on your phones; the data is not read for any other purpose, not sold and not shared for advertising. Turning synchronization off or signing out stops sending; it does not delete what is already on the server. To delete it, delete the account (below).

**Who handles it.** The code email is sent by [Brevo](https://www.brevo.com) (the email address and the code; EU). Sign-in with Google goes through Google (Google sees that you sign in to this app). The server runs at a hosting provider in Germany (netcup). Unreadable (encrypted) daily backups of the server database are kept at [Cloudflare](https://www.cloudflare.com) R2 (EU): 7 daily, 4 weekly and 6 monthly copies, so deleted data disappears from backups within 6 months. Errors of the server go to Sentry (EU) without your email address or data. The server also keeps ordinary technical logs (time, address of the request, result and IP address, no request contents) for a short time to run and protect the service. Data is sent over HTTPS only.

## Data sent to the developer

**Crash reports.** When the app crashes or hits an error, it sends a report to [Sentry](https://sentry.io) (servers in the EU, Germany): the error and where in the code it happened, the app version, the phone model, Android version, screen size, a list of recent app actions such as screens opened, and a random installation ID that the crash reporting library creates on first launch. The ID only tells reports from one installation apart (for example, to see how many phones hit the same error); it is not linked to your name, account or any other ID, and reinstalling the app creates a new one. Reports contain no meter readings, photos, amounts, addresses, names or other content you entered. You can turn crash reports off in **More → Send crash reports**.

**Recognition samples, if you allow it.** After you save your first reading taken from a photo, the app asks whether it may keep recognition samples and send them to the developer. A sample is the cropped part of the photo that shows the meter's digits, the value you saved, what the app recognized, the meter type (for example cold water), its number of digits and the day it was taken. It contains no address, meter serial number, account number, name, location or other part of the photo. If you agree, samples are sent by themselves, over Wi-Fi only, to a separate project at [Sentry](https://sentry.io) (servers in the EU, Germany) that is used only for this. They carry a random ID made only for samples, so that all samples from your phone can be deleted together; it is not the crash reports ID and is not linked to you. Samples are used only to measure and improve reading recognition, including training a recognition model. You can stop sending in **More → Backup → Send samples automatically**; turning it off, turning off **Keep scanned digits** or tapping **Delete samples** also asks for the samples already sent to be deleted, which the developer does within 7 days. Samples are copied from Sentry to the developer's storage for training and are kept until you ask for their deletion this way or the recognition work ends.

**Feedback you send.** When you use **More → Send feedback**, your message, the contact you optionally enter, the photo you optionally attach, the app version and the phone model are sent to Sentry. With crash reports turned off, feedback opens in the share menu instead and goes to the app you pick.

**Usage numbers (only if you agree).** When you first reach the main screens, the app asks whether it may send anonymous usage numbers: **Help** or **No, thanks**. You can change the answer at any time in **More → Help improve the app**. Only if you agree, the app sends them to Sentry together with crash reports, so they stop when crash reports are turned off. They are counts and times with a few fixed categories: one mark per day the app is used; a meter added and its type (for example cold water); the scanner opened from the camera or the gallery, how it ended (photo taken, typed instead, closed), which recognizer was set and how many seconds it took; a reading saved, how it was entered (typed, recognized, or recognized and corrected), the meter type and how many seconds entering took; a bill opened or shared and in which format; the recognition models downloaded, and whether it worked; a backup made or restored; a reminder turned on or off and its kind, whether Android allowed notifications, and a notification opened (from its text or a button). Never the readings themselves, amounts, photos, addresses, names, notes or the text of a notification. Every number carries a random ID created when you agree, so that the steps of one phone can be followed; it is not the crash-report installation ID and is not linked to your name or anything else. Turning the switch off deletes it, and agreeing again makes a new one.

**Design test (only if you agreed to usage numbers).** While the developer compares the classic and the new design, testers use each one for a period and then keep the one they prefer. The design switches on the phone; joining the test sends nothing. If you agreed to usage numbers above, the app also sends which design is on and why (scheduled or picked by you), the test period and day, design switches, the 1–5 scores you give and the design you keep. These carry a random tester ID created for the test, so that both designs can be compared for the same person; it is not linked to the crash-report installation ID, the usage-numbers ID, your name or anything else. The app reads whether the test is running from a small file on the project's GitHub Pages site (`deadbyback.github.io`); that request contains nothing about you.

**Recognition models (only if you turn on the experimental recognizer).** The experimental recognizer in **More → Experimental text recognition** needs model files that are not part of the app. When you turn it on and confirm, the app downloads them from [Hugging Face](https://huggingface.co) (`huggingface.co`, repository `sheoth/apparens-ocr-models`). The request asks only for the files; it contains nothing about you or your data, but the server sees your IP address and which files you download. You can update or delete the models in **More → Recognition models**.

**Update checks.** Builds installed from GitHub ask the GitHub Releases page once a day whether a new version exists. The request contains no information about you or your data. You can turn it off in **More → Check for updates**.

Like any internet request, these reach the server together with your IP address. The developer has turned off storing IP addresses in Sentry.

Crash reports, feedback, usage numbers and design-test numbers are kept for up to 90 days, used only to fix bugs and improve the app, and never sold or shared with third parties for advertising. The app has no ads and no advertising or tracking analytics; the usage numbers above are the only usage statistics, and only with your consent.

## Permissions

- **Camera** — to photograph meters. Optional: readings can be typed in.
- **Notifications** — reminders to submit readings and pay bills.
- **Location** (optional) — asked only when you tap **Find on the map**, to open the map at your position. Without it you move the map by hand or type the address.
- **Internet** — crash reports, feedback, usage numbers and recognition samples if you allow them, sign-in and synchronization if you use them, update checks and the map described above.

## Deleting your data

Uninstalling the app deletes everything stored on the phone. You can also erase it without uninstalling in **More → Backup → Erase all data**: this resets the app on this phone only and does not touch data on the server.

**Account and data on the server.** In **More → Account and sync → Delete account** you can delete the account yourself: the app sends a code to your email address, and after you enter it the server deletes at once your email address, the list of phones and all synchronized data (properties you own are deleted with everything in them). What is on this phone and bills you already shared stay. Copies in encrypted backups expire within 6 months. You can also ask by email from the address of your account: write to <hello@apparens.pp.ua>, we reply and delete within 7 days. More details: <https://apparens.pp.ua/delete-account/>.

Recognition samples you sent are deleted when you turn sending off or delete the samples in **More → Backup**, as described above. To have crash reports, feedback, usage numbers or design-test numbers deleted, open an issue at <https://github.com/deadbyback/pay-rent/issues> or write to the contact in the Google Play listing.

## Children

The app is not intended for children under 13.

## Changes

Changes to this policy are published in this file. The date at the top shows the latest version.

---

# Apparens — Політика конфіденційності (коротко)

Apparens зберігає житло, лічильники, показники, фото, тарифи й рахунки на вашому телефоні. Обліковий запис не обов'язковий. Якщо ви самі увійдете в обліковий запис і ввімкнете синхронізацію, на наш сервер у Німеччині (ЄС) підуть ваш e-mail, список телефонів і синхронізовані дані (житло, лічильники, показники, тарифи, рахунки, оплати, нагадування); фото лічильників на сервер не надсилаються. Без цього нічого з переліченого не вивантажується. Дані також залишають телефон, коли ви самі ділитеся рахунком (PDF чи зображення) або резервною копією.

Розробнику надсилаються лише:

- **обліковий запис і синхронізація, лише якщо ви увійшли й ввімкнули її**: код входу надсилає Brevo (ЄС), вхід через Google іде через Google, зашифровані резервні копії бази зберігаються в Cloudflare R2 (ЄС) до 6 місяців. Видалити обліковий запис можна самому в **Ще → Обліковий запис і синхронізація → Видалити обліковий запис** (код підтвердження приходить на e-mail) або листом на hello@apparens.pp.ua: з сервера дані зникають одразу, із резервних копій до 6 місяців;
- **звіти про збої** до Sentry (сервери в ЄС): помилка, версія застосунку, модель телефону, версія Android і випадковий ідентифікатор встановлення, без ваших показників, фото й сум. Вимикається в **Ще → Надсилати звіти про збої**;
- **відгуки**, які ви надсилаєте самі: текст, контакт і фото за бажанням;
- **зразки для розпізнавання**, якщо ви дозволили: вирізана частина фото лише з цифрами лічильника, збережене значення, те, що розпізнав застосунок, і тип лічильника, без адреси, номера лічильника й інших даних про вас. Надсилаються самі, лише через Wi-Fi, до окремого проєкту Sentry (ЄС). Вимкнути надсилання й видалити вже надіслані зразки можна в **Ще → Резервна копія**;
- **анонімні цифри використання, лише за вашою згодою**: лічильники й час із кількома фіксованими категоріями: день, коли застосунок використовували; додавання лічильника та його тип; відкриття сканера (з камери чи галереї), чим закінчилося (знімок, введено вручну, закрито) і скільки секунд тривало; збережений показник, як його введено (вручну, розпізнано, розпізнано й виправлено), тип лічильника й скільки секунд займало введення; відкриття й надсилання рахунку та формат; завантаження моделей розпізнавання й чи вдалося; створення чи відновлення резервної копії; вмикання й вимикання нагадувань, чи дозволив Android сповіщення, і відкриття сповіщення (з тексту чи кнопки). Ніколи самі показники, суми, фото, адреси, імена, нотатки чи текст сповіщень. Усі цифри мають випадковий ідентифікатор, який створюється, коли ви погоджуєтесь; він не пов’язаний з ідентифікатором звітів про збої й не пов’язаний з вами. Працює лише разом зі звітами про збої, вимикається в **Ще → Допомогти покращити застосунок**; вимкнення видаляє ідентифікатор;
- **тест дизайну, лише якщо ви погодилися на цифри використання**: який дизайн увімкнено, перемикання, ваші оцінки 1–5 і обраний дизайн, з випадковим ідентифікатором тестера, без показників, сум, фото й адрес;
- **перевірка оновлень** у збірках із GitHub: раз на добу, без жодних даних про вас.
- **моделі розпізнавання**, лише якщо ви ввімкнули експериментальне розпізнавання: застосунок завантажує файли моделей із Hugging Face (`huggingface.co`). Запит не містить нічого про вас, але сервер бачить вашу IP-адресу. Оновити чи видалити моделі можна в **Ще → Моделі розпізнавання**;

**Пошук адреси на мапі** працює лише після натискання «Знайти на мапі»: мапа завантажується з OpenStreetMap, місцезнаходження зчитується один раз (якщо ви дозволили), а координати обраної точки йдуть лише до вбудованого геокодера телефона (зазвичай Google), щоб визначити адресу. Координати не зберігаються, на телефоні лишаються тільки адреса й область.

Реклами й рекламної аналітики немає; цифри використання та тесту дизайну надсилаються лише за згодою. Щоб видалити надіслані звіти чи відгуки, створіть issue на <https://github.com/deadbyback/pay-rent/issues>.
