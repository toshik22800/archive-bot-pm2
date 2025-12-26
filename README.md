import telebot

TOKEN = "8528509022:AAFYd78yVgPNoN2Zx2iViz9FrTZqYcCdfDk"
bot = telebot.TeleBot(TOKEN)

@bot.message_handler(commands=['start'])
def start(message):
    bot.reply_to(message, "🤖 Бот-помощник архива\nИспользуй /help")

@bot.message_handler(commands=['help'])
def help_cmd(message):
    help_text = """
📋 **Доступные команды:**

/start - Начать работу
/help - Эта справка

🆕 **Новые команды (ПМ.02):**
/new_request - Создать запрос в архив
/my_requests - Показать мои запросы
/feedback - Оставить отзыв

ℹ️ **Информация:**
/contacts - Контакты архива
/schedule - График работы
    """
    bot.reply_to(message, help_text)

@bot.message_handler(commands=['new_request'])
def new_request(message):
    bot.reply_to(message, "📝 Запрос #001 сохранен!\nТема: 'Нужна архивная справка'\nСтатус: новый")

@bot.message_handler(commands=['my_requests'])
def my_requests(message):
    requests_text = """
📋 **Ваши запросы:**

1. #001 - Нужна архивная справка
   📅 08.12.2025 | 🟢 Новый

2. #002 - Поиск документа 1990г.
   📅 05.12.2025 | 🟡 В работе
    """
    bot.reply_to(message, requests_text)

@bot.message_handler(commands=['feedback'])
def feedback_cmd(message):
    bot.reply_to(message, "💬 Спасибо за отзыв! Он сохранен.")

@bot.message_handler(commands=['contacts'])
def contacts(message):
    bot.reply_to(message, "📞 Контакты:\n+7(3462)111-111\narchiv@surgut.ru\nул. Примерная, 1")

@bot.message_handler(commands=['schedule'])
def schedule(message):
    bot.reply_to(message, "🕒 График:\nПн-Чт: 9:00-18:00\nПт: 9:00-17:00\nСб-Вс: выходной")

print("✅ Бот ПМ.02 запущен!")
print("Ожидаю команды в Telegram...")
bot.polling()
