local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TextChatService = game:GetService("TextChatService")
local SXState: {[string]: any} = {}

local LocalPlayer = Players.LocalPlayer
if not LocalPlayer then
	return
end

local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local serverBuildRemote = ReplicatedStorage:FindFirstChild("SECTOR_X_BuildRequest")
if not serverBuildRemote then
	serverBuildRemote = ReplicatedStorage:WaitForChild("SECTOR_X_BuildRequest", 4)
end
local serverSyncEnabled = serverBuildRemote ~= nil and serverBuildRemote:IsA("RemoteFunction")
local function serverBuildRequest(action, payload)
	if not serverSyncEnabled or not serverBuildRemote or not serverBuildRemote.Parent then
		return false, "SERVER_SYNC_UNAVAILABLE"
	end
	local ok, accepted, result = pcall(function()
		return serverBuildRemote:InvokeServer(action, payload or {})
	end)
	if not ok then
		return false, "SERVER_REQUEST_FAILED"
	end
	if accepted ~= true then
		return false, tostring(result or "SERVER_REJECTED")
	end
	return true, result
end
local function findServerBuildObject(id, timeout)
	if type(id) ~= "string" then return nil end
	local function locate()
		for _, object in ipairs(Workspace:GetDescendants()) do
			if object:IsA("BasePart") and object:GetAttribute("SX_ServerBuildId") == id then
				return object
			end
		end
		return nil
	end
	local found = locate()
	if found then return found end
	local streamedPart
	local connection = Workspace.DescendantAdded:Connect(function(object)
		if object:IsA("BasePart") and object:GetAttribute("SX_ServerBuildId") == id then
			streamedPart = object
		end
	end)
	local deadline = os.clock() + (timeout or 3)
	local nextScan = os.clock() + 0.45
	while not streamedPart and os.clock() < deadline do
		task.wait(0.05)
		if os.clock() >= nextScan then
			streamedPart = locate()
			nextScan = os.clock() + 0.45
		end
	end
	connection:Disconnect()
	return streamedPart
end
if serverSyncEnabled then
	local verified = serverBuildRequest("STATUS", {})
	serverSyncEnabled = verified == true
end
local GUI_NAME = "ALDYBEEE_SECTOR_X_V27"
for _, legacyName in ipairs({GUI_NAME, "ALDYBEEE_SECTOR_X_V26", "ALDYBEEE_SECTOR_X_V25", "ALDYBEEE_SECTOR_X_V24", "ALDYBEEE_SECTOR_X_V23", "ALDYBEEE_SECTOR_X_V22", "ALDYBEEE_SECTOR_X_V21", "ALDYBEEE_SECTOR_X_V20", "ALDYBEEE_SECTOR_X_V19", "ALDYBEEE_SECTOR_X_V18", "ALDYBEEE_SECTOR_X_V17", "ALDYBEEE_SECTOR_X_V16", "ALDYBEEE_SECTOR_X_V15", "ALDYBEEE_SECTOR_X_V14", "ALDYBEEE_SECTOR_X_V13", "ALDYBEEE_SECTOR_X_V12", "ALDYBEEE_SECTOR_X_V11"}) do
	local legacyGui = PlayerGui:FindFirstChild(legacyName)
	if legacyGui then legacyGui:Destroy() end
end

-- PURE BLACK EDITION PALETTE (NO BLUE TINT)
local COLORS = {
	bg = Color3.fromRGB(6, 6, 6),
	header = Color3.fromRGB(10, 10, 10),
	sidebar = Color3.fromRGB(9, 9, 9),
	panel = Color3.fromRGB(12, 12, 12),
	card = Color3.fromRGB(8, 8, 8),
	cardHover = Color3.fromRGB(20, 20, 20),
	input = Color3.fromRGB(8, 8, 8),
	buttonBase = Color3.fromRGB(14, 14, 14),
	buttonHover = Color3.fromRGB(28, 28, 28),
	buttonActive = Color3.fromRGB(36, 36, 36),
	border = Color3.fromRGB(58, 58, 58),
	borderSoft = Color3.fromRGB(34, 34, 34),
	text = Color3.fromRGB(245, 245, 245),
	muted = Color3.fromRGB(155, 155, 155),
	dim = Color3.fromRGB(105, 105, 105),
	accent = Color3.fromRGB(235, 235, 235),
	accentText = Color3.fromRGB(12, 12, 12),
	green = Color3.fromRGB(92, 214, 141),
	red = Color3.fromRGB(235, 95, 95),
}

local palette = COLORS
local alive = true
local currentTab = "HOME"
local minimized = false
local windowHidden = false
local animationEnabled = true
local notificationsEnabled = true
local windowDragging = false
local windowResizing = false
local bubbleDragging = false
local bubbleMoved = false
local dragInput = nil
local resizeInput = nil
local bubbleInput = nil
local dragStart = nil
local resizeStart = nil
local bubbleStart = nil
local dragStartPosition = nil
local resizeStartSize = nil
local bubbleStartPosition = nil
local busy = false
local windowTransitioning = false
local savedPosition = UDim2.fromScale(0.24, 0.21)
local savedSize = UDim2.fromScale(0.52, 0.58)
local baseSize = UDim2.fromScale(0.52, 0.58)
local searchBox
local contentScroll
local pageTitle
local pageSubtitle
local mainWindow
local floatingButton
local reopenButton
local resizeHandle
local headerDragArea
local notificationLayer
local renderPage
local setWindowVisible

SXState.animatedGradients = {}
SXState.strokeAnimConn = nil
SXState.builderToolbar = nil
SXState.builderStatus = nil
SXState.freecamConnection = nil
SXState.freecamSavedState = nil
SXState.freecamRightMouseDown = false
SXState.freecamMoveSpeed = 42
SXState.stopBuildFreecam = nil
SXState.refreshBuildGizmo = nil
SXState.toggleLocalBuilder = nil
SXState.buildMoveResizeHandles = nil
SXState.buildRotateHandles = nil
SXState.buildHandleDragSnapshot = nil
SXState.buildHandleDragging = false
SXState.builderModeButtons = {}
SXState.builderAxisButtons = {}
SXState.updateBuilderButtonStates = nil
SXState.remoteViewerOverlay = nil
SXState.remoteViewerSearch = nil
SXState.remoteViewerList = nil
SXState.remoteViewerStatus = nil
SXState.remoteViewerEmpty = nil
SXState.remoteViewerResults = {}
SXState.remoteViewerScanBusy = false
SXState.remoteViewerInputConnection = nil
SXState.dexOverlay = nil
SXState.dexList = nil
SXState.dexSearch = nil
SXState.dexPropList = nil
SXState.dexPropSearch = nil
SXState.dexExpanded = {}
SXState.dexSelected = nil
SXState.chatSecOverlay = nil
SXState.chatSecList = nil
SXState.chatSecStatus = nil
SXState.followOverlay = nil
SXState.followPanel = nil
SXState.followSearch = nil
SXState.followPlayerList = nil
SXState.followPlayerEmpty = nil
SXState.followStatusLabel = nil
SXState.followTargetLabel = nil
SXState.followHeightLabel = nil
SXState.followDistanceLabel = nil
SXState.followFacingButton = nil
SXState.followHeightValue = 0
SXState.followDistanceValue = 0
SXState.followFacingEnabled = true
SXState.followTargetPlayer = nil
SXState.followRoot = nil
SXState.followHumanoid = nil
SXState.followPositionMover = nil
SXState.followGyro = nil
SXState.followAttachment = nil
SXState.followConnection = nil
SXState.followOldAutoRotate = nil
SXState.followOldWalkSpeed = nil
SXState.followOldJumpPower = nil
SXState.followOldJumpHeight = nil
SXState.followFixedLook = nil
SXState.followSliderSetter = nil
SXState.followSliderTouch = nil
SXState.followInputConnection = nil
SXState.followEndedConnection = nil
SXState.followPlayersAddedConnection = nil
SXState.followPlayersRemovingConnection = nil
SXState.openPlayerFollow = nil
SXState.closePlayerFollow = nil
SXState.renderFollowPlayerList = nil
SXState.stopPlayerFollow = nil
SXState.partController = {
	overlay = nil,
	panel = nil,
	status = nil,
	count = nil,
	resultsFrame = nil,
	radius = 150,
	maxParts = 100,
	speed = 5,
	autoScan = true,
	ignoreLarge = true,
	mode = "TORNADO",
	visualActive = false,
	visualParts = {},
	visualConnection = nil,
	scanLoopRunning = false,
	scanResults = {},
	dragging = false,
	resizing = false,
	dragOrigin = nil,
	resizeOrigin = nil,
	dragInput = nil,
	resizeInput = nil,
	dragStartPosition = nil,
	resizeStartSize = nil,
	inputConnection = nil,
	resizeGrip = nil,
}

SXState.flyActive = false
SXState.flyInputConnection = nil
SXState.flyVelocity = nil
SXState.flyGyro = nil
SXState.flyHumanoid = nil
SXState.flyRoot = nil
SXState.flyOldAutoRotate = true
SXState.flyTouchVertical = 0
SXState.flyTouchPanel = nil
SXState.flyAttachment = nil
SXState.stopLocalFly = nil
SXState.flySpeed = 55
SXState.flyBoostSpeed = 90

SXState.walkSpeedEnabled = false
SXState.walkSpeedValue = 32
SXState.walkSpeedOriginal = nil
SXState.walkSpeedHumanoid = nil
SXState.walkSpeedPresets = {16, 24, 32, 40, 50, 60, 75, 90, 100, 150, 200, 300, 500, 750, 1000}
SXState.resetWalkSpeed = nil
SXState.buildModeEnabled = false
SXState.buildEditMode = "MOVE"
SXState.buildAxis = "X"
SXState.buildStepValues = {0.25, 0.5, 1, 2, 4}
SXState.buildStepIndex = 3
SXState.buildRotationStep = 15
SXState.selectedBuildPart = nil
SXState.buildSelectionBox = nil
SXState.buildUndoHistory = {}
SXState.buildRedoHistory = {}
SXState.buildHistoryLimit = 60

SXState.espEnabled = false
SXState.espFolder = nil
SXState.espLocalAttachment = nil
SXState.espPlayerData = {}
SXState.espConnections = {}
SXState.stopPlayerESP = nil
SXState.togglePlayerESP = nil
SXState.xrayEnabled = false
SXState.xrayOriginals = {}
SXState.xrayAddedConn = nil
SXState.stopXRay = nil
SXState.toggleXRay = nil

local function new(className, properties, parent)
	local object = Instance.new(className)
	for key, value in pairs(properties or {}) do
		object[key] = value
	end
	if object:IsA("TextLabel") or object:IsA("TextButton") or object:IsA("TextBox") then
		object.Font = Enum.Font.GothamBold
		object.TextScaled = false
		if not properties or properties.TextSize == nil then
			object.TextSize = 13
		end
	end
	object.Parent = parent
	return object
end

local function bindTheme(object, property, key)
	object[property] = palette[key]
end

local function corner(parent, radius)
	return new("UICorner", {CornerRadius = UDim.new(0, radius or 8)}, parent)
end

local function stroke(parent, key, thickness, transparency)
	local strokeColor = COLORS.border
	if key == "borderSoft" then
		strokeColor = COLORS.borderSoft
	elseif key == "bg" then
		strokeColor = COLORS.bg
	end
	return new("UIStroke", {
		Thickness = thickness or 1,
		Transparency = transparency or 0.25,
		Color = strokeColor,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, parent)
end

-- ANIMATED CRAWLING STROKE (Stroke bergerak mondar-mandir mengelilingi panel)
local function addCrawlingStroke(parent, thickness, speed)
	local st = new("UIStroke", {
		Thickness = thickness or 1.6,
		Transparency = 0,
		Color = Color3.fromRGB(255, 255, 255),
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, parent)

	local grad = new("UIGradient", {
		Rotation = 0,
		Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0.00, Color3.fromRGB(32, 32, 32)),
			ColorSequenceKeypoint.new(0.40, Color3.fromRGB(38, 38, 38)),
			ColorSequenceKeypoint.new(0.50, Color3.fromRGB(255, 255, 255)),
			ColorSequenceKeypoint.new(0.60, Color3.fromRGB(38, 38, 38)),
			ColorSequenceKeypoint.new(1.00, Color3.fromRGB(32, 32, 32)),
		}),
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0.00, 0.55),
			NumberSequenceKeypoint.new(0.42, 0.45),
			NumberSequenceKeypoint.new(0.50, 0.00),
			NumberSequenceKeypoint.new(0.58, 0.45),
			NumberSequenceKeypoint.new(1.00, 0.55),
		}),
	}, st)

	table.insert(SXState.animatedGradients, {grad = grad, speed = speed or 95})
	return st
end

local function textLabel(parent, text, pos, size, fontSize, key, font, align)
	local label = new("TextLabel", {
		BackgroundTransparency = 1,
		Position = pos,
		Size = size,
		Text = text,
		TextColor3 = palette[key or "text"],
		Font = font or Enum.Font.GothamBold,
		TextSize = fontSize or 12,
		TextScaled = false,
		TextWrapped = true,
		TextXAlignment = align or Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Center,
	}, parent)
	bindTheme(label, "TextColor3", key or "text")
	new("UITextSizeConstraint", {
		MinTextSize = math.max(9, math.floor((fontSize or 12) * 0.85)),
		MaxTextSize = math.max(12, math.floor((fontSize or 12) * 1.15)),
	}, label)
	return label
end

local function playTween(object, duration, properties, style, direction)
	if not object or not object.Parent then return nil end
	local info = TweenInfo.new(
		duration or 0.16,
		style or Enum.EasingStyle.Quad,
		direction or Enum.EasingDirection.Out
	)
	local tw = TweenService:Create(object, info, properties)
	tw:Play()
	return tw
end

local function addStaticButtonSheen(button)
	if not button or button:GetAttribute("SX_STATIC_SHEEN") then return end
	button:SetAttribute("SX_STATIC_SHEEN", true)
	local sheen = new("Frame", {
		Name = "StaticPremiumSheen",
		Position = UDim2.new(0.06, 0, 0, 1),
		Size = UDim2.new(0.88, 0, 0, 1),
		BackgroundColor3 = Color3.fromRGB(255, 255, 255),
		BackgroundTransparency = 0.82,
		BorderSizePixel = 0,
		Active = false,
		Selectable = false,
		ZIndex = button.ZIndex + 1,
	}, button)
	new("UIGradient", {
		Rotation = 0,
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 1),
			NumberSequenceKeypoint.new(0.5, 0.2),
			NumberSequenceKeypoint.new(1, 1),
		}),
	}, sheen)
end

local function bindClick(button, callback)
	button.Active = true
	button.Selectable = false
	local last = 0
	local function invoke()
		local now = os.clock()
		if now - last < 0.14 then return end
		last = now
		if callback then callback() end
	end
	button.Activated:Connect(invoke)
end

local function copyText(value)
	local clipboard = rawget(_G, "setclipboard")
	if type(clipboard) ~= "function" then
		return false
	end
	return pcall(clipboard, tostring(value))
end

local ScreenGui = new("ScreenGui", {
	Name = GUI_NAME,
	ResetOnSpawn = false,
	IgnoreGuiInset = true,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	DisplayOrder = 950,
}, PlayerGui)

-- Single lightweight loop for all crawling strokes
SXState.strokeAnimConn = RunService.RenderStepped:Connect(function(dt)
	if not alive or not animationEnabled then return end
	for _, item in ipairs(SXState.animatedGradients) do
		if item.grad and item.grad.Parent then
			item.grad.Rotation = (item.grad.Rotation + dt * item.speed) % 360
		end
	end
end)

ScreenGui.Destroying:Connect(function()
	alive = false
	if SXState.strokeAnimConn then SXState.strokeAnimConn:Disconnect(); SXState.strokeAnimConn = nil end
	if SXState.stopPlayerESP then pcall(function() SXState.stopPlayerESP(true) end) end
	if SXState.stopXRay then pcall(function() SXState.stopXRay(true) end) end
	if SXState.partController.stopVisual then pcall(SXState.partController.stopVisual) end
	_G.ALDYBEEE_SECTOR_X_StartPlayerFollow = nil
	_G.ALDYBEEE_SECTOR_X_FollowPlayerRoot = nil
	_G.ALDYBEEE_SECTOR_X_FormatFollowValue = nil
	_G.ALDYBEEE_SECTOR_X_UpdateFollowReadouts = nil
	_G.ALDYBEEE_SECTOR_X_PageEntries = nil
	_G.ALDYBEEE_SECTOR_X_InputIsPress = nil
	_G.ALDYBEEE_SECTOR_X_PointerOverHub = nil
	_G.ALDYBEEE_SECTOR_X_UpdateResponsive = nil
	if SXState.partController.inputConnection then SXState.partController.inputConnection:Disconnect(); SXState.partController.inputConnection = nil end
	if SXState.stopPlayerFollow then pcall(function() SXState.stopPlayerFollow(true) end) end
	if SXState.followInputConnection then SXState.followInputConnection:Disconnect(); SXState.followInputConnection = nil end
	if SXState.followEndedConnection then SXState.followEndedConnection:Disconnect(); SXState.followEndedConnection = nil end
	if SXState.followPlayersAddedConnection then SXState.followPlayersAddedConnection:Disconnect(); SXState.followPlayersAddedConnection = nil end
	if SXState.followPlayersRemovingConnection then SXState.followPlayersRemovingConnection:Disconnect(); SXState.followPlayersRemovingConnection = nil end
	if SXState.remoteViewerInputConnection then SXState.remoteViewerInputConnection:Disconnect(); SXState.remoteViewerInputConnection = nil end
	windowDragging = false
	windowResizing = false
	bubbleDragging = false
	if SXState.stopLocalFly then
		pcall(function() SXState.stopLocalFly(true) end)
	elseif SXState.flyInputConnection then
		SXState.flyInputConnection:Disconnect()
		SXState.flyInputConnection = nil
	end
	if SXState.freecamConnection then SXState.freecamConnection:Disconnect(); SXState.freecamConnection = nil end
	if SXState.freecamSavedState and SXState.freecamSavedState.camera and SXState.freecamSavedState.camera.Parent then
		pcall(function()
			SXState.freecamSavedState.camera.CameraType = SXState.freecamSavedState.cameraType
			SXState.freecamSavedState.camera.CameraSubject = SXState.freecamSavedState.cameraSubject
			SXState.freecamSavedState.camera.CFrame = SXState.freecamSavedState.cameraCFrame
			SXState.freecamSavedState.camera.FieldOfView = SXState.freecamSavedState.fieldOfView
		end)
	end
	if SXState.resetWalkSpeed then pcall(function() SXState.resetWalkSpeed(true) end) end
	if SXState.stopBuildFreecam then pcall(SXState.stopBuildFreecam) end
	if SXState.buildMoveResizeHandles then pcall(function() SXState.buildMoveResizeHandles:Destroy() end); SXState.buildMoveResizeHandles = nil end
	if SXState.buildRotateHandles then pcall(function() SXState.buildRotateHandles:Destroy() end); SXState.buildRotateHandles = nil end
	if SXState.buildSelectionBox then pcall(function() SXState.buildSelectionBox:Destroy() end); SXState.buildSelectionBox = nil end
end)

local camera = Workspace.CurrentCamera
local viewport = camera and camera.ViewportSize or Vector2.new(1280, 720)
local isSmall = viewport.X < 760
local initialW = isSmall and 0.92 or 0.52
local initialH = isSmall and 0.74 or 0.58
local initialX = (1 - initialW) * 0.5
local initialY = (1 - initialH) * 0.5
savedPosition = UDim2.fromScale(initialX, initialY)
savedSize = UDim2.fromScale(initialW, initialH)
baseSize = savedSize

-- LOADING SCREEN
local loading = new("Frame", {
	Name = "Loading",
	Size = UDim2.fromScale(1, 1),
	BackgroundColor3 = COLORS.bg,
	BorderSizePixel = 0,
	ZIndex = 200,
}, ScreenGui)
local loadingCard = new("Frame", {
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(isSmall and 290 or 360, 126),
	BackgroundColor3 = COLORS.panel,
	BorderSizePixel = 0,
	ZIndex = 201,
}, loading)
corner(loadingCard, 12)
stroke(loadingCard, "border", 1, 0.15)
local loadTitle = textLabel(loadingCard, "ALDYBEEE SECTOR X", UDim2.new(0, 20, 0, 20), UDim2.new(1, -40, 0, 28), 20, "text", Enum.Font.GothamBold, Enum.TextXAlignment.Center)
loadTitle.ZIndex = 202
local loadCaption = textLabel(loadingCard, "INITIALIZING PREMIUM INTERFACE", UDim2.new(0, 20, 0, 52), UDim2.new(1, -40, 0, 18), 10, "muted", Enum.Font.GothamBold, Enum.TextXAlignment.Center)
loadCaption.ZIndex = 202
local loadTrack = new("Frame", {
	Position = UDim2.new(0, 24, 1, -28),
	Size = UDim2.new(1, -48, 0, 6),
	BackgroundColor3 = COLORS.card,
	BorderSizePixel = 0,
	ZIndex = 202,
}, loadingCard)
corner(loadTrack, 6)
local loadFill = new("Frame", {
	Size = UDim2.fromScale(0, 1),
	BackgroundColor3 = COLORS.accent,
	BorderSizePixel = 0,
	ZIndex = 203,
}, loadTrack)
corner(loadFill, 6)

-- MAIN WINDOW
mainWindow = new("CanvasGroup", {
	Name = "MainWindow",
	AnchorPoint = Vector2.new(0, 0),
	Position = savedPosition,
	Size = savedSize,
	BackgroundColor3 = palette.bg,
	BackgroundTransparency = 0,
	GroupTransparency = 0,
	BorderSizePixel = 0,
	ClipsDescendants = true,
	Visible = false,
	Active = true,
}, ScreenGui)
bindTheme(mainWindow, "BackgroundColor3", "bg")
corner(mainWindow, 12)
addCrawlingStroke(mainWindow, 1.8, 105)

local backgroundImage = new("ImageLabel", {
	Name = "PremiumBackground",
	Position = UDim2.fromScale(0, 0),
	Size = UDim2.fromScale(1, 1),
	BackgroundTransparency = 1,
	Image = "rbxassetid://135779015015596",
	ImageTransparency = 0.35,
	ScaleType = Enum.ScaleType.Crop,
	BorderSizePixel = 0,
	ZIndex = 1,
	Active = false,
}, mainWindow)
corner(backgroundImage, 12)

local backgroundOverlay = new("Frame", {
	Name = "PremiumDarkOverlay",
	Position = UDim2.fromScale(0, 0),
	Size = UDim2.fromScale(1, 1),
	BackgroundColor3 = Color3.fromRGB(0, 0, 0),
	BackgroundTransparency = 0.28,
	BorderSizePixel = 0,
	ZIndex = 1,
	Active = false,
}, mainWindow)
corner(backgroundOverlay, 12)

-- HEADER
local header = new("Frame", {
	Name = "Header",
	Position = UDim2.new(0, 0, 0, 0),
	Size = UDim2.new(1, 0, 0, 56),
	BackgroundColor3 = palette.header,
	BackgroundTransparency = 0.08,
	BorderSizePixel = 0,
	Active = true,
	ZIndex = 5,
}, mainWindow)
bindTheme(header, "BackgroundColor3", "header")

new("Frame", {
	Position = UDim2.new(0, 0, 1, -1),
	Size = UDim2.new(1, 0, 0, 1),
	BackgroundColor3 = palette.borderSoft,
	BorderSizePixel = 0,
	ZIndex = 6,
}, header)

local shineSweep = new("Frame", {
	Name = "PremiumShineSweep",
	Position = UDim2.fromScale(-0.28, 0),
	Size = UDim2.fromScale(0.18, 1),
	BackgroundColor3 = Color3.fromRGB(255, 255, 255),
	BackgroundTransparency = 0.82,
	BorderSizePixel = 0,
	Rotation = 12,
	ZIndex = 7,
	Active = false,
}, header)
new("UIGradient", {
	Rotation = 0,
	Transparency = NumberSequence.new({
		NumberSequenceKeypoint.new(0, 1),
		NumberSequenceKeypoint.new(0.5, 0.2),
		NumberSequenceKeypoint.new(1, 1),
	}),
}, shineSweep)

task.spawn(function()
	while alive and shineSweep.Parent do
		shineSweep.Position = UDim2.fromScale(-0.28, 0)
		local shineTween = TweenService:Create(
			shineSweep,
			TweenInfo.new(2.4, Enum.EasingStyle.Linear, Enum.EasingDirection.Out),
			{Position = UDim2.fromScale(1.15, 0)}
		)
		shineTween:Play()
		shineTween.Completed:Wait()
		task.wait(1.4)
	end
end)

local logo = new("ImageLabel", {
	Name = "SectorXMonogram",
	AnchorPoint = Vector2.new(0, 0.5),
	Position = UDim2.new(0, 14, 0.5, 0),
	Size = UDim2.fromOffset(36, 36),
	BackgroundTransparency = 1,
	Image = "rbxassetid://108810962540808",
	ImageTransparency = 0,
	ScaleType = Enum.ScaleType.Fit,
	BorderSizePixel = 0,
	ZIndex = 8,
}, header)
corner(logo, 8)
stroke(logo, "borderSoft", 1, 0.35)
new("UIAspectRatioConstraint", {AspectRatio = 1}, logo)

local brandTitle = textLabel(header, "ALDYBEEE SECTOR X", UDim2.new(0, 60, 0, 10), UDim2.new(0.45, 0, 0, 20), 16, "text", Enum.Font.GothamBold)
brandTitle.ZIndex = 8; brandTitle.TextWrapped = false; brandTitle.TextTruncate = Enum.TextTruncate.AtEnd

local brandSub = textLabel(header, "BLACK EDITION  •  PREMIUM CLIENT UI", UDim2.new(0, 60, 0, 31), UDim2.new(0.45, 0, 0, 15), 10, "muted", Enum.Font.GothamBold)
brandSub.ZIndex = 8; brandSub.TextWrapped = false; brandSub.TextTruncate = Enum.TextTruncate.AtEnd

local statusPill = new("Frame", {
	AnchorPoint = Vector2.new(1, 0.5),
	Position = UDim2.new(1, -92, 0.5, 0),
	Size = UDim2.fromOffset(108, 26),
	BackgroundColor3 = COLORS.buttonBase,
	BackgroundTransparency = 0.25,
	BorderSizePixel = 0,
	ZIndex = 8,
}, header)
corner(statusPill, 13)
stroke(statusPill, "borderSoft", 1, 0.35)

local statusDot = new("Frame", {
	AnchorPoint = Vector2.new(0, 0.5),
	Position = UDim2.new(0, 10, 0.5, 0),
	Size = UDim2.fromOffset(7, 7),
	BackgroundColor3 = palette.green,
	BorderSizePixel = 0,
	ZIndex = 9,
}, statusPill)
corner(statusDot, 10)

local statusText = textLabel(statusPill, "READY • LOCAL", UDim2.new(0, 22, 0, 0), UDim2.new(1, -28, 1, 0), 9, "muted", Enum.Font.GothamBold, Enum.TextXAlignment.Center)
statusText.ZIndex = 9; statusText.TextWrapped = false

local function headerButton(text, rightOffset, callback)
	local button = new("TextButton", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -rightOffset, 0.5, 0),
		Size = UDim2.fromOffset(30, 30),
		BackgroundColor3 = COLORS.buttonBase,
		BackgroundTransparency = 0.25,
		Text = text,
		TextColor3 = palette.text,
		TextSize = 16,
		Font = Enum.Font.GothamBold,
		AutoButtonColor = false,
		BorderSizePixel = 0,
		ZIndex = 15,
	}, header)
	corner(button, 7)
	stroke(button, "borderSoft", 1, 0.3)
	addStaticButtonSheen(button)
	button.MouseEnter:Connect(function()
		if animationEnabled then playTween(button, 0.12, {BackgroundColor3 = COLORS.buttonHover, BackgroundTransparency = 0.1}) end
	end)
	button.MouseLeave:Connect(function()
		if animationEnabled then playTween(button, 0.14, {BackgroundColor3 = COLORS.buttonBase, BackgroundTransparency = 0.25}) end
	end)
	bindClick(button, callback)
	return button
end

local minimizeButton = headerButton("−", 50, function() end)
local closeButton = headerButton("×", 14, function() end)

headerDragArea = new("TextButton", {
	Name = "HeaderDragArea",
	Position = UDim2.new(0, 0, 0, 0),
	Size = UDim2.new(1, -210, 1, 0),
	BackgroundTransparency = 1,
	Text = "",
	AutoButtonColor = false,
	Active = true,
	Selectable = false,
	ZIndex = 10,
}, header)

-- BODY
local body = new("Frame", {
	Position = UDim2.new(0, 12, 0, 66),
	Size = UDim2.new(1, -24, 1, -104),
	BackgroundTransparency = 1,
	ZIndex = 4,
}, mainWindow)

local sidebar = new("Frame", {
	Position = UDim2.fromScale(0, 0),
	Size = UDim2.new(0.23, -6, 1, 0),
	BackgroundColor3 = palette.sidebar,
	BackgroundTransparency = 0.15,
	BorderSizePixel = 0,
	ZIndex = 5,
}, body)
bindTheme(sidebar, "BackgroundColor3", "sidebar")
corner(sidebar, 10)
stroke(sidebar, "borderSoft", 1, 0.25)

local menuHeading = textLabel(sidebar, "NAVIGATION", UDim2.new(0, 12, 0, 12), UDim2.new(1, -24, 0, 16), 9, "dim", Enum.Font.GothamBold)
menuHeading.ZIndex = 6

local navScroll = new("ScrollingFrame", {
	Position = UDim2.new(0, 8, 0, 36),
	Size = UDim2.new(1, -16, 1, -68),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 0,
	CanvasSize = UDim2.new(0, 0, 0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.Y,
	ClipsDescendants = true,
	Active = true,
	ZIndex = 6,
}, sidebar)
new("UIListLayout", {
	Padding = UDim.new(0, 6),
	SortOrder = Enum.SortOrder.LayoutOrder,
}, navScroll)

local sidebarFooter = textLabel(sidebar, "SECTOR X  V27", UDim2.new(0, 12, 1, -24), UDim2.new(1, -24, 0, 16), 9, "dim", Enum.Font.GothamBold)
sidebarFooter.ZIndex = 6

local contentPanel = new("Frame", {
	Position = UDim2.new(0.23, 6, 0, 0),
	Size = UDim2.new(0.77, -6, 1, 0),
	BackgroundColor3 = palette.panel,
	BackgroundTransparency = 0.16,
	BorderSizePixel = 0,
	ClipsDescendants = true,
	ZIndex = 5,
}, body)
bindTheme(contentPanel, "BackgroundColor3", "panel")
corner(contentPanel, 10)
addCrawlingStroke(contentPanel, 1.3, -85)

pageTitle = textLabel(contentPanel, "HOME", UDim2.new(0, 16, 0, 12), UDim2.new(1, -32, 0, 24), 18, "text", Enum.Font.GothamBold)
pageTitle.ZIndex = 6
pageSubtitle = textLabel(contentPanel, "Ringkasan akun dan sesi saat ini.", UDim2.new(0, 16, 0, 36), UDim2.new(1, -32, 0, 16), 11, "muted", Enum.Font.GothamBold)
pageSubtitle.ZIndex = 6

searchBox = new("TextBox", {
	Name = "SearchBox",
	Position = UDim2.new(0, 16, 0, 60),
	Size = UDim2.new(1, -32, 0, 34),
	BackgroundColor3 = palette.input,
	BackgroundTransparency = 0.08,
	Text = "",
	PlaceholderText = "SEARCH FEATURES...",
	PlaceholderColor3 = palette.dim,
	TextColor3 = palette.text,
	TextScaled = false,
	TextSize = 12,
	TextXAlignment = Enum.TextXAlignment.Left,
	ClearTextOnFocus = false,
	Font = Enum.Font.GothamBold,
	BorderSizePixel = 0,
	ZIndex = 6,
}, contentPanel)
bindTheme(searchBox, "TextColor3", "text")
corner(searchBox, 8)
stroke(searchBox, "borderSoft", 1, 0.25)
new("UIPadding", {PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 12)}, searchBox)

contentScroll = new("ScrollingFrame", {
	Name = "PageContent",
	Position = UDim2.new(0, 16, 0, 104),
	Size = UDim2.new(1, -32, 1, -114),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 4,
	ScrollBarImageColor3 = palette.border,
	CanvasSize = UDim2.new(0, 0, 0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.None,
	ScrollingDirection = Enum.ScrollingDirection.Y,
	ClipsDescendants = true,
	ElasticBehavior = Enum.ElasticBehavior.WhenScrollable,
	Active = true,
	ZIndex = 6,
}, contentPanel)
local contentLayout = new("UIListLayout", {
	Padding = UDim.new(0, 8),
	SortOrder = Enum.SortOrder.LayoutOrder,
}, contentScroll)
local function updateContentCanvas()
	if not contentScroll or not contentScroll.Parent or not contentLayout or not contentLayout.Parent then return end
	local contentHeight = math.ceil(contentLayout.AbsoluteContentSize.Y + 14)
	contentScroll.CanvasSize = UDim2.new(0, 0, 0, math.max(contentHeight, 0))
end
contentLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateContentCanvas)
new("UIPadding", {
	PaddingTop = UDim.new(0, 2),
	PaddingBottom = UDim.new(0, 6),
	PaddingRight = UDim.new(0, 6),
}, contentScroll)

-- FOOTER
local footer = new("Frame", {
	Position = UDim2.new(0, 0, 1, -30),
	Size = UDim2.new(1, 0, 0, 30),
	BackgroundColor3 = palette.header,
	BackgroundTransparency = 0.08,
	BorderSizePixel = 0,
	ZIndex = 5,
}, mainWindow)
bindTheme(footer, "BackgroundColor3", "header")

new("Frame", {
	Position = UDim2.new(0, 0, 0, 0),
	Size = UDim2.new(1, 0, 0, 1),
	BackgroundColor3 = palette.borderSoft,
	BorderSizePixel = 0,
	ZIndex = 6,
}, footer)

local footerLeft = textLabel(footer, "ALDYBEEE SECTOR X  •  BLACK EDITION", UDim2.new(0, 14, 0, 0), UDim2.new(0.48, 0, 1, 0), 9, "muted", Enum.Font.GothamBold)
footerLeft.ZIndex = 6

local footerRight = textLabel(footer, "Q MENU  •  E FLY  •  F ESP  •  ↑↓ SPEED", UDim2.new(0.45, 0, 0, 0), UDim2.new(0.55, -36, 1, 0), 9, "dim", Enum.Font.GothamBold, Enum.TextXAlignment.Right)
footerRight.ZIndex = 6

resizeHandle = new("TextButton", {
	Name = "ResizeGrip",
	AnchorPoint = Vector2.new(1, 1),
	Position = UDim2.new(1, -4, 1, -3),
	Size = UDim2.fromOffset(24, 24),
	BackgroundTransparency = 1,
	Text = "↘",
	TextColor3 = palette.muted,
	TextSize = 13,
	Font = Enum.Font.GothamBold,
	AutoButtonColor = false,
	Active = true,
	Selectable = false,
	ZIndex = 40,
}, mainWindow)

floatingButton = new("ImageButton", {
	Name = "SectorXFloatingMonogram",
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(56, 56),
	BackgroundTransparency = 1,
	Image = "rbxassetid://108810962540808",
	ImageTransparency = 0,
	ImageColor3 = Color3.fromRGB(255, 255, 255),
	ScaleType = Enum.ScaleType.Fit,
	AutoButtonColor = false,
	Active = true,
	Selectable = false,
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 120,
}, ScreenGui)
corner(floatingButton, 28)
stroke(floatingButton, "border", 1.5, 0.08)
addStaticButtonSheen(floatingButton)

reopenButton = new("TextButton", {
	Name = "ReopenALDYHub",
	AnchorPoint = Vector2.new(1, 1),
	Position = UDim2.new(1, -16, 1, -16),
	Size = UDim2.fromOffset(146, 36),
	BackgroundColor3 = COLORS.buttonBase,
	BackgroundTransparency = 0.15,
	Text = "SECTOR X  •  OPEN",
	TextColor3 = palette.text,
	TextSize = 12,
	Font = Enum.Font.GothamBold,
	AutoButtonColor = false,
	Active = true,
	Selectable = false,
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 110,
}, ScreenGui)
corner(reopenButton, 8)
stroke(reopenButton, "border", 1, 0.16)
addStaticButtonSheen(reopenButton)
reopenButton.MouseEnter:Connect(function()
	if animationEnabled then playTween(reopenButton, 0.11, {BackgroundColor3 = COLORS.buttonHover, BackgroundTransparency = 0.08}) end
end)
reopenButton.MouseLeave:Connect(function()
	if animationEnabled then playTween(reopenButton, 0.13, {BackgroundColor3 = COLORS.buttonBase, BackgroundTransparency = 0.15}) end
end)

notificationLayer = new("Frame", {
	Name = "NotificationLayer",
	Size = UDim2.fromScale(1, 1),
	BackgroundTransparency = 1,
	ZIndex = 300,
}, ScreenGui)

local function notify(message, kind)
	if not alive or not notificationsEnabled then return end
	local toast = new("Frame", {
		AnchorPoint = Vector2.new(1, 0),
		Position = UDim2.new(1, 340, 0, 20),
		Size = UDim2.fromOffset(isSmall and 270 or 320, 50),
		BackgroundColor3 = palette.panel,
		BorderSizePixel = 0,
		ZIndex = 301,
	}, notificationLayer)
	corner(toast, 9)
	stroke(toast, "border", 1, 0.15)
	local marker = new("Frame", {
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 10, 0.5, 0),
		Size = UDim2.new(0, 4, 0, 28),
		BackgroundColor3 = kind == "error" and palette.red or palette.green,
		BorderSizePixel = 0,
		ZIndex = 302,
	}, toast)
	corner(marker, 4)
	local label = textLabel(toast, tostring(message), UDim2.new(0, 22, 0, 6), UDim2.new(1, -32, 1, -12), 11, "text", Enum.Font.GothamBold)
	label.ZIndex = 303
	if animationEnabled then
		playTween(toast, 0.22, {Position = UDim2.new(1, -18, 0, 20)}, Enum.EasingStyle.Back)
	else
		toast.Position = UDim2.new(1, -18, 0, 20)
	end
	task.delay(2.5, function()
		if toast and toast.Parent then
			if animationEnabled then playTween(toast, 0.18, {Position = UDim2.new(1, 340, 0, 20)}) end
			task.delay(0.2, function()
				if toast then toast:Destroy() end
			end)
		end
	end)
end

-- FLY SYSTEM
local function getFlyInput()
	local cameraNow = Workspace.CurrentCamera
	local look = cameraNow and cameraNow.CFrame.LookVector or Vector3.new(0, 0, -1)
	local right = cameraNow and cameraNow.CFrame.RightVector or Vector3.new(1, 0, 0)

	local direction = Vector3.zero
	local keyboardMoving = false
	if UserInputService:IsKeyDown(Enum.KeyCode.W) then direction += look; keyboardMoving = true end
	if UserInputService:IsKeyDown(Enum.KeyCode.S) then direction -= look; keyboardMoving = true end
	if UserInputService:IsKeyDown(Enum.KeyCode.D) then direction += right; keyboardMoving = true end
	if UserInputService:IsKeyDown(Enum.KeyCode.A) then direction -= right; keyboardMoving = true end

	local vertical = SXState.flyTouchVertical
	if UserInputService:IsKeyDown(Enum.KeyCode.Space) then vertical += 1 end
	if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then vertical -= 1 end
	if vertical ~= 0 then direction += Vector3.yAxis * vertical end

	if not keyboardMoving then
		local character = LocalPlayer.Character
		local humanoid = character and character:FindFirstChildOfClass("Humanoid")
		if humanoid then
			direction += humanoid.MoveDirection
			if humanoid.Jump then direction += Vector3.yAxis end
		end
	end

	if direction.Magnitude > 1 then direction = direction.Unit end
	local boost = UserInputService:IsKeyDown(Enum.KeyCode.LeftShift)
	return direction, look, boost
end

local function createFlyTouchControls()
	if not UserInputService.TouchEnabled then return end
	if SXState.flyTouchPanel and SXState.flyTouchPanel.Parent then
		SXState.flyTouchPanel.Visible = true
		return
	end

	SXState.flyTouchPanel = new("Frame", {
		Name = "ALDY_FlyTouchControls",
		AnchorPoint = Vector2.new(1, 1),
		Position = UDim2.fromScale(0.98, 0.94),
		Size = UDim2.fromScale(0.16, 0.22),
		BackgroundTransparency = 1,
		ZIndex = 980,
	}, ScreenGui)

	local function makeVerticalButton(name, text, y, value)
		local button = new("TextButton", {
			Name = name,
			AnchorPoint = Vector2.new(0.5, 0.5),
			Position = UDim2.fromScale(0.5, y),
			Size = UDim2.fromScale(0.78, 0.43),
			BackgroundColor3 = COLORS.buttonBase,
			BackgroundTransparency = 0.25,
			Text = text,
			TextColor3 = COLORS.text,
			TextScaled = false,
			Font = Enum.Font.GothamBold,
			AutoButtonColor = false,
			ZIndex = 981,
		}, SXState.flyTouchPanel)
		corner(button, 9)
		stroke(button, "border", 1, 0.15)
		addStaticButtonSheen(button)
		button.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
				SXState.flyTouchVertical = value
			end
		end)
		button.InputEnded:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
				if SXState.flyTouchVertical == value then SXState.flyTouchVertical = 0 end
			end
		end)
	end
	makeVerticalButton("FlyUp", "UP", 0.25, 1)
	makeVerticalButton("FlyDown", "DOWN", 0.75, -1)
end

local function hideFlyTouchControls()
	SXState.flyTouchVertical = 0
	if SXState.flyTouchPanel then SXState.flyTouchPanel.Visible = false end
end

local function stopFlyInternal(silent)
	SXState.flyActive = false
	SXState.flyTouchVertical = 0
	if SXState.flyInputConnection then SXState.flyInputConnection:Disconnect(); SXState.flyInputConnection = nil end
	if SXState.flyVelocity then pcall(function() SXState.flyVelocity:Destroy() end); SXState.flyVelocity = nil end
	if SXState.flyGyro then pcall(function() SXState.flyGyro:Destroy() end); SXState.flyGyro = nil end
	if SXState.flyAttachment then pcall(function() SXState.flyAttachment:Destroy() end); SXState.flyAttachment = nil end
	local humanoid = SXState.flyHumanoid
	SXState.flyHumanoid = nil
	SXState.flyRoot = nil
	if humanoid and humanoid.Parent then
		pcall(function()
			humanoid.AutoRotate = SXState.flyOldAutoRotate
			if humanoid.Health > 0 then humanoid:ChangeState(Enum.HumanoidStateType.GettingUp) end
		end)
	end
	hideFlyTouchControls()
	if not silent and alive then
		notify("FLY DISABLED.", "success")
		if currentTab == "EXE" and renderPage then
			task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
		end
	end
end

SXState.stopLocalFly = stopFlyInternal

local function startLocalFly()
	local character = LocalPlayer.Character
	if not character then notify("Karakter belum tersedia.", "error"); return false end
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local root = character:FindFirstChild("HumanoidRootPart")
	if not humanoid or not root or humanoid.Health <= 0 then
		notify("Humanoid atau HumanoidRootPart belum siap.", "error")
		return false
	end

	stopFlyInternal(true)
	SXState.flyHumanoid = humanoid
	SXState.flyRoot = root
	SXState.flyOldAutoRotate = humanoid.AutoRotate

	local ok, err = pcall(function()
		SXState.flyAttachment = Instance.new("Attachment")
		SXState.flyAttachment.Name = "ALDY_LocalFlyAttachment"
		SXState.flyAttachment.Parent = root

		SXState.flyVelocity = Instance.new("LinearVelocity")
		SXState.flyVelocity.Name = "ALDY_LocalFlyVelocity"
		SXState.flyVelocity.Attachment0 = SXState.flyAttachment
		SXState.flyVelocity.RelativeTo = Enum.ActuatorRelativeTo.World
		SXState.flyVelocity.VelocityConstraintMode = Enum.VelocityConstraintMode.Vector
		SXState.flyVelocity.ForceLimitMode = Enum.ForceLimitMode.Magnitude
		SXState.flyVelocity.ForceLimitsEnabled = true
		SXState.flyVelocity.MaxForce = 1e8
		SXState.flyVelocity.VectorVelocity = Vector3.zero
		SXState.flyVelocity.Parent = root

		SXState.flyGyro = Instance.new("AlignOrientation")
		SXState.flyGyro.Name = "ALDY_LocalFlyOrientation"
		SXState.flyGyro.Mode = Enum.OrientationAlignmentMode.OneAttachment
		SXState.flyGyro.Attachment0 = SXState.flyAttachment
		SXState.flyGyro.MaxTorque = 1e8
		SXState.flyGyro.Responsiveness = 50
		SXState.flyGyro.RigidityEnabled = false
		SXState.flyGyro.CFrame = Workspace.CurrentCamera and Workspace.CurrentCamera.CFrame or root.CFrame
		SXState.flyGyro.Parent = root

		humanoid.AutoRotate = false
		humanoid:ChangeState(Enum.HumanoidStateType.Physics)
	end)

	if not ok then
		stopFlyInternal(true)
		notify("Gagal mengaktifkan Fly: " .. tostring(err), "error")
		return false
	end

	SXState.flyActive = true
	createFlyTouchControls()
	SXState.flyInputConnection = RunService.Heartbeat:Connect(function()
		if not alive or not SXState.flyActive then return end
		if not SXState.flyRoot or not SXState.flyRoot.Parent or not SXState.flyHumanoid or not SXState.flyHumanoid.Parent or SXState.flyHumanoid.Health <= 0 then
			stopFlyInternal(false)
			return
		end
		local direction, _, boost = getFlyInput()
		local speed = boost and SXState.flyBoostSpeed or SXState.flySpeed
		if SXState.flyVelocity and SXState.flyVelocity.Parent then
			SXState.flyVelocity.VectorVelocity = direction * speed
		end
		if SXState.flyGyro and SXState.flyGyro.Parent then
			local cameraNow = Workspace.CurrentCamera
			if cameraNow then
				SXState.flyGyro.CFrame = CFrame.lookAt(SXState.flyRoot.Position, SXState.flyRoot.Position + cameraNow.CFrame.LookVector)
			end
		end
	end)

	notify("FLY ACTIVE. ↑↓ ATUR SPEED • SHIFT BOOST • SPACE/CTRL NAIK TURUN.", "success")
	return true
end

local function requestFlyToggle()
	if SXState.flyActive then
		stopFlyInternal(false)
	else
		if startLocalFly() and currentTab == "EXE" and renderPage then
			task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
		end
	end
end

local function adjustFlySpeed(delta)
	SXState.flySpeed = math.clamp(SXState.flySpeed + delta, 15, 300)
	SXState.flyBoostSpeed = math.floor(SXState.flySpeed * 1.65)
	notify("FLY SPEED: " .. tostring(SXState.flySpeed) .. "  /  BOOST: " .. tostring(SXState.flyBoostSpeed), "success")
	if currentTab == "EXE" and renderPage then
		task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
	end
end

-- WALKSPEED SYSTEM
local function getCurrentHumanoid()
	local character = LocalPlayer.Character
	if not character then return nil end
	return character:FindFirstChildOfClass("Humanoid")
end

local function applyWalkSpeed(silent)
	local humanoid = getCurrentHumanoid()
	if not humanoid or humanoid.Health <= 0 then
		if not silent then notify("Humanoid belum siap untuk mengatur Walk Speed.", "error") end
		return false
	end
	if SXState.walkSpeedHumanoid ~= humanoid then
		SXState.walkSpeedHumanoid = humanoid
		SXState.walkSpeedOriginal = humanoid.WalkSpeed
	end
	local ok, err = pcall(function() humanoid.WalkSpeed = SXState.walkSpeedValue end)
	if not ok then
		if not silent then notify("Gagal mengatur Walk Speed: " .. tostring(err), "error") end
		return false
	end
	SXState.walkSpeedEnabled = true
	if not silent then notify("WALK SPEED ACTIVE: " .. tostring(SXState.walkSpeedValue) .. "  /  R TOGGLE", "success") end
	return true
end

SXState.resetWalkSpeed = function(silent)
	local humanoid = SXState.walkSpeedHumanoid
	if humanoid and humanoid.Parent and SXState.walkSpeedOriginal then
		pcall(function() humanoid.WalkSpeed = SXState.walkSpeedOriginal end)
	end
	SXState.walkSpeedEnabled = false
	SXState.walkSpeedHumanoid = nil
	SXState.walkSpeedOriginal = nil
	if not silent and alive then
		notify("WALK SPEED OFF  /  RESTORED.", "success")
		if currentTab == "EXE" and renderPage then
			task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
		end
	end
end

local function toggleWalkSpeed()
	if SXState.walkSpeedEnabled then SXState.resetWalkSpeed(false) else applyWalkSpeed(false) end
	if currentTab == "EXE" and renderPage then
		task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
	end
end

local function cycleWalkSpeed()
	local currentIndex = 1
	for index, value in ipairs(SXState.walkSpeedPresets) do
		if value == SXState.walkSpeedValue then currentIndex = index; break end
	end
	currentIndex = currentIndex % #SXState.walkSpeedPresets + 1
	SXState.walkSpeedValue = SXState.walkSpeedPresets[currentIndex]
	if SXState.walkSpeedEnabled then applyWalkSpeed(true) end
	notify("Preset Walk Speed: " .. tostring(SXState.walkSpeedValue), "success")
	if currentTab == "EXE" and renderPage then
		task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
	end
end

-- PLAYER ESP / TRACER SYSTEM
local function clearSinglePlayerESP(player)
	local data = SXState.espPlayerData[player]
	if not data then return end
	if data.charConn then pcall(function() data.charConn:Disconnect() end) end
	if data.beam then pcall(function() data.beam:Destroy() end) end
	if data.attachment then pcall(function() data.attachment:Destroy() end) end
	if data.billboard then pcall(function() data.billboard:Destroy() end) end
	SXState.espPlayerData[player] = nil
end

local function ensureLocalESPAttachment()
	local character = LocalPlayer.Character
	local root = character and character:FindFirstChild("HumanoidRootPart")
	if not root then return nil end
	if SXState.espLocalAttachment and SXState.espLocalAttachment.Parent == root then
		return SXState.espLocalAttachment
	end
	if SXState.espLocalAttachment then pcall(function() SXState.espLocalAttachment:Destroy() end) end
	local att = Instance.new("Attachment")
	att.Name = "SX_ESP_LocalAttachment"
	att.Parent = root
	SXState.espLocalAttachment = att
	return att
end

local function attachPlayerTracer(player)
	if not SXState.espEnabled or not alive or player == LocalPlayer then return end
	local data = SXState.espPlayerData[player]
	if not data then data = {}; SXState.espPlayerData[player] = data end

	if data.beam then pcall(function() data.beam:Destroy() end); data.beam = nil end
	if data.attachment then pcall(function() data.attachment:Destroy() end); data.attachment = nil end
	if data.billboard then pcall(function() data.billboard:Destroy() end); data.billboard = nil end

	local localAtt = ensureLocalESPAttachment()
	local targetChar = player.Character
	local targetRoot = targetChar and targetChar:FindFirstChild("HumanoidRootPart")
	if not localAtt or not targetRoot or not SXState.espFolder then return end

	local targetAtt = Instance.new("Attachment")
	targetAtt.Name = "SX_ESP_TargetAttachment"
	targetAtt.Parent = targetRoot

	local beam = Instance.new("Beam")
	beam.Name = "SX_ESP_Tracer_" .. player.Name
	beam.Attachment0 = localAtt
	beam.Attachment1 = targetAtt
	beam.Width0 = 0.08
	beam.Width1 = 0.08
	beam.FaceCamera = true
	beam.LightEmission = 1
	beam.LightInfluence = 0
	beam.Transparency = NumberSequence.new(0.15)
	beam.Color = ColorSequence.new(COLORS.accent)
	beam.Parent = SXState.espFolder

	local billboard = Instance.new("BillboardGui")
	billboard.Name = "SX_ESP_Label_" .. player.Name
	billboard.Adornee = targetRoot
	billboard.Size = UDim2.fromOffset(180, 28)
	billboard.StudsOffset = Vector3.new(0, 3.2, 0)
	billboard.AlwaysOnTop = true
	billboard.Parent = SXState.espFolder

	local localRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	local initialDist = localRoot and math.floor((localRoot.Position - targetRoot.Position).Magnitude + 0.5) or 0

	local nameLabel = new("TextLabel", {
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		Text = player.DisplayName .. " [" .. tostring(initialDist) .. " studs]",
		TextColor3 = COLORS.text,
		TextStrokeTransparency = 0.35,
		TextSize = 12,
		Font = Enum.Font.GothamBold,
	}, billboard)

	data.attachment = targetAtt; data.beam = beam; data.billboard = billboard; data.nameLabel = nameLabel; data.targetRoot = targetRoot
end

local function trackPlayerESP(player)
	if player == LocalPlayer then return end
	clearSinglePlayerESP(player)
	SXState.espPlayerData[player] = {
		charConn = player.CharacterAdded:Connect(function(char)
			if not SXState.espEnabled or not alive then return end
			char:WaitForChild("HumanoidRootPart", 8)
			task.wait(0.1)
			if SXState.espEnabled and alive then attachPlayerTracer(player) end
		end),
	}
	if player.Character then attachPlayerTracer(player) end
end

SXState.stopPlayerESP = function(silent)
	SXState.espEnabled = false
	for _, conn in ipairs(SXState.espConnections) do pcall(function() conn:Disconnect() end) end
	table.clear(SXState.espConnections)
	for player in pairs(SXState.espPlayerData) do clearSinglePlayerESP(player) end
	table.clear(SXState.espPlayerData)
	if SXState.espLocalAttachment then pcall(function() SXState.espLocalAttachment:Destroy() end); SXState.espLocalAttachment = nil end
	if SXState.espFolder then pcall(function() SXState.espFolder:Destroy() end); SXState.espFolder = nil end
	if not silent and alive then
		notify("PLAYER ESP TRACER OFF.", "success")
		if currentTab == "EXE" and renderPage then
			task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
		end
	end
end

local function startPlayerESP()
	SXState.stopPlayerESP(true)
	SXState.espEnabled = true
	local folder = Instance.new("Folder"); folder.Name = "ALDY_SECTOR_X_ESP"; folder.Parent = Workspace
	SXState.espFolder = folder
	ensureLocalESPAttachment()
	for _, player in ipairs(Players:GetPlayers()) do if player ~= LocalPlayer then trackPlayerESP(player) end end
	table.insert(SXState.espConnections, Players.PlayerAdded:Connect(function(player) if SXState.espEnabled and alive then trackPlayerESP(player) end end))
	table.insert(SXState.espConnections, Players.PlayerRemoving:Connect(function(player) clearSinglePlayerESP(player) end))
	table.insert(SXState.espConnections, LocalPlayer.CharacterAdded:Connect(function(char)
		if not SXState.espEnabled or not alive then return end
		char:WaitForChild("HumanoidRootPart", 8); task.wait(0.1)
		if SXState.espEnabled and alive then
			ensureLocalESPAttachment()
			for _, player in ipairs(Players:GetPlayers()) do if player ~= LocalPlayer and player.Character then attachPlayerTracer(player) end end
		end
	end))
	local lastUpdate = 0
	table.insert(SXState.espConnections, RunService.Heartbeat:Connect(function()
		if not SXState.espEnabled or not alive then return end
		local now = os.clock()
		if now - lastUpdate < 0.15 then return end
		lastUpdate = now
		local localRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
		if not localRoot then return end
		for player, data in pairs(SXState.espPlayerData) do
			if data.nameLabel and data.nameLabel.Parent and data.targetRoot and data.targetRoot.Parent then
				local dist = math.floor((localRoot.Position - data.targetRoot.Position).Magnitude + 0.5)
				data.nameLabel.Text = player.DisplayName .. " [" .. tostring(dist) .. " studs]"
			end
		end
	end))
	notify("PLAYER ESP TRACER ACTIVE. (HOTKEY: F)", "success")
	if currentTab == "EXE" and renderPage then
		task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
	end
end

SXState.togglePlayerESP = function()
	if SXState.espEnabled then SXState.stopPlayerESP(false) else startPlayerESP() end
end

-- BUILDER, X-RAY & ADMIN SCANNER
local function updateBuilderStatus()
	if not SXState.builderStatus then return end
	local selectedName = SXState.selectedBuildPart and SXState.selectedBuildPart.Parent and SXState.selectedBuildPart.Name or "NO OBJECT SELECTED"
	SXState.builderStatus.Text = (serverSyncEnabled and "SERVER SYNC" or "LOCAL ONLY") .. "  /  " .. SXState.buildEditMode .. "  /  " .. SXState.buildAxis .. "  /  " .. selectedName
end

local function clearBuildSelection()
	SXState.selectedBuildPart = nil
	if SXState.buildSelectionBox then pcall(function() SXState.buildSelectionBox:Destroy() end); SXState.buildSelectionBox = nil end
	updateBuilderStatus()
	if SXState.refreshBuildGizmo then SXState.refreshBuildGizmo() end
end

local function isCharacterPart(part)
	local node = part
	while node and node ~= Workspace do
		if node:IsA("Model") and node:FindFirstChildOfClass("Humanoid") then return true end
		node = node.Parent
	end
	return false
end

local function applyXRayToPart(part)
	if not SXState.xrayEnabled or not alive then return end
	if not part:IsA("BasePart") or part:IsA("Terrain") then return end
	if part.Name == "ALDY_SECTOR_X_LOCAL_VORTEX" or isCharacterPart(part) then return end
	if SXState.xrayOriginals[part] ~= nil then return end
	local origTrans = part.Transparency
	SXState.xrayOriginals[part] = origTrans
	pcall(function() part.Transparency = origTrans >= 0.95 and 0.35 or 0.65 end)
end

SXState.stopXRay = function(silent)
	SXState.xrayEnabled = false
	if SXState.xrayAddedConn then pcall(function() SXState.xrayAddedConn:Disconnect() end); SXState.xrayAddedConn = nil end
	for part, origTrans in pairs(SXState.xrayOriginals) do
		if part and part.Parent then pcall(function() part.Transparency = origTrans end) end
	end
	table.clear(SXState.xrayOriginals)
	if not silent and alive then
		notify("X-RAY MODE OFF.", "success")
		if currentTab == "EXE" and renderPage then
			task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
		end
	end
end

local function startXRay()
	SXState.stopXRay(true)
	SXState.xrayEnabled = true
	for _, object in ipairs(Workspace:GetDescendants()) do if object:IsA("BasePart") then applyXRayToPart(object) end end
	SXState.xrayAddedConn = Workspace.DescendantAdded:Connect(function(object)
		if SXState.xrayEnabled and alive and object:IsA("BasePart") then applyXRayToPart(object) end
	end)
	notify("X-RAY MODE ACTIVE. ALL PARTS & INVISIBLE OBJECTS VISIBLE.", "success")
	if currentTab == "EXE" and renderPage then
		task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end)
	end
end

SXState.toggleXRay = function()
	if SXState.xrayEnabled then SXState.stopXRay(false) else startXRay() end
end

local ADMIN_KEYWORDS = {"owner", "admin", "mod", "staff", "dev", "founder", "creator", "co-owner", "manager"}
local function hasAdminKeyword(text)
	if type(text) ~= "string" then return false end
	local lower = string.lower(text)
	for _, word in ipairs(ADMIN_KEYWORDS) do if string.find(lower, word, 1, true) then return true end end
	return false
end

local function checkPlayerAdminStatus(player)
	local tags = {}
	if game.CreatorType == Enum.CreatorType.User and player.UserId == game.CreatorId then table.insert(tags, "GAME OWNER") end
	if game.CreatorType == Enum.CreatorType.Group and game.CreatorId > 0 then
		local okRank, rank = pcall(function() return player:GetRankInGroup(game.CreatorId) end)
		local okRole, role = pcall(function() return player:GetRoleInGroup(game.CreatorId) end)
		if okRank and type(rank) == "number" then
			if rank >= 255 then table.insert(tags, "GROUP OWNER")
			elseif rank >= 200 or (okRole and hasAdminKeyword(role)) then table.insert(tags, "GROUP: " .. tostring(role or ("Rank " .. rank))) end
		end
	end
	if player.Team and hasAdminKeyword(player.Team.Name) then table.insert(tags, "TEAM: " .. player.Team.Name) end
	for attrName, attrVal in pairs(player:GetAttributes()) do
		if hasAdminKeyword(attrName) and (attrVal == true or (type(attrVal) == "number" and attrVal > 0) or (type(attrVal) == "string" and attrVal ~= "")) then
			table.insert(tags, "ATTR: " .. attrName)
		elseif type(attrVal) == "string" and hasAdminKeyword(attrVal) then
			table.insert(tags, "ROLE: " .. attrVal)
		end
	end
	return #tags > 0 and table.concat(tags, ", ") or nil
end

local function scanServerAdmins()
	notify("SCANNING SERVER FOR OWNER / ADMIN...")
	task.spawn(function()
		local detected = {}
		for _, player in ipairs(Players:GetPlayers()) do
			local status = checkPlayerAdminStatus(player)
			if status then table.insert(detected, player.DisplayName .. " (@" .. player.Name .. ") [" .. status .. "]") end
		end
		if not alive then return end
		if #detected == 0 then
			notify("AMAN: TIDAK ADA OWNER / ADMIN TERDETEKSI DI SERVER.", "success")
		else
			notify("TERDETEKSI " .. tostring(#detected) .. " OWNER/ADMIN: " .. table.concat(detected, " | "), "error")
			warn("[SECTOR X - ADMIN SCANNER]\n" .. table.concat(detected, "\n"))
		end
	end)
end

-- TEXTCHATSERVICE SECURITY SCANNER
local function closeChatSecScanner()
	if SXState.chatSecOverlay then SXState.chatSecOverlay.Visible = false end
end

local function runChatSecurityScan()
	if not SXState.chatSecList then return end
	for _, child in ipairs(SXState.chatSecList:GetChildren()) do
		if child:IsA("GuiObject") then child:Destroy() end
	end

	local findings = {}
	local function addFinding(severity, title, detail)
		table.insert(findings, {severity = severity, title = title, detail = detail})
	end

	-- 1. Cek ChatVersion (Standar Utama Roblox)
	local isModernChat = false
	local okVer, chatVer = pcall(function() return TextChatService.ChatVersion end)
	if okVer then
		if chatVer == Enum.ChatVersion.TextChatService then
			isModernChat = true
			addFinding("OK", "ChatVersion: TextChatService", "Map sudah menggunakan sistem TextChatService modern.")
		else
			addFinding("WARN", "ChatVersion: LegacyChatService", "Map masih memakai LegacyChatService (sistem lama).")
		end
	else
		addFinding("WARN", "ChatVersion Tidak Terbaca", "Gagal membaca TextChatService.ChatVersion dari client.")
	end

	-- 2. Cek TextChannels & RBXGeneral
	local textChannels = TextChatService:FindFirstChild("TextChannels")
	local rbxGeneral = textChannels and textChannels:FindFirstChild("RBXGeneral")
	if rbxGeneral then
		addFinding("OK", "Channel RBXGeneral Aktif", "Channel standar TextChatService.TextChannels.RBXGeneral ditemukan.")
	else
		addFinding("WARN", "Channel RBXGeneral Tidak Ada", "Channel standar TextChatService tidak ditemukan atau dinonaktifkan.")
	end

	-- 3. Cek Konfigurasi Input Bar TextChatService
	local inputBar = TextChatService:FindFirstChildOfClass("ChatInputBarConfiguration")
	if inputBar and inputBar.Enabled == false then
		addFinding("INFO", "ChatInputBarConfiguration: Disabled", "Input bar bawaan TextChatService dimatikan (kemungkinan pakai UI chat kustom).")
	end

	-- 4. Cek Sisa Legacy Chat di ReplicatedStorage
	local legacyChatFolder = ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
	if legacyChatFolder then
		addFinding("WARN", "Legacy Chat Events Terdeteksi", "Ditemukan ReplicatedStorage.DefaultChatSystemChatEvents.")
	end

	-- 5. Pisahkan Remote Chat Pemain (Strict) vs Remote Fitur Game (Announce/Donate/Admin)
	local strictChatWords = {"playerchat", "sendchat", "globalchat", "teamchat", "customchat", "chatmessage", "whisper", "chatsend"}
	local ignoreGameWords = {"donate", "admin", "toolkit", "battle", "announce", "servermessage", "notif", "alert", "toast", "banner", "system", "event", "quest", "shop"}

	local customChatRemotes = {}
	local gameTextRemotes = {}

	for _, container in ipairs({ReplicatedStorage, Workspace}) do
		local okDesc, list = pcall(function() return container:GetDescendants() end)
		if okDesc and type(list) == "table" then
			for _, obj in ipairs(list) do
				if obj:IsA("RemoteEvent") or obj:IsA("RemoteFunction") then
					if not obj:IsDescendantOf(legacyChatFolder or ScreenGui) then
						local fullPath = obj.Name
						pcall(function() fullPath = obj:GetFullName() end)
						local lowerPath = string.lower(fullPath)
						local lowerName = string.lower(obj.Name)

						-- Cek apakah ini remote fitur game (donasi/admin/announce)
						local isGameFeature = false
						for _, ig in ipairs(ignoreGameWords) do
							if string.find(lowerPath, ig, 1, true) then
								isGameFeature = true
								break
							end
						end

						if isGameFeature then
							if string.find(lowerName, "message", 1, true) or string.find(lowerName, "announce", 1, true) or string.find(lowerName, "chat", 1, true) then
								table.insert(gameTextRemotes, fullPath)
							end
						else
							-- Cek apakah benar-benar remote chat pemain
							for _, kw in ipairs(strictChatWords) do
								if string.find(lowerName, kw, 1, true) or lowerName == "chat" or lowerName == "saymessage" then
									table.insert(customChatRemotes, fullPath)
									break
								end
							end
						end
					end
				end
			end
		end
	end

	if #customChatRemotes > 0 then
		for _, path in ipairs(customChatRemotes) do
			addFinding("WARN", "Custom Player Chat Remote", "Terdeteksi remote chat kustom: " .. path)
		end
	elseif isModernChat then
		addFinding("OK", "Tidak Ada Custom Chat Remote", "Tidak ditemukan remote chat pemain di luar TextChatService.")
	end

	if #gameTextRemotes > 0 then
		addFinding("INFO", "Remote Teks/Notifikasi Game (" .. tostring(#gameTextRemotes) .. ")", "Bukan sistem chat utama (Donate/Admin/Announce): " .. table.concat(gameTextRemotes, ", "))
	end

	-- Render hasil ke UI
	local warnCount = 0
	for i, item in ipairs(findings) do
		if item.severity == "WARN" then warnCount += 1 end

		local badgeColor = COLORS.green
		if item.severity == "WARN" then
			badgeColor = COLORS.red
		elseif item.severity == "INFO" then
			badgeColor = Color3.fromRGB(235, 195, 85)
		end

		local row = new("Frame", {
			Size = UDim2.new(1, -6, 0, item.severity == "INFO" and 66 or 58),
			BackgroundColor3 = COLORS.card,
			BackgroundTransparency = 0.08,
			BorderSizePixel = 0,
			LayoutOrder = i,
			ZIndex = 564,
		}, SXState.chatSecList)
		corner(row, 7)
		stroke(row, "borderSoft", 1, 0.25)

		local badge = new("Frame", {
			AnchorPoint = Vector2.new(0, 0.5),
			Position = UDim2.new(0, 10, 0.5, 0),
			Size = UDim2.new(0, 4, 0, 34),
			BackgroundColor3 = badgeColor,
			BorderSizePixel = 0,
			ZIndex = 565,
		}, row)
		corner(badge, 4)

		local tLabel = textLabel(row, "[" .. item.severity .. "] " .. item.title, UDim2.new(0, 22, 0, 8), UDim2.new(1, -32, 0, 18), 11, "text", Enum.Font.GothamBold)
		tLabel.ZIndex = 565; tLabel.TextWrapped = false; tLabel.TextTruncate = Enum.TextTruncate.AtEnd

		local dLabel = textLabel(row, item.detail, UDim2.new(0, 22, 0, 28), UDim2.new(1, -32, 1, -32), 10, "muted", Enum.Font.GothamBold)
		dLabel.ZIndex = 565; dLabel.TextWrapped = true; dLabel.TextYAlignment = Enum.TextYAlignment.Top
	end

	if SXState.chatSecStatus then
		SXState.chatSecStatus.Text = "AUDIT SELESAI  •  TEMUAN: " .. tostring(#findings) .. "  •  PERINGATAN: " .. tostring(warnCount)
	end
	notify("TEXTCHAT AUDIT SELESAI (" .. tostring(warnCount) .. " PERINGATAN).", warnCount > 0 and "error" or "success")
end


local function openChatSecScanner()
	if not SXState.chatSecOverlay then
		SXState.chatSecOverlay = new("Frame", {
			Name = "ChatSecurityOverlay",
			Size = UDim2.fromScale(1, 1),
			BackgroundColor3 = Color3.fromRGB(0, 0, 0),
			BackgroundTransparency = 0.45,
			BorderSizePixel = 0,
			Visible = false,
			ZIndex = 560,
			Active = true,
		}, ScreenGui)

		local panel = new("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5),
			Position = UDim2.fromScale(0.5, 0.5),
			Size = UDim2.fromScale(isSmall and 0.94 or 0.54, isSmall and 0.78 or 0.62),
			BackgroundColor3 = COLORS.panel,
			BorderSizePixel = 0,
			ClipsDescendants = true,
			ZIndex = 561,
			Active = true,
		}, SXState.chatSecOverlay)
		corner(panel, 10)
		addCrawlingStroke(panel, 1.5, 90)

		local top = new("Frame", {Size = UDim2.new(1, 0, 0, 52), BackgroundColor3 = COLORS.header, BorderSizePixel = 0, ZIndex = 562}, panel)
		textLabel(top, "TEXTCHATSERVICE SECURITY AUDIT", UDim2.new(0, 16, 0, 8), UDim2.new(1, -70, 0, 20), 14, "text", Enum.Font.GothamBold).ZIndex = 563
		textLabel(top, "AUDIT CHATVERSION, TEXTCHANNELS & CUSTOM CHAT REMOTES", UDim2.new(0, 16, 0, 28), UDim2.new(1, -70, 0, 14), 9, "muted", Enum.Font.GothamBold).ZIndex = 563

		local closeBtn = new("TextButton", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0), Size = UDim2.fromOffset(30, 30),
			BackgroundColor3 = COLORS.buttonBase, Text = "×", TextColor3 = COLORS.text, TextSize = 16, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 564,
		}, top)
		corner(closeBtn, 7); stroke(closeBtn, "borderSoft", 1, 0.25)
		bindClick(closeBtn, closeChatSecScanner)

		SXState.chatSecStatus = textLabel(panel, "SIAP MEMINDAI...", UDim2.new(0, 16, 0, 62), UDim2.new(1, -140, 0, 28), 10, "muted", Enum.Font.GothamBold)
		SXState.chatSecStatus.ZIndex = 563

		local rescanBtn = new("TextButton", {
			AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -14, 0, 60), Size = UDim2.fromOffset(110, 30),
			BackgroundColor3 = COLORS.buttonBase, Text = "RESCAN NOW", TextColor3 = COLORS.text, TextSize = 10, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 564,
		}, panel)
		corner(rescanBtn, 7); stroke(rescanBtn, "border", 1, 0.25); addStaticButtonSheen(rescanBtn)
		bindClick(rescanBtn, runChatSecurityScan)

		SXState.chatSecList = new("ScrollingFrame", {
			Position = UDim2.new(0, 14, 0, 98), Size = UDim2.new(1, -28, 1, -112),
			BackgroundColor3 = COLORS.bg, BackgroundTransparency = 0.15, BorderSizePixel = 0,
			ScrollBarThickness = 4, ScrollBarImageColor3 = COLORS.border,
			CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y,
			ScrollingDirection = Enum.ScrollingDirection.Y, ClipsDescendants = true, Active = true, ZIndex = 562,
		}, panel)
		corner(SXState.chatSecList, 8); stroke(SXState.chatSecList, "borderSoft", 1, 0.3)
		new("UIPadding", {PaddingTop = UDim.new(0, 6), PaddingBottom = UDim.new(0, 6), PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6)}, SXState.chatSecList)
		new("UIListLayout", {Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder}, SXState.chatSecList)
	end
	SXState.chatSecOverlay.Visible = true
	runChatSecurityScan()
end

-- BUILT-IN DEX EXPLORER (STUDIO / DEX++ DOCKED RIGHT-SIDEBAR STYLE)
local function closeDexExplorer()
	if SXState.dexOverlay then SXState.dexOverlay.Visible = false end
end

local DEX_ROOT_SERVICES = {
	"Workspace",
	"Players",
	"Lighting",
	"MaterialService",
	"ReplicatedFirst",
	"ReplicatedStorage",
	"StarterGui",
	"StarterPack",
	"StarterPlayer",
	"Teams",
	"SoundService",
	"TextChatService",
}

local function getDexIconColor(className)
	if className == "Workspace" then return Color3.fromRGB(70, 165, 255)
	elseif className == "Players" or className == "Player" then return Color3.fromRGB(95, 215, 145)
	elseif className == "Folder" or className == "Model" then return Color3.fromRGB(220, 185, 85)
	elseif className == "LocalScript" then return Color3.fromRGB(85, 175, 255)
	elseif className == "ModuleScript" then return Color3.fromRGB(185, 115, 255)
	elseif className == "Script" then return Color3.fromRGB(95, 220, 125)
	elseif className == "RemoteEvent" or className == "RemoteFunction" then return Color3.fromRGB(245, 170, 75)
	elseif className == "Part" or className == "MeshPart" or className == "UnionOperation" then return Color3.fromRGB(170, 175, 185)
	elseif className == "ScreenGui" or className == "Frame" or className == "TextButton" or className == "TextLabel" then return Color3.fromRGB(110, 210, 210)
	elseif className == "Lighting" then return Color3.fromRGB(255, 225, 95)
	elseif className == "TextChatService" then return Color3.fromRGB(240, 240, 240)
	end
	return Color3.fromRGB(145, 145, 145)
end

local function renderDexProperties()
	if not SXState.dexPropList or not SXState.dexPropList.Parent then return end
	for _, child in ipairs(SXState.dexPropList:GetChildren()) do
		if child:IsA("GuiObject") then child:Destroy() end
	end

	local inst = SXState.dexSelected
	if not inst then return end

	local query = string.lower(SXState.dexPropSearch and SXState.dexPropSearch.Text or "")
	local propNames = {"Name", "ClassName", "Parent", "Archivable"}

	if inst:IsA("BaseScript") then
		table.insert(propNames, "Enabled")
		table.insert(propNames, "RunContext")
	elseif inst:IsA("BasePart") then
		for _, p in ipairs({"Anchored", "CanCollide", "Transparency", "Material", "Color", "Position", "Size"}) do
			table.insert(propNames, p)
		end
	elseif inst:IsA("GuiObject") then
		for _, p in ipairs({"Visible", "Position", "Size", "BackgroundColor3", "BackgroundTransparency", "ZIndex"}) do
			table.insert(propNames, p)
		end
		if inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox") then
			table.insert(propNames, "Text")
		end
	elseif inst:IsA("Humanoid") then
		for _, p in ipairs({"Health", "MaxHealth", "WalkSpeed", "JumpPower", "JumpHeight"}) do
			table.insert(propNames, p)
		end
	elseif inst:IsA("ValueBase") then
		table.insert(propNames, "Value")
	elseif inst == TextChatService then
		table.insert(propNames, "ChatVersion")
	end

	local rows = {}
	for _, pName in ipairs(propNames) do
		local ok, val = pcall(function() return (inst :: any)[pName] end)
		if ok then
			table.insert(rows, {key = pName, val = tostring(val)})
		end
	end

	local okAttr, attrs = pcall(function() return inst:GetAttributes() end)
	if okAttr and type(attrs) == "table" then
		for k, v in pairs(attrs) do
			table.insert(rows, {key = "[Attr] " .. tostring(k), val = tostring(v)})
		end
	end

	local order = 0
	for _, item in ipairs(rows) do
		if query == "" or string.find(string.lower(item.key .. " " .. item.val), query, 1, true) then
			order += 1
			local row = new("Frame", {
				Size = UDim2.new(1, -4, 0, 22),
				BackgroundColor3 = order % 2 == 0 and Color3.fromRGB(16, 16, 16) or Color3.fromRGB(11, 11, 11),
				BorderSizePixel = 0,
				LayoutOrder = order,
				ZIndex = 574,
			}, SXState.dexPropList)

			local kLabel = textLabel(row, item.key, UDim2.new(0, 8, 0, 0), UDim2.new(0.45, -8, 1, 0), 10, "muted", Enum.Font.GothamMedium)
			kLabel.ZIndex = 575; kLabel.TextWrapped = false; kLabel.TextTruncate = Enum.TextTruncate.AtEnd

			local vLabel = textLabel(row, item.val, UDim2.new(0.45, 4, 0, 0), UDim2.new(0.55, -10, 1, 0), 10, "text", Enum.Font.GothamMedium)
			vLabel.ZIndex = 575; vLabel.TextWrapped = false; vLabel.TextTruncate = Enum.TextTruncate.AtEnd
		end
	end
	SXState.dexPropList.CanvasPosition = Vector2.zero
end

local function renderDexList()
	if not SXState.dexList or not SXState.dexList.Parent then return end
	for _, child in ipairs(SXState.dexList:GetChildren()) do
		if child:IsA("GuiObject") then child:Destroy() end
	end

	SXState.dexExpanded = SXState.dexExpanded or {}
	local query = string.lower(SXState.dexSearch and SXState.dexSearch.Text or "")
	local order = 0
	local maxRows = 260

	local function addNode(inst, depth)
		if order >= maxRows then return end
		local okName, name = pcall(function() return inst.Name end)
		local okClass, className = pcall(function() return inst.ClassName end)
		if not okName or not okClass then return end

		local okKids, kids = pcall(function() return inst:GetChildren() end)
		kids = (okKids and type(kids) == "table") and kids or {}
		local hasKids = #kids > 0
		local isExpanded = SXState.dexExpanded[inst] == true
		local isSelected = SXState.dexSelected == inst

		order += 1
		local row = new("TextButton", {
			Size = UDim2.new(1, -4, 0, 22),
			BackgroundColor3 = isSelected and Color3.fromRGB(40, 40, 40) or Color3.fromRGB(12, 12, 12),
			BackgroundTransparency = isSelected and 0 or 1,
			Text = "",
			AutoButtonColor = false,
			BorderSizePixel = 0,
			LayoutOrder = order,
			ZIndex = 574,
		}, SXState.dexList)

		local indent = 6 + depth * 14

		if hasKids then
			local arrow = new("TextButton", {
				Position = UDim2.new(0, indent, 0, 0),
				Size = UDim2.fromOffset(16, 22),
				BackgroundTransparency = 1,
				Text = isExpanded and "v" or ">",
				TextColor3 = COLORS.muted,
				TextSize = 10,
				Font = Enum.Font.GothamBold,
				AutoButtonColor = false,
				ZIndex = 576,
			}, row)
			bindClick(arrow, function()
				SXState.dexExpanded[inst] = not isExpanded
				renderDexList()
			end)
		end

		local icon = new("Frame", {
			AnchorPoint = Vector2.new(0, 0.5),
			Position = UDim2.new(0, indent + 18, 0.5, 0),
			Size = UDim2.fromOffset(9, 9),
			BackgroundColor3 = getDexIconColor(className),
			BorderSizePixel = 0,
			ZIndex = 575,
		}, row)
		corner(icon, 2)

		local label = textLabel(row, name, UDim2.new(0, indent + 32, 0, 0), UDim2.new(1, -(indent + 36), 1, 0), 11, isSelected and "text" or "muted", Enum.Font.GothamMedium)
		label.ZIndex = 575; label.TextWrapped = false; label.TextTruncate = Enum.TextTruncate.AtEnd

		bindClick(row, function()
			SXState.dexSelected = inst
			renderDexList()
			renderDexProperties()
		end)

		if isExpanded and hasKids then
			table.sort(kids, function(a, b)
				local na, nb = "", ""
				pcall(function() na = string.lower(a.Name) end)
				pcall(function() nb = string.lower(b.Name) end)
				return na < nb
			end)
			for _, child in ipairs(kids) do
				addNode(child, depth + 1)
				if order >= maxRows then break end
			end
		end
	end

	if query ~= "" then
		for _, serviceName in ipairs(DEX_ROOT_SERVICES) do
			local okSvc, svc = pcall(function() return game:GetService(serviceName) end)
			if okSvc and svc then
				local okDesc, desc = pcall(function() return svc:GetDescendants() end)
				if okDesc and type(desc) == "table" then
					for _, obj in ipairs(desc) do
						if order >= maxRows then break end
						local okN, n = pcall(function() return obj.Name end)
						local okC, c = pcall(function() return obj.ClassName end)
						if okN and okC and (string.find(string.lower(n), query, 1, true) or string.find(string.lower(c), query, 1, true)) then
							addNode(obj, 0)
						end
					end
				end
			end
			if order >= maxRows then break end
		end
	else
		for _, serviceName in ipairs(DEX_ROOT_SERVICES) do
			local okSvc, svc = pcall(function() return game:GetService(serviceName) end)
			if okSvc and svc then
				addNode(svc, 0)
			end
		end
	end
end

local function openDexExplorer()
	if not SXState.dexOverlay then
		SXState.dexOverlay = new("Frame", {
			Name = "DexExplorerDocked",
			AnchorPoint = Vector2.new(1, 0),
			Position = UDim2.new(1, 0, 0, 0),
			Size = UDim2.new(0, isSmall and 250 or 310, 1, 0),
			BackgroundColor3 = Color3.fromRGB(16, 16, 16),
			BackgroundTransparency = 0.06,
			BorderSizePixel = 0,
			Visible = false,
			ZIndex = 570,
			Active = true,
		}, ScreenGui)
		stroke(SXState.dexOverlay, "border", 1, 0.25)

		-- TOP HALF: EXPLORER (56%)
		local expHeader = new("Frame", {
			Size = UDim2.new(1, 0, 0, 26),
			BackgroundColor3 = Color3.fromRGB(24, 24, 24),
			BorderSizePixel = 0,
			ZIndex = 572,
		}, SXState.dexOverlay)
		textLabel(expHeader, "Explorer", UDim2.new(0, 8, 0, 0), UDim2.new(1, -60, 1, 0), 11, "text", Enum.Font.GothamBold).ZIndex = 573

		local refreshBtn = new("TextButton", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -28, 0.5, 0), Size = UDim2.fromOffset(22, 22),
			BackgroundTransparency = 1, Text = "↻", TextColor3 = COLORS.muted, TextSize = 13, Font = Enum.Font.GothamBold, AutoButtonColor = false, ZIndex = 574,
		}, expHeader)
		bindClick(refreshBtn, function() renderDexList(); renderDexProperties() end)

		local closeBtn = new("TextButton", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -4, 0.5, 0), Size = UDim2.fromOffset(22, 22),
			BackgroundTransparency = 1, Text = "×", TextColor3 = COLORS.text, TextSize = 15, Font = Enum.Font.GothamBold, AutoButtonColor = false, ZIndex = 574,
		}, expHeader)
		bindClick(closeBtn, closeDexExplorer)

		SXState.dexSearch = new("TextBox", {
			Position = UDim2.new(0, 4, 0, 28), Size = UDim2.new(1, -8, 0, 22),
			BackgroundColor3 = Color3.fromRGB(10, 10, 10), Text = "", PlaceholderText = "Search workspace / explorer",
			PlaceholderColor3 = COLORS.dim, TextColor3 = COLORS.text, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left,
			ClearTextOnFocus = false, Font = Enum.Font.GothamMedium, BorderSizePixel = 0, ZIndex = 573,
		}, SXState.dexOverlay)
		stroke(SXState.dexSearch, "borderSoft", 1, 0.35)
		new("UIPadding", {PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8)}, SXState.dexSearch)
		SXState.dexSearch:GetPropertyChangedSignal("Text"):Connect(renderDexList)

		SXState.dexList = new("ScrollingFrame", {
			Position = UDim2.new(0, 0, 0, 52), Size = UDim2.new(1, 0, 0.56, -52),
			BackgroundColor3 = Color3.fromRGB(12, 12, 12), BackgroundTransparency = 0.15, BorderSizePixel = 0,
			ScrollBarThickness = 4, ScrollBarImageColor3 = COLORS.border,
			CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y,
			ScrollingDirection = Enum.ScrollingDirection.Y, ClipsDescendants = true, Active = true, ZIndex = 572,
		}, SXState.dexOverlay)
		new("UIListLayout", {Padding = UDim.new(0, 1), SortOrder = Enum.SortOrder.LayoutOrder}, SXState.dexList)

		-- BOTTOM HALF: PROPERTIES (44%)
		local propHeader = new("Frame", {
			Position = UDim2.new(0, 0, 0.56, 0), Size = UDim2.new(1, 0, 0, 26),
			BackgroundColor3 = Color3.fromRGB(24, 24, 24), BorderSizePixel = 0, ZIndex = 572,
		}, SXState.dexOverlay)
		textLabel(propHeader, "Properties", UDim2.new(0, 8, 0, 0), UDim2.new(0.5, 0, 1, 0), 11, "text", Enum.Font.GothamBold).ZIndex = 573

		local copyPathBtn = new("TextButton", {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -6, 0.5, 0), Size = UDim2.fromOffset(72, 18),
			BackgroundColor3 = COLORS.buttonBase, Text = "COPY PATH", TextColor3 = COLORS.text, TextSize = 9, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 574,
		}, propHeader)
		corner(copyPathBtn, 4); stroke(copyPathBtn, "borderSoft", 1, 0.3)
		bindClick(copyPathBtn, function()
			if not SXState.dexSelected then return end
			local full = SXState.dexSelected.Name
			pcall(function() full = SXState.dexSelected:GetFullName() end)
			local copied = copyText(full)
			notify(copied and "PATH COPIED: " .. full or full, copied and "success" or nil)
		end)

		SXState.dexPropSearch = new("TextBox", {
			Position = UDim2.new(0, 4, 0.56, 28), Size = UDim2.new(1, -8, 0, 22),
			BackgroundColor3 = Color3.fromRGB(10, 10, 10), Text = "", PlaceholderText = "Search properties",
			PlaceholderColor3 = COLORS.dim, TextColor3 = COLORS.text, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left,
			ClearTextOnFocus = false, Font = Enum.Font.GothamMedium, BorderSizePixel = 0, ZIndex = 573,
		}, SXState.dexOverlay)
		stroke(SXState.dexPropSearch, "borderSoft", 1, 0.35)
		new("UIPadding", {PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8)}, SXState.dexPropSearch)
		SXState.dexPropSearch:GetPropertyChangedSignal("Text"):Connect(renderDexProperties)

		SXState.dexPropList = new("ScrollingFrame", {
			Position = UDim2.new(0, 0, 0.56, 52), Size = UDim2.new(1, 0, 0.44, -52),
			BackgroundColor3 = Color3.fromRGB(10, 10, 10), BackgroundTransparency = 0.10, BorderSizePixel = 0,
			ScrollBarThickness = 4, ScrollBarImageColor3 = COLORS.border,
			CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y,
			ScrollingDirection = Enum.ScrollingDirection.Y, ClipsDescendants = true, Active = true, ZIndex = 572,
		}, SXState.dexOverlay)
		new("UIListLayout", {Padding = UDim.new(0, 1), SortOrder = Enum.SortOrder.LayoutOrder}, SXState.dexPropList)
	end

	SXState.dexOverlay.Visible = true
	renderDexList()
	renderDexProperties()
end

-- BUILDER FUNCTIONS
local function isBuildablePart(part)
	return typeof(part) == "Instance" and part:IsA("BasePart") and part.Parent ~= nil and part:IsDescendantOf(Workspace) and not isCharacterPart(part)
end

local function selectBuildPart(part)
	if not isBuildablePart(part) then clearBuildSelection(); notify("SELECT A MAP PART, MESHPART, OR UNION.", "error"); return false end
	if SXState.selectedBuildPart == part and SXState.buildSelectionBox and SXState.buildSelectionBox.Parent then updateBuilderStatus(); return true end
	SXState.selectedBuildPart = part
	if SXState.buildSelectionBox then pcall(function() SXState.buildSelectionBox:Destroy() end) end
	local selectionBox: SelectionBox = Instance.new("SelectionBox")
	selectionBox.Name = "SECTOR_X_LOCAL_SELECTION"; selectionBox.Adornee = part; selectionBox.LineThickness = 0.04
	selectionBox.SurfaceTransparency = 1; selectionBox.Color3 = Color3.fromRGB(245, 245, 245); selectionBox.Parent = Workspace
	SXState.buildSelectionBox = selectionBox
	updateBuilderStatus()
	if SXState.refreshBuildGizmo then SXState.refreshBuildGizmo() end
	notify("SELECTED: " .. part.Name, "success")
	return true
end

local function selectBuildPartFromMouse()
	local cameraNow = Workspace.CurrentCamera
	if not cameraNow then return end
	local mousePosition = UserInputService:GetMouseLocation()
	local unitRay = cameraNow:ScreenPointToRay(mousePosition.X, mousePosition.Y)
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude; params.FilterDescendantsInstances = {LocalPlayer.Character}
	params.IgnoreWater = true; params.RespectCanCollide = false
	local result = Workspace:Raycast(unitRay.Origin, unitRay.Direction * 2048, params)
	if result and result.Instance and result.Instance:IsA("BasePart") then selectBuildPart(result.Instance) else clearBuildSelection() end
end

local function pushBuildHistory(entry)
	table.insert(SXState.buildUndoHistory, entry)
	if #SXState.buildUndoHistory > SXState.buildHistoryLimit then table.remove(SXState.buildUndoHistory, 1) end
	table.clear(SXState.buildRedoHistory)
end

local function getBuildAxisVector(axis)
	if axis == "Y" then return Vector3.new(0, 1, 0) end
	if axis == "Z" then return Vector3.new(0, 0, 1) end
	return Vector3.new(1, 0, 0)
end

local function transformSelectedPart(direction, axisOverride)
	local part = SXState.selectedBuildPart
	if not isBuildablePart(part) then clearBuildSelection(); notify("SELECT AN OBJECT FIRST.", "error"); return end
	local beforeCFrame, beforeSize, beforeAnchored = part.CFrame, part.Size, part.Anchored
	local axisVector = getBuildAxisVector(axisOverride or SXState.buildAxis)
	local step = SXState.buildStepValues[SXState.buildStepIndex]
	local ok, err = pcall(function()
		if SXState.buildEditMode == "MOVE" then part.CFrame = part.CFrame + axisVector * step * direction
		elseif SXState.buildEditMode == "ROTATE" then part.CFrame = part.CFrame * CFrame.fromAxisAngle(axisVector, math.rad(SXState.buildRotationStep * direction))
		else
			local delta = axisVector * step * direction
			part.Size = Vector3.new(math.clamp(part.Size.X + delta.X, 0.2, 512), math.clamp(part.Size.Y + delta.Y, 0.2, 512), math.clamp(part.Size.Z + delta.Z, 0.2, 512))
		end
	end)
	if not ok then notify("TRANSFORM FAILED: " .. tostring(err), "error"); return end
	if serverSyncEnabled then
		local synced, reason = serverBuildRequest("TRANSFORM", {part = part, cframe = part.CFrame, size = part.Size, anchored = part.Anchored})
		if not synced then pcall(function() part.CFrame = beforeCFrame; part.Size = beforeSize; part.Anchored = beforeAnchored end); notify("SERVER REJECTED: " .. tostring(reason), "error"); return end
	end
	pushBuildHistory({kind = "transform", part = part, beforeCFrame = beforeCFrame, beforeSize = beforeSize, beforeAnchored = beforeAnchored, afterCFrame = part.CFrame, afterSize = part.Size, afterAnchored = part.Anchored, serverSynced = serverSyncEnabled})
	updateBuilderStatus()
end

local function duplicateSelectedPart()
	local part = SXState.selectedBuildPart
	if not isBuildablePart(part) then notify("SELECT AN OBJECT FIRST.", "error"); return end
	local clone, serverObjectId
	if serverSyncEnabled then
		local synced, result = serverBuildRequest("DUPLICATE", {part = part, offset = Vector3.new(SXState.buildStepValues[SXState.buildStepIndex] * 2, 0, 0)})
		if not synced or type(result) ~= "string" then notify("SERVER DUPLICATE FAILED: " .. tostring(result), "error"); return end
		serverObjectId = result; clone = findServerBuildObject(serverObjectId, 3)
	else
		local oldArchivable = part.Archivable
		local ok = pcall(function() part.Archivable = true; clone = part:Clone() end)
		pcall(function() part.Archivable = oldArchivable end)
		if not ok or not clone then notify("THIS OBJECT CANNOT BE DUPLICATED.", "error"); return end
		for _, d in ipairs(clone:GetDescendants()) do
			if d:IsA("Script") or d:IsA("LocalScript") or d:IsA("ModuleScript") or d:IsA("RemoteEvent") or d:IsA("RemoteFunction") or d:IsA("BindableEvent") or d:IsA("BindableFunction") then d:Destroy() end
		end
		clone.Name = part.Name .. "_SECTOR_COPY"; clone.CFrame = part.CFrame + Vector3.new(SXState.buildStepValues[SXState.buildStepIndex] * 2, 0, 0); clone.Parent = part.Parent
	end
	if not clone and not serverSyncEnabled then notify("DUPLICATE FAILED.", "error"); return end
	pushBuildHistory({kind = "create", part = clone, parent = part.Parent, afterCFrame = clone and clone.CFrame or nil, afterSize = clone and clone.Size or nil, afterAnchored = clone and clone.Anchored or nil, serverId = serverObjectId, serverSynced = serverSyncEnabled})
	if clone then selectBuildPart(clone) elseif serverSyncEnabled then notify("SERVER COPY CREATED.", "success"); return end
	notify(serverSyncEnabled and "SERVER COPY CREATED." or "LOCAL COPY CREATED.", "success")
end

local function deleteSelectedPart()
	local part = SXState.selectedBuildPart
	if not isBuildablePart(part) then notify("SELECT AN OBJECT FIRST.", "error"); return end
	local parent, cframe, size, anchored = part.Parent, part.CFrame, part.Size, part.Anchored
	local serverId
	if serverSyncEnabled then
		local synced, result = serverBuildRequest("HIDE", {part = part})
		if not synced then notify("SERVER DELETE FAILED: " .. tostring(result), "error"); return end
		serverId = result
	else
		local ok = pcall(function() part.Parent = nil end)
		if not ok then notify("OBJECT CANNOT BE REMOVED LOCALLY.", "error"); return end
	end
	pushBuildHistory({kind = "delete", part = part, parent = parent, cframe = cframe, size = size, anchored = anchored, serverId = serverId, serverSynced = serverSyncEnabled})
	clearBuildSelection()
	notify(serverSyncEnabled and "OBJECT REMOVED ON SERVER." or "OBJECT REMOVED LOCALLY.", "success")
end

local function setSelectedAnchor(value)
	local part = SXState.selectedBuildPart
	if not isBuildablePart(part) then notify("SELECT AN OBJECT FIRST.", "error"); return end
	local before = part.Anchored
	if before == value then notify(value and "OBJECT IS ALREADY ANCHORED." or "OBJECT IS ALREADY UNANCHORED."); return end
	local ok = pcall(function() part.Anchored = value end)
	if not ok then notify("ANCHOR STATE COULD NOT BE CHANGED.", "error"); return end
	if serverSyncEnabled then
		local synced, reason = serverBuildRequest("ANCHOR", {part = part, anchored = value})
		if not synced then pcall(function() part.Anchored = before end); notify("SERVER REJECTED ANCHOR: " .. tostring(reason), "error"); return end
	end
	pushBuildHistory({kind = "anchor", part = part, beforeAnchored = before, afterAnchored = part.Anchored, serverSynced = serverSyncEnabled})
	updateBuilderStatus()
	notify(part.Anchored and "OBJECT ANCHORED." or "OBJECT UNANCHORED.", "success")
end

local function applyBuildHistory(entry, redo)
	local part = entry.part
	if entry.serverSynced and serverSyncEnabled then
		local synced, result
		if entry.kind == "transform" then
			synced, result = serverBuildRequest("TRANSFORM", {part = part, cframe = redo and entry.afterCFrame or entry.beforeCFrame, size = redo and entry.afterSize or entry.beforeSize, anchored = redo and entry.afterAnchored or entry.beforeAnchored})
		elseif entry.kind == "anchor" then
			synced, result = serverBuildRequest("ANCHOR", {part = part, anchored = redo and entry.afterAnchored or entry.beforeAnchored})
		elseif entry.kind == "create" or entry.kind == "delete" then
			local shouldRestore = (entry.kind == "create" and redo) or (entry.kind == "delete" and not redo)
			if shouldRestore then synced, result = serverBuildRequest("RESTORE", {id = entry.serverId}); if synced then entry.part = findServerBuildObject(result, 3) end
			else synced, result = serverBuildRequest("HIDE_BY_ID", {id = entry.serverId}) end
		end
		if not synced then notify("SERVER HISTORY FAILED: " .. tostring(result), "error"); return false end
		return true
	end
	if not part then return false end
	local ok = pcall(function()
		if entry.kind == "transform" and part.Parent then part.CFrame = redo and entry.afterCFrame or entry.beforeCFrame; part.Size = redo and entry.afterSize or entry.beforeSize; part.Anchored = redo and entry.afterAnchored or entry.beforeAnchored
		elseif entry.kind == "anchor" and part.Parent then part.Anchored = redo and entry.afterAnchored or entry.beforeAnchored
		elseif entry.kind == "create" then if redo and entry.parent then part.Parent = entry.parent; part.CFrame = entry.afterCFrame; part.Size = entry.afterSize; part.Anchored = entry.afterAnchored else part.Parent = nil end
		elseif entry.kind == "delete" then if redo then part.Parent = nil elseif entry.parent then part.Parent = entry.parent; part.CFrame = entry.cframe; part.Size = entry.size; part.Anchored = entry.anchored end end
	end)
	if not ok then notify("HISTORY ACTION FAILED.", "error"); return false end
	return true
end

local function undoBuildAction()
	local entry = SXState.buildUndoHistory[#SXState.buildUndoHistory]
	if not entry then notify("NOTHING TO UNDO."); return end
	if not applyBuildHistory(entry, false) then return end
	table.remove(SXState.buildUndoHistory); table.insert(SXState.buildRedoHistory, entry)
	if entry.kind == "create" then clearBuildSelection() elseif entry.part and entry.part.Parent then selectBuildPart(entry.part) end
	updateBuilderStatus(); notify("UNDO COMPLETE.", "success")
end

local function redoBuildAction()
	local entry = SXState.buildRedoHistory[#SXState.buildRedoHistory]
	if not entry then notify("NOTHING TO REDO."); return end
	if not applyBuildHistory(entry, true) then return end
	table.remove(SXState.buildRedoHistory); table.insert(SXState.buildUndoHistory, entry)
	if entry.kind == "delete" then clearBuildSelection() elseif entry.part and entry.part.Parent then selectBuildPart(entry.part) end
	updateBuilderStatus(); notify("REDO COMPLETE.", "success")
end

local function setBuildMode(mode)
	SXState.buildEditMode = mode; updateBuilderStatus()
	if SXState.updateBuilderButtonStates then SXState.updateBuilderButtonStates() end
	if SXState.refreshBuildGizmo then SXState.refreshBuildGizmo() end
	notify("MODE: " .. mode, "success")
end

local function setBuildAxis(axis)
	SXState.buildAxis = axis; updateBuilderStatus()
	if SXState.updateBuilderButtonStates then SXState.updateBuilderButtonStates() end
	if SXState.refreshBuildGizmo then SXState.refreshBuildGizmo() end
	notify("AXIS: " .. axis, "success")
end

local function cycleBuildStep()
	SXState.buildStepIndex = SXState.buildStepIndex % #SXState.buildStepValues + 1
	updateBuilderStatus(); notify("GRID: " .. tostring(SXState.buildStepValues[SXState.buildStepIndex]) .. " STUDS.", "success")
end

local function finishBuildHandleDrag()
	local snapshot = SXState.buildHandleDragSnapshot
	SXState.buildHandleDragSnapshot = nil; SXState.buildHandleDragging = false
	if not snapshot then return end
	local part = snapshot.part
	if not part or not part.Parent then return end
	if part.CFrame ~= snapshot.beforeCFrame or part.Size ~= snapshot.beforeSize then
		if serverSyncEnabled then
			local synced, reason = serverBuildRequest("TRANSFORM", {part = part, cframe = part.CFrame, size = part.Size, anchored = part.Anchored})
			if not synced then pcall(function() part.CFrame = snapshot.beforeCFrame; part.Size = snapshot.beforeSize; part.Anchored = snapshot.beforeAnchored end); notify("SERVER REJECTED: " .. tostring(reason), "error"); return end
		end
		pushBuildHistory({kind = "transform", part = part, beforeCFrame = snapshot.beforeCFrame, beforeSize = snapshot.beforeSize, beforeAnchored = snapshot.beforeAnchored, afterCFrame = part.CFrame, afterSize = part.Size, afterAnchored = part.Anchored, serverSynced = serverSyncEnabled})
		updateBuilderStatus()
	end
end

local function createBuildGizmos()
	if not SXState.buildMoveResizeHandles then
		local ok, handles = pcall(Instance.new, "Handles")
		if ok and handles then
			SXState.buildMoveResizeHandles = handles; handles.Name = "SECTOR_X_MOVE_RESIZE_GIZMO"; handles.Color3 = Color3.fromRGB(235, 235, 235); handles.Visible = false; handles.Parent = PlayerGui
			handles.MouseButton1Down:Connect(function(face)
				local part = SXState.selectedBuildPart
				if not SXState.buildModeEnabled or not isBuildablePart(part) or SXState.buildEditMode == "ROTATE" then return end
				SXState.buildHandleDragSnapshot = {part = part, mode = SXState.buildEditMode, face = face, beforeCFrame = part.CFrame, beforeSize = part.Size, beforeAnchored = part.Anchored}
				SXState.buildHandleDragging = true
			end)
			handles.MouseDrag:Connect(function(face, distance)
				local snapshot = SXState.buildHandleDragSnapshot
				if not snapshot or not SXState.buildHandleDragging then return end
				local part = snapshot.part
				if not isBuildablePart(part) then finishBuildHandleDrag(); return end
				local localNormal = Vector3.FromNormalId(face)
				local worldNormal = snapshot.beforeCFrame:VectorToWorldSpace(localNormal)
				local axisMask = Vector3.new(math.abs(localNormal.X), math.abs(localNormal.Y), math.abs(localNormal.Z))
				local step = SXState.buildStepValues[SXState.buildStepIndex]
				local snappedDistance = math.round(distance / step) * step
				if snapshot.mode == "MOVE" then part.CFrame = snapshot.beforeCFrame + worldNormal * snappedDistance
				elseif snapshot.mode == "RESIZE" then
					local startSize = snapshot.beforeSize
					local targetSize = Vector3.new(axisMask.X > 0 and math.clamp(startSize.X + snappedDistance, 0.2, 512) or startSize.X, axisMask.Y > 0 and math.clamp(startSize.Y + snappedDistance, 0.2, 512) or startSize.Y, axisMask.Z > 0 and math.clamp(startSize.Z + snappedDistance, 0.2, 512) or startSize.Z)
					part.Size = targetSize; part.CFrame = snapshot.beforeCFrame + worldNormal * ((targetSize - startSize):Dot(axisMask) * 0.5)
				end
			end)
			handles.MouseButton1Up:Connect(function() finishBuildHandleDrag() end)
		end
	end
	if not SXState.buildRotateHandles then
		local ok, handles = pcall(Instance.new, "ArcHandles")
		if ok and handles then
			SXState.buildRotateHandles = handles; handles.Name = "SECTOR_X_ROTATE_GIZMO"; handles.Color3 = Color3.fromRGB(235, 235, 235); handles.Visible = false; handles.Parent = PlayerGui
			handles.MouseButton1Down:Connect(function(axis)
				local part = SXState.selectedBuildPart
				if not SXState.buildModeEnabled or not isBuildablePart(part) or SXState.buildEditMode ~= "ROTATE" then return end
				SXState.buildHandleDragSnapshot = {part = part, mode = "ROTATE", axis = axis, beforeCFrame = part.CFrame, beforeSize = part.Size, beforeAnchored = part.Anchored}
				SXState.buildHandleDragging = true
			end)
			handles.MouseDrag:Connect(function(axis, relativeAngle)
				local snapshot = SXState.buildHandleDragSnapshot
				if not snapshot or not SXState.buildHandleDragging or not snapshot.part or not snapshot.part.Parent then return end
				local axisVector = axis == Enum.Axis.X and Vector3.xAxis or axis == Enum.Axis.Y and Vector3.yAxis or Vector3.zAxis
				snapshot.part.CFrame = snapshot.beforeCFrame * CFrame.fromAxisAngle(axisVector, math.rad(math.round(math.deg(relativeAngle) / SXState.buildRotationStep) * SXState.buildRotationStep))
			end)
			handles.MouseButton1Up:Connect(function() finishBuildHandleDrag() end)
		end
	end
end

SXState.refreshBuildGizmo = function()
	createBuildGizmos()
	local part = SXState.buildModeEnabled and isBuildablePart(SXState.selectedBuildPart) and SXState.selectedBuildPart or nil
	if SXState.buildMoveResizeHandles then
		SXState.buildMoveResizeHandles.Adornee = part
		SXState.buildMoveResizeHandles.Style = SXState.buildEditMode == "RESIZE" and Enum.HandlesStyle.Resize or Enum.HandlesStyle.Movement
		SXState.buildMoveResizeHandles.Faces = SXState.buildAxis == "X" and Faces.new(Enum.NormalId.Left, Enum.NormalId.Right) or SXState.buildAxis == "Y" and Faces.new(Enum.NormalId.Bottom, Enum.NormalId.Top) or Faces.new(Enum.NormalId.Front, Enum.NormalId.Back)
		SXState.buildMoveResizeHandles.Visible = part ~= nil and SXState.buildEditMode ~= "ROTATE"
	end
	if SXState.buildRotateHandles then SXState.buildRotateHandles.Adornee = part; SXState.buildRotateHandles.Visible = part ~= nil and SXState.buildEditMode == "ROTATE" end
end

local function getPlayerControls()
	local playerScripts = LocalPlayer:FindFirstChild("PlayerScripts")
	local playerModuleScript = playerScripts and playerScripts:FindFirstChild("PlayerModule")
	if not playerModuleScript then return nil end
	local ok, playerModule = pcall(require, playerModuleScript)
	if not ok or type(playerModule) ~= "table" then return nil end
	local controlsOk, controls = pcall(function() return playerModule:GetControls() end)
	return controlsOk and controls or nil
end

local function startBuildFreecam()
	local cameraNow = Workspace.CurrentCamera
	if not cameraNow then return false end
	if SXState.freecamConnection then SXState.freecamConnection:Disconnect(); SXState.freecamConnection = nil end
	local character = LocalPlayer.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	local root = character and character:FindFirstChild("HumanoidRootPart")
	local controls = getPlayerControls()
	SXState.freecamSavedState = {
		camera = cameraNow, cameraType = cameraNow.CameraType, cameraSubject = cameraNow.CameraSubject, cameraCFrame = cameraNow.CFrame, fieldOfView = cameraNow.FieldOfView,
		mouseBehavior = UserInputService.MouseBehavior, mouseIconEnabled = UserInputService.MouseIconEnabled, controls = controls, humanoid = humanoid,
		walkSpeed = humanoid and humanoid.WalkSpeed, jumpPower = humanoid and humanoid.JumpPower, jumpHeight = humanoid and humanoid.JumpHeight, autoRotate = humanoid and humanoid.AutoRotate,
		root = root, rootAnchored = root and root.Anchored, rootLinearVelocity = root and root.AssemblyLinearVelocity, rootAngularVelocity = root and root.AssemblyAngularVelocity,
	}
	local ok = pcall(function()
		if controls then controls:Disable() end
		if humanoid then humanoid.WalkSpeed = 0; humanoid.JumpPower = 0; humanoid.JumpHeight = 0; humanoid.AutoRotate = false; humanoid.Jump = false end
		if root then root.AssemblyLinearVelocity = Vector3.zero; root.AssemblyAngularVelocity = Vector3.zero; root.Anchored = true end
		cameraNow.CameraType = Enum.CameraType.Scriptable; cameraNow.CameraSubject = nil
		UserInputService.MouseBehavior = Enum.MouseBehavior.Default; UserInputService.MouseIconEnabled = true
	end)
	if not ok then if SXState.stopBuildFreecam then SXState.stopBuildFreecam() end; return false end
	SXState.freecamRightMouseDown = false
	local look = cameraNow.CFrame.LookVector
	local yaw, pitch = math.atan2(-look.X, -look.Z), math.asin(math.clamp(look.Y, -1, 1))
	SXState.freecamConnection = RunService.RenderStepped:Connect(function(dt)
		if not alive or not SXState.buildModeEnabled then return end
		local cam = Workspace.CurrentCamera
		if not cam then return end
		if SXState.freecamRightMouseDown then
			local delta = UserInputService:GetMouseDelta()
			yaw -= delta.X * 0.0022; pitch = math.clamp(pitch - delta.Y * 0.0022, -1.48, 1.48)
			cam.CFrame = CFrame.new(cam.CFrame.Position) * CFrame.fromOrientation(pitch, yaw, 0)
		end
		local cf, move = cam.CFrame, Vector3.zero
		if UserInputService:IsKeyDown(Enum.KeyCode.W) then move += cf.LookVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.S) then move -= cf.LookVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.D) then move += cf.RightVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.A) then move -= cf.RightVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.yAxis end
		if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then move -= Vector3.yAxis end
		if move.Magnitude > 0 then
			local speed = UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) and SXState.freecamMoveSpeed * 2 or SXState.freecamMoveSpeed
			cam.CFrame = cam.CFrame + move.Unit * speed * math.min(math.max(dt, 0), 1 / 20)
		end
	end)
	return true
end

SXState.stopBuildFreecam = function()
	if SXState.freecamConnection then pcall(function() SXState.freecamConnection:Disconnect() end); SXState.freecamConnection = nil end
	SXState.freecamRightMouseDown = false
	local saved = SXState.freecamSavedState
	SXState.freecamSavedState = nil
	if saved then
		if saved.root and saved.root.Parent then pcall(function() saved.root.Anchored = saved.rootAnchored == true; saved.root.AssemblyLinearVelocity = saved.rootLinearVelocity or Vector3.zero; saved.root.AssemblyAngularVelocity = saved.rootAngularVelocity or Vector3.zero end) end
		if saved.humanoid and saved.humanoid.Parent then pcall(function() saved.humanoid.WalkSpeed = saved.walkSpeed or 16; saved.humanoid.JumpPower = saved.jumpPower or 50; saved.humanoid.JumpHeight = saved.jumpHeight or 7.2; saved.humanoid.AutoRotate = saved.autoRotate ~= false; saved.humanoid.Jump = false end) end
		if saved.controls then pcall(function() saved.controls:Enable() end) end
		local cam = Workspace.CurrentCamera or saved.camera
		if cam and cam.Parent then
			pcall(function() cam.CameraType = saved.cameraType end)
			local subject = (saved.cameraSubject and saved.cameraSubject.Parent) and saved.cameraSubject or (LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid"))
			if subject then pcall(function() cam.CameraSubject = subject end) end
			pcall(function() cam.CFrame = saved.cameraCFrame; cam.FieldOfView = saved.fieldOfView end)
		end
		pcall(function() UserInputService.MouseBehavior = saved.mouseBehavior or Enum.MouseBehavior.Default; UserInputService.MouseIconEnabled = saved.mouseIconEnabled ~= false end)
	else
		pcall(function() UserInputService.MouseBehavior = Enum.MouseBehavior.Default; UserInputService.MouseIconEnabled = true end)
	end
end

local function makeBuilderButton(parent, label, width, callback)
	local button = new("TextButton", {Size = UDim2.fromOffset(width or 72, 30), BackgroundColor3 = COLORS.buttonBase, BackgroundTransparency = 0.2, Text = label, TextColor3 = COLORS.text, TextSize = 11, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 511}, parent)
	corner(button, 7); stroke(button, "borderSoft", 1, 0.28); addStaticButtonSheen(button)
	if label == "MOVE" or label == "ROTATE" or label == "RESIZE" then SXState.builderModeButtons[label] = button
	elseif label == "AXIS X" then SXState.builderAxisButtons.X = button
	elseif label == "AXIS Y" then SXState.builderAxisButtons.Y = button
	elseif label == "AXIS Z" then SXState.builderAxisButtons.Z = button end
	bindClick(button, callback)
	return button
end

SXState.builderToolbar = new("Frame", {Name = "SECTOR_X_BUILDER_TOOLBAR", AnchorPoint = Vector2.new(0.5, 1), Position = UDim2.new(0.5, 0, 1, -14), Size = UDim2.new(isSmall and 0.96 or 0.88, 0, 0, 118), BackgroundColor3 = COLORS.panel, BackgroundTransparency = 0.08, BorderSizePixel = 0, Visible = false, ZIndex = 505}, ScreenGui)
corner(SXState.builderToolbar, 10); stroke(SXState.builderToolbar, "border", 1.2, 0.15)
SXState.builderStatus = textLabel(SXState.builderToolbar, (serverSyncEnabled and "SERVER SYNC / NO OBJECT SELECTED" or "LOCAL ONLY / NO OBJECT SELECTED"), UDim2.new(0, 14, 0, 8), UDim2.new(1, -140, 0, 24), 12, "text", Enum.Font.GothamBold)
SXState.builderStatus.ZIndex = 511
local builderExitButton = makeBuilderButton(SXState.builderToolbar, "EXIT BUILDER", 110, function() if SXState.toggleLocalBuilder then SXState.toggleLocalBuilder() end end)
builderExitButton.AnchorPoint = Vector2.new(1, 0); builderExitButton.Position = UDim2.new(1, -12, 0, 8); builderExitButton.Size = UDim2.fromOffset(110, 26)

local builderModeRow = new("ScrollingFrame", {Position = UDim2.new(0, 12, 0, 42), Size = UDim2.new(1, -24, 0, 32), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 0, ScrollingDirection = Enum.ScrollingDirection.X, AutomaticCanvasSize = Enum.AutomaticSize.X, CanvasSize = UDim2.new(0, 0, 0, 0), ClipsDescendants = true, Active = true, ZIndex = 510}, SXState.builderToolbar)
new("UIListLayout", {FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder}, builderModeRow)
makeBuilderButton(builderModeRow, "MOVE", 74, function() setBuildMode("MOVE") end)
makeBuilderButton(builderModeRow, "ROTATE", 74, function() setBuildMode("ROTATE") end)
makeBuilderButton(builderModeRow, "RESIZE", 74, function() setBuildMode("RESIZE") end)
makeBuilderButton(builderModeRow, "AXIS X", 66, function() setBuildAxis("X") end)
makeBuilderButton(builderModeRow, "AXIS Y", 66, function() setBuildAxis("Y") end)
makeBuilderButton(builderModeRow, "AXIS Z", 66, function() setBuildAxis("Z") end)
makeBuilderButton(builderModeRow, "GRID", 66, function() cycleBuildStep() end)

local builderActionRow = new("ScrollingFrame", {Position = UDim2.new(0, 12, 0, 80), Size = UDim2.new(1, -24, 0, 32), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 0, ScrollingDirection = Enum.ScrollingDirection.X, AutomaticCanvasSize = Enum.AutomaticSize.X, CanvasSize = UDim2.new(0, 0, 0, 0), ClipsDescendants = true, Active = true, ZIndex = 510}, SXState.builderToolbar)
new("UIListLayout", {FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder}, builderActionRow)
makeBuilderButton(builderActionRow, "← X", 50, function() transformSelectedPart(-1, "X") end)
makeBuilderButton(builderActionRow, "X →", 50, function() transformSelectedPart(1, "X") end)
makeBuilderButton(builderActionRow, "↓ Y", 50, function() transformSelectedPart(-1, "Y") end)
makeBuilderButton(builderActionRow, "Y ↑", 50, function() transformSelectedPart(1, "Y") end)
makeBuilderButton(builderActionRow, "← Z", 50, function() transformSelectedPart(-1, "Z") end)
makeBuilderButton(builderActionRow, "Z →", 50, function() transformSelectedPart(1, "Z") end)
makeBuilderButton(builderActionRow, "ANCHOR", 72, function() setSelectedAnchor(true) end)
makeBuilderButton(builderActionRow, "UNANCHOR", 84, function() setSelectedAnchor(false) end)
makeBuilderButton(builderActionRow, "DUPLICATE", 84, function() duplicateSelectedPart() end)
makeBuilderButton(builderActionRow, "DELETE", 66, function() deleteSelectedPart() end)
makeBuilderButton(builderActionRow, "UNDO", 60, function() undoBuildAction() end)
makeBuilderButton(builderActionRow, "REDO", 60, function() redoBuildAction() end)

SXState.updateBuilderButtonStates = function()
	for mode, button in pairs(SXState.builderModeButtons) do
		local selected = mode == SXState.buildEditMode
		button.BackgroundColor3 = selected and COLORS.buttonActive or COLORS.buttonBase
		button.TextColor3 = selected and COLORS.text or COLORS.muted
	end
	for axis, button in pairs(SXState.builderAxisButtons) do
		local selected = axis == SXState.buildAxis
		button.BackgroundColor3 = selected and COLORS.buttonActive or COLORS.buttonBase
		button.TextColor3 = selected and COLORS.text or COLORS.muted
	end
end
SXState.updateBuilderButtonStates()

SXState.toggleLocalBuilder = function()
	if SXState.buildModeEnabled then
		SXState.buildModeEnabled = false; SXState.buildHandleDragSnapshot = nil; SXState.buildHandleDragging = false; clearBuildSelection()
		if SXState.builderToolbar then SXState.builderToolbar.Visible = false end
		if SXState.buildMoveResizeHandles then SXState.buildMoveResizeHandles.Visible = false; SXState.buildMoveResizeHandles.Adornee = nil end
		if SXState.buildRotateHandles then SXState.buildRotateHandles.Visible = false; SXState.buildRotateHandles.Adornee = nil end
		SXState.stopBuildFreecam(); notify("LOCAL BUILDER DISABLED.", "success")
		if setWindowVisible then task.spawn(function() while alive and windowTransitioning do task.wait() end; if alive then setWindowVisible(true) end end) end
	else
		if SXState.flyActive then stopFlyInternal(true) end
		SXState.buildModeEnabled = true
		if SXState.builderToolbar then SXState.builderToolbar.Visible = true end
		if reopenButton then reopenButton.Visible = false end
		if not startBuildFreecam() then
			SXState.buildModeEnabled = false; if SXState.builderToolbar then SXState.builderToolbar.Visible = false end
			if setWindowVisible then task.spawn(function() while alive and windowTransitioning do task.wait() end; if alive then setWindowVisible(true) end end) end
			notify("FREECAM COULD NOT START.", "error"); return
		end
		if setWindowVisible then setWindowVisible(false) end
		SXState.refreshBuildGizmo(); updateBuilderStatus()
		notify(serverSyncEnabled and "SERVER BUILDER ACTIVE." or "LOCAL BUILDER ACTIVE.", "success")
	end
end

LocalPlayer.CharacterAdded:Connect(function(character)
	if SXState.stopPlayerFollow then SXState.stopPlayerFollow(true) end
	if SXState.buildModeEnabled then
		SXState.buildModeEnabled = false; clearBuildSelection()
		if SXState.builderToolbar then SXState.builderToolbar.Visible = false end
		SXState.stopBuildFreecam()
		if setWindowVisible then task.spawn(function() while alive and windowTransitioning do task.wait() end; if alive then setWindowVisible(true) end end) end
	end
	if SXState.flyActive then stopFlyInternal(true); if alive then notify("FLY STOPPED AFTER RESPAWN.") end end
	if SXState.walkSpeedEnabled then
		task.spawn(function()
			local humanoid = character:WaitForChild("Humanoid", 10)
			if humanoid and SXState.walkSpeedEnabled and alive then SXState.walkSpeedHumanoid = humanoid; SXState.walkSpeedOriginal = humanoid.WalkSpeed; applyWalkSpeed(true) end
		end)
	end
	if currentTab == "EXE" and renderPage then task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end) end
end)

-- WINDOW CONTROLS
local function setWindowSize(multiplier)
	local cameraNow = Workspace.CurrentCamera
	local vp = cameraNow and cameraNow.ViewportSize or Vector2.new(1280, 720)
	local w = math.clamp(baseSize.X.Scale * multiplier, vp.X < 760 and 0.82 or 0.40, vp.X < 760 and 0.96 or 0.78)
	local h = math.clamp(baseSize.Y.Scale * multiplier, vp.X < 760 and 0.58 or 0.44, vp.X < 760 and 0.86 or 0.84)
	savedSize = UDim2.fromScale(w, h)
	savedPosition = UDim2.fromScale(math.clamp(0.5 - w * 0.5, 0.01, 0.99 - w), math.clamp(0.5 - h * 0.5, 0.01, 0.99 - h))
	if not minimized and not windowHidden then
		if animationEnabled then playTween(mainWindow, 0.18, {Size = savedSize, Position = savedPosition})
		else mainWindow.Size = savedSize; mainWindow.Position = savedPosition end
	end
end

setWindowVisible = function(visible)
	if not alive or minimized or windowTransitioning then return end
	windowHidden = not visible; windowTransitioning = true
	if visible then
		reopenButton.Visible = false; mainWindow.Visible = true; mainWindow.GroupTransparency = 1
		mainWindow.Position = UDim2.fromScale(savedPosition.X.Scale, math.min(1.05, savedPosition.Y.Scale + 0.06))
		if animationEnabled then
			local tween = playTween(mainWindow, 0.34, {Position = savedPosition, GroupTransparency = 0, Rotation = 0}, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
			if tween then tween.Completed:Connect(function() windowTransitioning = false end) else windowTransitioning = false end
		else mainWindow.Position = savedPosition; mainWindow.GroupTransparency = 0; windowTransitioning = false end
	else
		if animationEnabled then
			local tween = playTween(mainWindow, 0.22, {GroupTransparency = 1, Position = UDim2.fromScale(savedPosition.X.Scale, math.min(1.05, savedPosition.Y.Scale + 0.06))}, Enum.EasingStyle.Quint, Enum.EasingDirection.In)
			if tween then tween.Completed:Connect(function() if alive and windowHidden then mainWindow.Visible = false end; windowTransitioning = false end) else windowTransitioning = false end
		else mainWindow.Visible = false; windowTransitioning = false end
		reopenButton.Visible = not SXState.buildModeEnabled
	end
end

local function setMinimized(value)
	if busy or not alive or value == minimized then return end
	busy = true; windowTransitioning = true
	if value then
		savedPosition = mainWindow.Position; savedSize = mainWindow.Size; minimized = true; reopenButton.Visible = false
		local cx, cy = savedPosition.X.Scale + savedSize.X.Scale * 0.5, savedPosition.Y.Scale + savedSize.Y.Scale * 0.5
		floatingButton.Position = UDim2.fromScale(math.clamp(cx, 0.04, 0.96), math.clamp(cy, 0.05, 0.95)); floatingButton.Visible = true; floatingButton.Size = UDim2.fromOffset(8, 8)
		if animationEnabled then
			local tw = playTween(mainWindow, 0.20, {Size = UDim2.fromScale(0.012, 0.022), Position = UDim2.fromScale(cx, cy), GroupTransparency = 1}, Enum.EasingStyle.Back, Enum.EasingDirection.In)
			if tw then tw.Completed:Wait() end
			mainWindow.Visible = false; mainWindow.Size = savedSize; mainWindow.Position = savedPosition; mainWindow.GroupTransparency = 0
			playTween(floatingButton, 0.20, {Size = UDim2.fromOffset(56, 56)}, Enum.EasingStyle.Back)
		else mainWindow.Visible = false end
	else
		minimized = false; floatingButton.Visible = false; mainWindow.Visible = true
		mainWindow.Size = UDim2.fromScale(savedSize.X.Scale * 0.94, savedSize.Y.Scale * 0.94)
		mainWindow.Position = UDim2.fromScale(savedPosition.X.Scale + savedSize.X.Scale * 0.03, savedPosition.Y.Scale + savedSize.Y.Scale * 0.03)
		mainWindow.GroupTransparency = 1
		if animationEnabled then
			local tw = playTween(mainWindow, 0.22, {Size = savedSize, Position = savedPosition, GroupTransparency = 0}, Enum.EasingStyle.Back)
			if tw then tw.Completed:Wait() end
		else mainWindow.Size = savedSize; mainWindow.Position = savedPosition; mainWindow.GroupTransparency = 0 end
	end
	busy = false; windowTransitioning = false
end

local function toggleMenu()
	if minimized then task.spawn(function() setMinimized(false) end)
	elseif windowHidden then setWindowVisible(true)
	else setWindowVisible(false) end
end

bindClick(minimizeButton, function() task.spawn(function() setMinimized(true) end) end)
bindClick(closeButton, function() setWindowVisible(false) end)
bindClick(floatingButton, function() if not bubbleMoved and minimized then task.spawn(function() setMinimized(false) end) end end)
bindClick(reopenButton, function() setWindowVisible(true) end)

-- NAVIGATION & PURE BLACK CARDS
local NAV = {
	{name = "HOME", title = "HOME", subtitle = "Ringkasan akun dan sesi saat ini."},
	{name = "EXE", title = "EXECUTION", subtitle = "Kontrol gerakan, ESP, X-Ray, DEX, dan Security Audit."},
	{name = "SETTINGS", title = "SETTINGS", subtitle = "Pengaturan tampilan dan perilaku antarmuka."},
}

local navButtons = {}
local function updateNavSelection()
	for name, button in pairs(navButtons) do
		local selected = name == currentTab
		button:SetAttribute("SX_SELECTED", selected)
		button.BackgroundColor3 = selected and COLORS.buttonActive or COLORS.buttonBase
		button.BackgroundTransparency = selected and 0.10 or 0.35
		button.TextColor3 = selected and COLORS.text or COLORS.muted
	end
end

local function makeNavButton(item, order)
	local button = new("TextButton", {
		Name = "Nav_" .. item.name, Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = COLORS.buttonBase, BackgroundTransparency = 0.35,
		Text = item.name, TextColor3 = palette.muted, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left,
		Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = order, ZIndex = 7,
	}, navScroll)
	new("UIPadding", {PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 8)}, button)
	corner(button, 8); stroke(button, "borderSoft", 1, 0.45); addStaticButtonSheen(button)
	button.MouseEnter:Connect(function()
		if animationEnabled then
			local selected = button:GetAttribute("SX_SELECTED") == true
			playTween(button, 0.11, {BackgroundColor3 = selected and COLORS.buttonActive or COLORS.buttonHover, BackgroundTransparency = 0.10})
		end
	end)
	button.MouseLeave:Connect(function()
		if animationEnabled then
			local selected = button:GetAttribute("SX_SELECTED") == true
			playTween(button, 0.13, {BackgroundColor3 = selected and COLORS.buttonActive or COLORS.buttonBase, BackgroundTransparency = selected and 0.10 or 0.35})
		end
	end)
	bindClick(button, function() currentTab = item.name; updateNavSelection(); renderPage(item.name) end)
	navButtons[item.name] = button
end

for index, item in ipairs(NAV) do makeNavButton(item, index) end

local function makeCard(entry, order)
	local card = new("Frame", {
		Name = "Card_" .. tostring(order), Size = UDim2.new(1, 0, 0, 84),
		BackgroundColor3 = COLORS.card, BackgroundTransparency = 0.08,
		BorderSizePixel = 0, LayoutOrder = order, Active = true, ZIndex = 7,
	}, contentScroll)
	corner(card, 9)
	local cardOutline = stroke(card, "borderSoft", 1, 0.25)

	local title = textLabel(card, entry.title, UDim2.new(0, 14, 0, 12), UDim2.new(1, -142, 0, 20), 13, "text", Enum.Font.GothamBold)
	title.TextWrapped = false; title.TextTruncate = Enum.TextTruncate.AtEnd; title.ZIndex = 8

	local desc = textLabel(card, entry.description, UDim2.new(0, 14, 0, 35), UDim2.new(1, -142, 0, 40), 11, "muted", Enum.Font.GothamBold)
	desc.TextWrapped = true; desc.TextYAlignment = Enum.TextYAlignment.Top; desc.ZIndex = 8

	local action = new("TextButton", {
		AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0), Size = UDim2.fromOffset(110, 34),
		BackgroundColor3 = COLORS.buttonBase, BackgroundTransparency = 0.10, Text = entry.buttonText or "OPEN",
		TextColor3 = palette.text, TextSize = 11, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 9,
	}, card)
	corner(action, 7); stroke(action, "border", 1, 0.25); addStaticButtonSheen(action)

	card.MouseEnter:Connect(function()
		if animationEnabled then playTween(card, 0.12, {BackgroundColor3 = COLORS.cardHover, BackgroundTransparency = 0.05}); cardOutline.Transparency = 0.10 end
	end)
	card.MouseLeave:Connect(function()
		if animationEnabled then playTween(card, 0.14, {BackgroundColor3 = COLORS.card, BackgroundTransparency = 0.08}); cardOutline.Transparency = 0.25 end
	end)
	action.MouseEnter:Connect(function()
		if animationEnabled then playTween(action, 0.11, {BackgroundColor3 = COLORS.buttonHover, BackgroundTransparency = 0.05}) end
	end)
	action.MouseLeave:Connect(function()
		if animationEnabled then playTween(action, 0.13, {BackgroundColor3 = COLORS.buttonBase, BackgroundTransparency = 0.10}) end
	end)
	bindClick(action, function() if entry.callback then entry.callback(action, card) else notify("Action is not configured.") end end)
	return card
end

local function clearContent()
	for _, child in ipairs(contentScroll:GetChildren()) do
		if child ~= contentLayout and child:IsA("GuiObject") then child:Destroy() end
	end
	contentScroll.CanvasPosition = Vector2.new(0, 0)
end

-- REMOTE VIEWER
local function closeRemoteViewer() if SXState.remoteViewerOverlay then SXState.remoteViewerOverlay.Visible = false end end

local function renderRemoteViewerRows()
	if not SXState.remoteViewerList or not SXState.remoteViewerList.Parent then return end
	for _, child in ipairs(SXState.remoteViewerList:GetChildren()) do if child:IsA("GuiObject") then child:Destroy() end end
	local query = string.lower(SXState.remoteViewerSearch and SXState.remoteViewerSearch.Text or "")
	local shown = 0
	for _, record in ipairs(SXState.remoteViewerResults) do
		if query == "" or string.find(string.lower(record.name .. " " .. record.path), query, 1, true) then
			shown += 1
			local row = new("Frame", {Size = UDim2.new(1, -6, 0, 58), BackgroundColor3 = COLORS.card, BackgroundTransparency = 0.08, BorderSizePixel = 0, LayoutOrder = shown, ZIndex = 514}, SXState.remoteViewerList)
			corner(row, 7); stroke(row, "borderSoft", 1, 0.28)
			local nameLabel = textLabel(row, record.name, UDim2.new(0, 12, 0, 8), UDim2.new(1, -110, 0, 20), 12, "text", Enum.Font.GothamBold)
			nameLabel.ZIndex = 515; nameLabel.TextTruncate = Enum.TextTruncate.AtEnd; nameLabel.TextWrapped = false
			local pathLabel = textLabel(row, record.path, UDim2.new(0, 12, 0, 30), UDim2.new(1, -110, 0, 18), 10, "muted", Enum.Font.GothamBold)
			pathLabel.ZIndex = 515; pathLabel.TextTruncate = Enum.TextTruncate.AtEnd; pathLabel.TextWrapped = false
			local copyButton = new("TextButton", {AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(86, 30), BackgroundColor3 = COLORS.buttonBase, Text = "COPY PATH", TextColor3 = COLORS.text, TextSize = 10, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 516}, row)
			corner(copyButton, 6); stroke(copyButton, "border", 1, 0.22); addStaticButtonSheen(copyButton)
			bindClick(copyButton, function() local copied = copyText(record.path); notify(copied and "REMOTE PATH COPIED." or record.path, copied and "success" or nil) end)
		end
	end
	if SXState.remoteViewerEmpty then SXState.remoteViewerEmpty.Visible = shown == 0 end
	if SXState.remoteViewerStatus then SXState.remoteViewerStatus.Text = "FOUND " .. tostring(#SXState.remoteViewerResults) .. " REMOTEEVENTS  /  SHOWING " .. tostring(shown) end
	SXState.remoteViewerList.CanvasPosition = Vector2.zero
end

local function scanRemoteEvents()
	if SXState.remoteViewerScanBusy then return end
	SXState.remoteViewerScanBusy = true
	if SXState.remoteViewerStatus then SXState.remoteViewerStatus.Text = "SCANNING REMOTEEVENTS..." end
	task.spawn(function()
		local found = {}
		local ok, descendants = pcall(function() return game:GetDescendants() end)
		if ok and type(descendants) == "table" then
			for _, instance in ipairs(descendants) do
				if instance:IsA("RemoteEvent") then
					local path = instance.Name; pcall(function() path = instance:GetFullName() end)
					table.insert(found, {name = instance.Name, path = path})
				end
			end
		end
		table.sort(found, function(a, b) return string.lower(a.path) < string.lower(b.path) end)
		if alive then SXState.remoteViewerResults = found; renderRemoteViewerRows() end
		SXState.remoteViewerScanBusy = false
	end)
end

local function openRemoteViewer()
	if not SXState.remoteViewerOverlay then
		SXState.remoteViewerOverlay = new("Frame", {Name = "RemoteViewerOverlay", Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.fromRGB(0, 0, 0), BackgroundTransparency = 0.45, BorderSizePixel = 0, Visible = false, ZIndex = 510, Active = true}, ScreenGui)
		local panel = new("Frame", {Name = "RemoteViewerPanel", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromScale(isSmall and 0.92 or 0.52, isSmall and 0.74 or 0.58), BackgroundColor3 = COLORS.panel, BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 511, Active = true}, SXState.remoteViewerOverlay)
		corner(panel, 10); stroke(panel, "border", 1.2, 0.15)
		local top = new("Frame", {Size = UDim2.new(1, 0, 0, 52), BackgroundColor3 = COLORS.header, BorderSizePixel = 0, ZIndex = 512}, panel)
		textLabel(top, "REMOTE EVENT VIEWER", UDim2.new(0, 16, 0, 8), UDim2.new(1, -70, 0, 20), 15, "text", Enum.Font.GothamBold).ZIndex = 513
		textLabel(top, "READ-ONLY INSPECTOR  •  CLIENT-REPLICATED REMOTEEVENTS", UDim2.new(0, 16, 0, 28), UDim2.new(1, -70, 0, 16), 9, "muted", Enum.Font.GothamBold).ZIndex = 513
		local closeBtn = new("TextButton", {AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0), Size = UDim2.fromOffset(30, 30), BackgroundColor3 = COLORS.buttonBase, Text = "×", TextColor3 = COLORS.text, TextSize = 16, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 514}, top)
		corner(closeBtn, 7); stroke(closeBtn, "borderSoft", 1, 0.25); bindClick(closeBtn, closeRemoteViewer)
		SXState.remoteViewerSearch = new("TextBox", {Position = UDim2.new(0, 14, 0, 62), Size = UDim2.new(1, -148, 0, 32), BackgroundColor3 = COLORS.input, Text = "", PlaceholderText = "SEARCH REMOTE NAME OR PATH...", PlaceholderColor3 = COLORS.dim, TextColor3 = COLORS.text, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ClearTextOnFocus = false, Font = Enum.Font.GothamBold, BorderSizePixel = 0, ZIndex = 513}, panel)
		corner(SXState.remoteViewerSearch, 7); stroke(SXState.remoteViewerSearch, "borderSoft", 1, 0.25); new("UIPadding", {PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10)}, SXState.remoteViewerSearch)
		local refreshButton = new("TextButton", {AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -14, 0, 62), Size = UDim2.fromOffset(112, 32), BackgroundColor3 = COLORS.buttonBase, Text = "REFRESH SCAN", TextColor3 = COLORS.text, TextSize = 10, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 514}, panel)
		corner(refreshButton, 7); stroke(refreshButton, "border", 1, 0.22); addStaticButtonSheen(refreshButton); bindClick(refreshButton, scanRemoteEvents)
		SXState.remoteViewerStatus = textLabel(panel, "WAITING...", UDim2.new(0, 14, 0, 100), UDim2.new(1, -28, 0, 18), 9, "muted", Enum.Font.GothamBold); SXState.remoteViewerStatus.ZIndex = 513
		SXState.remoteViewerList = new("ScrollingFrame", {Position = UDim2.new(0, 14, 0, 122), Size = UDim2.new(1, -28, 1, -136), BackgroundColor3 = COLORS.bg, BackgroundTransparency = 0.15, BorderSizePixel = 0, ScrollBarThickness = 4, ScrollBarImageColor3 = COLORS.border, CanvasSize = UDim2.fromScale(0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y, ClipsDescendants = true, Active = true, ZIndex = 512}, panel)
		corner(SXState.remoteViewerList, 8); stroke(SXState.remoteViewerList, "borderSoft", 1, 0.35)
		new("UIPadding", {PaddingTop = UDim.new(0, 6), PaddingBottom = UDim.new(0, 6), PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6)}, SXState.remoteViewerList)
		new("UIListLayout", {Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder}, SXState.remoteViewerList)
		SXState.remoteViewerEmpty = textLabel(panel, "Tidak ada RemoteEvent.", UDim2.fromScale(0.05, 0.55), UDim2.fromScale(0.90, 0.08), 11, "muted", Enum.Font.GothamBold, Enum.TextXAlignment.Center); SXState.remoteViewerEmpty.ZIndex = 520
		SXState.remoteViewerSearch:GetPropertyChangedSignal("Text"):Connect(renderRemoteViewerRows)
	end
	SXState.remoteViewerOverlay.Visible = true; SXState.remoteViewerSearch.Text = ""; scanRemoteEvents()
end

-- PLAYER FOLLOW SYSTEM
_G.ALDYBEEE_SECTOR_X_FollowPlayerRoot = function(player)
	local character = player and player.Character
	if not character then return nil, nil end
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local root = character:FindFirstChild("HumanoidRootPart")
	if not humanoid or humanoid.Health <= 0 or not root then return nil, humanoid end
	return root, humanoid
end
_G.ALDYBEEE_SECTOR_X_FormatFollowValue = function(value) return (value >= 0 and "+" or "") .. string.format("%.1f", value) end
_G.ALDYBEEE_SECTOR_X_UpdateFollowReadouts = function()
	if SXState.followFacingButton then
		SXState.followFacingButton.Text = SXState.followFacingEnabled and "IKUTI ARAH HADAP TARGET  /  ON" or "IKUTI ARAH HADAP TARGET  /  OFF"
		SXState.followFacingButton.BackgroundColor3 = SXState.followFacingEnabled and COLORS.buttonActive or COLORS.buttonBase
	end
end

SXState.stopPlayerFollow = function(silent)
	local wasFollowing = SXState.followTargetPlayer ~= nil
	SXState.followTargetPlayer = nil
	if SXState.followConnection then SXState.followConnection:Disconnect(); SXState.followConnection = nil end
	if SXState.followPositionMover then pcall(function() SXState.followPositionMover:Destroy() end); SXState.followPositionMover = nil end
	if SXState.followGyro then pcall(function() SXState.followGyro:Destroy() end); SXState.followGyro = nil end
	if SXState.followAttachment then pcall(function() SXState.followAttachment:Destroy() end); SXState.followAttachment = nil end
	local humanoid = SXState.followHumanoid; SXState.followHumanoid = nil; SXState.followRoot = nil
	if humanoid and humanoid.Parent then
		pcall(function()
			if SXState.followOldAutoRotate ~= nil then humanoid.AutoRotate = SXState.followOldAutoRotate end
			if SXState.followOldWalkSpeed ~= nil then humanoid.WalkSpeed = SXState.followOldWalkSpeed end
			if SXState.followOldJumpPower ~= nil then humanoid.JumpPower = SXState.followOldJumpPower end
			if SXState.followOldJumpHeight ~= nil then humanoid.JumpHeight = SXState.followOldJumpHeight end
			if humanoid.Health > 0 then humanoid:ChangeState(Enum.HumanoidStateType.GettingUp) end
		end)
	end
	if SXState.followStatusLabel then SXState.followStatusLabel.Text = "STATUS  /  TIDAK MENGIKUTI" end
	if SXState.followTargetLabel then SXState.followTargetLabel.Text = "TARGET  /  BELUM DIPILIH" end
	if SXState.followPlayerList and SXState.followPlayerList.Parent and SXState.renderFollowPlayerList then task.defer(SXState.renderFollowPlayerList) end
	if wasFollowing and not silent and alive then notify("FOLLOW STOPPED.", "success") end
end

_G.ALDYBEEE_SECTOR_X_StartPlayerFollow = function(player)
	if not player or player == LocalPlayer or player.Parent ~= Players then notify("PILIH PEMAIN YANG MASIH ADA DI SERVER.", "error"); return false end
	local targetRoot = _G.ALDYBEEE_SECTOR_X_FollowPlayerRoot(player)
	if not targetRoot then notify("KARAKTER TARGET BELUM SIAP.", "error"); return false end
	local character = LocalPlayer.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	local root = character and character:FindFirstChild("HumanoidRootPart")
	if not humanoid or not root or humanoid.Health <= 0 then notify("KARAKTER KAMU BELUM SIAP.", "error"); return false end

	SXState.stopPlayerFollow(true); SXState.followTargetPlayer = player; SXState.followRoot = root; SXState.followHumanoid = humanoid
	SXState.followOldAutoRotate = humanoid.AutoRotate; SXState.followOldWalkSpeed = humanoid.WalkSpeed; SXState.followOldJumpPower = humanoid.JumpPower; SXState.followOldJumpHeight = humanoid.JumpHeight
	local look = Vector3.new(root.CFrame.LookVector.X, 0, root.CFrame.LookVector.Z)
	SXState.followFixedLook = look.Magnitude < 0.001 and Vector3.new(0, 0, -1) or look.Unit

	local ok = pcall(function()
		SXState.followAttachment = Instance.new("Attachment"); SXState.followAttachment.Name = "ALDY_FollowAttachment"; SXState.followAttachment.Parent = root
		SXState.followPositionMover = Instance.new("AlignPosition"); SXState.followPositionMover.Mode = Enum.PositionAlignmentMode.OneAttachment; SXState.followPositionMover.ForceLimitMode = Enum.ForceLimitMode.Magnitude; SXState.followPositionMover.Attachment0 = SXState.followAttachment; SXState.followPositionMover.MaxForce = 180000; SXState.followPositionMover.MaxVelocity = 100; SXState.followPositionMover.Responsiveness = 35; SXState.followPositionMover.Position = root.Position; SXState.followPositionMover.Parent = root
		SXState.followGyro = Instance.new("AlignOrientation"); SXState.followGyro.Mode = Enum.OrientationAlignmentMode.OneAttachment; SXState.followGyro.Attachment0 = SXState.followAttachment; SXState.followGyro.MaxTorque = 180000; SXState.followGyro.Responsiveness = 35; SXState.followGyro.CFrame = root.CFrame; SXState.followGyro.Parent = root
		humanoid.AutoRotate = false; humanoid.WalkSpeed = 0; humanoid.JumpPower = 0; humanoid.JumpHeight = 0; humanoid:ChangeState(Enum.HumanoidStateType.Physics)
	end)
	if not ok then SXState.stopPlayerFollow(true); notify("FOLLOW COULD NOT START.", "error"); return false end
	if SXState.followStatusLabel then SXState.followStatusLabel.Text = "STATUS  /  MENGIKUTI" end
	if SXState.followTargetLabel then SXState.followTargetLabel.Text = "TARGET  /  " .. player.DisplayName .. " (@" .. player.Name .. ")" end

	SXState.followConnection = RunService.Heartbeat:Connect(function()
		if not alive or not SXState.followTargetPlayer or not SXState.followRoot or not SXState.followRoot.Parent then SXState.stopPlayerFollow(true); return end
		local currentTargetRoot = _G.ALDYBEEE_SECTOR_X_FollowPlayerRoot(SXState.followTargetPlayer)
		if not currentTargetRoot or not SXState.followPositionMover or not SXState.followGyro then SXState.stopPlayerFollow(false); return end
		SXState.followPositionMover.Position = currentTargetRoot.CFrame:PointToWorldSpace(Vector3.new(0, SXState.followHeightValue, SXState.followDistanceValue))
		local lookVector = SXState.followFixedLook
		if SXState.followFacingEnabled then
			lookVector = Vector3.new(currentTargetRoot.CFrame.LookVector.X, 0, currentTargetRoot.CFrame.LookVector.Z)
			lookVector = lookVector.Magnitude < 0.001 and SXState.followFixedLook or lookVector.Unit
		end
		SXState.followGyro.CFrame = CFrame.lookAt(SXState.followRoot.Position, SXState.followRoot.Position + lookVector, Vector3.yAxis)
	end)
	if SXState.renderFollowPlayerList then task.defer(SXState.renderFollowPlayerList) end
	notify("FOLLOWING: " .. player.DisplayName, "success"); return true
end

SXState.renderFollowPlayerList = function()
	if not SXState.followPlayerList or not SXState.followPlayerList.Parent then return end
	for _, child in ipairs(SXState.followPlayerList:GetChildren()) do
		if child:IsA("GuiObject") and not child:IsA("UIListLayout") and not child:IsA("UIPadding") and child.Name ~= "FollowPlayerEmpty" then child:Destroy() end
	end
	local query = string.lower(SXState.followSearch and SXState.followSearch.Text or "")
	local playerRows = {}
	for _, player in ipairs(Players:GetPlayers()) do if player ~= LocalPlayer then table.insert(playerRows, player) end end
	table.sort(playerRows, function(a, b) return string.lower(a.DisplayName) < string.lower(b.DisplayName) end)
	local shown = 0
	for _, player in ipairs(playerRows) do
		local displayText = player.DisplayName .. " @" .. player.Name
		if query == "" or string.find(string.lower(displayText), query, 1, true) then
			shown += 1
			local active = SXState.followTargetPlayer == player
			local row = new("TextButton", {Size = UDim2.new(1, -6, 0, 44), BackgroundColor3 = active and COLORS.buttonActive or COLORS.card, BackgroundTransparency = 0.08, Text = "", AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = shown, ZIndex = 525}, SXState.followPlayerList)
			corner(row, 7); stroke(row, "borderSoft", 1, 0.25)
			local nameLabel = textLabel(row, displayText, UDim2.new(0, 10, 0, 4), UDim2.new(1, -80, 0, 18), 11, "text", Enum.Font.GothamBold); nameLabel.ZIndex = 526; nameLabel.TextTruncate = Enum.TextTruncate.AtEnd; nameLabel.TextWrapped = false
			local localRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
			local targetRoot = _G.ALDYBEEE_SECTOR_X_FollowPlayerRoot(player)
			local distText = (localRoot and targetRoot) and (tostring(math.floor((localRoot.Position - targetRoot.Position).Magnitude + 0.5)) .. " STUDS") or "PLAYER"
			textLabel(row, active and "FOLLOWING" or distText, UDim2.new(0, 10, 0, 24), UDim2.new(1, -80, 0, 14), 9, "muted", Enum.Font.GothamBold).ZIndex = 526
			textLabel(row, active and "ACTIVE" or "SELECT", UDim2.new(1, -68, 0, 0), UDim2.new(0, 58, 1, 0), 10, active and "text" or "muted", Enum.Font.GothamBold, Enum.TextXAlignment.Right).ZIndex = 526
			bindClick(row, function() if SXState.followTargetPlayer == player then SXState.stopPlayerFollow(false) else _G.ALDYBEEE_SECTOR_X_StartPlayerFollow(player) end; SXState.renderFollowPlayerList() end)
		end
	end
	if SXState.followPlayerEmpty then SXState.followPlayerEmpty.Visible = shown == 0 end
end

SXState.closePlayerFollow = function() if SXState.followOverlay then SXState.followOverlay.Visible = false end end
SXState.openPlayerFollow = function()
	if not SXState.followOverlay then
		SXState.followOverlay = new("Frame", {Name = "PlayerFollowOverlay", Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.fromRGB(0, 0, 0), BackgroundTransparency = 0.45, BorderSizePixel = 0, Visible = false, ZIndex = 530, Active = true}, ScreenGui)
		SXState.followPanel = new("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromScale(isSmall and 0.94 or 0.40, isSmall and 0.88 or 0.84), BackgroundColor3 = COLORS.panel, BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 531, Active = true}, SXState.followOverlay)
		corner(SXState.followPanel, 10); stroke(SXState.followPanel, "border", 1.2, 0.15)
		local top = new("Frame", {Size = UDim2.new(1, 0, 0, 50), BackgroundColor3 = COLORS.header, BorderSizePixel = 0, ZIndex = 532}, SXState.followPanel)
		textLabel(top, "CARRY / IKUTI PEMAIN", UDim2.new(0, 16, 0, 8), UDim2.new(1, -60, 0, 20), 14, "text", Enum.Font.GothamBold).ZIndex = 533
		textLabel(top, "PLAYER FOLLOW  •  LOCAL CHARACTER CONTROL", UDim2.new(0, 16, 0, 28), UDim2.new(1, -60, 0, 14), 9, "muted", Enum.Font.GothamBold).ZIndex = 533
		local closeBtn = new("TextButton", {AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0), Size = UDim2.fromOffset(30, 30), BackgroundColor3 = COLORS.buttonBase, Text = "×", TextColor3 = COLORS.text, TextSize = 16, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 534}, top)
		corner(closeBtn, 7); stroke(closeBtn, "borderSoft", 1, 0.25); bindClick(closeBtn, SXState.closePlayerFollow)
		local content = new("ScrollingFrame", {Position = UDim2.new(0, 12, 0, 58), Size = UDim2.new(1, -24, 1, -68), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = COLORS.border, CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y, ClipsDescendants = true, Active = true, ZIndex = 532}, SXState.followPanel)
		new("UIPadding", {PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 8), PaddingRight = UDim.new(0, 4)}, content)
		new("UIListLayout", {Padding = UDim.new(0, 7), SortOrder = Enum.SortOrder.LayoutOrder}, content)
		local statusCard = new("Frame", {Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = COLORS.card, BorderSizePixel = 0, LayoutOrder = 1, ZIndex = 533}, content); corner(statusCard, 7); stroke(statusCard, "borderSoft", 1, 0.3)
		SXState.followStatusLabel = textLabel(statusCard, "STATUS  /  TIDAK MENGIKUTI", UDim2.new(0, 12, 0, 0), UDim2.new(1, -24, 1, 0), 10, "muted", Enum.Font.GothamBold); SXState.followStatusLabel.ZIndex = 534
		local targetCard = new("Frame", {Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = COLORS.card, BorderSizePixel = 0, LayoutOrder = 2, ZIndex = 533}, content); corner(targetCard, 7); stroke(targetCard, "borderSoft", 1, 0.3)
		SXState.followTargetLabel = textLabel(targetCard, "TARGET  /  BELUM DIPILIH", UDim2.new(0, 12, 0, 0), UDim2.new(1, -24, 1, 0), 10, "text", Enum.Font.GothamBold); SXState.followTargetLabel.ZIndex = 534
		local function makeFollowSlider(order, titleText, minValue, maxValue, initialValue, valueCallback)
			local card = new("Frame", {Size = UDim2.new(1, 0, 0, 58), BackgroundColor3 = COLORS.card, BorderSizePixel = 0, LayoutOrder = order, ZIndex = 533}, content); corner(card, 7); stroke(card, "borderSoft", 1, 0.3)
			textLabel(card, titleText, UDim2.new(0, 12, 0, 6), UDim2.new(0.75, 0, 0, 18), 9, "muted", Enum.Font.GothamBold).ZIndex = 534
			local valueLabel = textLabel(card, _G.ALDYBEEE_SECTOR_X_FormatFollowValue(initialValue), UDim2.new(0.75, 0, 0, 6), UDim2.new(0.25, -12, 0, 18), 10, "text", Enum.Font.GothamBold, Enum.TextXAlignment.Right); valueLabel.ZIndex = 534
			local track = new("Frame", {Position = UDim2.new(0, 12, 0, 34), Size = UDim2.new(1, -24, 0, 8), BackgroundColor3 = COLORS.input, BorderSizePixel = 0, ZIndex = 534, Active = true}, card); corner(track, 6)
			local fill = new("Frame", {Size = UDim2.fromScale((initialValue - minValue) / (maxValue - minValue), 1), BackgroundColor3 = COLORS.accent, BorderSizePixel = 0, ZIndex = 535}, track); corner(fill, 6)
			local knob = new("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale((initialValue - minValue) / (maxValue - minValue), 0.5), Size = UDim2.fromOffset(14, 14), BackgroundColor3 = COLORS.text, BorderSizePixel = 0, ZIndex = 536}, track); corner(knob, 10)
			local function setSliderValue(value)
				value = math.clamp(math.floor(value * 10 + 0.5) / 10, minValue, maxValue)
				local norm = (value - minValue) / (maxValue - minValue); fill.Size = UDim2.fromScale(norm, 1); knob.Position = UDim2.fromScale(norm, 0.5); valueLabel.Text = _G.ALDYBEEE_SECTOR_X_FormatFollowValue(value); valueCallback(value)
			end
			local function setFromX(x) setSliderValue(minValue + (maxValue - minValue) * math.clamp((x - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)) end
			track.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then SXState.followSliderSetter = setFromX; setFromX(i.Position.X) end end)
			knob.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then SXState.followSliderSetter = setFromX; setFromX(i.Position.X) end end)
			return setSliderValue
		end
		local setH = makeFollowSlider(4, "TINGGI (KAKI ↔ KEPALA)", -2.5, 2.5, SXState.followHeightValue, function(v) SXState.followHeightValue = v end)
		local presetRow = new("Frame", {Size = UDim2.new(1, 0, 0, 32), BackgroundTransparency = 1, LayoutOrder = 5, ZIndex = 533}, content)
		new("UIListLayout", {FillDirection = Enum.FillDirection.Horizontal, HorizontalAlignment = Enum.HorizontalAlignment.Center, Padding = UDim.new(0, 6)}, presetRow)
		for _, p in ipairs({{"KAKI", -2.2}, {"TENGAH", 0}, {"KEPALA", 2.2}}) do
			local b = new("TextButton", {Size = UDim2.new(0.333, -4, 1, 0), BackgroundColor3 = COLORS.buttonBase, Text = p[1], TextColor3 = COLORS.text, TextSize = 10, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 534}, presetRow)
			corner(b, 7); stroke(b, "border", 1, 0.25); bindClick(b, function() SXState.followHeightValue = p[2]; setH(p[2]) end)
		end
		makeFollowSlider(6, "JARAK (+BELAKANG / -DEPAN)", -5, 5, SXState.followDistanceValue, function(v) SXState.followDistanceValue = v end)
		SXState.followFacingButton = new("TextButton", {Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = COLORS.buttonActive, Text = "", TextColor3 = COLORS.text, TextSize = 10, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = 7, ZIndex = 533}, content); corner(SXState.followFacingButton, 7); stroke(SXState.followFacingButton, "border", 1, 0.22)
		bindClick(SXState.followFacingButton, function() SXState.followFacingEnabled = not SXState.followFacingEnabled; _G.ALDYBEEE_SECTOR_X_UpdateFollowReadouts() end)
		local stopButton = new("TextButton", {Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = COLORS.buttonActive, Text = "STOP FOLLOW", TextColor3 = COLORS.text, TextSize = 11, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = 8, ZIndex = 533}, content); corner(stopButton, 7); stroke(stopButton, "border", 1, 0.2)
		bindClick(stopButton, function() SXState.stopPlayerFollow(false) end)
		SXState.followSearch = new("TextBox", {Size = UDim2.new(1, 0, 0, 32), BackgroundColor3 = COLORS.input, Text = "", PlaceholderText = "Cari pemain...", PlaceholderColor3 = COLORS.dim, TextColor3 = COLORS.text, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ClearTextOnFocus = false, Font = Enum.Font.GothamBold, BorderSizePixel = 0, LayoutOrder = 10, ZIndex = 533}, content); corner(SXState.followSearch, 7); stroke(SXState.followSearch, "borderSoft", 1, 0.25); new("UIPadding", {PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10)}, SXState.followSearch)
		SXState.followPlayerList = new("ScrollingFrame", {Size = UDim2.new(1, 0, 0, 180), BackgroundColor3 = COLORS.bg, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = COLORS.border, CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y, ClipsDescendants = true, Active = true, LayoutOrder = 11, ZIndex = 533}, content); corner(SXState.followPlayerList, 7); stroke(SXState.followPlayerList, "borderSoft", 1, 0.3)
		new("UIPadding", {PaddingTop = UDim.new(0, 5), PaddingBottom = UDim.new(0, 5), PaddingLeft = UDim.new(0, 5), PaddingRight = UDim.new(0, 5)}, SXState.followPlayerList)
		new("UIListLayout", {Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder}, SXState.followPlayerList)
		SXState.followPlayerEmpty = textLabel(SXState.followPlayerList, "TIDAK ADA PEMAIN LAIN.", UDim2.new(0, 0, 0, 0), UDim2.new(1, -6, 0, 38), 10, "muted", Enum.Font.GothamBold, Enum.TextXAlignment.Center); SXState.followPlayerEmpty.Name = "FollowPlayerEmpty"; SXState.followPlayerEmpty.ZIndex = 534
		SXState.followSearch:GetPropertyChangedSignal("Text"):Connect(SXState.renderFollowPlayerList)
		SXState.followInputConnection = UserInputService.InputChanged:Connect(function(i) if SXState.followOverlay.Visible and SXState.followSliderSetter and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then SXState.followSliderSetter(i.Position.X) end end)
		SXState.followEndedConnection = UserInputService.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then SXState.followSliderSetter = nil end end)
		SXState.followPlayersAddedConnection = Players.PlayerAdded:Connect(function() if SXState.followOverlay.Visible then task.defer(SXState.renderFollowPlayerList) end end)
		SXState.followPlayersRemovingConnection = Players.PlayerRemoving:Connect(function(p) if p == SXState.followTargetPlayer then SXState.stopPlayerFollow(false) end; if SXState.followOverlay.Visible then task.defer(SXState.renderFollowPlayerList) end end)
	end
	SXState.followOverlay.Visible = true; _G.ALDYBEEE_SECTOR_X_UpdateFollowReadouts(); SXState.renderFollowPlayerList()
end

-- PART CONTROLLER
SXState.partController.updateStatus = function(message) if SXState.partController.status and SXState.partController.status.Parent then SXState.partController.status.Text = message end end
SXState.partController.renderResults = function()
	local container = SXState.partController.resultsFrame
	if not container or not container.Parent then return end
	for _, child in ipairs(container:GetChildren()) do if child:IsA("GuiObject") then child:Destroy() end end
	local records = SXState.partController.scanResults
	local count = math.min(#records, SXState.partController.maxParts)
	for index = 1, count do
		local part = records[index]
		if part and part.Parent then
			local row = new("Frame", {Size = UDim2.new(1, -6, 0, 34), BackgroundColor3 = COLORS.card, BorderSizePixel = 0, LayoutOrder = index, ZIndex = 545}, container); corner(row, 6); stroke(row, "borderSoft", 1, 0.28)
			local nameLabel = textLabel(row, part.Name, UDim2.new(0, 10, 0, 0), UDim2.new(0.65, 0, 1, 0), 10, "text", Enum.Font.GothamBold); nameLabel.ZIndex = 546; nameLabel.TextTruncate = Enum.TextTruncate.AtEnd; nameLabel.TextWrapped = false
			local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
			local dist = root and math.floor((root.Position - part.Position).Magnitude + 0.5) or 0
			textLabel(row, tostring(dist) .. " STUDS", UDim2.new(0.68, 0, 0, 0), UDim2.new(0.32, -10, 1, 0), 9, "muted", Enum.Font.GothamBold, Enum.TextXAlignment.Right).ZIndex = 546
		end
	end
	if SXState.partController.count then SXState.partController.count.Text = "UNANCHORED FOUND: " .. tostring(#records) .. "  /  LISTED: " .. tostring(count) end
end
SXState.partController.scan = function()
	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then SXState.partController.scanResults = {}; SXState.partController.renderResults(); return end
	local ok, parts = pcall(function()
		local overlap = OverlapParams.new(); overlap.FilterType = Enum.RaycastFilterType.Exclude; overlap.RespectCanCollide = false
		local excluded = {}; for _, p in ipairs(Players:GetPlayers()) do if p.Character then table.insert(excluded, p.Character) end end
		overlap.FilterDescendantsInstances = excluded; overlap.MaxParts = math.clamp(SXState.partController.maxParts * 8, 100, 1600)
		return Workspace:GetPartBoundsInRadius(root.Position, SXState.partController.radius, overlap)
	end)
	if not ok or type(parts) ~= "table" then return end
	local found = {}
	for _, part in ipairs(parts) do
		if part:IsA("BasePart") and part.Parent and not part.Anchored and (not SXState.partController.ignoreLarge or math.max(part.Size.X, part.Size.Y, part.Size.Z) <= 60) then
			table.insert(found, part)
		end
	end
	table.sort(found, function(a, b) return (a.Position - root.Position).Magnitude < (b.Position - root.Position).Magnitude end)
	SXState.partController.scanResults = found; SXState.partController.renderResults(); SXState.partController.updateStatus("STATUS  /  SCAN COMPLETE")
end
SXState.partController.stopVisual = function()
	SXState.partController.visualActive = false
	if SXState.partController.visualConnection then SXState.partController.visualConnection:Disconnect(); SXState.partController.visualConnection = nil end
	for _, e in ipairs(SXState.partController.visualParts) do if e and e.Parent then e:Destroy() end end
	table.clear(SXState.partController.visualParts)
	if SXState.partController.visualButton then SXState.partController.visualButton.Text = "START VISUAL"; SXState.partController.visualButton.BackgroundColor3 = COLORS.buttonBase end
end
SXState.partController.startVisual = function()
	if SXState.partController.visualActive then SXState.partController.stopVisual(); return end
	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then return end
	SXState.partController.stopVisual()
	for i = 1, 18 do
		local orb = Instance.new("Part"); orb.Name = "ALDY_SECTOR_X_LOCAL_VORTEX"; orb.Shape = Enum.PartType.Ball; orb.Size = Vector3.new(0.34, 0.34, 0.34)
		orb.Material = Enum.Material.Neon; orb.Color = i % 3 == 0 and Color3.fromRGB(165, 168, 174) or Color3.fromRGB(235, 237, 241)
		orb.Transparency = 0.15; orb.Anchored = true; orb.CanCollide = false; orb.CanTouch = false; orb.CanQuery = false; orb.CastShadow = false; orb.Parent = Workspace
		table.insert(SXState.partController.visualParts, orb)
	end
	SXState.partController.visualActive = true; SXState.partController.elapsed = 0
	if SXState.partController.visualButton then SXState.partController.visualButton.Text = "STOP VISUAL"; SXState.partController.visualButton.BackgroundColor3 = COLORS.buttonActive end
	SXState.partController.visualConnection = RunService.RenderStepped:Connect(function(dt)
		if not alive or not SXState.partController.visualActive then return end
		local cr = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
		if not cr then SXState.partController.stopVisual(); return end
		SXState.partController.elapsed += dt * SXState.partController.speed
		local total = #SXState.partController.visualParts
		for i, orb in ipairs(SXState.partController.visualParts) do
			if orb and orb.Parent then
				local phase = (i - 1) / math.max(total, 1) * math.pi * 2
				local angle = SXState.partController.elapsed + phase * 2
				local level = (i - 1) / math.max(total - 1, 1)
				local radius, height = 0.85 + level * 1.45, -2.7 + level * 5.4
				if SXState.partController.mode == "RING" then radius, height = 2.8, 0.6
				elseif SXState.partController.mode == "ORBIT" then radius, height = 2.5, math.sin(angle * 0.75) * 2.0 end
				orb.CFrame = CFrame.new(cr.Position + Vector3.new(math.cos(angle) * radius, height, math.sin(angle) * radius))
			end
		end
	end)
end
SXState.partController.open = function()
	if not SXState.partController.overlay then
		SXState.partController.overlay = new("Frame", {Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.fromRGB(0, 0, 0), BackgroundTransparency = 0.45, BorderSizePixel = 0, Visible = false, ZIndex = 550, Active = true}, ScreenGui)
		SXState.partController.panel = new("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromScale(isSmall and 0.94 or 0.48, isSmall and 0.86 or 0.74), BackgroundColor3 = COLORS.panel, BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 551, Active = true}, SXState.partController.overlay)
		corner(SXState.partController.panel, 10); stroke(SXState.partController.panel, "border", 1.2, 0.15)
		local top = new("Frame", {Size = UDim2.new(1, 0, 0, 50), BackgroundColor3 = COLORS.header, BorderSizePixel = 0, ZIndex = 552}, SXState.partController.panel)
		textLabel(top, "PART CONTROLLER", UDim2.new(0, 16, 0, 8), UDim2.new(1, -60, 0, 20), 14, "text", Enum.Font.GothamBold).ZIndex = 553
		textLabel(top, "READ-ONLY SCAN  •  LOCAL VORTEX VISUAL", UDim2.new(0, 16, 0, 28), UDim2.new(1, -60, 0, 14), 9, "muted", Enum.Font.GothamBold).ZIndex = 553
		local close = new("TextButton", {AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0), Size = UDim2.fromOffset(30, 30), BackgroundColor3 = COLORS.buttonBase, Text = "×", TextColor3 = COLORS.text, TextSize = 16, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 554}, top)
		corner(close, 7); stroke(close, "borderSoft", 1, 0.25); bindClick(close, function() SXState.partController.overlay.Visible = false; SXState.partController.stopVisual() end)
		local content = new("ScrollingFrame", {Position = UDim2.new(0, 12, 0, 58), Size = UDim2.new(1, -24, 1, -68), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = COLORS.border, CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y, Active = true, ClipsDescendants = true, ZIndex = 552}, SXState.partController.panel)
		new("UIPadding", {PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 8), PaddingRight = UDim.new(0, 4)}, content)
		new("UIListLayout", {Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder}, content)
		local statusCard = new("Frame", {Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = COLORS.card, BorderSizePixel = 0, LayoutOrder = 1, ZIndex = 553}, content); corner(statusCard, 7); stroke(statusCard, "borderSoft", 1, 0.28)
		SXState.partController.status = textLabel(statusCard, "STATUS  /  READY", UDim2.new(0, 12, 0, 0), UDim2.new(1, -24, 1, 0), 10, "muted", Enum.Font.GothamBold); SXState.partController.status.ZIndex = 554
		local countCard = new("Frame", {Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = COLORS.card, BorderSizePixel = 0, LayoutOrder = 2, ZIndex = 553}, content); corner(countCard, 7); stroke(countCard, "borderSoft", 1, 0.28)
		SXState.partController.count = textLabel(countCard, "UNANCHORED FOUND: 0", UDim2.new(0, 12, 0, 0), UDim2.new(1, -24, 1, 0), 10, "text", Enum.Font.GothamBold); SXState.partController.count.ZIndex = 554
		local function makeBtn(order, txt, cb)
			local b = new("TextButton", {Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = COLORS.buttonBase, Text = txt, TextColor3 = COLORS.text, TextSize = 10, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = order, ZIndex = 553}, content)
			corner(b, 7); stroke(b, "borderSoft", 1, 0.25); addStaticButtonSheen(b); bindClick(b, cb); return b
		end
		makeBtn(6, "SCAN UNANCHORED PARTS", function() SXState.partController.scan() end)
		SXState.partController.modeButton = makeBtn(7, "MODE  /  TORNADO", function()
			local modes = {"TORNADO", "RING", "ORBIT"}
			local idx = 1; for i, m in ipairs(modes) do if m == SXState.partController.mode then idx = i; break end end
			SXState.partController.mode = modes[idx % #modes + 1]; SXState.partController.modeButton.Text = "MODE  /  " .. SXState.partController.mode
		end)
		SXState.partController.visualButton = makeBtn(10, "START VISUAL", function() if SXState.partController.visualActive then SXState.partController.stopVisual() else SXState.partController.startVisual() end end)
		SXState.partController.resultsFrame = new("ScrollingFrame", {Size = UDim2.new(1, 0, 0, 160), BackgroundColor3 = COLORS.bg, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = COLORS.border, CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y, Active = true, LayoutOrder = 12, ZIndex = 553}, content)
		corner(SXState.partController.resultsFrame, 7); stroke(SXState.partController.resultsFrame, "borderSoft", 1, 0.25)
		new("UIPadding", {PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 4), PaddingLeft = UDim.new(0, 4), PaddingRight = UDim.new(0, 4)}, SXState.partController.resultsFrame)
		new("UIListLayout", {Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder}, SXState.partController.resultsFrame)
	end
	SXState.partController.overlay.Visible = true; SXState.partController.scan()
end

-- PAGE ENTRIES
_G.ALDYBEEE_SECTOR_X_PageEntries = function(tabName)
	if tabName == "HOME" then
		return {
			{title = "WELCOME BACK, " .. string.upper(LocalPlayer.DisplayName), description = "ALDYBEEE SECTOR X siap digunakan. Tekan Q untuk buka/tutup menu.", buttonText = "READY", callback = function() notify("ALDYBEEE SECTOR X siap digunakan.", "success") end},
			{title = "PLAYER PROFILE", description = "DISPLAY NAME: " .. LocalPlayer.DisplayName .. "  •  USERNAME: @" .. LocalPlayer.Name, buttonText = "DETAIL", callback = function() notify("USER ID: " .. tostring(LocalPlayer.UserId)) end},
			{title = "CURRENT EXPERIENCE", description = "PLACE ID: " .. tostring(game.PlaceId), buttonText = "COPY ID", callback = function() local c = copyText(tostring(game.PlaceId)); notify(c and "PLACE ID disalin." or ("PLACE ID: " .. tostring(game.PlaceId)), c and "success" or nil) end},
			{title = "OPEN EXECUTION", description = "Buka kontrol FLY, ESP, X-RAY, DEX EXPLORER, dan SECURITY AUDIT.", buttonText = "OPEN", callback = function() currentTab = "EXE"; updateNavSelection(); renderPage("EXE") end},
		}
	elseif tabName == "EXE" then
		return {
			{title = "PLAYER ESP / TRACER", description = (SXState.espEnabled and "STATUS: ACTIVE" or "STATUS: OFF") .. "  •  HOTKEY: F  •  Garis tali & info jarak (studs) ke semua pemain.", buttonText = SXState.espEnabled and "DISABLE" or "ENABLE", callback = function() SXState.togglePlayerESP() end},
			{title = "DEX EXPLORER", description = "Sidebar kanan Explorer & Properties (Tree View) untuk seluruh service & file lokal.", buttonText = "OPEN DEX", callback = function() openDexExplorer() end},
			{title = "TEXTCHATSERVICE SECURITY AUDIT", description = "Scan apakah map memakai TextChatService dengan benar atau masih memakai Legacy / Custom Chat Remote.", buttonText = "RUN AUDIT", callback = function() openChatSecScanner() end},
			{title = "OWNER / ADMIN SCANNER", description = "Scan seluruh pemain di server untuk mendeteksi Game Owner, Group Owner/Staff, Team, atau Attribute Admin.", buttonText = "SCAN SERVER", callback = function() scanServerAdmins() end},
			{title = "X-RAY VISION", description = (SXState.xrayEnabled and "STATUS: ACTIVE" or "STATUS: OFF") .. "  •  Lihat tembus tembok & tampilkan benda invisible (Transparency 1).", buttonText = SXState.xrayEnabled and "DISABLE" or "ENABLE", callback = function() SXState.toggleXRay() end},
			{title = "FLY CONTROL", description = (SXState.flyActive and "STATUS: ACTIVE" or "STATUS: OFF") .. "  •  HOTKEY: E  •  WASD/Joystick, Space/Ctrl, Shift Boost.", buttonText = SXState.flyActive and "STOP" or "START", callback = function() requestFlyToggle(); task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end) end},
			{title = "FLY SPEED", description = "CURRENT: " .. tostring(SXState.flySpeed) .. "  •  BOOST: " .. tostring(SXState.flyBoostSpeed) .. "  •  HOTKEY: ↑ NAIK / ↓ TURUN", buttonText = "NEXT", callback = function()
				local speeds = {35, 55, 70, 85, 110, 150}
				local index = 1; for i, v in ipairs(speeds) do if v == SXState.flySpeed then index = i; break end end
				SXState.flySpeed = speeds[index % #speeds + 1]; SXState.flyBoostSpeed = math.floor(SXState.flySpeed * 1.65)
				notify("FLY SPEED: " .. tostring(SXState.flySpeed), "success"); renderPage("EXE")
			end},
			{title = "WALK SPEED", description = (SXState.walkSpeedEnabled and "STATUS: ACTIVE" or "STATUS: OFF") .. "  •  VALUE: " .. tostring(SXState.walkSpeedValue) .. "  •  HOTKEY: R", buttonText = SXState.walkSpeedEnabled and "DISABLE" or "ENABLE", callback = function() toggleWalkSpeed(); task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end) end},
			{title = "SPEED PRESET", description = "CURRENT: " .. tostring(SXState.walkSpeedValue) .. "  •  PRESETS UP TO 1000", buttonText = "NEXT", callback = function() cycleWalkSpeed(); task.defer(function() if alive and currentTab == "EXE" then renderPage("EXE") end end) end},
			{title = "RESET SPEED", description = "Kembalikan WalkSpeed ke nilai awal karakter.", buttonText = "RESET", callback = function() SXState.resetWalkSpeed(false); renderPage("EXE") end},
			{title = "CARRY / FOLLOW PLAYER", description = "Pilih target pemain di server, atur posisi kaki, tengah, kepala, dan jarak.", buttonText = SXState.followTargetPlayer and "FOLLOWING" or "OPEN FOLLOW", callback = function() SXState.openPlayerFollow() end},
			{title = "REMOTE EVENT VIEWER", description = "Read-only scan untuk semua RemoteEvent yang tereplikasi ke client.", buttonText = "SCAN REMOTES", callback = function() openRemoteViewer() end},
			{title = "PART CONTROLLER / LOCAL VISUAL", description = "Read-only scan unanchored parts dan efek tornado visual di sekitar avatar.", buttonText = "OPEN PANEL", callback = function() SXState.partController.open() end},
			{title = serverSyncEnabled and "SERVER BUILDER" or "LOCAL BUILDER", description = serverSyncEnabled and "Server validation aktif untuk editor di map ini." or "Local editor only (HOTKEY: T).", buttonText = SXState.buildModeEnabled and "ACTIVE" or "OPEN BUILDER", callback = function() SXState.toggleLocalBuilder() end},
		}
	elseif tabName == "SETTINGS" then
		return {
			{title = "UI SIZE 85%", description = "Ukuran jendela lebih ringkas.", buttonText = "APPLY", callback = function() setWindowSize(0.85); notify("UI SIZE: 85%.", "success") end},
			{title = "UI SIZE 100%", description = "Ukuran jendela standar.", buttonText = "APPLY", callback = function() setWindowSize(1.0); notify("UI SIZE: 100%.", "success") end},
			{title = "UI SIZE 115%", description = "Ukuran jendela lebih besar.", buttonText = "APPLY", callback = function() setWindowSize(1.15); notify("UI SIZE: 115%.", "success") end},
			{title = "ANIMATIONS", description = "Aktifkan atau matikan animasi stroke berjalan & hover menu.", buttonText = animationEnabled and "ON" or "OFF", callback = function() animationEnabled = not animationEnabled; renderPage("SETTINGS"); notify("ANIMATIONS: " .. (animationEnabled and "ON" or "OFF")) end},
			{title = "NOTIFICATIONS", description = "Tampilkan atau sembunyikan pesan notifikasi status.", buttonText = notificationsEnabled and "ON" or "OFF", callback = function() notificationsEnabled = not notificationsEnabled; renderPage("SETTINGS"); if notificationsEnabled then notify("NOTIFICATIONS ENABLED.", "success") end end},
			{title = "RESET WINDOW", description = "Kembalikan ukuran default dan posisi tengah layar.", buttonText = "RESET", callback = function() setWindowSize(1); notify("WINDOW LAYOUT RESET.", "success") end},
			{title = "HIDE MENU", description = "Sembunyikan jendela. Tekan Q untuk membuka kembali.", buttonText = "HIDE", callback = function() setWindowVisible(false) end},
		}
	end
	return {}
end

renderPage = function(tabName)
	if not alive then return end
	local meta; for _, item in ipairs(NAV) do if item.name == tabName then meta = item; break end end
	if not meta then return end
	pageTitle.Text = meta.title; pageSubtitle.Text = meta.subtitle; clearContent()
	local entries = _G.ALDYBEEE_SECTOR_X_PageEntries(tabName)
	local query = string.lower(searchBox.Text or "")
	local count = 0
	for _, entry in ipairs(entries) do
		if query == "" or string.find(string.lower((entry.title or "") .. " " .. (entry.description or "")), query, 1, true) then
			count += 1; makeCard(entry, count)
		end
	end
	if tabName == "EXE" and (query == "" or string.find("custom walk speed", query, 1, true) or string.find("walk speed", query, 1, true) or query == "speed") then
		local speedCard = new("Frame", {Name = "CustomWalkSpeedCard", Size = UDim2.new(1, 0, 0, 90), BackgroundColor3 = COLORS.card, BackgroundTransparency = 0.08, BorderSizePixel = 0, LayoutOrder = count + 1, ZIndex = 7}, contentScroll)
		corner(speedCard, 9); stroke(speedCard, "borderSoft", 1, 0.25)
		textLabel(speedCard, "CUSTOM WALK SPEED", UDim2.new(0, 14, 0, 10), UDim2.new(1, -28, 0, 18), 12, "text", Enum.Font.GothamBold).ZIndex = 8
		local speedInfo = textLabel(speedCard, "CURRENT: " .. tostring(SXState.walkSpeedValue) .. "  •  R TOGGLE  •  MAX 1000", UDim2.new(0, 14, 0, 29), UDim2.new(1, -28, 0, 15), 10, "muted", Enum.Font.GothamBold); speedInfo.ZIndex = 8; speedInfo.TextWrapped = false
		local speedInput = new("TextBox", {Position = UDim2.new(0, 14, 0, 50), Size = UDim2.new(1, -138, 0, 30), BackgroundColor3 = COLORS.input, Text = "", PlaceholderText = "SET SPEED (1-1000)", PlaceholderColor3 = COLORS.dim, TextColor3 = COLORS.text, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ClearTextOnFocus = false, Font = Enum.Font.GothamBold, BorderSizePixel = 0, ZIndex = 8}, speedCard)
		corner(speedInput, 7); stroke(speedInput, "borderSoft", 1, 0.25); new("UIPadding", {PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 8)}, speedInput)
		local speedApply = new("TextButton", {AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -12, 0, 50), Size = UDim2.fromOffset(108, 30), BackgroundColor3 = COLORS.buttonActive, Text = "APPLY", TextColor3 = COLORS.text, TextSize = 11, Font = Enum.Font.GothamBold, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 8}, speedCard)
		corner(speedApply, 7); stroke(speedApply, "border", 1, 0.2); addStaticButtonSheen(speedApply)
		local function applyCustom()
			local parsed = tonumber(speedInput.Text)
			if not parsed or parsed ~= parsed then notify("MASUKKAN ANGKA 1-1000.", "error"); return end
			SXState.walkSpeedValue = math.clamp(math.floor(parsed + 0.5), 1, 1000)
			speedInput.Text = tostring(SXState.walkSpeedValue); speedInfo.Text = "CURRENT: " .. tostring(SXState.walkSpeedValue) .. "  •  R TOGGLE  •  MAX 1000"
			if SXState.walkSpeedEnabled then applyWalkSpeed(true) end
			notify("WALK SPEED VALUE: " .. tostring(SXState.walkSpeedValue), "success")
		end
		bindClick(speedApply, applyCustom)
		speedInput.FocusLost:Connect(function(enter) if enter then applyCustom() end end)
	end
	if count == 0 and not (tabName == "EXE" and (query == "speed" or string.find("custom walk speed", query, 1, true))) then
		local empty = new("Frame", {Size = UDim2.new(1, 0, 0, 66), BackgroundColor3 = COLORS.card, BackgroundTransparency = 0.08, BorderSizePixel = 0, LayoutOrder = 1, ZIndex = 7}, contentScroll)
		corner(empty, 8); textLabel(empty, "Tidak ada fitur yang cocok dengan pencarian.", UDim2.fromScale(0.05, 0.1), UDim2.fromScale(0.90, 0.8), 11, "muted", Enum.Font.GothamBold, Enum.TextXAlignment.Center).ZIndex = 8
	end
	contentScroll.CanvasPosition = Vector2.new(0, 0)
	task.defer(function() RunService.Heartbeat:Wait(); if alive and contentScroll and contentScroll.Parent then updateContentCanvas() end end)
end

searchBox:GetPropertyChangedSignal("Text"):Connect(function() renderPage(currentTab) end)

-- DRAG, RESIZE & HOTKEYS
_G.ALDYBEEE_SECTOR_X_InputIsPress = function(input) return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch end
headerDragArea.InputBegan:Connect(function(input) if minimized or windowHidden or busy or not _G.ALDYBEEE_SECTOR_X_InputIsPress(input) then return end; windowDragging = true; dragInput = input.UserInputType == Enum.UserInputType.Touch and input or nil; dragStart = input.Position; dragStartPosition = savedPosition end)
resizeHandle.InputBegan:Connect(function(input) if minimized or windowHidden or busy or not _G.ALDYBEEE_SECTOR_X_InputIsPress(input) then return end; windowResizing = true; resizeInput = input.UserInputType == Enum.UserInputType.Touch and input or nil; resizeStart = input.Position; resizeStartSize = mainWindow.Size end)
floatingButton.InputBegan:Connect(function(input) if not minimized or not _G.ALDYBEEE_SECTOR_X_InputIsPress(input) then return end; bubbleDragging = true; bubbleMoved = false; bubbleInput = input.UserInputType == Enum.UserInputType.Touch and input or nil; bubbleStart = input.Position; bubbleStartPosition = floatingButton.Position end)

UserInputService.InputChanged:Connect(function(input)
	if not alive then return end
	if SXState.buildModeEnabled and input.UserInputType == Enum.UserInputType.MouseWheel then SXState.freecamMoveSpeed = math.clamp(SXState.freecamMoveSpeed + input.Position.Z * 4, 8, 180); updateBuilderStatus() end
	local isMouseMove = input.UserInputType == Enum.UserInputType.MouseMovement
	local isTrackedTouch = (dragInput and input == dragInput) or (resizeInput and input == resizeInput) or (bubbleInput and input == bubbleInput)
	if not isMouseMove and not isTrackedTouch then return end
	local cam = Workspace.CurrentCamera; local vp = cam and cam.ViewportSize or Vector2.new(1280, 720)
	if windowDragging and dragStart and (isMouseMove or input == dragInput) then
		local dx, dy = (input.Position.X - dragStart.X) / math.max(vp.X, 1), (input.Position.Y - dragStart.Y) / math.max(vp.Y, 1)
		mainWindow.Position = UDim2.fromScale(math.clamp(dragStartPosition.X.Scale + dx, 0, math.max(0, 1 - mainWindow.Size.X.Scale)), math.clamp(dragStartPosition.Y.Scale + dy, 0, math.max(0, 1 - mainWindow.Size.Y.Scale)))
		savedPosition = mainWindow.Position
	elseif windowResizing and resizeStart and (isMouseMove or input == resizeInput) then
		local dx, dy = (input.Position.X - resizeStart.X) / math.max(vp.X, 1), (input.Position.Y - resizeStart.Y) / math.max(vp.Y, 1)
		mainWindow.Size = UDim2.fromScale(math.clamp(resizeStartSize.X.Scale + dx, isSmall and 0.76 or 0.40, math.clamp(1 - mainWindow.Position.X.Scale - 0.015, 0.35, 0.95)), math.clamp(resizeStartSize.Y.Scale + dy, isSmall and 0.56 or 0.44, math.clamp(1 - mainWindow.Position.Y.Scale - 0.015, 0.35, 0.95)))
		savedSize = mainWindow.Size
	elseif bubbleDragging and bubbleStart and (isMouseMove or input == bubbleInput) then
		local dx, dy = (input.Position.X - bubbleStart.X) / math.max(vp.X, 1), (input.Position.Y - bubbleStart.Y) / math.max(vp.Y, 1)
		if math.abs(input.Position.X - bubbleStart.X) + math.abs(input.Position.Y - bubbleStart.Y) > 7 then bubbleMoved = true end
		floatingButton.Position = UDim2.fromScale(math.clamp(bubbleStartPosition.X.Scale + dx, 0.035, 0.965), math.clamp(bubbleStartPosition.Y.Scale + dy, 0.05, 0.95))
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 and SXState.buildModeEnabled and SXState.buildHandleDragging then finishBuildHandleDrag() end
	if not _G.ALDYBEEE_SECTOR_X_InputIsPress(input) then return end
	windowDragging = false; dragInput = nil; dragStart = nil; dragStartPosition = nil
	windowResizing = false; resizeInput = nil; resizeStart = nil; resizeStartSize = nil
	if bubbleDragging then bubbleDragging = false; bubbleInput = nil; bubbleStart = nil; bubbleStartPosition = nil; if bubbleMoved then task.delay(0.18, function() bubbleMoved = false end) end end
end)

_G.ALDYBEEE_SECTOR_X_PointerOverHub = function(x, y)
	local ok, objects = pcall(function() return PlayerGui:GetGuiObjectsAtPosition(x, y) end)
	if not ok then return false end
	for _, o in ipairs(objects) do
		if o:IsA("GuiObject") and o.Visible then
			if o:IsDescendantOf(mainWindow) or o:IsDescendantOf(SXState.builderToolbar) or (SXState.remoteViewerOverlay and o:IsDescendantOf(SXState.remoteViewerOverlay)) or (SXState.dexOverlay and o:IsDescendantOf(SXState.dexOverlay)) or (SXState.chatSecOverlay and o:IsDescendantOf(SXState.chatSecOverlay)) or (SXState.followOverlay and o:IsDescendantOf(SXState.followOverlay)) or (SXState.partController.overlay and o:IsDescendantOf(SXState.partController.overlay)) or o == floatingButton or o == reopenButton then return true end
			if o.Active or o:IsA("TextButton") or o:IsA("ImageButton") or o:IsA("TextBox") then return true end
		end
	end
	return false
end

UserInputService.InputBegan:Connect(function(input, processed)
	if input.UserInputType == Enum.UserInputType.MouseButton2 and SXState.buildModeEnabled then SXState.freecamRightMouseDown = true; UserInputService.MouseBehavior = Enum.MouseBehavior.LockCurrentPosition; UserInputService.MouseIconEnabled = false; return end
	if SXState.buildModeEnabled and input.UserInputType == Enum.UserInputType.MouseButton1 then
		local mp = UserInputService:GetMouseLocation()
		if not _G.ALDYBEEE_SECTOR_X_PointerOverHub(mp.X, mp.Y) then selectBuildPartFromMouse() end
		return
	end
	if UserInputService:GetFocusedTextBox() then return end
	if input.KeyCode == Enum.KeyCode.Escape then
		if SXState.dexOverlay and SXState.dexOverlay.Visible then closeDexExplorer(); return end
		if SXState.chatSecOverlay and SXState.chatSecOverlay.Visible then closeChatSecScanner(); return end
		if SXState.followOverlay and SXState.followOverlay.Visible then SXState.closePlayerFollow(); return end
		if SXState.remoteViewerOverlay and SXState.remoteViewerOverlay.Visible then closeRemoteViewer(); return end
		if SXState.partController.overlay and SXState.partController.overlay.Visible then SXState.partController.overlay.Visible = false; SXState.partController.stopVisual(); return end
	end
	if SXState.buildModeEnabled then
		local ctrl = UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.RightControl)
		if ctrl and input.KeyCode == Enum.KeyCode.D then duplicateSelectedPart(); return
		elseif ctrl and input.KeyCode == Enum.KeyCode.Z then undoBuildAction(); return
		elseif ctrl and input.KeyCode == Enum.KeyCode.Y then redoBuildAction(); return
		elseif input.KeyCode == Enum.KeyCode.T or input.KeyCode == Enum.KeyCode.Escape then SXState.toggleLocalBuilder(); return
		elseif input.KeyCode == Enum.KeyCode.One then setBuildMode("MOVE"); return
		elseif input.KeyCode == Enum.KeyCode.Two then setBuildMode("ROTATE"); return
		elseif input.KeyCode == Enum.KeyCode.Three then setBuildMode("RESIZE"); return
		elseif input.KeyCode == Enum.KeyCode.X or input.KeyCode == Enum.KeyCode.Y or input.KeyCode == Enum.KeyCode.Z then setBuildAxis(input.KeyCode.Name); return
		elseif input.KeyCode == Enum.KeyCode.J or input.KeyCode == Enum.KeyCode.Left then transformSelectedPart(-1); return
		elseif input.KeyCode == Enum.KeyCode.K or input.KeyCode == Enum.KeyCode.Right then transformSelectedPart(1); return
		elseif input.KeyCode == Enum.KeyCode.Delete or input.KeyCode == Enum.KeyCode.Backspace then deleteSelectedPart(); return
		elseif input.KeyCode == Enum.KeyCode.Equals or input.KeyCode == Enum.KeyCode.KeypadPlus then cycleBuildStep(); return end
		return
	end
	if processed then return end
	if input.KeyCode == Enum.KeyCode.R then toggleWalkSpeed(); return end
	if input.KeyCode == Enum.KeyCode.T then SXState.toggleLocalBuilder(); return end
	if input.KeyCode == Enum.KeyCode.Q or input.KeyCode == Enum.KeyCode.RightControl then toggleMenu(); return end
	if input.KeyCode == Enum.KeyCode.E then requestFlyToggle(); return end
	if input.KeyCode == Enum.KeyCode.F then if SXState.togglePlayerESP then SXState.togglePlayerESP() end; return end
	if input.KeyCode == Enum.KeyCode.Up then adjustFlySpeed(10); return end
	if input.KeyCode == Enum.KeyCode.Down then adjustFlySpeed(-10); return end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		SXState.freecamRightMouseDown = false
		if SXState.buildModeEnabled then UserInputService.MouseBehavior = Enum.MouseBehavior.Default; UserInputService.MouseIconEnabled = true end
	end
end)

_G.ALDYBEEE_SECTOR_X_UpdateResponsive = function()
	local cam = Workspace.CurrentCamera
	if not cam then return end
	isSmall = cam.ViewportSize.X < 760
	if isSmall and not minimized and not windowHidden then
		local w = math.min(0.94, math.max(0.84, mainWindow.Size.X.Scale))
		local h = math.min(0.78, math.max(0.62, mainWindow.Size.Y.Scale))
		mainWindow.Size = UDim2.fromScale(w, h); mainWindow.Position = UDim2.fromScale((1 - w) / 2, (1 - h) / 2)
		savedSize = mainWindow.Size; savedPosition = mainWindow.Position
	end
end
if Workspace.CurrentCamera then Workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(_G.ALDYBEEE_SECTOR_X_UpdateResponsive) end

currentTab = "HOME"; updateNavSelection(); renderPage("HOME")

task.spawn(function()
	for p = 0, 100, 10 do
		if not alive then return end
		playTween(loadFill, 0.06, {Size = UDim2.fromScale(p / 100, 1)})
		task.wait(0.02)
	end
	task.wait(0.08)
	if loading and loading.Parent then
		playTween(loading, 0.18, {BackgroundTransparency = 1}); playTween(loadingCard, 0.18, {BackgroundTransparency = 1})
		task.wait(0.20); loading:Destroy()
	end
	if not alive then return end
	mainWindow.Visible = true; windowTransitioning = true; mainWindow.GroupTransparency = 1
	mainWindow.Size = UDim2.fromScale(savedSize.X.Scale * 0.96, savedSize.Y.Scale * 0.96)
	mainWindow.Position = UDim2.fromScale(savedPosition.X.Scale, math.clamp(savedPosition.Y.Scale + 0.05, 0, 1 - savedSize.Y.Scale))
	if animationEnabled then
		local startupTween = playTween(mainWindow, 0.38, {Size = savedSize, Position = savedPosition, GroupTransparency = 0}, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
		if startupTween then startupTween.Completed:Connect(function() if alive then windowTransitioning = false end end) else windowTransitioning = false end
	else mainWindow.Size = savedSize; mainWindow.Position = savedPosition; mainWindow.GroupTransparency = 0; windowTransitioning = false end
	notify("ALDYBEEE SECTOR X siap.", "success")
end)
