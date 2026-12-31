local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

local Triggerbot = {}
Triggerbot.__index = Triggerbot

local HITBOX_NAMES = { "HitboxBody", "HitboxHead", "HitboxHands" }

function Triggerbot.new(clientFighter, clientItem, input)
    local self = setmetatable({}, Triggerbot)
    self.clientFighter = clientFighter
    self.clientItem = clientItem
    self.input = input

    self.rayParams = RaycastParams.new()
    self.rayParams.FilterType = Enum.RaycastFilterType.Exclude

    local function buildFilter()
        local filter = {}
        local characters = workspace:FindFirstChild("characters")
        if characters then
            table.insert(filter, characters)
        end
        local localChar = LocalPlayer.Character
        if localChar then
            table.insert(filter, localChar)
        end
        self.rayParams.FilterDescendantsInstances = filter
    end

    local function isScopedWeapon(item)
        if not item then return false end
        local weaponName = item.Name
        local scoped = Options.triggerbot_scoped.Value or {}
        for weapon, enabled in pairs(scoped) do
            if enabled and weaponName == weapon then
                return true
            end
        end
        return false
    end

    local function rayToTarget()
        local cam = workspace.CurrentCamera
        if not cam then return nil end

        buildFilter()

        local origin = cam.CFrame.Position
        local direction = cam.CFrame.LookVector
        local maxDistance = Options.triggerbot_max_distance.Value

        local result = workspace:Raycast(origin, direction * maxDistance, self.rayParams)
        if not result then return nil end

        local instance = result.Instance
        if not instance then return nil end

        local blacklist = Options.triggerbot_part_blacklist.Value or {}
        if blacklist[instance.Name] then
            return nil
        end

        local character = instance:FindFirstAncestorOfClass("Model")
        if not character then return nil end

        local hum = character:FindFirstChild("Humanoid")
        if not hum or hum.Health <= 0 then return nil end

        local ally = character:FindFirstChild("_is_ally")
        if ally and ally.Value then return nil end

        for _, name in ipairs(HITBOX_NAMES) do
            if instance.Name == name then
                return instance
            end
        end
        return nil
    end

    local function tryShoot()
        if not Toggles.triggerbot_enabled.Value then return end
        if not self:keyHeld() then return end

        local target = rayToTarget()
        if not target then return end

        local reaction = Options.triggerbot_reaction_time.Value
        local offset = Options.triggerbot_reaction_time_offset.Value
        local delay = Options.triggerbot_shoot_delay.Value

        task.delay((reaction + offset) / 1000, function()
            task.wait(delay / 1000)
            if not Toggles.triggerbot_enabled.Value then return end
            if self.clientItem then
                pcall(function()
                    self.clientItem:Input(nil)
                end)
            elseif self.input then
                pcall(function()
                    self.input(nil)
                end)
            end
        end)
    end

    function self:keyHeld()
        local mode = Toggles.triggerbot_keybind.Mode
        local key = Toggles.triggerbot_keybind.Value
        if mode == "Always" then
            return true
        end
        if mode == "Hold" then
            return UserInputService:IsKeyDown(key)
        end
        if mode == "Toggle" then
            return Toggles.triggerbot_keybind.KeyDown
        end
        return true
    end

    local function onHeartbeat()
        tryShoot()
    end

    RunService.Heartbeat:Connect(onHeartbeat)
    RunService.RenderStepped:Connect(function()
        if LocalPlayer.Character then
            buildFilter()
        end
    end)

    return self
end

return Triggerbot
