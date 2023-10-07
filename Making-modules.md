To make module you need:
License (optional)
Imports
Class
Commands

# Methods
Called on load 
```py
async def on_load(self):
```

Called on unload 
```py
async def on_unload(self):
```

Command handler, you can make it by using decorator or write "cmd" on the end
```py
@loader.command()
async def command(self, message: Message, args):  # args are optional

async def commandcmd(self, message: Message, args): # args are optional
```

Message handler
```py
async def commandcmd(self, message: Message):
```
