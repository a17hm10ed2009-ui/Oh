import phonenumbers
from phonenumbers import carrier, geocoder, timezone
import requests
from bs4 import BeautifulSoup
import json

def analyze_phone_number(phone_number):
    print(f"\n--- تحليل الرقم: {phone_number} ---")
    
    # 1. التحقق من صحة الرقم واستخراج البيانات الأساسية
    try:
        parsed_number = phonenumbers.parse(phone_number, None)
        
        if not phonenumbers.is_valid_number(parsed_number):
            print("❌ الرقم غير صالح.")
            return

        # استخراج المعلومات الأساسية
        region = geocoder.description_for_number(parsed_number, 'ar')
        country = geocoder.country_name_for_number(parsed_number, 'ar')
        operator = carrier.name_for_number(parsed_number, 'ar')
        time_zones = timezone.time_zones_for_number(parsed_number)
        
        print(f"✅ الحالة: رقم صالح")
        print(f"🌍 الدولة: {country}")
        print(f"📍 المنطقة/المدينة التقريبية: {region}")
        print(f"📡 مشغل الشبكة: {operator}")
        print(f"⏰ المنطقة الزمنية: {time_zones}")

    except Exception as e:
        print(f"حدث خطأ أثناء تحليل الرقم الأساسي: {e}")
        return

    # 2. التحقق من وجود الرقم على واتساب وتيليجرام
    # ملاحظة: هذه طريقة غير رسمية تعتمد على تنسيق الرقم
    whatsapp_format = f"{parsed_number.country_code}{phonenumbers.national_significant_number(parsed_number)}"
    print(f"\n📱 تنسيق واتساب/تيليجرام: {whatsapp_format}")
    
    # يمكنك محاولة فتح رابط واتساب للتحقق (غير مباشر)
    # wa_link = f"https://wa.me/{whatsapp_format}"
    # print(f"رابط واتساب المباشر: {wa_link}")

    # 3. البحث عن الاسم في Truecaller (محاكاة بسيطة عبر الويب)
    # ملاحظة: Truecaller لا يوفر API عام مجاني سهل الاستخدام، لذا نستخدم بحث ويب بسيط
    print("\n🔍 جاري البحث عن الاسم المسجل...")
    
    # سنستخدم خدمة خارجية مجانية للبحث عن الاسم المرتبط بالرقم
    # هنا نستخدم خدمة مثل "Truecaller API" أو نبحث في جوجل
    # للتبسيط، سنبحث في جوجل عن الرقم
    
    search_query = f"{phone_number} name lookup"
    url = f"https://www.google.com/search?q={search_query}"
    
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
    }
    
    try:
        response = requests.get(url, headers=headers)
        soup = BeautifulSoup(response.text, 'html.parser')
        
        # استخراج بعض النتائج الأولى (قد تتغير حسب تحديث جوجل)
        results = []
        for link in soup.find_all('a', href=True):
            if 'truecaller' in link['href'] or 'name' in link.text.lower():
                results.append(link.text)
        
        if results:
            print(f"📝 نتائج بحث أولية عن الاسم: {results[:3]}")
        else:
            print("لم يتم العثور على نتائج واضحة في البحث السريع.")
            
    except Exception as e:
        print(f"خطأ في البحث عن الاسم: {e}")

    # 4. معلومات إضافية: نوع الخط (ثابت أم متنقل)
    number_type = phonenumbers.number_type(parsed_number)
    type_name = "غير معروف"
    if number_type == phonenumbers.NumberType.MOBILE:
        type_name = "متنقل (Mobile)"
    elif number_type == phonenumbers.NumberType.FIXED_LINE:
        type_name = "خط ثابت (Fixed Line)"
    
    print(f"\n📞 نوع الخط: {type_name}")

if __name__ == "__main__":
    # أدخل الرقم هنا مع رمز الدولة (مثال: السعودية +966)
    # مثال: "+966501234567"
    phone = input("أدخل رقم الهاتف مع رمز الدولة (مثال: +966501234567): ")
    analyze_phone_number(phone)
number = input("اكتب الرقم مع رمز الدولة (مثال +2010...): ")
analyze_phone_number(number)
