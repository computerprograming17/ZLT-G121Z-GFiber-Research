# ZLT-G121Z-GFiber-Research
Methods for discovering hidden services and enabling Telnet on the ZLT G121Z modem.

Phase 1: Enable Developer Environment
Before you can run commands, you must prepare your Android phone.
Enable Developer Options: * Go to Settings > About Phone.
Tap Build Number 7 times until it says "You are now a developer."
Enable Wireless Debugging:
Go to Settings > System > Developer Options.
Turn on USB Debugging and Wireless Debugging.
Note: You must be connected to the ZLT G121Z Wi-Fi to do this.

Phase 2: Connect via ADB (Wireless)
Since we are using the phone to scan the router it is connected to, we use the "Loopback" method.
Open Termux (or your preferred terminal).
Pair the device (if it's your first time):
adb pair [IP_ADDRESS]:[PORT] [PAIRING_CODE] (Get these details from the "Pair device with pairing code" option in Wireless Debugging settings.)
adb connect [IP_ADDRESS]:[PORT]
adb shell

Phase 3: Network Enumeration
Now that you have "Shell" privileges, you can see past the standard Android app restrictions.

1. Identify your Gateway:
Check if your router is at the default address:
ip route | grep default

Full Port Audit:
Run this loop to find "Ghost" services (like Telnet or SSH) that are hidden from the Web UI:
for p in $(seq 1 100); do (nc -w 1 -z 192.168.254.254 $p) 2>/dev/null && echo "PORT $p: OPEN"; done

Phase 4: Triggering the Telnet Prompt
If Port 23 showed as OPEN in the previous step, use this command to pop the login screen
nc 192.168.254.254 23

i still didn't know the password and username but but if you know the password and the username  you can try it 

Some command wont work in your devices since weren't using the same phone im using The Redmi note 14 4g tanzanite and pls do your own research to before doing it 

Warning ⚠️:if your device gets brick i
dont have any responsibility to it since it is your actions 
