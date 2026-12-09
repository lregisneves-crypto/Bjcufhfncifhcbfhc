
--==================================================
-- PAINEL ADMIN PITER V3
-- WINDUI | EDITOR LUA | VERIFICAÇÃO | IDIOMAS
--==================================================

-- CONFIGURAÇÃO GEMINI
local GEMINI_API_KEY = "AQ.Ab8RN6K0cT6LIUxgZLxBsd2WswbKn5EOaB4F3PqexEuVSQZB5g"
local GEMINI_MODEL = "gemini-3.1-flash-lite-preview"

-- CONFIGURAÇÃO
local OWNER = "Torradinhosdeleite"
local PREFIX = "{sousey"
local SUFFIX = "}"

-- SERVIÇOS
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- WINDUI
local WindUI = loadstring(game:HttpGet(
    "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
))()

local Window = WindUI:CreateWindow({
    Title = "PAINEL ADMIN PITER",
    Icon = "star",
    Folder = "PiterAdmin",
    Size = UDim2.fromOffset(580, 460),
    Transparent = true,
    Resizable = false,
    SideBarWidth = 200,
    BackgroundImageTransparency = 0.42,
    HideSearchBar = true,
    ScrollBarEnabled = true
})

--==================================================
-- DADOS
--==================================================

local MyIdentifier = PREFIX ..
    tostring(math.random(1000, 9999)) .. SUFFIX

local Participants = {}
local EditorCode = ""
local AIRequest = ""
local ChatMessage = ""
local SelectedLanguage = "Português"

local Languages = {
    "Português", "English", "Español", "Français",
    "Deutsch", "Italiano", "日本語", "한국어",
    "中文", "Русский", "العربية", "हिन्दी",
    "Türkçe", "Polski", "Nederlands", "Svenska",
    "Norsk", "Dansk", "ไทย", "Bahasa Indonesia"
}

--==================================================
-- FUNÇÕES AUXILIARES
--==================================================

local function Notify(title, content)
    WindUI:Notify({
        Title = title,
        Content = content,
        Duration = 4
    })
end

local function RegisterParticipant(identifier)
    if type(identifier) ~= "string" then
        return
    end

    if identifier:match("^%{sousey%d%d%d%d%}$") then
        Participants[identifier] = true
    end
end

local function GetParticipantCount()
    local count = 0

    for _ in pairs(Participants) do
        count += 1
    end

    return count
end

--==================================================
-- ABA COMANDOS
--==================================================

local CommandsTab = Window:Tab({
    Title = "Comandos",
    Icon = "terminal"
})

local CommandsSection = CommandsTab:Section({
    Title = "Comandos pessoais"
})

local CommandList = {
    "verifique",
    "verifique all"
}

CommandsSection:Button({
    Title = "Verifique",
    Icon = "search",
    Callback = function()
        RegisterParticipant(MyIdentifier)

        Notify(
            "Verificação",
            "Seu painel foi identificado: " .. MyIdentifier
        )
    end
})

CommandsSection:Button({
    Title = "Verifique All",
    Icon = "users",
    Callback = function()
        RegisterParticipant(MyIdentifier)

        Notify(
            "Verifique All",
            "Solicitação local registrada. ID: " .. MyIdentifier
        )
    end
})

CommandsSection:Button({
    Title = "Mostrar participantes",
    Icon = "list",
    Callback = function()
        local result = {}

        for identifier in pairs(Participants) do
            table.insert(result, identifier)
        end

        Notify(
            "Participantes: " .. tostring(#result),
            table.concat(result, "\n")
        )
    end
})

--==================================================
-- ABA SERVIDORES ADMIN
--==================================================

local ServersTab = Window:Tab({
    Title = "Servidores Admin",
    Icon = "globe"
})

local ServersSection = ServersTab:Section({
    Title = "Painéis identificados"
})

ServersSection:Button({
    Title = "Atualizar lista",
    Icon = "refresh-cw",
    Callback = function()
        Notify(
            "Servidores Admin",
            "Identificadores locais: " ..
            tostring(GetParticipantCount())
        )
    end
})

--==================================================
-- ABA MENSAGENS
--==================================================

local MessagesTab = Window:Tab({
    Title = "Mensagens",
    Icon = "message-circle"
})

local MessagesSection = MessagesTab:Section({
    Title = "Mensagens locais"
})

MessagesSection:Input({
    Title = "Escrever mensagem",
    Placeholder = "Digite sua mensagem...",
    Callback = function(value)
        ChatMessage = value
    end
})

MessagesSection:Button({
    Title = "Enviar",
    Icon = "send",
    Callback = function()
        if ChatMessage == "" then
            Notify("Mensagens", "Digite uma mensagem.")
            return
        end

        Notify("Mensagem", "Mensagem preparada: " .. ChatMessage)
    end
})

--==================================================
-- ABA VERIFICAÇÃO
--==================================================

local VerifyTab = Window:Tab({
    Title = "Verificação",
    Icon = "scan"
})

local VerifySection = VerifyTab:Section({
    Title = "Identificação Piter"
})

VerifySection:Button({
    Title = "Gerar meu identificador",
    Icon = "fingerprint",
    Callback = function()
        RegisterParticipant(MyIdentifier)

        Notify("Seu identificador", MyIdentifier)
    end
})

VerifySection:Button({
    Title = "Copiar identificador",
    Icon = "copy",
    Callback = function()
        if setclipboard then
            setclipboard(MyIdentifier)
            Notify("Copiado", MyIdentifier)
        else
            Notify("Identificador", MyIdentifier)
        end
    end
})

--==================================================
-- ABA PITER AI
--==================================================

local AITab = Window:Tab({
    Title = "Piter AI",
    Icon = "bot"
})

local AISection = AITab:Section({
    Title = "Gemini AI"
})

AISection:Input({
    Title = "Pedido para a IA",
    Placeholder = "O que deseja criar?",
    Callback = function(value)
        AIRequest = value
    end
})

AISection:Button({
    Title = "Gerar código Lua",
    Icon = "sparkles",
    Callback = function()
        if AIRequest == "" then
            Notify("Piter AI", "Digite seu pedido.")
            return
        end

        Notify(
            "Piter AI",
            "Pedido preparado. A conexão Gemini precisa de um backend seguro."
        )
    end
})

--==================================================
-- ABA PESQUISA
--==================================================

local SearchTab = Window:Tab({
    Title = "Pesquisa",
    Icon = "search"
})

local SearchSection = SearchTab:Section({
    Title = "Pesquisar"
})

local SearchText = ""

SearchSection:Input({
    Title = "Pesquisar scripts ou informações",
    Placeholder = "Digite sua pesquisa...",
    Callback = function(value)
        SearchText = value
    end
})

SearchSection:Button({
    Title = "Pesquisar",
    Icon = "search",
    Callback = function()
        if SearchText == "" then
            Notify("Pesquisa", "Digite algo para pesquisar.")
            return
        end

        Notify("Pesquisa", "Pesquisa preparada: " .. SearchText)
    end
})

--==================================================
-- ABA EDITOR LUA
--==================================================

local EditorTab = Window:Tab({
    Title = "Editor Lua",
    Icon = "code"
})

local EditorSection = EditorTab:Section({
    Title = "Editor da IA"
})

EditorSection:Input({
    Title = "Código Lua",
    Placeholder = "Cole ou escreva o código aqui...",
    Callback = function(value)
        EditorCode = value
    end
})

EditorSection:Button({
    Title = "Copiar código",
    Icon = "copy",
    Callback = function()
        if EditorCode == "" then
            Notify("Editor", "O editor está vazio.")
            return
        end

        if setclipboard then
            setclipboard(EditorCode)
            Notify("Editor", "Código copiado.")
        end
    end
})

EditorSection:Button({
    Title = "Apagar código",
    Icon = "trash",
    Callback = function()
        EditorCode = ""
        Notify("Editor", "Código apagado.")
    end
})

EditorSection:Button({
    Title = "Validar código",
    Icon = "check",
    Callback = function()
        if EditorCode == "" then
            Notify("Editor", "Nenhum código para validar.")
            return
        end

        local compiler = loadstring

        if not compiler then
            Notify("Editor", "Validação indisponível neste ambiente.")
            return
        end

        local result, errorMessage = compiler(EditorCode)

        if result then
            Notify("Editor", "Sintaxe aparentemente válida.")
        else
            Notify("Erro Lua", tostring(errorMessage))
        end
    end
})

EditorSection:Button({
    Title = "Limpar saída",
    Icon = "eraser",
    Callback = function()
        Notify("Editor", "Saída limpa.")
    end
})

--==================================================
-- ABA CONFIGURAÇÕES
--==================================================

local SettingsTab = Window:Tab({
    Title = "Configurações",
    Icon = "settings"
})

local SettingsSection = SettingsTab:Section({
    Title = "Idioma do painel"
})

SettingsSection:Dropdown({
    Title = "Selecionar idioma",
    Values = Languages,
    Value = SelectedLanguage,
    Callback = function(value)
        SelectedLanguage = value
    end
})

SettingsSection:Button({
    Title = "Aplicar idioma",
    Icon = "languages",
    Callback = function()
        Notify(
            "Configurações",
            "Idioma selecionado: " .. SelectedLanguage ..
            ". Traduções completas ainda precisam ser adicionadas."
        )
    end
})

--==================================================
-- FINALIZAÇÃO
--==================================================

RegisterParticipant(MyIdentifier)

print("================================")
print("PAINEL ADMIN PITER V3 CARREGADO")
print("Identificador: " .. MyIdentifier)
print("================================")

Notify(
    "PAINEL ADMIN PITER",
    "Painel carregado com sucesso!"
)
