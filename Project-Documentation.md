# Coding Standard
# 
# 
# List of Issues
## Bug Fixes:
1) Map coordinate error, deployment of ships is offset by 3 cells in the y-axis.
##### _In DeploymentController.cs:_
     ROW 105: row = Convert.ToInt32 (Math.Floor ((mouse.Y) -> ((mouse.Y - UtilityFunctions.FIELD_TOP)

2) Play button / Ships menu covered by solid color.
##### _In DeploymentController.cs:_
     ROW 147, 149, 160: Remove SwinGame.FillRectangle

3. Horizontol deployment of the ships. unable to switch back to vertical setting
##### _In DeploymentController.cs:_
     ROW 79: _currentDirection = Direction.LeftRight; -> _currentDirection = Direction.UpDown

4. Shots still increase when the same position (cell) is clicked.
##### _In Player.cs:_
     ROW 187 = Add new case: ResultOfAttack.ShotAlready: _shots -= 1; break;

5. Explosion effect not working, still splash effect when we hit
##### _In UtilityFunction.cs:_
     ROW 256 = AddAnimation (row, col, "Splash"); -> AddAnimation (row, col, "Explosion");
     ROW 314 = Added a delay of 1ms between animation cells using SwinGame.Delay(10) to improve the effect.
 
## New Feature:
1. Add result summary in endgame
##### _In EndingGameController.cs:_
     ROW 27 - 39: Add more SwinGame.DrawTextLines()
##### _In GameResources.cs:_
     ROW 17: Add new font named "ArialSmall"

<br/>

2. Add pause button
##### _In GameResources.cs:_
     ROW 36 -> Add new image named PauseButton

##### _In DiscoveryController.cs:_
     ROW 49 -> Add pause area (if (row == -1 & col == 9)) 
     ROW 92 -> Draw pause button by adding SwinGame.DrawBitmap()

##### _In Images folder:_
     Add pause button image
