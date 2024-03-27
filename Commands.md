 **Sweet Minuette Wiki**

***
# Модули
## **botcommands**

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

## eastereggs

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