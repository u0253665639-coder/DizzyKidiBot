import os
import json
import random
import asyncio
import discord
from discord.ext import commands
from discord import Embed
from dotenv import load_dotenv

# --------------------------------------------------------------------
# ENV LADEN
# --------------------------------------------------------------------
load_dotenv()
TOKEN = os.getenv("MTQ0NjU0NjA1NjkxMjU3MjUwNw.GDwaq5.fxdx6-pbHKBJE5MccBfsuGn0yaN_K4RsdsAeN4")

# --------------------------------------------------------------------
# INTENTS
# --------------------------------------------------------------------
intents = discord.Intents.default()
intents.message_content = True
intents.members = True

bot = commands.Bot(command_prefix="!", intents=intents)

# --------------------------------------------------------------------
# DATENBANK (JSON)
# --------------------------------------------------------------------
if not os.path.exists("data.json"):
    with open("data.json", "w") as f:
        json.dump({"xp": {}, "coins": {}}, f, indent=4)

def load_data():
    with open("data.json", "r") as f:
        return json.load(f)

def save_data(data):
    with open("data.json", "w") as f:
        json.dump(data, f, indent=4)

# --------------------------------------------------------------------
# ON READY
# --------------------------------------------------------------------
@bot.event
async def on_ready():
    print(f"✅ {bot.user} ist online!")


# --------------------------------------------------------------------
# LEVELSYSTEM
# --------------------------------------------------------------------
@bot.event
async def on_message(message):
    if message.author.bot:
        return

    data = load_data()
    user_id = str(message.author.id)

    if user_id not in data["xp"]:
        data["xp"][user_id] = 0

    data["xp"][user_id] += random.randint(5, 15)
    save_data(data)

    await bot.process_commands(message)


@bot.command()
async def level(ctx, member: discord.Member = None):
    member = member or ctx.author
    user_id = str(member.id)
    data = load_data()

    xp = data["xp"].get(user_id, 0)
    lvl = xp // 100

    await ctx.send(f"⭐ **{member.name}**\nLevel: **{lvl}**\nXP: **{xp}**")


# --------------------------------------------------------------------
# ECONOMY
# --------------------------------------------------------------------
@bot.command()
async def coins(ctx, member: discord.Member = None):
    member = member or ctx.author
    data = load_data()
    user_id = str(member.id)

    coins_amount = data["coins"].get(user_id, 0)

    await ctx.send(f"💰 {member.name} hat **{coins_amount} Coins**")

@bot.command()
async def work(ctx):
    data = load_data()
    user_id = str(ctx.author.id)

    verdienst = random.randint(20, 80)

    data["coins"][user_id] = data["coins"].get(user_id, 0) + verdienst
    save_data(data)

    await ctx.send(f"🛠️ Du hast gearbeitet und **{verdienst} Coins** verdient!")


# --------------------------------------------------------------------
# TICKET SYSTEM
# --------------------------------------------------------------------
@bot.command()
async def ticket(ctx):
    guild = ctx.guild
    member = ctx.author

    channel = await guild.create_text_channel(f"ticket-{member.name}")

    await channel.send(f"🎫 Ticket für {member.mention} erstellt!\nBitte schildere dein Anliegen.")

    await ctx.send(f"🎟️ Ticket erstellt: {channel.mention}")


# --------------------------------------------------------------------
# FUN COMMANDS
# --------------------------------------------------------------------
@bot.command()
async def fake_nuke(ctx):
    await ctx.send("💣 **Starte Fake-Nuke…**")
    await asyncio.sleep(2)
    await ctx.send("🔥 *ERROR:* Fake-Nuke fehlgeschlagen. Server zu cringe-resistent.")

@bot.command()
async def würfel(ctx):
    await ctx.send(f"🎲 Du hast **{random.randint(1, 6)}** gewürfelt!")

@bot.command()
async def coinflip(ctx):
    await ctx.send(f"🪙 Ergebnis: **{random.choice(['Kopf', 'Zahl'])}**")

@bot.command()
async def insult(ctx, user: discord.Member = None):
    if user is None:
        user = ctx.author
    insults = [
        "Du bist der Grund, warum Ladekabel verschwinden.",
        "Ich glaub dein Gehirn hat Urlaub gemacht.",
        "Wenn cringe eine Sportart wäre, wärst du Weltmeister."
    ]
    await ctx.send(f"😈 {user.mention}: {random.choice(insults)}")


# --------------------------------------------------------------------
# INFO / UTILITY
# --------------------------------------------------------------------
@bot.command()
async def ping(ctx):
    await ctx.send(f"🏓 Pong! Latenz: **{round(bot.latency * 1000)}ms**")

@bot.command()
async def userinfo(ctx, member: discord.Member = None):
    member = member or ctx.author

    embed = Embed(title="Benutzerinfo", color=0x00ffcc)
    embed.add_field(name="Name", value=member.name)
    embed.add_field(name="ID", value=member.id)
    embed.add_field(name="Beitritt", value=member.joined_at.strftime("%d.%m.%Y"))
    embed.set_thumbnail(url=member.avatar)

    await ctx.send(embed=embed)


# --------------------------------------------------------------------
# MODERATION
# --------------------------------------------------------------------
@bot.command()
@commands.has_permissions(kick_members=True)
async def kick(ctx, member: discord.Member, *, reason="Kein Grund angegeben"):
    await member.kick(reason=reason)
    await ctx.send(f"👢 {member} wurde gekickt.")

@bot.command()
@commands.has_permissions(ban_members=True)
async def ban(ctx, member: discord.Member, *, reason="Kein Grund angegeben"):
    await member.ban(reason=reason)
    await ctx.send(f"🔨 {member} wurde gebannt.")

@bot.command()
@commands.has_permissions(manage_messages=True)
async def clear(ctx, amount: int = 5):
    await ctx.channel.purge(limit=amount)
    await ctx.send(f"🧹 {amount} Nachrichten gelöscht!", delete_after=3)


# --------------------------------------------------------------------
# START
# --------------------------------------------------------------------
bot.run(MTQ0NjU0NjA1NjkxMjU3MjUwNw.GDwaq5.fxdx6-pbHKBJE5MccBfsuGn0yaN_K4RsdsAeN4)
