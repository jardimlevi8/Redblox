
-- ServerScriptService > AutoColetaGlobal.lua

local Players = game:GetService("Players")

while true do
	local coletaveis = workspace:FindFirstChild("Coletaveis")

	if coletaveis then
		for _, item in ipairs(coletaveis:GetChildren()) do
			if item:IsA("BasePart") then
				
				-- Escolhe um jogador para receber a coleta
				local player = Players:GetPlayers()[1]

				if player then
					local leaderstats = player:FindFirstChild("leaderstats")

					if leaderstats and leaderstats:FindFirstChild("Moedas") then
						leaderstats.Moedas.Value += 1
					end

					item:Destroy()
				end
			end
		end
	end

	task.wait(0.1)
end
