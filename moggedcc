-- Services.
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer

-- =========================================================
-- CONSTANTS
-- =========================================================

local TOGGLE_KEY = Enum.KeyCode.RightShift
local DELETE_KEY = Enum.KeyCode.K

local WINDOW_SIZE = UDim2.fromOffset(760, 470)
local HIDDEN_SIZE = UDim2.fromOffset(700, 430)

local TAB_NORMAL_SIZE = UDim2.new(1, 0, 0, 48)
local TAB_HOVER_SIZE = UDim2.new(1, 8, 0, 52)
local TAB_SELECTED_SIZE = UDim2.new(1, 8, 0, 52)

local TWEEN_FAST = TweenInfo.new(
	0.16,
	Enum.EasingStyle.Quint,
	Enum.EasingDirection.Out
)

local TWEEN_SMOOTH = TweenInfo.new(
	0.35,
	Enum.EasingStyle.Quint,
	Enum.EasingDirection.Out
)

local LETTER_TWEEN = TweenInfo.new(
	0.28,
	Enum.EasingStyle.Sine,
	Enum.EasingDirection.InOut
)

local LETTER_DELAY = 0.07

local TITLE_TEXT = "Mogged.cc"
local TITLE_BLACK = Color3.fromRGB(0, 0, 0)
local TITLE_WHITE = Color3.fromRGB(245, 245, 245)

local ROTATION_SPEED = 7

local MIN_FOV = 40
local MAX_FOV = 120
local DEFAULT_FOV = 70

local MIN_ASPECT_RATIO = 0.40
local MAX_ASPECT_RATIO = 1.00
local DEFAULT_ASPECT_RATIO = 0.67

local PLAYERS_HEADER_HEIGHT = 62
local PLAYERS_TOP_PADDING = 70
local PLAYERS_BOTTOM_PADDING = 10

local ESP_GAP = 8
local ESP_HEADER_HEIGHT = 58
local ESP_CONTENT_TOP = 66
local ESP_CONTENT_BOTTOM = 10

local COLOR_CLOSED_HEIGHT = 30
local COLOR_OPEN_HEIGHT = 154

local OBJECT_ESP_HEADER_HEIGHT = 62
local OBJECT_ESP_TOP_PADDING = 70
local OBJECT_ESP_BOTTOM_PADDING = 10
local OBJECT_ESP_GAP = 8

-- =========================================================
-- STATE
-- =========================================================

local destroyed = false
local isOpen = false
local isAnimating = false
local titleAnimationRunning = false

local currentTab = "Movement"
local isRussian = true

local playersEspExpanded = false
local objectEspExpanded = false

local oldDbdMovementEnabled = false
local noSlowEnabled = false

local movementSpeedEnabled = false
local movementSpeedValue = 1.0

local fovEnabled = false
local fovValue = DEFAULT_FOV
local lockedFieldOfView = nil

local aspectRatioEnabled = false
local aspectRatioValue = DEFAULT_ASPECT_RATIO

local oldDbdMovementConnection
local oldDbdMovementCharacterConnection

local cameraConnection
local cameraNewindexOriginal

local tabs = {}
local pages = {}
local titleLetters = {}

local espPanels = {}
local objectEspPanels = {}

local espHighlights = {}
local cachedObjects = {}

local windowBottomTransparency = {}

local oldDbdMovementToggle
local oldDbdMovementKnob
local oldDbdMovementButton

local noSlowToggle
local noSlowKnob
local noSlowButton
local noSlowLabel

local movementSpeedToggle
local movementSpeedKnob
local movementSpeedButton
local movementSpeedLabel
local movementSpeedSlider
local movementSpeedFill
local movementSpeedValueLabel

local refreshEsp

-- =========================================================
-- ESP SETTINGS
-- =========================================================

local espSettings = {
	Killer = {
		enabled = false,
		color = Color3.fromRGB(235, 70, 70),
		mode = "Filled",
		opacity = 0.35
	},

	Survivors = {
		enabled = false,
		color = Color3.fromRGB(75, 180, 255),
		mode = "Outline",
		opacity = 0.35
	},

	Pallets = {
		enabled = false,
		color = Color3.fromRGB(210, 170, 95),
		mode = "Filled",
		opacity = 0.35
	},

	Windows = {
		enabled = false,
		color = Color3.fromRGB(100, 190, 255),
		mode = "Outline",
		opacity = 0.35
	},

	Generators = {
		enabled = false,
		color = Color3.fromRGB(255, 205, 75),
		mode = "Filled",
		opacity = 0.35
	},

	Hooks = {
		enabled = false,
		color = Color3.fromRGB(235, 70, 70),
		mode = "Outline",
		opacity = 0.35
	}
}

-- =========================================================
-- LOCALIZATION
-- =========================================================

local texts = {
	RU = {
		movement = "Movement",
		visual = "Visual",
		functions = "Functions",
		misc = "Misc",
		gui = "GUI",

		playersESP = "Players ESP",
		objectESP = "Object ESP",

		killer = "Killer",
		survivors = "Survivors",

		pallets = "Pallets",
		windows = "Windows",
		generators = "Generators",
		hooks = "Hooks",

		oldDbdMovement = "Old DbD Movement (beta)",
		noSlow = "No Slow",
		movementSpeed = "Movement Speed",

		fovChanger = "FOV Changer",
		aspectRatio = "Aspect Ratio",

		color = "Color",
		mode = "Mode",
		filled = "Filled",
		outline = "Outline",
		opacity = "Opacity"
	},

	ENG = {
		movement = "Movement",
		visual = "Visual",
		functions = "Functions",
		misc = "Misc",
		gui = "GUI",

		playersESP = "Players ESP",
		objectESP = "Object ESP",

		killer = "Killer",
		survivors = "Survivors",

		pallets = "Pallets",
		windows = "Windows",
		generators = "Generators",
		hooks = "Hooks",

		oldDbdMovement = "Old DbD Movement (beta)",
		noSlow = "No Slow",
		movementSpeed = "Movement Speed",

		fovChanger = "FOV Changer",
		aspectRatio = "Aspect Ratio",

		color = "Color",
		mode = "Mode",
		filled = "Filled",
		outline = "Outline",
		opacity = "Opacity"
	}
}

local function getText(key)
	return isRussian
		and texts.RU[key]
		or texts.ENG[key]
end

-- =========================================================
-- SCREEN GUI
-- =========================================================

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MoggedCC"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

if syn and syn.protect_gui then
	syn.protect_gui(screenGui)
end

screenGui.Parent =
	gethui and gethui()
	or LocalPlayer:WaitForChild("PlayerGui")

local espContainer = Instance.new("Folder")
espContainer.Name = "ESP"
espContainer.Parent = screenGui

-- =========================================================
-- MAIN FRAME
-- =========================================================

local mainFrame = Instance.new("Frame")
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.Position = UDim2.fromScale(0.5, 0.46)
mainFrame.Size = HIDDEN_SIZE
mainFrame.BackgroundColor3 = Color3.fromRGB(17, 17, 19)
mainFrame.BackgroundTransparency = 1
mainFrame.BorderSizePixel = 0
mainFrame.Active = false
mainFrame.ZIndex = 2
mainFrame.Parent = screenGui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 14)
mainCorner.Parent = mainFrame

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(52, 52, 58)
mainStroke.Thickness = 1
mainStroke.Transparency = 1
mainStroke.Parent = mainFrame

local shadow = Instance.new("ImageLabel")
shadow.AnchorPoint = Vector2.new(0.5, 0.5)
shadow.Position = UDim2.fromScale(0.5, 0.5)
shadow.Size = UDim2.new(1, 50, 1, 50)
shadow.BackgroundTransparency = 1
shadow.Image = "rbxassetid://6014261993"
shadow.ImageColor3 = Color3.new(0, 0, 0)
shadow.ImageTransparency = 1
shadow.ScaleType = Enum.ScaleType.Slice
shadow.SliceCenter = Rect.new(49, 49, 450, 450)
shadow.ZIndex = 0
shadow.Parent = mainFrame

-- =========================================================
-- LANGUAGE
-- =========================================================

local languageButton = Instance.new("TextButton")
languageButton.AnchorPoint = Vector2.new(1, 0)
languageButton.Position = UDim2.new(1, -24, 0, 20)
languageButton.Size = UDim2.fromOffset(72, 30)
languageButton.BackgroundColor3 = Color3.fromRGB(25, 25, 29)
languageButton.BackgroundTransparency = 1
languageButton.BorderSizePixel = 0
languageButton.AutoButtonColor = false
languageButton.Text = ""
languageButton.ZIndex = 5
languageButton.Parent = mainFrame

local languageCorner = Instance.new("UICorner")
languageCorner.CornerRadius = UDim.new(0, 8)
languageCorner.Parent = languageButton

local languageLabel = Instance.new("TextLabel")
languageLabel.Size = UDim2.fromScale(1, 1)
languageLabel.BackgroundTransparency = 1
languageLabel.Text = "RU"
languageLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
languageLabel.TextSize = 12
languageLabel.Font = Enum.Font.GothamMedium
languageLabel.ZIndex = 6
languageLabel.Parent = languageButton

-- =========================================================
-- TITLE
-- =========================================================

local titleContainer = Instance.new("Frame")
titleContainer.Position = UDim2.fromOffset(26, 17)
titleContainer.Size = UDim2.new(1, -120, 0, 38)
titleContainer.BackgroundTransparency = 1
titleContainer.ClipsDescendants = false
titleContainer.Parent = mainFrame

local titleLayout = Instance.new("UIListLayout")
titleLayout.FillDirection = Enum.FillDirection.Horizontal
titleLayout.HorizontalAlignment = Enum.HorizontalAlignment.Left
titleLayout.VerticalAlignment = Enum.VerticalAlignment.Center
titleLayout.SortOrder = Enum.SortOrder.LayoutOrder
titleLayout.Parent = titleContainer

for index = 1, #TITLE_TEXT do
	local character = string.sub(TITLE_TEXT, index, index)

	local letter = Instance.new("TextLabel")
	letter.Size = UDim2.fromOffset(
		character == "." and 7 or 18,
		32
	)
	letter.BackgroundTransparency = 1
	letter.Text = character
	letter.TextColor3 = TITLE_BLACK
	letter.TextSize = 23
	letter.Font = Enum.Font.GothamSemibold
	letter.TextXAlignment = Enum.TextXAlignment.Center
	letter.TextYAlignment = Enum.TextYAlignment.Center
	letter.TextTransparency = 1
	letter.LayoutOrder = index
	letter.Parent = titleContainer

	table.insert(titleLetters, letter)
end

local subtitle = Instance.new("TextLabel")
subtitle.Position = UDim2.fromOffset(27, 48)
subtitle.Size = UDim2.new(1, -150, 0, 20)
subtitle.BackgroundTransparency = 1
subtitle.Text = "Violence District"
subtitle.TextColor3 = Color3.fromRGB(135, 135, 142)
subtitle.TextSize = 12
subtitle.Font = Enum.Font.Gotham
subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.TextTransparency = 1
subtitle.Parent = mainFrame

local separator = Instance.new("Frame")
separator.Position = UDim2.fromOffset(26, 80)
separator.Size = UDim2.new(1, -52, 0, 1)
separator.BackgroundColor3 = Color3.fromRGB(43, 43, 48)
separator.BackgroundTransparency = 1
separator.BorderSizePixel = 0
separator.Parent = mainFrame

-- =========================================================
-- SIDEBAR
-- =========================================================

local sidebar = Instance.new("Frame")
sidebar.Position = UDim2.fromOffset(20, 100)
sidebar.Size = UDim2.fromOffset(145, 330)
sidebar.BackgroundColor3 = Color3.fromRGB(21, 21, 24)
sidebar.BackgroundTransparency = 1
sidebar.BorderSizePixel = 0
sidebar.Parent = mainFrame

local sidebarCorner = Instance.new("UICorner")
sidebarCorner.CornerRadius = UDim.new(0, 11)
sidebarCorner.Parent = sidebar

local sidebarPadding = Instance.new("UIPadding")
sidebarPadding.PaddingTop = UDim.new(0, 12)
sidebarPadding.PaddingLeft = UDim.new(0, 12)
sidebarPadding.PaddingRight = UDim.new(0, 12)
sidebarPadding.PaddingBottom = UDim.new(0, 12)
sidebarPadding.Parent = sidebar

local tabsLayout = Instance.new("UIListLayout")
tabsLayout.Padding = UDim.new(0, 8)
tabsLayout.SortOrder = Enum.SortOrder.LayoutOrder
tabsLayout.Parent = sidebar

-- =========================================================
-- CONTENT
-- =========================================================

local contentFrame = Instance.new("Frame")
contentFrame.Position = UDim2.fromOffset(180, 100)
contentFrame.Size = UDim2.new(1, -200, 0, 350)
contentFrame.BackgroundTransparency = 1
contentFrame.Visible = false
contentFrame.Parent = mainFrame

local function createPage(name)
	local page = Instance.new("Frame")
	page.Name = name
	page.Size = UDim2.fromScale(1, 1)
	page.BackgroundTransparency = 1
	page.BorderSizePixel = 0
	page.Visible = false
	page.Parent = contentFrame

	pages[name] = page

	return page
end

createPage("Movement")
createPage("Visual")
createPage("Functions")
createPage("Misc")
createPage("GUI")

-- =========================================================
-- TABS
-- =========================================================

local function updateTabAppearance(name, selected, hovered)
	local tabData = tabs[name]

	if not tabData then
		return
	end

	local targetSize = TAB_NORMAL_SIZE
	local targetColor = Color3.fromRGB(27, 27, 30)
	local targetTextColor = Color3.fromRGB(145, 145, 152)

	if selected then
		targetSize = TAB_SELECTED_SIZE
		targetColor = Color3.fromRGB(40, 40, 46)
		targetTextColor = Color3.fromRGB(248, 248, 250)
	elseif hovered then
		targetSize = TAB_HOVER_SIZE
		targetColor = Color3.fromRGB(34, 34, 39)
		targetTextColor = Color3.fromRGB(225, 225, 230)
	end

	TweenService:Create(
		tabData.button,
		TWEEN_FAST,
		{
			Size = targetSize,
			BackgroundColor3 = targetColor,
			BackgroundTransparency = 0
		}
	):Play()

	TweenService:Create(
		tabData.title,
		TWEEN_FAST,
		{
			TextColor3 = targetTextColor
		}
	):Play()
end

local function createTab(name, order)
	local button = Instance.new("TextButton")

	button.Size = TAB_NORMAL_SIZE
	button.BackgroundColor3 = Color3.fromRGB(27, 27, 30)
	button.BackgroundTransparency = 1
	button.BorderSizePixel = 0
	button.AutoButtonColor = false
	button.Text = ""
	button.LayoutOrder = order
	button.Parent = sidebar

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = button

	local titleLabel = Instance.new("TextLabel")
	titleLabel.Position = UDim2.fromOffset(13, 0)
	titleLabel.Size = UDim2.new(1, -26, 1, 0)
	titleLabel.BackgroundTransparency = 1
	titleLabel.Text = name
	titleLabel.TextColor3 = Color3.fromRGB(145, 145, 152)
	titleLabel.TextSize = 13
	titleLabel.Font = Enum.Font.GothamMedium
	titleLabel.TextXAlignment = Enum.TextXAlignment.Left
	titleLabel.Parent = button

	tabs[name] = {
		button = button,
		title = titleLabel,
		hovered = false
	}

	button.MouseEnter:Connect(function()
		if destroyed or not isOpen then
			return
		end

		tabs[name].hovered = true

		updateTabAppearance(
			name,
			currentTab == name,
			true
		)
	end)

	button.MouseLeave:Connect(function()
		if destroyed or not isOpen then
			return
		end

		tabs[name].hovered = false

		updateTabAppearance(
			name,
			currentTab == name,
			false
		)
	end)

	button.MouseButton1Click:Connect(function()
		if destroyed
			or not isOpen
			or currentTab == name
		then
			return
		end

		local oldTab = currentTab
		currentTab = name

		updateTabAppearance(
			oldTab,
			false,
			tabs[oldTab].hovered
		)

		updateTabAppearance(
			name,
			true,
			tabs[name].hovered
		)

		for pageName, page in pairs(pages) do
			page.Visible = pageName == name
			page.Active =
				pageName == name
				and isOpen
		end
	end)
end

createTab("Movement", 1)
createTab("Visual", 2)
createTab("Functions", 3)

local tabSeparator = Instance.new("Frame")
tabSeparator.Size = UDim2.new(1, -8, 0, 2)
tabSeparator.BackgroundColor3 = Color3.fromRGB(245, 245, 245)
tabSeparator.BackgroundTransparency = 0.72
tabSeparator.BorderSizePixel = 0
tabSeparator.LayoutOrder = 4
tabSeparator.Parent = sidebar

local separatorCorner = Instance.new("UICorner")
separatorCorner.CornerRadius = UDim.new(1, 0)
separatorCorner.Parent = tabSeparator

createTab("Misc", 5)
createTab("GUI", 6)

-- =========================================================
-- MOVEMENT
-- =========================================================

local movementPage = pages.Movement

local movementLayout = Instance.new("UIListLayout")
movementLayout.Padding = UDim.new(0, 10)
movementLayout.SortOrder = Enum.SortOrder.LayoutOrder
movementLayout.Parent = movementPage

-- Stops the custom rotation movement.
local function stopOldDbdMovement()
	oldDbdMovementEnabled = false

	if oldDbdMovementConnection then
		oldDbdMovementConnection:Disconnect()
		oldDbdMovementConnection = nil
	end

	if oldDbdMovementCharacterConnection then
		oldDbdMovementCharacterConnection:Disconnect()
		oldDbdMovementCharacterConnection = nil
	end

	local character = LocalPlayer.Character
	local humanoid =
		character
		and character:FindFirstChildOfClass("Humanoid")

	if humanoid then
		humanoid.AutoRotate = true
	end
end

-- Configures the current character for old-style rotation.
local function setupOldDbdCharacter(character)
	local humanoid =
		character:FindFirstChildOfClass("Humanoid")

	local rootPart =
		character:FindFirstChild("HumanoidRootPart")

	if not humanoid or not rootPart then
		return
	end

	local animateScript =
		character:FindFirstChild("Animate")

	if animateScript then
		if animateScript:IsA("Script")
			or animateScript:IsA("LocalScript")
		then
			animateScript.Disabled = false
		end
	end

	humanoid.AutoRotate = false
end

-- Starts old-style rotation while preserving normal movement.
local function startOldDbdMovement()
	if oldDbdMovementConnection
		and oldDbdMovementConnection.Connected
	then
		return
	end

	local function setupCurrentCharacter()
		local character = LocalPlayer.Character

		if not character
			or not character.Parent
		then
			return
		end

		setupOldDbdCharacter(character)
	end

	setupCurrentCharacter()

	oldDbdMovementCharacterConnection =
		LocalPlayer.CharacterAdded:Connect(function(character)
			if not oldDbdMovementEnabled then
				return
			end

			character:WaitForChild("Humanoid")
			character:WaitForChild("HumanoidRootPart")

			if not oldDbdMovementEnabled then
				return
			end

			setupOldDbdCharacter(character)
		end)

	oldDbdMovementConnection =
		RunService.PreSimulation:Connect(function(dt)
			if not oldDbdMovementEnabled then
				return
			end

			local character = LocalPlayer.Character

			if not character
				or not character.Parent
			then
				return
			end

			local humanoid =
				character:FindFirstChildOfClass("Humanoid")

			local rootPart =
				character:FindFirstChild("HumanoidRootPart")

			if not humanoid
				or not rootPart
				or humanoid.Health <= 0
			then
				return
			end

			if humanoid.AutoRotate then
				humanoid.AutoRotate = false
			end

			local moveDirection =
				humanoid.MoveDirection

			if moveDirection.Magnitude <= 0.05 then
				return
			end

			local targetYaw =
				math.atan2(
					-moveDirection.X,
					-moveDirection.Z
				)

			local _, currentYaw =
				rootPart.CFrame:ToOrientation()

			local diff =
				(
					targetYaw
					- currentYaw
					+ math.pi
				)
				% (math.pi * 2)
				- math.pi

			local newYaw =
				currentYaw
				+ math.clamp(
					diff,
					-ROTATION_SPEED * dt,
					ROTATION_SPEED * dt
				)

			rootPart.CFrame =
				CFrame.new(rootPart.Position)
				* CFrame.Angles(
					0,
					newYaw,
					0
				)
		end)
end

-- Animates a toggle between enabled and disabled states.
local function refreshToggle(toggle, knob, enabled)
	if not toggle or not knob then
		return
	end

	TweenService:Create(
		toggle,
		TWEEN_FAST,
		{
			BackgroundColor3 =
				enabled
				and Color3.fromRGB(205, 205, 212)
				or Color3.fromRGB(42, 42, 47)
		}
	):Play()

	TweenService:Create(
		knob,
		TWEEN_FAST,
		{
			Position =
				enabled
				and UDim2.new(1, -17, 0, 2)
				or UDim2.fromOffset(2, 2)
		}
	):Play()
end

-- =========================================================
-- NO SLOW
-- =========================================================

local noSlowConnections = {}
local noSlowOriginalSpeedBoost = {}
local noSlowCharacterConnection

-- Finds the models used for movement modifiers.
local function getNoSlowModels()
	local models = {}
	local playerName = LocalPlayer.Name

	local function addModel(model)
		if model
			and model:IsA("Model")
			and not table.find(models, model)
		then
			table.insert(models, model)
		end
	end

	addModel(LocalPlayer.Character)
	addModel(workspace:FindFirstChild(playerName))

	local climbContainers = {
		"climb_obsessing",
		"climb_collisoning",
		"climb_collisioning",
		"climb_colliding"
	}

	for _, containerName in ipairs(climbContainers) do
		local container =
			workspace:FindFirstChild(containerName)

		if container then
			addModel(
				container:FindFirstChild(playerName)
			)
		end
	end

	return models
end

-- Keeps speedboost at neutral while No Slow is enabled.
local function applyNoSlowToModel(model)
	if not model or not model.Parent then
		return
	end

	if noSlowOriginalSpeedBoost[model] == nil then
		noSlowOriginalSpeedBoost[model] =
			model:GetAttribute("speedboost")

		if noSlowOriginalSpeedBoost[model] == nil then
			noSlowOriginalSpeedBoost[model] = 1
		end
	end

	if not noSlowConnections[model] then
		noSlowConnections[model] =
			model.AttributeChanged:Connect(function(attributeName)
				if not noSlowEnabled
					or attributeName ~= "speedboost"
				then
					return
				end

				if model:GetAttribute("speedboost") ~= 1 then
					model:SetAttribute("speedboost", 1)
				end
			end)
	end

	if model:GetAttribute("speedboost") ~= 1 then
		model:SetAttribute("speedboost", 1)
	end
end

-- Restores the original speedboost values.
local function stopNoSlow()
	for model, connection in pairs(noSlowConnections) do
		if connection then
			connection:Disconnect()
		end

		local originalSpeedBoost =
			noSlowOriginalSpeedBoost[model]

		if model
			and model.Parent
			and originalSpeedBoost ~= nil
		then
			model:SetAttribute(
				"speedboost",
				originalSpeedBoost
			)
		end
	end

	table.clear(noSlowConnections)
	table.clear(noSlowOriginalSpeedBoost)

	if noSlowCharacterConnection then
		noSlowCharacterConnection:Disconnect()
		noSlowCharacterConnection = nil
	end
end

-- Starts No Slow and reapplies after respawn.
local function startNoSlow()
	stopNoSlow()

	for _, model in ipairs(getNoSlowModels()) do
		applyNoSlowToModel(model)
	end

	noSlowCharacterConnection =
		LocalPlayer.CharacterAdded:Connect(function(character)
			if not noSlowEnabled then
				return
			end

			character:WaitForChild("Humanoid", 5)
			character:WaitForChild("HumanoidRootPart", 5)

			task.defer(function()
				if noSlowEnabled then
					applyNoSlowToModel(character)
				end
			end)
		end)
end

-- =========================================================
-- MOVEMENT SPEED
-- =========================================================

local movementSpeedConnections = {}
local movementSpeedOriginalValues = {}
local movementSpeedCharacterConnection

-- Finds the models whose speedboost attribute controls movement.
local function getMovementSpeedModels()
	local models = {}

	local function addModel(model)
		if model
			and model:IsA("Model")
			and not table.find(models, model)
		then
			table.insert(models, model)
		end
	end

	addModel(LocalPlayer.Character)
	addModel(workspace:FindFirstChild(LocalPlayer.Name))

	local containers = {
		"climb_obsessing",
		"climb_collisoning",
		"climb_collisioning",
		"climb_colliding"
	}

	for _, containerName in ipairs(containers) do
		local container =
			workspace:FindFirstChild(containerName)

		if container then
			addModel(
				container:FindFirstChild(
					LocalPlayer.Name
				)
			)
		end
	end

	return models
end

-- Applies the selected speed multiplier to a model.
local function applyMovementSpeed(model)
	if not model or not model.Parent then
		return
	end

	if movementSpeedOriginalValues[model] == nil then
		movementSpeedOriginalValues[model] =
			model:GetAttribute("speedboost")

		if movementSpeedOriginalValues[model] == nil then
			movementSpeedOriginalValues[model] = 1
		end
	end

	if not movementSpeedConnections[model] then
		movementSpeedConnections[model] =
			model.AttributeChanged:Connect(function(attributeName)
				if not movementSpeedEnabled
					or attributeName ~= "speedboost"
				then
					return
				end

				if model:GetAttribute("speedboost")
					~= movementSpeedValue
				then
					model:SetAttribute(
						"speedboost",
						movementSpeedValue
					)
				end
			end)
	end

	if model:GetAttribute("speedboost")
		~= movementSpeedValue
	then
		model:SetAttribute(
			"speedboost",
			movementSpeedValue
		)
	end
end

-- Stops the movement speed override and restores previous values.
local function stopMovementSpeed()
	for model, connection in pairs(
		movementSpeedConnections
	) do
		if connection then
			connection:Disconnect()
		end

		local originalValue =
			movementSpeedOriginalValues[model]

		if model
			and model.Parent
			and originalValue ~= nil
		then
			model:SetAttribute(
				"speedboost",
				originalValue
			)
		end
	end

	table.clear(movementSpeedConnections)
	table.clear(movementSpeedOriginalValues)

	if movementSpeedCharacterConnection then
		movementSpeedCharacterConnection:Disconnect()
		movementSpeedCharacterConnection = nil
	end
end

-- Starts the movement speed controller.
local function startMovementSpeed()
	stopMovementSpeed()

	for _, model in ipairs(
		getMovementSpeedModels()
	) do
		applyMovementSpeed(model)
	end

	movementSpeedCharacterConnection =
		LocalPlayer.CharacterAdded:Connect(function(character)
			if not movementSpeedEnabled then
				return
			end

			character:WaitForChild(
				"Humanoid",
				5
			)

			character:WaitForChild(
				"HumanoidRootPart",
				5
			)

			task.defer(function()
				if movementSpeedEnabled then
					applyMovementSpeed(character)
				end
			end)
		end)
end

-- Updates the current speed value.
local function updateMovementSpeed(value)
	movementSpeedValue =
		math.clamp(
			value,
			0,
			10
		)

	if movementSpeedValueFill then
		local alpha =
			movementSpeedValue / 10

		movementSpeedValueFill.Size =
			UDim2.new(
				alpha,
				0,
				1,
				0
			)
	end

	if movementSpeedValueLabel then
		movementSpeedValueLabel.Text =
			string.format(
				"%.1f",
				movementSpeedValue
			)
	end

	if not movementSpeedEnabled then
		return
	end

	for _, model in ipairs(
		getMovementSpeedModels()
	) do
		applyMovementSpeed(model)
	end
end

-- Enables or disables the movement speed feature.
local function setMovementSpeed(enabled)
	if destroyed then
		return
	end

	movementSpeedEnabled = enabled

	if enabled then
		startMovementSpeed()
	else
		stopMovementSpeed()
	end

	refreshToggle(
		movementSpeedToggle,
		movementSpeedKnob,
		enabled
	)

	updateMovementSpeed(
		movementSpeedValue
	)
end

-- Enables or disables old movement.
local function setOldDbdMovement(enabled)
	if destroyed then
		return
	end

	oldDbdMovementEnabled = enabled

	if enabled then
		startOldDbdMovement()
	else
		stopOldDbdMovement()
	end

	refreshToggle(
		oldDbdMovementToggle,
		oldDbdMovementKnob,
		enabled
	)
end

-- =========================================================
-- OLD MOVEMENT UI
-- =========================================================

local oldDbdMovementFrame =
	Instance.new("Frame")

oldDbdMovementFrame.Size =
	UDim2.new(1, -4, 0, 58)

oldDbdMovementFrame.BackgroundColor3 =
	Color3.fromRGB(23, 23, 26)

oldDbdMovementFrame.BorderSizePixel = 0
oldDbdMovementFrame.LayoutOrder = 1
oldDbdMovementFrame.Parent = movementPage

local oldDbdMovementCorner =
	Instance.new("UICorner")

oldDbdMovementCorner.CornerRadius =
	UDim.new(0, 10)

oldDbdMovementCorner.Parent =
	oldDbdMovementFrame

local oldDbdMovementLabel =
	Instance.new("TextLabel")

oldDbdMovementLabel.Position =
	UDim2.fromOffset(16, 0)

oldDbdMovementLabel.Size =
	UDim2.new(1, -80, 1, 0)

oldDbdMovementLabel.BackgroundTransparency = 1
oldDbdMovementLabel.Text =
	getText("oldDbdMovement")

oldDbdMovementLabel.TextColor3 =
	Color3.fromRGB(238, 238, 242)

oldDbdMovementLabel.TextSize = 13
oldDbdMovementLabel.Font =
	Enum.Font.GothamMedium

oldDbdMovementLabel.TextXAlignment =
	Enum.TextXAlignment.Left

oldDbdMovementLabel.Parent =
	oldDbdMovementFrame

oldDbdMovementToggle =
	Instance.new("Frame")

oldDbdMovementToggle.AnchorPoint =
	Vector2.new(1, 0.5)

oldDbdMovementToggle.Position =
	UDim2.new(1, -16, 0.5, 0)

oldDbdMovementToggle.Size =
	UDim2.fromOffset(36, 19)

oldDbdMovementToggle.BackgroundColor3 =
	Color3.fromRGB(42, 42, 47)

oldDbdMovementToggle.BorderSizePixel = 0
oldDbdMovementToggle.Parent =
	oldDbdMovementFrame

local oldDbdMovementToggleCorner =
	Instance.new("UICorner")

oldDbdMovementToggleCorner.CornerRadius =
	UDim.new(1, 0)

oldDbdMovementToggleCorner.Parent =
	oldDbdMovementToggle

oldDbdMovementKnob =
	Instance.new("Frame")

oldDbdMovementKnob.Position =
	UDim2.fromOffset(2, 2)

oldDbdMovementKnob.Size =
	UDim2.fromOffset(15, 15)

oldDbdMovementKnob.BackgroundColor3 =
	Color3.fromRGB(185, 185, 190)

oldDbdMovementKnob.BorderSizePixel = 0
oldDbdMovementKnob.Parent =
	oldDbdMovementToggle

local oldDbdMovementKnobCorner =
	Instance.new("UICorner")

oldDbdMovementKnobCorner.CornerRadius =
	UDim.new(1, 0)

oldDbdMovementKnobCorner.Parent =
	oldDbdMovementKnob

oldDbdMovementButton =
	Instance.new("TextButton")

oldDbdMovementButton.Size =
	UDim2.fromScale(1, 1)

oldDbdMovementButton.BackgroundTransparency = 1
oldDbdMovementButton.BorderSizePixel = 0
oldDbdMovementButton.AutoButtonColor = false
oldDbdMovementButton.Text = ""
oldDbdMovementButton.ZIndex = 10
oldDbdMovementButton.Parent =
	oldDbdMovementFrame

oldDbdMovementButton.MouseButton1Click:
	Connect(function()
		if destroyed
			or not isOpen
			or isAnimating
		then
			return
		end

		setOldDbdMovement(
			not oldDbdMovementEnabled
		)
	end)

-- =========================================================
-- NO SLOW UI
-- =========================================================

local noSlowFrame =
	Instance.new("Frame")

noSlowFrame.Size =
	UDim2.new(1, -4, 0, 58)

noSlowFrame.BackgroundColor3 =
	Color3.fromRGB(23, 23, 26)

noSlowFrame.BorderSizePixel = 0
noSlowFrame.LayoutOrder = 2
noSlowFrame.Parent =
	movementPage

local noSlowCorner =
	Instance.new("UICorner")

noSlowCorner.CornerRadius =
	UDim.new(0, 10)

noSlowCorner.Parent =
	noSlowFrame

noSlowLabel =
	Instance.new("TextLabel")

noSlowLabel.Position =
	UDim2.fromOffset(16, 0)

noSlowLabel.Size =
	UDim2.new(1, -80, 1, 0)

noSlowLabel.BackgroundTransparency = 1
noSlowLabel.Text =
	getText("noSlow")

noSlowLabel.TextColor3 =
	Color3.fromRGB(238, 238, 242)

noSlowLabel.TextSize = 13
noSlowLabel.Font =
	Enum.Font.GothamMedium

noSlowLabel.TextXAlignment =
	Enum.TextXAlignment.Left

noSlowLabel.Parent =
	noSlowFrame

noSlowToggle =
	Instance.new("Frame")

noSlowToggle.AnchorPoint =
	Vector2.new(1, 0.5)

noSlowToggle.Position =
	UDim2.new(1, -16, 0.5, 0)

noSlowToggle.Size =
	UDim2.fromOffset(36, 19)

noSlowToggle.BackgroundColor3 =
	Color3.fromRGB(42, 42, 47)

noSlowToggle.BorderSizePixel = 0
noSlowToggle.Parent =
	noSlowFrame

local noSlowToggleCorner =
	Instance.new("UICorner")

noSlowToggleCorner.CornerRadius =
	UDim.new(1, 0)

noSlowToggleCorner.Parent =
	noSlowToggle

noSlowKnob =
	Instance.new("Frame")

noSlowKnob.Position =
	UDim2.fromOffset(2, 2)

noSlowKnob.Size =
	UDim2.fromOffset(15, 15)

noSlowKnob.BackgroundColor3 =
	Color3.fromRGB(185, 185, 190)

noSlowKnob.BorderSizePixel = 0
noSlowKnob.Parent =
	noSlowToggle

local noSlowKnobCorner =
	Instance.new("UICorner")

noSlowKnobCorner.CornerRadius =
	UDim.new(1, 0)

noSlowKnobCorner.Parent =
	noSlowKnob

noSlowButton =
	Instance.new("TextButton")

noSlowButton.Size =
	UDim2.fromScale(1, 1)

noSlowButton.BackgroundTransparency = 1
noSlowButton.BorderSizePixel = 0
noSlowButton.AutoButtonColor = false
noSlowButton.Text = ""
noSlowButton.ZIndex = 10
noSlowButton.Parent =
	noSlowFrame

noSlowButton.MouseButton1Click:
	Connect(function()
		if destroyed
			or not isOpen
			or isAnimating
		then
			return
		end

		noSlowEnabled =
			not noSlowEnabled

		if noSlowEnabled then
			startNoSlow()
		else
			stopNoSlow()
		end

		refreshToggle(
			noSlowToggle,
			noSlowKnob,
			noSlowEnabled
		)
	end)

refreshToggle(
	noSlowToggle,
	noSlowKnob,
	false
)

-- =========================================================
-- FUNCTIONS
-- =========================================================

local functionsPage = pages.Functions

local functionsLayout = Instance.new("UIListLayout")
functionsLayout.Padding = UDim.new(0, 10)
functionsLayout.SortOrder = Enum.SortOrder.LayoutOrder
functionsLayout.Parent = functionsPage

-- Player Speed section groups the existing Movement Speed control.
local playerSpeedSection = Instance.new("Frame")
playerSpeedSection.Name = "Player Speed"
playerSpeedSection.Size = UDim2.new(1, -4, 0, 140)
playerSpeedSection.BackgroundTransparency = 1
playerSpeedSection.BorderSizePixel = 0
playerSpeedSection.LayoutOrder = 1
playerSpeedSection.Parent = functionsPage

local playerSpeedSectionTitle = Instance.new("TextLabel")
playerSpeedSectionTitle.Size = UDim2.new(1, -4, 0, 36)
playerSpeedSectionTitle.BackgroundTransparency = 1
playerSpeedSectionTitle.Text = "Player Speed"
playerSpeedSectionTitle.TextColor3 = Color3.fromRGB(238, 238, 242)
playerSpeedSectionTitle.TextSize = 14
playerSpeedSectionTitle.Font = Enum.Font.GothamSemibold
playerSpeedSectionTitle.TextXAlignment = Enum.TextXAlignment.Left
playerSpeedSectionTitle.Parent = playerSpeedSection

-- Existing Movement Speed control lives inside Player Speed.
local movementSpeedFrame =
	Instance.new("Frame")

movementSpeedFrame.Size =
	UDim2.new(1, -4, 0, 72)

movementSpeedFrame.BackgroundColor3 =
	Color3.fromRGB(23, 23, 26)

movementSpeedFrame.BorderSizePixel = 0
movementSpeedFrame.LayoutOrder = 1
movementSpeedFrame.Parent =
	playerSpeedSection

local movementSpeedCorner =
	Instance.new("UICorner")

movementSpeedCorner.CornerRadius =
	UDim.new(0, 10)

movementSpeedCorner.Parent =
	movementSpeedFrame

movementSpeedLabel =
	Instance.new("TextLabel")

movementSpeedLabel.Position =
	UDim2.fromOffset(16, 0)

movementSpeedLabel.Size =
	UDim2.new(1, -100, 0, 32)

movementSpeedLabel.BackgroundTransparency = 1
movementSpeedLabel.Text =
	getText("movementSpeed")

movementSpeedLabel.TextColor3 =
	Color3.fromRGB(238, 238, 242)

movementSpeedLabel.TextSize = 13
movementSpeedLabel.Font =
	Enum.Font.GothamMedium

movementSpeedLabel.TextXAlignment =
	Enum.TextXAlignment.Left

movementSpeedLabel.Parent =
	movementSpeedFrame

movementSpeedToggle =
	Instance.new("Frame")

movementSpeedToggle.AnchorPoint =
	Vector2.new(1, 0.5)

movementSpeedToggle.Position =
	UDim2.new(1, -16, 0, 18)

movementSpeedToggle.Size =
	UDim2.fromOffset(36, 19)

movementSpeedToggle.BackgroundColor3 =
	Color3.fromRGB(42, 42, 47)

movementSpeedToggle.BorderSizePixel = 0
movementSpeedToggle.Parent =
	movementSpeedFrame

local movementSpeedToggleCorner =
	Instance.new("UICorner")

movementSpeedToggleCorner.CornerRadius =
	UDim.new(1, 0)

movementSpeedToggleCorner.Parent =
	movementSpeedToggle

movementSpeedKnob =
	Instance.new("Frame")

movementSpeedKnob.Position =
	UDim2.fromOffset(2, 2)

movementSpeedKnob.Size =
	UDim2.fromOffset(15, 15)

movementSpeedKnob.BackgroundColor3 =
	Color3.fromRGB(185, 185, 190)

movementSpeedKnob.BorderSizePixel = 0
movementSpeedKnob.Parent =
	movementSpeedToggle

local movementSpeedKnobCorner =
	Instance.new("UICorner")

movementSpeedKnobCorner.CornerRadius =
	UDim.new(1, 0)

movementSpeedKnobCorner.Parent =
	movementSpeedKnob

movementSpeedButton =
	Instance.new("TextButton")

movementSpeedButton.Size =
	UDim2.fromScale(1, 1)

movementSpeedButton.BackgroundTransparency = 1
movementSpeedButton.BorderSizePixel = 0
movementSpeedButton.AutoButtonColor = false
movementSpeedButton.Text = ""
movementSpeedButton.ZIndex = 10
movementSpeedButton.Parent =
	movementSpeedToggle

movementSpeedValueLabel =
	Instance.new("TextLabel")

movementSpeedValueLabel.AnchorPoint =
	Vector2.new(1, 0)

movementSpeedValueLabel.Position =
	UDim2.new(1, -16, 0, 39)

movementSpeedValueLabel.Size =
	UDim2.fromOffset(42, 20)

movementSpeedValueLabel.BackgroundTransparency = 1

movementSpeedValueLabel.Text =
	string.format(
		"%.1f",
		movementSpeedValue
	)

movementSpeedValueLabel.TextColor3 =
	Color3.fromRGB(145, 145, 152)

movementSpeedValueLabel.TextSize = 10
movementSpeedValueLabel.Font =
	Enum.Font.GothamMedium

movementSpeedValueLabel.TextXAlignment =
	Enum.TextXAlignment.Right

movementSpeedValueLabel.Parent =
	movementSpeedFrame

movementSpeedSlider =
	Instance.new("TextButton")

movementSpeedSlider.Position =
	UDim2.fromOffset(16, 43)

movementSpeedSlider.Size =
	UDim2.new(1, -75, 0, 5)

movementSpeedSlider.BackgroundColor3 =
	Color3.fromRGB(42, 42, 47)

movementSpeedSlider.BorderSizePixel = 0
movementSpeedSlider.AutoButtonColor = false
movementSpeedSlider.Text = ""
movementSpeedSlider.Parent =
	movementSpeedFrame

local movementSpeedSliderCorner =
	Instance.new("UICorner")

movementSpeedSliderCorner.CornerRadius =
	UDim.new(1, 0)

movementSpeedSliderCorner.Parent =
	movementSpeedSlider

movementSpeedFill =
	Instance.new("Frame")

movementSpeedFill.Size =
	UDim2.new(
		movementSpeedValue / 10,
		0,
		1,
		0
	)

movementSpeedFill.BackgroundColor3 =
	Color3.fromRGB(210, 210, 215)

movementSpeedFill.BorderSizePixel = 0
movementSpeedFill.Parent =
	movementSpeedSlider

local movementSpeedFillCorner =
	Instance.new("UICorner")

movementSpeedFillCorner.CornerRadius =
	UDim.new(1, 0)

movementSpeedFillCorner.Parent =
	movementSpeedFill

-- Updates the speed slider visuals.
local function refreshMovementSpeedSlider()
	local alpha =
		math.clamp(
			movementSpeedValue / 10,
			0,
			1
		)

	movementSpeedFill.Size =
		UDim2.new(
			alpha,
			0,
			1,
			0
		)

	movementSpeedValueLabel.Text =
		string.format(
			"%.1f",
			movementSpeedValue
		)
end

movementSpeedButton.MouseButton1Click:
	Connect(function()
		if destroyed
			or not isOpen
			or isAnimating
		then
			return
		end

		setMovementSpeed(
			not movementSpeedEnabled
		)
	end)

movementSpeedSlider.MouseButton1Down:
	Connect(function()
		local function updateFromMouse(x)
			local alpha =
				math.clamp(
					(
						x
						- movementSpeedSlider.AbsolutePosition.X
					)
					/
					movementSpeedSlider.AbsoluteSize.X,
					0,
					1
				)

			local value =
				math.round(
					alpha * 100
				) / 10

			updateMovementSpeed(value)
			refreshMovementSpeedSlider()
		end

		updateFromMouse(
			UserInputService:GetMouseLocation().X
		)

		local moveConnection
		local endConnection

		moveConnection =
			UserInputService.InputChanged:
			Connect(function(input)
				if input.UserInputType ==
					Enum.UserInputType.MouseMovement
				then
					updateFromMouse(
						input.Position.X
					)
				end
			end)

		endConnection =
			UserInputService.InputEnded:
			Connect(function(input)
				if input.UserInputType ==
					Enum.UserInputType.MouseButton1
				then
					moveConnection:Disconnect()
					endConnection:Disconnect()
				end
			end)
	end)

refreshToggle(
	movementSpeedToggle,
	movementSpeedKnob,
	false
)

refreshMovementSpeedSlider()

-- =========================================================
-- VISUAL PAGE
-- =========================================================

local visualPage = pages.Visual

local visualScroll =
	Instance.new("ScrollingFrame")

visualScroll.Size =
	UDim2.fromScale(1, 1)

visualScroll.BackgroundTransparency = 1
visualScroll.BorderSizePixel = 0
visualScroll.ScrollBarThickness = 2

visualScroll.ScrollBarImageColor3 =
	Color3.fromRGB(70, 70, 76)

visualScroll.CanvasSize =
	UDim2.new(0, 0, 0, 0)

visualScroll.AutomaticCanvasSize =
	Enum.AutomaticSize.Y

visualScroll.Parent =
	visualPage

local visualPadding =
	Instance.new("UIPadding")

visualPadding.PaddingTop =
	UDim.new(0, 2)

visualPadding.PaddingLeft =
	UDim.new(0, 2)

visualPadding.PaddingRight =
	UDim.new(0, 8)

visualPadding.PaddingBottom =
	UDim.new(0, 5)

visualPadding.Parent =
	visualScroll

local visualLayout =
	Instance.new("UIListLayout")

visualLayout.Padding =
	UDim.new(0, 10)

visualLayout.SortOrder =
	Enum.SortOrder.LayoutOrder

visualLayout.Parent =
	visualScroll

-- =========================================================
-- CAMERA CONTROL
-- =========================================================

local cameraControlOrder = 5

local function createCameraControl(
	title,
	defaultValue,
	minValue,
	maxValue,
	decimalPlaces,
	callback
)
	local frame =
		Instance.new("Frame")

	frame.Size =
		UDim2.new(1, -4, 0, 58)

	frame.BackgroundColor3 =
		Color3.fromRGB(23, 23, 26)

	frame.BorderSizePixel = 0
	frame.LayoutOrder =
		cameraControlOrder

	cameraControlOrder += 1

	local corner =
		Instance.new("UICorner")

	corner.CornerRadius =
		UDim.new(0, 10)

	corner.Parent =
		frame

	local titleLabel =
		Instance.new("TextLabel")

	titleLabel.Position =
		UDim2.fromOffset(16, 2)

	titleLabel.Size =
		UDim2.new(1, -100, 0, 26)

	titleLabel.BackgroundTransparency = 1
	titleLabel.Text = title

	titleLabel.TextColor3 =
		Color3.fromRGB(238, 238, 242)

	titleLabel.TextSize = 13
	titleLabel.Font =
		Enum.Font.GothamMedium

	titleLabel.TextXAlignment =
		Enum.TextXAlignment.Left

	titleLabel.Parent =
		frame

	local toggle =
		Instance.new("Frame")

	toggle.AnchorPoint =
		Vector2.new(1, 0)

	toggle.Position =
		UDim2.new(1, -16, 0, 8)

	toggle.Size =
		UDim2.fromOffset(36, 19)

	toggle.BackgroundColor3 =
		Color3.fromRGB(42, 42, 47)

	toggle.BorderSizePixel = 0
	toggle.Parent =
		frame

	local toggleCorner =
		Instance.new("UICorner")

	toggleCorner.CornerRadius =
		UDim.new(1, 0)

	toggleCorner.Parent =
		toggle

	local knob =
		Instance.new("Frame")

	knob.Position =
		UDim2.fromOffset(2, 2)

	knob.Size =
		UDim2.fromOffset(15, 15)

	knob.BackgroundColor3 =
		Color3.fromRGB(185, 185, 190)

	knob.BorderSizePixel = 0
	knob.Parent =
		toggle

	local knobCorner =
		Instance.new("UICorner")

	knobCorner.CornerRadius =
		UDim.new(1, 0)

	knobCorner.Parent =
		knob

	local toggleButton =
		Instance.new("TextButton")

	toggleButton.Size =
		UDim2.fromScale(1, 1)

	toggleButton.BackgroundTransparency = 1
	toggleButton.BorderSizePixel = 0
	toggleButton.AutoButtonColor = false
	toggleButton.Text = ""
	toggleButton.Parent =
		toggle

	local slider =
		Instance.new("TextButton")

	slider.Position =
		UDim2.fromOffset(16, 38)

	slider.Size =
		UDim2.new(1, -70, 0, 6)

	slider.BackgroundColor3 =
		Color3.fromRGB(42, 42, 47)

	slider.BorderSizePixel = 0
	slider.AutoButtonColor = false
	slider.Text = ""
	slider.Parent =
		frame

	local sliderCorner =
		Instance.new("UICorner")

	sliderCorner.CornerRadius =
		UDim.new(1, 0)

	sliderCorner.Parent =
		slider

	local fill =
		Instance.new("Frame")

	fill.BackgroundColor3 =
		Color3.fromRGB(210, 210, 215)

	fill.BorderSizePixel = 0
	fill.Parent =
		slider

	local fillCorner =
		Instance.new("UICorner")

	fillCorner.CornerRadius =
		UDim.new(1, 0)

	fillCorner.Parent =
		fill

	local valueLabel =
		Instance.new("TextLabel")

	valueLabel.AnchorPoint =
		Vector2.new(1, 0)

	valueLabel.Position =
		UDim2.new(1, -8, 0, 31)

	valueLabel.Size =
		UDim2.fromOffset(55, 20)

	valueLabel.BackgroundTransparency = 1

	valueLabel.TextColor3 =
		Color3.fromRGB(145, 145, 152)

	valueLabel.TextSize = 10
	valueLabel.Font =
		Enum.Font.GothamMedium

	valueLabel.TextXAlignment =
		Enum.TextXAlignment.Right

	valueLabel.Parent =
		frame

	local enabled = false
	local value = defaultValue

	local function refresh()
		local alpha =
			math.clamp(
				(value - minValue)
				/
				(maxValue - minValue),
				0,
				1
			)

		fill.Size =
			UDim2.new(
				alpha,
				0,
				1,
				0
			)

		valueLabel.Text =
			string.format(
				"%."
					.. tostring(decimalPlaces)
					.. "f",
				value
			)

		refreshToggle(
			toggle,
			knob,
			enabled
		)
	end

	local function updateValue(x)
		local alpha =
			math.clamp(
				(
					x
					- slider.AbsolutePosition.X
				)
				/
				slider.AbsoluteSize.X,
				0,
				1
			)

		local multiplier =
			10 ^ decimalPlaces

		value =
			math.round(
				(
					minValue
					+ (
						maxValue
						- minValue
					)
					* alpha
				)
				* multiplier
			)
			/
			multiplier

		refresh()

		callback(
			value,
			enabled
		)
	end

	toggleButton.MouseButton1Click:
		Connect(function()
			enabled =
				not enabled

			refresh()

			callback(
				value,
				enabled
			)
		end)

	slider.MouseButton1Down:
		Connect(function()
			updateValue(
				UserInputService:GetMouseLocation().X
			)

			local moveConnection
			local endConnection

			moveConnection =
				UserInputService.InputChanged:
				Connect(function(input)
					if input.UserInputType ==
						Enum.UserInputType.MouseMovement
					then
						updateValue(
							input.Position.X
						)
					end
				end)

			endConnection =
				UserInputService.InputEnded:
				Connect(function(input)
					if input.UserInputType ==
						Enum.UserInputType.MouseButton1
					then
						moveConnection:Disconnect()
						endConnection:Disconnect()
					end
				end)
		end)

	refresh()

	frame.Parent =
		visualScroll

	return {
		frame = frame,
		refresh = refresh
	}
end

local fovControl =
	createCameraControl(
		getText("fovChanger"),
		DEFAULT_FOV,
		MIN_FOV,
		MAX_FOV,
		0,
		function(value, enabled)
			fovValue = value
			fovEnabled = enabled

			local camera =
				workspace.CurrentCamera

			if not camera then
				return
			end

			if enabled then
				lockedFieldOfView = value
				camera.FieldOfView = value
			else
				lockedFieldOfView = nil
			end
		end
	)

local aspectRatioControl =
	createCameraControl(
		getText("aspectRatio"),
		DEFAULT_ASPECT_RATIO,
		MIN_ASPECT_RATIO,
		MAX_ASPECT_RATIO,
		2,
		function(value, enabled)
			aspectRatioValue = value
			aspectRatioEnabled = enabled
		end
	)

-- =========================================================
-- CAMERA HOOK
-- =========================================================

cameraNewindexOriginal =
	hookmetamethod(
		game,
		"__newindex",
		newcclosure(function(self, key, value)
			if destroyed then
				return cameraNewindexOriginal(
					self,
					key,
					value
				)
			end

			if fovEnabled
				and not checkcaller()
				and self == workspace.CurrentCamera
				and key == "FieldOfView"
			then
				return
			end

			return cameraNewindexOriginal(
				self,
				key,
				value
			)
		end)
	)

-- =========================================================
-- CAMERA LOOP
-- =========================================================

cameraConnection =
	RunService.RenderStepped:Connect(function()
		if destroyed then
			return
		end

		local camera =
			workspace.CurrentCamera

		if not camera then
			return
		end

		if fovEnabled then
			local targetFov =
				lockedFieldOfView
				or fovValue

			if camera.FieldOfView ~= targetFov then
				camera.FieldOfView =
					targetFov
			end
		elseif lockedFieldOfView ~= nil then
			lockedFieldOfView = nil
		end

		if aspectRatioEnabled then
			camera.CFrame =
				camera.CFrame
				* CFrame.new(
					0,
					0,
					0,
					1,
					0,
					0,
					0,
					aspectRatioValue,
					0,
					0,
					0,
					1
				)
		end
	end)

-- =========================================================
-- COLOR EDITOR
-- =========================================================

local function createColorEditor(
	parent,
	setting
)
	local row = parent

	row.Size =
		UDim2.new(
			1,
			0,
			0,
			COLOR_CLOSED_HEIGHT
		)

	row.BackgroundTransparency = 1
	row.ClipsDescendants = true

	local button =
		Instance.new("TextButton")

	button.Size =
		UDim2.new(
			1,
			0,
			0,
			30
		)

	button.BackgroundColor3 =
		Color3.fromRGB(31, 31, 35)

	button.BorderSizePixel = 0
	button.AutoButtonColor = false
	button.Text = ""
	button.Parent = row

	local corner =
		Instance.new("UICorner")

	corner.CornerRadius =
		UDim.new(0, 7)

	corner.Parent =
		button

	local label =
		Instance.new("TextLabel")

	label.Position =
		UDim2.fromOffset(10, 0)

	label.Size =
		UDim2.new(1, -110, 1, 0)

	label.BackgroundTransparency = 1
	label.Text =
		getText("color")

	label.TextColor3 =
		Color3.fromRGB(165, 165, 172)

	label.TextSize = 12
	label.Font =
		Enum.Font.Gotham

	label.TextXAlignment =
		Enum.TextXAlignment.Left

	label.Parent =
		button

	local arrow =
		Instance.new("TextLabel")

	arrow.AnchorPoint =
		Vector2.new(1, 0.5)

	arrow.Position =
		UDim2.new(1, -58, 0.5, 0)

	arrow.Size =
		UDim2.fromOffset(18, 18)

	arrow.BackgroundTransparency = 1
	arrow.Text = "›"

	arrow.TextColor3 =
		Color3.fromRGB(130, 130, 137)

	arrow.TextSize = 18
	arrow.Font =
		Enum.Font.GothamMedium

	arrow.Parent =
		button

	local preview =
		Instance.new("Frame")

	preview.AnchorPoint =
		Vector2.new(1, 0.5)

	preview.Position =
		UDim2.new(1, -10, 0.5, 0)

	preview.Size =
		UDim2.fromOffset(42, 20)

	preview.BackgroundColor3 =
		setting.color

	preview.BorderSizePixel = 0
	preview.Parent =
		button

	local previewCorner =
		Instance.new("UICorner")

	previewCorner.CornerRadius =
		UDim.new(0, 6)

	previewCorner.Parent =
		preview

	local editor =
		Instance.new("Frame")

	editor.Position =
		UDim2.fromOffset(0, 38)

	editor.Size =
		UDim2.new(1, 0, 0, 116)

	editor.BackgroundColor3 =
		Color3.fromRGB(24, 24, 28)

	editor.BorderSizePixel = 0
	editor.Parent =
		row

	local editorCorner =
		Instance.new("UICorner")

	editorCorner.CornerRadius =
		UDim.new(0, 8)

	editorCorner.Parent =
		editor

	local largePreview =
		Instance.new("Frame")

	largePreview.Position =
		UDim2.fromOffset(10, 8)

	largePreview.Size =
		UDim2.fromOffset(28, 28)

	largePreview.BackgroundColor3 =
		setting.color

	largePreview.BorderSizePixel = 0
	largePreview.Parent =
		editor

	local largePreviewCorner =
		Instance.new("UICorner")

	largePreviewCorner.CornerRadius =
		UDim.new(0, 6)

	largePreviewCorner.Parent =
		largePreview

	local function getRgb()
		return
			math.round(
				setting.color.R * 255
			),
			math.round(
				setting.color.G * 255
			),
			math.round(
				setting.color.B * 255
			)
	end

	local function applyColor(
		red,
		green,
		blue
	)
		setting.color =
			Color3.fromRGB(
				math.clamp(
					math.round(red),
					0,
					255
				),
				math.clamp(
					math.round(green),
					0,
					255
				),
				math.clamp(
					math.round(blue),
					0,
					255
				)
			)

		preview.BackgroundColor3 =
			setting.color

		largePreview.BackgroundColor3 =
			setting.color

		if refreshEsp then
			refreshEsp()
		end
	end

	local sliderHolder =
		Instance.new("Frame")

	sliderHolder.Position =
		UDim2.fromOffset(10, 42)

	sliderHolder.Size =
		UDim2.new(1, -20, 0, 66)

	sliderHolder.BackgroundTransparency = 1
	sliderHolder.Parent =
		editor

	local sliderLayout =
		Instance.new("UIListLayout")

	sliderLayout.Padding =
		UDim.new(0, 4)

	sliderLayout.SortOrder =
		Enum.SortOrder.LayoutOrder

	sliderLayout.Parent =
		sliderHolder

	local sliders = {}

	local function createSlider(
		channel,
		order,
		getter,
		setter
	)
		local sliderRow =
			Instance.new("Frame")

		sliderRow.Size =
			UDim2.new(1, 0, 0, 19)

		sliderRow.BackgroundTransparency = 1
		sliderRow.LayoutOrder =
			order

		sliderRow.Parent =
			sliderHolder

		local channelLabel =
			Instance.new("TextLabel")

		channelLabel.Size =
			UDim2.fromOffset(18, 19)

		channelLabel.BackgroundTransparency = 1
		channelLabel.Text = channel

		channelLabel.TextColor3 =
			Color3.fromRGB(
				175,
				175,
				182
			)

		channelLabel.TextSize = 11
		channelLabel.Font =
			Enum.Font.GothamMedium

		channelLabel.TextXAlignment =
			Enum.TextXAlignment.Left

		channelLabel.Parent =
			sliderRow

		local track =
			Instance.new("Frame")

		track.Position =
			UDim2.fromOffset(22, 7)

		track.Size =
			UDim2.new(1, -60, 0, 4)

		track.BackgroundColor3 =
			Color3.fromRGB(45, 45, 50)

		track.BorderSizePixel = 0
		track.Parent =
			sliderRow

		local fill =
			Instance.new("Frame")

		fill.Size =
			UDim2.fromScale(
				getter() / 255,
				1
			)

		fill.BackgroundColor3 =
			Color3.fromRGB(210, 210, 215)

		fill.BorderSizePixel = 0
		fill.Parent =
			track

		local valueLabel =
			Instance.new("TextLabel")

		valueLabel.AnchorPoint =
			Vector2.new(1, 0)

		valueLabel.Position =
			UDim2.new(1, 0, 0, 0)

		valueLabel.Size =
			UDim2.fromOffset(30, 19)

		valueLabel.BackgroundTransparency = 1

		valueLabel.TextColor3 =
			Color3.fromRGB(
				145,
				145,
				152
			)

		valueLabel.TextSize = 10
		valueLabel.Font =
			Enum.Font.Gotham

		valueLabel.TextXAlignment =
			Enum.TextXAlignment.Right

		valueLabel.Parent =
			sliderRow

		local drag =
			Instance.new("TextButton")

		drag.Position =
			UDim2.fromOffset(22, -1)

		drag.Size =
			UDim2.new(1, -60, 0, 18)

		drag.BackgroundTransparency = 1
		drag.BorderSizePixel = 0
		drag.Text = ""

		drag.Parent =
			sliderRow

		local function refresh()
			local value =
				math.clamp(
					math.round(
						getter()
					),
					0,
					255
				)

			fill.Size =
				UDim2.fromScale(
					value / 255,
					1
				)

			valueLabel.Text =
				tostring(value)
		end

		local function setFromMouse(x)
			local relative =
				math.clamp(
					(
						x
						- track.AbsolutePosition.X
					)
					/
					track.AbsoluteSize.X,
					0,
					1
				)

			setter(
				math.round(
					relative * 255
				)
			)

			sliders.R.refresh()
			sliders.G.refresh()
			sliders.B.refresh()
		end

		drag.MouseButton1Down:
			Connect(function()
				setFromMouse(
					UserInputService:GetMouseLocation().X
				)

				local moveConnection
				local endConnection

				moveConnection =
					UserInputService.InputChanged:
					Connect(function(input)
						if input.UserInputType ==
							Enum.UserInputType.MouseMovement
						then
							setFromMouse(
								input.Position.X
							)
						end
					end)

				endConnection =
					UserInputService.InputEnded:
					Connect(function(input)
						if input.UserInputType ==
							Enum.UserInputType.MouseButton1
						then
							moveConnection:Disconnect()
							endConnection:Disconnect()
						end
					end)
			end)

		refresh()

		return {
			refresh = refresh
		}
	end

	sliders.R =
		createSlider(
			"R",
			1,
			function()
				return select(
					1,
					getRgb()
				)
			end,
			function(value)
				local _, green, blue =
					getRgb()

				applyColor(
					value,
					green,
					blue
				)
			end
		)

	sliders.G =
		createSlider(
			"G",
			2,
			function()
				return select(
					2,
					getRgb()
				)
			end,
			function(value)
				local red, _, blue =
					getRgb()

				applyColor(
					red,
					value,
					blue
				)
			end
		)

	sliders.B =
		createSlider(
			"B",
			3,
			function()
				return select(
					3,
					getRgb()
				)
			end,
			function(value)
				local red, green =
					getRgb()

				applyColor(
					red,
					green,
					value
				)
			end
		)

	local expanded = false

	local function refresh()
		preview.BackgroundColor3 =
			setting.color

		largePreview.BackgroundColor3 =
			setting.color

		sliders.R.refresh()
		sliders.G.refresh()
		sliders.B.refresh()
	end

	button.MouseButton1Click:
		Connect(function()
			if destroyed
				or not isOpen
			then
				return
			end

			expanded =
				not expanded

			if expanded then
				row.Size =
					UDim2.new(
						1,
						0,
						0,
						COLOR_OPEN_HEIGHT
					)

				arrow.Rotation = 90
			else
				row.Size =
					UDim2.new(
						1,
						0,
						0,
						COLOR_CLOSED_HEIGHT
					)

				arrow.Rotation = 0
			end

			refresh()
		end)

	return {
		refresh = refresh
	}
end

-- =========================================================
-- MODE
-- =========================================================

local function createModeSelector(
	parent,
	setting
)
	local holder =
		Instance.new("Frame")

	holder.Size =
		UDim2.fromOffset(150, 28)

	holder.BackgroundColor3 =
		Color3.fromRGB(18, 18, 21)

	holder.BorderSizePixel = 0
	holder.Parent =
		parent

	local corner =
		Instance.new("UICorner")

	corner.CornerRadius =
		UDim.new(0, 7)

	corner.Parent =
		holder

	local active =
		Instance.new("Frame")

	active.Size =
		UDim2.new(
			0.5,
			-3,
			1,
			-4
		)

	active.Position =
		UDim2.fromOffset(2, 2)

	active.BackgroundColor3 =
		Color3.fromRGB(40, 40, 46)

	active.BorderSizePixel = 0
	active.Parent =
		holder

	local activeCorner =
		Instance.new("UICorner")

	activeCorner.CornerRadius =
		UDim.new(0, 6)

	activeCorner.Parent =
		active

	local filledButton =
		Instance.new("TextButton")

	filledButton.Size =
		UDim2.new(
			0.5,
			-1,
			1,
			0
		)

	filledButton.BackgroundTransparency = 1
	filledButton.BorderSizePixel = 0
	filledButton.AutoButtonColor = false

	filledButton.Text =
		getText("filled")

	filledButton.TextColor3 =
		Color3.fromRGB(
			245,
			245,
			250
		)

	filledButton.TextSize = 11
	filledButton.Font =
		Enum.Font.GothamMedium

	filledButton.ZIndex = 2
	filledButton.Parent =
		holder

	local outlineButton =
		Instance.new("TextButton")

	outlineButton.Position =
		UDim2.new(
			0.5,
			1,
			0,
			0
		)

	outlineButton.Size =
		UDim2.new(
			0.5,
			-1,
			1,
			0
		)

	outlineButton.BackgroundTransparency = 1
	outlineButton.BorderSizePixel = 0
	outlineButton.AutoButtonColor = false

	outlineButton.Text =
		getText("outline")

	outlineButton.TextColor3 =
		Color3.fromRGB(
			140,
			140,
			147
		)

	outlineButton.TextSize = 11
	outlineButton.Font =
		Enum.Font.GothamMedium

	outlineButton.ZIndex = 2
	outlineButton.Parent =
		holder

	local function refresh()
		local filled =
			setting.mode == "Filled"

		active.Position =
			filled
			and UDim2.fromOffset(
				2,
				2
			)
			or UDim2.new(
				0.5,
				1,
				0,
				2
			)

		filledButton.TextColor3 =
			filled
			and Color3.fromRGB(
				245,
				245,
				250
			)
			or Color3.fromRGB(
				140,
				140,
				147
			)

		outlineButton.TextColor3 =
			filled
			and Color3.fromRGB(
				140,
				140,
				147
			)
			or Color3.fromRGB(
				245,
				245,
				250
			)

		if refreshEsp then
			refreshEsp()
		end
	end

	filledButton.MouseButton1Click:
		Connect(function()
			setting.mode = "Filled"
			refresh()
		end)

	outlineButton.MouseButton1Click:
		Connect(function()
			setting.mode = "Outline"
			refresh()
		end)

	refresh()

	return {
		holder = holder,
		filledButton = filledButton,
		outlineButton = outlineButton,
		refresh = refresh
	}
end

-- =========================================================
-- OPACITY
-- =========================================================

local function createOpacitySlider(
	parent,
	setting
)
	local holder =
		Instance.new("Frame")

	holder.Size =
		UDim2.fromOffset(150, 28)

	holder.BackgroundTransparency = 1
	holder.Parent =
		parent

	local track =
		Instance.new("Frame")

	track.Position =
		UDim2.fromOffset(0, 12)

	track.Size =
		UDim2.new(
			1,
			-42,
			0,
			4
		)

	track.BackgroundColor3 =
		Color3.fromRGB(
			42,
			42,
			47
		)

	track.BorderSizePixel = 0
	track.Parent =
		holder

	local fill =
		Instance.new("Frame")

	fill.Size =
		UDim2.fromScale(
			1 - setting.opacity,
			1
		)

	fill.BackgroundColor3 =
		Color3.fromRGB(
			220,
			220,
			225
		)

	fill.BorderSizePixel = 0
	fill.Parent =
		track

	local valueLabel =
		Instance.new("TextLabel")

	valueLabel.AnchorPoint =
		Vector2.new(1, 0)

	valueLabel.Position =
		UDim2.new(
			1,
			0,
			0,
			0
		)

	valueLabel.Size =
		UDim2.fromOffset(
			36,
			28
		)

	valueLabel.BackgroundTransparency = 1

	valueLabel.TextColor3 =
		Color3.fromRGB(
			145,
			145,
			152
		)

	valueLabel.TextSize = 10
	valueLabel.Font =
		Enum.Font.GothamMedium

	valueLabel.TextXAlignment =
		Enum.TextXAlignment.Right

	valueLabel.Parent =
		holder

	local dragButton =
		Instance.new("TextButton")

	dragButton.Position =
		UDim2.fromOffset(
			0,
			2
		)

	dragButton.Size =
		UDim2.new(
			1,
			-42,
			0,
			20
		)

	dragButton.BackgroundTransparency = 1
	dragButton.BorderSizePixel = 0
	dragButton.Text = ""
	dragButton.Parent =
		holder

	local function refresh()
		local visibleOpacity =
			1 - setting.opacity

		fill.Size =
			UDim2.new(
				visibleOpacity,
				0,
				1,
				0
			)

		valueLabel.Text =
			tostring(
				math.round(
					visibleOpacity
					* 100
				)
			)
			.. "%"

		if refreshEsp then
			refreshEsp()
		end
	end

	local function setValue(x)
		local relative =
			math.clamp(
				(
					x
					- track.AbsolutePosition.X
				)
				/
				track.AbsoluteSize.X,
				0,
				1
			)

		setting.opacity =
			1 - relative

		refresh()
	end

	dragButton.MouseButton1Down:
		Connect(function()
			setValue(
				UserInputService:GetMouseLocation().X
			)

			local moveConnection
			local endConnection

			moveConnection =
				UserInputService.InputChanged:
				Connect(function(input)
					if input.UserInputType ==
						Enum.UserInputType.MouseMovement
					then
						setValue(
							input.Position.X
						)
					end
				end)

			endConnection =
				UserInputService.InputEnded:
				Connect(function(input)
					if input.UserInputType ==
						Enum.UserInputType.MouseButton1
					then
						moveConnection:Disconnect()
						endConnection:Disconnect()
					end
				end)
		end)

	refresh()

	return {
		holder = holder,
		refresh = refresh
	}
end

-- =========================================================
-- PLAYERS ESP
-- =========================================================

local playersEspFrame =
	Instance.new("Frame")

playersEspFrame.Size =
	UDim2.new(
		1,
		-4,
		0,
		PLAYERS_HEADER_HEIGHT
	)

playersEspFrame.BackgroundColor3 =
	Color3.fromRGB(23, 23, 26)

playersEspFrame.BorderSizePixel = 0
playersEspFrame.ClipsDescendants = true
playersEspFrame.LayoutOrder = 3
playersEspFrame.Parent =
	visualScroll

local playersEspCorner =
	Instance.new("UICorner")

playersEspCorner.CornerRadius =
	UDim.new(0, 10)

playersEspCorner.Parent =
	playersEspFrame

local playersEspHeader =
	Instance.new("TextButton")

playersEspHeader.Size =
	UDim2.new(
		1,
		0,
		0,
		PLAYERS_HEADER_HEIGHT
	)

playersEspHeader.BackgroundTransparency = 1
playersEspHeader.BorderSizePixel = 0
playersEspHeader.AutoButtonColor = false
playersEspHeader.Text = ""
playersEspHeader.ZIndex = 30
playersEspHeader.Parent =
	playersEspFrame

local playersEspTitle =
	Instance.new("TextLabel")

playersEspTitle.Position =
	UDim2.fromOffset(16, 0)

playersEspTitle.Size =
	UDim2.new(
		1,
		-60,
		1,
		0
	)

playersEspTitle.BackgroundTransparency = 1
playersEspTitle.Text =
	getText("playersESP")

playersEspTitle.TextColor3 =
	Color3.fromRGB(
		238,
		238,
		242
	)

playersEspTitle.TextSize = 14
playersEspTitle.Font =
	Enum.Font.GothamMedium

playersEspTitle.TextXAlignment =
	Enum.TextXAlignment.Left

playersEspTitle.ZIndex = 31
playersEspTitle.Parent =
	playersEspHeader

local playersEspArrow =
	Instance.new("TextLabel")

playersEspArrow.AnchorPoint =
	Vector2.new(1, 0.5)

playersEspArrow.Position =
	UDim2.new(
		1,
		-18,
		0.5,
		0
	)

playersEspArrow.Size =
	UDim2.fromOffset(20, 20)

playersEspArrow.BackgroundTransparency = 1
playersEspArrow.Text = "›"

playersEspArrow.TextColor3 =
	Color3.fromRGB(
		140,
		140,
		147
	)

playersEspArrow.TextSize = 20
playersEspArrow.Font =
	Enum.Font.GothamMedium

playersEspArrow.ZIndex = 31
playersEspArrow.Parent =
	playersEspHeader

local playersEspOptions =
	Instance.new("Frame")

playersEspOptions.Position =
	UDim2.fromOffset(
		10,
		PLAYERS_TOP_PADDING
	)

playersEspOptions.Size =
	UDim2.new(
		1,
		-20,
		0,
		0
	)

playersEspOptions.BackgroundTransparency = 1
playersEspOptions.Visible = false
playersEspOptions.Parent =
	playersEspFrame

local playersEspOptionsLayout =
	Instance.new("UIListLayout")

playersEspOptionsLayout.Padding =
	UDim.new(
		0,
		ESP_GAP
	)

playersEspOptionsLayout.SortOrder =
	Enum.SortOrder.LayoutOrder

playersEspOptionsLayout.Parent =
	playersEspOptions

-- =========================================================
-- OBJECT ESP
-- =========================================================

local objectEspFrame =
	Instance.new("Frame")

objectEspFrame.Size =
	UDim2.new(
		1,
		-4,
		0,
		OBJECT_ESP_HEADER_HEIGHT
	)

objectEspFrame.BackgroundColor3 =
	Color3.fromRGB(23, 23, 26)

objectEspFrame.BorderSizePixel = 0
objectEspFrame.ClipsDescendants = true
objectEspFrame.LayoutOrder = 4
objectEspFrame.Parent =
	visualScroll

local objectEspCorner =
	Instance.new("UICorner")

objectEspCorner.CornerRadius =
	UDim.new(0, 10)

objectEspCorner.Parent =
	objectEspFrame

local objectEspHeader =
	Instance.new("TextButton")

objectEspHeader.Size =
	UDim2.new(
		1,
		0,
		0,
		OBJECT_ESP_HEADER_HEIGHT
	)

objectEspHeader.BackgroundTransparency = 1
objectEspHeader.BorderSizePixel = 0
objectEspHeader.AutoButtonColor = false
objectEspHeader.Text = ""
objectEspHeader.ZIndex = 30
objectEspHeader.Parent =
	objectEspFrame

local objectEspTitle =
	Instance.new("TextLabel")

objectEspTitle.Position =
	UDim2.fromOffset(16, 0)

objectEspTitle.Size =
	UDim2.new(
		1,
		-60,
		1,
		0
	)

objectEspTitle.BackgroundTransparency = 1
objectEspTitle.Text =
	getText("objectESP")

objectEspTitle.TextColor3 =
	Color3.fromRGB(
		238,
		238,
		242
	)

objectEspTitle.TextSize = 14
objectEspTitle.Font =
	Enum.Font.GothamMedium

objectEspTitle.TextXAlignment =
	Enum.TextXAlignment.Left

objectEspTitle.ZIndex = 31
objectEspTitle.Parent =
	objectEspHeader

local objectEspArrow =
	Instance.new("TextLabel")

objectEspArrow.AnchorPoint =
	Vector2.new(1, 0.5)

objectEspArrow.Position =
	UDim2.new(
		1,
		-18,
		0.5,
		0
	)

objectEspArrow.Size =
	UDim2.fromOffset(
		20,
		20
	)

objectEspArrow.BackgroundTransparency = 1
objectEspArrow.Text = "›"

objectEspArrow.TextColor3 =
	Color3.fromRGB(
		140,
		140,
		147
	)

objectEspArrow.TextSize = 20
objectEspArrow.Font =
	Enum.Font.GothamMedium

objectEspArrow.ZIndex = 31
objectEspArrow.Parent =
	objectEspHeader

local objectEspOptions =
	Instance.new("Frame")

objectEspOptions.Position =
	UDim2.fromOffset(
		10,
		OBJECT_ESP_TOP_PADDING
	)

objectEspOptions.Size =
	UDim2.new(
		1,
		-20,
		0,
		0
	)

objectEspOptions.BackgroundTransparency = 1
objectEspOptions.Visible = false
objectEspOptions.Parent =
	objectEspFrame

local objectEspLayout =
	Instance.new("UIListLayout")

objectEspLayout.Padding =
	UDim.new(
		0,
		OBJECT_ESP_GAP
	)

objectEspLayout.SortOrder =
	Enum.SortOrder.LayoutOrder

objectEspLayout.Parent =
	objectEspOptions

-- =========================================================
-- ESP LAYOUT
-- =========================================================

local function refreshPlayersEsp()
	if not playersEspExpanded then
		return
	end

	local contentHeight =
		playersEspOptionsLayout
		.AbsoluteContentSize.Y

	playersEspOptions.Size =
		UDim2.new(
			1,
			-20,
			0,
			contentHeight
		)

	local targetHeight =
		PLAYERS_TOP_PADDING
		+ contentHeight
		+ PLAYERS_BOTTOM_PADDING

	TweenService:Create(
		playersEspFrame,
		TWEEN_SMOOTH,
		{
			Size =
				UDim2.new(
					1,
					-4,
					0,
					math.max(
						PLAYERS_HEADER_HEIGHT,
						targetHeight
					)
				)
		}
	):Play()
end

local function refreshObjectEsp()
	if not objectEspExpanded then
		return
	end

	local contentHeight =
		objectEspLayout.AbsoluteContentSize.Y

	objectEspOptions.Size =
		UDim2.new(
			1,
			-20,
			0,
			contentHeight
		)

	local targetHeight =
		OBJECT_ESP_TOP_PADDING
		+ contentHeight
		+ OBJECT_ESP_BOTTOM_PADDING

	TweenService:Create(
		objectEspFrame,
		TWEEN_SMOOTH,
		{
			Size =
				UDim2.new(
					1,
					-4,
					0,
					math.max(
						OBJECT_ESP_HEADER_HEIGHT,
						targetHeight
					)
				)
		}
	):Play()
end

playersEspOptionsLayout:
	GetPropertyChangedSignal(
		"AbsoluteContentSize"
	):
	Connect(function()
		if playersEspExpanded then
			task.defer(
				refreshPlayersEsp
			)
		end
	end)

objectEspLayout:
	GetPropertyChangedSignal(
		"AbsoluteContentSize"
	):
	Connect(function()
		if objectEspExpanded then
			task.defer(
				refreshObjectEsp
			)
		end
	end)

-- =========================================================
-- PLAYER DETECTION
-- =========================================================

local function getPlayerEspType(player)
	local team = player.Team

	if team then
		local teamName =
			string.lower(
				team.Name
			)

		if string.find(
			teamName,
			"killer",
			1,
			true
		) then
			return "Killer"
		end

		if string.find(
			teamName,
			"surviv",
			1,
			true
		) then
			return "Survivors"
		end
	end

	local character =
		player.Character

	if not character then
		return nil
	end

	local role =
		character:GetAttribute(
			"Role"
		)

	if typeof(role) ~= "string" then
		return nil
	end

	role =
		string.lower(role)

	if string.find(
		role,
		"killer",
		1,
		true
	) then
		return "Killer"
	end

	if string.find(
		role,
		"surviv",
		1,
		true
	) then
		return "Survivors"
	end

	return nil
end

-- =========================================================
-- SPECTATOR DETECTION
-- =========================================================

local function isLocalPlayerSpectator()
	local team =
		LocalPlayer.Team

	if team then
		local teamName =
			string.lower(
				team.Name
			)

		if teamName == "spectator"
			or teamName == "spectators"
			or string.find(
				teamName,
				"spectat",
				1,
				true
			)
		then
			return true
		end
	end

	local character =
		LocalPlayer.Character

	if character then
		local attributes = {
			"Spectator",
			"IsSpectator",
			"InSpectator"
		}

		for _, attributeName in ipairs(
			attributes
		) do
			local value =
				character:GetAttribute(
					attributeName
				)

			if value == true then
				return true
			end

			if typeof(value) == "string"
				and string.lower(value)
					== "spectator"
			then
				return true
			end
		end
	end

	local attributes = {
		"Spectator",
		"IsSpectator",
		"InSpectator"
	}

	for _, attributeName in ipairs(
		attributes
	) do
		local value =
			LocalPlayer:GetAttribute(
				attributeName
			)

		if value == true then
			return true
		end

		if typeof(value) == "string"
			and string.lower(value)
				== "spectator"
		then
			return true
		end
	end

	return false
end

-- =========================================================
-- WINDOW DETECTION
-- =========================================================

local function getWindowModel(instance)
	local current = instance

	while current
		and current ~= workspace
	do
		if current.Name == "Window" then
			return current
		end

		current = current.Parent
	end

	return nil
end

local function isWindowPart(instance)
	if not instance:IsA("BasePart") then
		return false
	end

	local name =
		string.lower(
			instance.Name
		)

	return
		name == "vaulttrigger"
		or name == "bottom"
		or name == "inviswall"
end

-- =========================================================
-- WINDOW BOTTOM
-- =========================================================

local function setWindowBottomVisible(
	window,
	visible
)
	if not window
		or not window.Parent
	then
		return
	end

	for _, descendant in ipairs(
		window:GetDescendants()
	) do
		if descendant:IsA("BasePart")
			and string.lower(
				descendant.Name
			) == "bottom"
		then
			if visible then
				if windowBottomTransparency[
					descendant
				] == nil
				then
					windowBottomTransparency[
						descendant
					] =
						descendant.Transparency
				end

				descendant.Transparency = 0
			else
				local originalTransparency =
					windowBottomTransparency[
						descendant
					]

				if originalTransparency ~= nil then
					descendant.Transparency =
						originalTransparency

					windowBottomTransparency[
						descendant
					] = nil
				end
			end
		end
	end
end

-- =========================================================
-- OBJECT DETECTION
-- =========================================================

local function getObjectEspType(instance)
	local rawName =
		instance.Name

	local name =
		string.lower(
			rawName
		)

	if rawName == "Window" then
		return "Windows"
	end

	if isWindowPart(instance) then
		if getWindowModel(instance) then
			return "Windows"
		end
	end

	if name == "pallet"
		or name == "palletwrong"
	then
		return "Pallets"
	end

	if string.find(
		name,
		"generator",
		1,
		true
	) then
		return "Generators"
	end

	if string.find(
		name,
		"hook",
		1,
		true
	) then
		return "Hooks"
	end

	return nil
end

local function getEspAdornee(
	instance,
	category
)
	if category == "Windows" then
		if instance.Name == "Window" then
			return instance
		end

		local window =
			getWindowModel(
				instance
			)

		if window then
			return window
		end
	end

	if instance:IsA("BasePart") then
		return instance
	end

	if instance:IsA("Model") then
		return instance
	end

	return nil
end

-- =========================================================
-- HIGHLIGHTS
-- =========================================================

local function removeEspHighlight(target)
	local highlight =
		espHighlights[target]

	if highlight then
		highlight:Destroy()
		espHighlights[target] =
			nil
	end
end

local function updateEspHighlight(
	target,
	setting
)
	if not target
		or not target.Parent
	then
		removeEspHighlight(
			target
		)

		return
	end

	local highlight =
		espHighlights[target]

	if not highlight then
		highlight =
			Instance.new(
				"Highlight"
			)

		highlight.Name =
			"MoggedESP"

		highlight.DepthMode =
			Enum.HighlightDepthMode.AlwaysOnTop

		highlight.Adornee =
			target

		highlight.Parent =
			espContainer

		espHighlights[target] =
			highlight
	end

	highlight.Enabled =
		setting.enabled

	highlight.FillColor =
		setting.color

	highlight.OutlineColor =
		setting.color

	if setting.mode ==
		"Filled"
	then
		highlight.FillTransparency =
			math.clamp(
				setting.opacity,
				0,
				1
			)

		highlight.OutlineTransparency =
			0
	else
		highlight.FillTransparency = 1

		highlight.OutlineTransparency =
			math.clamp(
				setting.opacity,
				0,
				1
			)
	end
end

-- =========================================================
-- OBJECT CACHE
-- =========================================================

local function registerEspObject(instance)
	local category =
		getObjectEspType(
			instance
		)

	if not category then
		return
	end

	local adornee =
		getEspAdornee(
			instance,
			category
		)

	if not adornee then
		return
	end

	local cacheKey =
		adornee

	if cachedObjects[
		cacheKey
	] then
		return
	end

	cachedObjects[
		cacheKey
	] = {
		category = category,
		adornee = adornee
	}
end

local function unregisterEspObject(
	instance
)
	local data =
		cachedObjects[
			instance
		]

	if data then
		if data.category ==
			"Windows"
		then
			setWindowBottomVisible(
				data.adornee,
				false
			)
		end

		removeEspHighlight(
			data.adornee
		)

		cachedObjects[
			instance
		] = nil
	end

	local category =
		getObjectEspType(
			instance
		)

	if category ==
		"Windows"
	then
		local window =
			getEspAdornee(
				instance,
				category
			)

		if window then
			local data2 =
				cachedObjects[
					window
				]

			if data2 then
				setWindowBottomVisible(
					data2.adornee,
					false
				)

				removeEspHighlight(
					data2.adornee
				)

				cachedObjects[
					window
				] = nil
			end
		end
	end
end

for _, instance in ipairs(
	workspace:GetDescendants()
) do
	registerEspObject(
		instance
	)
end

workspace.DescendantAdded:
	Connect(function(instance)
		registerEspObject(
			instance
		)

		local category =
			getObjectEspType(
				instance
			)

		if category ==
			"Windows"
		then
			local window =
				getEspAdornee(
					instance,
					category
				)

			if window then
				registerEspObject(
					window
				)
			end
		end
	end)

workspace.DescendantRemoving:
	Connect(function(instance)
		unregisterEspObject(
			instance
		)
	end)

-- =========================================================
-- REFRESH OBJECT ESP
-- =========================================================

local function refreshObjectHighlights()
	local character =
		LocalPlayer.Character

	local hrp =
		character
		and character:FindFirstChild(
			"HumanoidRootPart"
		)

	local spectator =
		isLocalPlayerSpectator()

	for cacheKey, data in pairs(
		cachedObjects
	) do
		if not data.adornee
			or not data.adornee.Parent
		then
			if data.category ==
				"Windows"
			then
				setWindowBottomVisible(
					data.adornee,
					false
				)
			end

			removeEspHighlight(
				data.adornee
			)

			cachedObjects[
				cacheKey
			] = nil

			continue
		end

		local setting =
			espSettings[
				data.category
			]

		if data.category ==
			"Windows"
		then
			setWindowBottomVisible(
				data.adornee,
				setting
					and setting.enabled
					and not spectator
			)
		end

		if not setting
			or not setting.enabled
		then
			removeEspHighlight(
				data.adornee
			)

			continue
		end

		if data.category ==
			"Windows"
			and spectator
		then
			removeEspHighlight(
				data.adornee
			)

			continue
		end

		local position

		if data.adornee:IsA(
			"BasePart"
		) then
			position =
				data.adornee.Position
		elseif data.adornee:IsA(
			"Model"
		) then
			local ok, pivot =
				pcall(function()
					return data.adornee:GetPivot()
				end)

			if ok then
				position =
					pivot.Position
			end
		end

		local inRange = true

		if hrp and position then
			inRange =
				(
					hrp.Position
					- position
				).Magnitude <= 300
		end

		if inRange then
			updateEspHighlight(
				data.adornee,
				setting
			)
		else
			removeEspHighlight(
				data.adornee
			)
		end
	end
end

-- =========================================================
-- REFRESH PLAYER ESP
-- =========================================================

local function refreshPlayerHighlights()
	for _, player in ipairs(
		Players:GetPlayers()
	) do
		if player ==
			LocalPlayer
		then
			continue
		end

		local character =
			player.Character

		local category =
			getPlayerEspType(
				player
			)

		if not character
			or not category
		then
			continue
		end

		local setting =
			espSettings[
				category
			]

		if setting
			and setting.enabled
		then
			updateEspHighlight(
				character,
				setting
			)
		else
			removeEspHighlight(
				character
			)
		end
	end
end

refreshEsp =
	function()
		if destroyed then
			return
		end

		refreshPlayerHighlights()
		refreshObjectHighlights()
	end

-- =========================================================
-- ESP PANEL
-- =========================================================

local function createEspPanel(
	name,
	parent,
	order,
	refreshCallback
)
	local setting =
		espSettings[
			name
		]

	local panel =
		Instance.new(
			"Frame"
		)

	panel.Name =
		name .. "Panel"

	panel.Size =
		UDim2.new(
			1,
			-4,
			0,
			ESP_HEADER_HEIGHT
		)

	panel.BackgroundColor3 =
		Color3.fromRGB(
			26,
			26,
			30
		)

	panel.BorderSizePixel = 0
	panel.ClipsDescendants = true
	panel.LayoutOrder =
		order
	panel.Parent =
		parent

	local corner =
		Instance.new("UICorner")

	corner.CornerRadius =
		UDim.new(0, 9)

	corner.Parent =
		panel

	local header =
		Instance.new(
			"TextButton"
		)

	header.Size =
		UDim2.new(
			1,
			0,
			0,
			ESP_HEADER_HEIGHT
		)

	header.BackgroundTransparency = 1
	header.BorderSizePixel = 0
	header.AutoButtonColor = false
	header.Text = ""
	header.ZIndex = 20
	header.Parent =
		panel

	local title =
		Instance.new(
			"TextLabel"
		)

	title.Position =
		UDim2.fromOffset(
			14,
			0
		)

	title.Size =
		UDim2.new(
			1,
			-105,
			0,
			ESP_HEADER_HEIGHT
		)

	title.BackgroundTransparency = 1
	title.Text =
		getText(
			string.lower(
				name
			)
		)

	title.TextColor3 =
		Color3.fromRGB(
			230,
			230,
			235
		)

	title.TextSize = 13
	title.Font =
		Enum.Font.GothamMedium

	title.TextXAlignment =
		Enum.TextXAlignment.Left

	title.Parent =
		header

	local toggle =
		Instance.new(
			"Frame"
		)

	toggle.AnchorPoint =
		Vector2.new(
			1,
			0.5
		)

	toggle.Position =
		UDim2.new(
			1,
			-40,
			0.5,
			0
		)

	toggle.Size =
		UDim2.fromOffset(
			36,
			19
		)

	toggle.BackgroundColor3 =
		Color3.fromRGB(
			42,
			42,
			47
		)

	toggle.BorderSizePixel = 0
	toggle.ZIndex = 25
	toggle.Parent =
		header

	local toggleCorner =
		Instance.new(
			"UICorner"
		)

	toggleCorner.CornerRadius =
		UDim.new(
			1,
			0
		)

	toggleCorner.Parent =
		toggle

	local knob =
		Instance.new(
			"Frame"
		)

	knob.Position =
		UDim2.fromOffset(
			2,
			2
		)

	knob.Size =
		UDim2.fromOffset(
			15,
			15
		)

	knob.BackgroundColor3 =
		Color3.fromRGB(
			185,
			185,
			190
		)

	knob.BorderSizePixel = 0
	knob.ZIndex = 26
	knob.Parent =
		toggle

	local knobCorner =
		Instance.new(
			"UICorner"
		)

	knobCorner.CornerRadius =
		UDim.new(
			1,
			0
		)

	knobCorner.Parent =
		knob

	local toggleButton =
		Instance.new(
			"TextButton"
		)

	toggleButton.Size =
		UDim2.fromScale(
			1,
			1
		)

	toggleButton.BackgroundTransparency = 1
	toggleButton.BorderSizePixel = 0
	toggleButton.AutoButtonColor = false
	toggleButton.Text = ""
	toggleButton.ZIndex = 27
	toggleButton.Parent =
		toggle

	local arrow =
		Instance.new(
			"TextLabel"
		)

	arrow.AnchorPoint =
		Vector2.new(
			1,
			0.5
		)

	arrow.Position =
		UDim2.new(
			1,
			-10,
			0.5,
			0
		)

	arrow.Size =
		UDim2.fromOffset(
			18,
			18
		)

	arrow.BackgroundTransparency = 1
	arrow.Text = "›"

	arrow.TextColor3 =
		Color3.fromRGB(
			130,
			130,
			137
		)

	arrow.TextSize = 18
	arrow.Font =
		Enum.Font.GothamMedium

	arrow.Parent =
		header

	local content =
		Instance.new(
			"Frame"
		)

	content.Position =
		UDim2.fromOffset(
			10,
			ESP_CONTENT_TOP
		)

	content.Size =
		UDim2.new(
			1,
			-20,
			0,
			0
		)

	content.BackgroundTransparency = 1
	content.Visible = false
	content.Parent =
		panel

	local contentLayout =
		Instance.new(
			"UIListLayout"
		)

	contentLayout.Padding =
		UDim.new(
			0,
			7
		)

	contentLayout.SortOrder =
		Enum.SortOrder.LayoutOrder

	contentLayout.Parent =
		content

	local colorRow =
		Instance.new(
			"Frame"
		)

	colorRow.Size =
		UDim2.new(
			1,
			0,
			0,
			COLOR_CLOSED_HEIGHT
		)

	colorRow.BackgroundTransparency = 1
	colorRow.LayoutOrder = 1
	colorRow.ClipsDescendants = true
	colorRow.Parent =
		content

	local colorEditor =
		createColorEditor(
			colorRow,
			setting
		)

	local modeRow =
		Instance.new(
			"Frame"
		)

	modeRow.Size =
		UDim2.new(
			1,
			0,
			0,
			30
		)

	modeRow.BackgroundTransparency = 1
	modeRow.LayoutOrder = 2
	modeRow.Parent =
		content

	local modeLabel =
		Instance.new(
			"TextLabel"
		)

	modeLabel.Size =
		UDim2.new(
			0.4,
			0,
			1,
			0
		)

	modeLabel.BackgroundTransparency = 1
	modeLabel.Text =
		getText(
			"mode"
		)

	modeLabel.TextColor3 =
		Color3.fromRGB(
			165,
			165,
			172
		)

	modeLabel.TextSize = 12
	modeLabel.Font =
		Enum.Font.Gotham

	modeLabel.TextXAlignment =
		Enum.TextXAlignment.Left

	modeLabel.Parent =
		modeRow

	local mode =
		createModeSelector(
			modeRow,
			setting
		)

	mode.holder.AnchorPoint =
		Vector2.new(
			1,
			0.5
		)

	mode.holder.Position =
		UDim2.new(
			1,
			0,
			0.5,
			0
		)

	local opacityRow =
		Instance.new(
			"Frame"
		)

	opacityRow.Size =
		UDim2.new(
			1,
			0,
			0,
			30
		)

	opacityRow.BackgroundTransparency = 1
	opacityRow.LayoutOrder = 3
	opacityRow.Parent =
		content

	local opacityLabel =
		Instance.new(
			"TextLabel"
		)

	opacityLabel.Size =
		UDim2.new(
			0.4,
			0,
			1,
			0
		)

	opacityLabel.BackgroundTransparency = 1
	opacityLabel.Text =
		getText(
			"opacity"
		)

	opacityLabel.TextColor3 =
		Color3.fromRGB(
			165,
			165,
			172
		)

	opacityLabel.TextSize = 12
	opacityLabel.Font =
		Enum.Font.Gotham

	opacityLabel.TextXAlignment =
		Enum.TextXAlignment.Left

	opacityLabel.Parent =
		opacityRow

	local opacity =
		createOpacitySlider(
			opacityRow,
			setting
		)

	opacity.holder.AnchorPoint =
		Vector2.new(
			1,
			0.5
		)

	opacity.holder.Position =
		UDim2.new(
			1,
			0,
			0.5,
			0
		)

	local expanded = false

	local function refreshPanel()
		if not expanded then
			return
		end

		local contentHeight =
			contentLayout.AbsoluteContentSize.Y

		content.Size =
			UDim2.new(
				1,
				-20,
				0,
				contentHeight
			)

		local targetHeight =
			ESP_CONTENT_TOP
			+ contentHeight
			+ ESP_CONTENT_BOTTOM

		TweenService:Create(
			panel,
			TWEEN_SMOOTH,
			{
				Size =
					UDim2.new(
						1,
						-4,
						0,
						targetHeight
					)
			}
		):Play()

		if refreshCallback then
			task.defer(
				refreshCallback
			)
		end
	end

	contentLayout:
		GetPropertyChangedSignal(
			"AbsoluteContentSize"
		):
		Connect(function()
			if expanded then
				task.defer(
					refreshPanel
				)
			end
		end)

	toggleButton.MouseButton1Click:
		Connect(function()
			if destroyed
				or not isOpen
			then
				return
			end

			setting.enabled =
				not setting.enabled

			refreshEsp()

			refreshToggle(
				toggle,
				knob,
				setting.enabled
			)
		end)

	header.MouseButton1Click:
		Connect(function()
			if destroyed
				or not isOpen
			then
				return
			end

			local mousePosition =
				UserInputService:GetMouseLocation()

			local togglePosition =
				toggle.AbsolutePosition

			local toggleSize =
				toggle.AbsoluteSize

			local insideToggle =
				mousePosition.X >=
					togglePosition.X
				and mousePosition.X <=
					togglePosition.X
					+ toggleSize.X
				and mousePosition.Y >=
					togglePosition.Y
				and mousePosition.Y <=
					togglePosition.Y
					+ toggleSize.Y

			if insideToggle then
				return
			end

			expanded =
				not expanded

			content.Visible =
				expanded

			if expanded then
				arrow.Rotation = 90
				refreshPanel()
			else
				arrow.Rotation = 0

				TweenService:Create(
					panel,
					TWEEN_SMOOTH,
					{
						Size =
							UDim2.new(
								1,
								-4,
								0,
								ESP_HEADER_HEIGHT
							)
					}
				):Play()
			end
		end)

	refreshToggle(
		toggle,
		knob,
		setting.enabled
	)

	return {
		title = title,
		colorEditor = colorEditor,
		modeLabel = modeLabel,
		opacityLabel = opacityLabel,
		mode = mode,
		opacity = opacity
	}
end

-- =========================================================
-- CREATE ESP PANELS
-- =========================================================

espPanels.Killer =
	createEspPanel(
		"Killer",
		playersEspOptions,
		1,
		refreshPlayersEsp
	)

espPanels.Survivors =
	createEspPanel(
		"Survivors",
		playersEspOptions,
		2,
		refreshPlayersEsp
	)

objectEspPanels.Pallets =
	createEspPanel(
		"Pallets",
		objectEspOptions,
		1,
		refreshObjectEsp
	)

objectEspPanels.Windows =
	createEspPanel(
		"Windows",
		objectEspOptions,
		2,
		refreshObjectEsp
	)

objectEspPanels.Generators =
	createEspPanel(
		"Generators",
		objectEspOptions,
		3,
		refreshObjectEsp
	)

objectEspPanels.Hooks =
	createEspPanel(
		"Hooks",
		objectEspOptions,
		4,
		refreshObjectEsp
	)

-- =========================================================
-- ESP OPEN / CLOSE
-- =========================================================

playersEspHeader.MouseButton1Click:
	Connect(function()
		if destroyed
			or not isOpen
		then
			return
		end

		playersEspExpanded =
			not playersEspExpanded

		if playersEspExpanded then
			playersEspOptions.Visible =
				true

			playersEspArrow.Rotation =
				90

			refreshPlayersEsp()
		else
			playersEspArrow.Rotation =
				0

			TweenService:Create(
				playersEspFrame,
				TWEEN_SMOOTH,
				{
					Size =
						UDim2.new(
							1,
							-4,
							0,
							PLAYERS_HEADER_HEIGHT
						)
				}
			):Play()

			task.delay(
				0.35,
				function()
					if not playersEspExpanded then
						playersEspOptions.Visible =
							false
					end
				end
			)
		end
	end)

objectEspHeader.MouseButton1Click:
	Connect(function()
		if destroyed
			or not isOpen
		then
			return
		end

		objectEspExpanded =
			not objectEspExpanded

		if objectEspExpanded then
			objectEspOptions.Visible =
				true

			objectEspArrow.Rotation =
				90

			refreshObjectEsp()
		else
			objectEspArrow.Rotation =
				0

			TweenService:Create(
				objectEspFrame,
				TWEEN_SMOOTH,
				{
					Size =
						UDim2.new(
							1,
							-4,
							0,
							OBJECT_ESP_HEADER_HEIGHT
						)
				}
			):Play()

			task.delay(
				0.35,
				function()
					if not objectEspExpanded then
						objectEspOptions.Visible =
							false
					end
				end
			)
		end
	end)

-- =========================================================
-- LANGUAGE
-- =========================================================

local function updateLanguage()
	languageLabel.Text =
		isRussian
		and "RU"
		or "ENG"

	tabs.Movement.title.Text =
		getText("movement")

	tabs.Visual.title.Text =
		getText("visual")

	tabs.Functions.title.Text =
		getText("functions")

	tabs.Misc.title.Text =
		getText("misc")

	tabs.GUI.title.Text =
		getText("gui")

	playersEspTitle.Text =
		getText("playersESP")

	objectEspTitle.Text =
		getText("objectESP")

	oldDbdMovementLabel.Text =
		getText("oldDbdMovement")

	noSlowLabel.Text =
		getText("noSlow")

	movementSpeedLabel.Text =
		getText("movementSpeed")

	for name, panel in pairs(
		espPanels
	) do
		panel.title.Text =
			getText(
				string.lower(name)
			)

		panel.modeLabel.Text =
			getText("mode")

		panel.opacityLabel.Text =
			getText("opacity")

		panel.mode.filledButton.Text =
			getText("filled")

		panel.mode.outlineButton.Text =
			getText("outline")

		panel.colorEditor.refresh()
		panel.mode.refresh()
		panel.opacity.refresh()
	end

	for name, panel in pairs(
		objectEspPanels
	) do
		panel.title.Text =
			getText(
				string.lower(name)
			)

		panel.modeLabel.Text =
			getText("mode")

		panel.opacityLabel.Text =
			getText("opacity")

		panel.mode.filledButton.Text =
			getText("filled")

		panel.mode.outlineButton.Text =
			getText("outline")

		panel.colorEditor.refresh()
		panel.mode.refresh()
		panel.opacity.refresh()
	end
end

languageButton.MouseButton1Click:
	Connect(function()
		isRussian =
			not isRussian

		updateLanguage()
	end)

-- =========================================================
-- PLAYER LISTENERS
-- =========================================================

Players.PlayerAdded:
	Connect(function(player)
		player.CharacterAdded:
			Connect(function()
				task.defer(
					refreshPlayerHighlights
				)
			end)

		player:GetPropertyChangedSignal(
			"Team"
		):Connect(function()
			task.defer(
				refreshPlayerHighlights
			)
		end)
	end)

Players.PlayerRemoving:
	Connect(function(player)
		if player.Character then
			removeEspHighlight(
				player.Character
			)
		end
	end)

LocalPlayer.CharacterAdded:
	Connect(function()
		task.defer(
			refreshEsp
		)

		lockedFieldOfView =
			fovEnabled
			and fovValue
			or nil
	end)

LocalPlayer:GetPropertyChangedSignal(
	"Team"
):Connect(function()
	task.defer(
		refreshEsp
	)
end)

LocalPlayer:GetAttributeChangedSignal(
	"Spectator"
):Connect(function()
	task.defer(
		refreshEsp
	)
end)

LocalPlayer:GetAttributeChangedSignal(
	"IsSpectator"
):Connect(function()
	task.defer(
		refreshEsp
	)
end)

LocalPlayer:GetAttributeChangedSignal(
	"InSpectator"
):Connect(function()
	task.defer(
		refreshEsp
	)
end)

-- =========================================================
-- REFRESH LOOP
-- =========================================================

task.spawn(function()
	while not destroyed do
		refreshEsp()

		if movementSpeedEnabled then
			for _, model in ipairs(
				getMovementSpeedModels()
			) do
				applyMovementSpeed(
					model
				)
			end
		end

		task.wait(0.25)
	end
end)

-- =========================================================
-- INTERACTION
-- =========================================================

local function setInteractionEnabled(enabled)
	mainFrame.Active =
		enabled

	sidebar.Active =
		enabled

	contentFrame.Active =
		enabled

	languageButton.Active =
		enabled

	for _, tabData in pairs(
		tabs
	) do
		tabData.button.Active =
			enabled
	end

	for _, page in pairs(
		pages
	) do
		page.Active =
			enabled
			and page.Visible
	end

	playersEspHeader.Active =
		enabled
		and currentTab == "Visual"

	objectEspHeader.Active =
		enabled
		and currentTab == "Visual"

	oldDbdMovementButton.Active =
		enabled
		and currentTab == "Movement"

	noSlowButton.Active =
		enabled
		and currentTab == "Movement"

	movementSpeedButton.Active =
		enabled
		and currentTab == "Movement"

	movementSpeedSlider.Active =
		enabled
		and currentTab == "Movement"
end

-- =========================================================
-- TITLE ANIMATION
-- =========================================================

local function animateTitle()
	if titleAnimationRunning
		or destroyed
	then
		return
	end

	titleAnimationRunning =
		true

	for _, letter in ipairs(
		titleLetters
	) do
		letter.TextColor3 =
			TITLE_BLACK
	end

	while not destroyed
		and isOpen
	do
		for index = 1,
			#titleLetters
		do
			if destroyed
				or not isOpen
			then
				break
			end

			TweenService:Create(
				titleLetters[index],
				LETTER_TWEEN,
				{
					TextColor3 =
						TITLE_WHITE
				}
			):Play()

			task.wait(
				LETTER_DELAY
			)
		end

		if destroyed
			or not isOpen
		then
			break
		end

		task.wait(0.15)

		for index =
			#titleLetters,
			1,
			-1
		do
			if destroyed
				or not isOpen
			then
				break
			end

			TweenService:Create(
				titleLetters[index],
				LETTER_TWEEN,
				{
					TextColor3 =
						TITLE_BLACK
				}
			):Play()

			task.wait(
				LETTER_DELAY
			)
		end

		task.wait(0.15)
	end

	titleAnimationRunning =
		false
end

-- =========================================================
-- GUI TRANSPARENCY
-- =========================================================

local function setGuiTransparency(
	transparency
)
	for _, letter in ipairs(
		titleLetters
	) do
		TweenService:Create(
			letter,
			TWEEN_SMOOTH,
			{
				TextTransparency =
					transparency
			}
		):Play()
	end

	TweenService:Create(
		subtitle,
		TWEEN_SMOOTH,
		{
			TextTransparency =
				transparency
		}
	):Play()

	TweenService:Create(
		languageLabel,
		TWEEN_SMOOTH,
		{
			TextTransparency =
				transparency
		}
	):Play()

	TweenService:Create(
		languageButton,
		TWEEN_SMOOTH,
		{
			BackgroundTransparency =
				transparency
		}
	):Play()

	TweenService:Create(
		separator,
		TWEEN_SMOOTH,
		{
			BackgroundTransparency =
				transparency
		}
	):Play()

	TweenService:Create(
		sidebar,
		TWEEN_SMOOTH,
		{
			BackgroundTransparency =
				transparency
		}
	):Play()

	TweenService:Create(
		tabSeparator,
		TWEEN_SMOOTH,
		{
			BackgroundTransparency =
				math.clamp(
					0.72 + transparency,
					0,
					1
				)
		}
	):Play()

	for _, tabData in pairs(
		tabs
	) do
		TweenService:Create(
			tabData.button,
			TWEEN_SMOOTH,
			{
				BackgroundTransparency =
					transparency
			}
		):Play()

		TweenService:Create(
			tabData.title,
			TWEEN_SMOOTH,
			{
				TextTransparency =
					transparency
			}
		):Play()
	end
end

-- =========================================================
-- OPEN
-- =========================================================

local function openGui()
	if destroyed
		or isAnimating
		or isOpen
	then
		return
	end

	isAnimating =
		true

	isOpen =
		true

	contentFrame.Visible =
		true

	setInteractionEnabled(
		false
	)

	mainFrame.Position =
		UDim2.fromScale(
			0.5,
			0.46
		)

	mainFrame.Size =
		HIDDEN_SIZE

	TweenService:Create(
		mainFrame,
		TWEEN_SMOOTH,
		{
			Position =
				UDim2.fromScale(
					0.5,
					0.5
				),

			Size =
				WINDOW_SIZE,

			BackgroundTransparency = 0
		}
	):Play()

	TweenService:Create(
		mainStroke,
		TWEEN_SMOOTH,
		{
			Transparency = 0
		}
	):Play()

	TweenService:Create(
		shadow,
		TWEEN_SMOOTH,
		{
			ImageTransparency =
				0.55
		}
	):Play()

	setGuiTransparency(
		0
	)

	task.spawn(
		animateTitle
	)

	task.defer(
		refreshEsp
	)

	task.delay(
		0.35,
		function()
			if destroyed then
				return
			end

			setInteractionEnabled(
				true
			)

			isAnimating =
				false
		end
	)
end

-- =========================================================
-- CLOSE
-- =========================================================

local function closeGui()
	if destroyed
		or isAnimating
		or not isOpen
	then
		return
	end

	isAnimating =
		true

	isOpen =
		false

	contentFrame.Visible =
		false

	setInteractionEnabled(
		false
	)

	TweenService:Create(
		mainFrame,
		TWEEN_SMOOTH,
		{
			Position =
				UDim2.fromScale(
					0.5,
					0.46
				),

			Size =
				HIDDEN_SIZE,

			BackgroundTransparency = 1
		}
	):Play()

	TweenService:Create(
		mainStroke,
		TWEEN_SMOOTH,
		{
			Transparency = 1
		}
	):Play()

	TweenService:Create(
		shadow,
		TWEEN_SMOOTH,
		{
			ImageTransparency = 1
		}
	):Play()

	setGuiTransparency(
		1
	)

	task.delay(
		0.35,
		function()
			if destroyed then
				return
			end

			for _, page in pairs(
				pages
			) do
				page.Active =
					false
			end

			isAnimating =
				false
		end
	)
end

-- =========================================================
-- DELETE
-- =========================================================

local function deleteGui()
	if destroyed
		or isAnimating
	then
		return
	end

	isAnimating =
		true

	isOpen =
		false

	contentFrame.Visible =
		false

	setInteractionEnabled(
		false
	)

	if oldDbdMovementEnabled then
		stopOldDbdMovement()
	end

	if noSlowEnabled then
		noSlowEnabled = false
		stopNoSlow()
	end

	if movementSpeedEnabled then
		movementSpeedEnabled = false
		stopMovementSpeed()
	end

	if cameraConnection then
		cameraConnection:Disconnect()
		cameraConnection = nil
	end

	local camera =
		workspace.CurrentCamera

	if camera
		and lockedFieldOfView ~= nil
	then
		camera.FieldOfView =
			lockedFieldOfView
	end

	lockedFieldOfView =
		nil

	fovEnabled =
		false

	if cameraNewindexOriginal then
		restorefunction(
			cameraNewindexOriginal
		)

		cameraNewindexOriginal =
			nil
	end

	for bottom, transparency in pairs(
		windowBottomTransparency
	) do
		if bottom
			and bottom.Parent
		then
			bottom.Transparency =
				transparency
		end

		windowBottomTransparency[
			bottom
		] = nil
	end

	for target, highlight in pairs(
		espHighlights
	) do
		highlight:Destroy()
		espHighlights[
			target
		] = nil
	end

	TweenService:Create(
		mainFrame,
		TWEEN_SMOOTH,
		{
			Position =
				UDim2.fromScale(
					0.5,
					0.46
				),

			Size =
				HIDDEN_SIZE,

			BackgroundTransparency = 1
		}
	):Play()

	TweenService:Create(
		mainStroke,
		TWEEN_SMOOTH,
		{
			Transparency = 1
		}
	):Play()

	TweenService:Create(
		shadow,
		TWEEN_SMOOTH,
		{
			ImageTransparency = 1
		}
	):Play()

	setGuiTransparency(
		1
	)

	task.delay(
		0.36,
		function()
			destroyed =
				true

			if screenGui then
				screenGui:Destroy()
			end
		end
	)
end

-- =========================================================
-- KEYBOARD
-- =========================================================

UserInputService.InputBegan:
	Connect(function(
		input,
		gameProcessed
	)
		if gameProcessed
			or destroyed
		then
			return
		end

		if input.KeyCode ==
			TOGGLE_KEY
		then
			if isOpen then
				closeGui()
			else
				openGui()
			end
		elseif input.KeyCode ==
			DELETE_KEY
		then
			deleteGui()
		end
	end)

-- =========================================================
-- START
-- =========================================================

pages.Movement.Visible =
	true

updateTabAppearance(
	"Movement",
	true,
	false
)

updateLanguage()

openGui()
