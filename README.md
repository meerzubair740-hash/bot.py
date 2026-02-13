# bot.pyimport sqlite3
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

TOKEN = "8305402584:AAEJTi0Q5FyN9wjTP8Y05T4iaeqd9A-ievY"
CHANNEL_USERNAME = "@Aromatic_01"
ADMIN_ID = 6205869931
BOT_USERNAME = "Pyramid_free_stars_bot"

conn = sqlite3.connect("database.db", check_same_thread=False)
cursor = conn.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS users (
    user_id INTEGER PRIMARY KEY,
    referrals INTEGER DEFAULT 0
)
""")
conn.commit()


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id

    # Force Join Check
    member = await context.bot.get_chat_member(CHANNEL_USERNAME, user_id)
    if member.status not in ["member", "administrator", "creator"]:
        await update.message.reply_text(f"❌ Please join channel first: {CHANNEL_USERNAME}")
        return

    referrer_id = None
    if context.args:
        try:
            referrer_id = int(context.args[0])
        except:
            referrer_id = None

    cursor.execute("SELECT * FROM users WHERE user_id=?", (user_id,))
    user_exists = cursor.fetchone()

    if not user_exists:
        cursor.execute("INSERT INTO users (user_id) VALUES (?)", (user_id,))
        conn.commit()

        if referrer_id and referrer_id != user_id:
            cursor.execute(
                "UPDATE users SET referrals = referrals + 1 WHERE user_id=?",
                (referrer_id,)
            )
            conn.commit()

    referral_link = f"https://t.me/{BOT_USERNAME}?start={user_id}"

    await update.message.reply_text(
        f"🎉 Welcome!\n\n"
        f"👥 Invite 5 friends to unlock your gift!\n\n"
        f"🔗 Your referral link:\n{referral_link}\n\n"
        f"Use /myref to check your referrals."
    )


async def myref(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    cursor.execute("SELECT referrals FROM users WHERE user_id=?", (user_id,))
    data = cursor.fetchone()

    count = data[0] if data else 0

    if count >= 5:
        message = f"🎁 Congratulations! Gift unlocked!\n\nTotal referrals: {count}"
    else:
        message = f"👥 Your total referrals: {count}\nInvite {5-count} more to unlock gift 🎁"

    await update.message.reply_text(message)


async def leaderboard(update: Update, context: ContextTypes.DEFAULT_TYPE):
    cursor.execute("SELECT user_id, referrals FROM users ORDER BY referrals DESC LIMIT 10")
    top_users = cursor.fetchall()

    text = "🏆 Leaderboard\n\n"
    rank = 1
    for user_id, referrals in top_users:
        text += f"{rank}. {user_id} - {referrals} invites\n"
        rank += 1

    await update.message.reply_text(text)


async def admin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id != ADMIN_ID:
        await update.message.reply_text("❌ You are not admin.")
        return

    cursor.execute("SELECT COUNT(*) FROM users")
    total_users = cursor.fetchone()[0]

    await update.message.reply_text(
        f"👑 Admin Panel\n\n"
        f"Total Users: {total_users}"
    )


app = ApplicationBuilder().token(TOKEN).build()

app.add_handler(CommandHandler("start", start))
app.add_handler(CommandHandler("myref", myref))
app.add_handler(CommandHandler("leaderboard", leaderboard))
app.add_handler(CommandHandler("admin", admin))

app.run_polling()
