import discord
from discord.ext import commands
import asyncio

bot = commands.Bot(command_prefix='!')

@bot.event
async def on_ready():
	print('The Bot is in development')
	print(bot.user.name)
	print(bot.user.id)
	print('Made By Lebon and His Team!')

@bot.command(pass_context=True)
async def cmds(ctx):
    embed = discord.Embed(title="!Pixes,!Ping")
    await bot.say(embed=embed)


@bot.command()
async def Pixes():
	await bot.say('The Bot is in development so you have to wait for the next update!')

@bot.command()
async def Ping():
	await bot.say('Pong! The bot is running at 34ms!')
	
