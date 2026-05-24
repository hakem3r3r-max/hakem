import time
import hmac
import hashlib
import json
import urllib.request
import urllib.error

# 1. ضع مفاتيح الشبكة التجريبية لبينانس هنا داخل علامات الاقتباس
API_KEY = 'gKEA80XRFvttUX8qwWyIweXjyfLOgfMpGfkq7Fco6wd7hbYxLuKCdw2n7nOUKzmB'
SECRET_KEY = 'ZqCkhnh28Bvv7QDRTPz9eAXNdNgOcg35QqBzUpJ1Y6xYiiTU8SILn4FfPMSp3XtG'

# إعدادات الاستراتيجية الخاصة بك
ARBI_THRESHOLD = 0.005  # نسبة التغير المطلوبة (0.5%)
SYMBOL = "BTCUSDT"
TRADE_QTY = 0.0005     # كمية البيتكوين المتداولة في كل صفقة

# مسار أوامر بينانس التجريبية
BASE_URL = 'https://binance.vision'

# خادم جلب السعر البديل والمفتوح
PRICE_URL = "https://kucoin.com"

# دالة إرسال أوامر الشراء والبيع لبينانس عبر مكتبة النظام المعزولة
def send_order(symbol, side, quantity):
    endpoint = '/v3/order'
    timestamp = int(time.time() * 1000)
    
    params = f"symbol={symbol}&side={side}&type=MARKET&quantity={quantity}&timestamp={timestamp}"
    
    clean_secret = SECRET_KEY.strip()
    signature = hmac.new(clean_secret.encode('utf-8'), params.encode('utf-8'), hashlib.sha256).hexdigest()
    url = f"{BASE_URL}{endpoint}?{params}&signature={signature}"
    
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
        'X-MBX-APIKEY': API_KEY.strip()
    }
    
    try:
        req = urllib.request.Request(url, headers=headers, method='POST')
        with urllib.request.urlopen(req, timeout=10) as response:
            data = json.loads(response.read().decode('utf-8'))
            print(f"✅ SUCCESS: {side} order executed! Order ID: {data['orderId']}")
            return True
    except Exception as e:
        print(f"❌ ERROR SENDING ORDER: {e}")
        return False

# دالة جلب سعر البيتكوين المضمونة والمحمية من حظر جدار الحماية
def get_current_price():
    headers = {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'}
    try:
        req = urllib.request.Request(PRICE_URL, headers=headers)
        with urllib.request.urlopen(req, timeout=10) as response:
            res_data = json.loads(response.read().decode('utf-8'))
            if res_data.get('code') == '200000':
                return float(res_data['data']['price'])
    except Exception as e:
        print(f"⚠️ خطأ جدار الحماية في النظام: {e}")
    return None

def main():
    print("="*55)
    print("🚀 تم تشغيل الروبوت المباشر لتنفيذ الاستراتيجية...")
    print(f"🎯 يراقب عملة: {SYMBOL} | شرط الحركة: {ARBI_THRESHOLD * 100}%")
    print("="*55)
    
    # جلب السعر الابتدائي لبدء المقارنة
    price_before = get_current_price()
    if not price_before:
        print("❌ تعذر بدء البوت، جدار حماية جهازك يحظر الاتصال الخارجي للبايثون.")
        return
        
    print(f"📊 السعر الأولي الحالي للبيتكوين: ${price_before:,}")
    print("⏳ الروبوت يعمل الآن ويراقب التغيرات كل دقيقة...")

    while True:
        try:
            # انتظر دقيقة كاملة قبل الفحص التالي (60 ثانية)
            time.sleep(60)
            
            price_after = get_current_price()
            if not price_after:
                continue
                
            # حساب نسبة التغير بين السعر السابق والحالي
            change = abs(price_after - price_before) / price_before
            print(f"⏰ فحص دوري - السعر السابق: ${price_before:,} | الحالي: ${price_after:,} | التغير: {change*100:.3f}%")
            
            # تحقق من الشرط الخاص بك (ARBI_THRESHOLD)
            if change >= ARBI_THRESHOLD:
                direction = "UP" if price_after > price_before else "DOWN"
                print(f"🚨 تحقق الشرط! حركة قوية باتجاه {direction} بنسبة {change*100:.2f}%")
                
                # تنفيذ صفقة الشراء المباشرة بناءً على شروط استراتيجيتك
                print("🛒 جاري الشراء فوراً...")
                if send_order(SYMBOL, 'BUY', TRADE_QTY):
                    
                    # انتظر 3 ثوانٍ قبل البيع وإغلاق الصفقة
                    time.sleep(3)
                    
                    print("💰 جاري البيع لإغلاق الصفقة...")
                    send_order(SYMBOL, 'SELL', TRADE_QTY)
            
            # تحديث السعر القديم ليصبح هو السعر الحالي للفحص القادم
            price_before = price_after
            
        except KeyboardInterrupt:
            print("\n🛑 تم إيقاف الروبوت بواسطة المستخدم.")
            break
        except Exception as e:
            print(f"⚠️ حدث خطأ في الحلقة الرئيسية: {e}")
            time.sleep(5)

if __name__ == "__main__":
    main()
