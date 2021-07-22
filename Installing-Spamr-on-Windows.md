Spamr does not yet have an official app for Windows (one is coming soon).  If you still want to use the software on Windows, you'll need to run the terminal version of the software through Python.   First, you'll need to download, and run Python 3.7-3.10 (https://python.org).   
Then, download a Python editor.   Once you've opened it, paste this code in:  
`import pyautogui`
`import time`

``msg = input("Enter the message to be spammed")``
``n = input("How many times to spam?")``

``print("Sending in")``

``count = 5``
``while(count != 0):``
	``print(count)``
	``time.sleep(1)``
	``count -= 1``

``print("Initiating send")``

``for i in range(0,int(n)):``
	``pyautogui.typewrite(msg + '\n')``

Once you have the code, run these commands in terminal. 
`pip3 install pyautogui `
`pip3 install time`

Run the Python script.   That's all!  Enjoy Spamr.  
