 **Sweet Minuette Wiki**

***
# Модули

Архитектура бота представляет из себя набор независимых модулей. Это позволяет более легче разрабатывать нововведения и отлаживать работу.
На данный момент бот содержит 8 модулей, 5 из которых занимаются обработкой команд.

На данной странице приведена документация по всем командным модулям бота

## **botcommands**

Модуль botcommands содержит неупорядоченные команды бота. Те, которые не удается систематизировать по какому-либо критерию. Сюда также попадают самые базовые и простые команды

### botcommands.hello

/hello - возвращает сообщение "world"

`>/hello` - пример использования

Код:

    async def hello(self, inter):
        await inter.send("world")
        log(f"{inter.author.name} used /hello")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/b2a85606-4593-4582-a5cd-22545195a8c5)

Консольный вывод:

`09:00:31 LOG:	arkain123 used /hello`

***

### botcommands.roll

/roll {*, dice} - возвращает результат прокидывания кубика. Максимальный размер кубика берется за dice. Разрешается передавать несколько параметров dice

`>/roll 20 20` - пример использования

Код:

        async def roll(self, inter, *, dice):
        log(f"{inter.author} used /roll " + dice)
        try:
            inputs = dice.split()
            outputs = []
            rollsum = 0
            for i in range(len(inputs)):
                inputs[i] = int(inputs[i])
                if inputs[i] > 0:
                    result = random.randint(1, int(inputs[i]))
                    outputs.append(str(result))
                    rollsum += result
                else:
                    await inter.send(f"Указывайте числа больше нуля! Мне придётся пропустить '{inputs[i]}'")
                    warning(f"/roll was used with incorrect parameters: negative number")

            if len(inputs) > 1:
                await inter.send(f"{inter.author.mention}, выпало {'+'.join(outputs)}=**{rollsum}**")
            else:
                await inter.send(f"{inter.author.mention}, выпало **{outputs[0]}**")
        except ValueError:
            await inter.send("Используйте только числа!")
            warning(f"/roll was used with incorrect parameters: string")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/32609ada-10d0-40dc-abf2-73b246280c05)

Консольный вывод:

`09:04:14 LOG:	arkain123 used /roll 20 20`

***

## debug

Модуль debug предназначен для проверки работоспособности бота на стороне разработчика. Здесь находятся команды позволяющие взаимодействовать со всеми модулями.

### debug.ping

/ping - возвращает информацию о подключенных модулях. В консоль показывает результат работы console_out

`>/ping` - пример использования

Код:

    async def ping(self, inter):
        log(f"{inter.author} used /ping")
        log(f"{inter.author} testing log message")
        warning(f"{inter.author} testing warning message")
        error(f"{inter.author} testing error message")
        if main.connections == main.nummodules:
            important(f"All modules connected!")
            await inter.send("Пинг успешен! Все модули активны. Проверьте консоль для большей информации")
        else:
            important(f"Detected unload modules!")
            await inter.send("Присутствуют неполадки в работе модулей. Проверьте консоль для большей информации")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/3d8f242c-e8ba-426b-9af7-f09cf7ac54f4)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/87626102-2c7f-4dc9-a91f-bc74eb7f6d0e)

***

### debug.load

/load {extension} - подгружает extension в бота

`>/load controller.debug` - пример использования

Код:

    async def load(self, ctx, extension):
        important(f"{ctx.author} used /load {extension}")
        try:
            self.bot.load_extension(extension)
            main.connections += 1
            important(f"COGS Module {extension} connected")
            await ctx.send(f"Модуль {extension} успешно загружен!")
        except disnake.ext.commands.errors.ExtensionNotFound:
            error(f"No connection to {extension}")
            await ctx.send(f"Не удалось загрузить модуль {extension} ({disnake.ext.commands.errors.ExtensionNotFound})")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/059a2814-4984-4231-8242-14cb7a925203)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/1e4e1e0a-8ca5-4099-8c39-cfc308494bc6)

***

### debug.unload

/unload {extension} - выгружает extension из бота

`>/unload controller.debug` - пример использования

Код:

    async def unload(self, ctx, extension):
        important(f"{ctx.author} used /unload {extension}")
        try:
            self.bot.unload_extension(extension)
            main.connections -= 1
            important(f"COGS Module {extension} disconnected")
            await ctx.send(f"Модуль {extension} успешно отключен!")
        except disnake.ext.commands.errors.ExtensionNotFound:
            error(f"{extension} not founded!")
            await ctx.send(f"Не удалось отключить модуль {extension} ({disnake.ext.commands.errors.ExtensionNotFound})")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/060f7cb8-4bf0-4a09-ae60-a764d230de73)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/feb730e0-5331-47b7-8c1b-c2107115c585)

***

### debug.reload

/reload {extension} - перезагружает {extension}

`>/reload controller.debug` - пример использования

Код:

    async def reload(self, ctx, extension):
        important(f"{ctx.author} used /reload {extension}")
        try:
            self.bot.reload_extension(extension)
            important(f"COGS Module {extension} reconnected")
            await ctx.send(f"Модуль {extension} успешно перезагружен!")
        except disnake.ext.commands.errors.ExtensionNotFound:
            error(f"{extension} not founded!")
            await ctx.send(f"Не удалось перезагрузить модуль {extension} ({disnake.ext.commands.errors.ExtensionNotFound})")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/78814d5e-38bc-48c6-9d8e-65426deaef9e)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/1120aea1-021c-4435-b6c0-b38b7d50f7de)

***

## testing

Модуль testing обрабатывает команды связанные с проверкой работы методов библиотеки disnake. Используется для разработки нововведений.

### testing.embedtest

/embedtest - показывает пример работы классов embed из classes

`>/embedtest` - пример использования

Код:

    async def embedtest(self, ctx):
        view = Button()
        embed = disnake.Embed(
            title=f"Embed title",
            description=f"description",
            color=0xfffff
        )
        await ctx.send(embed=embed, view=view)
        log(f"{ctx.author.name} used /embedtest")
        await view.wait()

        if view.value is None:
            await ctx.send("Кнопки не нажаты")
        elif view.value:
            await ctx.send("Зелёная кнопка нажата")
        else:
            await ctx.send("Красная кнопка нажата")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/b536306d-2311-4861-ad91-029a53fd93fb)

Консольный вывод:

`09:28:05 LOG:   arkain123 used /embedtest`

***

### testing.dropdowntest

/dropdowntest - показывает пример работы классов dropdown из classes

`>/dropdowntest` - пример использования

Код:

    async def dropdowntest(self, ctx):
        log(f"{ctx.author.name} used /dropdowntest")
        await ctx.send("Выберите, что желаете заказать:", view=DropdownView())

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/aae6b2af-6e11-47a3-b756-179dd996499a)

Консольный вывод:

`09:28:05 LOG:   arkain123 used /dropdowntest`

***

## mafia

Модуль mafia обрабатывает команды связанные с игрой Мафия. Здесь находится логика необходимая для игры

### mafia.join

/join - регистрирует пользователя для участия в игре Мафия

`>/join` - пример использования

Код:

    async def join(self, inter):
        log(f"{inter.author.name} used /join")
        if self.LEVEL == "PRESTART":
            if inter.author.id in self.regplayers.keys():
                await inter.send("Вы уже зарегистрированы в игре! Используйте `/leave` для выхода.")
                warning(f"FAIL: {inter.author.name} already registered!")
                return 0
            self.regplayers[inter.author.id] = Player(inter.author)
            log(f"{inter.author.name} added to regplayers")
            await self.generalchannel.channel.send(f"**{inter.author.name} зашел в игру**")
            await inter.author.add_roles(self.spectatorrole.role)
            log(f"role {self.spectatorrole.name} added to {inter.author.name}")
            await inter.author.add_roles(self.mafiarole.role)
            log(f"role {self.mafiarole.name} added to {inter.author.name}")
            self.regplayers[inter.author.id].role = "NONE"
            log(f"Assigned gamerole NONE to {inter.author}")
            await inter.send("Вы зарегистрировались в игре!")
        elif self.LEVEL == "NOTHING":
            await inter.send("Нет запущенных игр!")
            warning(f"FAIL: game wasn't started")
        else:
            await inter.send("Игра уже началась, если хотите зайти в наблюдатели, используйте `/spectate`")
            warning(f"FAIL: game was already started")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/570030f7-eea2-48dd-b91c-15d2bd3b2720)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/641708d7-9653-4133-8c5a-13540b779391)

***

### mafia.leave

/leave - позволяет пользователю выйти из игры Мафия

`>/leave` - пример использования

Код:

    async def leave(self, inter):
        # ГМ не может выходить до конца игры
        log(f"{inter.author.name} used /leave")
        if self.LEVEL != "NOTHING":
            if inter.author.id in self.regplayers.keys():
                await inter.author.remove_roles(self.mafiarole.role)
                log(f"removed role {self.mafiarole.role.name} from {inter.author.name}")
                await inter.author.remove_roles(self.spectatorrole.role)
                log(f"removed role {self.spectatorrole.role.name} from {inter.author.name}")
                await self.generalchannel.channel.send(f"**{inter.author.name} покинул игру**")
                # if self.regplayers[inter.author.id].role == "SPECTATOR":
                #     await inter.author.remove_roles(self.spectatorrole.role)
                #     log(f"removed role {self.spectatorrole.role.name} from {inter.author.name}")
                self.regplayers.pop(inter.author.id)
                log(f"removed {inter.author.name} from regplayers")
                await inter.send("Вы покинули игру Мафия")
                return 0
            await inter.send("Вам нечего покидать!")
            warning(f"FAIL: {inter.author.name} wasn't registered")
        else:
            await inter.send("Нет запущенных игр!")
            warning(f"FAIL: game wasn't started")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/db63dab9-4b02-4133-aade-85218b272b5a)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/f124511c-58ab-4922-a1ce-f16a2b4be587)

***

### mafia.spectate

/spectate - позволяет пользователю наблюдать за игрой Мафия

`>/spectate` - пример использования

Код:

    async def leave(self, inter):
        # ГМ не может выходить до конца игры
        log(f"{inter.author.name} used /leave")
        if self.LEVEL != "NOTHING":
            if inter.author.id in self.regplayers.keys():
                await inter.author.remove_roles(self.mafiarole.role)
                log(f"removed role {self.mafiarole.role.name} from {inter.author.name}")
                await inter.author.remove_roles(self.spectatorrole.role)
                log(f"removed role {self.spectatorrole.role.name} from {inter.author.name}")
                await self.generalchannel.channel.send(f"**{inter.author.name} покинул игру**")
                # if self.regplayers[inter.author.id].role == "SPECTATOR":
                #     await inter.author.remove_roles(self.spectatorrole.role)
                #     log(f"removed role {self.spectatorrole.role.name} from {inter.author.name}")
                self.regplayers.pop(inter.author.id)
                log(f"removed {inter.author.name} from regplayers")
                await inter.send("Вы покинули игру Мафия")
                return 0
            await inter.send("Вам нечего покидать!")
            warning(f"FAIL: {inter.author.name} wasn't registered")
        else:
            await inter.send("Нет запущенных игр!")
            warning(f"FAIL: game wasn't started")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/47b2321a-9ce7-4875-886d-3deacb4c32e7)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/2ddd01ee-0fe1-4fc4-9939-74dd8c550fdc)

***

### mafia.prestmafia

/prestmafia - запускает фазу регистрации игры Мафия

`>/prestmafia` - пример использования

Код:

    async def prestmafia(self, ctx):
        log(f"{ctx.author.name} used /prestmafia")
        if self.LEVEL == "NOTHING":

            await ctx.send("Очищаем кеш прошлой игры...")
            # Очищаем кеш прошлой игры
            self.regplayers.clear()
            log("regplayers cleared")
            self.aliveplayers.clear()
            log("aliveplayers cleared")
            self.mafiaplayers.clear()
            log("mafiaplayers cleared")
            self.LEVEL = "PRESTART"
            log(f"LEVEL := {self.LEVEL}")
            self.PHASE = "DAY"
            log(f"PHASE := {self.PHASE}")
            self.guild = ctx.guild
            log(f"guild := {self.guild.name}")
            self.GM = Player(ctx.author)
            log(f"GM := {self.GM.member.name}")

            # Создаём роли
            await ctx.send("Создаём роли...")
            await self.guild.create_role(name="GM")
            self.gmrole = Role(self.guild.roles[1])
            log(f"Role {self.guild.roles[1]} created")
            await self.guild.create_role(name="spectator")
            self.spectatorrole = Role(self.guild.roles[1])
            log(f"Role {self.guild.roles[1]} created")
            await self.guild.create_role(name="mfplayer")
            self.mafiarole = Role(self.guild.roles[1])
            log(f"Role {self.guild.roles[1]} created")
            await self.GM.member.add_roles(self.gmrole.role)

            # Создаём каналы
            await ctx.send("Создаём каналы...")
            await self.guild.create_category("MAFIA GENERAL", overwrites={
                self.guild.default_role: disnake.PermissionOverwrite(view_channel=False),
                self.gmrole.role: disnake.PermissionOverwrite(view_channel=True),
                self.spectatorrole.role: disnake.PermissionOverwrite(view_channel=True, add_reactions=False),
                self.mafiarole.role: disnake.PermissionOverwrite(view_channel=True)
            }, position=0)
            self.category = Category(self.guild.categories[1])
            log(f"created category {self.category.channel.name}")
            await self.guild.create_text_channel("general", category=self.category.channel, overwrites={
                self.guild.default_role: disnake.PermissionOverwrite(view_channel=False),
                self.gmrole.role: disnake.PermissionOverwrite(view_channel=True),
                self.spectatorrole.role: disnake.PermissionOverwrite(view_channel=True, send_messages=False, add_reactions=False),
                self.mafiarole.role: disnake.PermissionOverwrite(view_channel=True, send_messages=False, )
            }, position=0)
            self.generalchannel = Channel(self.category.channel.channels[0])
            log(f"created channel {self.generalchannel.channel.name}")
            await self.guild.create_text_channel("spectating", category=self.category.channel, overwrites={
                self.guild.default_role: disnake.PermissionOverwrite(view_channel=False),
                self.gmrole.role: disnake.PermissionOverwrite(view_channel=True),
                self.spectatorrole.role: disnake.PermissionOverwrite(view_channel=True, send_messages=True),
                self.mafiarole.role: disnake.PermissionOverwrite(view_channel=False)
            }, position=1)
            self.spectatorchannel = Channel(self.category.channel.channels[1])
            log(f"created channel {self.spectatorchannel.channel.name}")
            await self.guild.create_text_channel("commands", category=self.category.channel, overwrites={
                self.guild.default_role: disnake.PermissionOverwrite(view_channel=False),
                self.gmrole.role: disnake.PermissionOverwrite(view_channel=True),
                self.spectatorrole.role: disnake.PermissionOverwrite(view_channel=False),
                self.mafiarole.role: disnake.PermissionOverwrite(view_channel=False)
            }, position=2)
            self.commandschannel = Channel(self.category.channel.channels[2])
            log(f"created channel {self.commandschannel.channel.name}")
            await self.guild.create_voice_channel("voice", category=self.category.channel, overwrites={
                self.guild.default_role: disnake.PermissionOverwrite(view_channel=False, speak=False, use_voice_activation=False),
                self.gmrole.role: disnake.PermissionOverwrite(view_channel=True, speak=True, use_voice_activation=True),
                self.spectatorrole.role: disnake.PermissionOverwrite(view_channel=True, speak=False, use_voice_activation=False),
                self.mafiarole.role: disnake.PermissionOverwrite(view_channel=True, speak=True, use_voice_activation=True)
            }, position=3)
            self.voicechannel = Channel(self.category.channel.channels[3])
            log(f"created channel {self.voicechannel.channel.name}")

            # Рассылаем сообщения
            await ctx.send("Рассылаем сообщения...")
            await self.generalchannel.channel.send(f"{self.mafiarole.role.mention}, добро пожаловать в игру. Сейчас идёт **фаза регистрации**. Во время этой фазы ведущий набирает игроков. **Ждите начала игры!** Если вы передумали участвовать в игре - напишите `/leave`")
            await self.generalchannel.channel.send("Канал **general** предназначен для общения игроков во время дневной фазы. Этот канал видят также и наблюдатели. Мертвые игроки писать в него не могут!")
            await self.generalchannel.channel.send("Канал **spectating** канал предназначеный для мертвых игроков и наблюдателей. В этом чате вы можете спокойно раскрывать свою роль и обсуждать игровые моменты")
            await self.spectatorchannel.channel.send(f"{self.spectatorrole.role.mention} Этот канал предназначен для общения мертвых игроков и наблюдателей. **Старайтесь не мешать игре!**")
            await self.commandschannel.channel.send(f"{self.gmrole.role.mention} Команды и заметки, которые вам могут пригодиться во время игры пишите сюда.")
            # await ctx.guild.categories[1].channels[4].send(f"Поздравляю, вам всем выпала роль мафии. В этом чате вы будете переговариваться и договариваться о том, кого убить")

            await ctx.send("Готово!")
            await self.commandschannel.channel.send("Игра создана!")
            log("Game succesfully created!")
        else:
            await ctx.send("Игра уже создана")
            warning("FAIL: game already created")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/9488b6f4-1f74-43e6-9d84-101266795e08)

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/251c5a79-b571-45b4-887c-a6052c4d87f5)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/54a287c4-be5b-4b7c-b5ca-7d9f9bf26cba)

***

### mafia.stmafia

/stmafia - запускает игру Мафия в активной фазе. Использовать после команды mafia.prestmafia

`>/stmafia` - пример использования

Код:

    async def stmafia(self, ctx):
        if self.gmrole.role not in ctx.author.roles:
            await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
            warning(f"FAIL: Insufficent rights - {ctx.author.name}")
            return 0
        log(f"{ctx.author.name} used /stmafia")
        # Проверка на PRESTMAFIA
        if self.LEVEL == "PRESTART":
            # Проверка на количество игроков
            if len(self.prestplayers) < 4:
                await ctx.send(f"Не можем начать, слишком мало игроков: {len(self.prestplayers)}")
                warning(f"FAIL: Unable to start: Small players count! - {len(self.prestplayers)}")
                return 0

            await ctx.send("Начинаем игру...")
            # Удаляем у игроков роль наблюдателей и перемещаем их в словарь Prestplayers
            for player in self.regplayers:
                if self.regplayers[player].role == "NONE":
                    self.prestplayers[player] = self.regplayers[player]
                    await self.prestplayers[player].member.remove_roles(self.spectatorrole.role)
                    log(f"removed role {self.spectatorrole.name} from {self.prestplayers[player].name}")
                    log(f"{self.prestplayers[player].name} now a player")

            self.mafiacount = math.ceil(len(self.prestplayers) / 4)
            self.HEALID = 0
            log(f"HEALID := {self.HEALID}")
            self.LEVEL = "START"
            log(f"LEVEL := {self.LEVEL}")
            self.PHASE = "DAY"
            log(f"PHASE := {self.PHASE}")
            self.DAY = 0
            log(f"DAY := {self.DAY}")

            # Создаём персональные каналы
            await ctx.send("Создаём персональные каналы...")
            i = 0
            for player in self.prestplayers:
                await self.guild.create_text_channel(str(self.prestplayers[player].name), category=self.category.channel, overwrites={
                    self.guild.default_role: disnake.PermissionOverwrite(view_channel=False),
                    self.gmrole.role: disnake.PermissionOverwrite(view_channel=True),
                    self.spectatorrole.role: disnake.PermissionOverwrite(view_channel=False),
                    self.mafiarole.role: disnake.PermissionOverwrite(view_channel=False),
                    self.prestplayers[player].member: disnake.PermissionOverwrite(view_channel=True)
                }, position=3)
                self.personalchannels[player] = Channel(self.category.channel.channels[3+i])
                i += 1
                log(f"created personal channel {self.personalchannels[player]} for {self.prestplayers[player].name}")

            # Выдаём роли
            await ctx.send("Выдаём роли...")
            for i in range(self.mafiacount):
                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[1]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[1]} role to {self.aliveplayers[randomnum].name}")
            if len(self.aliveplayers) >= 4 & len(self.aliveplayers) <= 6:
                self.generate_mares(list(self.prestplayers.values()))
            elif len(self.aliveplayers) == 7:
                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[2]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[2]} role to {self.aliveplayers[randomnum].name}")

                self.generate_mares(list(self.prestplayers.values()))
            elif len(self.aliveplayers) >= 8 & len(self.aliveplayers) <= 10:
                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[2]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[2]} role to {self.aliveplayers[randomnum].name}")

                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[3]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[3]} role to {self.aliveplayers[randomnum].name}")

                self.generate_mares(list(self.prestplayers.values()))
            elif len(self.aliveplayers) > 10 & len(self.aliveplayers) <= 14:
                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[2]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[2]} role to {self.aliveplayers[randomnum].name}")

                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[3]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[3]} role to {self.aliveplayers[randomnum].name}")

                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[4]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[4]} role to {self.aliveplayers[randomnum].name}")

                self.generate_mares(list(self.prestplayers.values()))
            else:
                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[2]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[2]} role to {self.aliveplayers[randomnum].name}")

                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[3]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[3]} role to {self.aliveplayers[randomnum].name}")

                randomnum = random.choice(list(self.prestplayers))
                self.prestplayers[randomnum].role = self.ROLES[4]
                self.aliveplayers[randomnum] = self.prestplayers[randomnum]
                self.prestplayers.pop(randomnum)
                log(f"Assigned {self.ROLES[4]} role to {self.aliveplayers[randomnum].name}")

                self.generate_mares(list(self.prestplayers.values()))

            # Пишем участникам об их ролях
            await ctx.send("Рассылаем сообщения...")
            for playeri in self.aliveplayers:
                player = self.aliveplayers[playeri]
                log(f"{player.name} == {self.personalchannels[player.id].name}?")
                # if str(self.aliveplayers[i].name) == str(ctx.guild.categories[1].channels[3+i].name):
                if player.role == self.ROLES[0]:
                    await self.personalchannels[player.id].channel.send(f"{player.member.mention}, твоя роль - **Мирная кобылка**")
                if player.role == self.ROLES[1]:
                    await self.personalchannels[player.id].channel.send(f"{player.member.mention}, твоя роль - **Алмазный пёс**")
                    self.mafiaplayers[player.id] = self.aliveplayers[player.id]
                    log(f"{self.mafiaplayers[player.id].name} was mafia! Added record to mafiaplayers dict")
                if player.role == self.ROLES[3]:
                    await self.personalchannels[player.id].channel.send(f"{player.member.mention}, твоя роль - **Медсестра**")
                if player.role == self.ROLES[2]:
                    await self.personalchannels[player.id].channel.send(f"{player.member.mention}, твоя роль - **Шериф**")
                if player.role == self.ROLES[4]:
                    await self.personalchannels[player.id].channel.send(f"{player.member.mention}, твоя роль - **Маньяк**")
                if player.role == self.ROLES[5]:
                    await self.personalchannels[player.id].channel.send(f"{player.member.mention}, твоя роль - **Помощник шерифа**")

            # Проверка необходимо ли создавать канал для общения мафии
            if len(self.aliveplayers) >= 8:
                await self.guild.create_text_channel("mafia channel", category=self.category.channel, overwrites={
                    self.guild.default_role: disnake.PermissionOverwrite(view_channel=False),
                    self.gmrole.role: disnake.PermissionOverwrite(view_channel=True),
                    self.spectatorrole.role: disnake.PermissionOverwrite(view_channel=False),
                    self.mafiarole.role: disnake.PermissionOverwrite(view_channel=False),
                }, position=3)
                self.mafiachannel = Channel(self.guild.channels[3])
                log(f"Channel {self.mafiachannel.name} was created!")
                for playeri in self.mafiaplayers:
                    player = self.mafiaplayers[playeri]
                    await self.mafiachannel.channel.set_permissions(self.guild.default_role, view_channel=False)
                    await self.mafiachannel.channel.set_permissions(self.mafiarole.role, view_channel=False)
                    await self.mafiachannel.channel.set_permissions(self.spectatorrole.role, view_channel=False)
                    await self.mafiachannel.channel.set_permissions(self.gmrole.role, send_messages=True, view_channel=True)
                    await self.mafiachannel.channel.set_permissions(player.member, send_messages=True, view_channel=True)

            await self.generalchannel.channel.send("Игра началась")
            await self.commandschannel.channel.send("Game Started!")
            log("Game succesfully started")

        elif self.LEVEL == "START":
            await ctx.send("Игра уже началась")
            warning("FAIL: game already started!")
        else:
            await ctx.send("Для начала запустите регистрацию - `/prestmafia`")
            warning("FAIL: game wasn't created")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/f53e0a77-ff25-4731-960c-b47e6e0df706)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/e674d34b-3cff-4483-85fd-921debdc4002)

***

### mafia.next

/next - позволяет пользователю наблюдать за игрой Мафия

`>/next` - пример использования

Код:

    async def next(self, ctx):
        log(f"{ctx.author.name} used /next")
        if self.LEVEL == "START":
            # Проверка на роль ГМ-а
            if self.gmrole.role in ctx.author.roles:

                # Проверка не закончена ли игра
                if (len(self.aliveplayers) <= len(self.mafiaplayers)) or (len(self.mafiaplayers) == 0):
                    log(f"Game ended!")
                    if len(self.mafiaplayers) == 0:
                        await self.generalchannel.channel.send(f"{self.mafiarole.role.mention}, наши поздравления! **Победа мирных кобылок за {self.DAY} дней!!**")
                    else:
                        await self.generalchannel.channel.send(f"{self.mafiarole.role.mention}, у вас не получилось спастись от геноцида алмазных псов... **Победа алмазных псов за {self.DAY} дней!!**")

                    await self.generalchannel.channel.send(f"**Остались в живых:**")

                    for playeri in self.aliveplayers:
                        player = self.aliveplayers[playeri]
                        player.days += 1
                        if player.role == self.ROLES[0]:
                            await self.generalchannel.channel.send(
                                f"{player.member.mention} - **Мирная кобылка**")
                        if player.role == self.ROLES[1]:
                            await self.generalchannel.channel.send(
                                f"{player.member.mention} - **Алмазный пёс**")
                        if player.role == self.ROLES[2]:
                            await self.generalchannel.channel.send(
                                f"{player.member.mention} - **Шериф**")
                        if player.role == self.ROLES[3]:
                            await self.generalchannel.channel.send(
                                f"{player.member.mention} - **Медсестра**")
                        if player.role == self.ROLES[4]:
                            await self.generalchannel.channel.send(
                                f"{player.member.mention} - **Маньяк**")
                        if player.role == self.ROLES[5]:
                            await self.generalchannel.channel.send(
                                f"{player.member.mention} - **Помощник шерифа**")

                    # Открытие каналов на конец игры
                    await self.generalchannel.channel.set_permissions(self.mafiarole.role, view_channel=True, send_messages=True)
                    await self.generalchannel.channel.set_permissions(self.spectatorrole.role, view_channel=True, send_messages=True)
                    log(f"{self.generalchannel.name} unlocked!")
                    await self.spectatorchannel.channel.set_permissions(self.mafiarole.role, view_channel=True, send_messages=True)
                    await self.spectatorchannel.channel.set_permissions(self.spectatorrole.role, view_channel=True, send_messages=True)
                    log(f"{self.spectatorchannel.name} unlocked!")
                    await self.voicechannel.channel.set_permissions(self.mafiarole.role,
                                                                    view_channel=True,
                                                                    speak=True,
                                                                    use_voice_activation=True)
                    await self.voicechannel.channel.set_permissions(self.spectatorrole.role,
                                                                    view_channel=True,
                                                                    speak=True,
                                                                    use_voice_activation=True)
                    log(f"{self.voicechannel.name} unlocked!")

                    await ctx.send("Готово! Игра окончена!")
                    return 0

                if self.PHASE == "DAY":
                    self.PHASE = "NIGHT"
                    log(f"PHASE := {self.PHASE}")
                    await ctx.guild.categories[1].channels[0].send("**Наступает ночь...**")
                    await self.generalchannel.channel.set_permissions(self.mafiarole.role,
                                                                      send_messages=False,
                                                                      view_channel=True,
                                                                      add_reactions=False)
                    log(f"Locked channel: {self.generalchannel.name}")
                    await self.voicechannel.channel.set_permissions(self.mafiarole.role,
                                                                    view_channel=True,
                                                                    speak=False,
                                                                    use_voice_activation=False)
                    log(f"Locked channel: {self.voicechannel.name}")
                else:
                    self.PHASE = "DAY"
                    self.DAY += 1
                    log(f"DAY++")
                    log(f"PHASE := {self.PHASE}")
                    await ctx.guild.categories[1].channels[0].send("**Всходит солнце...**")
                    await ctx.guild.categories[1].channels[0].send(f"**Наступает __{self.DAY}__ день**")
                    await ctx.guild.categories[1].channels[0].send("На утро не проснулся(ись):")
                    for player in list(self.aliveplayers.values()):
                        if not player.alive:
                            log(f"{player.name} was killed!")
                            await self.generalchannel.channel.send(f"{player.member.mention} - был убит и прожил с нами {player.days} дней!")
                            await player.member.add_roles(self.spectatorrole.role)
                            log(f"Assigned {self.spectatorrole.name} role to {player.name}")
                            if player.role == self.ROLES[1]:
                                self.mafiaplayers.pop(player.id)
                                log(f"player {player.name} was pop-ed from mafiaplayers dict")
                                await self.mafiachannel.channel.set_permissions(player.member, view_channel=False)
                                log(f"Removed rights to view channel {self.mafiachannel.name} from {player.name}")
                            player.role = "SPECTATOR"
                            log(f"Assigned SPECTATOR gamerole to {player.name}")
                            self.aliveplayers.pop(player.id)
                            log(f"player {player.name} was pop-ed from aliveplayers dict")
                        else:
                            player.days += 1
                    await self.generalchannel.channel.set_permissions(self.mafiarole.role,
                                                                      send_messages=True,
                                                                      view_channel=True,
                                                                      add_reactions=True)
                    log(f"Unlocked channel: {self.generalchannel.name}")
                    await self.voicechannel.channel.set_permissions(self.mafiarole.role,
                                                                    view_channel=True,
                                                                    speak=True,
                                                                    use_voice_activation=True)
                    log(f"Unlocked channel: {self.voicechannel.name}")
                await ctx.send(f"Готово! Наступает {self.PHASE}")
                log(f"Successfully changed phase to {self.PHASE}!")
            else:
                await ctx.send("У вас недостаточно прав для этого действия! Вы должны быть ведущим игры!")
                warning(f"FAIL: Insufficent rights - {ctx.author.name}")
        elif self.LEVEL == "PRESTART":
            await ctx.send("Игра еще не запущена! Используйте `/stmafia`")
            warning("FAIL: Game wasn't started")
        else:
            await ctx.send("Игра еще не создана! Используйте `/prestmafia`")
            warning("FAIL: Game wasn't created")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/cfb97ff9-08dc-4e47-ba62-fe4f98ccf9c4)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/fb452c45-6b3f-4fc1-a112-0583b2ed4d87)

***

### mafia.kill

/kill {k_id} - убить игрока

`>/kill 1125867038649360496` - пример использования

Код:

    async def kill(self, ctx, k_id):
        log(f"{ctx.author.name} used /kill")
        if self.LEVEL == "START":
            # Проверка на права
            if self.gmrole.role in ctx.author.roles:
                self.aliveplayers[k_id].alive = False
                log(f"Attempting to kill {self.aliveplayers[k_id].name}!")
            else:
                await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
                warning(f"FAIL: Insufficent rights - {ctx.author.name}")
        elif self.LEVEL == "PRESTART":
            await ctx.send("Нет запущенных игр! Используйте `/stmafia`!")
            warning("FAIL: game wasn't started!")
        else:
            await ctx.send("Нет созданных игр! Используйте `/prestmafia`!")
            warning("FAIL: game wasn't created!")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/8e1b5ce6-42a8-4474-9cee-7e9537a0ca8f)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/275a679e-5669-421a-ab50-6752b327c844)

***

### mafia.execute

/execute {e_id} - казнить игрока

`>/execute 1125867038649360496` - пример использования

Код:

    async def execute(self, ctx, e_id):
        log(f"{ctx.author.name} used /execute")
        if self.LEVEL == "START":
            # Проверка на права
            if self.gmrole.role in ctx.author.roles:
                self.aliveplayers[e_id].alive = False
                await self.generalchannel.channel.send(
                    f"Игрок {self.aliveplayers[e_id].mention} был казнён! Игрок прожил с нами {self.aliveplayers[e_id].days} дней!")
                # TODO: Добавить объявление роли при казни?
                log(f"{self.aliveplayers[e_id].name} was executed!")
                await self.aliveplayers[e_id].member.add_roles(self.spectatorrole.role)
                log(f"Assigned {self.spectatorrole.name} role to {self.aliveplayers[e_id].name}")
                if self.aliveplayers[e_id].role == self.ROLES[1]:
                    self.mafiaplayers.pop(e_id)
                    log(f"player {self.aliveplayers[e_id].name} was pop-ed from mafiaplayers dict")
                    await self.mafiachannel.channel.set_permissions(self.aliveplayers[e_id].member, view_channel=False)
                    log(f"Removed rights to view channel {self.mafiachannel.name} from {self.aliveplayers[e_id].name}")
                self.aliveplayers[e_id].role = "SPECTATOR"
                log(f"Assigned SPECTATOR gamerole to {self.aliveplayers[e_id].name}")
                self.aliveplayers.pop(e_id)
                log(f"player {self.aliveplayers[e_id].name} was pop-ed from aliveplayers dict")
            else:
                await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
                warning(f"FAIL: Insufficent rights - {ctx.author.name}")
        elif self.LEVEL == "PRESTART":
            await ctx.send("Нет запущенных игр! Используйте `/stmafia`!")
            warning("FAIL: game wasn't started!")
        else:
            await ctx.send("Нет созданных игр! Используйте `/prestmafia`!")
            warning("FAIL: game wasn't created!")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/ddb95d36-b675-4e6c-b254-3440fd862b2d)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/7ae6af07-8890-4a84-b3ad-387e558d27c4)

***

### mafia.heal

/heal {h_id} - вылечить игрока

`>/heal 1125867038649360496` - пример использования

Код:

    async def heal(self, ctx, h_id):
        log(f"{ctx.author.name} used /heal")
        if self.LEVEL == "START":
            # Проверка на права
            if self.gmrole.role in ctx.author.roles:
                log(f"Attempting to heal {self.aliveplayers[h_id].name}!")
                if h_id == self.HEALID:
                    ctx.send("Игрок уже был вылечен прошлый раз!")
                else:
                    self.aliveplayers[h_id].alive = True
                    self.HEALID = h_id
            else:
                await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
                warning(f"FAIL: Insufficent rights - {ctx.author.name}")
        elif self.LEVEL == "PRESTART":
            await ctx.send("Нет запущенных игр! Используйте `/stmafia`!")
            warning("FAIL: game wasn't started!")
        else:
            await ctx.send("Нет созданных игр! Используйте `/prestmafia`!")
            warning("FAIL: game wasn't created!")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/36f7ba7c-6f1c-46de-bb71-2eaa913500e6)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/b6a14b89-f801-4487-a59d-58ec748d64b4)

***

### mafia.inspect

/inspect {i_id} - проверить игрока

`>/inspect 1125867038649360496` - пример использования

Код:

    async def inspect(self, ctx, i_id):
        log(f"{ctx.author.name} used /inspect")
        if self.LEVEL == "START":
            if self.gmrole.role in ctx.author.roles:
                if self.aliveplayers[i_id].role == self.ROLES[1] or self.aliveplayers[i_id].role == self.ROLES[4]:
                    await ctx.send(f"{self.aliveplayers[i_id].name} играет за сторону псов!")
                    log(f"{self.aliveplayers[i_id].name} playing for dogs")
                else:
                    await ctx.send(f"{self.aliveplayers[i_id].name} играет за сторону кобылок!")
                    log(f"{self.aliveplayers[i_id].name} playing for mares")
            else:
                await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
                warning(f"FAIL: Insufficent rights - {ctx.author.name}")
        elif self.LEVEL == "PRESTART":
            await ctx.send("Нет запущенных игр! Используйте `/stmafia`!")
            warning("FAIL: game wasn't started!")
        else:
            await ctx.send("Нет созданных игр! Используйте `/prestmafia`!")
            warning("FAIL: game wasn't created!")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/d077e5a8-42da-4d14-89ce-bc011dfb8301)

Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/698ac8ec-81b6-4957-b7ab-475e8784066c)

***

### mafia.endmafia

/endmafia - завершить игру Мафия и удалить все связанные роли и каналы

`>/endmafia` - пример использования

Код:

    async def endmafia(self, ctx):
        log(f"{ctx.author.name} used /endmafia")
        if self.LEVEL == "START" or self.LEVEL == "PRESTART":
            if self.gmrole.role in ctx.author.roles:
                self.LEVEL = "NOTHING"
                log(f"LEVEL := {self.LEVEL}")
                self.PHASE = "DAY"
                log(f"PHASE := {self.PHASE}")
                await self.mafiarole.role.delete()
                log(f"mafiarole deleted")
                await self.spectatorrole.role.delete()
                log(f"spectator deleted")
                await self.gmrole.role.delete()
                log(f"gm deleted")
                for channel in self.category.channel.channels:
                    log(f"{channel.name} deleted")
                    await channel.delete()
                log(f"{self.category.channel.name} deleted")
                await self.category.channel.delete()
                await ctx.send("Игра остановлена")
                log("game ended successfully")
            else:
                await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
                warning(f"FAIL: Insufficent rights - {ctx.author.name}")
        else:
            await ctx.send("Нет созданных игр! Используйте `/prestmafia`!")
            warning("FAIL: game wasn't created!")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/601b1307-c287-4a0c-bd52-d38415b7002d)

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/1a7ee8d6-7524-400d-ab82-1082fb40a975)


Консольный вывод:

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/53f6ca00-a163-4e7c-bf89-4178e308cf46)

***

### mafia.status

/status - подробная информация об игре Мафия

`>/status` - пример использования

Код:

    async def status(self, ctx):
        log(f"{ctx.author.name} used /status")
        if self.LEVEL == "NOTHING":
            await ctx.send("Нет созданных игр")
            warning("FAIL: no existed games!")
            return 0
        log(f"{ctx.author} used /status")
        if self.gmrole.role in ctx.author.roles:
            await ctx.send(f'''mafiarole = {self.mafiarole.name}
        gmrole = {self.gmrole.name}
        spectatorrole = {self.spectatorrole.name}
        guild = {self.guild.name}            
        GM = {self.GM.name}
        generalchannel = {self.generalchannel.name}
        commandschannel = {self.commandschannel.name}
        spectatorchannel = {self.spectatorchannel.name}
        voicechannel = {self.voicechannel.name}
            ''')
            try:
                await ctx.send(f"mafiachannel = {self.mafiachannel.name}")
            except BaseException:
                await ctx.send("mafiachannel = NONE")
            await ctx.send(f'''category = {self.category.name}
        LEVEL = {self.LEVEL}
        PHASE = {self.PHASE}
        HEALID = {self.HEALID}
        **Personal channels:**''')
            for channeli in self.personalchannels:
                channel = self.personalchannels[channeli]
                await ctx.send(f"{channel.name}")

            await ctx.send("**Registered players:**")
            for playeri in self.regplayers:
                player = self.regplayers[playeri]
                await ctx.send(f"{player.name}")

            await ctx.send("**Prest players:**")
            for playeri in self.prestplayers:
                player = self.prestplayers[playeri]
                await ctx.send(f"{player.name}")

            await ctx.send("**Alive players:**")
            for playeri in self.aliveplayers:
                player = self.aliveplayers[playeri]
                await ctx.send(f"{player.name}")

            await ctx.send("**Mafia players:**")
            for playeri in self.mafiaplayers:
                player = self.mafiaplayers[playeri]
                await ctx.send(f"{player.name}")
        else:
            await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
            warning(f"FAIL: Insufficent rights - {ctx.author.name}")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/c2bd8b91-2ca6-4995-92a6-365f60ae7710)

Консольный вывод:

`10:11:06 LOG:   arkain123 used /status`

***

### mafia.check

/check {p_id} - посмотреть полную информацию по игроку с id {p_id}

`>/check 1125867038649360496` - пример использования

Код:

    async def check(self, ctx, p_id):
        log(f"{ctx.author} used /check")
        if self.gmrole.role in ctx.author.roles:
            await ctx.send(f"name = {self.regplayers[int(p_id)].name}")
            await ctx.send(f"role = {self.regplayers[int(p_id)].role}")
            await ctx.send(f"id = {self.regplayers[int(p_id)].id}")
            await ctx.send(f"days = {self.regplayers[int(p_id)].days}")
            await ctx.send(f"alive = {self.regplayers[int(p_id)].alive}")
        else:
            await ctx.send("Вы должны быть ведущим для исполнения данной команды!")
            warning(f"FAIL: Insufficent rights - {ctx.author.name}")

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/306ac76b-6a10-469f-a48f-a616ff417b3c)

Консольный вывод:

`10:09:56 LOG:   arkain123 used /check`

***

## eastereggs

Модуль eastereggs обрабатывает команды связанные с вызовом пасхалок. Эти команды не показываются в списке слэш-комманд и требуют или знать их, или прочитки этой документации.

### eastereggs.amogus

/amogus - выводит в чат изображение

`>/amogus` - пример использования

Код:

    async def amogus(self, ctx):
        log(f"{ctx.author.name} used /amogus")
        await ctx.send(f'''<изображение амогуса>''')

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/125a02d9-106b-479d-b08c-25cf44873e30)

Консольный вывод:

`09:44:51 LOG:   arkain123 used /amogus`

***

### eastereggs.sus

/sus - выводит в чат изображение

`>/sus` - пример использования

Код:

    async def sus(self, ctx):
        log(f"{ctx.author.name} used /sus")
        await ctx.send(f'''<изображение амогуса>''')

![изображение](https://github.com/arkain123/Sweet-Minuette-Bot/assets/90475819/4d53a279-1d81-4af9-bbf6-b379258374fd)

Консольный вывод:

`09:46:32 LOG:   arkain123 used /sus`

***

## classes

В модуле classes описаны классы для работы вложений. Пример приведен в команде debug.embedtest и debug.dropdowntest.

    class Button(disnake.ui.View):
        def __init__(self):
            super().__init__(timeout=10.0)
            self.value = Optional[bool]

        @disnake.ui.button(label="Green Button", style=disnake.ButtonStyle.green, emoji="🤫")
        async def green_button(self, inter: disnake.CommandInteraction):
            await inter.send("Кнопка нажата!")
            self.value = True
            self.stop()

        @disnake.ui.button(label="Red Button", style=disnake.ButtonStyle.red, emoji="🤫")
        async def red_button(self, inter: disnake.CommandInteraction):
            await inter.send("Кнопка нажата!")
            self.value = False
            self.stop()


    class Dropdown(disnake.ui.StringSelect):

        def __init__(self):
            options = [
                disnake.SelectOption(label="Burger", description="Очень сочный!", emoji="🍔"),
                disnake.SelectOption(label="Sushi", description="Тают во рту!", emoji="🍣"),
                disnake.SelectOption(label="Pizza", description="Тянущийся сыр!", emoji="🍕")
            ]

            super().__init__(
                placeholder="MENU",
                min_values=1,
                max_values=2,
                options=options
            )

        async def callback(self, inter: disnake.MessageInteraction):
            await inter.response.send_message(f"Вы заказали {self.values[0]}. Ожидайте доставки!")


    class DropdownView(disnake.ui.View):

        def __init__(self):
            super().__init__()
            self.add_item(Dropdown())

## console_out

Модуль предназначенный для форматирования сообщений в консоли. Предназначается для более удобного логирования.

    def connected():
        important("Module Console_out connected")
        return 1


    def log(out_message):
        base = f"{time.strftime('%H:%M:%S')} LOG:\t"
        print(colored(base + out_message, 'white'))


    def important(out_message):
        base = f"{time.strftime('%H:%M:%S')} IMPORTANT:\t"
        print(colored(base + out_message, 'blue'))


    def warning(out_message):
        base = f"{time.strftime('%H:%M:%S')} WARNING:\t"
        print(colored(base + out_message, 'yellow'))


    def error(out_message):
        base = f"{time.strftime('%H:%M:%S')} ERROR:\t\t"
        print(colored(base + out_message, 'red'))