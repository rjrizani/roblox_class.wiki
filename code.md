https://docs.google.com/document/d/1lz-7wmAQ-JMzb1PhGS-p3xcdSRt8oWaXtWAxUxJsbjU/edit?usp=sharing

local function buttonTouch()
	print("button touched")
	-- Changes button to red to give player feedback
	changeColor.BrickColor = BrickColor.random()
	-- Make the gate invisible
	gate.Transparency = 1
	-- Makes it so the player can walk through the gate
	gate.CanCollide = false	
end

changeColor.Touched:Connect(buttonTouch)





