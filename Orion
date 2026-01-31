local SnowManUI = {}
SnowManUI.__index = SnowManUI

-- ===== Default Theme =====
local Theme = {
    Accent = Color3.fromRGB(170,220,255),
    BG     = Color3.fromRGB(18,18,18),
    Card   = Color3.fromRGB(28,28,28),
    Text   = Color3.fromRGB(230,240,255)
}

-- ===== Services =====
local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")

-- ===== Config =====
local Configs = {}

-- ===== Window =====
function SnowManUI:CreateWindow(cfg)
    local self = setmetatable({}, SnowManUI)
    local player = Players.LocalPlayer

    self.ConfigName = cfg.ConfigName or "snowman_config"
    Configs[self.ConfigName] = {}

    -- GUI
    local gui = Instance.new("ScreenGui", player.PlayerGui)
    gui.ResetOnSpawn = false

    local main = Instance.new("Frame", gui)
    main.Size = UDim2.fromOffset(640,300)
    main.Position = UDim2.fromScale(0.5,0.5)
    main.AnchorPoint = Vector2.new(0.5,0.5)
    main.BackgroundColor3 = Theme.BG
    main.Active = true
    main.Draggable = true
    Instance.new("UICorner", main).CornerRadius = UDim.new(0,14)

    local stroke = Instance.new("UIStroke", main)
    stroke.Color = Theme.Accent

    local title = Instance.new("TextLabel", main)
    title.Size = UDim2.new(1,0,0,40)
    title.BackgroundTransparency = 1
    title.Text = cfg.Title or "SnowMan UI"
    title.Font = Enum.Font.GothamBold
    title.TextSize = 18
    title.TextColor3 = Theme.Text

    -- Sidebar
    local side = Instance.new("Frame", main)
    side.Position = UDim2.fromOffset(0,40)
    side.Size = UDim2.fromOffset(150,260)
    side.BackgroundColor3 = Theme.BG

    local sideList = Instance.new("UIListLayout", side)
    sideList.Padding = UDim.new(0,10)
    sideList.HorizontalAlignment = Enum.HorizontalAlignment.Center
    Instance.new("UIPadding", side).PaddingTop = UDim.new(0,12)

    -- Content
    local content = Instance.new("Frame", main)
    content.Position = UDim2.fromOffset(170,52)
    content.Size = UDim2.fromOffset(450,230)
    content.BackgroundTransparency = 1

    self._tabs = {}

    -- ===== Theme =====
    function self:SetTheme(newTheme)
        for k,v in pairs(newTheme) do
            if Theme[k] then
                Theme[k] = v
            end
        end
        stroke.Color = Theme.Accent
        title.TextColor3 = Theme.Text
    end

    -- ===== Config =====
    function self:SaveConfig()
        if writefile then
            writefile(self.ConfigName..".json", HttpService:JSONEncode(Configs[self.ConfigName]))
        end
    end

    function self:LoadConfig()
        if readfile and isfile and isfile(self.ConfigName..".json") then
            Configs[self.ConfigName] = HttpService:JSONDecode(readfile(self.ConfigName..".json"))
        end
    end

    -- ===== Tab =====
    function self:CreateTab(name)
        local Tab = {}

        -- Tab Button
        local btn = Instance.new("TextButton", side)
        btn.Size = UDim2.fromOffset(120,36)
        btn.Text = name
        btn.Font = Enum.Font.GothamBold
        btn.TextSize = 14
        btn.TextColor3 = Theme.Text
        btn.BackgroundColor3 = Theme.Card
        btn.AutoButtonColor = false
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0,10)

        -- Frame
        local frame = Instance.new("Frame", content)
        frame.Size = UDim2.fromScale(1,1)
        frame.BackgroundTransparency = 1
        frame.Visible = false

        local list = Instance.new("UIListLayout", frame)
        list.Padding = UDim.new(0,12)

        btn.MouseButton1Click:Connect(function()
            for _,t in ipairs(self._tabs) do
                t.Frame.Visible = false
            end
            frame.Visible = true
        end)

        Tab.Frame = frame

        -- ===== Button =====
        function Tab:AddButton(text, callback)
            local b = Instance.new("TextButton", frame)
            b.Size = UDim2.fromOffset(450,52)
            b.Text = text
            b.Font = Enum.Font.GothamBold
            b.TextSize = 15
            b.TextColor3 = Theme.Text
            b.BackgroundColor3 = Theme.Card
            b.AutoButtonColor = false
            Instance.new("UICorner", b).CornerRadius = UDim.new(0,12)
            b.MouseButton1Click:Connect(callback)
        end

        -- ===== Toggle =====
        function Tab:AddToggle(text, callback)
            local state = false
            Configs[self.ConfigName][text] = state

            local card = Instance.new("Frame", frame)
            card.Size = UDim2.fromOffset(450,52)
            card.BackgroundColor3 = Theme.Card
            Instance.new("UICorner", card).CornerRadius = UDim.new(0,12)

            local label = Instance.new("TextLabel", card)
            label.Position = UDim2.fromOffset(16,0)
            label.Size = UDim2.new(1,-80,1,0)
            label.BackgroundTransparency = 1
            label.TextXAlignment = Enum.TextXAlignment.Left
            label.Text = text
            label.Font = Enum.Font.Gotham
            label.TextSize = 14
            label.TextColor3 = Theme.Text

            local sw = Instance.new("Frame", card)
            sw.Size = UDim2.fromOffset(44,22)
            sw.Position = UDim2.new(1,-60,0.5,-11)
            sw.BackgroundColor3 = Color3.fromRGB(45,45,45)
            Instance.new("UICorner", sw).CornerRadius = UDim.new(1,0)

            local knob = Instance.new("Frame", sw)
            knob.Size = UDim2.fromOffset(18,18)
            knob.Position = UDim2.fromOffset(2,2)
            knob.BackgroundColor3 = Theme.Accent
            Instance.new("UICorner", knob).CornerRadius = UDim.new(1,0)

            local click = Instance.new("TextButton", card)
            click.Size = UDim2.fromScale(1,1)
            click.BackgroundTransparency = 1
            click.Text = ""
            click.AutoButtonColor = false

            click.MouseButton1Click:Connect(function()
                state = not state
                Configs[self.ConfigName][text] = state
                knob.Position = state and UDim2.fromOffset(24,2) or UDim2.fromOffset(2,2)
                callback(state)
            end)
        end

        -- ===== Dropdown（簡易）=====
        function Tab:AddDropdown(text, options, callback)
            local b = Instance.new("TextButton", frame)
            b.Size = UDim2.fromOffset(450,52)
            b.Text = text
            b.Font = Enum.Font.Gotham
            b.TextSize = 14
            b.TextColor3 = Theme.Text
            b.BackgroundColor3 = Theme.Card
            b.AutoButtonColor = false
            Instance.new("UICorner", b).CornerRadius = UDim.new(0,12)

            b.MouseButton1Click:Connect(function()
                callback(options[1])
            end)
        end

        -- ===== Slider =====
        function Tab:AddSlider(text, min, max, callback)
            local value = min
            Configs[self.ConfigName][text] = value

            local card = Instance.new("Frame", frame)
            card.Size = UDim2.fromOffset(450,70)
            card.BackgroundColor3 = Theme.Card
            Instance.new("UICorner", card).CornerRadius = UDim.new(0,12)

            local label = Instance.new("TextLabel", card)
            label.Position = UDim2.fromOffset(16,6)
            label.Size = UDim2.new(1,-32,0,20)
            label.BackgroundTransparency = 1
            label.Text = text..": "..value
            label.Font = Enum.Font.Gotham
            label.TextSize = 14
            label.TextColor3 = Theme.Text

            local bar = Instance.new("Frame", card)
            bar.Position = UDim2.fromOffset(16,40)
            bar.Size = UDim2.new(1,-32,0,6)
            bar.BackgroundColor3 = Color3.fromRGB(45,45,45)

            local fill = Instance.new("Frame", bar)
            fill.Size = UDim2.fromScale(0,1)
            fill.BackgroundColor3 = Theme.Accent

            bar.InputBegan:Connect(function(i)
                if i.UserInputType == Enum.UserInputType.MouseButton1 then
                    local x = math.clamp(
                        (i.Position.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X,
                        0,1
                    )
                    value = math.floor(min + (max-min)*x)
                    Configs[self.ConfigName][text] = value
                    fill.Size = UDim2.fromScale(x,1)
                    label.Text = text..": "..value
                    callback(value)
                end
            end)
        end

        table.insert(self._tabs, Tab)
        if #self._tabs == 1 then frame.Visible = true end
        return Tab
    end

    return self
end

return SnowManUI
