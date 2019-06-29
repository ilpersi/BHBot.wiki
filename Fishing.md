Autoit Code:

$file = "fisher-v1.2.4.exe"
Run($file)
   sleep(500)
WinActivate ("Fisher v1.2.4")
$CmdLine[1]
$CmdLine[2]
Local $bait = $CmdLine[2]
$hWnd = WinWaitActive("Fisher v1.2.4", "", 1)

;WinMove("Fisher v1.2.4", "", 1000, 0)
AutoItSetOption("MouseCoordMode",2)


ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad17") ;Kong
;MouseClick("left", 25, 37, 1, 0)
   sleep(500)
   Select
    Case $CmdLine[1] = 1
		 ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad112") ;white rod
		 ;MouseClick("left", 199, 37, 1, 0)
    Case $CmdLine[1] = 2
	  	  ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad111") ;green rod
		  ;MouseClick("left", 199, 61, 1, 0)
    Case $CmdLine[1] = 3
		  ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad110") ;blue rod
		  ;MouseClick("left", 199, 85, 1, 0)
    Case $CmdLine[1] = 4
		  ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad19") ;red rod
		  ;MouseClick("left", 199, 109, 1, 0)
	Case $CmdLine[1] = 5
		  ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad18") ;yellow rod
		  ;MouseClick("left", 199, 133, 1, 0)
    Case Else
		  ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad112") ;white rod on error
		  ;MouseClick("left", 199, 37, 1, 0)
EndSelect
    sleep(500)
	ControlClick($hWnd, "", "WindowsForms10.EDIT.app.0.141b42a_r9_ad12") ;Bait #
	;MouseClick("left", 20, 122, 1, 0)
	Send("{BACKSPACE}")
	Send($bait)
	ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad113") ;Find Start
	;MouseClick("left", 50, 225, 1, 0)
    sleep(500)
	ControlClick($hWnd, "", "WindowsForms10.BUTTON.app.0.141b42a_r9_ad14") ;Auto mode
	;MouseClick("left", 50, 275, 1, 0)

Download AutoIT and compile this to fishing.exe and place in the root folder along with the fisher-v1.2.4.exe (both case sensitive).

Requirements in the settings file:
collectfishingBaits 1
doFishing 1
rodtype #
baitAmount #

If the bot has issues automating the interface or keeping the fishing bot window open comment out the ControlClick lines and use Mouseclick instead