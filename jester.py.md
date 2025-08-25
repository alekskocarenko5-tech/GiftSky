
import json
import os
import random
import re
import logging
import asyncio
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, MessageHandler, filters, ContextTypes
from datetime import datetime
import telegram.error

# Настройка базового логирования
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('bot_errors.log'),
        logging.StreamHandler()
    ]
)
logger = logging.getLogger(__name__)

# Токен вашего бота и ID чата для логов
TOKEN = "8157912185:AAE7DtcdHXqIKFnJTIlgGoQzOBR8teUjhjg"
LOG_CHAT_ID = "-1002506241282"  # Убедитесь, что это правильный ID чата

# Путь к файлам на PythonAnywhere
BASE_DIR = "/home/quinxw/jester_bot"
DATA_FILE = os.path.join(BASE_DIR, "user_data.json")
DEALS_FILE = os.path.join(BASE_DIR, "deals.json")
PHOTO_PATH = os.path.join(BASE_DIR, "image.jpg")

# Проверка существования директории и файла image.jpg
if not os.path.exists(BASE_DIR):
    os.makedirs(BASE_DIR)
if not os.path.exists(PHOTO_PATH):
    logger.error(f"Файл {PHOTO_PATH} не существует, это может вызвать ошибку при отправке фото")

# Списки
ADMIN_IDS = {"7858299982", "6987515906", "7436847757"}  # Администраторы
BANNED_IDS = {"1657850312", "1715239628"}  # Заблокированные пользователи

# Функции для работы с данными
def load_user_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, 'r') as f:
            return json.load(f)
    with open(DATA_FILE, 'w') as f:
        json.dump({}, f)
    return {}

def save_user_data(data):
    with open(DATA_FILE, 'w') as f:
        json.dump(data, f, indent=4)

def load_deals():
    if os.path.exists(DEALS_FILE):
        with open(DEALS_FILE, 'r') as f:
            return json.load(f)
    with open(DEALS_FILE, 'w') as f:
        json.dump({}, f)
    return {}

def save_deals(data):
    with open(DEALS_FILE, 'w') as f:
        json.dump(data, f, indent=4)

# Валидация данных
def validate_ton_wallet(address: str) -> bool:
    return bool(re.match(r"^(EQ|UQ)[A-Za-z0-9_-]{46}$", address))

def validate_card_number(card: str) -> bool:
    cleaned_card = card.replace(" ", "")
    return bool(re.match(r"^\d{16}$", cleaned_card))

def validate_amount(amount: str) -> bool:
    try:
        return float(amount) > 0
    except ValueError:
        return False

def check_requisites(user_data, user_id, language, payment_method):
    ton_wallet = user_data[user_id].get('ton_wallet', 'Не указан' if language == "ru" else "Not specified")
    card = user_data[user_id].get('card', 'Не указаны' if language == "ru" else "Not specified")
    default_ton = 'Не указан' if language == "ru" else 'Not specified'
    default_card = 'Не указаны' if language == "ru" else 'Not specified'
    
    if payment_method == "ton":
        return ton_wallet != default_ton and validate_ton_wallet(ton_wallet)
    elif payment_method == "card":
        return card != default_card and validate_card_number(card)
    elif payment_method == "stars":
        return True
    return False

# Генерация ссылки
def generate_random_link():
    random_id = random.randint(100000, 999999)
    return f"https://t.me/FrozenGiftBot?start=deal-{random_id}"

# Тексты для разных языков
TEXTS = {
    "ru": {
        "start": (
            "Добро пожаловать в JESTER OTC - надежный P2P-гарант 🎉\n\n"
            "**💼 Покупайте и продавайте всё, что угодно – безопасно!**\n\n"
            "От Telegram-подарков в NFT до токенов и платы - сделки проходят легко и без риска.\n\n"
            "🔹 Удобное управление кошельками\n"
            "🔹 Реферальная система\n"
            "🔹 Безопасные сделки с гарантией\n\n"
            "Выберите нужный раздел ниже:"
        ),
        "wallet": "Управление реквизитами 💳\n\nИконка/имя кошелька ниже обновится после добавления/изменения реквизитов ⚡",
        "ton_wallet": "🔑 Ваш TON-кошелек: {ton_wallet}\n",
        "card": "💳 Ваши реквизиты карты: {card}\n\n",
        "ton_prompt": "🔑 Добавьте ваш TON-кошелек:\n\nПожалуйста, отправьте адрес вашего кошелька 📋",
        "card_prompt": "💳 Ваши текущие реквизиты карты:\n\nОтправьте новые реквизиты для изменения или нажмите кнопку ниже для возврата в меню. 🔄",
        "ton_saved": "TON-кошелек сохранен: {ton_wallet} ✅\n\nВы можете изменить его в любой момент.",
        "card_saved": "Реквизиты карты сохранены: {card} ✅\n\nВы можете изменить их в любой момент.",
        "ton_invalid": "Некорректный TON-адрес 🚫 Он должен начинаться с 'EQ' или 'UQ' и содержать 48 символов. Попробуйте снова.",
        "card_invalid": "Некорректный номер карты 🚫 Введите 16 цифр (например, '1234 5678 9012 3456'). Попробуйте снова.",
        "select_action": "Пожалуйста, выберите действие через меню ⬇️.",
        "create_deal": "Выберите метод получения оплаты 💸:",
        "card_deal": "Создание сделки 📝\n\nВведите сумму сделки в формате: {currency_amount}",
        "ton_deal": "Создание сделки 📝\n\nВведите сумму сделки в формате: {currency_amount}",
        "stars_deal": "Создание сделки 📝\n\nВведите сумму сделки в формате: {currency_amount}",
        "change_currency": "Выберите валюту для сделки 💱:",
        "no_requisites": "У вас не указаны или указаны некорректные реквизиты для выбранного метода оплаты 🚨 Пожалуйста, добавьте или исправьте их перед созданием сделки.",
        "deal_amount_confirmed": "Сумма {amount} {currency} принята для сделки на карту 💳\n\nУкажите, что вы предлагаете в этой сделке за {amount}.0 {currency}: Пример: 10 Кеков и Пепе ...",
        "deal_amount_confirmed_ton": "Сумма {amount} {currency} принята для сделки на TON-кошелек 🔑\n\nУкажите, что вы предлагаете в этой сделке за {amount}.0 {currency}: Пример: 10 Кеков и Пепе ...",
        "deal_amount_confirmed_stars": "Сумма {amount} {currency} принята для сделки в Stars 🌟\n\nУкажите, что вы предлагаете в этой сделке за {amount}.0 {currency}: Пример: 10 Кеков и Пепе ...",
        "deal_created": "Ваша сделка создана! 🎊\n\nСумма: {amount}.0 {currency}\nОписание: {description}\n\nДля продолжения отправьте ссылку ниже контрагенту:\n{deal_link}\n\nИли вернитесь в меню:",
        "deal_info_buyer_ton": (
            "Информация о сделке #{deal_id}\n\n"
            "Продавец: @{seller_username}\n"
            "Вы покупатель в сделке.\n\n"
            "Вы покупаете: {description}\n\n"
            "Адрес для оплаты (TON-кошелек): {ton_wallet}\n\n"
            "Сумма к оплате: {amount}.0 {currency}\n\n"
            "Комментарий к платежу/мемо: #{deal_id}\n\n"
            "Успешных сделок у продавца: {successful_deals}\n\n"
            "Пожалуйста, убедитесь в правильности данных перед оплатой. Комментарий/мемо обязателен!\n\n"
            "Подтвердить оплату | Выйти из сделки"
        ),
        "deal_info_buyer_card": (
            "Информация о сделке #{deal_id}\n\n"
            "Продавец: @{seller_username}\n"
            "Вы покупатель в сделке.\n\n"
            "Вы покупаете: {description}\n\n"
            "Номер карты для оплаты: {card}\n\n"
            "Сумма к оплате: {amount}.0 {currency}\n\n"
            "Комментарий к платежу: #{deal_id}\n\n"
            "Успешных сделок у продавца: {successful_deals}\n\n"
            "Пожалуйста, убедитесь в правильности данных перед оплатой. Комментарий обязателен!\n\n"
            "Подтвердить оплату | Выйти из сделки"
        ),
        "deal_info_buyer_stars": (
            "Информация о сделке #{deal_id}\n\n"
            "Продавец: @{seller_username}\n"
            "Вы покупатель в сделке.\n\n"
            "Вы покупаете: {description}\n\n"
            "Оплатите в Stars через Telegram: {amount}.0 {currency}\n\n"
            "Комментарий к платежу: #{deal_id}\n\n"
            "Успешных сделок у продавца: {successful_deals}\n\n"
            "Пожалуйста, убедитесь в правильности данных перед оплатой. Комментарий обязателен!\n\n"
            "Подтвердить оплату | Выйти из сделки"
        ),
        "deal_confirmed_buyer": (
            "💳 Оплата по сделке #{deal_id} подтверждена.\n"
            "Продавец: @{seller_username}\n"
            "Вы купили: {description} за {amount}.0 {currency}\n\n"
            "Ожидайте отправки товара/услуги. ⏳"
        ),
        "deal_confirmed_seller": (
            "✅ Оплата подтверждена для сделки {deal_id}.\n"
            "Покупатель: @{buyer_username}\n"
            "Сумма: {amount}.0 {currency}\n"
            "Описание: {description}\n\n"
            "Следуйте указаниям, согласованным в сделке.\n"
            "⚠️ После отправки товара/услуги нажмите кнопку ниже.\n\n"
            "Отправил товар | Поддержка"
        ),
        "deal_goods_sent_buyer": (
            "🎁 Продавец подтвердил отправку подарка для сделки #{deal_id}. Пожалуйста, подтвердите получение."
        ),
        "deal_completed": (
            "✅ Сделка #{deal_id} успешно завершена.\n"
            "Покупатель: @{buyer_username}\n"
            "Продавец: @{seller_username} подтвердил получение подарка.\n"
            "{time}"
        ),
        "deal_not_found": "Сделка не найдена 🚫",
        "change_language": "Выберите язык 🌐:",
        "support_request": "Опишите свою проблему, и в скором времени мы вам ответим.",
        "new_support_message": "Новое сообщение от пользователя!\nUser ID: {user_id}\nUsername: @{username}\nОписание: {description}\n\nНажмите, чтобы ответить",
        "support_reply": "Ваш ответ отправлен пользователю с ID {user_id}.",
        "button_wallet": "Добавить/изменить кошелек💵",
        "button_create_deal": "Создать сделку🤝",
        "button_referral": "Реферальная ссылка🔗",
        "button_language": "Change language🔄",
        "button_support": "Поддержка📞",
        "button_ton_wallet": "На TON-кошелек👛",
        "button_card": "На карту💳",
        "button_stars": "Звезды⭐",
        "button_change_currency": "Изменить валюту💱",
        "button_back_to_menu": "Вернуться в меню",
        "button_confirm_payment": "Подтвердить оплату",
        "button_exit_deal": "Выйти из сделки",
        "button_sent_goods": "Отправил товар",
        "button_support_text": "Поддержка",
        "button_confirm_receipt": "Подтвердить получение",
        "button_sos_support": "Тех. поддержка",
        "button_reply": "Ответить",
        "button_russian": "Русский",
        "button_english": "English",
        "currency_rub": "RUB",
        "currency_uah": "UAH",
        "currency_kzt": "KZT",
        "currency_byn": "BYN",
        "currency_usd": "USD",
        "currency_kgs": "KGS",
        "currency_azn": "AZN",
        "currency_ton": "TON",
        "currency_stars": "Stars"
    },
    "en": {
        "start": (
            "Welcome to JESTER OTC - a reliable P2P guarantor 🎉\n\n"
            "**💼 Buy and sell anything – safely!**\n\n"
            "From Telegram NFT gifts to tokens and payments - transactions are easy and risk-free.\n\n"
            "🔹 Convenient wallet management\n"
            "🔹 Referral system\n"
            "🔹 Secure transactions with a guarantee\n\n"
            "Select a section below:"
        ),
        "wallet": "Manage details 💳\n\nThe wallet icon/name below will update after adding/editing details ⚡",
        "ton_wallet": "🔑 Your TON wallet: {ton_wallet}\n",
        "card": "💳 Your card details: {card}\n\n",
        "ton_prompt": "🔑 Add your TON wallet:\n\nPlease send your wallet address 📋",
        "card_prompt": "💳 Your current card details:\n\nSend new details to update or press the button below to return to the menu. 🔄",
        "ton_saved": "TON wallet saved: {ton_wallet} ✅\n\nYou can change it anytime.",
        "card_saved": "Card details saved: {card} ✅\n\nYou can change them anytime.",
        "ton_invalid": "Invalid TON address 🚫 It must start with 'EQ' or 'UQ' and contain 48 characters. Try again.",
        "card_invalid": "Invalid card number 🚫 Enter 16 digits (e.g., '1234 5678 9012 3456'). Try again.",
        "select_action": "Please select an action from the menu ⬇️.",
        "create_deal": "Choose payment method 💸:",
        "card_deal": "Create a Deal 📝\n\nEnter the deal amount in format: {currency_amount}",
        "ton_deal": "Create a Deal 📝\n\nEnter the deal amount in format: {currency_amount}",
        "stars_deal": "Create a Deal 📝\n\nEnter the deal amount in format: {currency_amount}",
        "change_currency": "Choose currency for the deal 💱:",
        "no_requisites": "You have not specified or provided incorrect details for the selected payment method 🚨 Please add or correct them before creating a deal.",
        "deal_amount_confirmed": "Amount {amount} {currency} accepted for the deal on card 💳\n\nSpecify what you offer in this deal for {amount}.0 {currency}: Example: 10 Kek and Pepe ...",
        "deal_amount_confirmed_ton": "Amount {amount} {currency} accepted for the deal on TON wallet 🔑\n\nSpecify what you offer in this deal for {amount}.0 {currency}: Example: 10 Kek and Pepe ...",
        "deal_amount_confirmed_stars": "Amount {amount} {currency} accepted for the deal in Stars 🌟\n\nSpecify what you offer in this deal for {amount}.0 {currency}: Example: 10 Kek and Pepe ...",
        "deal_created": "Your deal has been created! 🎊\n\nAmount: {amount}.0 {currency}\nDescription: {description}\n\nTo proceed, send the link below to your counterparty:\n{deal_link}\n\nOr return to the menu:",
        "deal_info_buyer_ton": (
            "Deal information #{deal_id}\n\n"
            "Seller: @{seller_username}\n"
            "You are the buyer in this deal.\n\n"
            "You are buying: {description}\n\n"
            "Payment address (TON wallet): {ton_wallet}\n\n"
            "Amount to pay: {amount}.0 {currency}\n\n"
            "Payment memo: #{deal_id}\n\n"
            "Successful deals by seller: {successful_deals}\n\n"
            "Please verify the details before making a payment. Memo is mandatory!\n\n"
            "Confirm payment | Exit deal"
        ),
        "deal_info_buyer_card": (
            "Deal information #{deal_id}\n\n"
            "Seller: @{seller_username}\n"
            "You are the buyer in this deal.\n\n"
            "You are buying: {description}\n\n"
            "Card number for payment: {card}\n\n"
            "Amount to pay: {amount}.0 {currency}\n\n"
            "Payment comment: #{deal_id}\n\n"
            "Successful deals by seller: {successful_deals}\n\n"
            "Please verify the details before making a payment. Comment is mandatory!\n\n"
            "Confirm payment | Exit deal"
        ),
        "deal_info_buyer_stars": (
            "Deal information #{deal_id}\n\n"
            "Seller: @{seller_username}\n"
            "You are the buyer in this deal.\n\n"
            "You are buying: {description}\n\n"
            "Pay in Stars via Telegram: {amount}.0 {currency}\n\n"
            "Payment comment: #{deal_id}\n\n"
            "Successful deals by seller: {successful_deals}\n\n"
            "Please verify the details before making a payment. Comment is mandatory!\n\n"
            "Confirm payment | Exit deal"
        ),
        "deal_confirmed_buyer": (
            "💳 Payment for deal #{deal_id} confirmed.\n"
            "Seller: @{seller_username}\n"
            "You bought: {description} for {amount}.0 {currency}\n\n"
            "Wait for the seller to send the goods/service. ⏳"
        ),
        "deal_confirmed_seller": (
            "✅ Payment confirmed for deal {deal_id}.\n"
            "Buyer: @{buyer_username}\n"
            "Amount: {amount}.0 {currency}\n"
            "Description: {description}\n\n"
            "Follow the instructions agreed in the deal.\n"
            "⚠️ After sending the goods/service, press the button below.\n\n"
            "Sent goods | Support"
        ),
        "deal_goods_sent_buyer": (
            "🎁 Seller confirmed sending the gift for deal #{deal_id}. Please confirm receipt."
        ),
        "deal_completed": (
            "✅ Deal #{deal_id} successfully completed.\n"
            "Buyer: @{buyer_username}\n"
            "Seller: @{seller_username} confirmed receipt of the gift.\n"
            "{time}"
        ),
        "deal_not_found": "Deal not found 🚫",
        "change_language": "Select language 🌐:",
        "support_request": "Describe your issue, and we will respond soon.",
        "new_support_message": "New message from user!\nUser ID: {user_id}\nUsername: @{username}\nDescription: {description}\n\nClick to reply",
        "support_reply": "Your reply has been sent to the user with ID {user_id}.",
        "button_wallet": "Add/Edit wallet💵",
        "button_create_deal": "Create a Deal🤝",
        "button_referral": "Referral link🔗",
        "button_language": "Change language🔄",
        "button_support": "Support📞",
        "button_ton_wallet": "To TON Wallet👛",
        "button_card": "To Card💳",
        "button_stars": "Stars⭐",
        "button_change_currency": "Change currency💱",
        "button_back_to_menu": "Back to menu",
        "button_confirm_payment": "Confirm payment",
        "button_exit_deal": "Exit deal",
        "button_sent_goods": "Sent goods",
        "button_support_text": "Support",
        "button_confirm_receipt": "Confirm receipt",
        "button_sos_support": "Tech. Support",
        "button_reply": "Reply",
        "button_russian": "Русский",
        "button_english": "English",
        "currency_rub": "RUB",
        "currency_uah": "UAH",
        "currency_kzt": "KZT",
        "currency_byn": "BYN",
        "currency_usd": "USD",
        "currency_kgs": "KGS",
        "currency_azn": "AZN",
        "currency_ton": "TON",
        "currency_stars": "Stars"
    }
}

# Функции обработки
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    user_id = str(update.effective_user.id)
    if user_id in BANNED_IDS:
        return
    user_data = load_user_data()
    deals = load_deals()
    if user_id not in user_data:
        user_data[user_id] = {"ton_wallet": "Не указан", "card": "Не указаны", "language": "ru", "currency": "TON", "successful_deals": 0, "username": update.effective_user.username or f"user{user_id}"}
    language = user_data[user_id].get("language", "ru")

    # Проверяем, нужно ли отправлять фото (только для новых пользователей или при /start)
    if not context.user_data.get('initialized', False) or (update.message and context.args):
        if context.args:
            param = context.args[0]
            if param.startswith("deal-"):
                deal_id = param.replace("deal-", "")
                if deal_id in deals:
                    deal = deals[deal_id]
                    seller_id = deal['seller_id']
                    seller_username = user_data[seller_id].get('username', f"user{seller_id}")
                    ton_wallet = user_data[seller_id].get('ton_wallet', 'Не указан' if language == "ru" else 'Not specified')
                    card = user_data[seller_id].get('card', 'Не указаны' if language == "ru" else 'Not specified')
                    successful_deals = user_data[seller_id].get('successful_deals', 0)
                    payment_method = deal.get('payment_method', 'ton')
                    if payment_method == "ton":
                        deal_info_text = TEXTS[language]["deal_info_buyer_ton"].format(
                            deal_id=deal_id,
                            seller_username=seller_username,
                            description=deal['description'],
                            ton_wallet=ton_wallet,
                            amount=deal['amount'],
                            currency=deal['currency'],
                            successful_deals=successful_deals
                        )
                    elif payment_method == "stars":
                        deal_info_text = TEXTS[language]["deal_info_buyer_stars"].format(
                            deal_id=deal_id,
                            seller_username=seller_username,
                            description=deal['description'],
                            amount=deal['amount'],
                            currency=deal['currency'],
                            successful_deals=successful_deals
                        )
                    else:
                        deal_info_text = TEXTS[language]["deal_info_buyer_card"].format(
                            deal_id=deal_id,
                            seller_username=seller_username,
                            description=deal['description'],
                            card=card,
                            amount=deal['amount'],
                            currency=deal['currency'],
                            successful_deals=successful_deals
                        )
                    deal_info_keyboard = [
                        [InlineKeyboardButton(TEXTS[language]["button_confirm_payment"], callback_data="confirm_payment")],
                        [InlineKeyboardButton(TEXTS[language]["button_exit_deal"], callback_data="exit_deal")]
                    ]
                    deal_info_reply_markup = InlineKeyboardMarkup(deal_info_keyboard)
                    context.user_data['current_deal_id'] = deal_id
                    if update.message:
                        try:
                            await update.message.reply_text(deal_info_text, reply_markup=deal_info_reply_markup)
                        except telegram.error.BadRequest:
                            await update.message.reply_text(deal_info_text.replace("*", "").replace("_", ""), reply_markup=deal_info_reply_markup)
                    context.user_data['initialized'] = True
                    return
                else:
                    if update.message:
                        await update.message.reply_text(TEXTS[language]["deal_not_found"])
                    return

        message_text = TEXTS[language]["start"]
        keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_wallet"], callback_data="wallet")],
            [InlineKeyboardButton(TEXTS[language]["button_create_deal"], callback_data="create_deal")],
            [InlineKeyboardButton(TEXTS[language]["button_referral"], callback_data="referral")],
            [InlineKeyboardButton(TEXTS[language]["button_language"], callback_data="language")],
            [InlineKeyboardButton(TEXTS[language]["button_support"], callback_data="support")]
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)

        if update.message:
            with open(PHOTO_PATH, 'rb') as photo:
                try:
                    await update.message.reply_photo(photo=photo, caption=message_text, reply_markup=reply_markup)
                except Exception as e:
                    logger.error(f"Error sending photo: {e}")
                    await update.message.reply_text(message_text, reply_markup=reply_markup)
        context.user_data['initialized'] = True
    else:
        await update.message.reply_text(TEXTS[language]["select_action"]) if update.message else None

async def get_chat_id(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    user_id = str(update.effective_user.id)
    if user_id in BANNED_IDS:
        return
    username = update.effective_user.username or f"user{user_id}"
    logger.info(f"{username} requested chat ID")
    chat_id = update.effective_chat.id
    if update.message:
        await update.message.reply_text(f"Ваш chat ID: {chat_id}")

async def button(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    user_id = str(update.effective_user.id)
    if user_id in BANNED_IDS:
        return
    username = update.effective_user.username or f"user{user_id}"
    query = update.callback_query
    await query.answer()
    user_data = load_user_data()
    deals = load_deals()
    if user_id not in user_data:
        user_data[user_id] = {"ton_wallet": "Не указан", "card": "Не указаны", "language": "ru", "currency": "TON", "successful_deals": 0, "username": username}
    language = user_data[user_id].get("language", "ru")

    if query.data == "wallet":
        logger.info(f"{username} pressed 'Add/Edit wallet'")
        ton_wallet = user_data[user_id].get('ton_wallet', 'Не указан' if language == "ru" else "Not specified")
        card = user_data[user_id].get('card', 'Не указаны' if language == "ru" else "Not specified")
        wallet_text = (
            f"{TEXTS[language]['wallet']}\n\n"
            f"{TEXTS[language]['ton_wallet'].format(ton_wallet=ton_wallet)}"
            f"{TEXTS[language]['card'].format(card=card)}"
        )
        wallet_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_ton_wallet"], callback_data="ton_wallet")],
            [InlineKeyboardButton(TEXTS[language]["button_card"], callback_data="card")],
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        wallet_reply_markup = InlineKeyboardMarkup(wallet_keyboard)
        await query.message.reply_text(wallet_text, reply_markup=wallet_reply_markup)
    elif query.data == "ton_wallet":
        logger.info(f"{username} pressed 'To TON Wallet'")
        ton_text = TEXTS[language]["ton_prompt"]
        back_keyboard = [[InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]]
        back_reply_markup = InlineKeyboardMarkup(back_keyboard)
        context.user_data['awaiting'] = "ton_wallet"
        await query.message.reply_text(ton_text, reply_markup=back_reply_markup)
    elif query.data == "card":
        logger.info(f"{username} pressed 'To Card'")
        card_text = TEXTS[language]["card_prompt"]
        back_keyboard = [[InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]]
        back_reply_markup = InlineKeyboardMarkup(back_keyboard)
        context.user_data['awaiting'] = "card"
        await query.message.reply_text(card_text, reply_markup=back_reply_markup)
    elif query.data == "create_deal":
        logger.info(f"{username} pressed 'Create a Deal'")
        deal_text = TEXTS[language]["create_deal"]
        deal_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_ton_wallet"], callback_data="deal_ton")],
            [InlineKeyboardButton(TEXTS[language]["button_card"], callback_data="deal_card")],
            [InlineKeyboardButton(TEXTS[language]["button_stars"], callback_data="deal_stars")],
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        deal_reply_markup = InlineKeyboardMarkup(deal_keyboard)
        await query.message.reply_text(deal_text, reply_markup=deal_reply_markup)
    elif query.data == "deal_ton":
        logger.info(f"{username} pressed 'To TON Wallet' for deal")
        if not check_requisites(user_data, user_id, language, "ton"):
            await query.message.reply_text(TEXTS[language]["no_requisites"])
            return
        currency = user_data[user_id].get("currency", "TON")
        ton_deal_text = TEXTS[language]["ton_deal"].format(currency_amount=f"{currency} 100.5")
        ton_deal_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_change_currency"], callback_data="change_currency")],
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        ton_deal_reply_markup = InlineKeyboardMarkup(ton_deal_keyboard)
        context.user_data['awaiting_amount'] = "ton_deal"
        await query.message.edit_text(ton_deal_text, reply_markup=ton_deal_reply_markup)
    elif query.data == "deal_card":
        logger.info(f"{username} pressed 'To Card' for deal")
        if not check_requisites(user_data, user_id, language, "card"):
            await query.message.reply_text(TEXTS[language]["no_requisites"])
            return
        currency = user_data[user_id].get("currency", "TON")
        card_deal_text = TEXTS[language]["card_deal"].format(currency_amount=f"{currency} 100.5")
        card_deal_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_change_currency"], callback_data="change_currency")],
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        card_deal_reply_markup = InlineKeyboardMarkup(card_deal_keyboard)
        context.user_data['awaiting_amount'] = "card_deal"
        await query.message.edit_text(card_deal_text, reply_markup=card_deal_reply_markup)
    elif query.data == "deal_stars":
        logger.info(f"{username} pressed 'Stars' for deal")
        user_data[user_id]["currency"] = "Stars"
        save_user_data(user_data)
        if not check_requisites(user_data, user_id, language, "stars"):
            await query.message.reply_text(TEXTS[language]["no_requisites"])
            return
        stars_deal_text = TEXTS[language]["stars_deal"].format(currency_amount="Stars 100.5")
        stars_deal_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_change_currency"], callback_data="change_currency")],
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        stars_deal_reply_markup = InlineKeyboardMarkup(stars_deal_keyboard)
        context.user_data['awaiting_amount'] = "stars_deal"
        await query.message.edit_text(stars_deal_text, reply_markup=stars_deal_reply_markup)
    elif query.data == "change_currency":
        logger.info(f"{username} pressed 'Change currency'")
        currency_text = TEXTS[language]["change_currency"]
        currency_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["currency_rub"], callback_data="currency_rub")],
            [InlineKeyboardButton(TEXTS[language]["currency_uah"], callback_data="currency_uah")],
            [InlineKeyboardButton(TEXTS[language]["currency_kzt"], callback_data="currency_kzt")],
            [InlineKeyboardButton(TEXTS[language]["currency_byn"], callback_data="currency_byn")],
            [InlineKeyboardButton(TEXTS[language]["currency_usd"], callback_data="currency_usd")],
            [InlineKeyboardButton(TEXTS[language]["currency_kgs"], callback_data="currency_kgs")],
            [InlineKeyboardButton(TEXTS[language]["currency_azn"], callback_data="currency_azn")],
            [InlineKeyboardButton(TEXTS[language]["currency_ton"], callback_data="currency_ton")],
            [InlineKeyboardButton(TEXTS[language]["currency_stars"], callback_data="currency_stars")],
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        currency_reply_markup = InlineKeyboardMarkup(currency_keyboard)
        await query.message.edit_text(currency_text, reply_markup=currency_reply_markup)
    elif query.data in ["currency_rub", "currency_uah", "currency_kzt", "currency_byn", "currency_usd", "currency_kgs", "currency_azn", "currency_ton", "currency_stars"]:
        selected_currency = query.data.replace("currency_", "")
        user_data[user_id]["currency"] = selected_currency
        save_user_data(user_data)
        language = user_data[user_id].get("language", "ru")
        if context.user_data.get('awaiting_amount') == "ton_deal":
            ton_deal_text = TEXTS[language]["ton_deal"].format(currency_amount=f"{selected_currency} 100.5")
            ton_deal_keyboard = [
                [InlineKeyboardButton(TEXTS[language]["button_change_currency"], callback_data="change_currency")],
                [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
            ]
            ton_deal_reply_markup = InlineKeyboardMarkup(ton_deal_keyboard)
            await query.message.edit_text(ton_deal_text, reply_markup=ton_deal_reply_markup)
            logger.info(f"{username} updated currency to {selected_currency} for TON deal")
        elif context.user_data.get('awaiting_amount') == "stars_deal":
            stars_deal_text = TEXTS[language]["stars_deal"].format(currency_amount=f"{selected_currency} 100.5")
            stars_deal_keyboard = [
                [InlineKeyboardButton(TEXTS[language]["button_change_currency"], callback_data="change_currency")],
                [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
            ]
            stars_deal_reply_markup = InlineKeyboardMarkup(stars_deal_keyboard)
            await query.message.edit_text(stars_deal_text, reply_markup=stars_deal_reply_markup)
            logger.info(f"{username} updated currency to {selected_currency} for Stars deal")
        else:
            card_deal_text = TEXTS[language]["card_deal"].format(currency_amount=f"{selected_currency} 100.5")
            card_deal_keyboard = [
                [InlineKeyboardButton(TEXTS[language]["button_change_currency"], callback_data="change_currency")],
                [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
            ]
            card_deal_reply_markup = InlineKeyboardMarkup(card_deal_keyboard)
            await query.message.edit_text(card_deal_text, reply_markup=card_deal_reply_markup)
            logger.info(f"{username} updated currency to {selected_currency} for Card deal")
    elif query.data == "language":
        logger.info(f"{username} pressed 'Change language'")
        language_text = TEXTS[language]["change_language"]
        language_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_russian"], callback_data="lang_ru")],
            [InlineKeyboardButton(TEXTS[language]["button_english"], callback_data="lang_en")],
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        language_reply_markup = InlineKeyboardMarkup(language_keyboard)
        await query.message.reply_text(language_text, reply_markup=language_reply_markup)
    elif query.data == "lang_ru":
        logger.info(f"{username} switched to Russian")
        user_data[user_id]["language"] = "ru"
        user_data[user_id]["ton_wallet"] = "Не указан" if user_data[user_id].get("ton_wallet") == "Not specified" else user_data[user_id].get("ton_wallet", "Не указан")
        user_data[user_id]["card"] = "Не указаны" if user_data[user_id].get("card") == "Not specified" else user_data[user_id].get("card", "Не указаны")
        save_user_data(user_data)
        context.user_data['initialized'] = False  # Сбрасываем состояние для повторного отображения меню
        await start(update, context)
    elif query.data == "lang_en":
        logger.info(f"{username} switched to English")
        user_data[user_id]["language"] = "en"
        user_data[user_id]["ton_wallet"] = "Not specified" if user_data[user_id].get("ton_wallet") == "Не указан" else user_data[user_id].get("ton_wallet", "Not specified")
        user_data[user_id]["card"] = "Not specified" if user_data[user_id].get("card") == "Не указаны" else user_data[user_id].get("card", "Not specified")
        save_user_data(user_data)
        context.user_data['initialized'] = False  # Сбрасываем состояние для повторного отображения меню
        await start(update, context)
    elif query.data == "back_to_menu":
        logger.info(f"{username} returned to main menu")
        context.user_data.pop('awaiting', None)
        context.user_data.pop('awaiting_amount', None)
        context.user_data.pop('awaiting_description', None)
        context.user_data['initialized'] = False  # Сбрасываем состояние для повторного отображения меню
        await start(update, context)
    elif query.data == "confirm_payment":
        logger.info(f"{username} confirmed payment")
        deal_id = context.user_data.get('current_deal_id')
        if deal_id and deal_id in deals:
            deal = deals[deal_id]
            deals[deal_id]['status'] = "payment_confirmed"
            deals[deal_id]['buyer_id'] = user_id
            seller_id = deal['seller_id']
            buyer_id = user_id
            seller_username = user_data[seller_id].get('username', f"user{seller_id}")
            buyer_username = user_data[buyer_id].get('username', f"user{buyer_id}")
            user_data[seller_id]['successful_deals'] = user_data[seller_id].get('successful_deals', 0) + 1
            save_deals(deals)
            save_user_data(user_data)
            buyer_text = TEXTS[language]["deal_confirmed_buyer"].format(
                deal_id=deal_id,
                seller_username=seller_username,
                description=deal['description'],
                amount=deal['amount'],
                currency=deal['currency']
            )
            await query.message.edit_text(buyer_text)
            seller_text = TEXTS[language]["deal_confirmed_seller"].format(
                deal_id=deal_id,
                buyer_username=buyer_username,
                description=deal['description'],
                amount=deal['amount'],
                currency=deal['currency']
            )
            seller_keyboard = [
                [InlineKeyboardButton(TEXTS[language]["button_sent_goods"], callback_data=f"sent_goods_{deal_id}")],
                [InlineKeyboardButton(TEXTS[language]["button_support"], callback_data="support")]
            ]
            seller_reply_markup = InlineKeyboardMarkup(seller_keyboard)
            await context.bot.send_message(chat_id=seller_id, text=seller_text, reply_markup=seller_reply_markup)
    elif query.data.startswith("sent_goods_"):
        logger.info(f"{username} confirmed goods sent")
        deal_id = query.data.replace("sent_goods_", "")
        if deal_id in deals and deals[deal_id].get('status') == "payment_confirmed":
            deal = deals[deal_id]
            deals[deal_id]['status'] = "goods_sent"
            buyer_id = deal['buyer_id']
            seller_id = deal['seller_id']
            seller_username = user_data[seller_id].get('username', f"user{seller_id}")
            buyer_username = user_data[buyer_id].get('username', f"user{buyer_id}")
            save_deals(deals)
            buyer_text = TEXTS[language]["deal_goods_sent_buyer"].format(
                deal_id=deal_id
            )
            buyer_keyboard = [
                [
                    InlineKeyboardButton(TEXTS[language]["button_confirm_receipt"], callback_data=f"confirm_receipt_{deal_id}"),
                    InlineKeyboardButton(TEXTS[language]["button_sos_support"], callback_data="support")]
            ]
            buyer_reply_markup = InlineKeyboardMarkup(buyer_keyboard)
            await context.bot.send_message(chat_id=buyer_id, text=buyer_text, reply_markup=buyer_reply_markup)
            seller_text = f"🎁 Вы подтвердили отправку подарка для сделки #{deal_id}.\nОжидайте подтверждения от покупателя."
            await query.message.edit_text(seller_text)
    elif query.data.startswith("confirm_receipt_"):
        logger.info(f"{username} confirmed receipt")
        deal_id = query.data.replace("confirm_receipt_", "")
        if deal_id in deals and deals[deal_id].get('status') == "goods_sent":
            deal = deals[deal_id]
            deals[deal_id]['status'] = "completed"
            buyer_id = deal['buyer_id']
            seller_id = deal['seller_id']
            seller_username = user_data[seller_id].get('username', f"user{seller_id}")
            buyer_username = user_data[buyer_id].get('username', f"user{buyer_id}")
            save_deals(deals)
            current_time = datetime.now().strftime("%H:%M")
            buyer_text = TEXTS[language]["deal_completed"].format(
                deal_id=deal_id,
                buyer_username=buyer_username,
                seller_username=seller_username,
                time=f"Время: {current_time}" if language == "ru" else f"Time: {current_time}"
            )
            await context.bot.send_message(chat_id=buyer_id, text=buyer_text)
            seller_text = TEXTS[language]["deal_completed"].format(
                deal_id=deal_id,
                buyer_username=buyer_username,
                seller_username=seller_username,
                time=f"Time: {current_time}" if language == "en" else f"Время: {current_time}"
            )
            await context.bot.send_message(chat_id=seller_id, text=seller_text)
            logger.info(f"Deal #{deal_id} completed by @{buyer_username} with @{seller_username} at {current_time}")
            context.user_data.pop('current_deal_id', None)
    elif query.data == "exit_deal":
        logger.info(f"{username} exited deal")
        context.user_data.pop('current_deal_id', None)
        await query.message.edit_text(TEXTS[language]["select_action"])
    elif query.data in ["support", "support_text", "sos_support"]:
        logger.info(f"{username} requested support")
        support_text = TEXTS[language]["support_request"]
        context.user_data['awaiting_support'] = user_id
        await query.message.reply_text(support_text)
    elif query.data.startswith("reply_support_"):
        logger.info(f"{username} pressed 'Reply' for support")
        user_id_to_reply = query.data.replace("reply_support_", "")
        if user_id in ADMIN_IDS and user_id_to_reply:
            context.user_data['awaiting_reply'] = user_id_to_reply
            await query.message.reply_text("Введите ваш ответ для пользователя:")
    elif query.data.startswith("support_answered_"):
        support_id = query.data.replace("support_answered_", "")
        if user_id in ADMIN_IDS:
            await query.message.edit_text(f"Ответ на запрос {support_id} уже отправлен.")

async def handle_text(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    user_id = str(update.effective_user.id)
    if user_id in BANNED_IDS:
        return
    username = update.effective_user.username or f"user{user_id}"
    user_data = load_user_data()
    deals = load_deals()
    if user_id not in user_data:
        user_data[user_id] = {"ton_wallet": "Не указан", "card": "Не указаны", "language": "ru", "currency": "TON", "successful_deals": 0, "username": username}
    language = user_data[user_id].get("language", "ru")

    if 'awaiting_amount' in context.user_data:
        user_input = update.message.text
        currency = user_data[user_id].get("currency", "TON")
        if validate_amount(user_input):
            amount = float(user_input)
            payment_method = "ton" if context.user_data['awaiting_amount'] == "ton_deal" else "card"
            if context.user_data['awaiting_amount'] == "stars_deal":
                payment_method = "stars"
                deal_amount_confirmed_text = TEXTS[language]["deal_amount_confirmed_stars"].format(amount=amount, currency=currency)
            else:
                deal_amount_confirmed_text = TEXTS[language][f"deal_amount_confirmed{'_ton' if payment_method == 'ton' else ''}"].format(amount=amount, currency=currency)
            deal_amount_confirmed_keyboard = [
                [InlineKeyboardButton(TEXTS[language]["button_change_currency"], callback_data="change_currency")],
                [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
            ]
            deal_amount_confirmed_reply_markup = InlineKeyboardMarkup(deal_amount_confirmed_keyboard)
            context.user_data['awaiting_description'] = {"amount": amount, "currency": currency, "payment_method": payment_method}
            context.user_data.pop('awaiting_amount', None)
            logger.info(f"{username} entered deal amount {amount} {currency}")
            await update.message.reply_text(deal_amount_confirmed_text, reply_markup=deal_amount_confirmed_reply_markup)
        else:
            await update.message.reply_text(f"Неверный формат суммы 🚫 Введите число больше 0 в формате, например, 100.5 {currency}.")
        return
    elif 'awaiting_description' in context.user_data:
        description = update.message.text
        deal_data = context.user_data['awaiting_description']
        amount = deal_data["amount"]
        currency = deal_data["currency"]
        payment_method = deal_data["payment_method"]
        deal_link = generate_random_link()
        deal_id = deal_link.split("deal-")[-1]
        deals[deal_id] = {
            "seller_id": user_id,
            "amount": amount,
            "currency": currency,
            "description": description,
            "payment_method": payment_method,
            "status": "created",
            "buyer_id": None
        }
        save_deals(deals)
        deal_created_text = TEXTS[language]["deal_created"].format(amount=amount, currency=currency, description=description, deal_link=deal_link)
        deal_created_keyboard = [
            [InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]
        ]
        deal_created_reply_markup = InlineKeyboardMarkup(deal_created_keyboard)
        context.user_data.pop('awaiting_description', None)
        logger.info(f"{username} created deal #{deal_id} for {amount} {currency}")
        await update.message.reply_text(deal_created_text, reply_markup=deal_created_reply_markup)
    elif 'awaiting' in context.user_data:
        user_input = update.message.text
        if context.user_data['awaiting'] == "ton_wallet":
            if validate_ton_wallet(user_input):
                user_data[user_id]['ton_wallet'] = user_input
                save_user_data(user_data)
                await update.message.reply_text(TEXTS[language]["ton_saved"].format(ton_wallet=user_input))
                logger.info(f"{username} saved TON wallet")
            else:
                await update.message.reply_text(TEXTS[language]["ton_invalid"])
                return
        elif context.user_data['awaiting'] == "card":
            if validate_card_number(user_input):
                user_data[user_id]['card'] = user_input
                save_user_data(user_data)
                await update.message.reply_text(TEXTS[language]["card_saved"].format(card=user_input))
                logger.info(f"{username} saved card details")
            else:
                await update.message.reply_text(TEXTS[language]["card_invalid"])
                return
        context.user_data.pop('awaiting', None)
    elif 'awaiting_support' in context.user_data and context.user_data['awaiting_support'] == user_id:
        description = update.message.text
        context.user_data['support_description'] = description
        language = user_data[user_id].get("language", "ru")
        await update.message.reply_text(f"Ваше сообщение отправлено в техподдержку. Ожидайте ответа.", reply_markup=InlineKeyboardMarkup([[InlineKeyboardButton(TEXTS[language]["button_back_to_menu"], callback_data="back_to_menu")]]))
        for admin_id in ADMIN_IDS:
            support_message = TEXTS[language]["new_support_message"].format(
                user_id=user_id,
                username=username,
                description=description
            )
            support_keyboard = [[InlineKeyboardButton(TEXTS[language]["button_reply"], callback_data=f"reply_support_{user_id}")]]
            support_reply_markup = InlineKeyboardMarkup(support_keyboard)
            try:
                await context.bot.send_message(chat_id=admin_id, text=support_message, reply_markup=support_reply_markup)
            except telegram.error.BadRequest as e:
                logger.error(f"Failed to send support message to {admin_id}: {e}")
        context.user_data.pop('awaiting_support', None)
    elif 'awaiting_reply' in context.user_data and user_id in ADMIN_IDS:
        reply_text = update.message.text
        user_id_to_reply = context.user_data['awaiting_reply']
        language = user_data[user_id_to_reply].get("language", "ru")
        try:
            await context.bot.send_message(chat_id=user_id_to_reply, text=f"Ответ от техподдержки: {reply_text}")
            await update.message.reply_text(TEXTS[language]["support_reply"].format(user_id=user_id_to_reply))
            for admin_id in ADMIN_IDS:
                if admin_id != user_id:
                    await context.bot.send_message(chat_id=admin_id, text=f"Запрос {user_id_to_reply} обработан админом {user_id}")
        except telegram.error.TelegramError as e:
            logger.error(f"Failed to send reply: {e}")
            await context.bot.send_message(chat_id=LOG_CHAT_ID, text=f"Ошибка при отправке ответа: {e}")
        context.user_data.pop('awaiting_reply', None)
    else:
        await update.message.reply_text(TEXTS[language]["select_action"])

async def error_handler(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    logger.error(f"Error occurred: {context.error}")
    try:
        await context.bot.send_message(chat_id=LOG_CHAT_ID, text=f"Ошибка: {context.error}")
    except telegram.error.TelegramError as e:
        logger.error(f"Failed to send error log to Telegram: {e}")

def main():
    logger.info("Bot started")
    try:
        application = Application.builder().token(TOKEN).build()

        application.add_handler(CommandHandler("start", start))
        application.add_handler(CommandHandler("get_chat_id", get_chat_id))
        application.add_handler(CallbackQueryHandler(button))
        application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_text))
        application.add_error_handler(error_handler)
        application.run_polling(allowed_updates=Update.ALL_TYPES)
    except Exception as e:
        logger.error(f"Error starting bot: {e}")
        try:
            application.bot.send_message(chat_id=LOG_CHAT_ID, text=f"Ошибка запуска бота: {e}")
        except:
            pass

if __name__ == "__main__":
    main()
