# Cadence sekmesi kapalıyken kimler bildirim alabilir?

Web Push, yalnızca ilgili cihazda izin vermiş ve tarayıcıda geçerli bir aboneliği olan kullanıcıya ulaşabilir. Bilgisayardaki izin telefona taşınmaz. Cihaz çevrimdışıyken mesajın geçerlilik süresi dolabilir. [Google’ın abonelik rehberi](https://web.dev/articles/push-notifications-subscribing-a-user?hl=en) ve [teslim koşulları](https://web.dev/articles/push-notifications-overview)

| Ortam | Sekme kapalıyken erişim koşulları |
| --- | --- |
| iPhone ve iPad | iOS ve iPadOS 16.4’ten itibaren kullanıcı Cadence’i **Ana Ekran’a web uygulaması olarak** eklemeli, simgeden açmalı ve uygulama içindeki bir düğmeye dokunarak izin vermeli. Sadece tarayıcıdan siteyi ziyaret edenlere ulaşılamaz. [WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) · [Apple’ın kurulum adımları](https://support.apple.com/tr-tr/guide/iphone/iphea86e5236/ios) |
| Android’de Chrome | Kullanıcı siteye doğrudan izin verebilir. Ana ekrana kurulum gerekmez. Mesaj geldiğinde Android tarayıcıyı uyandırabilir. Gizli modda bildirim alınmaz. [Chrome Yardım](https://support.google.com/chrome/answer/3220216?co=GENIE.Platform%3DAndroid&hl=tr) · [Google’ın arka plan açıklaması](https://web.dev/articles/push-notifications-faq) |
| Masaüstü | Chrome, Edge ve Firefox’ta siteyi kurmadan, tarayıcı çalışırken sekme kapalı olsa da bildirim alınabilir. Tarayıcıdan tamamen çıkılırsa teslim platforma göre değişir. Mac’te Safari 16.1 ve macOS Ventura’dan itibaren Safari çalışmıyorken de bildirim alınabilir. [Microsoft](https://learn.microsoft.com/en-us/aspnet/core/blazor/progressive-web-app/push-notifications?view=aspnetcore-10.0) · [Mozilla](https://support.mozilla.org/en-US/kb/push-notifications-firefox) · [WebKit](https://webkit.org/blog/12945/meet-web-push/) · [Safari sürümü](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) |

## Teknik koşullar

Klasik Web Push akışında site HTTPS üzerinden çalışır. Kullanıcı “Bildirimleri aç” gibi bir düğmeye bastığında izin istenir. Sunucu, tarayıcının oluşturduğu aboneliğe mesaj gönderir. Tarayıcı gerektiğinde kayıtlı servis çalışanını (`service worker`) başlatır ve bu kod sistem bildirimini gösterir. [MDN izin ve abonelik](https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe) · [MDN Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)

Apple’ın Declarative Web Push desteği, iOS ve iPadOS 18.4 ile Mac’te Safari 18.5’ten itibaren servis çalışanı olmadan da bildirim gösterebilir. iPhone ve iPad’de Ana Ekran koşulu sürer. [WebKit 18.4](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/) · [WebKit 18.5](https://webkit.org/blog/16923/webkit-features-in-safari-18-5/)

## İzin reddedilirse v1 nasıl etkilenir?

İzin reddedilmişse (`denied`) veya kullanıcı henüz karar vermemişse (`default`) site sistem bildirimi gösteremez. Bu izin sayfa dışındaki bildirimleri kapsar. [MDN izin durumları](https://developer.mozilla.org/en-US/docs/Web/API/Notification/permission_static) · [MDN Notifications API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API)

**İzin reddi, planlanan uygulama içi bildirimleri engellemez.** İlk sürümde öğrenci derse yorum yaptığında kursun eğitmenine, eğitmen yanıtladığında ise öğrenciye Cadence içinde bildirim gösterilmesi hedefleniyor. Her ikisi de Cadence’e döndüğünde bildirimlerini görebilecek. Bu akış tarayıcı izni, kurulum veya Web Push aboneliği gerektirmez. Sekme kapalıyken cihazda uyarı göstermez.

Bu not tarayıcı üreticilerinin belgelerine dayanıyor. Gerçek cihazlarda teslim deneyi yapılmadı.
