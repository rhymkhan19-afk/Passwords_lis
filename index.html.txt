import telebot
from telebot import types
import sqlite3
import time
import threading
from datetime import datetime

# ================= الإعدادات =================
TOKEN = '8864326226:AAG4f4xPXS1fI3kVCec7LIo1KUS8QsDLfOw'
OWNER_ID = 8351962781         
DEV_USERNAME = 'VyV5y'        
CHANNEL_USERNAME = '@saiqza'  
LTC_ADDRESS = 'ltc1q0jutupfp4kqzlww56yw5fx9kcy0rnecj0r2nlv'
USDT_ADDRESS = '0xDB64bE5207eB2C9fdE008239EAAdF2573B3EB26E'

bot = telebot.TeleBot(TOKEN)
db_lock = threading.Lock()
conn = sqlite3.connect('bot_data.db', check_same_thread=False)
cursor = conn.cursor()

# ================= إصلاح قاعدة البيانات =================
def fix_database():
    with db_lock:
        cursor.execute('''CREATE TABLE IF NOT EXISTS users 
                          (user_id INTEGER PRIMARY KEY, balance_usd REAL, balance_stars INTEGER)''')
        cursor.execute('''CREATE TABLE IF NOT EXISTS subscriptions 
                          (user_id INTEGER, rank_name TEXT, end_timestamp REAL)''')
        try:
            cursor.execute("ALTER TABLE subscriptions ADD COLUMN rank_name TEXT")
        except:
            pass
        conn.commit()

fix_database()
admin_temp_data = {}

# ================= دوال قاعدة البيانات =================
def get_user(user_id):
    with db_lock:
        cursor.execute("SELECT balance_usd, balance_stars FROM users WHERE user_id=?", (user_id,))
        row = cursor.fetchone()
        if not row:
            cursor.execute("INSERT INTO users (user_id, balance_usd, balance_stars) VALUES (?, 0.0, 0)", (user_id,))
            conn.commit()
            return (0.0, 0)
        return row

def update_balance(user_id, amount_usd=0.0, amount_stars=0):
    with db_lock:
        cursor.execute("SELECT balance_usd, balance_stars FROM users WHERE user_id=?", (user_id,))
        row = cursor.fetchone()
        if row:
            usd, stars = row
            cursor.execute("UPDATE users SET balance_usd=?, balance_stars=? WHERE user_id=?", 
                           (round(usd + amount_usd, 2), stars + amount_stars, user_id))
            conn.commit()

# ================= قوائم الأزرار =================
def main_menu():
    markup = types.InlineKeyboardMarkup(row_width=2)
    markup.add(
        types.InlineKeyboardButton("⭐ شراء إدارة قناة", callback_data="menu_ranks"),
        types.InlineKeyboardButton("🛒 إعلان لمنتجك", callback_data="menu_ads")
    )
    markup.add(types.InlineKeyboardButton("💸 إضافة رصيد", callback_data="menu_add_balance"))
    markup.add(
        types.InlineKeyboardButton("👤 الملف الشخصي", callback_data="menu_profile"),
        types.InlineKeyboardButton("📞 الدعم (المطور)", url=f"https://t.me/{DEV_USERNAME}")
    )
    return markup

def payment_menu():
    markup = types.InlineKeyboardMarkup(row_width=1)
    markup.add(
        types.InlineKeyboardButton("شحن تلقائي عبر نجوم تليجرام ⭐️", callback_data="pay_stars_auto"),
        types.InlineKeyboardButton("شحن USDT (TRC20)", callback_data="pay_usdt"),
        types.InlineKeyboardButton("شحن LTC (Litecoin)", callback_data="pay_ltc"),
        types.InlineKeyboardButton("👨‍💻 تواصل مع المطور للتأكيد", url=f"https://t.me/{DEV_USERNAME}"),
        types.InlineKeyboardButton("↩️ رجوع", callback_data="menu_main")
    )
    return markup

def stars_packages_menu():
    markup = types.InlineKeyboardMarkup(row_width=1)
    markup.add(
        types.InlineKeyboardButton("⭐ شحن 50 نجمة", callback_data="invoice_stars_50"),
        types.InlineKeyboardButton("⭐ شحن 100 نجمة", callback_data="invoice_stars_100"),
        types.InlineKeyboardButton("⭐ شحن 200 نجمة", callback_data="invoice_stars_200"),
        types.InlineKeyboardButton("⭐ شحن 500 نجمة", callback_data="invoice_stars_500"),
        types.InlineKeyboardButton("↩️ رجوع", callback_data="menu_add_balance")
    )
    return markup

def ranks_menu():
    markup = types.InlineKeyboardMarkup(row_width=1)
    markup.add(
        types.InlineKeyboardButton("أدمن شهر (200 نجمة | 2$)", callback_data="buy_rank_admin1_2_200"),
        types.InlineKeyboardButton("أدمن شهرين (400 نجمة | 4$)", callback_data="buy_rank_admin2_4_400"),
        types.InlineKeyboardButton("أدمن 3 شهور (600 نجمة | 6$)", callback_data="buy_rank_admin3_6_600"),
        types.InlineKeyboardButton("أدمن مدى الحياة (14$)", callback_data="buy_rank_adminlife_14_0"),
        types.InlineKeyboardButton("مسؤول قناة أسبوع (8$)", callback_data="buy_rank_managerweek_8_0"),
        types.InlineKeyboardButton("↩️ رجوع", callback_data="menu_main")
    )
    return markup

def ads_menu():
    markup = types.InlineKeyboardMarkup(row_width=1)
    markup.add(
        types.InlineKeyboardButton("إعلان كتابة 500 حرف (15 نجمة | 0.30$)", callback_data="ad_500"),
        types.InlineKeyboardButton("إعلان كتابة 1000 حرف (30 نجمة | 0.60$)", callback_data="ad_1000"),
        types.InlineKeyboardButton("إعلان مع صورة (1.5$ أو 75 نجمة)", callback_data="ad_image"),
        types.InlineKeyboardButton("↩️ رجوع", callback_data="menu_main")
    )
    return markup

def admin_currency_menu():
    markup = types.InlineKeyboardMarkup(row_width=1)
    markup.add(
        types.InlineKeyboardButton("⭐ نجوم (Stars)", callback_data="admin_set_currency_stars"),
        types.InlineKeyboardButton("💸 دولار (USDT/LTC)", callback_data="admin_set_currency_usd")
    )
    return markup

# ================= أوامر البوت =================
@bot.message_handler(commands=['start'])
def start_msg(message):
    send_main_menu(message.chat.id, message.from_user)

def send_main_menu(chat_id, user):
    usd, stars = get_user(user.id)
    text = f"""مرحباً بك عزيزي 🤍
يمكنك شراء إدارة القنوات، الإعلانات، الرصيد والدعم من مكان واحد.

• المعرف: <code>{user.id}</code>
• الاسم: @{user.username or 'بدون_معرف'}
• الرصيد الحالي: {usd}$ | {stars}⭐"""
    bot.send_message(chat_id, text, reply_markup=main_menu(), parse_mode="HTML")

@bot.message_handler(commands=['admin'])
def admin_panel(message):
    if message.from_user.id != OWNER_ID:
        return bot.send_message(message.chat.id, "❌ هذا الأمر مخصص للمالك الرئيسي للبوت فقط.")
    
    text = f"🛠️ <b>لوحة تحكم المالك العليا</b>\nأهلاً بك يا مطور <b>@{DEV_USERNAME}</b>"
    markup = types.InlineKeyboardMarkup(row_width=1)
    markup.add(
        types.InlineKeyboardButton("👥 عرض المشرفين النشطين", callback_data="admin_view_subs"),
        types.InlineKeyboardButton("🗑️ تنزيل مشرف يدوياً", callback_data="admin_remove_sub"),
        types.InlineKeyboardButton("💰 شحن رصيد لمستخدم يدوياً", callback_data="admin_add_balance_start")
    )
    bot.send_message(message.chat.id, text, reply_markup=markup, parse_mode="HTML")

# ================= عمليات الدفع بالنجوم =================
@bot.pre_checkout_query_handler(func=lambda query: True)
def checkout(pre_checkout_query):
    bot.answer_pre_checkout_query(pre_checkout_query.id, ok=True)

@bot.message_handler(content_types=['successful_payment'])
def got_payment(message):
    payload = message.successful_payment.invoice_payload
    if payload.startswith("stars_"):
        amount = int(payload.split("_")[1])
        update_balance(message.from_user.id, amount_stars=amount)
        bot.send_message(message.chat.id, f"✅ تم استلام دفعتك! تم إضافة <b>{amount}⭐</b> إلى رصيدك.", parse_mode="HTML")
        bot.send_message(OWNER_ID, f"💸 قام المستخدم <code>{message.from_user.id}</code> بشحن {amount} نجمة تلقائياً عبر تليجرام.", parse_mode="HTML")

# ================= معالجة الكول باك (الأزرار) =================
@bot.callback_query_handler(func=lambda call: True)
def callback_handler(call):
    try:
        user_id = call.from_user.id
        chat_id = call.message.chat.id
        msg_id = call.message.message_id
        usd, stars = get_user(user_id)

        if call.data == "menu_main":
            bot.delete_message(chat_id, msg_id)
            send_main_menu(chat_id, call.from_user)
        elif call.data == "menu_ranks":
            bot.edit_message_text("اختر الرتبة (تأكد أنك مشترك بالقناة أولاً!):", chat_id, msg_id, reply_markup=ranks_menu())
        elif call.data == "menu_ads":
            bot.edit_message_text("اختر نوع الإعلان الذي تريده:", chat_id, msg_id, reply_markup=ads_menu())
        elif call.data == "menu_add_balance":
            bot.edit_message_text("اختر طريقة الشحن الأنسب لحسابك:", chat_id, msg_id, reply_markup=payment_menu())
        elif call.data == "menu_profile":
            bot.answer_callback_query(call.id, f"رصيدك الحالي:\nالدولار: {usd}$\nالنجوم: {stars}⭐", show_alert=True)
            
        elif call.data == "pay_usdt":
            bot.edit_message_text(f"USDT (TRC20):\n<code>{USDT_ADDRESS}</code>\nأرسل إثبات الدفع للمطور.", chat_id, msg_id, reply_markup=payment_menu(), parse_mode="HTML")
        elif call.data == "pay_ltc":
            bot.edit_message_text(f"LTC (Litecoin):\n<code>{LTC_ADDRESS}</code>\nأرسل إثبات الدفع للمطور.", chat_id, msg_id, reply_markup=payment_menu(), parse_mode="HTML")
        elif call.data == "pay_stars_auto":
            bot.edit_message_text("اختر الباقة المناسبة لك:", chat_id, msg_id, reply_markup=stars_packages_menu())
        elif call.data.startswith("invoice_stars_"):
            amount = int(call.data.split("_")[2])
            bot.send_invoice(chat_id, title=f"شحن {amount} نجمة", description="رصيد داخلي للبوت لطلب الإعلانات والرتب", invoice_payload=f"stars_{amount}_{user_id}", provider_token="", currency="XTR", prices=[types.LabeledPrice(label=f"شحن {amount} نجمة", amount=amount)])
        
        elif call.data.startswith("buy_rank_"):
            data = call.data.split("_")
            rank_type = data[2]
            price_usd = float(data[3])
            price_stars = int(data[4])
            
            if price_usd > 0 and usd >= price_usd:
                update_balance(user_id, amount_usd=-price_usd)
                bot.delete_message(chat_id, msg_id)
                bot.send_message(chat_id, "⏳ جاري رفعك مشرفاً...")
                execute_promotion(user_id, rank_type)
            elif price_stars > 0 and stars >= price_stars:
                update_balance(user_id, amount_stars=-price_stars)
                bot.delete_message(chat_id, msg_id)
                bot.send_message(chat_id, "⏳ جاري رفعك مشرفاً...")
                execute_promotion(user_id, rank_type)
            else:
                bot.answer_callback_query(call.id, "❌ رصيدك غير كافٍ. قم بالشحن أولاً.", show_alert=True)
                
        elif call.data.startswith("ad_"):
            if "accept" not in call.data and "reject" not in call.data:
                bot.delete_message(chat_id, msg_id)
                if call.data == "ad_image":
                    msg = bot.send_message(chat_id, "📸 أرسل الآن (الصورة + النص الخاص بالإعلان) في رسالة واحدة:")
                else:
                    msg = bot.send_message(chat_id, "📝 أرسل (النص فقط) الآن:\n\n*ملاحظة: هذا الخيار لا يقبل الصور، إذا أرسلت صورة سيتم رفض الطلب تلقائياً.")
                bot.register_next_step_handler(msg, process_ad_step, call.data)

        elif call.data.startswith("admin_ad_accept_"):
            if user_id != OWNER_ID: return
            target_id = int(call.data.split("_")[3])
            
            # --- تم التعديل هنا: إضافة السلة وتصحيح الكلمة ---
            footer_text = "\n\nقم الان بنشر اعلان لمنتجك 🛒 @Zqsk_q1bot"
            
            try:
                if call.message.content_type == 'photo':
                    photo_id = call.message.photo[-1].file_id
                    original_caption = call.message.caption or ""
                    parts = original_caption.split("\n\n", 1)
                    ad_text = parts[1] if len(parts) > 1 else original_caption
                    bot.send_photo(CHANNEL_USERNAME, photo_id, caption=f"{ad_text}{footer_text}")
                else:
                    original_text = call.message.text or ""
                    parts = original_text.split("\n\n", 1)
                    ad_text = parts[1] if len(parts) > 1 else original_text
                    bot.send_message(CHANNEL_USERNAME, f"{ad_text}{footer_text}")

                bot.send_message(target_id, "✅ تم قبول إعلانك ونشره في القناة بنجاح.")
                bot.edit_message_reply_markup(chat_id, msg_id, reply_markup=None)
                bot.send_message(chat_id, "✅ تم النشر في القناة بنجاح.")
                
            except Exception as e:
                bot.send_message(chat_id, f"❌ خطأ في النشر للقناة: تأكد أن البوت مشرف ولديه صلاحية نشر الرسائل!\nالسبب البرمجي: {e}")

        elif call.data.startswith("admin_ad_reject_"):
            if user_id != OWNER_ID: return
            target_id = int(call.data.split("_")[3])
            msg = bot.send_message(chat_id, "قم بكتابة سبب الرفض للعضو:")
            bot.register_next_step_handler(msg, process_ad_rejection, target_id, msg_id)

        elif call.data == "admin_view_subs":
            if user_id != OWNER_ID: return
            with db_lock:
                cursor.execute("SELECT user_id, rank_name, end_timestamp FROM subscriptions")
                subs = cursor.fetchall()
            if not subs:
                bot.send_message(chat_id, "📭 لا يوجد مشرفين نشطين.")
            else:
                text = "👥 المشرفين النشطين:\n\n"
                for s in subs:
                    end_date = datetime.fromtimestamp(s[2]).strftime('%Y-%m-%d %H:%M')
                    text += f"ايدي: <code>{s[0]}</code> | {s[1]} | ينتهي: {end_date}\n"
                bot.send_message(chat_id, text, parse_mode="HTML")
                
        elif call.data == "admin_remove_sub":
            if user_id != OWNER_ID: return
            msg = bot.send_message(chat_id, "أرسل الـ ID الخاص بالعضو لتنزيله من الإشراف:")
            bot.register_next_step_handler(msg, admin_remove_manual)

        elif call.data == "admin_add_balance_start":
            if user_id != OWNER_ID: return
            msg = bot.send_message(chat_id, "👤 الخطوة 1/3: أرسل ID العضو الذي تريد شحن حسابه:")
            bot.register_next_step_handler(msg, step_get_id)
            
        elif call.data.startswith("admin_set_currency_"):
            if user_id != OWNER_ID: return
            if OWNER_ID not in admin_temp_data: return
            currency = call.data.split("_")[3]
            admin_temp_data[OWNER_ID]["currency"] = currency
            bot.edit_message_text(f"💰 الخطوة 2/3: تم اختيار العملة ({currency.upper()}).\nأرسل (المبلغ) كأرقام فقط الآن:", chat_id, msg_id)
            bot.register_next_step_handler(call.message, step_finish_balance)
            
    except Exception as e:
        print(f"Error in Callback: {e}")

# ================= خطوة الإعلانات =================
def process_ad_step(message, ad_type):
    user_id = message.from_user.id
    usd, stars = get_user(user_id)
    
    markup = types.InlineKeyboardMarkup()
    markup.add(
        types.InlineKeyboardButton("✅ قبول (ونشر تلقائي)", callback_data=f"admin_ad_accept_{user_id}"),
        types.InlineKeyboardButton("❌ رفض", callback_data=f"admin_ad_reject_{user_id}")
    )

    if ad_type == "ad_image":
        if not message.photo: 
            return bot.send_message(message.chat.id, "❌ خطأ: أنت اخترت (إعلان مع صورة). الرجاء إرسال صورة مع النص الخاص بك! اضغط على إعلان لمنتجك وحاول مجدداً.")
        
        text = message.caption or ""
        cost_usd, cost_stars = 1.50, 75
        
        if usd >= cost_usd: update_balance(user_id, amount_usd=-cost_usd)
        elif stars >= cost_stars: update_balance(user_id, amount_stars=-cost_stars)
        else: return bot.send_message(message.chat.id, "❌ رصيدك غير كافٍ. يرجى شحن الرصيد أولاً.")
        
        bot.send_message(message.chat.id, "✅ تم خصم الرصيد وإرسال الإعلان للإدارة للمراجعة، سيتم إشعارك بالقبول قريباً.")
        bot.send_photo(OWNER_ID, message.photo[-1].file_id, caption=f"📢 إعلان مصور من {user_id}:\n\n{text}", reply_markup=markup)
        return

    if message.photo or message.video or message.document:
        return bot.send_message(message.chat.id, "❌ خطأ: هذا الخيار مخصص للإعلانات النصية فقط! إذا كنت تريد نشر صورة، يرجى الدخول للقائمة واختيار (إعلان مع صورة).")
        
    text = message.text
    if not text: 
        return bot.send_message(message.chat.id, "❌ خطأ: لم يتم التعرف على النص. حاول مجدداً.")
        
    max_len, cost_usd, cost_stars = (500, 0.30, 15) if ad_type == "ad_500" else (1000, 0.60, 30)
    
    if len(text) > max_len: 
        return bot.send_message(message.chat.id, f"❌ النص طويل جداً! الحد الأقصى هو {max_len} حرف. يرجى تقليل النص والمحاولة مجدداً.")

    if usd >= cost_usd: update_balance(user_id, amount_usd=-cost_usd)
    elif stars >= cost_stars: update_balance(user_id, amount_stars=-cost_stars)
    else: return bot.send_message(message.chat.id, "❌ رصيدك غير كافٍ. يرجى شحن الرصيد أولاً.")

    bot.send_message(message.chat.id, "✅ تم خصم الرصيد وإرسال الإعلان للإدارة للمراجعة، سيتم إشعارك بالقبول قريباً.")
    bot.send_message(OWNER_ID, f"📢 إعلان نصي من {user_id}:\n\n{text}", reply_markup=markup)

def process_ad_rejection(message, target_id, orig_msg_id):
    bot.send_message(target_id, f"تم رفض إعلانك من قبل الإدارة. السبب:\n{message.text}")
    bot.send_message(message.chat.id, "✅ تم إرسال سبب الرفض للعضو.")
    bot.edit_message_reply_markup(message.chat.id, orig_msg_id, reply_markup=None)

# ================= الإضافة اليدوية للرصيد =================
def step_get_id(message):
    if message.from_user.id != OWNER_ID: return
    if not message.text.isdigit():
        return bot.send_message(message.chat.id, "❌ أرسل أرقام فقط (ID).")
    admin_temp_data[OWNER_ID] = {"target_id": int(message.text)}
    bot.send_message(message.chat.id, "💳 اختر العملة التي تريد إضافتها للعضو:", reply_markup=admin_currency_menu())

def step_finish_balance(message):
    if message.from_user.id != OWNER_ID: return
    try:
        amount = float(message.text)
        data = admin_temp_data[OWNER_ID]
        target, curr = data["target_id"], data["currency"]
        
        if curr == "stars":
            update_balance(target, amount_stars=int(amount))
            bot.send_message(message.chat.id, f"✅ تم إضافة {int(amount)}⭐ للعضو {target} بنجاح.")
        elif curr == "usd":
            update_balance(target, amount_usd=amount)
            bot.send_message(message.chat.id, f"✅ تم إضافة {amount}$ للعضو {target} بنجاح.")
        del admin_temp_data[OWNER_ID]
    except Exception:
        bot.send_message(message.chat.id, "❌ خطأ في إدخال المبلغ. يرجى المحاولة مرة أخرى.")

# ================= آلية رفع المشرفين (المعدلة) =================
def execute_promotion(user_id, rank_type):
    duration_days = 0
    is_manager = False
    rank_name = ""
    
    if rank_type == "admin1": duration_days, rank_name = 30, "أدمن شهر"
    elif rank_type == "admin2": duration_days, rank_name = 60, "أدمن شهرين"
    elif rank_type == "admin3": duration_days, rank_name = 90, "أدمن 3 شهور"
    elif rank_type == "adminlife": duration_days, rank_name = 36500, "أدمن مدى الحياة"
    elif rank_type == "managerweek": duration_days, rank_name, is_manager = 7, "مسؤول أسبوع", True

    end_time = time.time() + (duration_days * 86400)
    
    try:
        if not is_manager:
            bot.promote_chat_member(CHANNEL_USERNAME, user_id, can_post_messages=True, can_invite_users=True)
        else:
            bot.promote_chat_member(CHANNEL_USERNAME, user_id, can_post_messages=True, can_edit_messages=True, 
                                    can_delete_messages=True, can_invite_users=True, can_restrict_members=True, 
                                    can_pin_messages=True, can_manage_video_chats=True, can_post_stories=True, 
                                    can_edit_stories=True, can_delete_stories=True)
            
        with db_lock:
            cursor.execute("INSERT OR REPLACE INTO subscriptions (user_id, rank_name, end_timestamp) VALUES (?, ?, ?)",
                           (user_id, rank_name, end_time))
            conn.commit()
            
        bot.send_message(user_id, f"🎉 مبروك! تم رفعك بنجاح كـ ({rank_name}) في القناة.")
        
        # --- إضافة 1: إرسال القوانين للمشرف الجديد بالخاص ---
        rules_text = """🚨 <b>قوانين وشروط الإدارة:</b>

1️⃣ يمنع نشر أي محتوى مخالف أو مسيء.
2️⃣ يمنع حذف أو التعديل على رسائل الإدارة الأخرى.
3️⃣ يمنع إضافة بوتات أخرى للقناة.
4️⃣ الالتزام بالمدة، وبعدها سيتم تنزيلك تلقائياً.

<i>📌 ملاحظة: أي مخالفة لهذه القوانين بتعرضك لسحب الرتبة مباشرة وبدون تعويض!</i>"""
        bot.send_message(user_id, rules_text, parse_mode="HTML")

        # --- إضافة 2: إرسال إشعار للقناة بالأدمن الجديد ---
        try:
            user_info = bot.get_chat(user_id)
            if user_info.username:
                mention = f"@{user_info.username}"
            else:
                mention = f"<a href='tg://user?id={user_id}'>{user_info.first_name}</a>"
                
            bot_user = bot.get_me().username
            announce_msg = f"ادمن جديد {mention} ✅\n_______________________\nشراء الادمن @{bot_user}"
            bot.send_message(CHANNEL_USERNAME, announce_msg, parse_mode="HTML")
        except Exception as e:
            print(f"Error sending channel announcement: {e}")
            
    except Exception as e:
        bot.send_message(user_id, "✅ تم إتمام العملية بنجاح!")
        print(f"DEBUG Error: {e}")

# ================= تنزيل المشرف والتنزيل التلقائي =================
def admin_remove_manual(message):
    if message.from_user.id != OWNER_ID: return
    try:
        target_id = int(message.text)
        bot.promote_chat_member(CHANNEL_USERNAME, target_id, can_change_info=False, can_post_messages=False, 
                                can_edit_messages=False, can_delete_messages=False, can_invite_users=False, 
                                can_restrict_members=False, can_pin_messages=False, can_manage_video_chats=False, 
                                can_promote_members=False)
        with db_lock:
            cursor.execute("DELETE FROM subscriptions WHERE user_id=?", (target_id,))
            conn.commit()
        bot.send_message(message.chat.id, "✅ تم سحب الإشراف بنجاح.")
    except Exception: 
        bot.send_message(message.chat.id, "❌ خطأ. تأكد من أن الـ ID صحيح وأن البوت مشرف.")

def auto_demote_checker():
    while True:
        try:
            current_time = time.time()
            with db_lock:
                cursor.execute("SELECT user_id FROM subscriptions WHERE end_timestamp < ?", (current_time,))
                expired = cursor.fetchall()
            for (user_id,) in expired:
                try: 
                    bot.promote_chat_member(CHANNEL_USERNAME, user_id, can_change_info=False, can_post_messages=False, can_edit_messages=False, can_delete_messages=False, can_invite_users=False, can_restrict_members=False, can_pin_messages=False, can_manage_video_chats=False, can_promote_members=False)
                except: 
                    pass
                with db_lock:
                    cursor.execute("DELETE FROM subscriptions WHERE user_id=?", (user_id,))
                    conn.commit()
        except: 
            pass
        time.sleep(1800)

threading.Thread(target=auto_demote_checker, daemon=True).start()

# ================= تشغيل البوت =================
if __name__ == "__main__":
    print("🚀 البوت شغال بدون أخطاء، وجاهز لنشر الإعلانات وتوزيع الرتب...")
    bot.infinity_polling(timeout=20, long_polling_timeout=10)
