# Cadence’te yorum bildirimleri için Knock ve Novu

Her iki serviste de Cadence sunucusu tek bir kullanıcıya bildirim gönderebilir. [Knock](https://docs.knock.app/send-notifications/triggering-workflows/api) alıcıları `recipients` alanından, [Novu](https://docs.novu.co/platform/workflow/trigger-workflow) ise `to` alanından alır. Alıcıyı seçmek için Cadence’in kurs ve yorum kayıtlarını kullanmayı öneriyorum.

| Kaydedilen işlem | Tek alıcı | Deneme için önerilen hedef |
| --- | --- | --- |
| Öğrenci yorum yazar | İlgili kursun eğitmeni | Öğrencinin yeni yorumu |
| Aynı kursun eğitmeni yorumu yanıtlar | İlk yorumu yazan öğrenci | Aynı konuşmadaki yeni yanıt |

Bağlantı hedefi ve okunma kuralı henüz açık ürün kararları. Denemede dersin adresi ve mesajın kimliği kullanılabilir. Örneğin `#comment-42` ile biten bir bağlantıyı desteklemek için Cadence’in yorumlar yüklendikten sonra ilgili konuşmayı açıp 42 numaralı mesaja kaydırması gerekir.

## Knock

Sunucu, [`knock.workflows.trigger` çağrısında](https://docs.knock.app/send-notifications/triggering-workflows/api) yazarı `actor`, alıcıyı `recipients: [recipientId]`, hedef bağlantıyı ise `data` içinde gönderebilir. Uygulama içi bildirim şablonunda [Action URL](https://docs.knock.app/integrations/in-app/feeds) alanını bu bağlantıya bağlayın.

[`@knocklabs/react` kurulumu](https://docs.knock.app/in-app-ui/react/feed) için genel API anahtarı ve bildirim kanalının kimliği gerekir. `KnockProvider` ile `KnockFeedProvider` içine zil ve açılır liste bileşenlerini yerleştirin. [Varsayılan sayaç](https://docs.knock.app/integrations/in-app/feeds) görülmeyenleri sayar. Liste açılınca sayaç sıfırlanabilir. Bir bildirime tıklamak ise o bildirimi okundu olarak işaretler.

[Gelişmiş güvenlik modunu](https://docs.knock.app/in-app-ui/security-and-authentication) açın. Cadence sunucusunun oturumdaki kullanıcı için imzaladığı JWT’yi `KnockProvider` bileşenine `userToken` olarak verin. Bu mod kapalıyken genel anahtara sahip biri başka bir kullanıcı adına işlem yapabilir.

## Novu

Sunucu [`POST /v1/events/trigger`](https://docs.novu.co/platform/workflow/trigger-workflow) isteğinde iş akışını `name`, alıcıyı `to: [{ subscriberId: recipientId }]`, yorum bilgilerini `payload` ile belirtir. Uygulama içi adımda hedefi `redirect.url` alanına yerleştirin. [`routerPush`](https://docs.novu.co/platform/inbox/advanced-customization/notification-click-behavior) bu adresi Cadence’in yönlendiricisine iletir.

[`@novu/react` içindeki `Inbox`](https://docs.novu.co/platform/inbox) zili ve listeyi birlikte sunar. Zil okunmamış bildirimleri sayar. Bileşen, okundu işaretlerini sunucuyla eşitler.

[`Inbox` kurulumu](https://docs.novu.co/platform/inbox/setup-inbox) için `applicationIdentifier` ve `tokenEndpoint` belirtin. [Bu uç nokta](https://docs.novu.co/platform/sdks/authenticate-subscribers) kullanıcı kimliğini doğrulanmış Cadence oturumundan alır ve Novu’dan o kullanıcı için süreli bir belirteç ister. Geliştirme ortamında da imzalı belirteçleri zorunlu kılabilirsiniz.

## İki servis için ortak deneme önerisi

Bir eğitmen ve iki öğrenciyle aynı derste ayrı oturumlar açın. İlk öğrenci yorum yazsın, eğitmen yanıtlasın. Her adımda yalnızca beklenen alıcının bir bildirim aldığını doğrulayın. İkinci öğrencinin kutusu boş kalmalı. Listeyi açınca ve tek bir bildirimi seçince sayacın nasıl değiştiğini ayrı ayrı gözlemleyin. Sayfayı yenileyince durumun korunup korunmadığına bakın. Her servis için ilk başarılı denemeye kadar geçen süreyi ve gereken özel React/TypeScript kodunu karşılaştırın.

Bu karşılaştırma ürün belgelerine dayanıyor. Henüz bir sağlayıcı seçilmedi ve canlı deneme yapılmadı.
