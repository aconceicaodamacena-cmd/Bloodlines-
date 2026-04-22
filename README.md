-- ============================================
-- BLOODLINES STYLE - ADMIN PANEL (LÖVE2D)
-- Sistema de moedas: 100 por morte
-- Design sombrio e elegante
-- ============================================

-- Configurações da janela
local windowWidth = 800
local windowHeight = 600

-- Cores (tema sombrio - inspirado em Bloodlines)
local colors = {
    bg = {0.05, 0.05, 0.08, 1},        -- Fundo principal (preto suave)
    bgSecondary = {0.08, 0.08, 0.12, 1},
    bgTertiary = {0.12, 0.10, 0.15, 1},
    accent = {0.6, 0.2, 0.4, 1},        -- Roxo/sangue
    accentHover = {0.7, 0.3, 0.5, 1},
    text = {0.95, 0.9, 0.95, 1},
    textSecondary = {0.7, 0.65, 0.75, 1},
    danger = {0.8, 0.2, 0.2, 1},        -- Vermelho sangue
    success = {0.3, 0.7, 0.4, 1},
    gold = {0.85, 0.65, 0.2, 1},        -- Dourado para moedas
    border = {0.2, 0.15, 0.25, 1}
}

-- Estado da UI
local ui = {
    sidebarOpen = false,
    sidebarAnim = 0,
    players = {},
    filteredPlayers = {},
    searchText = "",
    selectedPlayer = nil,
    toast = {message = "", alpha = 0, timer = 0},
    hoverButton = false,
    totalCoins = 1250,  -- Moedas totais do admin
    floatingCoins = {}   -- Moedas flutuantes para animação
}

-- ============================================
-- SISTEMA DE MOEDAS (BLOODLINES STYLE)
-- VALOR FIXO: 100 MOEDAS POR MORTE
-- ============================================

-- Calcula moedas que o jogador dropa ao morrer (Sempre 100)
local function calculateDeathCoins(player)
    -- Valor fixo de 100 moedas por morte
    local totalCoins = 100
    
    return {
        total = totalCoins,
        isFixed = true
    }
end

-- Adiciona moeda flutuante para animação
local function addFloatingCoin(x, y, amount)
    table.insert(ui.floatingCoins, {
        x = x,
        y = y,
        amount = amount,
        alpha = 1,
        lifetime = 1.0,
        velocityY = -100,
        scale = 1
    })
end

-- Processa morte do jogador e concede 100 moedas
local function killPlayerAndSendToLobby(player, mouseX, mouseY)
    -- Calcula moedas (agora sempre 100)
    local coinDrop = calculateDeathCoins(player)
    
    -- Adiciona moedas ao total do admin
    ui.totalCoins = ui.totalCoins + coinDrop.total
    
    -- Cria moedas flutuantes no local do clique
    local coinX = mouseX or windowWidth/2
    local coinY = mouseY or windowHeight/2
    addFloatingCoin(coinX, coinY, coinDrop.total)
    
    -- Log simplificado no console (estilo Bloodlines)
    print(string.format("[Bloodlines] 💀 %s foi morto! +%d moedas", player.name, coinDrop.total))
    
    -- Notificação elegante
    ui.toast.message = string.format("💀 %s eliminado! +%d moedas", player.name, coinDrop.total)
    ui.toast.alpha = 1
    ui.toast.timer = 2.5
    
    -- Remove da lista ativa
    for i, p in ipairs(ui.players) do
        if p.id == player.id then
            table.remove(ui.players, i)
            break
        end
    end
    
    -- Atualiza lista filtrada
    filterPlayers()
end

-- ============================================
-- CARREGAMENTO DE DADOS
-- ============================================

local function loadPlayersFromServer()
    return {
        {id = 1001, name = "ShadowHunter", level = 42, status = "online", avatar = "S", kills = 156, deaths = 23},
        {id = 1002, name = "DragonSlayer", level = 38, status = "online", avatar = "D", kills = 98, deaths = 31},
        {id = 1003, name = "MageQueen", level = 55, status = "online", avatar = "M", kills = 234, deaths = 45},
        {id = 1004, name = "IronKnight", level = 29, status = "online", avatar = "I", kills = 67, deaths = 52},
        {id = 1005, name = "ElfArcher", level = 47, status = "online", avatar = "E", kills = 189, deaths = 38},
        {id = 1006, name = "NecroMancer", level = 63, status = "online", avatar = "N", kills = 312, deaths = 67},
        {id = 1007, name = "Paladin", level = 51, status = "online", avatar = "P", kills = 178, deaths = 29},
        {id = 1008, name = "AssassinX", level = 33, status = "online", avatar = "A", kills = 145, deaths = 41},
    }
end

-- ============================================
-- FUNÇÕES DE UI
-- ============================================

local function filterPlayers()
    if ui.searchText == "" then
        ui.filteredPlayers = ui.players
    else
        ui.filteredPlayers = {}
        local lowerSearch = string.lower(ui.searchText)
        for _, player in ipairs(ui.players) do
            if string.find(string.lower(player.name), lowerSearch, 1, true) then
                table.insert(ui.filteredPlayers, player)
            end
        end
    end
end

local function setSidebarState(open)
    ui.sidebarOpen = open
end

-- Desenha contador de moedas (estilo Bloodlines)
local function drawCoinCounter()
    local x = 20
    local y = 20
    
    -- Fundo
    love.graphics.setColor(colors.bgTertiary)
    love.graphics.rectangle("fill", x, y, 180, 50, 12, 12)
    
    -- Borda dourada
    love.graphics.setColor(colors.gold)
    love.graphics.setLineWidth(2)
    love.graphics.rectangle("line", x, y, 180, 50, 12, 12)
    
    -- Ícone de moeda
    love.graphics.setColor(colors.gold)
    love.graphics.circle("fill", x + 30, y + 25, 15)
    love.graphics.setColor(colors.bgSecondary)
    love.graphics.circle("fill", x + 30, y + 25, 10)
    love.graphics.setColor(colors.gold)
    love.graphics.print("💰", x + 22, y + 16)
    
    -- Valor
    love.graphics.setColor(colors.text)
    love.graphics.setFont(love.graphics.newFont(18))
    love.graphics.print(string.format("%d", ui.totalCoins), x + 60, y + 13)
    love.graphics.setFont(love.graphics.newFont(10))
    love.graphics.setColor(colors.textSecondary)
    love.graphics.print("moedas coletadas", x + 60, y + 33)
end

-- Desenha botão arredondado
local function drawButton(x, y, w, h, text, isHovered)
    local btnColor = isHovered and colors.accentHover or colors.accent
    love.graphics.setColor(btnColor)
    love.graphics.rectangle("fill", x, y, w, h, 12, 12)
    
    love.graphics.setColor(colors.text)
    local font = love.graphics.getFont()
    local textWidth = font:getWidth(text)
    local textHeight = font:getHeight()
    love.graphics.print(text, x + (w - textWidth)/2, y + (h - textHeight)/2)
end

-- Desenha TextBox
local function drawTextBox(x, y, w, h, text, isFocused)
    love.graphics.setColor(colors.bgTertiary)
    love.graphics.rectangle("fill", x, y, w, h, 8, 8)
    
    if isFocused then
        love.graphics.setColor(colors.accent)
        love.graphics.setLineWidth(2)
        love.graphics.rectangle("line", x, y, w, h, 8, 8)
    else
        love.graphics.setColor(colors.border)
        love.graphics.setLineWidth(1)
        love.graphics.rectangle("line", x, y, w, h, 8, 8)
    end
    
    love.graphics.setColor(colors.text)
    local displayText = text
    if text == "" and not isFocused then
        displayText = "🔍 Buscar ou /kill [nome]..."
        love.graphics.setColor(colors.textSecondary)
    end
    love.graphics.print(displayText, x + 10, y + (h - 16)/2)
end

-- Desenha moedas flutuantes
local function drawFloatingCoins()
    for i, coin in ipairs(ui.floatingCoins) do
        local alpha = coin.alpha * coin.lifetime
        love.graphics.setColor(colors.gold[1], colors.gold[2], colors.gold[3], alpha)
        
        local scale = 0.5 + (1 - coin.lifetime) * 0.5
        love.graphics.push()
        love.graphics.translate(coin.x, coin.y - (1 - coin.lifetime) * 50)
        love.graphics.scale(scale, scale)
        love.graphics.circle("fill", 0, 0, 12)
        love.graphics.setColor(colors.bgSecondary[1], colors.bgSecondary[2], colors.bgSecondary[3], alpha)
        love.graphics.circle("fill", 0, 0, 8)
        love.graphics.setColor(colors.gold[1], colors.gold[2], colors.gold[3], alpha)
        love.graphics.print("💰", -6, -8)
        love.graphics.pop()
    end
end

-- Desenha painel lateral
local function drawSidebar()
    local targetWidth = 380
    local currentWidth = ui.sidebarAnim * targetWidth
    
    if currentWidth <= 0 then return end
    
    -- Fundo
    love.graphics.setColor(colors.bgSecondary)
    love.graphics.rectangle("fill", windowWidth - currentWidth, 0, currentWidth, windowHeight)
    
    love.graphics.setColor(colors.border)
    love.graphics.setLineWidth(1)
    love.graphics.line(windowWidth - currentWidth, 0, windowWidth - currentWidth, windowHeight)
    
    -- Cabeçalho
    love.graphics.setColor(colors.bgTertiary)
    love.graphics.rectangle("fill", windowWidth - currentWidth, 0, currentWidth, 60)
    
    love.graphics.setColor(colors.text)
    love.graphics.print("🩸 Jogadores Online", windowWidth - currentWidth + 20, 20)
    
    -- Botão fechar
    local closeX = windowWidth - 40
    local closeY = 15
    love.graphics.setColor(colors.bgSecondary)
    love.graphics.rectangle("fill", closeX, closeY, 25, 25, 6, 6)
    love.graphics.setColor(colors.textSecondary)
    love.graphics.print("✕", closeX + 8, closeY + 4)
    
    -- Lista
    local listY = 80
    local itemHeight = 70
    local padding = 10
    
    for i, player in ipairs(ui.filteredPlayers) do
        local itemY = listY + (i-1) * (itemHeight + padding)
        
        if itemY < windowHeight - 50 then
            -- Fundo
            love.graphics.setColor(colors.bgTertiary)
            love.graphics.rectangle("fill", windowWidth - currentWidth + 10, itemY, currentWidth - 20, itemHeight, 10, 10)
            
            -- Avatar
            love.graphics.setColor(colors.accent)
            love.graphics.circle("fill", windowWidth - currentWidth + 40, itemY + itemHeight/2, 22)
            love.graphics.setColor(colors.text)
            love.graphics.print(player.avatar, windowWidth - currentWidth + 32, itemY + itemHeight/2 - 8)
            
            -- Nome
            love.graphics.setColor(colors.text)
            love.graphics.print(player.name, windowWidth - currentWidth + 75, itemY + 15)
            
            -- Info
            love.graphics.setColor(colors.textSecondary)
            love.graphics.print(string.format("Nv.%d | 💀 %d mortes", player.level, player.deaths), 
                windowWidth - currentWidth + 75, itemY + 35)
            
            -- VALOR FIXO DE 100 MOEDAS (Bloodlines Style)
            love.graphics.setColor(colors.gold)
            love.graphics.print("💰 +100", windowWidth - currentWidth + 75, itemY + 52)
            
            -- Botão kill
            local killX = windowWidth - 65
            local killY = itemY + 18
            love.graphics.setColor(colors.danger)
            love.graphics.rectangle("fill", killX, killY, 40, 35, 8, 8)
            love.graphics.setColor(colors.text)
            love.graphics.print("💀", killX + 12, killY + 8)
        end
    end
    
    if #ui.filteredPlayers == 0 then
        love.graphics.setColor(colors.textSecondary)
        love.graphics.printf("Nenhum jogador encontrado", 
            windowWidth - currentWidth + 20, windowHeight/2 - 50, 
            currentWidth - 40, "center")
    end
end

-- Desenha toast
local function drawToast()
    if ui.toast.alpha > 0 then
        love.graphics.setColor(colors.bgTertiary[1], colors.bgTertiary[2], colors.bgTertiary[3], ui.toast.alpha)
        local w = 350
        local h = 45
        local x = (windowWidth - w)/2
        local y = windowHeight - 80
        
        love.graphics.rectangle("fill", x, y, w, h, 20, 20)
        love.graphics.setColor(colors.text[1], colors.text[2], colors.text[3], ui.toast.alpha)
        love.graphics.print(ui.toast.message, x + 15, y + 14)
        
        ui.toast.alpha = ui.toast.alpha - 0.02
    end
end

-- ============================================
-- LÖVE2D CALLBACKS
-- ============================================

function love.load()
    love.window.setTitle("Bloodlines - Admin Console")
    love.window.setMode(windowWidth, windowHeight, {resizable=true, vsync=1})
    
    ui.players = loadPlayersFromServer()
    ui.filteredPlayers = ui.players
    
    love.graphics.setFont(love.graphics.newFont(14))
    
    ui.textBoxFocused = false
    ui.textBoxText = ""
    
    ui.coinTimer = 0
end

function love.update(dt)
    local targetAnim = ui.sidebarOpen and 1 or 0
    ui.sidebarAnim = ui.sidebarAnim + (targetAnim - ui.sidebarAnim) * 10 * dt
    
    if ui.toast.timer then
        ui.toast.timer = ui.toast.timer - dt
        if ui.toast.timer <= 0 then
            ui.toast.alpha = 0
            ui.toast.timer = nil
        end
    end
    
    for i = #ui.floatingCoins, 1, -1 do
        local coin = ui.floatingCoins[i]
        coin.lifetime = coin.lifetime - dt
        coin.y = coin.y + coin.velocityY * dt
        
        if coin.lifetime <= 0 then
            table.remove(ui.floatingCoins, i)
        end
    end
end

function love.draw()
    -- Gradiente sombrio
    for i = 0, windowHeight do
        local t = i / windowHeight
        local r = colors.bg[1] * (1 - t) + colors.bgSecondary[1] * t
        local g = colors.bg[2] * (1 - t) + colors.bgSecondary[2] * t
        local b = colors.bg[3] * (1 - t) + colors.bgSecondary[3] * t
        love.graphics.setColor(r, g, b, 1)
        love.graphics.line(0, i, windowWidth, i)
    end
    
    drawCoinCounter()
    
    local centerX = windowWidth/2
    local btnW = 280
    local btnH = 55
    
    love.graphics.setColor(colors.text)
    love.graphics.setFont(love.graphics.newFont(32))
    love.graphics.print("🩸 Bloodlines", centerX - 100, 70)
    
    love.graphics.setFont(love.graphics.newFont(14))
    love.graphics.setColor(colors.textSecondary)
    love.graphics.print("Sistema de recompensas - 100 moedas por eliminação", centerX - 190, 115)
    
    local btnX = centerX - btnW/2
    local btnY = 170
    local mouseX, mouseY = love.mouse.getPosition()
    local isHover = mouseX > btnX and mouseX < btnX + btnW and mouseY > btnY and mouseY < btnY + btnH
    
    drawButton(btnX, btnY, btnW, btnH, "📋 Gerenciar Jogadores", isHover)
    
    local tbX = centerX - 250
    local tbY = 260
    local tbW = 500
    local tbH = 45
    
    drawTextBox(tbX, tbY, tbW, tbH, ui.textBoxText, ui.textBoxFocused)
    
    love.graphics.setColor(colors.textSecondary)
    love.graphics.print("💡 Comandos: /kill [nome] | /list | /help", centerX - 170, 325)
    love.graphics.print("💰 Cada morte concede 100 moedas!", centerX - 140, 345)
    
    drawSidebar()
    drawFloatingCoins()
    drawToast()
end

function love.mousepressed(x, y, button)
    if button == 1 then
        local centerX = windowWidth/2
        local btnW = 280
        local btnH = 55
        local btnX = centerX - btnW/2
        local btnY = 170
        
        if x > btnX and x < btnX + btnW and y > btnY and y < btnY + btnH then
            setSidebarState(not ui.sidebarOpen)
            return
        end
        
        local tbX = centerX - 250
        local tbY = 260
        local tbW = 500
        local tbH = 45
        
        if x > tbX and x < tbX + tbW and y > tbY and y < tbY + tbH then
            ui.textBoxFocused = true
        else
            ui.textBoxFocused = false
        end
        
        if ui.sidebarAnim > 0 then
            local sidebarWidth = 380 * ui.sidebarAnim
            local sidebarX = windowWidth - sidebarWidth
            
            if x > sidebarX then
                local closeX = windowWidth - 40
                local closeY = 15
                if x > closeX and x < closeX + 25 and y > closeY and y < closeY + 25 then
                    setSidebarState(false)
                    return
                end
                
                local listY = 80
                local itemHeight = 70
                local padding = 10
                
                for i, player in ipairs(ui.filteredPlayers) do
                    local itemY = listY + (i-1) * (itemHeight + padding)
                    local killX = windowWidth - 65
                    local killY = itemY + 18
                    
                    if x > killX and x < killX + 40 and y > killY and y < killY + 35 then
                        killPlayerAndSendToLobby(player, x, y)
                        return
                    end
                    
                    if x > sidebarX + 10 and x < sidebarX + sidebarWidth - 10 and 
                       y > itemY and y < itemY + itemHeight then
                        killPlayerAndSendToLobby(player, x, y)
                        return
                    end
                end
            end
        end
    end
end

function love.textinput(t)
    if ui.textBoxFocused then
        if t == "\r" then
            if ui.textBoxText == "/help" then
                ui.toast.message = "🎮 Comandos: /kill [nome], /list, /help"
                ui.toast.alpha = 1
                ui.toast.timer = 2.5
            elseif ui.textBoxText == "/list" then
                local names = ""
                for i, p in ipairs(ui.players) do
                    names = names .. p.name
                    if i < #ui.players then names = names .. ", " end
                end
                ui.toast.message = "👥 Jogadores: " .. names
                ui.toast.alpha = 1
                ui.toast.timer = 3
            elseif string.match(ui.textBoxText, "^/kill ") then
                local targetName = string.match(ui.textBoxText, "^/kill (.+)")
                if targetName then
                    local found = false
                    for _, player in ipairs(ui.players) do
                        if string.lower(player.name) == string.lower(targetName) then
                            killPlayerAndSendToLobby(player, windowWidth/2, windowHeight/2)
                            found = true
                            break
                        end
                    end
                    if not found then
                        ui.toast.message = "❌ Jogador não encontrado: " .. targetName
                        ui.toast.alpha = 1
                        ui.toast.timer = 2
                    end
                end
            else
                ui.searchText = ui.textBoxText
                filterPlayers()
            end
            ui.textBoxText = ""
        else
            ui.textBoxText = ui.textBoxText .. t
            ui.searchText = ui.textBoxText
            filterPlayers()
        end
    end
end

function love.keypressed(key)
    if key == "escape" then
        if ui.sidebarOpen then
            setSidebarState(false)
        else
            love.event.quit()
        end
    elseif key == "backspace" and ui.textBoxFocused then
        ui.textBoxText = ui.textBoxText:sub(1, -2)
        ui.searchText = ui.textBoxText
        filterPlayers()
    elseif key == "return" and ui.textBoxFocused then
        if ui.textBoxText == "/help" then
            ui.toast.message = "🎮 Comandos: /kill [nome], /list, /help"
            ui.toast.alpha = 1
            ui.toast.timer = 2.5
        elseif ui.textBoxText == "/list" then
            local names = ""
            for i, p in ipairs(ui.players) do
                names = names .. p.name
                if i < #ui.players then names = names .. ", " end
            end
            ui.toast.message = "👥 Jogadores: " .. names
            ui.toast.alpha = 1
            ui.toast.timer = 3
        elseif string.match(ui.textBoxText, "^/kill ") then
            local targetName = string.match(ui.textBoxText, "^/kill (.+)")
            if targetName then
                local found = false
                for _, player in ipairs(ui.players) do
                    if string.lower(player.name) == string.lower(targetName) then
                        killPlayerAndSendToLobby(player, windowWidth/2, windowHeight/2)
                        found = true
                        break
                    end
                end
                if not found then
                    ui.toast.message = "❌ Jogador não encontrado: " .. targetName
                    ui.toast.alpha = 1
                    ui.toast.timer = 2
    
