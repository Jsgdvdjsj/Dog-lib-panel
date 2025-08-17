# Botting the library 

```lua
local DogLib = loadstring(game:HttpGet("https://raw.githubusercontent.com/Jsgdvdjsj/Imperio-cachorro/refs/heads/main/Lib"))()
```



# The Gui

```lua
local Window = DogLib:CreateWindow({
    Name = "Meu Painel"
})
```



# the textbox

```lua
local TextBox = Window:CreateTextBox({
    Name = "Digite algo",
    TextDisappear = true,
    Callback = function(value)
        print("📩 Valor digitado: " .. value)
    end
})
```



# The button

```lua
local Button = Window:CreateButton({
    Name = "Meu Botão",
    Callback = function()
        print("🖱️ Botão clicado!")
    end
})
```
