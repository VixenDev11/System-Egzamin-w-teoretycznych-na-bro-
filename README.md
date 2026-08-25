local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

--------------------------------------------------------------------------------
-- BAZA PYTAŃ (BROŃ KRÓTKA & BROŃ DŁUGA)
--------------------------------------------------------------------------------
local BAZA_PYTAN = {
	Krotka = {
		{q = "Co oznacza litera 'B' w podstawowej zasadzie bezpieczeństwa BLOS?", a = {"Broń – każdą broń traktuj jak załadowaną", "Bezpiecznik – zawsze sprawdzaj go pierwszy", "Brak obaw – broń nie strzela sama"}, correct = 1},
		{q = "Co oznacza litera 'L' w zasadzie BLOS?", a = {"Ładuj broń szybko", "Lufa – kieruj ją zawsze w stronę bezpieczną", "Lekki nacisk na język spustowy"}, correct = 2},
		{q = "Co oznacza litera 'O' w zasadzie BLOS?", a = {"Odbezpiecz przed dobyciem", "Obserwuj cel i jego otoczenie", "Ochrona słuchu jest opcjonalna"}, correct = 2},
		{q = "Co oznacza litera 'S' w zasadzie BLOS?", a = {"Spust – palec na spuście trzymaj zawsze", "Sprawdzaj broń co godzinę", "Spust – palec poza spustem do momentu strzału"}, correct = 3},
		{q = "Jaka jest standardowa amunicja stosowana w pistoletach Policji (np. Glock 17)?", a = {"7.62 x 39 mm", "9 x 19 mm Parabellum", ".45 ACP"}, correct = 2},
		{q = "Gdzie powinien znajdować się palec wskazujący podczas dobywania broni z kabury?", a = {"Na języku spustowym", "Wewnątrz pałąka spustowego", "Wzdłuż zamka / szkieletu broni"}, correct = 3},
		{q = "Jaka jest pierwsza czynność przy rozkładaniu pistoletu do czyszczenia?", a = {"Wciągnięcie zamka", "Wypięcie magazynka i sprawdzenie komory", "Naciśnięcie spustu"}, correct = 2},
		{q = "Czy przed użyciem broni palnej policjant ma obowiązek wydać okrzyk ostrzegawczy?", a = {"Tak: 'POLICJA!' oraz 'STÓJ BO BĘDĘ STRZELAĆ!'", "Nie, nie ma takiego obowiązku", "Tak, wystarczy krzyknąć 'STÓJ!'"}, correct = 1},
		{q = "W jakim kierunku NIE wolno oddawać strzału ostrzegawczego?", a = {"W kierunku kulochwytu", "W stronę twardego podłoża lub ludzi", "W powietrze pod kątem bezpiecznym"}, correct = 2},
		{q = "Co osłania język spustowy przed przypadkowym naciśnięciem?", a = {"Zamek broni", "Pałąk (osłona spustu)", "Iglica"}, correct = 2},
		{q = "Co należy zrobić w przypadku niewypału na strzelnicy?", a = {"Od razu rozebrać broń", "Odczekać min. 5-10 s z lufą skierowaną w kulochwyt", "Wyjąć magazynek i zajrzeć w lufę"}, correct = 2},
		{q = "Jak nazywa się mechanizm spustowy z samonapinaniem?", a = {"Single Action (SA)", "Double Action (DA)", "Safe Action"}, correct = 2},
		{q = "Jakie są podstawowe mechaniczne przyrządy celownicze w pistoletach?", a = {"Muszka i szczerbinka", "Kolimator i celownik optyczny", "Laser i szczerbinka"}, correct = 1},
		{q = "Gdzie wyrzucana jest łuska po oddaniu strzału z pistoletu samopowtarzalnego?", a = {"Do magazynka", "Przez okno wyrzutowe w zamku", "Zostaje w komorze nabojowej"}, correct = 2},
		{q = "Stan noszenia broni 'z podłączonym magazynkiem, bez naboju w komorze' to:", a = {"Stan załadowany", "Stan częściowo załadowany / zabezpieczony", "Stan odbezpieczony"}, correct = 2},
		{q = "Do czego służy przycisk zatrzasku magazynka?", a = {"Przeładowuje broń", "Zwalnia magazynek z chwytu", "Zabezpiecza spust"}, correct = 2},
		{q = "Czy wolno przenosić broń palną w kaburze bez zapiętych zabezpieczeń?", a = {"Tak, w każdej sytuacji", "Nie, broń musi być należycie zabezpieczona", "Zależy od pogody"}, correct = 2},
		{q = "Kiedy policjant może odstąpić od strzału ostrzegawczego?", a = {"Gdy zwłoka grozi bezpośrednim zamachem na życie", "Gdy skończyła mu się amunicja", "Gdy kierowca driftuje"}, correct = 1},
		{q = "Co to jest strzał przypadkowy?", a = {"Strzał oddany do celu bez celowania", "Strzał wynikający z błędu obsługi lub awarii", "Strzał ostrzegawczy w powietrze"}, correct = 2},
		{q = "Jaka jest maksymalna liczba punktów do uzyskania w tym egzaminie?", a = {"15 punktów", "20 punktów", "100 punktów"}, correct = 2}
	},
	Dluga = {
		{q = "Jaka amunicja zasila pistolety maszynowe (np. PM-98 Glauberyt)?", a = {"5.56 x 45 mm NATO", "9 x 19 mm Parabellum", "12/70 Szrut"}, correct = 2},
		{q = "Do czego służy przełącznik rodzaju ognia w broni automatycznej?", a = {"Zmienia celownik", "Przełącza między ogniem pojedynczym, ciągłym a bezpiecznikiem", "Zwalnia magazynek"}, correct = 2},
		{q = "Jaka jest główna rola pasa nośnego przy broni długiej?", a = {"Ozdoba munduru", "Zabezpieczenie przed upadkiem i odciążenie strzelca", "Szybsze przeładowanie"}, correct = 2},
		{q = "Gdzie opiera się stopkę kolby broni długiej podczas strzału?", a = {"Na obojczyku", "W dołku strzeleckim (ramieniu)", "Na brzuchu"}, correct = 2},
		{q = "Jaki kaliber posiada popularna strzelba gładkolufowa Mossberg 500?", a = {"Kaliber 12 (12/70 lub 12/76)", "9 mm", "5.56 mm"}, correct = 1},
		{q = "Amunicja gumowa 'Bąk' lub 'Róża' służy do:", a = {"Krojenia przeszkód", "Obezwładniania bez powodowania śmierci", "Przebijania pancerza"}, correct = 2},
		{q = "Co to jest przeładowanie taktyczne w broni długiej?", a = {"Wymiana magazynka z zachowaniem naboju w komorze", "Wyrzucenie broni i użycie pistoletu", "Szybkie wystrzelenie całej serii"}, correct = 1},
		{q = "Co oznacza skrót PM w nazewnictwie broni?", a = {"Pistolet Magazynkowy", "Pistolet Maszynowy", "Palna Modyfikowana"}, correct = 2},
		{q = "Do czego służy tłumik płomienia na końcu lufy karabinka?", a = {"Ciszy strzał o 100%", "Redukuje błysk i podrzut broni", "Zwiększa prędkość pocisku"}, correct = 2},
		{q = "W jakiej pozycji przenosi się broń długą podczas patrolu wzywającego do gotowości?", a = {"Skierowaną lufą w ziemię lub w górę", "Trzymaną w jednej ręce za lufę", "Zawsze z palcem na spuście"}, correct = 1},
		{q = "Co to jest zacięcie typu 'Double Feed'?", a = {"Wystrzelenie dwóch pocisków naraz", "Próba wprowadzenia dwóch naboi do komory jednocześnie", "Zablokowanie kolby"}, correct = 2},
		{q = "Jaka amunicyjna zasila karabinki szturmowe HK416 lub GROT?", a = {"9 x 19 mm", "5.56 x 45 mm NATO", ".308 Winchester"}, correct = 2},
		{q = "Celownik optoelektroniczny wyświetlający punkt celowniczy to:", a = {"Szczerbinka", "Celownik kolimatorowy", "Lupa powiększająca"}, correct = 2},
		{q = "Jak nazywa się układ broni, w którym magazynek znajduje się ZA językiem spustowym?", a = {"Standardowy", "Bullpup (bezkolbowy)", "Rewolwerowy"}, correct = 2},
		{q = "Z jakich elementów składa się kompletny nabój zespolony?", a = {"Łuska, spłonka, proch, pocisk", "Lufa, magazynek, spust", "Ołowiany rdzeń i stal"}, correct = 1},
		{q = "Kiedy należy poddać broń długą czyszczeniu i konserwacji?", a = {"Tylko raz w roku", "Po każdym strzelaniu i okresowo w służbie", "Gdy sama zacznie się zacinać"}, correct = 2},
		{q = "Jaka jest zaleta broni w układzie maszynowym w ciasnych pomieszczej (CQB)?", a = {"Duży odrzut", "Krótsza konstrukcja i łatwość manewrowania", "Brak konieczności celowania"}, correct = 2},
		{q = "Czy w pistoletach maszynowych wolno używać ognia ciągłego bez kontroli otoczenia?", a = {"Tak, zawsze", "Nie, ogień ciągły wymaga pełnej kontroli strefy rażenia", "Zależy od humoru dowódcy"}, correct = 2},
		{q = "Jak nazywa się dźwignia służąca do ręcznego odciągnięcia suwadła w karabinku?", a = {"Język spustowy", "Rączka / Dźwignia przeładowania", "Zatrzask magazynka"}, correct = 2},
		{q = "Ile punktów minimum trzeba zdobyć, aby zaliczyć egzamin?", a = {"10 punktów", "17 punktów", "20 punktów"}, correct = 2}
	}
}

-- FUNKCJA TASUJĄCA (Fisher-Yates) - Dzięki niej za każdym razem pytania są w innej kolejności!
local function shuffleTable(t)
	local shuffled = {}
	for i = 1, #t do
		shuffled[i] = t[i]
	end
	for i = #shuffled, 2, -1 do
		local j = math.random(i)
		shuffled[i], shuffled[j] = shuffled[j], shuffled[i]
	end
	return shuffled
end

--------------------------------------------------------------------------------
-- TWORZENIE GUI CLIPBOARD
--------------------------------------------------------------------------------
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ClipboardExamGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local paperSound = Instance.new("Sound")
paperSound.SoundId = "rbxassetid://5854619736" 
paperSound.Volume = 1
paperSound.Parent = screenGui

local board = Instance.new("Frame")
board.Name = "Board"
board.Size = UDim2.new(0, 480, 0, 620)
board.Position = UDim2.new(0.5, -240, 0.5, -310)
board.BackgroundColor3 = Color3.fromRGB(101, 67, 33)
board.BorderSizePixel = 0
board.Visible = false
board.ClipsDescendants = true 
board.Parent = screenGui

local boardCorner = Instance.new("UICorner")
boardCorner.CornerRadius = UDim.new(0, 14)
boardCorner.Parent = board

local boardStroke = Instance.new("UIStroke")
boardStroke.Color = Color3.fromRGB(50, 30, 10)
boardStroke.Thickness = 3
boardStroke.Parent = board

local clip = Instance.new("Frame")
clip.Size = UDim2.new(0, 160, 0, 40)
clip.Position = UDim2.new(0.5, -80, 0, -15)
clip.BackgroundColor3 = Color3.fromRGB(160, 160, 165)
clip.BorderSizePixel = 0
clip.ZIndex = 4
clip.Parent = board

local clipCorner = Instance.new("UICorner")
clipCorner.CornerRadius = UDim.new(0, 8)
clipCorner.Parent = clip

local clipStroke = Instance.new("UIStroke")
clipStroke.Color = Color3.fromRGB(100, 100, 100)
clipStroke.Thickness = 2
clipStroke.Parent = clip

local clipLabel = Instance.new("TextLabel")
clipLabel.Size = UDim2.new(1, 0, 1, 0)
clipLabel.BackgroundTransparency = 1
clipLabel.Font = Enum.Font.SourceSansBold
clipLabel.TextSize = 13
clipLabel.TextColor3 = Color3.fromRGB(40, 40, 40)
clipLabel.Text = ":: PRZECIĄGNIJ ::"
clipLabel.ZIndex = 5
clipLabel.Parent = clip

local paper = Instance.new("Frame")
paper.Name = "Paper"
paper.Size = UDim2.new(1, -30, 1, -40)
paper.Position = UDim2.new(0, 15, 0, 25)
paper.BackgroundColor3 = Color3.fromRGB(255, 250, 220)
paper.BorderSizePixel = 0
paper.Parent = board

local paperCorner = Instance.new("UICorner")
paperCorner.CornerRadius = UDim.new(0, 4)
paperCorner.Parent = paper

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -20, 0, 40)
titleLabel.Position = UDim2.new(0, 10, 0, 15)
titleLabel.BackgroundTransparency = 1
titleLabel.Font = Enum.Font.SourceSansBold
titleLabel.TextSize = 22
titleLabel.TextColor3 = Color3.fromRGB(20, 20, 20)
titleLabel.Text = "ARKUSZ EGZAMINACYJNY"
titleLabel.Parent = paper

local contentFrame = Instance.new("Frame")
contentFrame.Size = UDim2.new(1, -40, 1, -120)
contentFrame.Position = UDim2.new(0, 20, 0, 60)
contentFrame.BackgroundTransparency = 1
contentFrame.Parent = paper

local cancelBtn = Instance.new("TextButton")
cancelBtn.Size = UDim2.new(0, 120, 0, 35)
cancelBtn.Position = UDim2.new(1, -135, 1, -45)
cancelBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
cancelBtn.Font = Enum.Font.SourceSansBold
cancelBtn.TextSize = 16
cancelBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
cancelBtn.Text = "ANULUJ"
cancelBtn.Parent = paper

local cancelCorner = Instance.new("UICorner")
cancelCorner.CornerRadius = UDim.new(0, 6)
cancelCorner.Parent = cancelBtn

local cancelStroke = Instance.new("UIStroke")
cancelStroke.Color = Color3.fromRGB(120, 20, 20)
cancelStroke.Thickness = 2
cancelStroke.Parent = cancelBtn

--------------------------------------------------------------------------------
-- SYSTEM PRZECIĄGANIA (DRAGGABLE)
--------------------------------------------------------------------------------
local dragging = false
local dragInput, dragStart, startPos

local function updateInput(input)
	local delta = input.Position - dragStart
	board.Position = UDim2.new(
		startPos.X.Scale, startPos.X.Offset + delta.X,
		startPos.Y.Scale, startPos.Y.Offset + delta.Y
	)
end

clip.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = board.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

clip.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		updateInput(input)
	end
end)

--------------------------------------------------------------------------------
-- LOGIKA EGZAMINU I ANIMACJI
--------------------------------------------------------------------------------
local activeExamType = nil
local currentQuestionIdx = 1
local score = 0
local selectedQuestions = {}
local isAnimating = false 

-- Zmienne do zamrażania gracza
local originalWalkSpeed = 16
local originalJumpPower = 50

local function togglePlayerFreeze(freeze)
	local character = player.Character
	if not character then return end
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	if not humanoid then return end

	if freeze then
		originalWalkSpeed = humanoid.WalkSpeed
		originalJumpPower = humanoid.JumpPower
		humanoid.WalkSpeed = 0
		humanoid.JumpPower = 0
	else
		humanoid.WalkSpeed = originalWalkSpeed
		humanoid.JumpPower = originalJumpPower
	end
end

local function clearContent()
	for _, child in ipairs(contentFrame:GetChildren()) do
		child:Destroy()
	end
end

local function closeBoard()
	board.Visible = false
	clearContent()
	togglePlayerFreeze(false) -- Odmrożenie gracza
end

cancelBtn.MouseButton1Click:Connect(function()
	if not isAnimating then
		closeBoard()
	end
end)

local function playPageAnimation(callback)
	if isAnimating then return end
	isAnimating = true

	paperSound:Play()

	local tweenOut = TweenService:Create(
		paper, 
		TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In), 
		{Position = UDim2.new(-1, -20, 0, 25)}
	)

	tweenOut:Play()
	tweenOut.Completed:Wait() 

	if callback then callback() end

	paper.Position = UDim2.new(1, 20, 0, 25)

	local tweenIn = TweenService:Create(
		paper, 
		TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), 
		{Position = UDim2.new(0, 15, 0, 25)}
	)

	tweenIn:Play()
	tweenIn.Completed:Wait()

	isAnimating = false
end

local function showResults()
	clearContent()
	cancelBtn.Visible = false
	titleLabel.Text = "WYNIKI EGZAMINU"

	local passed = score >= 17

	local resTitle = Instance.new("TextLabel")
	resTitle.Size = UDim2.new(1, 0, 0, 40)
	resTitle.Position = UDim2.new(0, 0, 0, 20)
	resTitle.BackgroundTransparency = 1
	resTitle.Font = Enum.Font.SourceSansBold
	resTitle.TextSize = 26
	resTitle.TextColor3 = passed and Color3.fromRGB(40, 140, 40) or Color3.fromRGB(180, 40, 40)
	resTitle.Text = passed and "EGZAMIN ZALICZONY!" or "EGZAMIN NIEZALICZONY!"
	resTitle.Parent = contentFrame

	local scoreLabel = Instance.new("TextLabel")
	scoreLabel.Size = UDim2.new(1, 0, 0, 40)
	scoreLabel.Position = UDim2.new(0, 0, 0, 70)
	scoreLabel.BackgroundTransparency = 1
	scoreLabel.Font = Enum.Font.SourceSansSemibold
	scoreLabel.TextSize = 22
	scoreLabel.TextColor3 = Color3.fromRGB(40, 40, 40)
	scoreLabel.Text = "Twój wynik: " .. score .. " / 20 pkt (Wymagane: 17/20)"
	scoreLabel.Parent = contentFrame

	local timerLabel = Instance.new("TextLabel")
	timerLabel.Size = UDim2.new(1, 0, 0, 30)
	timerLabel.Position = UDim2.new(0, 0, 0, 140)
	timerLabel.BackgroundTransparency = 1
	timerLabel.Font = Enum.Font.SourceSansItalic
	timerLabel.TextSize = 16
	timerLabel.TextColor3 = Color3.fromRGB(100, 100, 100)
	timerLabel.Text = "Formularz zamknie się automatycznie za 10 sek..."
	timerLabel.Parent = contentFrame

	task.spawn(function()
		for i = 10, 1, -1 do
			if timerLabel.Parent then
				timerLabel.Text = "Formularz zamknie się automatycznie za " .. i .. " sek..."
			end
			task.wait(1)
		end
		closeBoard()
	end)
end

local function renderQuestion()
	clearContent()

	if currentQuestionIdx > 20 then
		showResults()
		return
	end

	local qData = selectedQuestions[currentQuestionIdx]

	local progress = Instance.new("TextLabel")
	progress.Size = UDim2.new(1, 0, 0, 20)
	progress.BackgroundTransparency = 1
	progress.Font = Enum.Font.SourceSansItalic
	progress.TextSize = 16
	progress.TextColor3 = Color3.fromRGB(100, 100, 100)
	progress.Text = "Pytanie " .. currentQuestionIdx .. " z 20"
	progress.Parent = contentFrame

	local qLabel = Instance.new("TextLabel")
	qLabel.Size = UDim2.new(1, 0, 0, 70)
	qLabel.Position = UDim2.new(0, 0, 0, 25)
	qLabel.BackgroundTransparency = 1
	qLabel.Font = Enum.Font.SourceSansBold
	qLabel.TextSize = 17
	qLabel.TextColor3 = Color3.fromRGB(20, 20, 20)
	qLabel.TextWrapped = true
	qLabel.TextYAlignment = Enum.TextYAlignment.Top
	qLabel.Text = currentQuestionIdx .. ". " .. qData.q
	qLabel.Parent = contentFrame

	-- Mieszamy również same odpowiedzi (A, B, C) wewnątrz pytania!
	local mixedAnswers = shuffleTable({
		{text = qData.a[1], isCorrect = (qData.correct == 1)},
		{text = qData.a[2], isCorrect = (qData.correct == 2)},
		{text = qData.a[3], isCorrect = (qData.correct == 3)}
	})

	for i, ansData in ipairs(mixedAnswers) do
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, 0, 0, 45)
		btn.Position = UDim2.new(0, 0, 0, 105 + (i - 1) * 55)
		btn.BackgroundColor3 = Color3.fromRGB(250, 245, 230)
		btn.Font = Enum.Font.SourceSans
		btn.TextSize = 16
		btn.TextColor3 = Color3.fromRGB(20, 20, 20)
		btn.Text = "   " .. string.char(64 + i) .. ")  " .. ansData.text
		btn.TextXAlignment = Enum.TextXAlignment.Left
		btn.Parent = contentFrame

		local btnCorner = Instance.new("UICorner")
		btnCorner.CornerRadius = UDim.new(0, 6)
		btnCorner.Parent = btn

		local btnStroke = Instance.new("UIStroke")
		btnStroke.Color = Color3.fromRGB(200, 190, 160)
		btnStroke.Thickness = 1
		btnStroke.Parent = btn

		btn.MouseButton1Click:Connect(function()
			if isAnimating then return end 

			if ansData.isCorrect then
				score = score + 1
			end
			currentQuestionIdx = currentQuestionIdx + 1

			playPageAnimation(function()
				renderQuestion()
			end)
		end)
	end
end

local function startExam(examType)
	activeExamType = examType
	selectedQuestions = shuffleTable(BAZA_PYTAN[examType]) -- TASOWANIE!
	currentQuestionIdx = 1
	score = 0
	cancelBtn.Visible = true
	titleLabel.Text = "EGZAMIN: " .. (examType == "Krotka" and "BROŃ KRÓTKA" or "BROŃ DŁUGA")
	renderQuestion()
end

local function openMenu()
	togglePlayerFreeze(true) -- Zamrożenie gracza

	paper.Position = UDim2.new(0, 15, 0, 25)
	clearContent()
	board.Position = UDim2.new(0.5, -240, 0.5, -310)
	cancelBtn.Visible = true
	titleLabel.Text = "WYBÓR KATEGORII EGZAMINU"

	local info = Instance.new("TextLabel")
	info.Size = UDim2.new(1, 0, 0, 40)
	info.BackgroundTransparency = 1
	info.Font = Enum.Font.SourceSans
	info.TextSize = 17
	info.TextColor3 = Color3.fromRGB(50, 50, 50)
	info.Text = "Wybierz kategorię teoretyczną. Wymagane zaliczenie: 17/20 pkt."
	info.Parent = contentFrame

	local btnKrotka = Instance.new("TextButton")
	btnKrotka.Size = UDim2.new(1, 0, 0, 55)
	btnKrotka.Position = UDim2.new(0, 0, 0, 60)
	btnKrotka.BackgroundColor3 = Color3.fromRGB(45, 85, 125)
	btnKrotka.Font = Enum.Font.SourceSansBold
	btnKrotka.TextSize = 18
	btnKrotka.TextColor3 = Color3.fromRGB(255, 255, 255)
	btnKrotka.Text = "EGZAMIN - BROŃ KRÓTKA"
	btnKrotka.Parent = contentFrame

	local kCorner = Instance.new("UICorner")
	kCorner.CornerRadius = UDim.new(0, 8)
	kCorner.Parent = btnKrotka

	local kStroke = Instance.new("UIStroke")
	kStroke.Color = Color3.fromRGB(25, 45, 75)
	kStroke.Thickness = 2
	kStroke.Parent = btnKrotka

	btnKrotka.MouseButton1Click:Connect(function()
		playPageAnimation(function()
			startExam("Krotka")
		end)
	end)

	local btnDluga = Instance.new("TextButton")
	btnDluga.Size = UDim2.new(1, 0, 0, 55)
	btnDluga.Position = UDim2.new(0, 0, 0, 130)
	btnDluga.BackgroundColor3 = Color3.fromRGB(45, 115, 85)
	btnDluga.Font = Enum.Font.SourceSansBold
	btnDluga.TextSize = 18
	btnDluga.TextColor3 = Color3.fromRGB(255, 255, 255)
	btnDluga.Text = "EGZAMIN - BROŃ DŁUGA"
	btnDluga.Parent = contentFrame

	local dCorner = Instance.new("UICorner")
	dCorner.CornerRadius = UDim.new(0, 8)
	dCorner.Parent = btnDluga

	local dStroke = Instance.new("UIStroke")
	dStroke.Color = Color3.fromRGB(25, 65, 45)
	dStroke.Thickness = 2
	dStroke.Parent = btnDluga

	btnDluga.MouseButton1Click:Connect(function()
		playPageAnimation(function()
			startExam("Dluga")
		end)
	end)

	board.Visible = true
end

--------------------------------------------------------------------------------
-- INTERAKCJA Z KLOCKIEM I EFEKT "HOVER"
--------------------------------------------------------------------------------
local function setupPrompt()
	local examPart = Workspace:WaitForChild("ExamPart", 10)
	if examPart then
		local prompt = examPart:WaitForChild("ProximityPrompt", 5)
		if prompt then

			-- Zapisujemy domyślny rozmiar klocka
			local baseSize = examPart.Size

			-- Kiedy gracz popatrzy na klocek (Pojawia się dymek)
			prompt.PromptShown:Connect(function()
				-- Płynne powiększenie klocka o 15%
				local tween = TweenService:Create(
					examPart, 
					TweenInfo.new(0.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out), 
					{Size = baseSize * 1.15}
				)
				tween:Play()
			end)

			-- Kiedy gracz odwróci wzrok lub odejdzie (Znika dymek)
			prompt.PromptHidden:Connect(function()
				-- Płynny powrót do normalnego rozmiaru
				local tween = TweenService:Create(
					examPart, 
					TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), 
					{Size = baseSize}
				)
				tween:Play()
			end)

			-- Kliknięcie
			prompt.Triggered:Connect(function(triggerPlayer)
				if triggerPlayer == player then
					openMenu()
				end
			end)

		end
	end
end

setupPrompt()
